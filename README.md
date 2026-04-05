# 🎱 VN Bingo - Application de Bingo/Loto Serverless

Application web 100% client-side pour gérer des parties de bingo/loto sans serveur backend.

## 🚀 Fonctionnalités

### Page Admin ([index.html](index.html))

- **Configuration personnalisable** :
  - Plage de numéros (min/max)
  - Nombre de colonnes pour l'affichage
  - Durée de l'animation (en secondes)
  - Choix du thème pour l'afficheur (6 thèmes disponibles)
  - Image de fond personnalisée (URL)
  - Position de l'historique (gauche/droite/haut/bas)
  - Ordre d'affichage (ligne/colonne)
  - Décalage des numéros
- **Grille interactive** : Cliquez sur les numéros pour simuler un tirage manuel
- **Statistiques en temps réel** : Nombre tirés, restants, progression
- **Contrôles** :
  - Ouvrir la fenêtre d'affichage
  - Rejouer l'animation du dernier numéro
  - Réinitialiser la partie

### Page Affichage ([display.html](display.html))

- **6 thèmes disponibles** :
  - Classique (violet/mauve)
  - Sombre
  - Océan (bleu)
  - Coucher de soleil (orange/jaune)
  - Forêt (vert)
  - **Pâques** (tons pastel avec cellules en forme d'œufs)
- **Image de fond personnalisée** : Ajoutez votre propre image avec overlay transparent
- **Panneau d'historique intelligent** :
  - Affiche les 5 derniers numéros tirés
  - 4 positions disponibles (gauche/droite/haut/bas)
  - Adaptation automatique selon le ratio d'écran (paysage → côtés, portrait → haut/bas)
  - Centré dans l'espace disponible
  - Mise en valeur du dernier numéro tiré
- **Animation plein écran** : Nouveau numéro affiché en très grand pendant X secondes
- **100% Responsive** : Layout flexbox intelligent qui s'adapte parfaitement à toutes les résolutions
- **Synchronisation en temps réel** : Les changements de configuration et de numéros se reflètent instantanément sans rechargement
- **Visibilité optimisée** :
  - Numéros extra-larges et gras pour une lecture facile
  - Contraste amélioré entre numéros tirés et non-tirés
  - Ombres et effets 3D pour plus de profondeur

## 🌐 Déploiement

Ce projet est déployé sur **GitHub Pages** avec un domaine personnalisé.

📖 **[Voir le guide de déploiement complet](DEPLOYMENT.md)**

Le site est accessible sur : **https://vnbingo.lu-ks.dev**

## 📋 Utilisation

1. **Ouvrir [index.html](index.html)** dans votre navigateur (ou visiter https://vnbingo.lu-ks.dev)
2. **Configurer** la partie selon vos besoins
3. **Cliquer sur "Appliquer la configuration"**
4. **Ouvrir l'affichage** via le bouton "Ouvrir l'affichage"
5. **Cocher les numéros** dans la page admin au fur et à mesure des tirages
6. L'affichage se met à jour **automatiquement** avec une animation

## 🔧 Technique

- **100% Client-side** : Aucun serveur requis
- **localStorage** : Stockage des données et configuration avec timestamps
- **Event Storage** : Synchronisation temps réel entre les pages
- **Polling (100ms)** : Détection des changements dans la même fenêtre
- **CSS Animations** : Animations fluides et performantes
- **Responsive Design** :
  - Flexbox avec propriété `order` pour le positionnement du panneau
  - CSS Grid avec calculs dynamiques pour la grille
  - `clamp()` pour des tailles adaptatives
  - Media queries pour mobile et différents ratios d'écran
  - Détection du ratio d'aspect (landscape/portrait) pour adaptation automatique
- **CSS Variables** : Background images dynamiques avec `--bg-image`
- **Advanced CSS** : border-radius complexe pour les formes d'œufs, backdrop-filter, box-shadows multiples

## Raccourcis & Astuces

- Cliquez sur un numéro tiré pour le **décocher**
- Utilisez "Rejouer l'animation" pour afficher à nouveau le dernier numéro
- La configuration est **sauvegardée automatiquement** et appliquée en temps réel
- Les changements de configuration se reflètent **instantanément** sans rechargement de page
- Les deux pages doivent être ouvertes dans le **même navigateur** pour la synchronisation
- Le panneau d'historique s'adapte automatiquement au ratio de l'écran pour un affichage optimal
- Sur mobile, l'interface bascule automatiquement en mode compact
- La configuration par défaut est appliquée au premier lancement

## Compatibilité

- Chrome/Edge
- Firefox
- Safari
- Mobile (iOS/Android)

## 🎨 Thèmes

1. **Classique** : Dégradé violet/mauve élégant
2. **Sombre** : Parfait pour les environnements peu éclairés
3. **Océan** : Tons bleu rafraîchissants
4. **Coucher de soleil** : Ambiance chaude orange/jaune
5. **Forêt** : Tons verts apaisants
6. **Pâques** : Tons pastel rose/vert/jaune avec cellules en forme d'œufs et historique adapté

**Astuce** : Combinez un thème avec une image de fond personnalisée pour un rendu unique !

## Données

Toutes les données sont stockées localement dans le navigateur :

- `bingoConfig` : Configuration complète de la partie (min, max, colonnes, thème, image de fond, position historique, etc.)
- `bingoDrawnNumbers` : Liste des numéros tirés
- `bingoLastDrawn` : Dernier numéro tiré
- `bingoLastDrawnTime` : Timestamp du dernier tirage (pour la synchronisation)
- `bingoConfigTime` : Timestamp de la dernière modification de configuration (pour la synchronisation en temps réel)

## Exemple d'utilisation

**Bingo classique 1-90** :

- Min: 1, Max: 90
- Colonnes: 10
- Animation: 3 secondes
- Thème: Classique

**Mini bingo 1-30** :

- Min: 1, Max: 30
- Colonnes: 6
- Animation: 2 secondes
- Thème: Océan

**Loto personnalisé** :

- Min: 1, Max: 49
- Colonnes: 7
- Animation: 4 secondes
- Thème: Sunset

**Bingo Pâques avec image de fond** :

- Min: 1, Max: 75
- Colonnes: 9
- Animation: 3 secondes
- Thème: Pâques
- Image de fond: URL de votre image
- Historique: Adaptation automatique

Bon jeu !
