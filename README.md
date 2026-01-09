# 📋 GEDPro - Plateforme GED RH Intelligente (Front-end)

> **Assigné par** : _**Zakaria Ziane**_  
> **Créé** : _**02/01/2026**_  
> **Deadline** : _**16 Janvier 2026**_

> Une plateforme de Gestion Électronique de Documents (GED) orientée RH, moderne, sécurisée et intelligente. Application front-end développée avec Next.js.

> 📚 **Documentation technique** : Pour une documentation technique détaillée du code et de l'architecture, consultez [`guide-technique.md`](../documentation/guide-technique.md)

---

## 📑 Table des matières

- [🛠️ Technologies](#️-technologies)
- [🚀 Démarrage rapide](#-démarrage-rapide)
- [📚 Contexte du projet](#-contexte-du-projet)
- [🎯 Fonctionnalités principales](#-fonctionnalités-principales)
- [📌 Informations pédagogiques](#-informations-pédagogiques)
- [🚀 Installation](#-installation)
- [📁 Structure du projet](#-structure-du-projet)
- [🤝 Contribution](#-contribution)
- [📖 Documentation](#-documentation)
- [👥 Auteur](#-auteur)

---

## 🛠️ Technologies

![Next.js](https://img.shields.io/badge/Next.js-000000?style=plastic&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=plastic&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=plastic&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=plastic&logo=tailwind-css&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=plastic&logo=node.js&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=plastic&logo=JSON%20web%20tokens&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?style=plastic&logo=jest&logoColor=white)
![React Testing Library](https://img.shields.io/badge/React_Testing_Library-E33332?style=plastic&logo=testing-library&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=plastic&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=plastic&logo=github-actions&logoColor=white)

---

## 🚀 Démarrage rapide

```bash
# 1. Cloner le projet
git clone https://github.com/AHLALLAY/GEDPro-frontend.git
cd gedpro-frontend

# 2. Installer les dépendances
npm install

# 3. Configurer l'environnement
cp .env.example .env.local
# Éditer .env.local avec vos configurations

# 4. Lancer l'application en mode développement
npm run dev
```

L'application sera accessible sur **http://localhost:3001**

> 💡 **Note** : Pour plus de détails sur l'installation et la configuration, consultez la section [Installation](#-installation) ou le [guide technique](../documentation/guide-technique.md).

---
## 📚 Contexte du projet
### 🎯 Problématique

Les services **Ressources Humaines** sont confrontés à une volumétrie croissante de documents (CV, lettres de motivation, contrats, attestations, évaluations) et à des processus souvent manuels pour le tri, le suivi et l'analyse des profils.

### 🎯 Objectif

Développer une application web Front-End permettant aux équipes RH d'interagir efficacement avec la plateforme GED RH, en offrant une expérience utilisateur fluide, claire et sécurisée.

L'interface devra permettre la gestion des documents, des candidats, des entretiens, des formulaires RH et des comptes utilisateurs.

### 💡 Besoin visé

Dans le contexte web actuel, on recherche des solutions pour développer des applications web performantes et intuitives. Celles-ci doivent être à la fois simples à administrer et à déployer.

Comment peut-on allier efficacement le rendu côté serveur, propre à la logique traditionnelle, à la flexibilité et la réactivité offertes par JavaScript et Node.js ?

La stack MERN (MongoDB, Express.js, React.js, Node.js), combinée à Next.js pour le front-end, offre une réponse prometteuse à ce défi.

---
## 🎯 Fonctionnalités principales
### 🔐 Authentification et gestion des comptes

- **Interface de connexion sécurisée**
- **Gestion des rôles** : Administrateur RH, RH, Manager
- **Accès restreint** aux fonctionnalités selon les permissions
- **Support multi-organisation** (isolation des données par organisation – bonus)

### 📊 Tableau de bord RH

- **Nombre de candidatures**
- **États des candidats**
- **Entretiens à venir**
- **Notifications récentes**
- **Accès rapide** aux principales actions (nouvelle offre, nouveau formulaire, planifier un entretien)

### 📄 Gestion documentaire intelligente

- **Upload de documents** (CV, diplômes, contrats)
- **Visualisation et téléchargement** des fichiers
- **Indication du statut OCR** (en cours / terminé)
- **Affichage des compétences** (skills) extraites
- **Recherche et filtrage** des documents

### 📝 Formulaires RH dynamiques

> ⚠️ **Important** : En raison de l'indexation par les moteurs de recherche, nous imposons l'utilisation du **SSR** pour l'affichage des offres d'emploi et de leurs formulaires.

**Interface de création de formulaires personnalisés avec :**

- Champs texte, nombre, email, fichier
- Association des formulaires aux processus RH (recrutement, onboarding, évaluation)
- Prévisualisation des formulaires
- Soumission des formulaires par les candidats

### 🎯 Résultat attendu

La plateforme doit permettre :

- ✅ Un suivi structuré et traçable des candidats
- ✅ Une planification simple et synchronisée des entretiens
- ✅ Une gestion documentaire RH intelligente
- ✅ Une collaboration fluide grâce aux notifications temps réel
- ✅ Une expérience utilisateur professionnelle, cohérente et intuitive
- ✅ Tout en s'appuyant sur Next.js avec SSR/SSG pour optimiser le SEO et les performances

---

## 📌 Informations pédagogiques

### 💼 Situation professionnelle

Création d'une application **Front-end** pour une plateforme GED RH, partie front-end d'une stack MERN Fullstack.

### 📖 Modalités pédagogiques

- **Type** : Travail individuel  
- **Deadline** : **16 Janvier 2026**

### 🎯 Compétences visées

> 💡 **Note** : Toutes les compétences listées ci-dessous sont évaluées au ![Niveau](https://img.shields.io/badge/Niveau-2-4CAF50?style=plastic)

#### 📊 Gestion de projet et organisation

- _C1_. **Planifier le travail à effectuer individuellement**
- _C2_. **Contribuer au pilotage de l'organisation du travail individuel et collectif**
- _C6_. **Contribuer à la gestion d'un projet**

#### 💬 Communication et présentation

- _C3_. **Présenter un travail réalisé en synthétisant ses résultats, sa démarche**

#### 💻 Développement technique

- _C4_. **Installer et configurer son environnement de travail en fonction du projet**
- _C5_. **Développer des interfaces utilisateur**
- _C7_. **Analyser les besoins et maquetter une application**
- _C8_. **Définir l'architecture logicielle d'une application**

#### 🧪 Tests et déploiement

- _C9_. **Préparer et exécuter les plans de tests**
- _C10_. **Préparer et documenter le déploiement d'une application**
- _C11_. **Contribuer à la mise en production dans une démarche DevOps**

### 📊 Modalités d'évaluation

**Durée totale** : **25 minutes**

| Phase | Durée | Description |
|-------|-------|-------------|
| **Démonstration** | 5 min | Démontrer le contenu et la fonctionnalité du site Web (très rapidement) |
| **Code source** | 5 min | Montrez le code source et expliquez brièvement comment il fonctionne |
| **Mise en situation** | 10 min | Résolution d'un problème pratique |
| **Code Review & Questions** | 5 min | Code Review \ Questions culture Web |

### 📦 Livrables

#### 📁 Code source

- ✅ Lien GitHub de l'application
- ✅ Toutes les sources de l'application, correctement commentées, structurées et organisées
- ✅ Code modulaire respectant les bonnes pratiques de développement

#### 📋 Planification

- ✅ Planification JIRA (backlog, sprints, tickets, suivi d'avancement)

#### 🔧 CI/CD

- ✅ GitHub Actions (CI : lint, tests, build, éventuellement déploiement)

#### 📖 Documentation technique

- ✅ Description de l'architecture de l'application
- ✅ Guide d'installation et de configuration
- ✅ Détails sur toutes les bibliothèques et dépendances externes utilisées (rôle, version, justification)

---

## 🚀 Installation

### Prérequis

Avant de commencer, assurez-vous d'avoir installé les outils suivants :

- **Node.js** (version 18.x ou supérieure)
- **npm** ou **yarn** (gestionnaire de paquets)
- **Git** (pour le contrôle de version)
- **Docker** et **Docker Compose** (optionnel, pour le déploiement)

### Installation des dépendances

```bash
# Installation des dépendances du projet
npm install
# ou
yarn install
```

### Configuration de l'environnement

1. **Créer un fichier `.env.local`** à la racine du projet :

```env
# API Backend
NEXT_PUBLIC_API_URL=http://localhost:3000/api

# Application
NEXT_PUBLIC_APP_URL=http://localhost:3001
NODE_ENV=development
```

> ⚠️ **Note** : Pour une configuration complète avec toutes les variables d'environnement disponibles, consultez le [guide technique](../documentation/guide-technique.md#-configuration).

### Exécution de l'application

```bash
# Mode développement (avec hot-reload)
npm run dev

# Build pour la production
npm run build
npm run start

# Linting
npm run lint

# Tests
npm run test
```

### 📜 Scripts disponibles

| Script | Description |
|--------|-------------|
| `npm run dev` | Lance l'application en mode développement avec hot-reload |
| `npm run build` | Compile l'application pour la production |
| `npm run start` | Lance l'application en mode production |
| `npm run lint` | Vérifie le code avec ESLint |
| `npm run format` | Formate le code avec Prettier |
| `npm run test` | Lance les tests unitaires |
| `npm run test:watch` | Lance les tests en mode watch |
| `npm run test:cov` | Génère le rapport de couverture de code |

### Vérification de l'installation

Une fois l'application démarrée, vous pouvez vérifier que tout fonctionne :

- **Application Front-End** : http://localhost:3001
- **API Backend** : http://localhost:3000

> 💡 **Note** : Pour plus de détails sur l'installation avec Docker, le déploiement et la configuration avancée, consultez le [guide technique](../documentation/guide-technique.md).

---

## 📁 Structure du projet

```
gedpro-frontend/
├── src/
│   ├── app/              # Pages et routes Next.js (App Router)
│   ├── components/       # Composants React réutilisables
│   ├── lib/              # Utilitaires et helpers
│   ├── hooks/            # Hooks React personnalisés
│   ├── types/            # Types TypeScript
│   ├── styles/           # Styles globaux et Tailwind
│   └── utils/            # Fonctions utilitaires
├── public/               # Assets statiques
├── tests/                # Tests unitaires et e2e
├── .github/              # GitHub Actions et workflows
└── docs/                 # Documentation technique
```

> 💡 **Note** : Pour une description détaillée de l'architecture et de la structure du projet, consultez le [guide technique](../documentation/guide-technique.md#-architecture).

---

## 🤝 Contribution

### Processus de contribution

1. **Fork le projet** et clonez votre fork
2. **Créer une branche** pour votre fonctionnalité : `git checkout -b feature/ma-nouvelle-fonctionnalite`
3. **Faire vos modifications** en respectant les standards de code
4. **Écrire des tests** pour vos modifications
5. **Vérifier le linting** : `npm run lint && npm run format`
6. **Commit vos changements** avec des messages clairs selon la convention de commit
7. **Push vers votre fork** et créer une Pull Request

### Convention de commit

- `feat:` : Nouvelle fonctionnalité
- `fix:` : Correction de bug
- `docs:` : Documentation
- `style:` : Formatage, style
- `refactor:` : Refactorisation
- `test:` : Tests
- `chore:` : Tâches de maintenance

> 💡 **Note** : Pour plus de détails sur les standards de code, les tests et le processus de contribution complet, consultez le [guide technique](../documentation/guide-technique.md#-contribution).

---

## 📖 Documentation

### 📅 Planification

Pour suivre l'avancement du projet, consultez le fichier [`planification.md`](../documentation/planification.md) qui contient :

- 📋 Planification détaillée par phases
- ✅ Checklist globale des tâches
- 📈 Suivi d'avancement
- 🎯 Jalons principaux

### 📖 Guide technique

Pour une documentation technique complète, consultez le fichier [`guide-technique.md`](../documentation/guide-technique.md) qui contient :

- 📐 Architecture détaillée de l'application
- ⚙️ Configuration avancée et variables d'environnement
- 🐳 Déploiement avec Docker et en production
- 🧪 Standards de code et tests
- 🔧 CI/CD et GitHub Actions
- 🐛 Dépannage et résolution de problèmes

---

## 👥 Auteur

**Zakaria Ziane**

- Projet créé le : **02/01/2026**
- Deadline : **16 Janvier 2026**

---

## 📝 License

Ce projet est sous licence MIT. Voir le fichier `LICENSE` pour plus de détails.

---

## 🙏 Remerciements

Merci à tous ceux qui contribuent à ce projet et qui partagent leurs retours et suggestions.
