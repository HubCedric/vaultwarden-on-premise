# Supervision et contrôle de la cohérence des données

Lorsque j’ai mis en place la réplication, je pouvais vérifier son fonctionnement en me connectant aux deux serveurs. Encore fallait-il penser à le faire. En juillet 2026, pendant près de deux semaines, aucune alerte ne m’a signalé que les bases avaient cessé de se synchroniser.

J’ai depuis automatisé plusieurs contrôles. Leur fréquence dépend de ce que je cherche à détecter. Quelques secondes suffisent pour interroger l’état de MariaDB. Comparer les données des deux bases est une opération plus longue, pendant laquelle un utilisateur peut également modifier son coffre.

## Sommaire

- [Planification des contrôles](#planification-des-controles)
- [Supervision croisée](#supervision-croisee)
- [Lecture d’une notification](#lecture-dune-notification)
- [Mise en sécurité du serveur secondaire](#mise-en-securite-du-serveur-secondaire)
- [Comparaison des données](#comparaison-des-donnees)
- [Maintenance planifiée](#maintenance-planifiee)

<a id="planification-des-controles"></a>

## Planification des contrôles

| Unité systemd | Serveurs | Contrôle |
|---|---|---|
| `vaultwarden-replication-monitor.timer` | Les deux | État du conteneur local et réplication dans les deux sens, environ toutes les cinq minutes |
| `vaultwarden-daily-consistency.timer` | Les deux | Comparaison quotidienne du nombre de lignes des tables sélectionnées |
| `vaultwarden-weekly-reconcile.timer` | `umbra` | Comparaison plus détaillée des données entre les deux bases |

J’ai conservé le nom historique `weekly-reconcile`. Pour connaître la périodicité effective, consulter le calendrier chargé sur `umbra`. Lancer la comparaison depuis une seule machine suffit puisqu’elle interroge les deux bases.

```bash
systemctl list-timers --all 'vaultwarden-*' --no-pager
systemctl show vaultwarden-weekly-reconcile.timer -p TimersCalendar -p NextElapseUSecRealtime
```

Un timer actif indique que la prochaine exécution est planifiée. Pour contrôler le résultat de la précédente, consulter le service associé.

```bash
systemctl show vaultwarden-replication-monitor.service \
    -p Result -p ExecMainStatus -p ExecMainExitTimestamp
sudo journalctl -u vaultwarden-replication-monitor.service --since today --no-pager
```

Après une exécution ponctuelle, il est normal que le service ait terminé son travail et soit inactif entre deux contrôles.

<a id="supervision-croisee"></a>

## Supervision croisée

Sur `eclipse`, le script interroge MariaDB en local puis contacte `umbra` via WireGuard. Sur `umbra`, il effectue le contrôle inverse. Si `eclipse` est complètement éteint, c’est donc `umbra` qui peut encore m’adresser une alerte.

Le script vérifie notamment l’identité de la source de réplication, le fonctionnement des threads d’entrée-sortie et SQL, les erreurs signalées, la position GTID reçue et le retard annoncé. Il contrôle également l’état du conteneur local, son état de santé et l’évolution du nombre de redémarrages.

Une valeur `NULL` dans `Seconds_Behind_Master` indique que le retard ne peut pas être déterminé. La traiter comme un retard nul masquerait justement le cas où le serveur ne parvient plus à contacter son pair.

<a id="lecture-dune-notification"></a>

## Lecture d’une notification

Pendant le redémarrage d’`eclipse` du 23 décembre, le contrôle d’`umbra` s’est exécuté à 00 h 18 min 10 s. Le message contenait les informations suivantes.

```text
Master_Host: 10.0.0.1
Slave_IO_Running: Connecting
Slave_SQL_Running: Yes
Seconds_Behind_Master: NULL
Last_IO_Errno: 2003
Last_SQL_Errno: 0
```

Le thread chargé de lire le journal distant tentait de se reconnecter. Celui chargé d’appliquer les événements déjà reçus fonctionnait toujours. Dans le même temps, le conteneur d’`umbra` était en bonne santé.

À 00 h 23 min 06 s, j’ai reçu la notification de rétablissement. Les 296 secondes indiquées dans le mail correspondent à l’intervalle entre les deux constats. Le serveur pouvait déjà être disponible plusieurs minutes avant le second contrôle.

Pour analyser une alerte, commencer par identifier **la machine qui effectue le contrôle** et **celle qu’elle essaie de joindre**. Vérifier ensuite si l’anomalie est également visible depuis l’autre site. Une erreur de connexion depuis un seul serveur peut provenir de la liaison entre les sites.

<a id="mise-en-securite-du-serveur-secondaire"></a>

## Mise en sécurité du serveur secondaire

Le script de supervision comporte une option d’arrêt du conteneur secondaire. Elle permet de limiter les écritures sur une instance dont la base risque de diverger. Ce choix a une contrepartie immédiate. Si le serveur principal est déjà indisponible, arrêter le second interrompt également le dernier accès au service.

Le comportement dépend du rôle du serveur, de l’option `ALLOW_SAFETY_STOP` et des seuils configurés. Le script distingue les erreurs d’entrée-sortie ou SQL susceptibles de déclencher une action immédiate des anomalies soumises à un nombre d’échecs consécutifs. Lorsqu’il arrête lui-même le conteneur, il en conserve une trace.

Ne pas déduire d’un mail d’alerte que le conteneur a été arrêté. Vérifier le champ indiquant l’action de sécurité, le journal du service et l’état Docker. Lors du redémarrage du 23 décembre, aucune action de sécurité n’a été effectuée.

<a id="comparaison-des-donnees"></a>

## Comparaison des données

La première vérification consiste à compter les lignes des tables sélectionnées sur chacun des serveurs. Pour reproduire le principe sur quelques tables, exécuter la même requête sur les deux nœuds.

```bash
sudo mariadb vaultwarden <<'SQL'
SELECT 'users' AS table_name, COUNT(*) AS total FROM users
UNION ALL SELECT 'devices', COUNT(*) FROM devices
UNION ALL SELECT 'ciphers', COUNT(*) FROM ciphers;
SQL
```

Si un utilisateur ajoute une entrée entre les deux lectures, un écart temporaire est possible. À l’inverse, la modification du contenu d’une entrée existante ne change pas le nombre de lignes. C’est pourquoi je complète le comptage par une comparaison plus détaillée.

Le traitement planifié de réconciliation analyse le premier rapport. Lorsqu’il relève des différences, il réalise un second passage pour voir si elles persistent. Les rapports permettent de cibler les enregistrements à examiner. La seule présence d’une ligne sur un serveur ne suffit pas à savoir si elle a été ajoutée sur celui-ci ou supprimée sur l’autre.

> [!WARNING]
> Conserver les rapports sur les serveurs et examiner l’origine des écarts avant toute correction. Une suppression légitime pourrait être annulée en recopiant systématiquement les lignes manquantes.

<a id="maintenance-planifiee"></a>

## Maintenance planifiée

Le fichier `/etc/vaultwarden-monitor/maintenance` indique qu’une intervention locale est en cours. Pendant une mise à jour coordonnée, l’outil suspend également les timers concernés et mémorise lesquels étaient actifs. Au retour en service, il doit rétablir cet état sur chaque serveur.

Le marqueur local n’a aucun effet sur la page présentée aux utilisateurs. La maintenance publique se commande séparément sur `equilihost`. Les étapes sont détaillées dans le [chapitre consacré à l’exploitation](05-exploitation-et-maintenance.md).

---

[Retour au sommaire général](../README.md)
