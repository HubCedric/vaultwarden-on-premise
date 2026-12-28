# Axes d’amélioration

Je souhaite avant tout pouvoir laisser fonctionner cette infrastructure pendant plusieurs mois sans avoir à vérifier manuellement chaque serveur tous les jours. Pour les prochaines évolutions, je privilégie la détection des écarts entre les deux sites et la possibilité d’intervenir sans perdre de données.

## Sommaire

- [Évolutions réalisées](#evolutions-realisees)
- [Données et réplication](#donnees-et-replication)
- [Sécurisation des accès](#securisation-des-acces)
- [Simplification des interventions](#simplification-des-interventions)
- [Solutions étudiées et écartées](#solutions-etudiees-et-ecartees)

<a id="evolutions-realisees"></a>

## Évolutions réalisées

| Date | Évolution | Vérification réalisée |
|---|---|---|
| Février et mars 2025 | Déploiement d’une seconde instance sur un site distinct | Accès aux deux serveurs par le reverse proxy |
| 25 et 26 juillet 2026 | Supervision de la réplication et contrôles de cohérence | Alertes d’incident puis de rétablissement observées en exploitation |
| 15 décembre 2026 | Migration de l’instance principale vers Proxmox | Contrôles de l’accès et de la réplication après bascule |
| 22 décembre 2026 | Maintenance coordonnée et mise à jour des deux instances | Passage en 1.38.0 avec treize migrations SQL |
| Décembre 2026 | Personnalisation et centre de communication | Envoi d’une information aux utilisateurs après mise à jour |
| 23 décembre 2026 | Empreintes Argon2id sur les deux instances | Vérification de la configuration et de l’accès à l’administration |

<a id="donnees-et-replication"></a>

## Données et réplication

### Mieux contrôler les fichiers associés aux coffres

Les données présentes dans MariaDB et les fichiers stockés sous `/vw-data` ne suivent pas le même chemin. Avant de mettre en place une synchronisation des pièces jointes et des fichiers Send, je souhaite vérifier ce qui doit se passer si un fichier est ajouté sur un site puis supprimé sur l’autre pendant une interruption de la liaison.

Le test devra inclure la consultation d’une pièce jointe depuis le second serveur, mais aussi la suppression du fichier et le contrôle de son absence après rétablissement de la liaison. Une copie globale du répertoire mélangerait également des paramètres propres à chaque machine.

### Vérifier la rétention des journaux binaires

Lors de l’incident de juillet, MariaDB n’a pas retrouvé la position GTID demandée. Je souhaite rapprocher la durée de conservation effective des journaux du volume produit par chaque serveur et de la durée pendant laquelle un site peut rester isolé.

Sur chaque machine, relever les paramètres disponibles et la liste des fichiers effectivement conservés.

```bash
sudo mariadb -e "SHOW VARIABLES WHERE Variable_name IN ('expire_logs_days','binlog_expire_logs_seconds'); SHOW BINARY LOGS;"
```

L’objectif est de pouvoir estimer la marge disponible avant qu’un serveur resté hors ligne ne puisse plus récupérer les événements manquants.

### Approfondir les contrôles de sauvegarde

En décembre, j’ai restauré les deux exports SQL dans des instances isolées. Je souhaite rendre cette vérification plus régulière, y inclure les fichiers nécessaires au fonctionnement du service et contrôler l’accès aux archives chiffrées depuis un poste indépendant.

<a id="securisation-des-acces"></a>

## Sécurisation des accès

| Sujet | Travail envisagé | Point à vérifier |
|---|---|---|
| Comptes MariaDB | Identifier les connexions utilisant encore les entrées génériques et réduire les privilèges trop étendus | Tester application, migrations, réplication et tâches planifiées depuis leurs origines réelles |
| Secrets applicatifs | Séparer les paramètres de connexion sensibles du fichier Compose | Vérifier les droits de lecture, la recréation du conteneur et les copies de sauvegarde |
| HTTPS interne | Faire vérifier à Caddy l’identité de chaque serveur | Valider le renouvellement des certificats et le refus d’un certificat inattendu |
| Accès WireGuard | Réduire les interventions manuelles après changement du préfixe IPv6 | Contrôler les trois liaisons et les règles de filtrage correspondantes |

<a id="simplification-des-interventions"></a>

## Simplification des interventions

Sur `umbra`, la commande `docker-compose` et sur `eclipse`, la commande `docker compose` ne proposent pas exactement les mêmes options. Lors du changement de l’empreinte d’administration, le contrôle de la configuration s’est arrêté avant le déploiement sur `umbra`. Je souhaite harmoniser les environnements après avoir testé la recréation du conteneur et la conservation des données.

Pour l’outil de mise à jour, les prochaines évolutions concernent surtout l’import d’un reçu depuis le dialogue interactif, la vérification du titre initial de l’onglet et une présentation des erreurs qui indique clairement leur heure et la phase concernée. Le contrôle doit continuer à signaler une erreur applicative, même si le conteneur répond encore.

Je souhaite également vérifier le démarrage automatique de la VM `eclipse` après un redémarrage complet de l’hôte Proxmox, ainsi que le comportement de la machine physique au retour du courant. Le redémarrage réussi de la VM seule ne permet pas de valider ces deux points.

<a id="solutions-etudiees-et-ecartees"></a>

## Solutions étudiées et écartées

### Héberger les deux instances sur le même serveur physique

Deux VM auraient suffi pour tester des versions différentes de Vaultwarden ou intervenir séparément sur les systèmes invités. Une coupure de courant à mon domicile aurait toutefois rendu les deux instances indisponibles. J’ai donc conservé le Raspberry Pi sur un second site.

### Partager une base de données unique entre les sites

Cela aurait simplifié la gestion de la cohérence des données. En revanche, la perte de la liaison vers le site hébergeant cette base aurait également empêché l’autre instance d’y accéder. Je conserve donc une base sur chaque site et les contrôles associés à la réplication.

### Rendre le point d’entrée redondant

Un second reverse proxy impliquerait de prévoir comment les applications le rejoindraient en cas de panne du premier, puis de tester cette bascule indépendamment de celle de Vaultwarden. Compte tenu du nombre d’utilisateurs et des indisponibilités que je souhaitais couvrir en priorité, j’ai choisi de conserver un point d’entrée unique pour le moment.

---

[Retour au sommaire général](../README.md)
