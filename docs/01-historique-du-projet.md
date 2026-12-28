# Historique du projet

## Sommaire

- [Mars 2024 – Première installation de Vaultwarden](#premiere-installation)
- [Décembre 2024 – De la carte microSD à la machine virtuelle](#premiere-migration)
- [Février et mars 2025 – Mise en place de la haute disponibilité](#haute-disponibilite)
- [Juillet 2026 – Deux bases de données qui ne contiennent plus les mêmes informations](#divergence)
- [Décembre 2026 – Migration vers Proxmox et sécurisation des serveurs](#migration-proxmox)
- [Décembre 2026 – Mise à jour et personnalisation de Vaultwarden](#mise-a-jour)

<a id="premiere-installation"></a>

## Mars 2024 – Première installation de Vaultwarden

J’ai d’abord utilisé le gestionnaire de mots de passe intégré à Firefox avant de passer à Bitwarden. À l’époque, mon coffre était hébergé sur les serveurs de Bitwarden. En découvrant qu’il était possible d’héberger soi-même son gestionnaire de mots de passe, j’ai voulu tenter l’expérience.

J’avais à ma disposition un Raspberry Pi 4 que je pouvais entièrement dédier à cet usage. L’architecture ARM du Raspberry Pi me posait toutefois problème pour installer la version officielle du serveur Bitwarden. Je me suis donc tourné vers Vaultwarden, une implémentation du serveur compatible avec les applications Bitwarden. Je pouvais ainsi continuer à utiliser les mêmes applications sur mes appareils.

En mars 2024, j’ai installé Vaultwarden à mon domicile à l’aide de Docker et de Docker Compose. Les données étaient stockées dans une base SQLite, sur la carte microSD qui hébergeait également le système d’exploitation du Raspberry Pi.

Pour accéder au serveur depuis l’extérieur, j’avais fait le choix de le rendre accessible directement en IPv6. Cela m’évitait d’avoir à configurer une redirection de ports en IPv4. En contrepartie, il fallait disposer d’une connectivité IPv6 pour pouvoir joindre le serveur. J’utilisais alors un service de DNS dynamique afin de disposer d’un nom auquel me connecter.

Mon père et moi étions les deux seuls utilisateurs de l’instance.

<a id="premiere-migration"></a>

## Décembre 2024 – De la carte microSD à la machine virtuelle

J’avais pris soin de mettre en place une sauvegarde quotidienne de la base de données. Le seul problème, c’est que cette sauvegarde se trouvait sur la même carte microSD que la base de données elle-même.

Le 9 décembre 2024, à la suite d’une défaillance de la carte, le Raspberry Pi ne démarrait plus. J’ai eu la chance de pouvoir encore lire une partie de son contenu et d’y récupérer une sauvegarde. Si la carte avait été complètement illisible, j’aurais perdu à la fois la base et sa sauvegarde.

En octobre 2024, en changeant d’offre Internet, j’avais découvert que ma nouvelle box permettait de créer des machines virtuelles. J’en ai donc profité pour y créer une VM, installer Vaultwarden et restaurer la base de données à partir de la sauvegarde récupérée sur la carte.

Cette solution avait toutefois une limite que j’ai eu l’occasion de constater à plusieurs reprises. Que Vaultwarden soit installé sur le Raspberry Pi ou sur une machine virtuelle de ma box, une coupure de ma connexion Internet suffisait à rendre le serveur inaccessible depuis l’extérieur. Certaines de ces coupures ont duré jusqu’à deux semaines.

<a id="haute-disponibilite"></a>

## Février et mars 2025 – Mise en place de la haute disponibilité

À la suite de ces coupures, j’ai commencé à réfléchir à la possibilité d’héberger une seconde instance de Vaultwarden sur un autre site. Je souhaitais que mon père et moi puissions continuer à utiliser le service en cas de coupure à mon domicile, sans avoir à modifier l’adresse du serveur dans nos applications.

Après plusieurs échanges avec un ami sur la manière de mettre en place cette infrastructure, j’ai réutilisé le Raspberry Pi 4 qui hébergeait initialement Vaultwarden. Je l’ai entièrement réinstallé, cette fois-ci sur un SSD, puis déployé sur un second site disposant de sa propre connexion Internet.

Il restait à déterminer comment les deux instances allaient accéder aux données. Si j’avais conservé une seule base de données à mon domicile, le second serveur aurait lui aussi perdu l’accès aux coffres à la moindre coupure de ma connexion Internet.

Sur les conseils de cet ami, j’ai donc remplacé SQLite par MariaDB. Chaque instance de Vaultwarden dispose de sa propre base de données. La réplication étant bidirectionnelle, une modification effectuée sur le second serveur peut à son tour être répliquée vers le premier lorsque la liaison est rétablie.

Le 17 mars 2025, j’ai souscrit un VPS, une machine virtuelle hébergée dans un datacenter, afin de disposer d’un point d’entrée indépendant des deux sites. Je l’ai appelé `equilihost`, en associant l’idée d’équilibre entre les deux serveurs au terme anglais *host*.

J’y ai installé Caddy, notamment pour sa gestion automatique des certificats TLS. Caddy se charge de transmettre les requêtes des utilisateurs au serveur principal ou, en cas d’indisponibilité de celui-ci, au serveur secondaire. Je souhaitais également que les trois serveurs communiquent entre eux sur un réseau privé. J’ai utilisé WireGuard pour établir les liaisons VPN entre les sites.

Il m’arrivait aussi de ne plus pouvoir accéder à Vaultwarden alors que le serveur et ma connexion Internet fonctionnaient correctement. Le service de DNS dynamique que j’utilisais était parfois indisponible et les applications ne parvenaient alors plus à retrouver l’adresse du serveur. Le 25 mars 2025, j’ai acheté mon propre nom de domaine, dont j’avais besoin pour Vaultwarden et que je pouvais également utiliser pour d’autres services.

Une fois la haute disponibilité en place, j’ai commencé à proposer l’utilisation de mon instance à d’autres membres de ma famille ainsi qu’à quelques amis.

<a id="divergence"></a>

## Juillet 2026 – Deux bases de données qui ne contiennent plus les mêmes informations

Pendant un peu plus d’un an, l’infrastructure a relativement peu évolué. Je n’avais mis en place aucune supervision de la réplication MariaDB. Tant que je pouvais accéder à mon coffre et le synchroniser, je n’avais pas de raison particulière de suspecter un problème sur le second serveur.

En juillet 2026, je me suis rendu compte que certaines données présentes sur un serveur étaient absentes de l’autre. La réplication était interrompue depuis environ deux semaines. Entre-temps, les deux instances avaient continué à accepter des modifications.

La difficulté était de déterminer, pour chaque écart, quelles données conserver. En recopiant simplement la base du serveur principal sur le serveur secondaire, on aurait écrasé les modifications effectuées entre-temps sur ce dernier. Il a donc fallu comparer les deux bases et réconcilier les données avant de pouvoir reprendre le fonctionnement habituel.

Les journaux conservés ont permis de retrouver plusieurs erreurs de réplication. Je n’ai toutefois pas pu déterminer avec certitude quel événement avait provoqué l’interruption initiale.

Les 25 et 26 juillet, j’ai mis en place une supervision sur les deux serveurs. Chacun contrôle notamment l’état de sa réplication et la disponibilité du serveur distant. Je reçois un mail lorsqu’un incident est détecté, puis un second lorsque la situation est rétablie.

J’ai également ajouté des contrôles de cohérence. En effet, une fois la réplication rétablie, rien ne permettait de déduire du seul état des threads de réplication que tous les écarts antérieurs avaient été corrigés.

<a id="migration-proxmox"></a>

## Décembre 2026 – Migration vers Proxmox et sécurisation des serveurs

La possibilité de créer une machine virtuelle directement sur ma box m’avait bien dépanné lors de la panne du Raspberry Pi. Deux ans plus tard, je disposais de mon propre serveur de virtualisation sous Proxmox VE et j’avais assez peu de marge de manœuvre sur la VM hébergée par la box.

Le 15 décembre 2026, dans le cadre des travaux de sécurisation de l’infrastructure, j’ai migré l’instance principale de Vaultwarden vers une nouvelle machine virtuelle sous Proxmox. Je peux désormais intervenir sur l’hôte qui exécute la VM ou la déplacer vers une autre machine physique indépendamment de ma box. L’accès à Internet du site reste, lui, tributaire de cette dernière.

J’en ai également profité pour revoir le filtrage des flux réseau. L’objectif était de limiter les accès à chaque service aux seules machines qui en ont besoin, notamment pour les échanges entre les deux serveurs MariaDB.

J’avais initialement appelé les deux serveurs `bitwarden-master` et `bitwarden-slave`. Avec une réplication bidirectionnelle, ces noms prêtaient quelque peu à confusion. J’ai repris le thème de l’espace que j’utilisais déjà pour mes autres machines virtuelles. Le serveur principal s’appelle désormais `eclipse` et le Raspberry Pi `umbra`.

<a id="mise-a-jour"></a>

## Décembre 2026 – Mise à jour et personnalisation de Vaultwarden

Au début du projet, pour mettre à jour Vaultwarden, je récupérais l’image Docker portant le tag `latest` et je recréais le conteneur. Avec deux instances et des bases de données répliquées, j’ai dû m’intéresser de plus près aux modifications apportées par chaque version, en particulier à celles qui touchent à la structure des tables.

Le 22 décembre 2026, j’ai utilisé la troisième version de mon script de mise à jour pour passer de Vaultwarden 1.37.5 à 1.38.0. Cette version comportait treize nouvelles migrations SQL. J’ai donc placé le service en maintenance et arrêté les deux instances avant de sauvegarder les bases de données.

Avant de lancer la migration, j’ai restauré chacune des deux sauvegardes dans une instance MariaDB temporaire et isolée. J’ai ainsi pu vérifier que les deux sauvegardes étaient exploitables et comparer la liste des tables, le registre des migrations et le nombre de lignes de chaque table avec les bases de production.

La migration a ensuite été effectuée en premier sur `eclipse`. Une fois les modifications répliquées, j’ai pu poursuivre la mise à jour sur `umbra`, puis contrôler le fonctionnement des deux instances avant de rouvrir l’accès au service.

Au cours du même mois, j’ai personnalisé l’interface web et les modèles de mails afin de donner à l’ensemble du service une identité visuelle commune. Ces modifications ont également été prises en compte dans le script de mise à jour afin de pouvoir les conserver lors de la recréation des conteneurs.

J’ai enfin développé un outil me permettant de communiquer directement avec les utilisateurs de l’instance. Je m’en suis notamment servi à l’occasion de cette mise à jour pour leur demander de vérifier que leurs applications Bitwarden et leurs extensions de navigateur étaient à jour sur l’ensemble de leurs appareils.

Le 23 décembre, j’ai également revu la manière dont le mot de passe de l’interface d’administration était enregistré sur les deux serveurs. Il était jusqu’alors présent en clair dans la configuration de Vaultwarden. Chaque serveur dispose désormais de sa propre empreinte Argon2id.

---

[Retour au sommaire général](../README.md)
