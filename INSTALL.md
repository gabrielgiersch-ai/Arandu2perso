# Arandu - Installation Guide

## Prérequis

Avant de compiler l'application, assurez-vous d'avoir installé les éléments suivants :

### 1. Node.js
- Téléchargez et installez depuis : https://nodejs.org/
- Version recommandée : LTS (18.x ou supérieur)

### 2. Rust
- Installez Rust depuis : https://rustup.rs/
- Sur Windows, installez également les "Build Tools for Visual Studio" avec le workload C++

### 3. Git (optionnel mais recommandé)
- Téléchargez depuis : https://git-scm.com/

## Installation et Compilation

### Étape 1 : Installer les dépendances npm

Ouvrez un terminal dans le dossier du projet et exécutez :

```bash
npm install
```

### Étape 2 : Compiler l'application

Exécutez la commande de build :

```bash
npm run tauri build
```

Le processus de compilation va :
1. Installer les dépendances Rust
2. Compiler le backend Rust
3. Générer les fichiers d'installation

### Étape 3 : Trouver les fichiers d'installation

Une fois la compilation terminée, les fichiers d'installation seront disponibles dans :

**Windows :**
- `backend/target/release/bundle/nsis/Arandu_0.6.2_x64-setup.exe` (installateur NSIS)

**macOS :**
- `backend/target/release/bundle/dmg/Arandu_0.6.2_x64.dmg`

**Linux :**
- `backend/target/release/bundle/deb/arandu_0.6.2_amd64.deb`
- `backend/target/release/bundle/appimage/arandu_0.6.2_amd64.AppImage`

## Utilisation

Après installation, lancez l'application depuis le menu Démarrer (Windows), Launchpad (macOS) ou le menu Applications (Linux).

L'application dispose d'une icône dans la system tray qui permet de :
- Restaurer la fenêtre
- Quitter l'application (en fermant tous les processus webviews)

## Forks personnalisés de llama.cpp

L'application supporte désormais les forks personnalisés de llama.cpp. Vous pouvez spécifier un repository GitHub alternatif dans les paramètres pour télécharger des builds depuis des forks communautaires.

## Dépannage

### Erreur "Microsoft Visual C++ required" (Windows)
Installez les Build Tools for Visual Studio avec le workload "Desktop development with C++".

### Erreur de compilation Rust
Assurez-vous que Rust est correctement installé en exécutant :
```bash
rustc --version
cargo --version
```

### L'application ne démarre pas
Vérifiez que tous les fichiers du dossier `dist` sont présents. Si nécessaire, recopiez les fichiers depuis `frontend` vers `dist`.
