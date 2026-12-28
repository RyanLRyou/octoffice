# Octoffice (Français)

[English](../../README.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [Español](README.es.md) · **Français** · [Português (Brasil)](README.pt-BR.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md)

**Une application PC pour créer votre propre équipe d'IA : organisez Claude, ChatGPT, Gemini, DeepSeek et d'autres IA selon la structure de votre choix.**

> **Ceci est une préversion gratuite (version de test).** Elle est encore en développement : les fonctions et les écrans changent souvent et des bugs sont possibles. Le prix et les conditions de la version finale pourront être différents.

## Qu'est-ce qu'Octoffice ?

Octoffice est une application PC pour Windows qui vous permet **d'organiser plusieurs IA, comme Claude, ChatGPT/Codex, Gemini et DeepSeek, à la manière des services d'une entreprise.** Nous prévoyons de continuer à ajouter d'autres IA.

- **Votre propre structure :** créez des dossiers de service, placez-y des chats responsables et des chats d'équipe, puis rattachez des chats d'exécution à chacun d'eux. Composez votre équipe comme vous dessineriez un organigramme.
- **La bonne IA à chaque poste :** choisissez l'IA adaptée au travail de chaque chat et changez-en à tout moment.
- **Les responsables répartissent le travail :** une IA responsable envoie des instructions aux chats placés sous elle. Chaque chat se met aussitôt au travail et son rapport remonte automatiquement une fois terminé. Le travail peut descendre sur plusieurs niveaux et être confié à de nombreux chats en même temps.
- **Vous décidez de l'essentiel :** les instructions échangées entre IA ne valent pas votre accord. Par défaut, l'application vous demande votre accord avant les envois de fichiers, les messages, les paiements et les suppressions. La fréquence dépend du mode d'autorisation choisi et de ce que vous avez réglé sur « Always allow » ; en mode « Ignore permissions », la plupart des actions s'exécutent sans demander.
- **Chaque poste garde son contexte :** chaque chat possède son propre historique de conversation et son dossier de travail.
- **Un seul écran, et votre téléphone :** voyez d'un coup d'œil qui travaille et qui attend une approbation, et consultez ou approuvez depuis votre téléphone.
- **Aucun frais pour l'application (préversion) :** Octoffice utilise les abonnements, crédits ou clés API que vous avez déjà pour chaque IA. L'application elle-même ne coûte rien de plus.

### Exemple de structure

```
📁 Mon entreprise
 ├─ 🧑‍💼 Responsable général (Claude)
 │
 ├─ 📁 Équipe marketing
 │   ├─ 🧑‍💼 Responsable marketing (Claude)
 │   ├─ ✍️ Chargé du blog (Gemini)
 │   │   └─ 🛠 Rédaction d'articles (DeepSeek)
 │   └─ 🎬 Chargé de YouTube (Claude)
 │       ├─ 🛠 Rédaction de scripts (Claude)
 │       └─ 🛠 Création de miniatures (Gemini)
 │
 └─ 📁 Équipe de développement
     ├─ 🧑‍💼 Responsable du développement (Claude)
     └─ 📱 Chargé de l'appli de vente (Claude)
         ├─ 🛠 Création de l'appli (Codex)
         └─ 🛠 Relecture de l'appli (Gemini)
```

Les instructions descendent, les rapports remontent.

## Téléchargement

Téléchargez la dernière version depuis la page [Releases](https://github.com/RyanLRyou/octoffice/releases).

| Fichier | Description |
|---|---|
| `Octoffice-PC-r169-….exe` | Application PC pour Windows |
| `Octoffice-Phone-….apk` | Application pour téléphone Android (facultative) |

## Configuration requise

- Windows 10 ou 11 (64 bits). Sans carte graphique, ou si le pilote graphique pose problème, l'affichage est calculé par le processeur (« WARP » apparaît dans la barre de titre et l'application peut être un peu plus lente).
- Un compte pour chaque IA que vous voulez utiliser (abonnement, crédits ou clé API) : au moins une parmi Claude, ChatGPT, Gemini, DeepSeek et d'autres
- Pour l'application mobile : un téléphone Android

## Installation et premier lancement

1. Téléchargez le fichier `.exe` pour PC depuis Releases et lancez-le.
2. Windows peut afficher l'avertissement « Windows a protégé votre ordinateur », car l'application n'a pas encore de signature de code. Cliquez sur « Informations complémentaires », puis sur « Exécuter quand même ».
3. Sur le premier écran, cliquez sur « Sign in » pour chaque IA que vous voulez utiliser. La page de connexion officielle de l'entreprise concernée s'ouvre. S'il manque un outil d'IA nécessaire, l'application vous explique comment l'installer.
4. L'application est disponible en 12 langues (les mêmes que ce README). Toutes, sauf l'anglais et le coréen, sont des ébauches traduites par IA. Elle suit d'abord la langue de Windows ; vous pouvez la changer dans Paramètres › Langue d'affichage (Settings › Display language).

## Application mobile (facultative)

1. Téléchargez le fichier `.apk` depuis Releases et installez-le sur votre téléphone. Vous devrez peut-être autoriser l'installation d'applications de sources inconnues.
2. Dans l'application PC, ouvrez Settings › Phone & other PCs et cliquez sur « Start remote connection ».
3. Associez le téléphone de l'une des deux façons suivantes.
   - **QR :** cliquez sur « Connect with the phone QR » et dirigez l'appareil photo du téléphone vers le code QR affiché sur le PC.
   - **USB :** branchez le téléphone en USB, autorisez le débogage USB, puis cliquez sur « Send the invitation to the Galaxy connected by USB ».
4. Activez « Connect from anywhere » pour vous connecter même si le téléphone n'est pas sur le même réseau Wi-Fi.

## Si vous avez utilisé une préversion antérieure (r169-273 ou plus ancienne)

- Au premier lancement de la nouvelle version PC, vos données sont copiées dans un nouveau dossier (`%LOCALAPPDATA%\Octoffice`). L'ancien dossier (`%LOCALAPPDATA%\WoneLabsWorkspace`) est conservé et n'est pas supprimé.
- L'application mobile a changé de nom : **vous devez installer la nouvelle application et refaire l'association.** Supprimez l'ancienne après avoir vérifié que la nouvelle fonctionne.

## Données et confidentialité

- Vos conversations et vos réglages sont enregistrés uniquement sur votre PC (`%LOCALAPPDATA%\Octoffice`). Ils ne sont pas envoyés aux serveurs du développeur.
- Avec « Connect from anywhere », la connexion au téléphone peut passer par un serveur relais public. Le contenu est chiffré et le relais ne peut pas le lire. Les notifications qui réveillent le téléphone n'envoient qu'un signal, sans contenu de conversation.
- La connexion est gérée par l'outil officiel de chaque entreprise d'IA. L'application lit les identifiants enregistrés par Claude Code uniquement pour consulter ou utiliser les crédits de réinitialisation de la limite d'utilisation de Claude, les envoie uniquement à Anthropic et ne les conserve pas. Si vous ajoutez des comptes, leurs fichiers de connexion sont conservés dans le dossier de données de l'application sur votre PC.
- Ce que vous envoyez à une IA est soumis aux conditions et à la politique de confidentialité de l'entreprise concernée.

## Conditions de la préversion

- Cette préversion est fournie gratuitement pour des essais personnels, **en l'état, sans garantie.**
- Le développeur n'est pas responsable des pertes de données ou des dommages causés par l'utilisation de l'application. Conservez vos propres sauvegardes des fichiers importants.
- Vous ne devez pas redistribuer, vendre, décompiler ou modifier les fichiers d'installation. Pour partager l'application, donnez l'adresse de ce dépôt.
- La préversion peut changer ou prendre fin sans préavis.

## Contact

Signalez un problème ou proposez une idée dans les [Issues](https://github.com/RyanLRyou/octoffice/issues) de ce dépôt. Les Issues sont publiques : masquez vos informations personnelles et tout élément sensible dans les captures d'écran.

---

© WoneLabs. Ce dépôt contient uniquement des fichiers d'installation ; le code source n'est pas publié.
