# Architecture de l’infrastructure

Lorsque je souhaite synchroniser mon coffre depuis mon téléphone, j’utilise la même adresse que sur mon ordinateur, à savoir `https://vaultwarden.example.com`. Pourtant, suivant la disponibilité de mes serveurs, les deux appareils peuvent très bien se synchroniser avec deux instances différentes de Vaultwarden au cours de la journée.

Pour que ce fonctionnement soit transparent pour l’utilisateur, il faut à la fois pouvoir le rediriger vers une instance disponible et lui permettre d’y retrouver les dernières modifications apportées à son coffre. C’est ce qui m’a amené à répartir les rôles entre trois serveurs.

## Sommaire

- [Répartition des serveurs](#serveurs)
- [Interconnexion des trois sites](#reseau)
- [Accès au service et bascule automatique](#caddy)
- [Organisation d’une instance Vaultwarden](#instance)
- [Réplication des bases de données](#replication)
- [Données stockées localement](#fichiers)
- [Que se passe-t-il en cas de coupure ?](#coupure)

<a id="serveurs"></a>

## Répartition des serveurs

À mon domicile, j’héberge l’instance principale de Vaultwarden sur une machine virtuelle sous Proxmox VE. Si j’avais créé une seconde VM sur ce même hôte, j’aurais pu intervenir sur le système d’exploitation de l’une pendant que l’autre assurait le service. En revanche, il m’aurait suffi de redémarrer l’hôte Proxmox pour interrompre les deux instances.

J’ai donc installé la seconde instance sur un autre site, qui dispose de sa propre alimentation électrique et de sa propre connexion Internet. Le troisième serveur se trouve dans un datacenter. C’est lui qui reçoit les connexions des utilisateurs.

| Serveur | Hébergement | Adresse WireGuard | Rôle |
|---|---|---|---|
| `equilihost` | VPS en datacenter | `10.0.0.10` | Reverse proxy Caddy |
| `eclipse` | VM sous Proxmox VE, à mon domicile | `10.0.0.1` | Instance prioritaire de Vaultwarden et base MariaDB locale |
| `umbra` | Raspberry Pi 4 équipé d’un SSD, sur le second site | `10.0.0.2` | Seconde instance de Vaultwarden et base MariaDB locale |

```mermaid
flowchart TD
    U["Applications Bitwarden et navigateur"] -->|HTTPS| C["equilihost · Caddy"]
    C -->|HTTPS via WireGuard · priorité 1| E["eclipse · Vaultwarden"]
    C -.->|HTTPS via WireGuard · priorité 2| M["umbra · Vaultwarden"]
    E --> A["MariaDB sur eclipse"]
    M --> B["MariaDB sur umbra"]
    A <-->|Réplication via WireGuard| B
```

La priorité indiquée sur le schéma concerne uniquement le choix du serveur auquel Caddy transmet les requêtes. Les deux instances peuvent enregistrer des modifications dans leur propre base de données.

<a id="reseau"></a>

## Interconnexion des trois sites

Je souhaitais pouvoir faire communiquer les trois serveurs entre eux sans avoir à rendre MariaDB accessible depuis Internet. J’ai donc mis en place un réseau privé à l’aide de WireGuard.

Chaque serveur dispose d’une interface réseau virtuelle `wg0`. L’adresse attribuée à cette interface reste la même si l’adresse publique du site change. Il faut toutefois que les autres serveurs sachent à quelle adresse publique joindre ce site pour que le tunnel fonctionne.

| Origine | Destination | Port de destination | Utilisation |
|---|---|---|---|
| Application Bitwarden ou navigateur | `equilihost` | TCP 443 | Accès HTTPS au service |
| `equilihost` | `eclipse` et `umbra` | TCP 443 | Requêtes HTTPS et contrôles de disponibilité |
| `eclipse` | `umbra` | TCP 3306 | Lecture du journal binaire d’`umbra` et contrôles MariaDB |
| `umbra` | `eclipse` | TCP 3306 | Lecture du journal binaire d’`eclipse` et contrôles MariaDB |

Les utilisateurs n’ont donc pas à installer WireGuard sur leurs appareils. Le VPN intervient entre les serveurs, une fois la requête reçue par `equilihost`. Les deux serveurs MariaDB disposent quant à eux d’une liaison directe entre les sites.

<a id="caddy"></a>

## Accès au service et bascule automatique

Le nom de domaine `vaultwarden.example.com` pointe vers `equilihost`. J’y ai installé Caddy en tant que reverse proxy, notamment pour la gestion automatique du certificat TLS présenté aux utilisateurs.

Lorsqu’une application se connecte à Caddy, celui-ci établit à son tour une connexion HTTPS vers l’une des deux instances de Vaultwarden. En cas de bascule, l’adresse configurée dans l’application et l’enregistrement DNS restent inchangés.

### Ordre de sélection des serveurs

Je souhaitais que les utilisateurs accèdent en priorité à l’instance hébergée à mon domicile. J’ai donc utilisé la politique de répartition de charge `first` de Caddy.

Le bloc suivant est extrait du fichier `/etc/caddy/Caddyfile` d’`equilihost`.

```caddyfile
reverse_proxy https://10.0.0.1:443 https://10.0.0.2:443 {
    lb_policy first
    lb_try_duration 5s
    lb_try_interval 250ms

    transport http {
        tls_insecure_skip_verify
    }

    health_path /
    health_interval 5s
    health_timeout 2s

    header_up X-Real-IP {remote_host}
}
```

L’ordre dans lequel les deux adresses apparaissent sur la première ligne a son importance. Caddy sélectionne le premier serveur qu’il considère comme disponible. En temps normal, c’est donc `eclipse` qui reçoit les requêtes des utilisateurs. Pendant ce temps, Caddy continue à interroger `umbra`.

La directive `header_up` permet de transmettre à Vaultwarden l’adresse du client qui s’est connecté à Caddy dans l’en-tête HTTP `X-Real-IP`.

> [!IMPORTANT]
> Dans cette configuration, Caddy chiffre les échanges HTTPS avec les deux instances mais ne vérifie pas leurs certificats TLS. La directive `tls_insecure_skip_verify` s’applique aux connexions de Caddy vers les serveurs internes. Le navigateur vérifie de son côté le certificat public présenté par `equilihost`.

### Détection d’une indisponibilité

Toutes les cinq secondes, Caddy interroge la page d’accueil de chaque instance. Le délai maximal de réponse à ce contrôle est fixé à deux secondes.

Les directives `lb_try_duration` et `lb_try_interval` concernent quant à elles le traitement d’une requête utilisateur. Lorsque Caddy peut retenter la transmission, il dispose d’une fenêtre de cinq secondes, avec un intervalle de 250 millisecondes entre les tentatives.

Ces deux durées de cinq secondes ont donc des fonctions différentes. Une requête en cours au moment d’une coupure peut échouer et il peut être nécessaire de relancer la synchronisation depuis l’application.

<a id="instance"></a>

## Organisation d’une instance Vaultwarden

Les deux serveurs applicatifs ont une architecture matérielle différente. La VM `eclipse` utilise une architecture x86-64 et le Raspberry Pi `umbra` une architecture ARM64. J’utilise Docker Compose sur les deux machines pour retrouver la même organisation des fichiers et des services.

| Élément | Emplacement ou mode d’exécution |
|---|---|
| Définition du conteneur | `/opt/vaultwarden/docker-compose.yml` |
| Serveur Vaultwarden | Conteneur Docker `vaultwarden` |
| Interface web (Web Vault) | `/web-vault` dans le conteneur |
| Données persistantes | `/vw-data` sur l’hôte, monté dans `/data` dans le conteneur |
| Configuration enregistrée depuis l’interface d’administration | `/vw-data/config.json` sur l’hôte |
| MariaDB | Service installé directement sur l’hôte |

Lors d’une mise à jour, je peux donc recréer le conteneur tout en conservant le contenu du répertoire `/vw-data`. En revanche, les modifications apportées directement dans `/web-vault` disparaissent avec le conteneur. C’est pour cette raison que j’ai intégré la personnalisation du Web Vault au script de mise à jour.

Cette organisation est identique sur les deux serveurs, mais chaque machine possède son propre répertoire `/vw-data`.

<a id="replication"></a>

## Réplication des bases de données

### Pourquoi une base de données sur chaque site ?

Prenons l’exemple d’une coupure Internet à mon domicile. Si les deux instances utilisaient une base de données hébergée sur `eclipse`, Caddy pourrait toujours joindre le serveur web d’`umbra`. En revanche, celui-ci ne pourrait plus accéder aux données des utilisateurs.

Chaque instance utilise donc un serveur MariaDB local. J’ai mis en place une réplication bidirectionnelle afin que les modifications effectuées sur `umbra` pendant une coupure puissent également être récupérées par `eclipse` au retour de la connexion.

### Cheminement d’une modification

Lorsque je modifie un élément de mon coffre et que la synchronisation s’effectue sur `eclipse`, Vaultwarden enregistre la modification dans la base locale. MariaDB inscrit les événements correspondants dans son journal binaire, également appelé *binlog*.

Sur `umbra`, le thread d’entrée-sortie de MariaDB récupère ces événements et les stocke dans un journal relais (*relay log*). Le thread SQL se charge ensuite de les appliquer à la base locale. Le même mécanisme est configuré dans l’autre sens.

La réplication est **asynchrone**. L’application peut donc recevoir la confirmation de l’enregistrement d’une modification sur `eclipse` avant que celle-ci soit appliquée sur `umbra`. Si une bascule intervient entre les deux, la dernière modification peut manquer sur le serveur qui vient de prendre le relais.

### Comment MariaDB retrouve-t-il sa position ?

Chaque serveur MariaDB dispose d’un identifiant distinct, le `server_id`. J’utilise la valeur `1` sur `eclipse` et `2` sur `umbra`.

La réplication s’appuie sur les GTID (*Global Transaction Identifiers*). Un GTID MariaDB comporte trois nombres séparés par des tirets, qui correspondent respectivement au domaine de réplication, à l’identifiant du serveur d’origine et au numéro de séquence.

Lorsqu’une liaison est rétablie, MariaDB utilise la position des transactions déjà répliquées pour reprendre la lecture du journal distant. Encore faut-il que le serveur distant ait conservé les événements nécessaires et que le serveur local puisse les appliquer sans erreur.

C’est également pour cette raison que je contrôle la réplication dans les deux sens. Depuis `eclipse`, l’état du thread SQL local me renseigne sur les événements reçus d’`umbra`. Pour savoir si les modifications effectuées sur `eclipse` ont bien été appliquées sur `umbra`, il faut consulter l’état de la réplication sur ce dernier.

<a id="fichiers"></a>

## Données stockées localement

La distinction entre les données présentes dans MariaDB et les fichiers stockés sur le serveur est particulièrement importante dans le cas des pièces jointes et des partages de fichiers avec Bitwarden Send.

| Élément | Emplacement | Répliqué par MariaDB |
|---|---|---|
| Comptes et éléments des coffres | Base MariaDB | Oui |
| Informations relatives aux pièces jointes et aux partages | Base MariaDB | Oui |
| Contenu des pièces jointes | `/vw-data/attachments/` | Non |
| Fichiers partagés avec Bitwarden Send | `/vw-data/sends/` | Non |
| Configuration locale et clés RSA | `/vw-data/` | Non |
| Personnalisations de l’interface web | `/web-vault/` dans le conteneur | Non |

Si j’ajoute une pièce jointe lorsque mon application est connectée à `eclipse`, les informations relatives à cette pièce jointe peuvent être présentes dans les deux bases alors que le fichier se trouve uniquement sur `eclipse`. En cas de bascule sur `umbra`, je peux donc retrouver l’élément dans mon coffre et ne pas pouvoir télécharger sa pièce jointe.

<a id="coupure"></a>

## Que se passe-t-il en cas de coupure ?

Le comportement du service dépend de la liaison interrompue. Une coupure entre les deux sites hébergeant Vaultwarden peut par exemple passer totalement inaperçue pour les utilisateurs si `equilihost` parvient toujours à joindre `eclipse`.

| Situation | Conséquence |
|---|---|
| `eclipse` devient inaccessible depuis `equilihost` | Caddy peut transmettre les nouvelles requêtes à `umbra` si celui-ci est disponible. |
| Seule la liaison directe entre les deux bases est interrompue | Les applications peuvent continuer à se synchroniser avec `eclipse`. Les modifications en attente s’accumulent sans être répliquées vers `umbra`. |
| `eclipse` redevient accessible alors que sa base est en retard | Caddy peut le sélectionner de nouveau avant que toutes les modifications effectuées sur `umbra` aient été récupérées. |
| Les deux instances sont indisponibles | Caddy ne dispose plus d’aucun serveur auquel transmettre les requêtes et peut renvoyer une erreur HTTP 503. |
| `equilihost` est indisponible | Les applications ne peuvent plus joindre le service par son adresse publique, même si les deux instances fonctionnent. |

Le retour du serveur principal est donc un moment auquel je prête autant d’attention que la bascule elle-même. Le contrôle HTTP de Caddy lui permet de vérifier que la page d’accueil répond. Il ne lui indique pas si les deux bases contiennent les mêmes données. Je surveille donc séparément la réplication et je compare notamment le nombre de lignes de plusieurs tables sur les deux serveurs. Deux tables peuvent toutefois contenir le même nombre de lignes avec des valeurs différentes.

J’ai également fait le choix de conserver un seul reverse proxy. Compte tenu du nombre d’utilisateurs, ma priorité était de pouvoir continuer à utiliser Vaultwarden en cas de coupure à mon domicile. J’accepte donc qu’une indisponibilité d’`equilihost` interrompe l’accès public au service.

---

[Retour au sommaire général](../README.md)
