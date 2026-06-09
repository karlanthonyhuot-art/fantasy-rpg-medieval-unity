# 🎮 Fantasy RPG Medieval - Unity

Un RPG médiéval fantastique en 3D développé avec **Unity** et **C#**, combinant les mécaniques de **RuneScape** et **Final Fantasy**.

---

## 📖 Description du projet

**Fantasy RPG Medieval** est un prototype jouable d'un RPG d'action en monde ouvert. Le joueur incarne un aventurier qu'il peut développer progressivement en améliorant ses compétences, son équipement et ses capacités. Le jeu fusionne :

- 🏰 Un **monde ouvert** explorable (villes, donjons, zones sauvages)
- ⚔️ Des **combats en temps réel** contre diverses créatures
- 📊 Un **système de progression** complet (expérience, compétences, statistiques)
- 🛠️ Un **système d'artisanat** pour créer des objets
- 🍖 Une **gestion de ressources** (faim, soif, santé)
- 📜 Un **système de quêtes** (principales et secondaires)
- 🎒 Un **inventaire** et un **système d'équipement**

---

## ✨ Fonctionnalités principales

### Phase 1 - Prototype (Actuellement en développement)

- [x] Initialisation du projet Unity
- [ ] Système de déplacement du personnage (3D)
- [ ] Caméra et interface utilisateur (HUD)
- [ ] Gestion des ressources (faim, soif, santé)
- [ ] Système d'expérience et arbre de compétences
- [ ] Combats en temps réel
- [ ] Système d'ennemis et créatures
- [ ] Système d'équipements
- [ ] Récolte et artisanat
- [ ] Construction du monde (zones exploitables)
- [ ] Système de quêtes et PNJ
- [ ] Sauvegarde/chargement
- [ ] Tests et itérations joueurs

### Phase 2 - Enrichissement (Futur)

- Expansion du contenu (nouvelles zones, quêtes, items)
- Systèmes avancés (guildes, PvP, multiplicateurs)
- Optimisations de performance
- Version mobile/console

---

## 📸 Captures d'écran

*(À ajouter lors du développement)*

---

## 🛠️ Installation & Configuration

### Prérequis

- **Unity 2022 LTS** ou version supérieure
- **Git** installé sur votre machine
- Minimum **8 Go de RAM**
- GPU compatible avec le rendu 3D

### Étapes d'installation

1. **Cloner le dépôt**
   ```bash
   git clone https://github.com/karlanthonyhuot-art/fantasy-rpg-medieval-unity.git
   cd fantasy-rpg-medieval-unity
   ```

2. **Ouvrir le projet dans Unity**
   - Lancez Unity Hub
   - Cliquez sur "Add" → Sélectionnez le dossier du projet
   - Double-cliquez pour ouvrir le projet

3. **Importer les dépendances**
   - Les paquets Unity requis se chargeront automatiquement
   - Vérifiez que tous les imports sont réussis dans la console

4. **Lancer le jeu**
   - Ouvrez la scène `Assets/Scenes/MainMenu.unity`
   - Appuyez sur `Play` (ou Ctrl+P)

---

## 📂 Structure du projet

```
Assets/
├── Scripts/              # Code source (C#)
├── Scenes/               # Scènes Unity
├── Prefabs/              # Modèles réutilisables
├── Models/               # Assets 3D (FBX, blend)
├── Textures/             # Textures 2D
├── Audio/                # Musique et effets sonores
├── Materials/            # Matériaux Unity
├── Animations/           # Fichiers d'animation
└── Resources/            # ScriptableObjects et configurations
```

📖 Voir [`PROJECT_STRUCTURE.md`](./PROJECT_STRUCTURE.md) pour une documentation détaillée.

---

## 🎮 Utilisation / Contrôles de base

*(À documenter lors du développement)*

```
WASD        : Déplacement du personnage
Souris      : Rotation caméra
E           : Interaction
Espace      : Sauter/Esquive
Bouton gauche : Attaque basique
I           : Inventaire
Q           : Quêtes
Échap       : Menu
```

---

## 🤝 Contribution

Les contributions sont les bienvenues ! Nous encourageons les développeurs à participer au projet.

### 📋 Processus de contribution

1. **Fork** le dépôt
2. **Créer une branche** : `git checkout -b feature/ma-fonctionnalité`
3. **Effectuer vos modifications** et tester
4. **Commiter** : `git commit -m "Ajouter ma fonctionnalité"`
5. **Pusher** : `git push origin feature/ma-fonctionnalité`
6. **Soumettre une Pull Request**

📖 Voir [`CONTRIBUTING.md`](./CONTRIBUTING.md) pour les directives complètes.

---

## 🗺️ Feuille de route

### Q2 2026 - Prototype de base
- [ ] Fondations du gameplay (déplacement, combat, quêtes)
- [ ] Monde explorable avec 3-4 zones
- [ ] 5-10 quêtes jouables
- [ ] Playtesting initial

### Q3 2026 - Enrichissement
- [ ] Contenu supplémentaire (zones, quêtes, ennemis)
- [ ] Système de compétences avancé
- [ ] Optimisations de performance

### Q4 2026 - Polish & Release
- [ ] Bug fixes et optimisations
- [ ] Interface utilisateur complète
- [ ] Documentation finale
- [ ] Première version stable

---

## 📊 Système de progression

### Aptitudes (Stats)

- **Force** : Dégâts au combat
- **Agilité** : Vitesse, esquive, tir à l'arc
- **Intelligence** : Puissance magique, points de mana
- **Constitution** : Points de vie, résistance
- **Endurance** : Stamina pour les actions

### Compétences (Skills)

- Maniement des armes (épée, hache, arc, bâton)
- Magie (feu, eau, terre, air)
- Artisanat (forgerie, couture, alchimie)
- Récolte (extraction minière, bûcheronnage, cueillette)
- Exploration (navigation, escalade)

---

## 📝 Conventions de code

Le projet suit les conventions C# standards avec :
- **PascalCase** pour les noms de classes
- **camelCase** pour les variables
- Commentaires XML pour la documentation
- Indentation de 4 espaces

📖 Voir [`CONTRIBUTING.md`](./CONTRIBUTING.md) pour plus de détails.

---

## 📦 Dépendances

- **Unity 2022 LTS+**
- Paquets Unity standard inclus
- Assets provenant de l'Asset Store (à ajouter selon les besoins)

---

## 📄 Licence

Ce projet est sous licence **MIT**. Voir le fichier [`LICENSE`](./LICENSE) pour plus de détails.

---

## 👥 Auteur & Contributeurs

**Créateur Principal** : Karl Anthony Huot

Voir les [contributeurs](https://github.com/karlanthonyhuot-art/fantasy-rpg-medieval-unity/graphs/contributors).

---

## 💬 Questions & Support

- **Issues GitHub** : [Créer une issue](https://github.com/karlanthonyhuot-art/fantasy-rpg-medieval-unity/issues)
- **Discussions** : [Rejoindre les discussions](https://github.com/karlanthonyhuot-art/fantasy-rpg-medieval-unity/discussions)

---

## 🎯 Crédits & Inspirations

- Inspirations : **RuneScape**, **Final Fantasy VII**, **Skyrim**
- Moteur : **Unity Engine**
- Communauté : Merci à tous les contributeurs !

---

**Dernière mise à jour** : Juin 2026  
**État du projet** : 🟡 En développement actif