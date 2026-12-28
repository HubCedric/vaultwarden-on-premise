# Sécurisation de l’infrastructure

Pour synchroniser son coffre, un utilisateur a besoin de joindre le service en HTTPS. Il n’a en revanche aucune raison de pouvoir se connecter directement à MariaDB ou au service SSH des deux machines. J’ai repris ce raisonnement pour chaque flux lors de la migration vers Proxmox, en décembre 2026.

## Sommaire

- [Accès aux serveurs](#acces-aux-serveurs)
- [Filtrage avec nftables](#filtrage-avec-nftables)
- [Communications entre les sites](#communications-entre-les-sites)
- [Comptes MariaDB](#comptes-mariadb)
- [Protection de l’interface d’administration](#protection-de-linterface-dadministration)

<a id="acces-aux-serveurs"></a>

## Accès aux serveurs

Sur `eclipse` et `umbra`, je me connecte avec un compte nominatif et une clé SSH. J’utilise ensuite `sudo` pour les opérations d’administration. La connexion SSH directe avec le compte `root` et l’authentification par mot de passe sont désactivées.

Pour contrôler les paramètres que le serveur SSH retient au démarrage, exécuter sur chaque machine la commande suivante.

```bash
sudo sshd -T | grep -E '^(port|permitrootlogin|passwordauthentication|kbdinteractiveauthentication|pubkeyauthentication|authenticationmethods) '
```

Vérifier notamment que `permitrootlogin` et `passwordauthentication` valent `no` et que `pubkeyauthentication` vaut `yes`. Si le serveur utilise des blocs `Match`, vérifier également la configuration applicable à la connexion concernée avec `sshd -T -C`.

> [!IMPORTANT]
> Lors d’une intervention à distance, garder la session en cours ouverte jusqu’à ce qu’une seconde connexion ait abouti et que l’accès à `sudo` ait été vérifié. Cette précaution est particulièrement utile sur le Raspberry Pi installé sur le second site.

<a id="filtrage-avec-nftables"></a>

## Filtrage avec nftables

Sur les deux machines, j’utilise une table `inet host_filter`. Le choix de la famille `inet` permet de traiter l’IPv4 et l’IPv6 dans la même table. J’ai toutefois dû tenir compte du chemin emprunté par chaque connexion.

Sur `umbra`, par exemple, MariaDB est installé sur l’hôte. Lorsqu’une requête arrive du conteneur Vaultwarden à destination de sa base locale, c’est l’hôte qui la reçoit. En revanche, une connexion HTTPS provenant d’`equilihost` à destination du port publié par Docker est acheminée vers le conteneur. Il faut donc également examiner le trafic transféré.

| Flux à contrôler | Accès nécessaire |
|---|---|
| Administration SSH | Origines d’administration autorisées |
| Établissement du tunnel WireGuard | Pairs des autres sites, UDP 51820 |
| HTTPS vers Vaultwarden | Reverse proxy via le tunnel |
| MariaDB sur l’hôte | Accès local, conteneur de la machine et serveur distant autorisé |
| Sorties du conteneur | Communications nécessaires au fonctionnement du service, dont les mails |

Pour vérifier le filtrage après un redémarrage, examiner les règles chargées et le port réellement publié.

```bash
sudo nft list tables
sudo nft list table inet host_filter
sudo docker port vaultwarden
sudo ss -lntp 'sport = :3306'
```

Sur `umbra`, le filtrage des entrées et du trafic transféré repose sur une politique de refus par défaut. Les règles Docker assurent également la traduction d’adresses et le transfert vers le conteneur. Lors d’une modification du pare-feu, je conserve ces règles. Une suppression globale du jeu de règles pourrait interrompre l’accès à Vaultwarden alors que le conteneur serait toujours en fonctionnement.

Le service `nftables` peut être actif avec des règles inadaptées. Après une intervention, je teste donc aussi les deux instances depuis `equilihost` et les échanges MariaDB dans les deux sens.

<a id="communications-entre-les-sites"></a>

## Communications entre les sites

Caddy termine la connexion TLS publique puis ouvre une seconde connexion HTTPS vers le serveur sélectionné. Les certificats internes sont distincts du certificat présenté au navigateur.

Dans le bloc de [configuration de Caddy](02-architecture.md#caddy), la directive `tls_insecure_skip_verify` désactive la vérification du certificat du serveur interne. WireGuard authentifie les pairs du tunnel. La vérification de l’identité du service HTTPS lui-même reste à mettre en place sur ce second trajet.

<a id="comptes-mariadb"></a>

## Comptes MariaDB

J’utilise des comptes distincts pour l’application, la réplication, les contrôles de disponibilité et la lecture des données lors des comparaisons. Le compte utilisé par Vaultwarden intervient aussi lors des migrations SQL. Certaines mises à jour nécessitent par exemple la création d’une table ou la modification d’une colonne.

Sur `umbra`, la revue des droits a fait ressortir deux points. Des comptes limités à une origine précise coexistent avec des entrées dont l’hôte est `%`. D’autre part, certaines entrées locales utilisées historiquement pour la supervision disposent de privilèges d’administration étendus.

Pour examiner les droits sans afficher les chaînes d’authentification, interroger les vues de MariaDB.

```sql
SELECT User, Host FROM mysql.user ORDER BY User, Host;

SELECT GRANTEE, PRIVILEGE_TYPE, IS_GRANTABLE
FROM information_schema.USER_PRIVILEGES
ORDER BY GRANTEE, PRIVILEGE_TYPE;

SELECT GRANTEE, TABLE_SCHEMA, PRIVILEGE_TYPE, IS_GRANTABLE
FROM information_schema.SCHEMA_PRIVILEGES
WHERE TABLE_SCHEMA = 'vaultwarden'
ORDER BY GRANTEE, PRIVILEGE_TYPE;
```

Une entrée `%` ne suffit pas à conclure que MariaDB est accessible depuis Internet. L’adresse d’écoute et les règles de filtrage interviennent également. Avant de retirer un droit, il faut identifier le compte réellement sélectionné depuis chaque origine et vérifier les tâches qui l’utilisent, y compris les tâches planifiées.

<a id="protection-de-linterface-dadministration"></a>

## Protection de l’interface d’administration

Le 23 décembre 2026, j’ai remplacé la valeur en clair de `ADMIN_TOKEN` par une empreinte Argon2id sur les deux serveurs. Le mot de passe à saisir sur la page `/admin` reste le même. Chaque machine possède sa propre empreinte, générée avec un sel différent.

La commande de génération intégrée à Vaultwarden demande le mot de passe de l’interface d’administration.

```bash
sudo docker exec -it vaultwarden /vaultwarden hash
```

Cette commande affiche une empreinte et laisse la configuration en place. Dans mon cas, le paramètre figurait à la fois dans Docker Compose et dans `/vw-data/config.json`. La configuration enregistrée depuis l’interface d’administration étant prioritaire, il fallait traiter les deux emplacements.

Dans une valeur directement inscrite dans le fichier Compose et soumise à interpolation, chaque caractère `$` de l’empreinte est doublé. Dans le fichier JSON et dans la valeur reçue par le conteneur, il doit rester simple.

Pour contrôler le résultat sur chaque nœud sans afficher l’empreinte, exécuter le bloc suivant.

```bash
sudo python3 - <<'PY'
import json, subprocess
from pathlib import Path
c = json.loads(subprocess.check_output(["docker", "inspect", "vaultwarden"]))[0]
env = dict(v.split("=", 1) for v in c["Config"]["Env"] if "=" in v)
a = env.get("ADMIN_TOKEN", "")
b = json.loads(Path("/vw-data/config.json").read_text()).get("admin_token")
if not a.startswith("$argon2id$") or a != b:
    raise SystemExit("Vérifier le format et la concordance des deux paramètres")
print("Argon2id présent et valeurs identiques sur ce serveur")
PY
```

Ce contrôle vérifie la configuration chargée. Tester ensuite une nouvelle connexion à l’interface d’administration. Une session déjà ouverte ne permet pas de vérifier le mot de passe.

Les sauvegardes antérieures à cette opération peuvent encore contenir l’ancienne valeur en clair. Les fichiers Compose contiennent également des paramètres de connexion à la base de données. Je traite donc les archives de configuration avec les mêmes précautions que les sauvegardes de la base.

---

[Retour au sommaire général](../README.md)
