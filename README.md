![LM-Scripts](assets/banner.svg)

<p align="center">
  <img src="assets/banner.png" alt="LM-Scripts Logo" width="200">
</p>

---

<p align="center">
  <span style="font-size: 42px; font-weight: bold; text-decoration: underline;">🐧 LINUX MINT SCRIPTS
  </span>
</p>

<p align="center">
  <span style="font-size: 22px; font-weight: bold; color: #4CAF50;">Open-source Project's
    
  </span>
</p>
<hr/>

<p align="center">
  <img src="https://img.shields.io/badge/Linux%20Mint-Compatible-success?style=for-the-badge&logo=linuxmint&logoColor=white" />
  <img src="https://img.shields.io/badge/Bash-Scripting-blue?style=for-the-badge&logo=gnubash&logoColor=white" />
  <img src="https://img.shields.io/badge/Open%20Source-MIT-green?style=for-the-badge" />
</p>

<hr/>

- #### Scripts personnels et modulaires pour automatiser l’installation, la configuration, l’optimisation et la maintenance de Linux Mint.  
- #### Ce projet est inspiré de l’organisation d’Erik Dubois, mais tout le contenu est réécrit, adapté et optimisé pour Linux Mint Edition.

---

### 🎯 Objectifs du projet

> LM‑Scripts vise à fournir :

- des scripts simples, fiables et reproductibles  
- une installation rapide des paquets essentiels  
- une configuration automatisée de Linux Mint  
- des outils de maintenance régulière  
- des utilitaires pratiques pour diagnostiquer ou optimiser le système  
- une structure claire pour permettre l’évolution du projet  

> Le tout en respectant les bonnes pratiques Bash et Linux.

---

### 🏗️ Structure du dépôt

- LM-Scripts/ # dépôt principale
- CUSTOM/ # scripts de personnalisation 

> Chaque dossier correspond à une catégorie de scripts, pour une organisation claire et évolutive.

---

## 🚀 Fonctionnalités principales

### 🔧 Installation
Scripts pour installer rapidement :

- paquets essentiels  
- pilotes  
- Flatpak  
- outils de développement  

### 🎨 Configuration
Scripts pour configurer :

- Cinnamon  
- Gnome  
- paramètres système  
- apparence (thèmes, icônes)  

### 🧹 Maintenance
Scripts pour :

- mettre à jour le système  
- nettoyer les fichiers inutiles  
- sauvegarder le dossier utilisateur  

### 🧰 Utilitaires
Outils pratiques :

- test de connexion  
- informations système  
- benchmark rapide  

---

## 🛠️ Utilisation

1. Rendre les scripts exécutables
`bash
chmod +x main.sh
chmod -R +x install/ config/ maintenance/ utils/ themes/
`

2. Lancer le script principal
`bash
./main.sh
`

3. Ou exécuter un script spécifique
`bash
./install/install_core.sh
`

---

## 🔒 Sécurité

Tous les scripts sont :

- écrits en Bash strict (set -euo pipefail)  
- testés sur Linux Mint  
- conçus pour éviter les actions destructrices  
- documentés pour expliquer chaque étape  

---

## 📄 Licence

Ce projet est publié sous licence MIT, ce qui permet :

- l’utilisation libre  
- la modification  
- la redistribution  

> Tu peux adapter la licence selon tes besoins.

---

### 🤝 Contributions

Les contributions sont les bienvenues !

Merci de :

1. Lire CONTRIBUTING.md  
2. Créer une branche dédiée  
3. Soumettre une Pull Request propre et documentée  

---

### 🗺️ Roadmap

- Ajout d’un menu interactif dans main.sh  
- Scripts d’optimisation avancée  
- Support pour LMDE  
- Intégration d’un système de logs  
- Ajout de tests automatiques via GitHub Actions  

---

### 🧑‍💻 Auteur

> Projet maintenu par The MadDoG.tmdg passionné par Linux, l’automatisation et l’optimisation système.

---

---

## 🚀 Version v1.1.0

Refonte professionnelle : dossier `.github` complet, workflows CI (ShellCheck + syntaxe Bash) et CodeQL, gouvernance, agent Copilot, documentation synchronisée.

```mermaid
flowchart LR
    M[main.sh] --> I[install/]
    M --> C[config/]
    M --> T[themes/]
    M --> U[utils/]
    M --> MT[maintenance/]
    M --> CU[CUSTOM/]
```

## ♻️ Idempotence et mode simulation

- Chaque script doit pouvoir être relancé sans effet de bord : vérifier l'état avant d'agir (paquet déjà installé, ligne déjà présente dans un fichier de configuration) plutôt que d'ajouter en aveugle.
- Prévoir un mode simulation (`DRY_RUN=1`) qui affiche les commandes sans les exécuter, pour relire un plan d'installation avant de l'appliquer.
- Démarrer les scripts par `set -euo pipefail` et citer systématiquement les variables pour échouer tôt plutôt qu'à moitié.
- Sauvegarder tout fichier de configuration modifié avec un suffixe daté, et indiquer le chemin de la sauvegarde dans la sortie.
