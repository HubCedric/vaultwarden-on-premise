# Automatisation et outils d’administration

À l’origine, pour mettre à jour Vaultwarden, je récupérais la dernière image disponible et je recréais le conteneur. Cette opération est devenue plus délicate le jour où j’ai eu deux instances à mettre à jour. Je pouvais désormais arrêter un serveur sans interrompre systématiquement le service, mais le démarrage de la nouvelle version pouvait également modifier une base de données utilisée indirectement par l’ancienne.

J’ai donc fait évoluer l’outil de mise à jour afin qu’il détermine quelles opérations peuvent être réalisées localement et à quel moment je dois intervenir sur les trois serveurs.

## Sommaire

- [Répartition des outils](#repartition-des-outils)
- [Analyse des versions](#analyse-des-versions)
- [Préparation hors production](#preparation-hors-production)
- [Coordination des deux serveurs](#coordination-des-deux-serveurs)
- [Sauvegarde et retour à la version précédente](#sauvegarde-et-retour-a-la-version-precedente)
- [Reprise après interruption](#reprise)
- [Maintenance publique](#maintenance-publique)

<a id="repartition-des-outils"></a>

## Répartition des outils

| Outil | Exécution | Fonction |
|---|---|---|
| `update_vaultwarden.sh` | Sur chaque serveur applicatif | Point d’entrée de l’outil Python de mise à jour |
| `prepare_sends_mail.py` | Sur chaque serveur applicatif | Préparation et installation des modèles de vérification des partages |
| `vaultwarden-maintenance` | Sur `equilihost` | Modification temporaire du site servi par Caddy |
| `vaultwarden-replication-monitor` | Sur les deux serveurs applicatifs | Détection des incidents et notifications |
| `vaultwarden-daily-consistency` | Sur les deux serveurs applicatifs | Comptage des lignes sur les bases locale et distante |
| `vaultwarden-weekly-reconcile` | Sur `umbra` | Comparaison détaillée et production de rapports |
| Centre de communication | Sur `eclipse` | Préparation, test et suivi des envois aux utilisateurs |

Les tâches périodiques et leurs résultats sont détaillés dans le chapitre [Supervision et cohérence](04-supervision-et-coherence.md). Pour une intervention sur les serveurs, suivre la [procédure de maintenance](05-exploitation-et-maintenance.md).

<a id="analyse-des-versions"></a>

## Analyse des versions

La version 3.1 de l’outil compare les fichiers du projet Vaultwarden entre la version installée et celle demandée. Pour les mails, il conserve également la dernière version de référence dont j’ai validé les modèles. Cette distinction permet de retrouver un changement de modèle encore en attente de vérification après la mise à jour de l’application.

La comparaison porte notamment sur les migrations MySQL utilisées avec MariaDB, le fichier `src/db/schema.rs`, les modèles de mails, le code d’envoi et les paramètres de configuration. L’ajout d’une migration, sa suppression ou la modification d’un fichier de migration existant nécessitent un examen. Une modification inattendue d’une ancienne migration peut bloquer la préparation.

```mermaid
flowchart TD
    A["Analyser les versions et préparer l’image"] --> B{"Contrôles satisfaits ?"}
    B -->|Non| C["Interrompre avant l’arrêt du service"]
    B -->|Oui| D{"Évolution SQL ou maintenance imposée ?"}
    D -->|Non| E["Mettre à jour un serveur à la fois"]
    D -->|Oui| F["Préparer les deux serveurs et activer le 503"]
    F --> G["Arrêter les deux instances et sauvegarder"]
    G --> H["Migrer eclipse puis contrôler umbra"]
    H --> I["Activer et tester les deux instances"]
    I --> J["Rouvrir le service puis finaliser"]
```

Le mode `ROLLING` reste soumis à la revue des changements entre versions. Deux versions peuvent partager la même structure SQL et avoir des comportements différents. Je peux imposer une maintenance coordonnée avec `--force-maintenance`.

<a id="preparation-hors-production"></a>

## Préparation hors production

Pour récupérer les fichiers du nouveau Web Vault, le script crée un conteneur temporaire à partir de l’image cible, sans réseau et sans le démarrer. Il peut ainsi extraire les fichiers avec Docker sans démarrer une seconde application sur la base de production.

Il applique les corrections sur les fichiers extraits, contrôle les ressources et compare les empreintes des modèles locaux avant et après préparation. Une modification imprévue du format d’un fichier peut donc être détectée alors que l’ancienne version répond encore aux utilisateurs.

Lors de la recréation, les fichiers préparés sont copiés dans le nouveau conteneur avant son démarrage. Cette étape évite que la première requête soit servie avec une partie seulement des personnalisations.

<a id="coordination-des-deux-serveurs"></a>

## Coordination des deux serveurs

Les deux outils fonctionnent indépendamment. Je ne donne pas au script d’`eclipse` un accès SSH d’administration à `umbra`. À certaines étapes, je transmets un reçu JSON produit par le serveur qui vient de terminer son opération.

| Reçu | Produit sur | Utilisé sur | Vérification recherchée |
|---|---|---|---|
| `backed-up-umbra.json` | umbra | eclipse | Le second nœud a atteint la phase de sauvegarde |
| `applied-eclipse.json` | eclipse | umbra | Le schéma et les migrations attendus sont parvenus au second nœud |
| `applied-umbra.json` | umbra | eclipse | Le second nœud a terminé son application |

Le reçu contient notamment le nom du serveur, les versions de départ et d’arrivée, la phase atteinte, une empreinte de la structure SQL, le registre des migrations et les positions GTID. Le contrôle porte sur la cohérence de ces valeurs avec l’état attendu. Le reçu n’atteste ni de l’existence d’une copie externe ni du succès d’un test de restauration.

En mode interactif, un reçu doit tenir sur une seule ligne. En mode explicite, l’option `--peer-receipt` permet de fournir le chemin d’un fichier transféré au préalable. Conserver les fichiers d’origine, notamment lorsqu’une session SSH est interrompue.

<a id="sauvegarde-et-retour-a-la-version-precedente"></a>

## Sauvegarde et retour à la version précédente

Chaque nœud crée un répertoire daté sous `/opt/vaultwarden/backups/`. Les éléments suivants sont présents dans les sauvegardes réalisées lors du passage en 1.38.0.

| Fichier | Utilisation |
|---|---|
| `database.sql.gz` | Export logique de la base |
| `db-state.json` | État SQL relevé au moment de la sauvegarde |
| `docker-compose.yml` et `old-image-id` | Configuration et identification de l’image précédente |
| `files.tar.gz` | Fichiers locaux sauvegardés par l’outil |
| `web-vault.tar.gz` | Copie de l’interface personnalisée |
| `SHA256SUMS` | Vérification de l’intégrité des fichiers |

En mode local, un échec peut permettre de redémarrer l’ancien conteneur ou de le recréer si les contrôles de l’état initial sont toujours satisfaits. Une écriture effectuée sur l’autre serveur peut suffire à modifier les positions GTID et à empêcher ce retour automatique.

Pendant une migration SQL, remettre l’ancienne image Docker ne rétablit pas les tables dans leur état initial. Le script ne réimporte donc jamais automatiquement le dump SQL.

<a id="reprise"></a>

## Reprise après interruption

Une fois le processus précédent terminé, interroger l’état enregistré sur chaque serveur. Renseigner la même version cible que lors du lancement initial.

```bash
read -r -p 'Version cible de l’intervention : ' VERSION
sudo /opt/update_vaultwarden-v3/update_vaultwarden.sh "$VERSION" --status
sudo tail -n 40 /var/log/update_vaultwarden_v3.log
```

| Phase | Ce que je vérifie avant de poursuivre |
|---|---|
| `prepared` | Préparation disponible, ancienne instance encore en service |
| `quiesced` | Arrêt des deux instances et maintien du 503 |
| `backed-up` | Sauvegardes, copies indépendantes et reçu du pair |
| `applied` | Migration effectuée, conteneur volontairement arrêté |
| `activated` | Instance en fonctionnement, contrôles et remise en ligne à terminer |
| `finished` | Intervention terminée, supervision et accès public à contrôler |

Après une interruption à une confirmation, relancer la commande interactive initiale avec la même cible. Pour une phase intermédiaire telle que `applying` ou `committing`, examiner d’abord le journal, les conteneurs et l’état SQL. Le script refuse de reprendre aveuglément une modification interrompue. Ne pas effacer l’état local pour contourner ce refus.

<a id="maintenance-publique"></a>

## Maintenance publique

Sur `equilihost`, l’outil vérifie que le site attendu peut être identifié sans ambiguïté dans le Caddyfile. Il valide la configuration normale et la variante de maintenance. Lors du changement, il conserve la configuration précédente et vérifie ensuite le code HTTP réellement renvoyé.

Lors de la réouverture, les deux instances doivent répondre sur `/alive`. Si le retour à la configuration normale échoue, vérifier immédiatement le code public et l’état indiqué par `vaultwarden-maintenance status` avant de reprendre une autre opération.

---

[Retour au sommaire général](../README.md)
