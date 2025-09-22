# 🎮 ModzApp - Game Launcher

> **Version 1.0.7** - Launcher de jeux avec téléchargement et extraction automatique

## 📋 Description

ModzApp est un launcher moderne développé avec Electron qui permet de télécharger, installer et lancer des jeux facilement. L'application gère automatiquement l'extraction des archives et organise votre bibliothèque de jeux.

## ✨ Fonctionnalités

### 🔽 Téléchargements
- **Téléchargements multiples** : Jusqu'à 10 téléchargements simultanés
- **Liens de backup** : Basculement automatique vers des liens alternatifs
- **Gestion des erreurs** : Reprise automatique et gestion intelligente des erreurs
- **Suivi en temps réel** : Progression, vitesse et temps restant
- **88/89 jeux disponibles** avec liens fonctionnels (98.9% de succès)

### 📦 Installation
- **Extraction automatique** : Support RAR, ZIP, 7Z avec WinRAR
- **Gestion des dossiers** : Organisation automatique des jeux
- **Nettoyage intelligent** : Suppression optionnelle des archives après extraction
- **Détection améliorée** : Reconnaissance intelligente des jeux installés

### 📚 Bibliothèque
- **Persistance** : Sauvegarde automatique de votre bibliothèque
- **Recherche avancée** : Filtrage par nom et catégorie
- **Gestion complète** : Lancement, ouverture de dossier, désinstallation
- **Interface optimisée** : Boutons en texte pour une meilleure lisibilité

### ⚙️ Configuration
- **Interface moderne** : Thème sombre/clair
- **Paramètres avancés** : Chemin d'installation, notifications
- **Sauvegarde** : Export/import des paramètres

## 🛠️ Installation

### Prérequis
- **Windows 10/11** (64-bit)
- **WinRAR** installé pour l'extraction automatique
- **Connexion internet** stable

### Installation rapide
1. Téléchargez `ModzApp-Setup-1.0.0.exe`
2. Exécutez l'installateur
3. Suivez les instructions à l'écran
4. Lancez ModzApp depuis le menu Démarrer

## 🚀 Utilisation

### Premier lancement
1. **Authentification** : Entrez votre clé d'accès
2. **Configuration** : Choisissez votre dossier d'installation
3. **Parcourir** : Explorez les jeux disponibles
4. **Télécharger** : Cliquez sur "Télécharger" pour un jeu

### Gestion des jeux
- **Bibliothèque** : Retrouvez vos jeux installés
- **Lancement** : Double-clic ou bouton "Jouer"
- **Désinstallation** : Bouton poubelle rouge
- **Dossier** : Accès direct aux fichiers

## 🔧 Architecture technique

### Structure du projet
```
src/
├── data/           # Données des jeux (games-clean.json)
├── config/         # Configuration de l'app
├── utils/          # Utilitaires (helpers, error-handler)
├── app.js          # Interface principale
├── index.html      # Interface utilisateur
├── styles.css      # Styles CSS
├── main.js         # Processus principal Electron
├── auth-service.js # Service d'authentification
├── download-manager.js    # Gestionnaire de téléchargements
├── extraction-manager.js  # Gestionnaire d'extraction
├── settings-manager.js    # Gestionnaire de paramètres
└── logger.js       # Système de logs
```

### Technologies utilisées
- **Electron 28.0.0** : Framework desktop
- **Node.js** : Moteur JavaScript
- **HTML5/CSS3** : Interface moderne
- **Font Awesome** : Icônes
- **WinRAR** : Extraction d'archives

## 📊 Jeux supportés

L'application supporte actuellement **10 jeux** dans diverses catégories :

### 🎯 Action
- **GTA 5 Enhanced** (120 GB)
- **God of War** (45 GB)

### 🤠 Western  
- **Red Dead Redemption** (15 GB)
- **Red Dead Redemption 2** (150 GB)

### 🏎️ Racing
- **Forza Horizon 4** (90 GB)
- **Forza Horizon 5** (110 GB)

### 🔫 FPS
- **Call of Duty: Black Ops II** (25 GB)
- **Call of Duty: Black Ops III** (80 GB)

### 👻 Horror
- **MiSide** (3 GB)
- **Schedule 1** (2.5 GB)

## 🛡️ Sécurité

### Authentification
- **Clés d'accès** : Système de clés sécurisées via Supabase
- **Validation serveur** : Vérification en temps réel
- **Compteurs d'usage** : Suivi des utilisations

### Téléchargements
- **Serveurs fiables** : flashbang.sh, uploadhaven.com
- **Headers sécurisés** : Headers HTTP appropriés
- **Validation des liens** : Test automatique avant téléchargement

## 🔄 Développement

### Scripts de développement
```bash
npm run start     # Lancer en mode développement
npm run build     # Construire l'application
npm run dist      # Créer le package distributable
```

### Structure de développement
- **Mode debug** : Variable `isDev` pour activer/désactiver les logs
- **DevTools** : Désactivées en production
- **Logs centralisés** : Système de logging avancé
- **Gestion d'erreurs** : ErrorHandler centralisé

## 📝 Configuration

### Paramètres utilisateur
```json
{
  "gamesPath": "C:\\Games",
  "theme": "dark",
  "notifications": true,
  "autoExtract": true,
  "deleteRarAfterExtraction": true,
  "maxConcurrentDownloads": 3
}
```

### Ajout de nouveaux jeux
Modifiez `src/data/games-clean.json` :
```json
{
  "id": "nouveau-jeu",
  "name": "Nouveau Jeu",
  "description": "Description du jeu",
  "downloadUrl": "https://...",
  "imageUrl": "https://...",
  "size": "50 GB",
  "category": "Action",
  "status": "available"
}
```

## 🐛 Dépannage

### Problèmes courants

**Téléchargement échoue**
- Vérifiez votre connexion internet
- Testez le lien manuellement
- Redémarrez l'application

**Extraction impossible**
- Installez WinRAR
- Vérifiez l'espace disque
- Lancez en administrateur

**Jeu ne se lance pas**
- Vérifiez les fichiers du jeu
- Exécutez en administrateur
- Consultez les logs

### Logs et debugging
- **Affichage des logs** : Paramètres > À propos > Afficher les logs
- **Export des logs** : Bouton "Exporter" dans la fenêtre des logs
- **Fichiers de config** : `%USERPROFILE%/modzapp-config.json`

## 📞 Support

### Contact
- **GitHub** : Issues et suggestions
- **Discord** : Support communautaire
- **Email** : support@modzapp.com

### Contributions
Les contributions sont les bienvenues ! Veuillez :
1. Fork le projet
2. Créer une branche feature
3. Committer vos changements
4. Ouvrir une Pull Request

## 📄 Licence

Ce projet est sous licence MIT. Voir le fichier `LICENSE` pour plus de détails.

---

**ModzApp Team** © 2025 - Fait avec ❤️ pour les gamers
