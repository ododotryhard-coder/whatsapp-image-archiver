# whatsapp-image-archiver
Agent Node.js qui archive automatiquement les images WhatsApp Web par conversation (pour mon alternance)
# WhatsApp Image Archiver

Agent Node.js qui se connecte à WhatsApp Web et archive automatiquement les images de toutes les conversations dans une arborescence organisée par contact/groupe sur le disque local.

## Contexte

Projet personnel né d'un besoin concret : centraliser les photos partagées sur WhatsApp (famille, amis, scouts, etc.) sans les récupérer manuellement chat par chat. L'agent tourne en tâche de fond, déduplique automatiquement, et préserve la date d'envoi originale.

## Fonctionnalités

- 🔄 **Scan de l'historique** : parcourt les N derniers messages de chaque conversation
- 👂 **Écoute temps réel** : capture les nouvelles images dès qu'elles arrivent
- 📁 **Rangement automatique** : un dossier par contact ou groupe
- 🔁 **Déduplication** : hash MD5 pour éviter les doublons entre conversations
- 💾 **Session persistante** : authentification une seule fois via QR code
- ⚙️ **Configurable** : limite d'historique, types de médias (images/vidéos), dossier de sortie

## Stack technique

- **Node.js** (runtime)
- **whatsapp-web.js** (automatisation WhatsApp Web via Puppeteer)
- **qrcode-terminal** (affichage QR dans le terminal)
- **pm2** (gestion du process en daemon, optionnel)

## Installation

```bash
git clone https://github.com/<ton-pseudo>/whatsapp-image-archiver.git
cd whatsapp-image-archiver
npm install
node index.js
```

Au premier lancement, un QR code s'affiche dans le terminal. Scanner depuis WhatsApp → Paramètres → Appareils liés.

## Configuration

Les variables en haut de `index.js` permettent d'ajuster le comportement :

| Variable | Défaut | Description |
|----------|--------|-------------|
| `HISTORY_LIMIT` | 200 | Nombre de messages scannés par conversation |
| `FETCH_HISTORY` | true | Récupérer l'historique au démarrage |
| `ONLY_IMAGES` | true | Si false, inclut aussi les vidéos |
| `ROOT` | `~/Desktop/WhatsApp-Images` | Dossier de destination |

## Architecture

```
┌─────────────────┐      ┌──────────────────┐      ┌─────────────────┐
│  WhatsApp Web   │◄────►│  Puppeteer +     │─────►│  Filesystem     │
│  (téléphone)    │      │  whatsapp-web.js │      │  ~/Desktop/...  │
└─────────────────┘      └──────────────────┘      └─────────────────┘
                                  │
                                  ▼
                         ┌──────────────────┐
                         │  Déduplication   │
                         │  (hashes MD5)    │
                         └──────────────────┘
```

## Roadmap

- [ ] Interface web légère (Express + petit dashboard) pour piloter l'agent
- [ ] Filtres avancés : par contact, par plage de dates, par taille
- [ ] Export vers cloud (Google Drive, Dropbox) en option
- [ ] Support des notes vocales et documents
- [ ] Notification système quand un nouveau média arrive
- [ ] Tests unitaires sur la logique de dédup et de nommage

## Limitations connues

- Le téléphone doit rester connecté à internet (limitation native de WhatsApp Multi-Device)
- Les médias trop anciens peuvent ne plus être téléchargeables depuis les serveurs WhatsApp
- `fetchMessages` dépend du cache local de WhatsApp Web pour les anciens messages

## Avertissement

whatsapp-web.js n'est pas une librairie officielle. Ce projet est destiné à un usage personnel sur ses propres conversations. Ne pas utiliser pour du spam ou à des fins commerciales non autorisées par les CGU de WhatsApp.

## Licence

MIT
