# Incidents et retours d’expérience

Une erreur de synchronisation sur un téléphone, une page HTTP 503 et deux coffres dont le contenu diffère peuvent tous être signalés comme un problème d’accès à Vaultwarden. Les vérifications à effectuer sont pourtant assez différentes. J’ai regroupé ici les incidents qui m’ont amené à modifier l’infrastructure ou ma manière de l’exploiter.

## Sommaire

- [Décembre 2024 – Une sauvegarde sur le même support](#decembre-2024-une-sauvegarde-sur-le-meme-support)
- [Accès extérieur – Distinguer résolution de nom et connectivité](#acces-exterieur-distinguer-resolution-de-nom-et-connectivite)
- [Juillet 2026 – Divergence des bases MariaDB](#juillet)
- [Août 2026 – Les deux instances indisponibles](#aout-2026-les-deux-instances-indisponibles)
- [Septembre 2026 – Changement de préfixe IPv6](#septembre-2026-changement-de-prefixe-ipv6)
- [Décembre 2026 – Passage à Vaultwarden 1.38.0](#decembre-2026-passage-a-vaultwarden-1-38-0)

<a id="decembre-2024-une-sauvegarde-sur-le-meme-support"></a>

## Décembre 2024 – Une sauvegarde sur le même support

Le 9 décembre, le Raspberry Pi ne démarrait plus. Les erreurs concernaient le système de fichiers de la carte microSD. J’ai tenté de le réparer puis de lire la carte depuis un autre ordinateur.

Je disposais d’une sauvegarde quotidienne de la base SQLite, mais elle était sur la carte défaillante. J’ai pu en récupérer une copie et la restaurer sur une machine virtuelle. Si je n’avais récupéré que le système d’exploitation, j’aurais pu réinstaller Vaultwarden sans retrouver le contenu de ma base.

Lors de la remise en service du Raspberry Pi sur le second site, j’ai installé le système sur un SSD. Pour les opérations impliquant une modification de la base, je vérifie aussi que je dispose d’une copie exploitable en dehors des deux serveurs. La [procédure de vérification des sauvegardes](05-exploitation-et-maintenance.md#sauvegardes) reprend les contrôles réalisés en décembre 2026.

<a id="acces-exterieur-distinguer-resolution-de-nom-et-connectivite"></a>

## Accès extérieur – Distinguer résolution de nom et connectivité

Au début du projet, le service de DNS dynamique que j’utilisais était parfois indisponible. Le serveur pouvait être en fonctionnement chez moi et demeurer inaccessible depuis son nom habituel. Par ailleurs, l’accès direct en IPv6 supposait que le réseau utilisé par l’appareil permette lui aussi de joindre cette adresse.

J’ai rencontré un autre cas de figure lors des coupures de ma connexion Internet. Même en connaissant l’adresse exacte du serveur, il était alors impossible de le joindre depuis l’extérieur. L’achat de mon nom de domaine et la mise en place d’un second site répondaient donc à deux besoins distincts.

Aujourd’hui, lorsque le site est inaccessible, je commence par vérifier la résolution du nom et l’accès HTTPS depuis le poste concerné.

```bash
dig +short A vaultwarden.example.com
dig +short AAAA vaultwarden.example.com
curl -sS --max-time 10 -o /dev/null -w 'HTTP %{http_code}\n' \
    https://vaultwarden.example.com/alive
```

Comparer les réponses DNS avec les enregistrements attendus. L’absence d’une famille d’adresses n’est significative que si un enregistrement de ce type est prévu. Si Caddy répond mais ne peut pas transmettre la requête, tester séparément les instances depuis `equilihost`.

<a id="juillet"></a>

## Juillet 2026 – Divergence des bases MariaDB

La difficulté principale de cet incident était que le service continuait à fonctionner. Comme les deux instances acceptaient des écritures, chaque bascule risquait de rendre visibles des données différentes. Je ne disposais à l’époque d’aucune alerte sur l’état de la réplication.

### Reconstitution à partir des journaux

J’estime que la réplication a été interrompue pendant environ deux semaines. Les journaux d’`umbra` permettent de dater plusieurs erreurs, sans établir le moment précis où les premières données ont divergé.

| Date | Observation | Interprétation |
|---|---|---|
| 7 et 15 juillet | Erreurs de connexion 2003 au démarrage | MariaDB peut tenter de contacter le site distant avant que le tunnel soit utilisable |
| 16 juillet, 10 h 17 | Erreur 1236 lors de la lecture du journal binaire | Le fichier demandé est introuvable dans l’index |
| 16 juillet, 11 h 55 | Position GTID demandée introuvable dans les journaux disponibles | Impossible de reprendre à la position demandée avec les fichiers disponibles à ce moment |
| 16 juillet, 12 h 39 | Erreur 1677 sur `devices` | MariaDB ne parvient pas à convertir une colonne lors de l’application d’un événement |
| 23 et 25 juillet | Erreurs de conversion sur d’autres tables | L’analyse doit être étendue au-delà de la seule table `devices` |

Deux extraits du 16 juillet illustrent la différence entre les erreurs de lecture et d’application.

```text
10:17:31  Slave I/O: Got fatal error 1236 from master when reading data from binary log
12:39:37  Slave SQL: Column 0 of table 'vaultwarden.devices' cannot be converted from type 'varchar(144 octets)' to type 'text'
```

Une purge antérieure des journaux pourrait expliquer l’absence de la position recherchée. Une interruption réseau peut également expliquer les erreurs de connexion. Aucun de ces éléments ne permet à lui seul d’établir ce qui a initialement arrêté la réplication. Une partie des traces correspond aussi à la période de remise en état.

### Pourquoi ne pas recopier une base sur l’autre ?

Le 25 juillet, le premier rapport de la soirée proposait des corrections dans les deux sens. Les colonnes indiquent ici la destination des corrections proposées, à l’époque où l’instance principale était encore hébergée sur ma box.

| Table | Vers le serveur principal | Vers le serveur secondaire |
|---|---:|---:|
| `users` | 1 | 4 |
| `folders` | 0 | 0 |
| `devices` | 0 | 19 |
| `ciphers` | 0 | 48 |
| `folders_ciphers` | 0 | 38 associations |

La première ligne résume assez bien le problème. En prenant systématiquement le serveur principal comme référence, on aurait ignoré une correction à effectuer dans l’autre sens. Les 38 associations entre dossiers et éléments de coffre ne correspondent pas non plus à 38 mots de passe supplémentaires.

L’outil de comparaison travaillait sur des bases temporaires et produisait un rapport ainsi que des fichiers SQL distincts pour chaque destination. La génération du rapport ne modifiait pas les bases de production. Il fallait encore examiner les corrections proposées et réconcilier les données.

À 21 h 44, le second rapport ne proposait plus aucune correction sur ces cinq tables. Ce résultat porte uniquement sur les tables et les critères de comparaison du rapport.

### Mesures prises

Les 25 et 26 juillet, j’ai mis en place la supervision croisée et les notifications d’incident et de rétablissement. J’ai également ajouté des comparaisons de données et prévu la possibilité de suspendre l’instance secondaire sous certaines conditions.

Si je rencontre de nouveau une erreur SQL persistante, je conserve les positions des deux serveurs et les messages complets avant toute tentative de reprise. Si les deux bases risquent de continuer à diverger, je suspends les écritures sur les deux instances. Sauter l’événement en erreur ferait disparaître une partie des éléments nécessaires au diagnostic et pourrait laisser une modification inappliquée.

<a id="aout-2026-les-deux-instances-indisponibles"></a>

## Août 2026 – Les deux instances indisponibles

Le 5 août, le serveur principal était injoignable depuis `equilihost` lorsque deux coupures électriques ont touché le second site. Caddy a renvoyé une erreur HTTP 503. Le second serveur ne pouvait prendre le relais que si le chemin réseau jusqu’à lui et son alimentation étaient tous les deux opérationnels.

Le 10 août, une revue du filtrage sur l’ancien serveur principal a conduit à autoriser le trafic WireGuard sur le port UDP 51820. Le serveur était de nouveau joignable après cette intervention.

Depuis, lorsque je vérifie le fonctionnement de l’infrastructure, j’interroge séparément les deux serveurs depuis `equilihost`. Une seule réponse positive sur l’adresse publique aurait pu masquer l’indisponibilité du serveur prioritaire.

<a id="septembre-2026-changement-de-prefixe-ipv6"></a>

## Septembre 2026 – Changement de préfixe IPv6

Le 3 septembre, à la suite d’une coupure fibre, le préfixe IPv6 de mon domicile a changé. L’adresse WireGuard de l’instance principale était toujours `10.0.0.1`, mais son adresse de transport avait changé. La liaison directe entre les sites et la réplication ont été interrompues pendant environ quinze heures.

Après rétablissement de la liaison et reprise de la réplication, trois écarts ont été corrigés dans la table `devices`. Lors d’un changement d’adresse publique, je contrôle désormais à la fois l’adresse utilisée par le pair, les règles de filtrage et la date du dernier échange WireGuard. Je vérifie ensuite les deux sens de réplication.

<a id="decembre-2026-passage-a-vaultwarden-1-38-0"></a>

## Décembre 2026 – Passage à Vaultwarden 1.38.0

Plusieurs difficultés rencontrées pendant cette intervention concernaient les outils qui entourent Vaultwarden. Il a fallu identifier à quelle étape chacun d’eux s’était arrêté.

### Préparation de l’interface et des mails

Deux nouveaux modèles étaient nécessaires pour l’envoi d’un code de vérification. La première génération a été bloquée par un contrôle du contenu attendu. Le fichier JavaScript principal contenait également trois occurrences du titre que je souhaitais personnaliser. Ces deux anomalies ont été détectées pendant la préparation, avant l’arrêt de la production.

J’ai vérifié les variables des modèles, comparé les aperçus des deux serveurs et identifié le contexte du titre dans le code de navigation. Les détails figurent dans le chapitre [Personnalisation](07-personnalisation.md).

### Échange des reçus

Après sauvegarde, plusieurs collages du reçu JSON ont été refusés. Le message `Expecting value: line 1 column 1` indiquait une erreur de lecture de la saisie. Il ne permettait pas de savoir pourquoi un objet apparemment complet à l’écran n’avait pas été accepté.

J’ai interrompu le dialogue et utilisé la possibilité de fournir le reçu dans un fichier. La migration a ensuite pu se poursuivre sur `eclipse` puis sur `umbra`. L’état `applied` et l’arrêt du conteneur après migration correspondaient au fonctionnement prévu.

### Finalisation sur eclipse

Pendant la finalisation, le contrôle des logs a relevé plusieurs erreurs identiques.

```text
thread 'rocket-worker-thread' panicked at 'unexpected polling after handshake'
```

Le conteneur était toujours en fonctionnement, sans redémarrage, et la réplication était à jour. Aucun nouveau message correspondant au filtre d’erreur n’apparaissait sur la période examinée après 20 h 50 UTC. J’ai pu finaliser l’opération. L’origine de ces erreurs reste à établir. Un contrôle de santé positif ne permet pas de savoir si les requêtes concernées ont toutes abouti.

---

[Retour au sommaire général](../README.md)
