# Plan de création du Site Familial Dupuis

**Date de création :** 5 novembre 2025
**Projet :** Site web familial pour la famille Dupuis
**Objectif :** Créer un espace numérique pour préserver et partager la mémoire familiale à travers les générations

---

## Table des matières

1. [Introduction](#introduction)
2. [Phase 1 : Collecte et inventaire du contenu](#phase-1--collecte-et-inventaire-du-contenu)
3. [Phase 2 : Organisation et tri du contenu](#phase-2--organisation-et-tri-du-contenu)
4. [Phase 3 : Préparation technique des médias](#phase-3--préparation-technique-des-médias)
5. [Phase 4 : Planification de la structure du site](#phase-4--planification-de-la-structure-du-site)
6. [Phase 5 : Développement du site web](#phase-5--développement-du-site-web)
7. [Phase 6 : Tests et finalisation](#phase-6--tests-et-finalisation)
8. [Phase 7 : Déploiement et partage](#phase-7--déploiement-et-partage)
9. [Ressources et outils recommandés](#ressources-et-outils-recommandés)
10. [Notes et suivi](#notes-et-suivi)

---

## Introduction

Ce document présente un plan complet pour créer le site familial des Dupuis, en s'inspirant des modèles disponibles dans le dossier `stitch_page_d_accueil_du_site_familial`.

**Sections du site prévues :**
- Page d'accueil
- Histoire familiale
- Galerie photos
- Médiathèque vidéo
- Archives et documents
- Arbre généalogique interactif

---

## PHASE 1 : Collecte et inventaire du contenu

**Durée estimée :** 2-4 semaines
**Objectif :** Rassembler tout le contenu familial disponible

### Tâches à accomplir :

#### 1.1 Photos de famille
- [ ] Rassembler toutes les photos anciennes (avant 2000)
- [ ] Collecter les photos récentes (2000-aujourd'hui)
- [ ] Demander aux membres de la famille leurs photos personnelles
- [ ] Noter l'origine de chaque lot de photos

#### 1.2 Vidéos familiales
- [ ] Collecter les vidéos d'événements (mariages, baptêmes, anniversaires)
- [ ] Rassembler les vidéos de fêtes familiales
- [ ] Récupérer les moments quotidiens filmés
- [ ] Identifier les vidéos sur différents supports (VHS, DVD, fichiers numériques)

#### 1.3 Documents importants
- [ ] Rassembler les actes officiels (naissance, mariage, décès)
- [ ] Collecter les lettres et correspondances
- [ ] Récupérer les certificats et diplômes
- [ ] Identifier les documents historiques (coupures de presse, etc.)

#### 1.4 Récits et histoires
- [ ] Interviewer les grands-parents pour recueillir leurs souvenirs
- [ ] Interviewer les parents pour leurs anecdotes
- [ ] Noter les histoires transmises oralement
- [ ] Enregistrer les témoignages audio/vidéo si possible

#### 1.5 Informations généalogiques
- [ ] Collecter les dates de naissance de tous les membres
- [ ] Noter les dates de mariage
- [ ] Rassembler les informations sur les lieux (naissance, résidence)
- [ ] Documenter les liens de parenté
- [ ] Rechercher les ancêtres (remonter le plus loin possible)

### Conseils pour cette phase :
- Créer un dossier temporaire "Collecte_Dupuis" pour centraliser tout
- Solliciter TOUS les membres de la famille
- Ne rien jeter, tout peut être intéressant
- Prendre des notes sur l'origine de chaque élément

---

## PHASE 2 : Organisation et tri du contenu

**Durée estimée :** 1-2 semaines
**Objectif :** Structurer et organiser tout le contenu collecté

### Tâches à accomplir :

#### 2.1 Tri des photos
- [ ] Créer des dossiers par période (années 1950, 1960, etc.)
- [ ] Créer des dossiers par événement (mariages, vacances, etc.)
- [ ] Sélectionner les meilleures photos de chaque période
- [ ] Éliminer les doublons et photos floues
- [ ] Identifier les personnes sur chaque photo

#### 2.2 Organisation des vidéos
- [ ] Classer par catégorie : événements, portraits, témoignages
- [ ] Identifier la date et le contexte de chaque vidéo
- [ ] Sélectionner les extraits les plus intéressants
- [ ] Noter la durée de chaque vidéo

#### 2.3 Classement des documents
- [ ] Classer par type (actes, lettres, certificats, etc.)
- [ ] Classer par importance (essentiel, intéressant, anecdotique)
- [ ] Numéroter ou référencer chaque document
- [ ] Décider lesquels seront numérisés

#### 2.4 Rédaction des histoires
- [ ] Transcrire les témoignages enregistrés
- [ ] Rédiger les anecdotes en récits structurés
- [ ] Organiser les histoires par thème ou chronologie
- [ ] Créer des titres accrocheurs pour chaque histoire
- [ ] Relire et corriger l'orthographe

#### 2.5 Création de l'arbre généalogique
- [ ] Définir jusqu'à quelle génération remonter
- [ ] Structurer l'arbre (générations, branches)
- [ ] Vérifier toutes les informations collectées
- [ ] Créer un schéma papier préliminaire
- [ ] Décider du format de présentation (horizontal, vertical, circulaire)

### Structure de dossiers recommandée :
```
Contenu_Site_Dupuis/
├── Photos/
│   ├── Annees_1950/
│   ├── Annees_1960/
│   ├── Mariages/
│   ├── Vacances/
│   └── Portraits/
├── Videos/
│   ├── Evenements/
│   ├── Temoignages/
│   └── Moments_quotidiens/
├── Documents/
│   ├── Actes_officiels/
│   ├── Lettres/
│   └── Certificats/
├── Histoires/
│   └── [fichiers texte .txt ou .doc]
└── Genealogie/
    └── donnees_arbre.txt
```

---

## PHASE 3 : Préparation technique des médias

**Durée estimée :** 1 semaine
**Objectif :** Préparer tous les médias pour une utilisation web

### Tâches à accomplir :

#### 3.1 Numérisation
- [ ] Numériser les photos papier anciennes (300 DPI minimum)
- [ ] Scanner les documents importants (PDF haute qualité)
- [ ] Numériser les diapositives si nécessaire
- [ ] Convertir les VHS/cassettes en format numérique si besoin

#### 3.2 Renommage des fichiers
- [ ] Renommer les photos : `ANNEE_EVENEMENT_numero.jpg`
  - Exemple : `1995_mariage_jean_01.jpg`
- [ ] Renommer les vidéos : `ANNEE_EVENEMENT_description.mp4`
  - Exemple : `2010_noel_famille_reunion.mp4`
- [ ] Renommer les documents de manière explicite
  - Exemple : `acte_naissance_jean_dupuis_1970.pdf`

#### 3.3 Optimisation des photos
- [ ] Redimensionner les photos trop grandes (max 1920px de large)
- [ ] Compresser les images pour réduire le poids (sans perte visible)
- [ ] Convertir au format JPEG ou WebP
- [ ] Créer des versions miniatures pour les galeries

#### 3.4 Optimisation des vidéos
- [ ] Convertir les vidéos en format MP4 (H.264)
- [ ] Réduire la résolution si nécessaire (720p ou 1080p max)
- [ ] Compresser pour réduire la taille des fichiers
- [ ] Créer des vignettes (thumbnails) pour chaque vidéo

#### 3.5 Métadonnées et légendes
- [ ] Créer un fichier Excel/CSV avec toutes les légendes
  - Colonnes : nom_fichier | date | lieu | personnes | description
- [ ] Rédiger une description pour chaque photo importante
- [ ] Noter les noms de toutes les personnes présentes
- [ ] Ajouter le contexte historique si pertinent

### Outils recommandés (gratuits) :
- **Numérisation :** Scanner personnel ou applications mobile (Adobe Scan, CamScanner)
- **Optimisation photos :** TinyPNG, Squoosh, GIMP
- **Optimisation vidéos :** HandBrake, VLC
- **Renommage en masse :** Bulk Rename Utility (Windows), rename (Linux/Mac)

---

## PHASE 4 : Planification de la structure du site

**Durée estimée :** 2-3 jours
**Objectif :** Définir l'architecture et le design du site

### Tâches à accomplir :

#### 4.1 Définition des sections
- [ ] Valider les 6 sections principales :
  1. Page d'accueil
  2. Histoire familiale
  3. Galerie photos
  4. Médiathèque vidéo
  5. Archives et documents
  6. Arbre généalogique interactif
- [ ] Décider si des sous-sections sont nécessaires
- [ ] Définir le contenu de chaque section

#### 4.2 Navigation et arborescence
- [ ] Dessiner un schéma de navigation
- [ ] Définir les liens entre les pages
- [ ] Prévoir un menu principal clair
- [ ] Ajouter un pied de page avec liens utiles

#### 4.3 Contenu de la page d'accueil
- [ ] Rédiger le texte de bienvenue
  - Présenter la famille Dupuis
  - Expliquer l'objectif du site
- [ ] Choisir les éléments à mettre en avant
- [ ] Prévoir une section "Actualités récentes"
- [ ] Ajouter une citation ou devise familiale

#### 4.4 Identité visuelle
- [ ] Choisir les couleurs principales (inspirées du modèle ou personnalisées)
  - Couleur primaire : ______
  - Couleur accent : ______
  - Couleur de fond : ______
- [ ] Créer ou choisir un logo/emblème Dupuis
- [ ] Définir la typographie (polices)

#### 4.5 Photo de bannière
- [ ] Sélectionner LA photo de famille pour la bannière d'accueil
- [ ] Critères : représentative, joyeuse, intergénérationnelle
- [ ] Vérifier la qualité et la résolution
- [ ] Préparer des alternatives si besoin

### Wireframe (schéma) de la page d'accueil :
```
┌─────────────────────────────────────────┐
│ Logo Dupuis | Menu (Histoire Photos...) │
├─────────────────────────────────────────┤
│                                         │
│    [Photo de famille en grand]         │
│    Bienvenue dans la famille Dupuis    │
│                                         │
├─────────────────────────────────────────┤
│  Explorer nos archives :               │
│  [Histoire] [Photos] [Vidéos]         │
│  [Documents] [Généalogie]             │
├─────────────────────────────────────────┤
│  Actualités récentes                   │
│  - Nouvel album ajouté...             │
│  - Arbre généalogique mis à jour...   │
└─────────────────────────────────────────┘
│ Footer : Contact | Aide               │
└─────────────────────────────────────────┘
```

---

## PHASE 5 : Développement du site web

**Durée estimée :** 1-2 semaines
**Objectif :** Créer toutes les pages du site avec le contenu

### Tâches à accomplir :

#### 5.1 Structure de dossiers du projet
- [ ] Créer le dossier principal : `site_familial_dupuis/`
- [ ] Créer les sous-dossiers :
  ```
  site_familial_dupuis/
  ├── index.html (page d'accueil)
  ├── histoire.html
  ├── photos.html
  ├── videos.html
  ├── documents.html
  ├── genealogie.html
  ├── css/
  ├── js/
  ├── images/
  │   ├── photos/
  │   ├── videos/
  │   └── documents/
  └── assets/
      └── logo_dupuis.png
  ```

#### 5.2 Page d'accueil (index.html)
- [ ] Adapter le template de `page_d'accueil_du_site_familial_2/code.html`
- [ ] Remplacer "Famille [Nom]" par "Famille Dupuis"
- [ ] Intégrer le logo Dupuis
- [ ] Ajouter la photo de bannière
- [ ] Personnaliser les textes de bienvenue
- [ ] Configurer les liens vers les autres sections

#### 5.3 Section Histoire familiale (histoire.html)
- [ ] Adapter le template de `histoire_familiale/code.html`
- [ ] Intégrer tous les récits rédigés
- [ ] Ajouter des photos illustratives
- [ ] Organiser par chronologie ou par thème
- [ ] Ajouter des titres et sous-titres clairs

#### 5.4 Galerie photos (photos.html)
- [ ] Adapter le template de `galerie_photos/code.html`
- [ ] Créer des albums thématiques
- [ ] Intégrer toutes les photos optimisées
- [ ] Ajouter les légendes et descriptions
- [ ] Prévoir un système de navigation par album

#### 5.5 Médiathèque vidéo (videos.html)
- [ ] Adapter le template de `médiathèque_vidéo/code.html`
- [ ] Intégrer les vidéos (hébergées localement ou sur YouTube/Vimeo)
- [ ] Ajouter les vignettes et descriptions
- [ ] Organiser par catégorie
- [ ] Prévoir un lecteur vidéo fonctionnel

#### 5.6 Archives et Documents (documents.html)
- [ ] Adapter le template de `archives_de_documents/code.html`
- [ ] Intégrer les documents numérisés
- [ ] Organiser par type de document
- [ ] Ajouter des aperçus ou miniatures
- [ ] Permettre le téléchargement si souhaité

#### 5.7 Arbre généalogique (genealogie.html)
- [ ] Adapter le template de `arbre_généalogique_interactif/code.html`
- [ ] Intégrer toutes les données généalogiques Dupuis
- [ ] Créer l'arborescence visuelle
- [ ] Rendre l'arbre interactif (clics sur les personnes)
- [ ] Ajouter des photos et informations pour chaque membre

#### 5.8 Navigation globale
- [ ] Vérifier que tous les liens fonctionnent
- [ ] Ajouter un menu cohérent sur toutes les pages
- [ ] Prévoir un bouton "Retour à l'accueil"
- [ ] Tester la navigation complète

### Technologies utilisées (basées sur les modèles) :
- **HTML5** : structure des pages
- **Tailwind CSS** : design et mise en page
- **JavaScript** : interactions et arbre généalogique
- **Material Symbols** : icônes

---

## PHASE 6 : Tests et finalisation

**Durée estimée :** 3-5 jours
**Objectif :** Vérifier que tout fonctionne parfaitement

### Tâches à accomplir :

#### 6.1 Tests sur ordinateur
- [ ] Tester sur navigateur Chrome
- [ ] Tester sur navigateur Firefox
- [ ] Tester sur navigateur Safari (si Mac)
- [ ] Tester sur navigateur Edge
- [ ] Vérifier que toutes les images s'affichent
- [ ] Vérifier que toutes les vidéos se lancent
- [ ] Tester tous les liens de navigation

#### 6.2 Tests responsive (mobile/tablette)
- [ ] Tester sur smartphone (Android)
- [ ] Tester sur smartphone (iPhone)
- [ ] Tester sur tablette
- [ ] Vérifier l'affichage du menu mobile
- [ ] Vérifier la lisibilité des textes
- [ ] Vérifier le chargement des images

#### 6.3 Vérifications de contenu
- [ ] Relire tous les textes (orthographe, grammaire)
- [ ] Vérifier toutes les dates
- [ ] Vérifier tous les noms de personnes
- [ ] Contrôler la cohérence des informations
- [ ] Vérifier que toutes les légendes sont présentes

#### 6.4 Relecture familiale
- [ ] Faire tester le site par 2-3 membres de la famille
- [ ] Recueillir leurs retours et suggestions
- [ ] Noter les erreurs ou oublis signalés
- [ ] Demander validation du contenu historique

#### 6.5 Corrections finales
- [ ] Corriger toutes les erreurs détectées
- [ ] Ajuster selon les retours de la famille
- [ ] Optimiser les éléments trop lents
- [ ] Faire une dernière vérification complète

### Checklist finale :
- [ ] Toutes les pages sont accessibles
- [ ] Toutes les images s'affichent correctement
- [ ] Toutes les vidéos fonctionnent
- [ ] La navigation est fluide
- [ ] Le site est responsive (mobile-friendly)
- [ ] Aucune faute d'orthographe
- [ ] Toutes les informations sont vérifiées
- [ ] La famille a validé le contenu

---

## PHASE 7 : Déploiement et partage

**Durée estimée :** 1-2 jours
**Objectif :** Rendre le site accessible à toute la famille

### Options de partage :

#### Option A : Hébergement web (en ligne)
**Avantages :** Accessible partout, toujours à jour
**Inconvénients :** Nécessite un hébergement, questions de confidentialité

- [ ] Choisir un hébergeur gratuit :
  - GitHub Pages (gratuit, facile)
  - Netlify (gratuit, performant)
  - Vercel (gratuit, moderne)
- [ ] Configurer le déploiement
- [ ] Obtenir l'URL du site
- [ ] Tester l'accès en ligne
- [ ] Partager l'URL avec la famille

**Niveau de confidentialité :**
- [ ] Décider : site public ou protégé par mot de passe ?
- [ ] Configurer la protection si nécessaire

#### Option B : Partage local (clé USB/DVD)
**Avantages :** Contrôle total, confidentialité garantie
**Inconvénients :** Pas de mises à jour automatiques

- [ ] Copier tous les fichiers du site sur clés USB
- [ ] Créer un fichier README.txt avec instructions :
  - "Ouvrir le fichier index.html avec un navigateur"
- [ ] Tester l'ouverture depuis la clé USB
- [ ] Préparer une clé USB par membre de la famille
- [ ] Distribuer lors d'une réunion familiale

#### Option C : Dossier partagé (cloud)
**Avantages :** Accessible en ligne, contrôle des accès
**Inconvénients :** Nécessite un compte cloud

- [ ] Choisir un service :
  - Google Drive
  - Dropbox
  - OneDrive
- [ ] Créer un dossier "Site Familial Dupuis"
- [ ] Y copier tous les fichiers du site
- [ ] Configurer les permissions (lecture seule)
- [ ] Partager le lien avec la famille
- [ ] Envoyer les instructions d'accès

### Tâches finales :

#### 7.1 Documentation
- [ ] Créer un guide d'utilisation simple
- [ ] Expliquer comment naviguer sur le site
- [ ] Documenter comment ajouter du contenu (pour mises à jour futures)

#### 7.2 Communication
- [ ] Rédiger un message d'annonce
- [ ] Envoyer l'annonce à toute la famille
- [ ] Organiser une présentation lors d'une réunion familiale
- [ ] Recueillir les premiers retours

#### 7.3 Maintenance future
- [ ] Prévoir un plan de mise à jour (1 fois par an ?)
- [ ] Désigner un responsable (vous ou quelqu'un d'autre)
- [ ] Créer un système pour collecter les nouveaux contenus

---

## Ressources et outils recommandés

### Outils de numérisation
- **Scanner personnel** ou services de numérisation
- **Applications mobiles :** Adobe Scan, CamScanner, Google PhotoScan
- **Services professionnels :** pour VHS et diapositives

### Outils d'édition et optimisation
- **Photos :** GIMP (gratuit), Photoshop, TinyPNG (en ligne)
- **Vidéos :** HandBrake, VLC Media Player, DaVinci Resolve
- **Documents :** Adobe Acrobat Reader, PDFtk

### Outils de développement
- **Éditeur de code :** Visual Studio Code (gratuit et excellent)
- **Navigateurs pour tests :** Chrome, Firefox, Safari, Edge
- **Outils de debug :** Inspecteur d'éléments des navigateurs

### Hébergement et partage
- **Hébergement gratuit :** GitHub Pages, Netlify, Vercel
- **Cloud storage :** Google Drive, Dropbox, OneDrive
- **Protection par mot de passe :** Netlify Identity, htaccess

### Ressources d'apprentissage
- **HTML/CSS :** MDN Web Docs, W3Schools
- **Tailwind CSS :** Documentation officielle
- **Généalogie :** Geneanet, MyHeritage, Ancestry

---

## Notes et suivi

### Dates importantes
- **Début du projet :** ___/___/______
- **Fin Phase 1 (collecte) :** ___/___/______
- **Fin Phase 2 (organisation) :** ___/___/______
- **Fin Phase 3 (préparation) :** ___/___/______
- **Fin Phase 4 (planification) :** ___/___/______
- **Fin Phase 5 (développement) :** ___/___/______
- **Fin Phase 6 (tests) :** ___/___/______
- **Lancement du site :** ___/___/______

### Membres de la famille impliqués
| Nom | Rôle | Contribution |
|-----|------|--------------|
|     |      |              |
|     |      |              |
|     |      |              |

### Budget estimé
| Poste | Coût estimé | Note |
|-------|-------------|------|
| Numérisation (si service pro) | ___ € | Optionnel |
| Hébergement web (si payant) | ___ €/an | Optionnel, gratuit possible |
| Clés USB (si partage local) | ___ € | 5-10 € par clé |
| Autres | ___ € | |
| **TOTAL** | **___ €** | |

### Défis et solutions
| Défi rencontré | Solution trouvée |
|----------------|------------------|
|                |                  |
|                |                  |

### Idées futures
- [ ] Ajouter une section "Recettes familiales"
- [ ] Créer un forum ou espace de discussion
- [ ] Ajouter une carte interactive des lieux importants
- [ ] Créer une timeline interactive
- [ ] Ajouter une section "Événements à venir"
- [ ] Permettre aux membres d'ajouter des commentaires
- [ ] _______________________________________
- [ ] _______________________________________

---

## Conclusion

Ce plan vous guidera étape par étape dans la création du site familial Dupuis. N'hésitez pas à adapter ce calendrier selon vos contraintes et disponibilités.

**Conseil final :** Avancez à votre rythme, l'important est de créer quelque chose de significatif pour votre famille. Chaque phase peut être ajustée selon vos besoins.

**Contact pour assistance technique :** Claude (moi !) pour toute la Phase 5 (développement).

---

**Document créé le :** 5 novembre 2025
**Dernière mise à jour :** ___/___/______
**Version :** 1.0
