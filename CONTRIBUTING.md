# 🤝 Guide de contribution

Merci de votre intérêt pour contribuer à **Fantasy RPG Medieval** ! Ce document fournit les directives pour contribuer au projet.

---

## 📜 Code de conduite

Nous nous engageons à créer une communauté accueillante et inclusive. Tous les contributeurs doivent respecter les valeurs suivantes :

- **Respect** : Traitez les autres avec respect et courtoisie
- **Inclusivité** : Accueillez les contributions de tous, indépendamment de l'expérience
- **Transparence** : Communiquez clairement vos intentions et idées
- **Collaboration** : Nous réussissons mieux en travaillant ensemble

---

## 🚀 Avant de commencer

### Vérifications préalables

1. **Lisez le README.md** pour comprendre le projet global
2. **Consultez PROJECT_STRUCTURE.md** pour connaître l'organisation
3. **Vérifiez les issues ouvertes** pour éviter les doublons
4. **Rejoignez les discussions** si vous avez des questions

### Configuration locale

1. **Cloner le dépôt**
   ```bash
   git clone https://github.com/karlanthonyhuot-art/fantasy-rpg-medieval-unity.git
   cd fantasy-rpg-medieval-unity
   ```

2. **Configurer Git**
   ```bash
   git config user.name "Votre Nom"
   git config user.email "votre.email@example.com"
   ```

3. **Installer Unity 2022 LTS ou supérieur**

4. **Ouvrir le projet dans Unity**

---

## 🔄 Workflow de contribution

### Étape 1 : Créer une branche

Toutes les contributions doivent être faites via une branche dédiée.

```bash
# À partir de develop (branche par défaut)
git checkout develop
git pull origin develop

# Créer une nouvelle branche
git checkout -b feature/ma-fonctionnalite
# ou
git checkout -b bugfix/mon-bug
# ou
git checkout -b docs/mise-a-jour-documentation
```

**Convention de nommage de branche** :
- `feature/nom-descriptif` : Nouvelle fonctionnalité
- `bugfix/nom-du-bug` : Correction de bug
- `refactor/nom` : Refactorisation de code
- `docs/nom` : Mises à jour de documentation
- `chore/nom` : Tâches de maintenance

### Étape 2 : Faire vos modifications

**Points importants** :

1. **Respectez les conventions de code** (voir section plus bas)
2. **Une branche = une fonctionnalité/fix**
3. **Testez vos modifications** localement
4. **Committer régulièrement** avec des messages clairs

### Étape 3 : Commits clairs et informatifs

Utilisez des messages de commit descriptifs :

```bash
# ✅ BON
git commit -m "feat: Ajouter système de combat en temps réel

- Implémenter les mécaniques d'attaque/défense
- Ajouter calcul des dégâts
- Intégrer feedback visuel d'impact"

# ❌ MAUVAIS
git commit -m "update stuff"
git commit -m "fix"
```

**Format recommandé** :
```
<type>: <sujet court>

<description détaillée (optionnel)>

<footer avec issue liée (optionnel)>
```

**Types de commits** :
- `feat:` Nouvelle fonctionnalité
- `fix:` Correction de bug
- `docs:` Documentation
- `style:` Formatage, conventions
- `refactor:` Refactorisation sans changement fonctionnel
- `perf:` Optimisations de performance
- `test:` Ajout/modification de tests
- `chore:` Maintenance, dépendances

### Étape 4 : Tester vos changements

Avant de soumettre une PR :

1. **Testez en local** dans Unity
2. **Vérifiez qu'aucune erreur n'apparaît** dans la console
3. **Testez différents scénarios** si applicable
4. **Vérifiez la performance** (pas de lag notable)

### Étape 5 : Push et Pull Request

```bash
# Push votre branche
git push origin feature/ma-fonctionnalite
```

Visitez le dépôt GitHub et cliquez sur "Compare & pull request"

**Remplissez le template PR avec** :

```markdown
## Description
Décrivez brièvement ce que vous avez implémenté.

## Type de changement
- [ ] Nouvelle fonctionnalité
- [ ] Correction de bug
- [ ] Changement de documentation
- [ ] Refactorisation

## Issues liées
Ferme #123

## Checklist
- [ ] Mon code suit les conventions du projet
- [ ] J'ai testé mes changements
- [ ] Pas d'erreurs dans la console Unity
- [ ] J'ai mis à jour la documentation si nécessaire
- [ ] Aucun fichier inutile n'a été commité
```

### Étape 6 : Révision et merge

1. **Mainteneurs** : Révision du code et tests
2. **Demandes de modification** : Apportez les changements si nécessaire
3. **Approbation** : Une fois approuvée, la PR sera fusionnée

---

## 🎨 Conventions de code

### C# / Scripts

#### Formatage général

```csharp
// Indentation : 4 espaces (pas de tabulations)
// Longueur max ligne : 120 caractères (soft limit)
// Encoding : UTF-8

using UnityEngine;
using System.Collections.Generic;

namespace FantasyRPG.Combat
{
    /// <summary>
    /// Gère les mécaniques de combat en temps réel.
    /// </summary>
    public class CombatSystem : MonoBehaviour
    {
        // Contenu...
    }
}
```

#### Nommage

```csharp
// Classes et structs : PascalCase
public class PlayerController { }
public struct DamageInfo { }

// Interfaces : IPascalCase
public interface IDamageable { }
public interface IInteractable { }

// Énums : PascalCase avec valeurs PascalCase
public enum ItemType
{
    Weapon,
    Armor,
    Consumable
}

// Variables privées/protégées : _camelCase ou camelCase
private int _playerHealth;
protected float _attackSpeed;

// Variables publiques : PascalCase
public int PlayerLevel { get; set; }
public string CharacterName;

// Constantes : UPPER_SNAKE_CASE
public const float GRAVITY = 9.81f;
private const int MAX_INVENTORY_SIZE = 64;

// Événements : PascalCase avec "On" préfixe
public event System.Action OnPlayerDeath;
public event System.Action<int> OnExperienceGained;

// Méthodes : PascalCase
public void TakeDamage(float damage) { }
private void UpdateHealth() { }
public bool TryAttack(IDamageable target) { }
```

#### Documentation

```csharp
/// <summary>
/// Calcule les dégâts en tenant compte des défenses et réductions.
/// </summary>
/// <param name="baseDamage">Les dégâts de base de l'attaquant</param>
/// <param name="targetDefense">La défense de la cible</param>
/// <returns>Les dégâts finaux appliqués</returns>
public float CalculateDamage(float baseDamage, float targetDefense)
{
    // Implémentation...
}

// Commentaire sur une ligne pour les détails d'implémentation
float finalDamage = baseDamage * (1 - targetDefense / 100f);
```

#### Organisation des fichiers

```csharp
public class CombatSystem : MonoBehaviour
{
    // 1. Constants
    private const float ATTACK_COOLDOWN = 0.5f;

    // 2. Events
    public event System.Action<IDamageable> OnCombatStarted;

    // 3. Private / Protected fields
    private float _attackTimer;
    protected int _currentCombo;

    // 4. Public properties
    public bool IsInCombat { get; private set; }
    public float AttackSpeed { get; set; }

    // 5. Lifecycle methods (Awake, Start, OnEnable, OnDisable, etc.)
    private void Awake() { }
    private void Start() { }
    private void Update() { }

    // 6. Public methods
    public void StartCombat(IDamageable target) { }
    public void AttackTarget() { }

    // 7. Private / Protected methods
    private void UpdateCombo() { }
    private void ResetCombo() { }

    // 8. Unity callbacks (OnDestroy, OnGUI, etc.)
    private void OnDestroy() { }
}
```

#### Bonnes pratiques

```csharp
// ✅ BON : Vérifier null avant utilisation
if (target != null)
{
    target.TakeDamage(damage);
}

// ✅ BON : Utiliser using pour ressources
using (var reader = new StreamReader(path))
{
    // Utilisation...
}

// ✅ BON : Utiliser des collections typées
private List<Item> inventory = new List<Item>();

// ❌ MAUVAIS : Ne pas vérifier null
target.TakeDamage(damage); // Peut causer NullReferenceException

// ❌ MAUVAIS : Variables non initialisées
private List<Item> inventory; // Null !

// ❌ MAUVAIS : Code dupliqué
if (enemy.health > 0) attack();
// ... plus tard ...
if (boss.health > 0) attack();

// ✅ MIEUX : Utiliser une interface ou classe de base
if (target is IDamageable damageable) attack();
```

### ScriptableObjects

Conservez les ScriptableObjects simples et linéaires :

```csharp
[CreateAssetMenu(fileName = "New Weapon", menuName = "Items/Weapon")]
public class Weapon : ScriptableObject
{
    [SerializeField] private string weaponName;
    [SerializeField] private float damage;
    [SerializeField] private Sprite icon;
    
    public string WeaponName => weaponName;
    public float Damage => damage;
    public Sprite Icon => icon;
}
```

### Sérialisation Unity

```csharp
public class PlayerController : MonoBehaviour
{
    // Variables visibles dans l'inspecteur avec validation
    [SerializeField]
    [Range(0f, 100f)]
    private float moveSpeed = 5f;

    [SerializeField]
    [Range(1, 10)]
    private int jumpForce = 5;

    // Groupes logiques
    [SerializeField]
    private ControlSettings _controls;

    [SerializeField]
    private CombatSettings _combat;

    // Visibilité contrôlée
    [HideInInspector]
    public int score;

    [SerializeField]
    private readonly List<Item> inventory = new List<Item>();

    // Propriétés pour accès sécurisé
    public IReadOnlyList<Item> Inventory => inventory.AsReadOnly();
}

[System.Serializable]
public class ControlSettings
{
    public float sensitivity = 1f;
    public bool invertY = false;
}
```

---

## 🧪 Tests

### Ajouter un test

```csharp
// Assets/Tests/CombatSystemTests.cs
using NUnit.Framework;
using UnityEngine;
using FantasyRPG.Combat;

public class CombatSystemTests
{
    [Test]
    public void TestDamageCalculation()
    {
        var combat = new CombatSystem();
        float damage = combat.CalculateDamage(100f, 20f);
        Assert.AreEqual(80f, damage);
    }

    [Test]
    public void TestAttackCooldown()
    {
        var combat = new CombatSystem();
        combat.Attack();
        Assert.IsFalse(combat.CanAttack());
    }
}
```

---

## 🐛 Reporter un bug

Si vous trouvez un bug :

1. **Vérifiez qu'il n'existe pas déjà** dans les issues
2. **Créez une nouvelle issue** avec le label `bug`
3. **Incluez** :
   - Description du bug
   - Étapes pour reproduire
   - Comportement attendu
   - Comportement actuel
   - Screenshots/vidéo si applicable
   - Informations système (Unity version, OS, GPU)

**Template** :
```markdown
## Description du bug
Décrivez brièvement le problème.

## Étapes pour reproduire
1. Faire ceci
2. Puis faire cela
3. Observer le résultat

## Comportement attendu
Que devrait-il se passer ?

## Comportement actuel
Que se passe-t-il vraiment ?

## Environnement
- Unity: 2022.3 LTS
- OS: Windows 11
- GPU: RTX 3080
```

---

## 💡 Proposer une fonctionnalité

1. **Créez une issue** avec le label `enhancement`
2. **Décrivez** :
   - Le problème qu'elle résout
   - La solution proposée
   - Cas d'usage
   - Alternatives considérées
3. **Attendez le feedback** de la communauté

---

## 📚 Documentation

### Mettre à jour la documentation

- Modifiez les fichiers `.md` appropriés
- Testez le formatage Markdown
- Commitez avec `docs: description`

### Documenter du code

```csharp
/// <summary>
/// Cette méthode fait quelque chose.
/// </summary>
/// <param name="param1">Description du paramètre 1</param>
/// <returns>Description du retour</returns>
/// <remarks>
/// Remarques supplémentaires si nécessaire.
/// Exemple d'utilisation :
/// <code>
/// var result = MyMethod(42);
/// </code>
/// </remarks>
public int MyMethod(int param1) { }
```

---

## 🔍 Checklist avant de soumettre une PR

- [ ] Le code compile sans erreurs
- [ ] Aucune warning dans la console Unity
- [ ] Tests locaux réussis
- [ ] Convention de nommage respectée
- [ ] Code documenté si complexe
- [ ] Pas de fichiers d'assets volumineux committés
- [ ] Branch à jour avec `develop`
- [ ] Description PR claire et détaillée
- [ ] Issues liées mentionnées
- [ ] Aucun commit vide ou inutile

---

## ✅ Processus de révision

### Pour les mainteneurs

1. **Vérifier la qualité du code**
2. **Tester les modifications**
3. **Vérifier la conformité** aux conventions
4. **Laisser des commentaires constructifs**
5. **Approuver ou demander des modifications**

### Pour les contributeurs

1. **Adresser les commentaires** respectueusement
2. **Faire les modifications demandées**
3. **Commiter et pusher** les changements
4. **Marquer comme répondu** les threads résolus

---

## 🏆 Meilleure pratiques pour une contribution réussie

1. **Petites PR** : Préférez plusieurs petites PR à une gigantesque
2. **Tests** : Incluez des tests si possible
3. **Documentation** : Documenter les changements complexes
4. **Communication** : Demandez à l'avance pour des changements majeurs
5. **Respect** : Soyez ouvert aux critiques constructives

---

## 📞 Besoin d'aide ?

- **Questions** : Ouvrez une [discussion](https://github.com/karlanthonyhuot-art/fantasy-rpg-medieval-unity/discussions)
- **Bugs** : Créez une [issue](https://github.com/karlanthonyhuot-art/fantasy-rpg-medieval-unity/issues)
- **Discussions** : Rejoignez nos [discussions GitHub](https://github.com/karlanthonyhuot-art/fantasy-rpg-medieval-unity/discussions)

---

## 🙏 Merci !

Votre contribution rend ce projet meilleur. Nous apprécions votre temps et votre effort !

**Bon code !** 🚀

---

**Dernière mise à jour** : Juin 2026