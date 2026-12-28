# Vaultwarden - Haute disponibilité

[![Vaultwarden](https://img.shields.io/badge/Vaultwarden-self--hosted-175DDC?logo=bitwarden&logoColor=white)](https://github.com/dani-garcia/vaultwarden)
[![Caddy](https://img.shields.io/badge/Caddy-reverse%20proxy-1F88C0?logo=caddy&logoColor=white)](https://caddyserver.com/)
[![MariaDB](https://img.shields.io/badge/MariaDB-réplication-003545?logo=mariadb&logoColor=white)](https://mariadb.org/)
[![Docker](https://img.shields.io/badge/Docker-container-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![WireGuard](https://img.shields.io/badge/WireGuard-VPN-88171A?logo=wireguard&logoColor=white)](https://www.wireguard.com/)
[![Bash](https://img.shields.io/badge/Bash-automatisation-4EAA25?logo=gnubash&logoColor=white)](https://www.gnu.org/software/bash/)
[![Python](https://img.shields.io/badge/Python-outils-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Proxmox](https://img.shields.io/badge/Proxmox-VE-E57000?logo=proxmox&logoColor=white)](https://www.proxmox.com/)
[![Linux](https://img.shields.io/badge/Linux-infrastructure-FCC624?logo=linux&logoColor=black)](https://www.kernel.org/)
[![Documentation](https://img.shields.io/badge/documentation-français-0055A4)](docs/02-architecture.md)

Depuis mars 2024, j’héberge moi-même mon gestionnaire de mots de passe. J'utilise la solution Bitwarden, donc application mobile et extension pour navigateur, en revanche le serveur utilise Vaultwarden. 

Bitwarden permet également d'auto héberger son application, alors pourquoi avoir décidé d'utiliser une solution alternative ? En réalité, les serveurs que j'utilisais au départ (et même encore aujourd'hui) utilisaient une architecture de processeur qui n'était pas compatible avec les solutions officielles de Bitwarden, d'où l'intérêt d'avoir basculé vers Vaultwarden qui lui est compatible.

Vaultwarden fonctionne a peu près de la même manière que Bitwarden pour l'utilisateur final, la seule différence c'est le style du coffre web et les logos qui diffèrent. Cela dit, il est tout à fait possible de modifier cela à notre guise, c'est un des gros avantages de l'auto hébergement d'applications open-source.

La seule différence se situe au niveau serveur. J'ignore comment fonctionne Bitwarden au niveau applicatif et maintien en condition opérationnel côté serveur, mais il est très probable qu'il y ait des différences de fonctionnement interne avec Vaultwarden.

Au départ, mon papa et moi-même utilisions une instance installée sur un Raspberry Pi, qui se trouvait à mon domicile. Pour synchroniser ses mots de passe depuis chez lui, mon papa dépendait donc de ma connexion Internet, au même titre que moi-même en étant en dehors de chez moi par exemple.

De nombreuses difficultés ont été rencontrées, notamment une carte SD qui a cessé de fonctionner, ou plus pénible des coupures internet. Certaines coupures ont duré jusqu’à deux semaines. J’ai donc cherché à rendre le service disponible depuis un autre site, sans que les utilisateurs aient à modifier quoi que ce soit sur leurs appareils, afin de pouvoir répondre aux problématiques de coupures réseau, coupure électrique et risque physique d'un site.

## Comment fonctionne l'infrastructure mise en place ?

J’utilise aujourd’hui trois serveurs, chacun hébergé sur un site différent.

```mermaid
flowchart TD
    U["Téléphone, ordinateur ou navigateur"] --> P["equilihost · Point d’entrée"]
    P -->|En temps normal| E["eclipse · À mon domicile"]
    P -.->|En cas de coupure| S["umbra · Sur le second site"]
    E <-->|Réplication des bases de données| S
```

Quand j’enregistre un nouveau mot de passe sur mon téléphone, l’application contacte `vaultwarden.example.com`. C’est `equilihost` qui reçoit la demande. Le logiciel Caddy, installé sur ce serveur, la transmet en priorité à `eclipse`, une machine virtuelle que j’héberge à mon domicile.

Si Caddy ne parvient plus à joindre cette machine, il peut transmettre les nouvelles demandes à `umbra`. Il s’agit du Raspberry Pi des débuts du projet, désormais équipé d’un SSD et hébergé sur un autre site. Il dispose de sa propre connexion Internet et de sa propre base de données.

Les deux serveurs se transmettent les modifications enregistrées dans leurs bases respectives. C’est ce qu’on appelle la **réplication**. Les échanges entre les trois sites passent par un réseau privé WireGuard.

## Une surveillance accrue malgré un service en apparence fonctionnel

En juillet 2026, j’ai pu continuer à utiliser mon coffre alors que les bases de données avaient cessé de se synchroniser. La page de connexion s’affichait normalement. C’est en comparant les données des deux serveurs que j’ai mesuré l’étendue du problème.

Depuis, chaque serveur surveille également l’autre. Je reçois une notification lorsqu’un incident est détecté, puis une seconde lorsque le fonctionnement revient à la normale.

Cette architecture a ses limites. Une modification récente peut manquer au moment d’une bascule. Les fichiers joints aux éléments du coffre restent sur le serveur qui les a reçus. Enfin, si `equilihost` devient indisponible, l’accès public est interrompu, même lorsque les deux autres serveurs fonctionnent.

## Documentation

| Chapitre | Contenu |
|---|---|
| [01 · Historique du projet](docs/01-historique-du-projet.md) | Du premier Raspberry Pi à la migration vers Proxmox |
| [02 · Architecture](docs/02-architecture.md) | Sites, réseau, Caddy, Docker, données et réplication |
| [03 · Sécurisation](docs/03-securisation.md) | Accès SSH, filtrage, comptes MariaDB et administration |
| [04 · Supervision et cohérence](docs/04-supervision-et-coherence.md) | Alertes, contrôles croisés et comparaison des données |
| [05 · Exploitation et maintenance](docs/05-exploitation-et-maintenance.md) | Contrôles, redémarrage, sauvegardes et mise à jour des deux instances |
| [06 · Automatisation](docs/06-automatisation.md) | Fonctionnement des scripts et traitement des interruptions |
| [07 · Personnalisation](docs/07-personnalisation.md) | Interface web, notifications et communications aux utilisateurs |
| [08 · Incidents et retours d’expérience](docs/08-incidents-et-retours-experience.md) | Diagnostic, réconciliation des données et décisions prises |
| [09 · Axes d’amélioration](docs/09-axes-amelioration.md) | Évolutions réalisées, travaux envisagés et choix écartés |

**Dernière actualisation le 24 décembre 2026** · Vaultwarden `1.38.0` · Web Vault `2026.11.5`

| Outil d’exploitation | eclipse | umbra |
|---|---|---|
| Docker Compose | `2.26.1` | `1.29.2` |
| Mise à jour de Vaultwarden | V3.1 interactive | V3.1 interactive |
