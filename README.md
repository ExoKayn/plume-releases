<!-- Fichier produit par site/build.mjs depuis site/presentation.md (dépôt ecritoire) : ne pas modifier ici. -->

# Plume

![Capture de l’appli Plume](https://ecritoire-apps.pages.dev/img/plume.webp)

## Plume (français)

Un éditeur pour blogs Markdown. Tu écris en rendu direct, avec un aperçu dans le style de ton blog, puis tu publies en un clic : Plume commite tes articles et tes photos, les envoie et suit la mise en ligne.

- Blog de départ prêt à publier, onze styles au choix, sans compte ni connexion.
- Photos réduites et nettoyées (position GPS retirée), galerie, chanson du jour.
- Contrôles avant publication, publication programmée, historique des versions.
- Les notes envoyées depuis Carnet arrivent en brouillon.

**Télécharger** : [dernière version](https://github.com/ExoKayn/plume-releases/releases/latest)

### Installer

Chaque appli se télécharge sur sa page de versions : Windows (installateur `.exe`), macOS (le `.zip` « universal », pour puce Apple ou Intel) et Linux (`.AppImage`). Elles préviennent elles-mêmes quand une nouvelle version sort.

Les applis ne sont pas signées. Sous Windows, « Informations complémentaires » puis « Exécuter quand même ». Sous macOS, clic droit sur l'appli puis « Ouvrir » la première fois. Sous Linux, rendre l'AppImage exécutable.

Pour vérifier un téléchargement, chaque version joint `SHA256SUMS` et sa signature `SHA256SUMS.minisig`, à contrôler avec [minisign](https://jedisct1.github.io/minisign/) et cette clé publique :

    RWRr3yEw2x0Autuxi008DXo04D6FxgrPG+QVX+V09/AceQo7b62bpP/q

    minisign -Vm SHA256SUMS -P RWRr3yEw2x0Autuxi008DXo04D6FxgrPG+QVX+V09/AceQo7b62bpP/q

    sha256sum -c SHA256SUMS --ignore-missing

### Écritoire

Quatre applis de bureau pour écrire, chacune à sa place : Plume pour le blog, Encre pour le livre, Carnet pour le quotidien, Mémoire pour le TFE ou le mémoire. Elles se ressemblent, partagent leurs réglages et se passent des textes, mais chacune s'installe et fonctionne seule.

- [Encre](https://ecritoire-apps.pages.dev/#encre) : Un éditeur pour écrire un livre, chapitre par chapitre et scène par scène.
- [Carnet](https://ecritoire-apps.pages.dev/#carnet) : Un bullet journal : journal du jour, du mois, futur log, migration des tâches, collections, habitudes et humeur.
- [Mémoire](https://ecritoire-apps.pages.dev/#memoire) : Un éditeur pour écrire un TFE ou un mémoire.

[Site de la suite](https://ecritoire-apps.pages.dev/)

## Plume (English)

An editor for Markdown blogs. You write in a live view, with a preview in your blog's style, then publish in one click: Plume commits your posts and photos, pushes them and follows the deployment.

- Starter blog ready to publish, eleven styles to choose from, no account or sign-in.
- Photos resized and cleaned (GPS position removed), gallery, song of the day.
- Checks before publishing, scheduled posts, version history.
- Notes sent from Carnet arrive as drafts.

**Download**: [latest release](https://github.com/ExoKayn/plume-releases/releases/latest)

### Install

Each app is downloaded from its releases page: Windows (`.exe` installer), macOS (the “universal” `.zip`, for Apple silicon or Intel) and Linux (`.AppImage`). They tell you themselves when a new version is out.

The apps are not signed. On Windows, “More info” then “Run anyway”. On macOS, right-click the app then “Open” the first time. On Linux, make the AppImage executable.

To check a download, each release includes `SHA256SUMS` and its signature `SHA256SUMS.minisig`, to verify with [minisign](https://jedisct1.github.io/minisign/) and this public key:

    RWRr3yEw2x0Autuxi008DXo04D6FxgrPG+QVX+V09/AceQo7b62bpP/q

    minisign -Vm SHA256SUMS -P RWRr3yEw2x0Autuxi008DXo04D6FxgrPG+QVX+V09/AceQo7b62bpP/q

    sha256sum -c SHA256SUMS --ignore-missing

### Écritoire

Four desktop apps for writing, each in its place: Plume for the blog, Encre for the book, Carnet for everyday life, Mémoire for a thesis. They look alike, share their settings and pass texts to each other, but each one installs and works on its own.

- [Encre](https://ecritoire-apps.pages.dev/en/#encre): An editor for writing a book, chapter by chapter and scene by scene.
- [Carnet](https://ecritoire-apps.pages.dev/en/#carnet): A bullet journal: daily log, monthly log, future log, task migration, collections, habits and mood.
- [Mémoire](https://ecritoire-apps.pages.dev/en/#memoire): An editor for writing a school project or a thesis.

[Suite website](https://ecritoire-apps.pages.dev/en/)
