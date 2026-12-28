# Personnalisation du service

J’utilise les applications Bitwarden sur mes appareils, comme les autres utilisateurs de mon instance. Les éléments sur lesquels je peux intervenir directement sont principalement l’interface accessible depuis un navigateur et les mails envoyés par le serveur.

En décembre 2026, j’ai souhaité donner une identité commune à ces deux supports. J’en ai également profité pour développer un outil qui me permet de prévenir les utilisateurs lorsqu’une intervention les concerne.

## Sommaire

- [Interface web](#interface-web)
- [Notifications envoyées par Vaultwarden](#notifications-envoyees-par-vaultwarden)
- [Centre de communication](#centre-de-communication)

<a id="interface-web"></a>

## Interface web

Le Web Vault est fourni avec l’image Docker de Vaultwarden. Lorsque je remplace le conteneur, je récupère donc également la version de l’interface livrée avec la nouvelle image.

Les personnalisations concernent notamment les icônes affichées par le navigateur, le titre de l’onglet, certaines traductions françaises et un message d’information intégré à l’interface. Pour la version 2026.11.5, cinq traductions ont été corrigées. Lors de chaque adaptation, je conserve les variables utilisées pour insérer du contenu dans les messages.

### Pourquoi le titre changeait-il pendant le chargement ?

Après la mise à jour de décembre, le titre d’origine apparaissait encore brièvement dans l’onglet. Dès que la page de connexion s’affichait, le titre personnalisé prenait sa place.

Le navigateur lisait d’abord le titre présent dans `index.html`. Une fois chargée, l’application JavaScript mettait elle-même le titre à jour selon la page consultée. J’avais bien corrigé la seconde valeur. Il restait à modifier la première, qui comportait un attribut supplémentaire.

```html
<title page-title>Vaultwarden Web</title>
```

J’ai conservé l’attribut `page-title` en modifiant uniquement le contenu de la balise. Pour contrôler le titre initial sur chacun des serveurs, exécuter la commande suivante.

```bash
sudo docker exec vaultwarden cat /web-vault/index.html |
    grep -ioE '<title[^>]*>[^<]*</title>'
```

Vérifier ensuite le résultat dans une nouvelle fenêtre du navigateur, au chargement puis après apparition de la page de connexion. Cette seconde vérification permet de contrôler le comportement de l’application une fois le JavaScript exécuté.

### Conservation lors des mises à jour

Les noms des fichiers JavaScript changent avec les versions. Je récupère donc le fichier référencé par la nouvelle page d’accueil. Lors du passage à la version 1.38.0, l’ancien titre apparaissait à trois endroits dans le fichier principal. Deux de ces occurrences correspondaient à du texte affiché dans l’interface. Un remplacement global aurait également modifié ces mentions.

L’outil recherche le contexte utilisé par la navigation. Si celui-ci a changé, je préfère conserver temporairement la valeur livrée avec la version et examiner le nouveau fichier. La correction du titre HTML a été réalisée séparément lors de cette intervention.

<a id="notifications-envoyees-par-vaultwarden"></a>

## Notifications envoyées par Vaultwarden

Les notifications liées aux opérations sur les comptes sont générées à partir de modèles. Pour chaque message concerné, j’ai conservé une version HTML et une version texte. L’utilisateur doit notamment pouvoir lire un code de vérification même si son logiciel de messagerie ne charge aucune image.

Lors du passage en 1.38.0, deux nouveaux modèles étaient nécessaires pour l’accès à un partage protégé par un code envoyé par mail.

| Modèle | Contenu |
|---|---|
| `sends_otp.hbs` | Version texte |
| `sends_otp.html.hbs` | Version HTML |

Les deux modèles reprennent la variable `{{token}}`. Le serveur la remplace lors de l’envoi. Le texte du message précise l’usage du code et rappelle de ne pas le communiquer.

### Contrôler un nouveau modèle

Pour cette évolution, j’ai d’abord généré les aperçus sur les deux serveurs, sans installer les modèles en production.

```bash
sudo /opt/update_vaultwarden-v3/prepare_sends_mail.py
sudo sha256sum /opt/update_vaultwarden-v3/mail-preview/sends_otp.hbs \
    /opt/update_vaultwarden-v3/mail-preview/sends_otp.html.hbs
```

1. Lire les deux aperçus et comparer les variables avec celles utilisées par la nouvelle version.
2. Comparer les empreintes de chaque fichier entre les deux serveurs.
3. Pour une première installation uniquement, lancer `sudo /opt/update_vaultwarden-v3/prepare_sends_mail.py --install` après validation.
4. Relancer la préparation de la mise à jour puis tester la réception avec un partage de test.

Cet outil traite spécifiquement les deux modèles de vérification des partages. Après leur installation, les deux instances disposaient de 64 fichiers de modèles locaux. Des empreintes identiques permettent de confirmer la concordance des fichiers. Seul un envoi permet de contrôler le rendu et le remplacement des variables.

<a id="centre-de-communication"></a>

## Centre de communication

Les mails générés par Vaultwarden sont liés à une action particulière. Pour prévenir les utilisateurs d’une maintenance ou leur demander de vérifier la version de leur application, je souhaitais pouvoir rédiger moi-même un message en conservant la même présentation.

J’ai installé le centre de communication sur `eclipse`. L’interface écoute sur l’adresse locale `127.0.0.1`, sur le port 8085. Depuis mon poste, j’ouvre un tunnel SSH en utilisant mon alias de connexion habituel.

```bash
ssh -N -o ExitOnForwardFailure=yes -L 127.0.0.1:8085:127.0.0.1:8085 eclipse
```

Conserver le terminal ouvert, puis accéder à `http://127.0.0.1:8085` depuis le navigateur du poste. Une fois l’opération terminée, fermer la session de l’interface puis interrompre la commande SSH avec `Ctrl+C`.

### Préparer une communication

1. Sélectionner les destinataires et renseigner l’objet du mail. Le titre à l’intérieur du message est facultatif.
2. Rédiger le message, vérifier les éventuelles pièces jointes et afficher l’aperçu.
3. Utiliser l’envoi de test pour vérifier la réception sur l’adresse prévue à cet effet.
4. Relire le message reçu depuis un ordinateur et un téléphone. Vérifier notamment sa lisibilité lorsque les images sont désactivées.
5. Contrôler une dernière fois les destinataires avant de confirmer l’envoi réel.

L’outil vérifie de nouveau la sélection avant l’envoi. Si elle a changé, un nouvel aperçu est présenté. L’historique permet également de consulter le résultat par destinataire. En cas d’interruption, je le consulte avant toute nouvelle tentative afin d’éviter un double envoi.

À l’occasion de la mise à jour de décembre, j’ai utilisé cet outil pour demander aux utilisateurs de vérifier que leurs applications et extensions de navigateur étaient à jour. Le détail des treize migrations SQL n’avait, pour eux, aucune incidence sur la manipulation à effectuer.

---

[Retour au sommaire général](../README.md)
