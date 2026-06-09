# 📂 Structure du Projet Unity - Fantasy RPG Medieval

Ce document décrit l'organisation complète du projet et les conventions de nommage.

---

## 🏗️ Arborescence générale

```
fantasy-rpg-medieval-unity/
├── Assets/                          # Tous les assets du jeu
│   ├── Scripts/                     # Code source C#
│   ├── Scenes/                      # Scènes Unity
│   ├── Prefabs/                     # Préfabriqués réutilisables
│   ├── Models/                      # Assets 3D (FBX, etc.)
│   ├── Textures/                    # Textures 2D
│   ├── Audio/                       # Musique et effets sonores
│   ├── Materials/                   # Matériaux Unity (.mat)
│   ├── Animations/                  # Fichiers d'animation
│   └── Resources/                   # ScriptableObjects et données
├── ProjectSettings/                 # Configuration Unity (géré automatiquement)
├── Packages/                        # Dépendances externe
├── Logs/                            # Fichiers de log (ignoré par .gitignore)
├── Temp/                            # Fichiers temporaires (ignoré par .gitignore)
├── Library/                         # Cache Unity (ignoré par .gitignore)
├── Obj/                             # Données compilées (ignoré par .gitignore)
├── README.md                        # Documentation principale
├── PROJECT_STRUCTURE.md             # Ce fichier
├── CONTRIBUTING.md                  # Guide de contribution
├── LICENSE                          # Licence MIT
└── .gitignore                       # Fichiers à ignorer (configuré pour Unity)
```

---

## 📁 Détail des dossiers

### 🔤 `Assets/Scripts/`

Organisation modulaire par système de jeu :

```
Scripts/
├── Core/                            # Systèmes fondamentaux
│   ├── GameManager.cs               # Gestionnaire principal du jeu
│   ├── SaveManager.cs               # Gestion sauvegarde/chargement
│   ├── InputManager.cs              # Gestion des entrées joueur
│   └── EventSystem.cs               # Système d'événements global
│
├── Player/                          # Systèmes liés au joueur
│   ├── PlayerController.cs          # Contrôle du mouvement
│   ├── PlayerStats.cs               # Stats et aptitudes du joueur
│   ├── PlayerInventory.cs           # Gestion inventaire
│   ├── PlayerHealth.cs              # Santé et survie
│   ├── PlayerExperience.cs          # Gestion XP et niveaux
│   └── SkillTree.cs                 # Arbre de compétences
│
├── Combat/                          # Système de combat
│   ├── CombatSystem.cs              # Logique principale du combat
│   ├── DamageCalculator.cs          # Calcul des dégâts
│   ├── StatusEffect.cs              # Effets de statut (poison, etc.)
│   └── Abilities/
│       ├── Ability.cs               # Classe de base pour capacités
│       ├── MeleeAttack.cs           # Attaques au corps-à-corps
│       ├── RangedAttack.cs          # Attaques à distance
│       └── Spells/
│           ├── FireSpell.cs
│           ├── IceSpell.cs
│           └── HealingSpell.cs
│
├── Enemies/                         # Système d'ennemis
│   ├── EnemyController.cs           # Contrôle des ennemis
│   ├── EnemyStats.cs                # Stats des ennemis
│   ├── EnemyLoot.cs                 # Butin au combat
│   └── AI/
│       ├── AIBehavior.cs            # Classe de base IA
│       ├── MeleeAI.cs               # IA au combat rapproché
│       └── RangedAI.cs              # IA à distance
│
├── UI/                              # Interface utilisateur
│   ├── HUD.cs                       # HUD en jeu (vie, XP, etc.)
│   ├── MenuManager.cs               # Gestion des menus
│   ├── PauseMenu.cs                 # Menu de pause
│   ├── InventoryUI.cs               # Interface inventaire
│   ├── QuestUI.cs                   # Interface quêtes
│   ├── CharacterSheetUI.cs          # Fiche personnage
│   └── DialogueUI.cs                # Interface dialogues
│
├── Quests/                          # Système de quêtes
│   ├── Quest.cs                     # Classe de base quest
│   ├── QuestManager.cs              # Gestionnaire quêtes
│   ├── QuestObjective.cs            # Objectifs de quêtes
│   └── Objectives/
│       ├── KillObjective.cs         # Tuer X ennemis
│       ├── CollectObjective.cs      # Récolter X items
│       └── DeliverObjective.cs      # Livrer items à NPC
│
├── Crafting/                        # Système d'artisanat
│   ├── CraftingSystem.cs            # Logique d'artisanat
│   ├── Recipe.cs                    # Classe recipe
│   ├── CraftingUI.cs                # Interface crafting
│   └── RecipeDatabase.cs            # Base de données recipes
│
├── World/                           # Gestion du monde
│   ├── WorldManager.cs              # Gestionnaire du monde
│   ├── NPCs/
│   │   ├── NPC.cs                   # Classe NPC
│   │   ├── Dialogue.cs              # Système de dialogues
│   │   ├── DialogueTree.cs          # Arbre de dialogue
│   │   └── Merchant.cs              # Marchand NPC
│   ├── Zones/
│   │   ├── Zone.cs                  # Classe zone
│   │   ├── ZoneManager.cs           # Gestion zones
│   │   └── ZoneTransition.cs        # Transitions entre zones
│   └── Interactables/
│       ├── Interactable.cs          # Objet interactif
│       ├── Door.cs                  # Porte
│       ├── Chest.cs                 # Coffre
│       └── GatherableResource.cs    # Ressource à récolter
│
├── Items/                           # Système d'items
│   ├── Item.cs                      # Classe de base item
│   ├── Equipment.cs                 # Équipements
│   ├── Weapon.cs                    # Armes
│   ├── Armor.cs                     # Armures
│   ├── Consumable.cs                # Consommables
│   ├── Resource.cs                  # Ressources brutes
│   └── ItemDatabase.cs              # Base de données items
│
├── Survival/                        # Système de survie
│   ├── HungerSystem.cs              # Gestion faim
│   ├── ThirstSystem.cs              # Gestion soif
│   ├── TemperatureSystem.cs         # Gestion température
│   └── HealthRegen.cs               # Régénération santé
│
└── Utilities/                       # Fonctions utilitaires
    ├── Constants.cs                 # Constantes du jeu
    ├── Extensions.cs                # Extensions C#
    ├── Helpers.cs                   # Fonctions helper
    ├── MathUtils.cs                 # Utilitaires mathématiques
    ├── Logger.cs                    # Système de logging
    └── Pooling/
        └── ObjectPool.cs            # Object pooling
```

---

### 🎬 `Assets/Scenes/`

```
Scenes/
├── MainMenu.unity                   # Menu principal
├── GameWorld.unity                  # Monde de jeu principal
├── LoadingScreen.unity              # Écran de chargement
├── Settings.unity                   # Menu paramètres
├── CharacterCreation.unity          # Création de personnage (futur)
└── Debug/
    ├── TestCombat.unity             # Test combat
    └── TestWorld.unity              # Test monde
```

---

### 📦 `Assets/Prefabs/`

```
Prefabs/
├── Player/
│   ├── PlayerCharacter.prefab       # Joueur principal
│   └── PlayerUI.prefab              # Canvas UI joueur
│
├── Enemies/
│   ├── GoblinEnemy.prefab
│   ├── OrcWarrior.prefab
│   └── DragonBoss.prefab
│
├── NPCs/
│   ├── Merchant.prefab
│   ├── QuestGiver.prefab
│   └── Blacksmith.prefab
│
├── Items/
│   ├── Sword.prefab
│   ├── HealthPotion.prefab
│   └── GoldCoin.prefab
│
├── Environment/
│   ├── Tree.prefab
│   ├── Rock.prefab
│   └── Chest.prefab
│
└── UI/
    ├── HUDCanvas.prefab
    ├── DialogueBox.prefab
    └── InventoryWindow.prefab
```

---

### 🗿 `Assets/Models/`

```
Models/
├── Player/
│   ├── male_character.fbx
│   ├── female_character.fbx
│   └── Animations/
│       ├── idle.anim
│       ├── walk.anim
│       ├── run.anim
│       ├── attack.anim
│       └── death.anim
│
├── Enemies/
│   ├── goblin.fbx
│   ├── orc.fbx
│   └── dragon.fbx
│
├── NPCs/
│   ├── merchant.fbx
│   ├── blacksmith.fbx
│   └── innkeeper.fbx
│
├── Items/
│   ├── sword.fbx
│   ├── shield.fbx
│   ├── potion.fbx
│   └── armor/
│       ├── helmet.fbx
│       ├── chestplate.fbx
│       └── boots.fbx
│
└── Environment/
    ├── village_house.fbx
    ├── dungeon_tile.fbx
    ├── tree.fbx
    ├── rock.fbx
    └── chest.fbx
```

---

### 🎨 `Assets/Textures/`

```
Textures/
├── Characters/
│   ├── male_skin.png
│   ├── armor_metallic.png
│   └── cloth_fabric.png
│
├── Items/
│   ├── sword_texture.png
│   ├── potion_color.png
│   └── gold_coin.png
│
└── Environment/
    ├── grass.png
    ├── stone_wall.png
    ├── wood_texture.png
    └── sky_skybox.png
```

---

### 🔊 `Assets/Audio/`

```
Audio/
├── Music/
│   ├── MainMenu.ogg
│   ├── Exploration.ogg
│   ├── Combat.ogg
│   └── Boss.ogg
│
├── SFX/
│   ├── Combat/
│   │   ├── sword_slash.wav
│   │   ├── magic_cast.wav
│   │   └── hit_impact.wav
│   ├── UI/
│   │   ├── button_click.wav
│   │   └── menu_open.wav
│   └── Environment/
│       ├── step_grass.wav
│       ├── step_stone.wav
│       └── door_open.wav
│
└── Voice/
    ├── quest_giver_greeting.ogg
    └── npc_dialogue.ogg
```

---

### 💾 `Assets/Resources/`

**Important** : Ce dossier contient uniquement les données chargées dynamiquement via `Resources.Load()`.

```
Resources/
├── Items/
│   ├── Weapons/
│   │   ├── sword_common.asset
│   │   └── axe_rare.asset
│   ├── Armor/
│   │   └── helmet_iron.asset
│   └── Consumables/
│       └── potion_health.asset
│
├── Quests/
│   ├── quest_goblin_hunt.asset
│   └── quest_deliver_package.asset
│
├── NPCs/
│   ├── merchant_stats.asset
│   └── npc_dialogue_tree.asset
│
├── Recipes/
│   ├── iron_sword_recipe.asset
│   └── health_potion_recipe.asset
│
└── GameData/
    ├── game_settings.asset
    └── difficulty_config.asset
```

---

### 🎨 `Assets/Materials/`

```
Materials/
├── Characters/
│   ├── player_skin.mat
│   └── enemy_goblin.mat
│
├── Items/
│   ├── metal_sword.mat
│   └── magic_staff.mat
│
└── Environment/
    ├── grass.mat
    ├── stone_wall.mat
    └── water.mat
```

---

## 🎯 Conventions de nommage

### Scripts C#

```csharp
// Classes : PascalCase
public class PlayerController { }
public class EnemyAI { }

// Variables : camelCase
private int playerLevel;
public string characterName;

// Constantes : UPPER_SNAKE_CASE
private const float GRAVITY = 9.81f;
public static readonly int MAX_INVENTORY_SIZE = 64;

// Méthodes : PascalCase
public void TakeDamage(float damage) { }
private void UpdateHealth() { }

// Propriétés : PascalCase
public float Health { get; private set; }
public int Level { get; set; }

// Interfaces : IPascalCase
public interface IDamageable { }
public interface IInteractable { }

// Énumérations : PascalCase
public enum ItemType { Weapon, Armor, Consumable }
public enum ElementType { Fire, Water, Earth, Air }
```

### Assets

```
// Scènes
MainMenu.unity
GameWorld.unity

// Préfabriqués
PlayerCharacter.prefab
GoblinEnemy.prefab
HealthPotion.prefab

// Matériaux
Metal_Sword.mat
Grass_Ground.mat

// Textures
player_skin_diffuse.png
goblin_normal_map.png
stone_roughness.png

// Audio
combat_music_exploration.ogg
sword_slash_sfx.wav

// ScriptableObjects
sword_common_item.asset
quest_goblin_hunt.asset
```

---

## 📋 Checklist de création d'une nouvelle fonctionnalité

Quand vous ajoutez une nouvelle fonctionnalité, suivez cette checklist :

- [ ] Créer le dossier approprié dans `Scripts/`
- [ ] Nommer correctement tous les fichiers et classes
- [ ] Ajouter des commentaires XML en haut de chaque classe
- [ ] Créer les ScriptableObjects nécessaires dans `Resources/`
- [ ] Ajouter les préfabriqués correspondants dans `Prefabs/`
- [ ] Créer les scènes de test si nécessaire dans `Scenes/Debug/`
- [ ] Ajouter les assets 3D dans `Models/`
- [ ] Ajouter les textures dans `Textures/`
- [ ] Ajouter les sons dans `Audio/`
- [ ] Documenter dans ce fichier

---

## 🔄 Workflow de versioning

```
Branche principale : main
Branche de développement : develop
Branches de fonctionnalités : feature/nom-fonctionnalité
Branches de corrections : bugfix/nom-bug
Branches de release : release/version
```

---

## 🚀 Optimisations recommandées

1. **Object Pooling** : Utiliser pour les projectiles, effets VFX
2. **LOD (Level of Detail)** : Pour les modèles 3D lointains
3. **Occlusion Culling** : Pour les zones complexes
4. **Texture Atlasing** : Regrouper les textures de UI
5. **Audio Pooling** : Limiter le nombre de sources audio simultanées

---

**Dernière mise à jour** : Juin 2026