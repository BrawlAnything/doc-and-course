# Fondamentaux Unity et C# pour Brawl Anything

**Auteur:** Manus AI  
**Date:** 8 janvier 2025  
**Niveau:** Débutant à Intermédiaire  
**Durée estimée:** 30 minutes (version courte) / 4-6 heures (version complète)  
**Prérequis:** Connaissances de base en programmation

## Table des matières

1. [Introduction](#introduction)
2. [Version Courte - Démarrage Rapide](#version-courte---démarrage-rapide)
3. [Cours Complet](#cours-complet)
   - [3.1 Introduction à Unity et l'Écosystème](#31-introduction-à-unity-et-lécosystème)
   - [3.2 Bases du C# pour Unity](#32-bases-du-c-pour-unity)
   - [3.3 Architecture des GameObjects et Components](#33-architecture-des-gameobjects-et-components)
   - [3.4 Système de Scènes et Navigation](#34-système-de-scènes-et-navigation)
   - [3.5 Gestion des Assets et Ressources](#35-gestion-des-assets-et-ressources)
   - [3.6 Architecture du Projet Brawl Anything](#36-architecture-du-projet-brawl-anything)
4. [Ressources et Références](#ressources-et-références)

## Introduction

Unity est l'un des moteurs de jeu les plus populaires au monde, particulièrement adapté au développement mobile et à la réalité augmentée. Dans le contexte du projet Brawl Anything, Unity sert de plateforme principale pour créer une expérience de combat en réalité augmentée innovante qui transforme les objets du monde réel en personnages de combat virtuels.

Ce chapitre vous guidera à travers les concepts fondamentaux d'Unity et du langage C#, en mettant l'accent sur les aspects spécifiquement pertinents pour le développement de Brawl Anything. Vous apprendrez non seulement les bases techniques, mais aussi comment ces concepts s'appliquent concrètement dans l'architecture du projet.

### Objectifs d'apprentissage

À la fin de ce chapitre, vous serez capable de :
- Comprendre l'écosystème Unity et ses composants principaux
- Maîtriser les concepts fondamentaux du C# dans le contexte Unity
- Créer et organiser des GameObjects avec leurs Components
- Gérer les scènes et la navigation dans une application Unity
- Optimiser la gestion des assets pour un projet mobile
- Comprendre l'architecture spécifique du projet Brawl Anything

### Contexte dans Brawl Anything

Brawl Anything utilise Unity comme moteur principal pour plusieurs raisons stratégiques. Premièrement, Unity offre un excellent support pour la réalité augmentée via AR Foundation, essentiel pour notre système de détection d'objets et de placement de personnages virtuels. Deuxièmement, l'écosystème Unity facilite l'intégration avec Firebase pour l'authentification et le stockage cloud, ainsi qu'avec Nakama pour le multijoueur temps réel. Enfin, Unity permet un déploiement efficace sur Android avec des optimisations spécifiques aux appareils mobiles.

## Version Courte - Démarrage Rapide

### Résumé Exécutif

Unity est un moteur de jeu basé sur une architecture de GameObjects et Components, où chaque élément du jeu est représenté par un GameObject auquel on attache des Components pour définir son comportement. Le langage C# sert à créer des scripts qui contrôlent la logique de jeu. Dans Brawl Anything, cette architecture permet de gérer dynamiquement les personnages générés par l'IA, les interactions AR, et la synchronisation multijoueur.

### Setup Rapide Unity

Pour commencer rapidement avec Unity pour Brawl Anything :

1. **Installation Unity Hub et Unity 2022.3 LTS**
   ```bash
   # Télécharger Unity Hub depuis unity.com
   # Installer Unity 2022.3 LTS avec modules Android et AR Foundation
   ```

2. **Configuration du projet**
   ```csharp
   // Structure de base d'un script Unity
   using UnityEngine;
   using BrawlAnything.Core;

   namespace BrawlAnything.Gameplay
   {
       public class BasicGameObject : MonoBehaviour
       {
           void Start()
           {
               Debug.Log("GameObject initialisé pour Brawl Anything");
           }
           
           void Update()
           {
               // Logique de mise à jour frame par frame
           }
       }
   }
   ```

3. **Concepts essentiels**
   - **GameObject** : Conteneur pour tous les éléments du jeu
   - **Component** : Fonctionnalités attachées aux GameObjects
   - **MonoBehaviour** : Classe de base pour les scripts Unity
   - **Transform** : Position, rotation, échelle de chaque GameObject

### Code Essentiel pour Brawl Anything

```csharp
// Exemple de gestionnaire de personnage de base
using UnityEngine;
using BrawlAnything.Character;

public class CharacterController : MonoBehaviour
{
    [SerializeField] private float health = 100f;
    [SerializeField] private float attackPower = 25f;
    
    private Transform characterTransform;
    
    void Awake()
    {
        characterTransform = transform;
    }
    
    public void TakeDamage(float damage)
    {
        health -= damage;
        if (health <= 0)
        {
            DestroyCharacter();
        }
    }
    
    private void DestroyCharacter()
    {
        // Animation de destruction
        Destroy(gameObject);
    }
}
```

### Navigation vers Version Complète

Pour un apprentissage approfondi, consultez les sections suivantes :
- [Architecture des GameObjects](#33-architecture-des-gameobjects-et-components) pour comprendre le système de components
- [C# pour Unity](#32-bases-du-c-pour-unity) pour maîtriser le langage
- [Architecture Brawl Anything](#36-architecture-du-projet-brawl-anything) pour l'implémentation spécifique




## Cours Complet

### 3.1 Introduction à Unity et l'Écosystème

Unity Technologies a révolutionné le développement de jeux en démocratisant l'accès à des outils de création de qualité professionnelle. Lancé en 2005, Unity est devenu le moteur de jeu le plus utilisé au monde, alimentant plus de 50% des jeux mobiles et une grande partie des applications de réalité augmentée et virtuelle [1]. Cette popularité s'explique par sa philosophie de développement accessible, son écosystème riche, et sa capacité à déployer sur plus de 25 plateformes différentes.

#### L'Écosystème Unity

L'écosystème Unity se compose de plusieurs éléments interconnectés qui forment un environnement de développement complet. Au cœur de cet écosystème se trouve l'Unity Editor, l'interface de développement intégrée qui permet de créer, tester et optimiser les projets. L'Editor intègre un système de fenêtres modulaires comprenant la Scene View pour la visualisation 3D, la Game View pour les tests en temps réel, l'Inspector pour la configuration des objets, et la Project Window pour la gestion des assets.

Le Unity Asset Store constitue un autre pilier fondamental de l'écosystème, offrant une marketplace où les développeurs peuvent acquérir des assets, des outils, et des extensions créés par la communauté. Pour Brawl Anything, l'Asset Store nous permet d'accéder à des solutions pré-construites pour l'AR, des systèmes de particules avancés, et des outils d'optimisation mobile, accélérant considérablement le développement.

Unity Cloud Services complète l'écosystème en fournissant des services backend intégrés. Unity Analytics offre des insights détaillés sur le comportement des joueurs, Unity Cloud Build automatise la compilation et la distribution, tandis qu'Unity Collaborate facilite le travail en équipe. Dans le contexte de Brawl Anything, ces services nous permettent de monitorer les performances du jeu, d'automatiser les builds Android, et de synchroniser le travail de l'équipe de développement.

#### Architecture Technique d'Unity

Unity repose sur une architecture modulaire sophistiquée qui sépare clairement les responsabilités entre les différents systèmes. Le moteur de rendu Unity utilise une approche multi-threaded qui optimise l'utilisation des ressources processeur et graphiques. Cette architecture est particulièrement importante pour Brawl Anything, car elle permet de maintenir des performances fluides même lors du traitement simultané des données AR, de la génération de personnages par IA, et de la synchronisation multijoueur.

Le système de scripting Unity utilise Mono, une implémentation open-source du framework .NET, permettant l'utilisation du C# comme langage principal. Cette approche offre plusieurs avantages : une syntaxe moderne et expressive, un système de types robuste, une gestion automatique de la mémoire via le garbage collector, et une intégration native avec l'écosystème .NET. Pour Brawl Anything, cela signifie que nous pouvons utiliser des bibliothèques .NET existantes pour des tâches comme la sérialisation JSON, les communications réseau, et le traitement d'images.

Le moteur physique intégré, basé sur NVIDIA PhysX, gère les collisions, la dynamique des corps rigides, et les simulations de fluides. Dans Brawl Anything, ce système est crucial pour le réalisme des combats, la détection des impacts, et l'interaction entre les personnages virtuels et l'environnement AR. Unity optimise automatiquement les calculs physiques en utilisant des techniques comme le spatial partitioning et le broad-phase collision detection.

#### Unity et le Développement Mobile

Unity excelle particulièrement dans le développement mobile grâce à ses optimisations spécifiques et ses outils de profilage avancés. Le moteur adapte automatiquement le rendu en fonction des capacités de l'appareil, utilisant des techniques comme le level-of-detail (LOD) automatique, la compression de textures adaptative, et l'occlusion culling intelligent. Ces optimisations sont essentielles pour Brawl Anything, qui doit fonctionner sur une large gamme d'appareils Android avec des capacités variables.

Le système de build Unity pour Android intègre directement le SDK Android et permet une configuration fine des paramètres de compilation. Il gère automatiquement la conversion du bytecode .NET vers le format Android, l'optimisation des assets, et la génération des manifestes appropriés. Pour Brawl Anything, cela inclut la configuration des permissions AR, l'intégration des bibliothèques natives pour l'IA, et l'optimisation de la taille de l'APK.

Unity propose également des outils de profilage mobile sophistiqués qui permettent d'analyser les performances en temps réel sur l'appareil cible. Le Unity Profiler peut monitorer l'utilisation CPU, GPU, mémoire, et réseau, fournissant des insights précieux pour l'optimisation. Dans le contexte de Brawl Anything, ces outils nous aident à identifier les goulots d'étranglement lors de la génération de personnages, à optimiser les shaders AR, et à minimiser la consommation de batterie.

#### Intégration avec les Technologies Modernes

Unity s'intègre naturellement avec les technologies modernes utilisées dans Brawl Anything. AR Foundation, le framework AR d'Unity, abstrait les différences entre ARCore (Android) et ARKit (iOS), permettant un développement cross-platform simplifié. Cette abstraction est cruciale pour Brawl Anything, car elle nous permet de nous concentrer sur la logique de jeu plutôt que sur les spécificités techniques de chaque plateforme AR.

L'intégration avec Firebase est facilitée par le Firebase SDK pour Unity, qui fournit des APIs C# natives pour tous les services Firebase. Cette intégration permet à Brawl Anything d'utiliser Firebase Authentication pour la gestion des utilisateurs, Firestore pour le stockage des données de jeu, Firebase Storage pour les assets générés par l'IA, et Firebase Remote Config pour les mises à jour de configuration en temps réel.

Unity supporte également l'intégration avec des services tiers via des packages et des plugins. Pour Brawl Anything, cela inclut l'intégration avec Nakama pour le multijoueur, les APIs Stability AI pour la génération de personnages, et divers services de monitoring et d'analytics. Le Package Manager d'Unity simplifie la gestion de ces dépendances, permettant des mises à jour automatiques et une résolution intelligente des conflits de versions.

#### Workflow de Développement Unity

Le workflow de développement Unity suit un cycle itératif qui favorise le prototypage rapide et l'amélioration continue. Ce cycle commence par la conception dans l'Editor, où les développeurs assemblent les GameObjects, configurent les Components, et testent les interactions. La phase de scripting permet d'implémenter la logique métier en C#, avec un système de hot-reload qui permet de tester les modifications sans redémarrer l'application.

Le système de préfabriqués (Prefabs) d'Unity facilite la réutilisation et la maintenance du code. Dans Brawl Anything, nous utilisons des Prefabs pour les personnages de combat, les éléments d'interface utilisateur, et les effets visuels. Cette approche garantit la cohérence visuelle et comportementale tout en simplifiant les mises à jour globales.

Unity intègre également des outils de versioning et de collaboration. Unity Version Control (anciennement Plastic SCM) est optimisé pour les projets Unity, gérant intelligemment les conflits sur les assets binaires et les scènes. Pour Brawl Anything, nous utilisons Git avec Git LFS pour les gros assets, complété par des conventions de nommage strictes et une organisation hiérarchique claire des dossiers.

Le processus de build et de déploiement Unity peut être automatisé via Unity Cloud Build ou des scripts personnalisés. Cette automatisation est essentielle pour Brawl Anything, permettant des builds quotidiennes pour les tests, des déploiements automatiques vers les stores d'applications, et une intégration continue avec notre pipeline DevOps.



### 3.2 Bases du C# pour Unity

Le langage C# (prononcé "C-Sharp") constitue le pilier du développement Unity moderne. Créé par Microsoft dans le cadre de l'initiative .NET, C# combine la puissance du C++ avec la simplicité du Visual Basic, offrant un langage orienté objet robuste et expressif [2]. Dans le contexte d'Unity, C# permet de créer des scripts qui définissent le comportement des GameObjects, gèrent les interactions utilisateur, et orchestrent la logique complexe de jeux comme Brawl Anything.

#### Syntaxe et Concepts Fondamentaux

La syntaxe C# dans Unity suit les conventions standard du langage, avec quelques spécificités liées à l'environnement de jeu. Chaque script Unity hérite généralement de la classe MonoBehaviour, qui fournit l'interface entre le code C# et le moteur Unity. Cette héritage donne accès aux méthodes de cycle de vie Unity comme Start(), Update(), et OnDestroy(), essentielles pour contrôler le comportement des objets de jeu.

```csharp
using UnityEngine;
using BrawlAnything.Core;

namespace BrawlAnything.Character
{
    public class CharacterBehavior : MonoBehaviour
    {
        // Variables sérialisées visibles dans l'Inspector
        [SerializeField] private float moveSpeed = 5.0f;
        [SerializeField] private float jumpForce = 10.0f;
        
        // Variables privées pour la logique interne
        private Rigidbody characterRigidbody;
        private bool isGrounded = true;
        
        // Propriétés publiques pour l'accès contrôlé
        public float Health { get; private set; } = 100f;
        public bool IsAlive => Health > 0;
        
        // Méthode appelée à l'initialisation
        void Awake()
        {
            characterRigidbody = GetComponent<Rigidbody>();
            if (characterRigidbody == null)
            {
                Debug.LogError("Rigidbody component manquant sur " + gameObject.name);
            }
        }
        
        // Méthode appelée au premier frame
        void Start()
        {
            InitializeCharacter();
        }
        
        // Méthode appelée à chaque frame
        void Update()
        {
            HandleInput();
            UpdateCharacterState();
        }
        
        private void InitializeCharacter()
        {
            // Configuration initiale du personnage
            Health = 100f;
            transform.position = Vector3.zero;
        }
        
        private void HandleInput()
        {
            // Gestion des entrées utilisateur
            float horizontal = Input.GetAxis("Horizontal");
            float vertical = Input.GetAxis("Vertical");
            
            Vector3 movement = new Vector3(horizontal, 0, vertical) * moveSpeed * Time.deltaTime;
            transform.Translate(movement);
        }
        
        private void UpdateCharacterState()
        {
            // Mise à jour de l'état du personnage
            CheckGroundStatus();
            UpdateAnimations();
        }
        
        private void CheckGroundStatus()
        {
            // Vérification si le personnage touche le sol
            isGrounded = Physics.Raycast(transform.position, Vector3.down, 1.1f);
        }
        
        private void UpdateAnimations()
        {
            // Mise à jour des animations basée sur l'état
            // Implémentation spécifique aux animations
        }
    }
}
```

#### Gestion de la Mémoire et Performance

La gestion de la mémoire en C# Unity nécessite une attention particulière, surtout pour les applications mobiles comme Brawl Anything. Unity utilise le Garbage Collector (GC) de Mono pour gérer automatiquement la mémoire, mais des allocations fréquentes peuvent causer des pauses perceptibles lors du nettoyage. Il est donc crucial d'adopter des pratiques qui minimisent les allocations dans les méthodes appelées fréquemment comme Update().

```csharp
public class OptimizedCharacterController : MonoBehaviour
{
    // Réutilisation d'objets pour éviter les allocations
    private Vector3 cachedPosition;
    private Vector3 cachedMovement;
    private readonly List<Collider> nearbyColliders = new List<Collider>();
    
    // Pool d'objets pour les effets visuels
    private readonly Queue<GameObject> effectPool = new Queue<GameObject>();
    
    void Update()
    {
        // Éviter les allocations dans Update()
        cachedPosition = transform.position;
        
        // Réutiliser les collections existantes
        nearbyColliders.Clear();
        Physics.OverlapSphereNonAlloc(cachedPosition, 5f, nearbyColliders.ToArray());
        
        // Utiliser des pools d'objets pour les effets temporaires
        if (Input.GetKeyDown(KeyCode.Space))
        {
            GameObject effect = GetPooledEffect();
            if (effect != null)
            {
                effect.transform.position = cachedPosition;
                effect.SetActive(true);
            }
        }
    }
    
    private GameObject GetPooledEffect()
    {
        if (effectPool.Count > 0)
        {
            return effectPool.Dequeue();
        }
        
        // Créer un nouvel effet si le pool est vide
        return Instantiate(effectPrefab);
    }
    
    public void ReturnEffectToPool(GameObject effect)
    {
        effect.SetActive(false);
        effectPool.Enqueue(effect);
    }
}
```

#### Programmation Orientée Objet dans Unity

Unity encourage l'utilisation des principes de la programmation orientée objet pour créer du code maintenable et extensible. L'encapsulation permet de protéger les données internes des classes tout en exposant des interfaces publiques claires. L'héritage facilite la réutilisation de code et la création de hiérarchies logiques, tandis que le polymorphisme permet de traiter différents types d'objets de manière uniforme.

```csharp
// Classe de base abstraite pour tous les personnages
public abstract class BaseCharacter : MonoBehaviour
{
    [SerializeField] protected float maxHealth = 100f;
    [SerializeField] protected float currentHealth;
    [SerializeField] protected float attackPower = 25f;
    
    // Propriétés virtuelles pouvant être redéfinies
    public virtual float Health => currentHealth;
    public virtual bool IsAlive => currentHealth > 0;
    
    // Méthodes abstraites devant être implémentées
    public abstract void Attack(BaseCharacter target);
    public abstract void TakeDamage(float damage);
    
    // Méthodes virtuelles avec implémentation par défaut
    public virtual void Initialize()
    {
        currentHealth = maxHealth;
    }
    
    protected virtual void Die()
    {
        // Logique de mort commune
        gameObject.SetActive(false);
        OnCharacterDied?.Invoke(this);
    }
    
    // Événements pour la communication découplée
    public event System.Action<BaseCharacter> OnCharacterDied;
    public event System.Action<float> OnHealthChanged;
}

// Implémentation spécifique pour les personnages joueurs
public class PlayerCharacter : BaseCharacter
{
    [SerializeField] private float regenerationRate = 2f;
    
    public override void Attack(BaseCharacter target)
    {
        if (target != null && target.IsAlive)
        {
            target.TakeDamage(attackPower);
            // Effets visuels et sonores spécifiques au joueur
            PlayAttackAnimation();
            PlayAttackSound();
        }
    }
    
    public override void TakeDamage(float damage)
    {
        currentHealth = Mathf.Max(0, currentHealth - damage);
        OnHealthChanged?.Invoke(currentHealth);
        
        if (!IsAlive)
        {
            Die();
        }
        else
        {
            // Effets de dégâts pour le joueur
            PlayDamageEffect();
        }
    }
    
    void Update()
    {
        // Régénération de santé pour les joueurs
        if (IsAlive && currentHealth < maxHealth)
        {
            currentHealth = Mathf.Min(maxHealth, currentHealth + regenerationRate * Time.deltaTime);
            OnHealthChanged?.Invoke(currentHealth);
        }
    }
    
    private void PlayAttackAnimation()
    {
        // Implémentation de l'animation d'attaque
    }
    
    private void PlayAttackSound()
    {
        // Implémentation du son d'attaque
    }
    
    private void PlayDamageEffect()
    {
        // Implémentation des effets de dégâts
    }
}

// Implémentation pour les personnages IA
public class AICharacter : BaseCharacter
{
    [SerializeField] private float aggressionLevel = 0.7f;
    [SerializeField] private float detectionRange = 10f;
    
    private BaseCharacter currentTarget;
    
    public override void Attack(BaseCharacter target)
    {
        if (target != null && target.IsAlive)
        {
            float actualDamage = attackPower * aggressionLevel;
            target.TakeDamage(actualDamage);
            
            // IA spécifique : adaptation du comportement
            AdaptBehaviorAfterAttack();
        }
    }
    
    public override void TakeDamage(float damage)
    {
        currentHealth = Mathf.Max(0, currentHealth - damage);
        
        // IA spécifique : réaction aux dégâts
        if (IsAlive)
        {
            IncreaseAggression();
        }
        else
        {
            Die();
        }
    }
    
    void Update()
    {
        if (IsAlive)
        {
            FindTarget();
            if (currentTarget != null)
            {
                MoveTowardsTarget();
                if (Vector3.Distance(transform.position, currentTarget.transform.position) < 2f)
                {
                    Attack(currentTarget);
                }
            }
        }
    }
    
    private void FindTarget()
    {
        // Logique de recherche de cible pour l'IA
        Collider[] nearbyObjects = Physics.OverlapSphere(transform.position, detectionRange);
        foreach (var collider in nearbyObjects)
        {
            var character = collider.GetComponent<PlayerCharacter>();
            if (character != null && character.IsAlive)
            {
                currentTarget = character;
                break;
            }
        }
    }
    
    private void MoveTowardsTarget()
    {
        if (currentTarget != null)
        {
            Vector3 direction = (currentTarget.transform.position - transform.position).normalized;
            transform.position += direction * 3f * Time.deltaTime;
        }
    }
    
    private void AdaptBehaviorAfterAttack()
    {
        // Adaptation du comportement après attaque
        aggressionLevel = Mathf.Min(1f, aggressionLevel + 0.1f);
    }
    
    private void IncreaseAggression()
    {
        // Augmentation de l'agressivité après avoir subi des dégâts
        aggressionLevel = Mathf.Min(1f, aggressionLevel + 0.2f);
    }
}
```

#### Gestion des Événements et Délégués

Le système d'événements C# est particulièrement puissant dans Unity pour créer des architectures découplées. Les événements permettent aux objets de communiquer sans avoir de références directes les uns aux autres, facilitant la maintenance et l'extensibilité du code. Dans Brawl Anything, nous utilisons extensivement les événements pour gérer les interactions entre les personnages, les mises à jour de l'interface utilisateur, et la synchronisation multijoueur.

```csharp
// Gestionnaire d'événements centralisé pour Brawl Anything
public static class GameEvents
{
    // Événements de combat
    public static event System.Action<BaseCharacter, BaseCharacter> OnCombatStarted;
    public static event System.Action<BaseCharacter> OnCharacterDefeated;
    public static event System.Action<float> OnDamageDealt;
    
    // Événements d'interface utilisateur
    public static event System.Action<string> OnUIMessageDisplayed;
    public static event System.Action<float> OnHealthBarUpdated;
    
    // Événements de jeu
    public static event System.Action OnGameStarted;
    public static event System.Action OnGameEnded;
    public static event System.Action<int> OnScoreUpdated;
    
    // Méthodes pour déclencher les événements
    public static void TriggerCombatStarted(BaseCharacter attacker, BaseCharacter defender)
    {
        OnCombatStarted?.Invoke(attacker, defender);
    }
    
    public static void TriggerCharacterDefeated(BaseCharacter character)
    {
        OnCharacterDefeated?.Invoke(character);
    }
    
    public static void TriggerDamageDealt(float damage)
    {
        OnDamageDealt?.Invoke(damage);
    }
}

// Exemple d'utilisation des événements dans un gestionnaire de combat
public class CombatManager : MonoBehaviour
{
    void OnEnable()
    {
        // S'abonner aux événements
        GameEvents.OnCombatStarted += HandleCombatStarted;
        GameEvents.OnCharacterDefeated += HandleCharacterDefeated;
    }
    
    void OnDisable()
    {
        // Se désabonner des événements pour éviter les fuites mémoire
        GameEvents.OnCombatStarted -= HandleCombatStarted;
        GameEvents.OnCharacterDefeated -= HandleCharacterDefeated;
    }
    
    private void HandleCombatStarted(BaseCharacter attacker, BaseCharacter defender)
    {
        Debug.Log($"Combat commencé entre {attacker.name} et {defender.name}");
        // Logique de début de combat
        StartCombatSequence(attacker, defender);
    }
    
    private void HandleCharacterDefeated(BaseCharacter character)
    {
        Debug.Log($"{character.name} a été vaincu");
        // Logique de fin de combat
        EndCombatSequence(character);
    }
    
    private void StartCombatSequence(BaseCharacter attacker, BaseCharacter defender)
    {
        // Implémentation de la séquence de combat
    }
    
    private void EndCombatSequence(BaseCharacter defeatedCharacter)
    {
        // Implémentation de la fin de combat
    }
}
```

#### Coroutines et Programmation Asynchrone

Les coroutines Unity offrent un moyen élégant de gérer les opérations asynchrones et les séquences temporelles sans bloquer le thread principal. Cette fonctionnalité est particulièrement utile dans Brawl Anything pour gérer les animations de combat, les délais d'attaque, et les opérations réseau. Les coroutines permettent de créer du code séquentiel lisible tout en maintenant la réactivité de l'application.

```csharp
public class CombatSequenceManager : MonoBehaviour
{
    [SerializeField] private float attackDuration = 1.5f;
    [SerializeField] private float recoveryTime = 0.5f;
    
    // Coroutine pour gérer une séquence d'attaque complète
    public IEnumerator ExecuteAttackSequence(BaseCharacter attacker, BaseCharacter target)
    {
        // Phase de préparation
        yield return StartCoroutine(PrepareAttack(attacker));
        
        // Phase d'attaque
        yield return StartCoroutine(ExecuteAttack(attacker, target));
        
        // Phase de récupération
        yield return StartCoroutine(RecoverFromAttack(attacker));
        
        // Notification de fin de séquence
        GameEvents.TriggerCombatStarted(attacker, target);
    }
    
    private IEnumerator PrepareAttack(BaseCharacter attacker)
    {
        Debug.Log($"{attacker.name} prépare son attaque");
        
        // Animation de préparation
        float elapsedTime = 0f;
        Vector3 originalPosition = attacker.transform.position;
        
        while (elapsedTime < 0.5f)
        {
            // Mouvement de préparation
            float progress = elapsedTime / 0.5f;
            attacker.transform.position = originalPosition + Vector3.back * Mathf.Sin(progress * Mathf.PI) * 0.5f;
            
            elapsedTime += Time.deltaTime;
            yield return null; // Attendre le prochain frame
        }
        
        attacker.transform.position = originalPosition;
    }
    
    private IEnumerator ExecuteAttack(BaseCharacter attacker, BaseCharacter target)
    {
        Debug.Log($"{attacker.name} attaque {target.name}");
        
        Vector3 startPosition = attacker.transform.position;
        Vector3 targetPosition = target.transform.position;
        
        float elapsedTime = 0f;
        
        // Mouvement vers la cible
        while (elapsedTime < attackDuration * 0.6f)
        {
            float progress = elapsedTime / (attackDuration * 0.6f);
            attacker.transform.position = Vector3.Lerp(startPosition, targetPosition, progress);
            
            elapsedTime += Time.deltaTime;
            yield return null;
        }
        
        // Impact
        attacker.Attack(target);
        
        // Effet visuel d'impact
        yield return StartCoroutine(ShowImpactEffect(targetPosition));
        
        // Retour à la position initiale
        elapsedTime = 0f;
        while (elapsedTime < attackDuration * 0.4f)
        {
            float progress = elapsedTime / (attackDuration * 0.4f);
            attacker.transform.position = Vector3.Lerp(targetPosition, startPosition, progress);
            
            elapsedTime += Time.deltaTime;
            yield return null;
        }
        
        attacker.transform.position = startPosition;
    }
    
    private IEnumerator RecoverFromAttack(BaseCharacter attacker)
    {
        Debug.Log($"{attacker.name} récupère de son attaque");
        
        // Période de récupération où le personnage ne peut pas attaquer
        yield return new WaitForSeconds(recoveryTime);
        
        Debug.Log($"{attacker.name} est prêt pour la prochaine attaque");
    }
    
    private IEnumerator ShowImpactEffect(Vector3 position)
    {
        // Création d'un effet visuel d'impact
        GameObject impactEffect = Instantiate(impactEffectPrefab, position, Quaternion.identity);
        
        // Attendre que l'effet se termine
        yield return new WaitForSeconds(0.3f);
        
        // Nettoyer l'effet
        Destroy(impactEffect);
    }
    
    // Coroutine pour gérer les opérations réseau asynchrones
    public IEnumerator SynchronizeWithServer(string actionData)
    {
        Debug.Log("Synchronisation avec le serveur...");
        
        // Simulation d'une requête réseau
        yield return new WaitForSeconds(0.1f); // Latence réseau simulée
        
        // Traitement de la réponse
        bool success = ProcessServerResponse(actionData);
        
        if (success)
        {
            Debug.Log("Synchronisation réussie");
        }
        else
        {
            Debug.LogWarning("Échec de la synchronisation, nouvelle tentative...");
            yield return new WaitForSeconds(1f);
            yield return StartCoroutine(SynchronizeWithServer(actionData));
        }
    }
    
    private bool ProcessServerResponse(string actionData)
    {
        // Simulation du traitement de la réponse serveur
        return UnityEngine.Random.Range(0f, 1f) > 0.1f; // 90% de chance de succès
    }
    
    [SerializeField] private GameObject impactEffectPrefab;
}
```

Cette approche des coroutines permet de créer des séquences de jeu fluides et réactives, essentielles pour l'expérience utilisateur de Brawl Anything. Les coroutines facilitent également l'intégration avec les systèmes asynchrones comme les APIs de génération de personnages et la synchronisation multijoueur.


### 3.3 Architecture des GameObjects et Components

L'architecture GameObject-Component constitue le cœur conceptuel d'Unity et représente une implémentation élégante du pattern Entity-Component-System (ECS). Cette approche modulaire permet de créer des objets de jeu complexes en combinant des composants simples et réutilisables, offrant une flexibilité exceptionnelle pour des projets comme Brawl Anything où les personnages peuvent avoir des caractéristiques très variées selon leur origine (objets réels transformés par IA).

#### Philosophie du Système GameObject-Component

Le système GameObject-Component d'Unity repose sur le principe de composition plutôt que d'héritage. Contrairement aux approches traditionnelles où les objets héritent de classes monolithiques, Unity encourage la création d'entités modulaires où chaque GameObject est un conteneur vide auquel on attache des Components spécialisés. Cette approche présente plusieurs avantages fondamentaux pour le développement de Brawl Anything.

Premièrement, la modularité facilite la réutilisation de code. Un Component de gestion de la santé peut être utilisé aussi bien pour les personnages joueurs que pour les objets destructibles de l'environnement. Deuxièmement, la flexibilité permet de créer des combinaisons uniques de comportements sans duplication de code. Un personnage généré par IA peut combiner des Components de mouvement, de combat, d'effets visuels, et d'intelligence artificielle de manière unique.

```csharp
// Exemple d'architecture modulaire pour Brawl Anything
namespace BrawlAnything.Components
{
    // Component de base pour la gestion de la santé
    public class HealthComponent : MonoBehaviour
    {
        [SerializeField] private float maxHealth = 100f;
        [SerializeField] private float currentHealth;
        [SerializeField] private bool canRegenerate = false;
        [SerializeField] private float regenerationRate = 5f;
        
        public float MaxHealth => maxHealth;
        public float CurrentHealth => currentHealth;
        public float HealthPercentage => currentHealth / maxHealth;
        public bool IsAlive => currentHealth > 0;
        
        // Événements pour la communication inter-components
        public event System.Action<float> OnHealthChanged;
        public event System.Action OnDeath;
        public event System.Action OnFullyHealed;
        
        void Awake()
        {
            currentHealth = maxHealth;
        }
        
        void Update()
        {
            if (canRegenerate && currentHealth < maxHealth && IsAlive)
            {
                Heal(regenerationRate * Time.deltaTime);
            }
        }
        
        public void TakeDamage(float damage)
        {
            if (!IsAlive) return;
            
            float previousHealth = currentHealth;
            currentHealth = Mathf.Max(0, currentHealth - damage);
            
            OnHealthChanged?.Invoke(currentHealth);
            
            if (currentHealth <= 0 && previousHealth > 0)
            {
                OnDeath?.Invoke();
            }
        }
        
        public void Heal(float amount)
        {
            if (!IsAlive) return;
            
            float previousHealth = currentHealth;
            currentHealth = Mathf.Min(maxHealth, currentHealth + amount);
            
            OnHealthChanged?.Invoke(currentHealth);
            
            if (currentHealth >= maxHealth && previousHealth < maxHealth)
            {
                OnFullyHealed?.Invoke();
            }
        }
        
        public void SetMaxHealth(float newMaxHealth)
        {
            maxHealth = newMaxHealth;
            currentHealth = Mathf.Min(currentHealth, maxHealth);
            OnHealthChanged?.Invoke(currentHealth);
        }
    }
    
    // Component pour la gestion du mouvement
    public class MovementComponent : MonoBehaviour
    {
        [SerializeField] private float moveSpeed = 5f;
        [SerializeField] private float rotationSpeed = 180f;
        [SerializeField] private bool canMove = true;
        
        private Rigidbody rb;
        private Vector3 targetDirection;
        
        public float MoveSpeed => moveSpeed;
        public bool CanMove => canMove;
        public Vector3 Velocity => rb != null ? rb.velocity : Vector3.zero;
        
        void Awake()
        {
            rb = GetComponent<Rigidbody>();
            if (rb == null)
            {
                Debug.LogWarning($"MovementComponent sur {gameObject.name} nécessite un Rigidbody");
            }
        }
        
        public void SetMoveDirection(Vector3 direction)
        {
            if (canMove)
            {
                targetDirection = direction.normalized;
            }
        }
        
        public void SetCanMove(bool value)
        {
            canMove = value;
            if (!canMove)
            {
                targetDirection = Vector3.zero;
            }
        }
        
        void FixedUpdate()
        {
            if (rb != null && canMove)
            {
                // Mouvement
                Vector3 movement = targetDirection * moveSpeed;
                rb.velocity = new Vector3(movement.x, rb.velocity.y, movement.z);
                
                // Rotation vers la direction de mouvement
                if (targetDirection != Vector3.zero)
                {
                    Quaternion targetRotation = Quaternion.LookRotation(targetDirection);
                    transform.rotation = Quaternion.RotateTowards(
                        transform.rotation, 
                        targetRotation, 
                        rotationSpeed * Time.fixedDeltaTime
                    );
                }
            }
        }
    }
    
    // Component pour les capacités de combat
    public class CombatComponent : MonoBehaviour
    {
        [SerializeField] private float attackPower = 25f;
        [SerializeField] private float attackRange = 2f;
        [SerializeField] private float attackCooldown = 1f;
        [SerializeField] private LayerMask targetLayers = -1;
        
        private float lastAttackTime;
        private HealthComponent healthComponent;
        
        public float AttackPower => attackPower;
        public float AttackRange => attackRange;
        public bool CanAttack => Time.time >= lastAttackTime + attackCooldown;
        
        public event System.Action<GameObject> OnAttackExecuted;
        public event System.Action OnAttackMissed;
        
        void Awake()
        {
            healthComponent = GetComponent<HealthComponent>();
        }
        
        public bool TryAttack(Vector3 direction)
        {
            if (!CanAttack || (healthComponent != null && !healthComponent.IsAlive))
            {
                return false;
            }
            
            // Recherche de cibles dans la direction d'attaque
            RaycastHit[] hits = Physics.RaycastAll(
                transform.position, 
                direction, 
                attackRange, 
                targetLayers
            );
            
            bool hitTarget = false;
            
            foreach (var hit in hits)
            {
                if (hit.collider.gameObject != gameObject)
                {
                    var targetHealth = hit.collider.GetComponent<HealthComponent>();
                    if (targetHealth != null)
                    {
                        targetHealth.TakeDamage(attackPower);
                        OnAttackExecuted?.Invoke(hit.collider.gameObject);
                        hitTarget = true;
                    }
                }
            }
            
            lastAttackTime = Time.time;
            
            if (!hitTarget)
            {
                OnAttackMissed?.Invoke();
            }
            
            return true;
        }
        
        public void SetAttackPower(float newPower)
        {
            attackPower = Mathf.Max(0, newPower);
        }
        
        public void ModifyAttackPower(float multiplier)
        {
            attackPower *= multiplier;
        }
    }
    
    // Component pour l'intelligence artificielle
    public class AIComponent : MonoBehaviour
    {
        [SerializeField] private float detectionRange = 10f;
        [SerializeField] private float aggressionLevel = 0.5f;
        [SerializeField] private LayerMask targetLayers = -1;
        
        private MovementComponent movementComponent;
        private CombatComponent combatComponent;
        private HealthComponent healthComponent;
        
        private GameObject currentTarget;
        private float lastTargetSearchTime;
        private const float TARGET_SEARCH_INTERVAL = 0.5f;
        
        public GameObject CurrentTarget => currentTarget;
        public float AggressionLevel => aggressionLevel;
        
        void Awake()
        {
            movementComponent = GetComponent<MovementComponent>();
            combatComponent = GetComponent<CombatComponent>();
            healthComponent = GetComponent<HealthComponent>();
        }
        
        void Update()
        {
            if (healthComponent != null && !healthComponent.IsAlive)
            {
                return;
            }
            
            // Recherche de cible périodique
            if (Time.time >= lastTargetSearchTime + TARGET_SEARCH_INTERVAL)
            {
                FindTarget();
                lastTargetSearchTime = Time.time;
            }
            
            // Comportement basé sur la cible actuelle
            if (currentTarget != null)
            {
                ExecuteAIBehavior();
            }
            else
            {
                // Comportement d'errance si pas de cible
                WanderBehavior();
            }
        }
        
        private void FindTarget()
        {
            Collider[] nearbyColliders = Physics.OverlapSphere(
                transform.position, 
                detectionRange, 
                targetLayers
            );
            
            GameObject closestTarget = null;
            float closestDistance = float.MaxValue;
            
            foreach (var collider in nearbyColliders)
            {
                if (collider.gameObject == gameObject) continue;
                
                var targetHealth = collider.GetComponent<HealthComponent>();
                if (targetHealth != null && targetHealth.IsAlive)
                {
                    float distance = Vector3.Distance(transform.position, collider.transform.position);
                    if (distance < closestDistance)
                    {
                        closestDistance = distance;
                        closestTarget = collider.gameObject;
                    }
                }
            }
            
            currentTarget = closestTarget;
        }
        
        private void ExecuteAIBehavior()
        {
            if (currentTarget == null) return;
            
            float distanceToTarget = Vector3.Distance(transform.position, currentTarget.transform.position);
            
            // Si la cible est dans la portée d'attaque
            if (combatComponent != null && distanceToTarget <= combatComponent.AttackRange)
            {
                // Arrêter le mouvement et attaquer
                if (movementComponent != null)
                {
                    movementComponent.SetMoveDirection(Vector3.zero);
                }
                
                Vector3 attackDirection = (currentTarget.transform.position - transform.position).normalized;
                combatComponent.TryAttack(attackDirection);
            }
            else
            {
                // Se déplacer vers la cible
                if (movementComponent != null)
                {
                    Vector3 directionToTarget = (currentTarget.transform.position - transform.position).normalized;
                    movementComponent.SetMoveDirection(directionToTarget);
                }
            }
        }
        
        private void WanderBehavior()
        {
            // Comportement d'errance simple
            if (movementComponent != null)
            {
                // Changer de direction aléatoirement
                if (UnityEngine.Random.Range(0f, 1f) < 0.02f) // 2% de chance par frame
                {
                    Vector3 randomDirection = new Vector3(
                        UnityEngine.Random.Range(-1f, 1f),
                        0,
                        UnityEngine.Random.Range(-1f, 1f)
                    ).normalized;
                    
                    movementComponent.SetMoveDirection(randomDirection);
                }
            }
        }
        
        public void SetAggressionLevel(float level)
        {
            aggressionLevel = Mathf.Clamp01(level);
        }
        
        public void IncreaseAggression(float amount)
        {
            aggressionLevel = Mathf.Clamp01(aggressionLevel + amount);
        }
    }
}
```

#### Communication Inter-Components

La communication entre Components est un aspect crucial de l'architecture Unity. Plusieurs patterns peuvent être utilisés pour permettre aux Components de collaborer efficacement tout en maintenant un couplage faible. Le pattern le plus direct consiste à obtenir des références aux autres Components via GetComponent(), mais cette approche peut créer des dépendances rigides.

Une approche plus flexible utilise les événements C# pour créer une communication découplée. Les Components peuvent s'abonner aux événements d'autres Components sans avoir de références directes, facilitant la maintenance et l'extensibilité. Cette approche est particulièrement utile dans Brawl Anything où les personnages peuvent avoir des combinaisons variables de Components.

```csharp
// Exemple de communication inter-components via événements
public class CharacterController : MonoBehaviour
{
    private HealthComponent healthComponent;
    private MovementComponent movementComponent;
    private CombatComponent combatComponent;
    private AIComponent aiComponent;
    
    void Awake()
    {
        // Récupération des références aux components
        healthComponent = GetComponent<HealthComponent>();
        movementComponent = GetComponent<MovementComponent>();
        combatComponent = GetComponent<CombatComponent>();
        aiComponent = GetComponent<AIComponent>();
        
        // Configuration des abonnements aux événements
        SetupEventSubscriptions();
    }
    
    private void SetupEventSubscriptions()
    {
        if (healthComponent != null)
        {
            healthComponent.OnHealthChanged += HandleHealthChanged;
            healthComponent.OnDeath += HandleDeath;
            healthComponent.OnFullyHealed += HandleFullyHealed;
        }
        
        if (combatComponent != null)
        {
            combatComponent.OnAttackExecuted += HandleAttackExecuted;
            combatComponent.OnAttackMissed += HandleAttackMissed;
        }
    }
    
    void OnDestroy()
    {
        // Nettoyage des abonnements pour éviter les fuites mémoire
        if (healthComponent != null)
        {
            healthComponent.OnHealthChanged -= HandleHealthChanged;
            healthComponent.OnDeath -= HandleDeath;
            healthComponent.OnFullyHealed -= HandleFullyHealed;
        }
        
        if (combatComponent != null)
        {
            combatComponent.OnAttackExecuted -= HandleAttackExecuted;
            combatComponent.OnAttackMissed -= HandleAttackMissed;
        }
    }
    
    private void HandleHealthChanged(float newHealth)
    {
        // Réaction aux changements de santé
        if (healthComponent.HealthPercentage < 0.3f)
        {
            // Comportement défensif quand la santé est faible
            if (aiComponent != null)
            {
                aiComponent.SetAggressionLevel(0.2f);
            }
            
            // Réduire la vitesse de mouvement
            if (movementComponent != null)
            {
                // Modifier temporairement la vitesse (nécessiterait une méthode dans MovementComponent)
            }
        }
        
        // Notification des autres systèmes
        GameEvents.TriggerHealthChanged(gameObject, newHealth);
    }
    
    private void HandleDeath()
    {
        // Réaction à la mort du personnage
        Debug.Log($"{gameObject.name} est mort");
        
        // Désactiver le mouvement et l'IA
        if (movementComponent != null)
        {
            movementComponent.SetCanMove(false);
        }
        
        if (aiComponent != null)
        {
            aiComponent.enabled = false;
        }
        
        // Déclencher l'animation de mort
        StartCoroutine(DeathSequence());
        
        // Notification globale
        GameEvents.TriggerCharacterDeath(gameObject);
    }
    
    private void HandleFullyHealed()
    {
        Debug.Log($"{gameObject.name} est complètement guéri");
        
        // Restaurer les capacités normales
        if (aiComponent != null)
        {
            aiComponent.SetAggressionLevel(0.5f);
        }
    }
    
    private void HandleAttackExecuted(GameObject target)
    {
        Debug.Log($"{gameObject.name} a attaqué {target.name}");
        
        // Augmenter légèrement l'agressivité après une attaque réussie
        if (aiComponent != null)
        {
            aiComponent.IncreaseAggression(0.1f);
        }
        
        // Effets visuels et sonores
        PlayAttackEffects();
    }
    
    private void HandleAttackMissed()
    {
        Debug.Log($"{gameObject.name} a raté son attaque");
        
        // Réduire l'agressivité après un échec
        if (aiComponent != null)
        {
            aiComponent.IncreaseAggression(-0.05f);
        }
    }
    
    private IEnumerator DeathSequence()
    {
        // Séquence d'animation de mort
        float duration = 2f;
        float elapsedTime = 0f;
        Vector3 originalScale = transform.localScale;
        
        while (elapsedTime < duration)
        {
            float progress = elapsedTime / duration;
            transform.localScale = Vector3.Lerp(originalScale, Vector3.zero, progress);
            
            elapsedTime += Time.deltaTime;
            yield return null;
        }
        
        // Désactiver ou détruire l'objet
        gameObject.SetActive(false);
    }
    
    private void PlayAttackEffects()
    {
        // Implémentation des effets visuels et sonores d'attaque
        // Ceci serait typiquement géré par des Components dédiés aux effets
    }
}
```

#### Optimisation et Performance des Components

L'optimisation des Components est cruciale pour maintenir des performances fluides, particulièrement sur mobile où Brawl Anything doit fonctionner. Plusieurs stratégies peuvent être employées pour optimiser l'utilisation des Components sans sacrifier la flexibilité de l'architecture.

La mise en cache des références aux Components est une optimisation fondamentale. Plutôt que d'appeler GetComponent() à chaque frame, il est préférable de stocker les références lors de l'initialisation. Cette approche réduit significativement la charge CPU, surtout quand de nombreux personnages sont présents simultanément.

```csharp
// Exemple d'optimisation des Components pour Brawl Anything
public class OptimizedCharacterManager : MonoBehaviour
{
    // Cache des components pour éviter les appels GetComponent répétés
    private readonly Dictionary<System.Type, Component> componentCache = new Dictionary<System.Type, Component>();
    
    // Pool d'objets pour réutiliser les GameObjects
    private readonly Queue<GameObject> characterPool = new Queue<GameObject>();
    
    // Système de mise à jour optimisé
    private readonly List<IUpdatable> updatableComponents = new List<IUpdatable>();
    
    void Awake()
    {
        // Pré-remplir le cache des components
        CacheAllComponents();
        
        // Identifier les components qui nécessitent des mises à jour
        CollectUpdatableComponents();
    }
    
    private void CacheAllComponents()
    {
        // Mettre en cache tous les components du GameObject
        Component[] allComponents = GetComponents<Component>();
        
        foreach (var component in allComponents)
        {
            System.Type componentType = component.GetType();
            if (!componentCache.ContainsKey(componentType))
            {
                componentCache[componentType] = component;
            }
        }
    }
    
    private void CollectUpdatableComponents()
    {
        // Collecter tous les components qui implémentent IUpdatable
        foreach (var component in componentCache.Values)
        {
            if (component is IUpdatable updatable)
            {
                updatableComponents.Add(updatable);
            }
        }
    }
    
    // Méthode optimisée pour récupérer des components
    public T GetCachedComponent<T>() where T : Component
    {
        System.Type type = typeof(T);
        
        if (componentCache.TryGetValue(type, out Component component))
        {
            return component as T;
        }
        
        // Si pas en cache, le récupérer et le mettre en cache
        T newComponent = GetComponent<T>();
        if (newComponent != null)
        {
            componentCache[type] = newComponent;
        }
        
        return newComponent;
    }
    
    // Mise à jour optimisée de tous les components
    void Update()
    {
        // Mettre à jour seulement les components qui en ont besoin
        for (int i = 0; i < updatableComponents.Count; i++)
        {
            updatableComponents[i].UpdateComponent();
        }
    }
    
    // Interface pour les components qui nécessitent des mises à jour
    public interface IUpdatable
    {
        void UpdateComponent();
    }
    
    // Exemple d'implémentation optimisée d'un component
    public class OptimizedMovementComponent : MonoBehaviour, IUpdatable
    {
        [SerializeField] private float moveSpeed = 5f;
        private Rigidbody cachedRigidbody;
        private Vector3 targetDirection;
        
        // Variables pour l'optimisation
        private float lastUpdateTime;
        private const float UPDATE_INTERVAL = 0.02f; // 50 FPS pour le mouvement
        
        void Awake()
        {
            cachedRigidbody = GetComponent<Rigidbody>();
        }
        
        public void UpdateComponent()
        {
            // Mise à jour à intervalle fixe pour économiser les ressources
            if (Time.time - lastUpdateTime < UPDATE_INTERVAL)
            {
                return;
            }
            
            if (cachedRigidbody != null && targetDirection != Vector3.zero)
            {
                Vector3 movement = targetDirection * moveSpeed;
                cachedRigidbody.velocity = new Vector3(movement.x, cachedRigidbody.velocity.y, movement.z);
            }
            
            lastUpdateTime = Time.time;
        }
        
        public void SetMoveDirection(Vector3 direction)
        {
            targetDirection = direction.normalized;
        }
    }
}
```

Cette approche d'optimisation permet de maintenir les avantages de l'architecture Component tout en minimisant l'impact sur les performances. Pour Brawl Anything, où de nombreux personnages peuvent être actifs simultanément, ces optimisations sont essentielles pour maintenir une expérience fluide sur les appareils mobiles.


### 3.4 Système de Scènes et Navigation

Le système de scènes Unity constitue l'épine dorsale de l'organisation et de la navigation dans les applications. Pour Brawl Anything, une gestion efficace des scènes est cruciale pour créer une expérience utilisateur fluide qui passe seamlessly du menu principal à la sélection de personnages, puis aux combats AR, tout en maintenant des performances optimales sur mobile.

#### Architecture des Scènes pour Brawl Anything

L'architecture des scènes de Brawl Anything suit un modèle hiérarchique qui sépare clairement les différentes phases de l'expérience utilisateur. Cette séparation permet un chargement optimisé des ressources et une gestion mémoire efficace, particulièrement importante sur les appareils mobiles avec des ressources limitées.

```csharp
// Gestionnaire de scènes centralisé pour Brawl Anything
using UnityEngine;
using UnityEngine.SceneManagement;
using System.Collections;
using BrawlAnything.Core;

namespace BrawlAnything.SceneManagement
{
    public class SceneController : MonoBehaviour
    {
        [System.Serializable]
        public class SceneReference
        {
            public string sceneName;
            public string displayName;
            public bool isPersistent;
            public float estimatedLoadTime;
        }
        
        [SerializeField] private SceneReference[] gameScenes;
        [SerializeField] private GameObject loadingScreenPrefab;
        
        // Scènes principales de Brawl Anything
        public const string MAIN_MENU_SCENE = "MainMenu";
        public const string CHARACTER_SELECTION_SCENE = "CharacterSelection";
        public const string AR_COMBAT_SCENE = "ARCombat";
        public const string RESULTS_SCENE = "Results";
        public const string SETTINGS_SCENE = "Settings";
        
        // Scènes persistantes
        public const string CORE_SYSTEMS_SCENE = "CoreSystems";
        public const string UI_OVERLAY_SCENE = "UIOverlay";
        
        private static SceneController instance;
        public static SceneController Instance => instance;
        
        private GameObject currentLoadingScreen;
        private bool isTransitioning = false;
        
        // Événements pour notifier les changements de scène
        public event System.Action<string> OnSceneLoadStarted;
        public event System.Action<string> OnSceneLoadCompleted;
        public event System.Action<float> OnLoadingProgress;
        
        void Awake()
        {
            if (instance == null)
            {
                instance = this;
                DontDestroyOnLoad(gameObject);
                InitializeSceneSystem();
            }
            else
            {
                Destroy(gameObject);
            }
        }
        
        private void InitializeSceneSystem()
        {
            // Charger les scènes persistantes si elles ne sont pas déjà chargées
            LoadPersistentScenesIfNeeded();
        }
        
        private void LoadPersistentScenesIfNeeded()
        {
            foreach (var sceneRef in gameScenes)
            {
                if (sceneRef.isPersistent && !IsSceneLoaded(sceneRef.sceneName))
                {
                    SceneManager.LoadSceneAsync(sceneRef.sceneName, LoadSceneMode.Additive);
                }
            }
        }
        
        public void LoadScene(string sceneName, bool showLoadingScreen = true)
        {
            if (isTransitioning)
            {
                Debug.LogWarning("Transition de scène déjà en cours");
                return;
            }
            
            StartCoroutine(LoadSceneCoroutine(sceneName, showLoadingScreen));
        }
        
        private IEnumerator LoadSceneCoroutine(string sceneName, bool showLoadingScreen)
        {
            isTransitioning = true;
            OnSceneLoadStarted?.Invoke(sceneName);
            
            // Afficher l'écran de chargement si demandé
            if (showLoadingScreen)
            {
                ShowLoadingScreen();
            }
            
            // Pré-chargement : nettoyer les ressources de la scène actuelle
            yield return StartCoroutine(PrepareSceneTransition());
            
            // Charger la nouvelle scène de manière asynchrone
            AsyncOperation loadOperation = SceneManager.LoadSceneAsync(sceneName);
            loadOperation.allowSceneActivation = false;
            
            // Suivre le progrès de chargement
            while (loadOperation.progress < 0.9f)
            {
                float progress = loadOperation.progress / 0.9f;
                OnLoadingProgress?.Invoke(progress);
                yield return null;
            }
            
            // Finaliser le chargement
            OnLoadingProgress?.Invoke(1f);
            yield return new WaitForSeconds(0.5f); // Délai minimum pour l'UX
            
            loadOperation.allowSceneActivation = true;
            
            // Attendre que la scène soit complètement chargée
            yield return loadOperation;
            
            // Post-chargement : initialiser la nouvelle scène
            yield return StartCoroutine(InitializeNewScene(sceneName));
            
            // Masquer l'écran de chargement
            if (showLoadingScreen)
            {
                HideLoadingScreen();
            }
            
            isTransitioning = false;
            OnSceneLoadCompleted?.Invoke(sceneName);
        }
        
        private IEnumerator PrepareSceneTransition()
        {
            // Nettoyer les ressources temporaires
            Resources.UnloadUnusedAssets();
            
            // Forcer le garbage collection
            System.GC.Collect();
            
            yield return new WaitForEndOfFrame();
        }
        
        private IEnumerator InitializeNewScene(string sceneName)
        {
            // Attendre que tous les GameObjects soient initialisés
            yield return new WaitForEndOfFrame();
            
            // Initialisation spécifique selon la scène
            switch (sceneName)
            {
                case AR_COMBAT_SCENE:
                    yield return StartCoroutine(InitializeARCombatScene());
                    break;
                case CHARACTER_SELECTION_SCENE:
                    yield return StartCoroutine(InitializeCharacterSelectionScene());
                    break;
                case MAIN_MENU_SCENE:
                    yield return StartCoroutine(InitializeMainMenuScene());
                    break;
            }
        }
        
        private IEnumerator InitializeARCombatScene()
        {
            // Initialiser les systèmes AR
            var arManager = FindObjectOfType<ARSessionOrigin>();
            if (arManager != null)
            {
                // Attendre que l'AR soit prêt
                while (!arManager.enabled)
                {
                    yield return null;
                }
            }
            
            // Initialiser le système de combat
            var combatManager = FindObjectOfType<CombatManager>();
            combatManager?.Initialize();
            
            Debug.Log("Scène AR Combat initialisée");
        }
        
        private IEnumerator InitializeCharacterSelectionScene()
        {
            // Charger les données de personnages
            var characterManager = FindObjectOfType<CharacterManager>();
            if (characterManager != null)
            {
                yield return StartCoroutine(characterManager.LoadCharacterData());
            }
            
            Debug.Log("Scène Sélection de Personnages initialisée");
        }
        
        private IEnumerator InitializeMainMenuScene()
        {
            // Vérifier la connexion réseau
            yield return StartCoroutine(CheckNetworkConnection());
            
            // Charger les données utilisateur
            var userManager = FindObjectOfType<UserManager>();
            if (userManager != null)
            {
                yield return StartCoroutine(userManager.LoadUserData());
            }
            
            Debug.Log("Menu Principal initialisé");
        }
        
        private IEnumerator CheckNetworkConnection()
        {
            // Simulation de vérification réseau
            yield return new WaitForSeconds(0.5f);
            
            if (Application.internetReachability == NetworkReachability.NotReachable)
            {
                Debug.LogWarning("Pas de connexion internet détectée");
                // Afficher un message à l'utilisateur
            }
        }
        
        private void ShowLoadingScreen()
        {
            if (loadingScreenPrefab != null && currentLoadingScreen == null)
            {
                currentLoadingScreen = Instantiate(loadingScreenPrefab);
                DontDestroyOnLoad(currentLoadingScreen);
            }
        }
        
        private void HideLoadingScreen()
        {
            if (currentLoadingScreen != null)
            {
                Destroy(currentLoadingScreen);
                currentLoadingScreen = null;
            }
        }
        
        private bool IsSceneLoaded(string sceneName)
        {
            for (int i = 0; i < SceneManager.sceneCount; i++)
            {
                Scene scene = SceneManager.GetSceneAt(i);
                if (scene.name == sceneName && scene.isLoaded)
                {
                    return true;
                }
            }
            return false;
        }
        
        // Méthodes de navigation spécifiques à Brawl Anything
        public void GoToMainMenu()
        {
            LoadScene(MAIN_MENU_SCENE);
        }
        
        public void GoToCharacterSelection()
        {
            LoadScene(CHARACTER_SELECTION_SCENE);
        }
        
        public void StartARCombat()
        {
            LoadScene(AR_COMBAT_SCENE);
        }
        
        public void ShowResults()
        {
            LoadScene(RESULTS_SCENE);
        }
        
        public void OpenSettings()
        {
            // Charger les paramètres en mode additif pour garder la scène actuelle
            if (!IsSceneLoaded(SETTINGS_SCENE))
            {
                SceneManager.LoadSceneAsync(SETTINGS_SCENE, LoadSceneMode.Additive);
            }
        }
        
        public void CloseSettings()
        {
            if (IsSceneLoaded(SETTINGS_SCENE))
            {
                SceneManager.UnloadSceneAsync(SETTINGS_SCENE);
            }
        }
    }
}
```

### 3.5 Gestion des Assets et Ressources

La gestion efficace des assets est fondamentale pour Brawl Anything, où les personnages sont générés dynamiquement par IA et où les ressources doivent être optimisées pour les appareils mobiles. Unity propose plusieurs systèmes pour gérer les assets, depuis les Resources traditionnelles jusqu'aux Addressables modernes, en passant par les AssetBundles.

#### Système Addressables pour Brawl Anything

Le système Addressables d'Unity représente l'évolution moderne de la gestion d'assets, offrant une flexibilité exceptionnelle pour le chargement dynamique et la gestion mémoire. Pour Brawl Anything, les Addressables permettent de charger les personnages générés par IA à la demande, de gérer les assets AR, et d'optimiser l'utilisation de la mémoire.

```csharp
// Gestionnaire d'assets utilisant le système Addressables
using UnityEngine;
using UnityEngine.AddressableAssets;
using UnityEngine.ResourceManagement.AsyncOperations;
using System.Collections.Generic;
using System.Collections;

namespace BrawlAnything.AssetManagement
{
    public class AddressableAssetManager : MonoBehaviour
    {
        [System.Serializable]
        public class AssetCategory
        {
            public string categoryName;
            public string addressableLabel;
            public int maxCachedAssets = 10;
            public float cacheTimeoutSeconds = 300f; // 5 minutes
        }
        
        [SerializeField] private AssetCategory[] assetCategories;
        
        // Cache des assets chargés avec timestamp
        private readonly Dictionary<string, CachedAsset> assetCache = new Dictionary<string, CachedAsset>();
        
        // Opérations de chargement en cours
        private readonly Dictionary<string, AsyncOperationHandle> loadingOperations = new Dictionary<string, AsyncOperationHandle>();
        
        private static AddressableAssetManager instance;
        public static AddressableAssetManager Instance => instance;
        
        private class CachedAsset
        {
            public GameObject asset;
            public float lastAccessTime;
            public int referenceCount;
            public AsyncOperationHandle handle;
            
            public CachedAsset(GameObject asset, AsyncOperationHandle handle)
            {
                this.asset = asset;
                this.handle = handle;
                this.lastAccessTime = Time.time;
                this.referenceCount = 1;
            }
        }
        
        void Awake()
        {
            if (instance == null)
            {
                instance = this;
                DontDestroyOnLoad(gameObject);
                InitializeAddressableSystem();
            }
            else
            {
                Destroy(gameObject);
            }
        }
        
        private void InitializeAddressableSystem()
        {
            // Initialiser le système Addressables
            Addressables.InitializeAsync().Completed += (handle) =>
            {
                if (handle.Status == AsyncOperationStatus.Succeeded)
                {
                    Debug.Log("Système Addressables initialisé avec succès");
                    StartCoroutine(CacheCleanupRoutine());
                }
                else
                {
                    Debug.LogError("Échec de l'initialisation du système Addressables");
                }
            };
        }
        
        // Chargement asynchrone d'un asset par adresse
        public void LoadAssetAsync<T>(string address, System.Action<T> onComplete, System.Action<string> onError = null) where T : UnityEngine.Object
        {
            StartCoroutine(LoadAssetCoroutine(address, onComplete, onError));
        }
        
        private IEnumerator LoadAssetCoroutine<T>(string address, System.Action<T> onComplete, System.Action<string> onError) where T : UnityEngine.Object
        {
            // Vérifier si l'asset est déjà en cache
            if (assetCache.TryGetValue(address, out CachedAsset cachedAsset))
            {
                cachedAsset.lastAccessTime = Time.time;
                cachedAsset.referenceCount++;
                onComplete?.Invoke(cachedAsset.asset as T);
                yield break;
            }
            
            // Vérifier si le chargement est déjà en cours
            if (loadingOperations.TryGetValue(address, out AsyncOperationHandle existingOperation))
            {
                yield return existingOperation;
                
                if (existingOperation.Status == AsyncOperationStatus.Succeeded)
                {
                    onComplete?.Invoke(existingOperation.Result as T);
                }
                else
                {
                    onError?.Invoke($"Échec du chargement de {address}");
                }
                
                yield break;
            }
            
            // Commencer le chargement
            AsyncOperationHandle<T> loadHandle = Addressables.LoadAssetAsync<T>(address);
            loadingOperations[address] = loadHandle;
            
            yield return loadHandle;
            
            // Nettoyer l'opération de chargement
            loadingOperations.Remove(address);
            
            if (loadHandle.Status == AsyncOperationStatus.Succeeded)
            {
                T loadedAsset = loadHandle.Result;
                
                // Mettre en cache si c'est un GameObject
                if (loadedAsset is GameObject gameObject)
                {
                    assetCache[address] = new CachedAsset(gameObject, loadHandle);
                }
                
                onComplete?.Invoke(loadedAsset);
            }
            else
            {
                onError?.Invoke($"Échec du chargement de {address}: {loadHandle.OperationException}");
                Addressables.Release(loadHandle);
            }
        }
        
        // Chargement d'assets par catégorie (pour les personnages générés par IA)
        public void LoadAssetsByLabel(string label, System.Action<IList<GameObject>> onComplete, System.Action<string> onError = null)
        {
            StartCoroutine(LoadAssetsByLabelCoroutine(label, onComplete, onError));
        }
        
        private IEnumerator LoadAssetsByLabelCoroutine(string label, System.Action<IList<GameObject>> onComplete, System.Action<string> onError)
        {
            AsyncOperationHandle<IList<GameObject>> loadHandle = Addressables.LoadAssetsAsync<GameObject>(label, null);
            
            yield return loadHandle;
            
            if (loadHandle.Status == AsyncOperationStatus.Succeeded)
            {
                IList<GameObject> loadedAssets = loadHandle.Result;
                
                // Mettre en cache les assets chargés
                foreach (var asset in loadedAssets)
                {
                    string assetAddress = $"{label}_{asset.name}";
                    if (!assetCache.ContainsKey(assetAddress))
                    {
                        assetCache[assetAddress] = new CachedAsset(asset, loadHandle);
                    }
                }
                
                onComplete?.Invoke(loadedAssets);
            }
            else
            {
                onError?.Invoke($"Échec du chargement des assets avec le label {label}: {loadHandle.OperationException}");
                Addressables.Release(loadHandle);
            }
        }
        
        // Libération d'un asset du cache
        public void ReleaseAsset(string address)
        {
            if (assetCache.TryGetValue(address, out CachedAsset cachedAsset))
            {
                cachedAsset.referenceCount--;
                
                if (cachedAsset.referenceCount <= 0)
                {
                    Addressables.Release(cachedAsset.handle);
                    assetCache.Remove(address);
                }
            }
        }
        
        // Nettoyage automatique du cache
        private IEnumerator CacheCleanupRoutine()
        {
            while (true)
            {
                yield return new WaitForSeconds(60f); // Nettoyage toutes les minutes
                
                CleanupExpiredAssets();
            }
        }
        
        private void CleanupExpiredAssets()
        {
            var expiredAssets = new List<string>();
            float currentTime = Time.time;
            
            foreach (var kvp in assetCache)
            {
                var cachedAsset = kvp.Value;
                
                // Vérifier si l'asset a expiré et n'est plus référencé
                if (cachedAsset.referenceCount <= 0 && 
                    currentTime - cachedAsset.lastAccessTime > GetCacheTimeoutForAsset(kvp.Key))
                {
                    expiredAssets.Add(kvp.Key);
                }
            }
            
            // Libérer les assets expirés
            foreach (var address in expiredAssets)
            {
                ReleaseAsset(address);
            }
            
            if (expiredAssets.Count > 0)
            {
                Debug.Log($"Nettoyage du cache: {expiredAssets.Count} assets libérés");
            }
        }
        
        private float GetCacheTimeoutForAsset(string address)
        {
            foreach (var category in assetCategories)
            {
                if (address.Contains(category.addressableLabel))
                {
                    return category.cacheTimeoutSeconds;
                }
            }
            
            return 300f; // Timeout par défaut de 5 minutes
        }
        
        // Méthodes spécifiques pour Brawl Anything
        public void LoadCharacterAsset(string characterId, System.Action<GameObject> onComplete)
        {
            string address = $"characters_{characterId}";
            LoadAssetAsync<GameObject>(address, onComplete, (error) =>
            {
                Debug.LogError($"Impossible de charger le personnage {characterId}: {error}");
                // Charger un personnage par défaut en cas d'échec
                LoadAssetAsync<GameObject>("characters_default", onComplete);
            });
        }
        
        public void LoadAREnvironmentAssets(System.Action<IList<GameObject>> onComplete)
        {
            LoadAssetsByLabel("ar_environment", onComplete, (error) =>
            {
                Debug.LogError($"Impossible de charger les assets AR: {error}");
            });
        }
        
        public void LoadCombatEffects(System.Action<IList<GameObject>> onComplete)
        {
            LoadAssetsByLabel("combat_effects", onComplete);
        }
        
        void OnDestroy()
        {
            // Libérer tous les assets en cache
            foreach (var cachedAsset in assetCache.Values)
            {
                Addressables.Release(cachedAsset.handle);
            }
            
            assetCache.Clear();
        }
    }
}
```

### 3.6 Architecture du Projet Brawl Anything

L'architecture spécifique de Brawl Anything intègre tous les concepts Unity fondamentaux dans un système cohérent optimisé pour la réalité augmentée, la génération de personnages par IA, et le multijoueur temps réel. Cette architecture suit les principes SOLID et utilise des patterns éprouvés pour maintenir la maintenabilité et l'extensibilité.

#### Structure Hiérarchique et Organisation

L'organisation du projet Brawl Anything suit une structure hiérarchique claire qui sépare les responsabilités et facilite la collaboration en équipe. Cette structure est conçue pour supporter l'évolution du projet et l'ajout de nouvelles fonctionnalités sans compromettre la stabilité existante.

```csharp
// Architecture principale du projet Brawl Anything
namespace BrawlAnything.Core
{
    // Gestionnaire principal du jeu - Point d'entrée unique
    public class GameManager : MonoBehaviour
    {
        [Header("Managers de Systèmes")]
        [SerializeField] private UIManager uiManager;
        [SerializeField] private SceneController sceneController;
        [SerializeField] private NetworkManager networkManager;
        [SerializeField] private ARManager arManager;
        [SerializeField] private CharacterManager characterManager;
        [SerializeField] private CombatManager combatManager;
        [SerializeField] private AudioManager audioManager;
        
        [Header("Configuration du Jeu")]
        [SerializeField] private GameConfiguration gameConfig;
        
        // État global du jeu
        public enum GameState
        {
            Initializing,
            MainMenu,
            CharacterSelection,
            ARSetup,
            Combat,
            Results,
            Settings,
            Paused
        }
        
        private GameState currentState = GameState.Initializing;
        private GameState previousState;
        
        // Événements globaux
        public event System.Action<GameState> OnGameStateChanged;
        public event System.Action OnGameInitialized;
        
        private static GameManager instance;
        public static GameManager Instance => instance;
        
        // Propriétés publiques
        public GameState CurrentState => currentState;
        public GameConfiguration Config => gameConfig;
        public bool IsInitialized { get; private set; }
        
        void Awake()
        {
            if (instance == null)
            {
                instance = this;
                DontDestroyOnLoad(gameObject);
                StartCoroutine(InitializeGame());
            }
            else
            {
                Destroy(gameObject);
            }
        }
        
        private IEnumerator InitializeGame()
        {
            Debug.Log("Initialisation de Brawl Anything...");
            
            // Initialiser les managers dans l'ordre de dépendance
            yield return StartCoroutine(InitializeManagers());
            
            // Charger la configuration du jeu
            yield return StartCoroutine(LoadGameConfiguration());
            
            // Vérifier les permissions et capacités de l'appareil
            yield return StartCoroutine(CheckDeviceCapabilities());
            
            // Initialiser les services externes (Firebase, Nakama, etc.)
            yield return StartCoroutine(InitializeExternalServices());
            
            IsInitialized = true;
            OnGameInitialized?.Invoke();
            
            // Transition vers le menu principal
            ChangeGameState(GameState.MainMenu);
            
            Debug.Log("Brawl Anything initialisé avec succès");
        }
        
        private IEnumerator InitializeManagers()
        {
            // Initialiser les managers de base en premier
            if (uiManager != null)
            {
                yield return StartCoroutine(uiManager.Initialize());
            }
            
            if (sceneController != null)
            {
                yield return StartCoroutine(sceneController.Initialize());
            }
            
            if (audioManager != null)
            {
                yield return StartCoroutine(audioManager.Initialize());
            }
            
            // Puis les managers spécialisés
            if (networkManager != null)
            {
                yield return StartCoroutine(networkManager.Initialize());
            }
            
            if (arManager != null)
            {
                yield return StartCoroutine(arManager.Initialize());
            }
            
            if (characterManager != null)
            {
                yield return StartCoroutine(characterManager.Initialize());
            }
            
            if (combatManager != null)
            {
                yield return StartCoroutine(combatManager.Initialize());
            }
        }
        
        private IEnumerator LoadGameConfiguration()
        {
            // Charger la configuration depuis Firebase Remote Config
            if (networkManager != null && networkManager.IsConnected)
            {
                yield return StartCoroutine(networkManager.LoadRemoteConfiguration());
            }
            
            // Appliquer la configuration locale par défaut si nécessaire
            if (gameConfig != null)
            {
                gameConfig.ApplyConfiguration();
            }
        }
        
        private IEnumerator CheckDeviceCapabilities()
        {
            // Vérifier le support AR
            bool arSupported = arManager != null && arManager.IsARSupported();
            if (!arSupported)
            {
                Debug.LogWarning("AR non supporté sur cet appareil");
                // Afficher un message d'erreur ou basculer en mode non-AR
            }
            
            // Vérifier les performances de l'appareil
            yield return StartCoroutine(PerformDeviceBenchmark());
            
            // Ajuster les paramètres graphiques selon les capacités
            ApplyGraphicsSettings();
        }
        
        private IEnumerator PerformDeviceBenchmark()
        {
            // Benchmark simple pour évaluer les performances
            float startTime = Time.realtimeSinceStartup;
            
            // Test de rendu simple
            for (int i = 0; i < 1000; i++)
            {
                Vector3.Distance(Vector3.zero, Vector3.one);
                if (i % 100 == 0) yield return null;
            }
            
            float benchmarkTime = Time.realtimeSinceStartup - startTime;
            
            // Classifier l'appareil selon les performances
            if (benchmarkTime < 0.01f)
            {
                gameConfig.SetPerformanceLevel(GameConfiguration.PerformanceLevel.High);
            }
            else if (benchmarkTime < 0.05f)
            {
                gameConfig.SetPerformanceLevel(GameConfiguration.PerformanceLevel.Medium);
            }
            else
            {
                gameConfig.SetPerformanceLevel(GameConfiguration.PerformanceLevel.Low);
            }
            
            Debug.Log($"Benchmark terminé: {benchmarkTime}s, Niveau: {gameConfig.CurrentPerformanceLevel}");
        }
        
        private void ApplyGraphicsSettings()
        {
            switch (gameConfig.CurrentPerformanceLevel)
            {
                case GameConfiguration.PerformanceLevel.High:
                    QualitySettings.SetQualityLevel(2); // High quality
                    Application.targetFrameRate = 60;
                    break;
                    
                case GameConfiguration.PerformanceLevel.Medium:
                    QualitySettings.SetQualityLevel(1); // Medium quality
                    Application.targetFrameRate = 30;
                    break;
                    
                case GameConfiguration.PerformanceLevel.Low:
                    QualitySettings.SetQualityLevel(0); // Low quality
                    Application.targetFrameRate = 30;
                    break;
            }
        }
        
        private IEnumerator InitializeExternalServices()
        {
            // Initialiser Firebase
            yield return StartCoroutine(InitializeFirebase());
            
            // Initialiser Nakama pour le multijoueur
            yield return StartCoroutine(InitializeNakama());
            
            // Initialiser les services d'IA
            yield return StartCoroutine(InitializeAIServices());
        }
        
        private IEnumerator InitializeFirebase()
        {
            // Simulation de l'initialisation Firebase
            yield return new WaitForSeconds(1f);
            Debug.Log("Firebase initialisé");
        }
        
        private IEnumerator InitializeNakama()
        {
            if (networkManager != null)
            {
                yield return StartCoroutine(networkManager.ConnectToNakama());
            }
        }
        
        private IEnumerator InitializeAIServices()
        {
            if (characterManager != null)
            {
                yield return StartCoroutine(characterManager.InitializeAIServices());
            }
        }
        
        // Gestion des états du jeu
        public void ChangeGameState(GameState newState)
        {
            if (currentState == newState) return;
            
            previousState = currentState;
            currentState = newState;
            
            Debug.Log($"Changement d'état: {previousState} -> {currentState}");
            
            // Exécuter les actions spécifiques à chaque état
            HandleStateTransition(previousState, currentState);
            
            OnGameStateChanged?.Invoke(currentState);
        }
        
        private void HandleStateTransition(GameState from, GameState to)
        {
            // Actions de sortie de l'état précédent
            switch (from)
            {
                case GameState.Combat:
                    if (combatManager != null)
                    {
                        combatManager.EndCombat();
                    }
                    break;
                    
                case GameState.ARSetup:
                    if (arManager != null)
                    {
                        arManager.StopARSession();
                    }
                    break;
            }
            
            // Actions d'entrée dans le nouvel état
            switch (to)
            {
                case GameState.MainMenu:
                    if (sceneController != null)
                    {
                        sceneController.GoToMainMenu();
                    }
                    break;
                    
                case GameState.CharacterSelection:
                    if (sceneController != null)
                    {
                        sceneController.GoToCharacterSelection();
                    }
                    break;
                    
                case GameState.ARSetup:
                    if (arManager != null)
                    {
                        arManager.StartARSession();
                    }
                    break;
                    
                case GameState.Combat:
                    if (combatManager != null)
                    {
                        combatManager.StartCombat();
                    }
                    break;
                    
                case GameState.Results:
                    if (sceneController != null)
                    {
                        sceneController.ShowResults();
                    }
                    break;
            }
        }
        
        // Méthodes publiques pour les transitions d'état
        public void StartCharacterSelection()
        {
            ChangeGameState(GameState.CharacterSelection);
        }
        
        public void StartARSetup()
        {
            ChangeGameState(GameState.ARSetup);
        }
        
        public void StartCombat()
        {
            ChangeGameState(GameState.Combat);
        }
        
        public void ShowResults()
        {
            ChangeGameState(GameState.Results);
        }
        
        public void ReturnToMainMenu()
        {
            ChangeGameState(GameState.MainMenu);
        }
        
        public void PauseGame()
        {
            if (currentState == GameState.Combat)
            {
                ChangeGameState(GameState.Paused);
                Time.timeScale = 0f;
            }
        }
        
        public void ResumeGame()
        {
            if (currentState == GameState.Paused)
            {
                ChangeGameState(previousState);
                Time.timeScale = 1f;
            }
        }
        
        void OnApplicationPause(bool pauseStatus)
        {
            if (pauseStatus && currentState == GameState.Combat)
            {
                PauseGame();
            }
        }
        
        void OnApplicationFocus(bool hasFocus)
        {
            if (!hasFocus && currentState == GameState.Combat)
            {
                PauseGame();
            }
        }
    }
    
    // Configuration centralisée du jeu
    [CreateAssetMenu(fileName = "GameConfiguration", menuName = "Brawl Anything/Game Configuration")]
    public class GameConfiguration : ScriptableObject
    {
        [Header("Performance")]
        public PerformanceLevel defaultPerformanceLevel = PerformanceLevel.Medium;
        
        [Header("Combat")]
        public float defaultCharacterHealth = 100f;
        public float defaultAttackPower = 25f;
        public float combatDuration = 180f; // 3 minutes
        
        [Header("AR")]
        public float arDetectionSensitivity = 0.8f;
        public float maxARDistance = 10f;
        
        [Header("Network")]
        public string nakamaServerUrl = "localhost";
        public int nakamaServerPort = 7350;
        public string nakamaServerKey = "defaultkey";
        
        public enum PerformanceLevel
        {
            Low,
            Medium,
            High
        }
        
        private PerformanceLevel currentPerformanceLevel;
        public PerformanceLevel CurrentPerformanceLevel => currentPerformanceLevel;
        
        public void ApplyConfiguration()
        {
            currentPerformanceLevel = defaultPerformanceLevel;
            // Appliquer d'autres paramètres de configuration
        }
        
        public void SetPerformanceLevel(PerformanceLevel level)
        {
            currentPerformanceLevel = level;
        }
    }
}
```

Cette architecture fournit une base solide pour Brawl Anything, intégrant tous les systèmes nécessaires tout en maintenant la flexibilité pour les évolutions futures. L'approche modulaire facilite les tests, la maintenance, et l'extension des fonctionnalités.

## Ressources et Références

### Documentation Officielle
1. [Unity Documentation](https://docs.unity3d.com/) - Documentation complète d'Unity
2. [C# Programming Guide](https://docs.microsoft.com/en-us/dotnet/csharp/) - Guide officiel Microsoft pour C#
3. [AR Foundation Documentation](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@4.2/manual/index.html) - Documentation AR Foundation
4. [Unity Addressables](https://docs.unity3d.com/Packages/com.unity.addressables@1.19/manual/index.html) - Système Addressables Unity

### Tutoriels et Guides Complémentaires
- Unity Learn Platform : Cours interactifs gratuits
- Brackeys YouTube Channel : Tutoriels Unity de qualité
- Code Monkey : Patterns et bonnes pratiques Unity
- Unity Blog : Articles techniques et mises à jour

### Outils Recommandés
- **Visual Studio Code** avec extensions Unity
- **Unity Profiler** pour l'optimisation des performances
- **Unity Test Runner** pour les tests automatisés
- **Git LFS** pour la gestion des gros assets

### Communauté et Support
- Unity Forum : Support communautaire officiel
- Unity Discord : Chat en temps réel avec la communauté
- Stack Overflow : Questions techniques spécifiques
- Reddit r/Unity3D : Discussions et partage de projets

Cette documentation des fondamentaux Unity et C# fournit les bases nécessaires pour comprendre et contribuer au projet Brawl Anything. Les concepts abordés ici seront approfondis dans les chapitres suivants qui couvrent les aspects plus spécialisés comme Firebase, Nakama, et la réalité augmentée.

