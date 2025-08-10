# Développement AR/XR pour Brawl Anything

**Auteur:** Manus AI  
**Date:** 8 janvier 2025  
**Niveau:** Intermédiaire  
**Durée estimée:** 25 minutes (version courte) / 4-5 heures (version complète)  
**Prérequis:** Fondamentaux Unity et C#, concepts de réalité augmentée, appareils mobiles compatibles AR

## Table des matières

1. [Introduction](#introduction)
2. [Version Courte - Setup AR Rapide](#version-courte---setup-ar-rapide)
3. [Cours Complet](#cours-complet)
   - [3.1 AR Foundation et ARCore](#31-ar-foundation-et-arcore)
   - [3.2 Détection de Plans et Objets](#32-détection-de-plans-et-objets)
   - [3.3 Placement d'Objets Virtuels](#33-placement-dobjets-virtuels)
   - [3.4 Interaction Tactile en AR](#34-interaction-tactile-en-ar)
   - [3.5 Optimisation AR pour Mobile](#35-optimisation-ar-pour-mobile)
   - [3.6 Intégration avec le Système de Combat](#36-intégration-avec-le-système-de-combat)
4. [Ressources et Références](#ressources-et-références)

## Introduction

La réalité augmentée (AR) est au cœur de l'expérience Brawl Anything, permettant aux joueurs de faire combattre leurs personnages générés par IA dans leur environnement réel. Cette intégration AR transforme n'importe quel espace en arène de combat, créant une expérience immersive unique qui mélange le monde physique et virtuel.

### Objectifs d'apprentissage

À la fin de ce chapitre, vous serez capable de :
- Configurer AR Foundation et ARCore pour Unity
- Implémenter la détection de plans et d'objets dans l'environnement réel
- Placer et ancrer des objets virtuels dans l'espace AR
- Créer des interactions tactiles intuitives en réalité augmentée
- Optimiser les performances AR pour les appareils mobiles
- Intégrer le système AR avec les mécaniques de combat de Brawl Anything

### Contexte dans Brawl Anything

L'AR dans Brawl Anything permet aux joueurs de visualiser leurs personnages dans leur environnement réel, de définir des zones de combat sur des surfaces détectées, et d'interagir avec les combats en temps réel. Le système AR s'intègre avec Firebase pour la persistance des arènes créées, avec Nakama pour les combats multijoueurs en AR, et avec le système de génération de personnages pour afficher les créations IA dans l'espace réel.

## Version Courte - Setup AR Rapide

### Résumé Exécutif

AR Foundation pour Unity nécessite l'installation des packages AR, la configuration des paramètres de build Android, l'implémentation de la détection de plans, et le placement d'objets virtuels. Pour Brawl Anything, les fonctionnalités essentielles sont la détection de surfaces pour les arènes, le placement de personnages, et l'interaction tactile pour les combats.

### Setup Rapide

1. **Installation AR Foundation**
   ```bash
   # Via Package Manager Unity
   # AR Foundation
   # ARCore XR Plugin (Android)
   # XR Plugin Management
   ```

2. **Configuration de base**
   ```csharp
   using UnityEngine;
   using UnityEngine.XR.ARFoundation;
   using UnityEngine.XR.ARSubsystems;
   
   public class ARManager : MonoBehaviour
   {
       [SerializeField] private ARPlaneManager planeManager;
       [SerializeField] private ARRaycastManager raycastManager;
       [SerializeField] private GameObject characterPrefab;
       
       void Start()
       {
           // Activer la détection de plans
           planeManager.enabled = true;
           planeManager.planesChanged += OnPlanesChanged;
       }
       
       void Update()
       {
           // Détecter les touches pour placer des objets
           if (Input.touchCount > 0 && Input.GetTouch(0).phase == TouchPhase.Began)
           {
               PlaceCharacter(Input.GetTouch(0).position);
           }
       }
       
       private void PlaceCharacter(Vector2 screenPosition)
       {
           List<ARRaycastHit> hits = new List<ARRaycastHit>();
           
           if (raycastManager.Raycast(screenPosition, hits, TrackableType.PlaneWithinPolygon))
           {
               var hitPose = hits[0].pose;
               Instantiate(characterPrefab, hitPose.position, hitPose.rotation);
           }
       }
   }
   ```

3. **Détection de plans de base**
   ```csharp
   private void OnPlanesChanged(ARPlanesChangedEventArgs eventArgs)
   {
       foreach (var plane in eventArgs.added)
       {
           Debug.Log($"Nouveau plan détecté: {plane.trackableId}");
           // Marquer comme zone de combat potentielle
       }
   }
   ```

### Navigation vers Version Complète

Pour une implémentation complète :
- [AR Foundation](#31-ar-foundation-et-arcore) pour la configuration avancée
- [Détection](#32-détection-de-plans-et-objets) pour les algorithmes de reconnaissance
- [Placement](#33-placement-dobjets-virtuels) pour le système d'ancrage
- [Interaction](#34-interaction-tactile-en-ar) pour les contrôles de combat


## Cours Complet

### 3.1 AR Foundation et ARCore

AR Foundation est le framework unifié d'Unity pour le développement en réalité augmentée, tandis qu'ARCore est la plateforme AR de Google pour Android. Cette section couvre la configuration complète, l'optimisation des performances, et l'intégration spécifique pour Brawl Anything.

#### Configuration Complète AR Foundation

La configuration AR Foundation pour Brawl Anything nécessite une approche méthodique qui prend en compte les spécificités du jeu de combat, les performances mobiles, et la compatibilité avec différents appareils Android.

```csharp
// Gestionnaire AR centralisé pour Brawl Anything
using UnityEngine;
using UnityEngine.XR.ARFoundation;
using UnityEngine.XR.ARSubsystems;
using System.Collections.Generic;
using System.Threading.Tasks;
using BrawlAnything.Core;

namespace BrawlAnything.AR
{
    public class ARManager : MonoBehaviour
    {
        [Header("Configuration AR")]
        [SerializeField] private bool enablePlaneDetection = true;
        [SerializeField] private bool enableImageTracking = false;
        [SerializeField] private bool enableObjectTracking = false;
        [SerializeField] private bool enableLightEstimation = true;
        [SerializeField] private bool enableOcclusion = false;
        [SerializeField] private PlaneDetectionMode planeDetectionMode = PlaneDetectionMode.Horizontal;
        
        [Header("Composants AR")]
        [SerializeField] private ARSession arSession;
        [SerializeField] private ARSessionOrigin arSessionOrigin;
        [SerializeField] private ARCamera arCamera;
        [SerializeField] private ARPlaneManager planeManager;
        [SerializeField] private ARRaycastManager raycastManager;
        [SerializeField] private ARPointCloudManager pointCloudManager;
        [SerializeField] private ARLightEstimationManager lightEstimationManager;
        
        // État AR
        public bool IsARSupported { get; private set; }
        public bool IsARActive { get; private set; }
        public ARSessionState SessionState { get; private set; }
        public List<ARPlane> DetectedPlanes => new List<ARPlane>(planeManager.trackables);
        
        // Événements AR
        public event System.Action OnARInitialized;
        public event System.Action OnARStarted;
        public event System.Action OnARStopped;
        public event System.Action<ARSessionStateChangedEventArgs> OnSessionStateChanged;
        public event System.Action<ARPlane> OnPlaneAdded;
        public event System.Action<ARPlane> OnPlaneRemoved;
        public event System.Action<string> OnARError;
        
        private static ARManager instance;
        public static ARManager Instance => instance;
        
        void Awake()
        {
            if (instance == null)
            {
                instance = this;
                DontDestroyOnLoad(gameObject);
            }
            else
            {
                Destroy(gameObject);
            }
        }
        
        async void Start()
        {
            await InitializeARAsync();
        }
        
        // Initialiser AR de manière asynchrone
        private async Task InitializeARAsync()
        {
            try
            {
                Debug.Log("Initialisation AR...");
                
                // Vérifier le support AR
                IsARSupported = await CheckARSupportAsync();
                
                if (!IsARSupported)
                {
                    OnARError?.Invoke("AR non supporté sur cet appareil");
                    return;
                }
                
                // Configurer les composants AR
                ConfigureARComponents();
                
                // Configurer les événements
                SetupAREvents();
                
                OnARInitialized?.Invoke();
                Debug.Log("AR initialisé avec succès");
            }
            catch (System.Exception ex)
            {
                string errorMessage = $"Erreur initialisation AR: {ex.Message}";
                Debug.LogError(errorMessage);
                OnARError?.Invoke(errorMessage);
            }
        }
        
        // Vérifier le support AR
        private async Task<bool> CheckARSupportAsync()
        {
            try
            {
                var availabilityPromise = ARSession.CheckAvailabilityAsync();
                var availability = await availabilityPromise;
                
                switch (availability)
                {
                    case ARSessionAvailability.Supported:
                        Debug.Log("AR supporté");
                        return true;
                        
                    case ARSessionAvailability.SupportedNotInstalled:
                        Debug.Log("AR supporté mais non installé, installation en cours...");
                        var installPromise = ARSession.InstallAsync();
                        var installResult = await installPromise;
                        return installResult == ARSessionInstallStatus.Success;
                        
                    case ARSessionAvailability.Unsupported:
                        Debug.LogWarning("AR non supporté sur cet appareil");
                        return false;
                        
                    default:
                        Debug.LogWarning($"État AR inconnu: {availability}");
                        return false;
                }
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur vérification support AR: {ex.Message}");
                return false;
            }
        }
        
        // Configurer les composants AR
        private void ConfigureARComponents()
        {
            // Configuration de la session AR
            if (arSession == null)
            {
                arSession = FindObjectOfType<ARSession>();
                if (arSession == null)
                {
                    var sessionGO = new GameObject("AR Session");
                    arSession = sessionGO.AddComponent<ARSession>();
                }
            }
            
            // Configuration de l'origine de session
            if (arSessionOrigin == null)
            {
                arSessionOrigin = FindObjectOfType<ARSessionOrigin>();
                if (arSessionOrigin == null)
                {
                    var originGO = new GameObject("AR Session Origin");
                    arSessionOrigin = originGO.AddComponent<ARSessionOrigin>();
                }
            }
            
            // Configuration de la caméra AR
            if (arCamera == null)
            {
                arCamera = FindObjectOfType<ARCamera>();
                if (arCamera == null)
                {
                    var cameraGO = new GameObject("AR Camera");
                    arCamera = cameraGO.AddComponent<ARCamera>();
                    arSessionOrigin.camera = arCamera;
                }
            }
            
            // Configuration du gestionnaire de plans
            ConfigurePlaneManager();
            
            // Configuration du gestionnaire de raycast
            ConfigureRaycastManager();
            
            // Configuration de l'estimation de lumière
            ConfigureLightEstimation();
            
            // Configuration du nuage de points
            ConfigurePointCloudManager();
        }
        
        // Configurer le gestionnaire de plans
        private void ConfigurePlaneManager()
        {
            if (enablePlaneDetection)
            {
                if (planeManager == null)
                {
                    planeManager = arSessionOrigin.gameObject.GetComponent<ARPlaneManager>();
                    if (planeManager == null)
                    {
                        planeManager = arSessionOrigin.gameObject.AddComponent<ARPlaneManager>();
                    }
                }
                
                planeManager.requestedDetectionMode = planeDetectionMode;
                planeManager.enabled = true;
                
                // Créer un prefab de plan par défaut si nécessaire
                if (planeManager.planePrefab == null)
                {
                    planeManager.planePrefab = CreateDefaultPlanePrefab();
                }
            }
        }
        
        // Configurer le gestionnaire de raycast
        private void ConfigureRaycastManager()
        {
            if (raycastManager == null)
            {
                raycastManager = arSessionOrigin.gameObject.GetComponent<ARRaycastManager>();
                if (raycastManager == null)
                {
                    raycastManager = arSessionOrigin.gameObject.AddComponent<ARRaycastManager>();
                }
            }
            
            raycastManager.enabled = true;
        }
        
        // Configurer l'estimation de lumière
        private void ConfigureLightEstimation()
        {
            if (enableLightEstimation)
            {
                if (lightEstimationManager == null)
                {
                    lightEstimationManager = arSessionOrigin.gameObject.GetComponent<ARLightEstimationManager>();
                    if (lightEstimationManager == null)
                    {
                        lightEstimationManager = arSessionOrigin.gameObject.AddComponent<ARLightEstimationManager>();
                    }
                }
                
                lightEstimationManager.enabled = true;
            }
        }
        
        // Configurer le gestionnaire de nuage de points
        private void ConfigurePointCloudManager()
        {
            if (pointCloudManager == null)
            {
                pointCloudManager = arSessionOrigin.gameObject.GetComponent<ARPointCloudManager>();
                if (pointCloudManager == null)
                {
                    pointCloudManager = arSessionOrigin.gameObject.AddComponent<ARPointCloudManager>();
                }
            }
            
            // Créer un prefab de point par défaut si nécessaire
            if (pointCloudManager.pointCloudPrefab == null)
            {
                pointCloudManager.pointCloudPrefab = CreateDefaultPointCloudPrefab();
            }
            
            pointCloudManager.enabled = true;
        }
        
        // Configurer les événements AR
        private void SetupAREvents()
        {
            // Événements de session
            ARSession.stateChanged += OnARSessionStateChanged;
            
            // Événements de plans
            if (planeManager != null)
            {
                planeManager.planesChanged += OnPlanesChanged;
            }
            
            // Événements d'estimation de lumière
            if (lightEstimationManager != null)
            {
                lightEstimationManager.lightEstimationChanged += OnLightEstimationChanged;
            }
        }
        
        // Démarrer la session AR
        public async Task<bool> StartARSessionAsync()
        {
            try
            {
                if (!IsARSupported)
                {
                    OnARError?.Invoke("AR non supporté");
                    return false;
                }
                
                if (IsARActive)
                {
                    Debug.LogWarning("Session AR déjà active");
                    return true;
                }
                
                // Activer la session
                arSession.enabled = true;
                
                // Attendre que la session soit prête
                await WaitForSessionReady();
                
                IsARActive = true;
                OnARStarted?.Invoke();
                
                Debug.Log("Session AR démarrée");
                return true;
            }
            catch (System.Exception ex)
            {
                string errorMessage = $"Erreur démarrage session AR: {ex.Message}";
                Debug.LogError(errorMessage);
                OnARError?.Invoke(errorMessage);
                return false;
            }
        }
        
        // Arrêter la session AR
        public async Task<bool> StopARSessionAsync()
        {
            try
            {
                if (!IsARActive)
                {
                    return true;
                }
                
                // Désactiver la session
                arSession.enabled = false;
                
                // Nettoyer les objets AR
                ClearARObjects();
                
                IsARActive = false;
                OnARStopped?.Invoke();
                
                Debug.Log("Session AR arrêtée");
                return true;
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur arrêt session AR: {ex.Message}");
                return false;
            }
        }
        
        // Attendre que la session soit prête
        private async Task WaitForSessionReady()
        {
            int maxWaitTime = 10000; // 10 secondes
            int waitTime = 0;
            
            while (SessionState != ARSessionState.SessionTracking && waitTime < maxWaitTime)
            {
                await Task.Delay(100);
                waitTime += 100;
            }
            
            if (waitTime >= maxWaitTime)
            {
                throw new System.TimeoutException("Timeout lors de l'initialisation de la session AR");
            }
        }
        
        // Nettoyer les objets AR
        private void ClearARObjects()
        {
            // Supprimer tous les plans détectés
            if (planeManager != null)
            {
                foreach (var plane in planeManager.trackables)
                {
                    planeManager.RemoveTrackable(plane);
                }
            }
            
            // Supprimer tous les nuages de points
            if (pointCloudManager != null)
            {
                foreach (var pointCloud in pointCloudManager.trackables)
                {
                    pointCloudManager.RemoveTrackable(pointCloud);
                }
            }
        }
        
        // Créer un prefab de plan par défaut
        private GameObject CreateDefaultPlanePrefab()
        {
            var planePrefab = new GameObject("AR Plane");
            
            // Ajouter un mesh renderer pour visualiser le plan
            var meshRenderer = planePrefab.AddComponent<MeshRenderer>();
            var meshFilter = planePrefab.AddComponent<MeshFilter>();
            
            // Créer un matériau semi-transparent
            var material = new Material(Shader.Find("Universal Render Pipeline/Lit"));
            material.color = new Color(0f, 1f, 0f, 0.3f); // Vert semi-transparent
            material.SetFloat("_Surface", 1); // Transparent
            material.SetFloat("_Blend", 0); // Alpha blend
            meshRenderer.material = material;
            
            // Ajouter le composant ARPlane
            planePrefab.AddComponent<ARPlane>();
            
            // Ajouter le composant ARPlaneMeshVisualizer
            planePrefab.AddComponent<ARPlaneMeshVisualizer>();
            
            return planePrefab;
        }
        
        // Créer un prefab de nuage de points par défaut
        private GameObject CreateDefaultPointCloudPrefab()
        {
            var pointCloudPrefab = new GameObject("AR Point Cloud");
            
            // Ajouter un particle system pour visualiser les points
            var particleSystem = pointCloudPrefab.AddComponent<ParticleSystem>();
            var main = particleSystem.main;
            main.startLifetime = float.MaxValue;
            main.startSpeed = 0;
            main.startSize = 0.01f;
            main.startColor = Color.white;
            main.maxParticles = 1000;
            
            // Ajouter le composant ARPointCloud
            pointCloudPrefab.AddComponent<ARPointCloud>();
            
            return pointCloudPrefab;
        }
        
        // Gestion des événements AR
        private void OnARSessionStateChanged(ARSessionStateChangedEventArgs eventArgs)
        {
            SessionState = eventArgs.state;
            OnSessionStateChanged?.Invoke(eventArgs);
            
            switch (eventArgs.state)
            {
                case ARSessionState.SessionInitializing:
                    Debug.Log("Session AR en cours d'initialisation...");
                    break;
                    
                case ARSessionState.SessionTracking:
                    Debug.Log("Session AR en cours de suivi");
                    break;
                    
                case ARSessionState.NotSupported:
                    OnARError?.Invoke("AR non supporté sur cet appareil");
                    break;
                    
                case ARSessionState.NeedsInstall:
                    Debug.Log("Installation AR requise");
                    break;
                    
                case ARSessionState.Installing:
                    Debug.Log("Installation AR en cours...");
                    break;
                    
                case ARSessionState.Unsupported:
                    OnARError?.Invoke("AR non supporté");
                    break;
            }
        }
        
        private void OnPlanesChanged(ARPlanesChangedEventArgs eventArgs)
        {
            // Nouveaux plans détectés
            foreach (var plane in eventArgs.added)
            {
                Debug.Log($"Nouveau plan détecté: {plane.trackableId}, Taille: {plane.size}");
                OnPlaneAdded?.Invoke(plane);
                
                // Marquer comme zone de combat potentielle
                MarkAsCombatZone(plane);
            }
            
            // Plans mis à jour
            foreach (var plane in eventArgs.updated)
            {
                Debug.Log($"Plan mis à jour: {plane.trackableId}, Nouvelle taille: {plane.size}");
            }
            
            // Plans supprimés
            foreach (var plane in eventArgs.removed)
            {
                Debug.Log($"Plan supprimé: {plane.trackableId}");
                OnPlaneRemoved?.Invoke(plane);
            }
        }
        
        private void OnLightEstimationChanged(ARLightEstimationChangedEventArgs eventArgs)
        {
            // Mettre à jour l'éclairage du jeu basé sur l'estimation AR
            if (eventArgs.lightEstimation.averageBrightness.HasValue)
            {
                float brightness = eventArgs.lightEstimation.averageBrightness.Value;
                UpdateGameLighting(brightness);
            }
            
            if (eventArgs.lightEstimation.averageColorTemperature.HasValue)
            {
                float temperature = eventArgs.lightEstimation.averageColorTemperature.Value;
                UpdateColorTemperature(temperature);
            }
        }
        
        // Marquer un plan comme zone de combat
        private void MarkAsCombatZone(ARPlane plane)
        {
            // Vérifier si le plan est assez grand pour un combat
            if (plane.size.x * plane.size.y >= 1.0f) // Au moins 1 m²
            {
                // Ajouter un indicateur visuel
                var combatZoneIndicator = CreateCombatZoneIndicator();
                combatZoneIndicator.transform.SetParent(plane.transform);
                combatZoneIndicator.transform.localPosition = Vector3.zero;
                combatZoneIndicator.transform.localRotation = Quaternion.identity;
                
                // Notifier le système de combat
                GameEvents.TriggerCombatZoneDetected(plane);
            }
        }
        
        // Créer un indicateur de zone de combat
        private GameObject CreateCombatZoneIndicator()
        {
            var indicator = GameObject.CreatePrimitive(PrimitiveType.Cylinder);
            indicator.name = "Combat Zone Indicator";
            
            // Configurer l'apparence
            var renderer = indicator.GetComponent<Renderer>();
            var material = new Material(Shader.Find("Universal Render Pipeline/Lit"));
            material.color = new Color(1f, 0f, 0f, 0.5f); // Rouge semi-transparent
            renderer.material = material;
            
            // Ajuster la taille
            indicator.transform.localScale = new Vector3(2f, 0.1f, 2f);
            
            // Supprimer le collider
            Destroy(indicator.GetComponent<Collider>());
            
            return indicator;
        }
        
        // Mettre à jour l'éclairage du jeu
        private void UpdateGameLighting(float brightness)
        {
            // Ajuster l'intensité de la lumière directionnelle
            var mainLight = RenderSettings.sun;
            if (mainLight != null)
            {
                mainLight.intensity = Mathf.Clamp(brightness, 0.5f, 2f);
            }
        }
        
        // Mettre à jour la température de couleur
        private void UpdateColorTemperature(float temperature)
        {
            // Ajuster la couleur de la lumière basée sur la température
            var mainLight = RenderSettings.sun;
            if (mainLight != null)
            {
                // Convertir la température en couleur
                Color lightColor = TemperatureToColor(temperature);
                mainLight.color = lightColor;
            }
        }
        
        // Convertir la température en couleur
        private Color TemperatureToColor(float temperature)
        {
            // Simplification de la conversion température -> couleur
            temperature = Mathf.Clamp(temperature, 2000f, 8000f);
            
            if (temperature < 3000f)
            {
                return new Color(1f, 0.7f, 0.4f); // Chaud/orange
            }
            else if (temperature < 5000f)
            {
                return new Color(1f, 0.9f, 0.8f); // Neutre
            }
            else
            {
                return new Color(0.8f, 0.9f, 1f); // Froid/bleu
            }
        }
        
        // Obtenir les informations de performance AR
        public ARPerformanceInfo GetPerformanceInfo()
        {
            return new ARPerformanceInfo
            {
                SessionState = SessionState,
                PlaneCount = DetectedPlanes.Count,
                TrackingQuality = GetTrackingQuality(),
                FrameRate = GetARFrameRate(),
                IsLightEstimationActive = lightEstimationManager?.enabled ?? false
            };
        }
        
        private TrackingQuality GetTrackingQuality()
        {
            // Évaluer la qualité du suivi basée sur l'état de la session
            switch (SessionState)
            {
                case ARSessionState.SessionTracking:
                    return DetectedPlanes.Count > 0 ? TrackingQuality.Good : TrackingQuality.Fair;
                case ARSessionState.SessionInitializing:
                    return TrackingQuality.Poor;
                default:
                    return TrackingQuality.None;
            }
        }
        
        private float GetARFrameRate()
        {
            // Retourner le framerate AR (simulation)
            return 1f / Time.deltaTime;
        }
        
        void OnDestroy()
        {
            // Nettoyer les événements
            ARSession.stateChanged -= OnARSessionStateChanged;
            
            if (planeManager != null)
            {
                planeManager.planesChanged -= OnPlanesChanged;
            }
            
            if (lightEstimationManager != null)
            {
                lightEstimationManager.lightEstimationChanged -= OnLightEstimationChanged;
            }
        }
        
        void OnApplicationPause(bool pauseStatus)
        {
            // Gérer la pause de l'application
            if (pauseStatus && IsARActive)
            {
                _ = StopARSessionAsync();
            }
            else if (!pauseStatus && IsARSupported)
            {
                _ = StartARSessionAsync();
            }
        }
    }
    
    // Classes de données pour AR
    public class ARPerformanceInfo
    {
        public ARSessionState SessionState;
        public int PlaneCount;
        public TrackingQuality TrackingQuality;
        public float FrameRate;
        public bool IsLightEstimationActive;
    }
    
    public enum TrackingQuality
    {
        None,
        Poor,
        Fair,
        Good,
        Excellent
    }
}
```

Cette implémentation complète d'AR Foundation pour Brawl Anything fournit une base solide pour le développement AR, avec une configuration automatique des composants, une gestion robuste des erreurs, et une intégration spécifique aux besoins du jeu de combat en réalité augmentée.


### 3.2 Détection de Plans et Objets

La détection de plans et d'objets est fondamentale pour créer des arènes de combat réalistes dans Brawl Anything. Cette section couvre les algorithmes de détection avancés, la classification des surfaces, et l'optimisation pour différents environnements.

#### Système de Détection Avancé

Le système de détection de Brawl Anything va au-delà de la simple détection de plans horizontaux pour identifier différents types de surfaces et objets qui peuvent influencer le gameplay.

```csharp
// Système de détection avancé pour Brawl Anything
using UnityEngine;
using UnityEngine.XR.ARFoundation;
using UnityEngine.XR.ARSubsystems;
using System.Collections.Generic;
using System.Linq;
using BrawlAnything.Core;

namespace BrawlAnything.AR.Detection
{
    public class AdvancedDetectionManager : MonoBehaviour
    {
        [Header("Configuration Détection")]
        [SerializeField] private float minPlaneSize = 0.5f;
        [SerializeField] private float maxPlaneSize = 10f;
        [SerializeField] private float planeUpdateInterval = 0.5f;
        [SerializeField] private bool enableSemanticSegmentation = true;
        [SerializeField] private bool enableObjectClassification = true;
        [SerializeField] private bool enableEnvironmentAnalysis = true;
        
        [Header("Filtres de Détection")]
        [SerializeField] private SurfaceType[] allowedSurfaceTypes = { SurfaceType.Floor, SurfaceType.Table, SurfaceType.Ground };
        [SerializeField] private float minimumCombatAreaSize = 1.0f;
        [SerializeField] private float maximumCombatAreaSize = 25.0f;
        
        // Gestionnaires de détection
        private ARPlaneManager planeManager;
        private ARRaycastManager raycastManager;
        private Dictionary<TrackableId, DetectedSurface> detectedSurfaces;
        private Dictionary<TrackableId, EnvironmentObject> detectedObjects;
        private List<CombatArena> availableArenas;
        
        // Événements de détection
        public event System.Action<DetectedSurface> OnSurfaceDetected;
        public event System.Action<DetectedSurface> OnSurfaceUpdated;
        public event System.Action<DetectedSurface> OnSurfaceRemoved;
        public event System.Action<CombatArena> OnArenaCreated;
        public event System.Action<CombatArena> OnArenaDestroyed;
        public event System.Action<EnvironmentObject> OnObjectDetected;
        
        private float lastPlaneUpdateTime;
        
        private static AdvancedDetectionManager instance;
        public static AdvancedDetectionManager Instance => instance;
        
        void Awake()
        {
            if (instance == null)
            {
                instance = this;
                detectedSurfaces = new Dictionary<TrackableId, DetectedSurface>();
                detectedObjects = new Dictionary<TrackableId, EnvironmentObject>();
                availableArenas = new List<CombatArena>();
            }
            else
            {
                Destroy(gameObject);
            }
        }
        
        void Start()
        {
            InitializeDetection();
        }
        
        // Initialiser le système de détection
        private void InitializeDetection()
        {
            planeManager = ARManager.Instance?.GetComponent<ARPlaneManager>();
            raycastManager = ARManager.Instance?.GetComponent<ARRaycastManager>();
            
            if (planeManager != null)
            {
                planeManager.planesChanged += OnPlanesChanged;
            }
            
            Debug.Log("Système de détection avancé initialisé");
        }
        
        // Traiter les changements de plans
        private void OnPlanesChanged(ARPlanesChangedEventArgs eventArgs)
        {
            // Traiter les nouveaux plans
            foreach (var plane in eventArgs.added)
            {
                ProcessNewPlane(plane);
            }
            
            // Traiter les plans mis à jour
            foreach (var plane in eventArgs.updated)
            {
                ProcessUpdatedPlane(plane);
            }
            
            // Traiter les plans supprimés
            foreach (var plane in eventArgs.removed)
            {
                ProcessRemovedPlane(plane);
            }
        }
        
        // Traiter un nouveau plan
        private void ProcessNewPlane(ARPlane plane)
        {
            var surface = AnalyzePlane(plane);
            
            if (surface != null && IsSurfaceValid(surface))
            {
                detectedSurfaces[plane.trackableId] = surface;
                OnSurfaceDetected?.Invoke(surface);
                
                Debug.Log($"Nouvelle surface détectée: {surface.Type}, Taille: {surface.Size}");
                
                // Vérifier si la surface peut être une arène de combat
                if (CanBeCombatArena(surface))
                {
                    CreateCombatArena(surface);
                }
            }
        }
        
        // Traiter un plan mis à jour
        private void ProcessUpdatedPlane(ARPlane plane)
        {
            if (detectedSurfaces.TryGetValue(plane.trackableId, out DetectedSurface surface))
            {
                // Mettre à jour les propriétés de la surface
                UpdateSurfaceProperties(surface, plane);
                OnSurfaceUpdated?.Invoke(surface);
                
                // Mettre à jour l'arène associée si elle existe
                var arena = availableArenas.FirstOrDefault(a => a.SurfaceId == plane.trackableId);
                if (arena != null)
                {
                    UpdateArenaProperties(arena, surface);
                }
            }
        }
        
        // Traiter un plan supprimé
        private void ProcessRemovedPlane(ARPlane plane)
        {
            if (detectedSurfaces.TryGetValue(plane.trackableId, out DetectedSurface surface))
            {
                detectedSurfaces.Remove(plane.trackableId);
                OnSurfaceRemoved?.Invoke(surface);
                
                // Supprimer l'arène associée
                var arena = availableArenas.FirstOrDefault(a => a.SurfaceId == plane.trackableId);
                if (arena != null)
                {
                    availableArenas.Remove(arena);
                    OnArenaDestroyed?.Invoke(arena);
                }
                
                Debug.Log($"Surface supprimée: {surface.Type}");
            }
        }
        
        // Analyser un plan pour déterminer ses propriétés
        private DetectedSurface AnalyzePlane(ARPlane plane)
        {
            var surface = new DetectedSurface
            {
                Id = plane.trackableId,
                Plane = plane,
                Position = plane.center,
                Rotation = plane.transform.rotation,
                Size = plane.size,
                Normal = plane.normal,
                Type = ClassifySurface(plane),
                Quality = CalculateSurfaceQuality(plane),
                Timestamp = System.DateTime.UtcNow
            };
            
            // Analyser la géométrie de la surface
            AnalyzeSurfaceGeometry(surface);
            
            // Analyser l'environnement autour de la surface
            if (enableEnvironmentAnalysis)
            {
                AnalyzeSurroundingEnvironment(surface);
            }
            
            return surface;
        }
        
        // Classifier le type de surface
        private SurfaceType ClassifySurface(ARPlane plane)
        {
            // Analyser l'orientation du plan
            Vector3 up = Vector3.up;
            float dotProduct = Vector3.Dot(plane.normal, up);
            
            // Plan horizontal (sol, table)
            if (dotProduct > 0.8f)
            {
                // Analyser la hauteur pour distinguer sol/table
                float height = plane.center.y;
                
                if (height < 0.2f)
                {
                    return SurfaceType.Floor;
                }
                else if (height > 0.2f && height < 1.5f)
                {
                    return SurfaceType.Table;
                }
                else
                {
                    return SurfaceType.Platform;
                }
            }
            // Plan vertical (mur)
            else if (Mathf.Abs(dotProduct) < 0.3f)
            {
                return SurfaceType.Wall;
            }
            // Plan incliné
            else
            {
                return SurfaceType.Slope;
            }
        }
        
        // Calculer la qualité de la surface
        private SurfaceQuality CalculateSurfaceQuality(ARPlane plane)
        {
            float qualityScore = 0f;
            
            // Facteur de taille (surfaces moyennes sont meilleures)
            float sizeArea = plane.size.x * plane.size.y;
            if (sizeArea >= minimumCombatAreaSize && sizeArea <= maximumCombatAreaSize)
            {
                qualityScore += 0.4f;
            }
            else if (sizeArea < minimumCombatAreaSize)
            {
                qualityScore += 0.1f;
            }
            else
            {
                qualityScore += 0.2f;
            }
            
            // Facteur de stabilité (plans stables sont meilleurs)
            if (plane.trackingState == TrackingState.Tracking)
            {
                qualityScore += 0.3f;
            }
            
            // Facteur de forme (rectangulaire est mieux)
            float aspectRatio = Mathf.Max(plane.size.x, plane.size.y) / Mathf.Min(plane.size.x, plane.size.y);
            if (aspectRatio < 2f)
            {
                qualityScore += 0.3f;
            }
            else if (aspectRatio < 4f)
            {
                qualityScore += 0.2f;
            }
            
            // Convertir le score en qualité
            if (qualityScore >= 0.8f)
                return SurfaceQuality.Excellent;
            else if (qualityScore >= 0.6f)
                return SurfaceQuality.Good;
            else if (qualityScore >= 0.4f)
                return SurfaceQuality.Fair;
            else
                return SurfaceQuality.Poor;
        }
        
        // Analyser la géométrie de la surface
        private void AnalyzeSurfaceGeometry(DetectedSurface surface)
        {
            var plane = surface.Plane;
            
            // Calculer les propriétés géométriques
            surface.Area = plane.size.x * plane.size.y;
            surface.Perimeter = 2 * (plane.size.x + plane.size.y);
            surface.AspectRatio = Mathf.Max(plane.size.x, plane.size.y) / Mathf.Min(plane.size.x, plane.size.y);
            
            // Analyser la forme
            surface.Shape = DetermineShape(plane);
            
            // Calculer les coins de la surface
            surface.Corners = CalculateSurfaceCorners(plane);
        }
        
        // Déterminer la forme de la surface
        private SurfaceShape DetermineShape(ARPlane plane)
        {
            float aspectRatio = Mathf.Max(plane.size.x, plane.size.y) / Mathf.Min(plane.size.x, plane.size.y);
            
            if (aspectRatio < 1.2f)
            {
                return SurfaceShape.Square;
            }
            else if (aspectRatio < 2f)
            {
                return SurfaceShape.Rectangle;
            }
            else
            {
                return SurfaceShape.Elongated;
            }
        }
        
        // Calculer les coins de la surface
        private Vector3[] CalculateSurfaceCorners(ARPlane plane)
        {
            Vector3 center = plane.center;
            Vector3 right = plane.transform.right * plane.size.x * 0.5f;
            Vector3 forward = plane.transform.forward * plane.size.y * 0.5f;
            
            return new Vector3[]
            {
                center - right - forward, // Coin arrière gauche
                center + right - forward, // Coin arrière droit
                center + right + forward, // Coin avant droit
                center - right + forward  // Coin avant gauche
            };
        }
        
        // Analyser l'environnement autour de la surface
        private void AnalyzeSurroundingEnvironment(DetectedSurface surface)
        {
            var environmentData = new EnvironmentData();
            
            // Analyser l'éclairage
            environmentData.LightingConditions = AnalyzeLighting(surface.Position);
            
            // Analyser l'espace libre autour
            environmentData.FreeSpace = AnalyzeFreeSpace(surface);
            
            // Analyser les obstacles
            environmentData.Obstacles = DetectObstacles(surface);
            
            surface.Environment = environmentData;
        }
        
        // Analyser les conditions d'éclairage
        private LightingConditions AnalyzeLighting(Vector3 position)
        {
            // Simulation d'analyse d'éclairage
            // Dans un vrai projet, utiliser les données d'estimation de lumière AR
            
            var lightEstimation = ARManager.Instance?.GetComponent<ARLightEstimationManager>();
            
            if (lightEstimation != null && lightEstimation.enabled)
            {
                // Utiliser les données réelles d'estimation de lumière
                return LightingConditions.Good;
            }
            
            return LightingConditions.Unknown;
        }
        
        // Analyser l'espace libre
        private float AnalyzeFreeSpace(DetectedSurface surface)
        {
            // Calculer l'espace libre autour de la surface
            float freeSpaceRadius = 0f;
            Vector3 center = surface.Position;
            
            // Effectuer des raycasts dans différentes directions
            for (int angle = 0; angle < 360; angle += 30)
            {
                Vector3 direction = Quaternion.Euler(0, angle, 0) * Vector3.forward;
                
                if (Physics.Raycast(center, direction, out RaycastHit hit, 5f))
                {
                    freeSpaceRadius += hit.distance;
                }
                else
                {
                    freeSpaceRadius += 5f; // Distance maximale
                }
            }
            
            return freeSpaceRadius / 12f; // Moyenne des 12 directions
        }
        
        // Détecter les obstacles
        private List<Vector3> DetectObstacles(DetectedSurface surface)
        {
            var obstacles = new List<Vector3>();
            
            // Utiliser les autres plans détectés comme obstacles potentiels
            foreach (var otherSurface in detectedSurfaces.Values)
            {
                if (otherSurface.Id != surface.Id)
                {
                    float distance = Vector3.Distance(surface.Position, otherSurface.Position);
                    
                    // Si un autre plan est proche et vertical, c'est un obstacle
                    if (distance < 3f && otherSurface.Type == SurfaceType.Wall)
                    {
                        obstacles.Add(otherSurface.Position);
                    }
                }
            }
            
            return obstacles;
        }
        
        // Vérifier si une surface est valide
        private bool IsSurfaceValid(DetectedSurface surface)
        {
            // Vérifier le type de surface
            if (!allowedSurfaceTypes.Contains(surface.Type))
            {
                return false;
            }
            
            // Vérifier la taille
            if (surface.Area < minPlaneSize || surface.Area > maxPlaneSize)
            {
                return false;
            }
            
            // Vérifier la qualité
            if (surface.Quality == SurfaceQuality.Poor)
            {
                return false;
            }
            
            return true;
        }
        
        // Vérifier si une surface peut être une arène de combat
        private bool CanBeCombatArena(DetectedSurface surface)
        {
            // Vérifier la taille minimale pour un combat
            if (surface.Area < minimumCombatAreaSize)
            {
                return false;
            }
            
            // Vérifier que c'est une surface horizontale
            if (surface.Type != SurfaceType.Floor && surface.Type != SurfaceType.Table && surface.Type != SurfaceType.Platform)
            {
                return false;
            }
            
            // Vérifier la qualité
            if (surface.Quality == SurfaceQuality.Poor)
            {
                return false;
            }
            
            return true;
        }
        
        // Créer une arène de combat
        private void CreateCombatArena(DetectedSurface surface)
        {
            var arena = new CombatArena
            {
                Id = System.Guid.NewGuid().ToString(),
                SurfaceId = surface.Id,
                Surface = surface,
                Name = GenerateArenaName(surface),
                MaxPlayers = CalculateMaxPlayers(surface),
                RecommendedGameModes = GetRecommendedGameModes(surface),
                CreatedAt = System.DateTime.UtcNow,
                IsActive = true
            };
            
            // Calculer les zones de spawn
            arena.SpawnZones = CalculateSpawnZones(surface);
            
            // Calculer les limites de l'arène
            arena.Boundaries = CalculateArenaBoundaries(surface);
            
            availableArenas.Add(arena);
            OnArenaCreated?.Invoke(arena);
            
            Debug.Log($"Arène de combat créée: {arena.Name}, Joueurs max: {arena.MaxPlayers}");
        }
        
        // Générer un nom d'arène
        private string GenerateArenaName(DetectedSurface surface)
        {
            string baseName = surface.Type switch
            {
                SurfaceType.Floor => "Arène au Sol",
                SurfaceType.Table => "Arène de Table",
                SurfaceType.Platform => "Plateforme de Combat",
                _ => "Arène"
            };
            
            string sizeModifier = surface.Area switch
            {
                < 2f => "Petite",
                < 5f => "Moyenne",
                < 10f => "Grande",
                _ => "Énorme"
            };
            
            return $"{sizeModifier} {baseName}";
        }
        
        // Calculer le nombre maximum de joueurs
        private int CalculateMaxPlayers(DetectedSurface surface)
        {
            // Basé sur la taille de la surface
            float area = surface.Area;
            
            if (area < 2f)
                return 2;
            else if (area < 5f)
                return 4;
            else if (area < 10f)
                return 6;
            else
                return 8;
        }
        
        // Obtenir les modes de jeu recommandés
        private List<string> GetRecommendedGameModes(DetectedSurface surface)
        {
            var modes = new List<string>();
            
            // Basé sur la taille et la forme
            if (surface.Area >= 2f)
            {
                modes.Add("1v1");
            }
            
            if (surface.Area >= 4f)
            {
                modes.Add("2v2");
                modes.Add("FreeForAll");
            }
            
            if (surface.Area >= 8f)
            {
                modes.Add("TeamBattle");
                modes.Add("KingOfTheHill");
            }
            
            return modes;
        }
        
        // Calculer les zones de spawn
        private List<Vector3> CalculateSpawnZones(DetectedSurface surface)
        {
            var spawnZones = new List<Vector3>();
            Vector3 center = surface.Position;
            float radius = Mathf.Min(surface.Size.x, surface.Size.y) * 0.3f;
            
            // Créer des zones de spawn en cercle autour du centre
            int maxPlayers = CalculateMaxPlayers(surface);
            for (int i = 0; i < maxPlayers; i++)
            {
                float angle = (360f / maxPlayers) * i;
                Vector3 offset = Quaternion.Euler(0, angle, 0) * Vector3.forward * radius;
                spawnZones.Add(center + offset);
            }
            
            return spawnZones;
        }
        
        // Calculer les limites de l'arène
        private Bounds CalculateArenaBoundaries(DetectedSurface surface)
        {
            Vector3 center = surface.Position;
            Vector3 size = new Vector3(surface.Size.x, 2f, surface.Size.y); // Hauteur de 2m
            
            return new Bounds(center, size);
        }
        
        // Mettre à jour les propriétés d'une surface
        private void UpdateSurfaceProperties(DetectedSurface surface, ARPlane plane)
        {
            surface.Position = plane.center;
            surface.Rotation = plane.transform.rotation;
            surface.Size = plane.size;
            surface.Area = plane.size.x * plane.size.y;
            surface.Quality = CalculateSurfaceQuality(plane);
            surface.Corners = CalculateSurfaceCorners(plane);
        }
        
        // Mettre à jour les propriétés d'une arène
        private void UpdateArenaProperties(CombatArena arena, DetectedSurface surface)
        {
            arena.MaxPlayers = CalculateMaxPlayers(surface);
            arena.SpawnZones = CalculateSpawnZones(surface);
            arena.Boundaries = CalculateArenaBoundaries(surface);
            arena.RecommendedGameModes = GetRecommendedGameModes(surface);
        }
        
        // Obtenir toutes les arènes disponibles
        public List<CombatArena> GetAvailableArenas()
        {
            return availableArenas.Where(a => a.IsActive).ToList();
        }
        
        // Obtenir la meilleure arène pour un nombre de joueurs
        public CombatArena GetBestArenaForPlayers(int playerCount)
        {
            return availableArenas
                .Where(a => a.IsActive && a.MaxPlayers >= playerCount)
                .OrderBy(a => a.MaxPlayers) // Préférer les arènes plus petites
                .ThenByDescending(a => a.Surface.Quality)
                .FirstOrDefault();
        }
        
        // Obtenir les surfaces par type
        public List<DetectedSurface> GetSurfacesByType(SurfaceType type)
        {
            return detectedSurfaces.Values.Where(s => s.Type == type).ToList();
        }
        
        void Update()
        {
            // Mise à jour périodique des plans
            if (Time.time - lastPlaneUpdateTime > planeUpdateInterval)
            {
                UpdatePlaneAnalysis();
                lastPlaneUpdateTime = Time.time;
            }
        }
        
        // Mise à jour de l'analyse des plans
        private void UpdatePlaneAnalysis()
        {
            foreach (var surface in detectedSurfaces.Values.ToList())
            {
                if (surface.Plane != null && surface.Plane.trackingState == TrackingState.Tracking)
                {
                    // Réévaluer la qualité de la surface
                    var newQuality = CalculateSurfaceQuality(surface.Plane);
                    if (newQuality != surface.Quality)
                    {
                        surface.Quality = newQuality;
                        OnSurfaceUpdated?.Invoke(surface);
                    }
                }
            }
        }
        
        void OnDestroy()
        {
            if (planeManager != null)
            {
                planeManager.planesChanged -= OnPlanesChanged;
            }
        }
    }
    
    // Classes de données pour la détection
    public class DetectedSurface
    {
        public TrackableId Id;
        public ARPlane Plane;
        public Vector3 Position;
        public Quaternion Rotation;
        public Vector2 Size;
        public Vector3 Normal;
        public SurfaceType Type;
        public SurfaceQuality Quality;
        public SurfaceShape Shape;
        public float Area;
        public float Perimeter;
        public float AspectRatio;
        public Vector3[] Corners;
        public EnvironmentData Environment;
        public System.DateTime Timestamp;
    }
    
    public class CombatArena
    {
        public string Id;
        public TrackableId SurfaceId;
        public DetectedSurface Surface;
        public string Name;
        public int MaxPlayers;
        public List<string> RecommendedGameModes;
        public List<Vector3> SpawnZones;
        public Bounds Boundaries;
        public bool IsActive;
        public System.DateTime CreatedAt;
    }
    
    public class EnvironmentObject
    {
        public string Id;
        public Vector3 Position;
        public Quaternion Rotation;
        public Vector3 Size;
        public ObjectType Type;
        public float Confidence;
    }
    
    public class EnvironmentData
    {
        public LightingConditions LightingConditions;
        public float FreeSpace;
        public List<Vector3> Obstacles;
    }
    
    // Énumérations
    public enum SurfaceType
    {
        Floor,
        Table,
        Wall,
        Platform,
        Slope,
        Ground,
        Unknown
    }
    
    public enum SurfaceQuality
    {
        Poor,
        Fair,
        Good,
        Excellent
    }
    
    public enum SurfaceShape
    {
        Square,
        Rectangle,
        Elongated,
        Irregular
    }
    
    public enum LightingConditions
    {
        Poor,
        Fair,
        Good,
        Excellent,
        Unknown
    }
    
    public enum ObjectType
    {
        Furniture,
        Wall,
        Door,
        Window,
        Decoration,
        Unknown
    }
}
```

Cette implémentation avancée de détection de plans et objets pour Brawl Anything fournit un système sophistiqué qui va bien au-delà de la simple détection de surfaces. Il analyse la qualité, la forme, et l'environnement pour créer automatiquement des arènes de combat optimales selon les conditions détectées.


### 3.3 Placement d'Objets Virtuels

Le placement d'objets virtuels dans Brawl Anything est crucial pour positionner les personnages de combat, les effets visuels, et les éléments d'interface dans l'espace AR. Cette section couvre les techniques de placement précis, l'ancrage persistant, et l'optimisation pour différents scénarios de jeu.

#### Système de Placement Intelligent

Le système de placement de Brawl Anything utilise des algorithmes avancés pour déterminer les meilleures positions pour les objets virtuels, en tenant compte de la géométrie de l'environnement, des contraintes de gameplay, et de l'expérience utilisateur.

```csharp
// Système de placement d'objets virtuels pour Brawl Anything
using UnityEngine;
using UnityEngine.XR.ARFoundation;
using UnityEngine.XR.ARSubsystems;
using System.Collections.Generic;
using System.Threading.Tasks;
using BrawlAnything.Core;
using BrawlAnything.AR.Detection;

namespace BrawlAnything.AR.Placement
{
    public class ObjectPlacementManager : MonoBehaviour
    {
        [Header("Configuration Placement")]
        [SerializeField] private LayerMask placementLayerMask = -1;
        [SerializeField] private float minPlacementDistance = 0.3f;
        [SerializeField] private float maxPlacementDistance = 10f;
        [SerializeField] private bool enableCollisionDetection = true;
        [SerializeField] private bool enableSnapToSurface = true;
        [SerializeField] private bool enableAutoRotation = true;
        
        [Header("Validation Placement")]
        [SerializeField] private float objectSpacing = 0.5f;
        [SerializeField] private float surfaceMargin = 0.1f;
        [SerializeField] private bool validatePlacementBounds = true;
        [SerializeField] private bool enablePlacementPreview = true;
        
        // Gestionnaires
        private ARRaycastManager raycastManager;
        private AdvancedDetectionManager detectionManager;
        private Dictionary<string, PlacedObject> placedObjects;
        private Dictionary<string, ARAnchor> objectAnchors;
        private PlacementPreview currentPreview;
        
        // État du placement
        public bool IsPlacementMode { get; private set; }
        public PlacementType CurrentPlacementType { get; private set; }
        public GameObject CurrentObjectPrefab { get; private set; }
        
        // Événements de placement
        public event System.Action<PlacedObject> OnObjectPlaced;
        public event System.Action<PlacedObject> OnObjectRemoved;
        public event System.Action<PlacedObject> OnObjectMoved;
        public event System.Action<Vector3, bool> OnPlacementValidated;
        public event System.Action<string> OnPlacementError;
        
        private static ObjectPlacementManager instance;
        public static ObjectPlacementManager Instance => instance;
        
        void Awake()
        {
            if (instance == null)
            {
                instance = this;
                placedObjects = new Dictionary<string, PlacedObject>();
                objectAnchors = new Dictionary<string, ARAnchor>();
            }
            else
            {
                Destroy(gameObject);
            }
        }
        
        void Start()
        {
            InitializePlacement();
        }
        
        // Initialiser le système de placement
        private void InitializePlacement()
        {
            raycastManager = ARManager.Instance?.GetComponent<ARRaycastManager>();
            detectionManager = AdvancedDetectionManager.Instance;
            
            if (raycastManager == null)
            {
                Debug.LogError("ARRaycastManager non trouvé");
                return;
            }
            
            Debug.Log("Système de placement d'objets initialisé");
        }
        
        // Démarrer le mode placement
        public void StartPlacementMode(GameObject objectPrefab, PlacementType placementType = PlacementType.Manual)
        {
            if (objectPrefab == null)
            {
                OnPlacementError?.Invoke("Prefab d'objet requis");
                return;
            }
            
            IsPlacementMode = true;
            CurrentObjectPrefab = objectPrefab;
            CurrentPlacementType = placementType;
            
            // Créer l'aperçu de placement si activé
            if (enablePlacementPreview)
            {
                CreatePlacementPreview();
            }
            
            Debug.Log($"Mode placement démarré: {placementType}");
        }
        
        // Arrêter le mode placement
        public void StopPlacementMode()
        {
            IsPlacementMode = false;
            CurrentObjectPrefab = null;
            
            // Supprimer l'aperçu
            if (currentPreview != null)
            {
                DestroyPlacementPreview();
            }
            
            Debug.Log("Mode placement arrêté");
        }
        
        // Placer un objet à une position spécifique
        public async Task<PlacedObject> PlaceObjectAsync(Vector3 worldPosition, Quaternion rotation = default, bool useAnchor = true)
        {
            try
            {
                if (CurrentObjectPrefab == null)
                {
                    OnPlacementError?.Invoke("Aucun prefab sélectionné");
                    return null;
                }
                
                // Valider la position de placement
                var validationResult = ValidatePlacementPosition(worldPosition);
                if (!validationResult.IsValid)
                {
                    OnPlacementError?.Invoke(validationResult.ErrorMessage);
                    return null;
                }
                
                // Ajuster la position si nécessaire
                Vector3 adjustedPosition = AdjustPlacementPosition(worldPosition, validationResult.SuggestedSurface);
                
                // Calculer la rotation
                Quaternion finalRotation = CalculatePlacementRotation(adjustedPosition, rotation, validationResult.SuggestedSurface);
                
                // Créer l'objet
                GameObject placedGameObject = Instantiate(CurrentObjectPrefab, adjustedPosition, finalRotation);
                
                // Créer l'ancre AR si demandé
                ARAnchor anchor = null;
                if (useAnchor)
                {
                    anchor = await CreateAnchorAsync(adjustedPosition, finalRotation);
                    if (anchor != null)
                    {
                        placedGameObject.transform.SetParent(anchor.transform);
                    }
                }
                
                // Créer l'objet placé
                var placedObject = new PlacedObject
                {
                    Id = System.Guid.NewGuid().ToString(),
                    GameObject = placedGameObject,
                    Prefab = CurrentObjectPrefab,
                    Position = adjustedPosition,
                    Rotation = finalRotation,
                    Anchor = anchor,
                    PlacementType = CurrentPlacementType,
                    Surface = validationResult.SuggestedSurface,
                    PlacedAt = System.DateTime.UtcNow,
                    IsAnchored = anchor != null
                };
                
                // Ajouter les composants nécessaires
                SetupPlacedObject(placedObject);
                
                // Enregistrer l'objet
                placedObjects[placedObject.Id] = placedObject;
                if (anchor != null)
                {
                    objectAnchors[placedObject.Id] = anchor;
                }
                
                OnObjectPlaced?.Invoke(placedObject);
                
                Debug.Log($"Objet placé: {placedObject.Id} à {adjustedPosition}");
                return placedObject;
            }
            catch (System.Exception ex)
            {
                string errorMessage = $"Erreur placement objet: {ex.Message}";
                Debug.LogError(errorMessage);
                OnPlacementError?.Invoke(errorMessage);
                return null;
            }
        }
        
        // Placer un objet via raycast depuis l'écran
        public async Task<PlacedObject> PlaceObjectFromScreenAsync(Vector2 screenPosition, bool useAnchor = true)
        {
            List<ARRaycastHit> hits = new List<ARRaycastHit>();
            
            if (raycastManager.Raycast(screenPosition, hits, TrackableType.PlaneWithinPolygon))
            {
                var hit = hits[0];
                return await PlaceObjectAsync(hit.pose.position, hit.pose.rotation, useAnchor);
            }
            else
            {
                OnPlacementError?.Invoke("Aucune surface détectée à cette position");
                return null;
            }
        }
        
        // Placer automatiquement un objet sur la meilleure surface
        public async Task<PlacedObject> PlaceObjectAutomaticallyAsync(PlacementCriteria criteria = null)
        {
            try
            {
                // Utiliser les critères par défaut si non spécifiés
                criteria = criteria ?? GetDefaultPlacementCriteria();
                
                // Trouver la meilleure surface
                var bestSurface = FindBestSurfaceForPlacement(criteria);
                if (bestSurface == null)
                {
                    OnPlacementError?.Invoke("Aucune surface appropriée trouvée");
                    return null;
                }
                
                // Calculer la position optimale sur la surface
                Vector3 optimalPosition = CalculateOptimalPosition(bestSurface, criteria);
                
                // Placer l'objet
                return await PlaceObjectAsync(optimalPosition, Quaternion.identity, true);
            }
            catch (System.Exception ex)
            {
                string errorMessage = $"Erreur placement automatique: {ex.Message}";
                Debug.LogError(errorMessage);
                OnPlacementError?.Invoke(errorMessage);
                return null;
            }
        }
        
        // Valider une position de placement
        private PlacementValidationResult ValidatePlacementPosition(Vector3 position)
        {
            var result = new PlacementValidationResult();
            
            // Vérifier la distance
            if (Vector3.Distance(Camera.main.transform.position, position) < minPlacementDistance)
            {
                result.IsValid = false;
                result.ErrorMessage = "Position trop proche de la caméra";
                return result;
            }
            
            if (Vector3.Distance(Camera.main.transform.position, position) > maxPlacementDistance)
            {
                result.IsValid = false;
                result.ErrorMessage = "Position trop éloignée de la caméra";
                return result;
            }
            
            // Trouver la surface la plus proche
            var nearestSurface = FindNearestSurface(position);
            if (nearestSurface == null)
            {
                result.IsValid = false;
                result.ErrorMessage = "Aucune surface détectée";
                return result;
            }
            
            result.SuggestedSurface = nearestSurface;
            
            // Vérifier si la position est sur la surface
            if (!IsPositionOnSurface(position, nearestSurface))
            {
                result.IsValid = false;
                result.ErrorMessage = "Position en dehors de la surface";
                return result;
            }
            
            // Vérifier les collisions avec d'autres objets
            if (enableCollisionDetection && HasCollisionAtPosition(position))
            {
                result.IsValid = false;
                result.ErrorMessage = "Collision avec un autre objet";
                return result;
            }
            
            // Vérifier les limites de la surface
            if (validatePlacementBounds && !IsWithinSurfaceBounds(position, nearestSurface))
            {
                result.IsValid = false;
                result.ErrorMessage = "Position en dehors des limites de la surface";
                return result;
            }
            
            result.IsValid = true;
            return result;
        }
        
        // Ajuster la position de placement
        private Vector3 AdjustPlacementPosition(Vector3 originalPosition, DetectedSurface surface)
        {
            Vector3 adjustedPosition = originalPosition;
            
            if (enableSnapToSurface && surface != null)
            {
                // Projeter la position sur la surface
                adjustedPosition = ProjectPositionOnSurface(originalPosition, surface);
                
                // Ajouter une marge de surface
                adjustedPosition += surface.Normal * surfaceMargin;
            }
            
            return adjustedPosition;
        }
        
        // Calculer la rotation de placement
        private Quaternion CalculatePlacementRotation(Vector3 position, Quaternion userRotation, DetectedSurface surface)
        {
            if (!enableAutoRotation || surface == null)
            {
                return userRotation != Quaternion.identity ? userRotation : Quaternion.identity;
            }
            
            // Aligner avec la normale de la surface
            Vector3 up = surface.Normal;
            Vector3 forward = Vector3.ProjectOnPlane(Camera.main.transform.forward, up).normalized;
            
            if (forward == Vector3.zero)
            {
                forward = Vector3.ProjectOnPlane(Vector3.forward, up).normalized;
            }
            
            return Quaternion.LookRotation(forward, up);
        }
        
        // Créer une ancre AR
        private async Task<ARAnchor> CreateAnchorAsync(Vector3 position, Quaternion rotation)
        {
            try
            {
                // Créer un GameObject temporaire pour l'ancre
                var anchorGameObject = new GameObject("AR Anchor");
                anchorGameObject.transform.position = position;
                anchorGameObject.transform.rotation = rotation;
                
                // Ajouter le composant ARAnchor
                var anchor = anchorGameObject.AddComponent<ARAnchor>();
                
                // Attendre que l'ancre soit trackée
                await WaitForAnchorTracking(anchor);
                
                return anchor;
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur création ancre: {ex.Message}");
                return null;
            }
        }
        
        // Attendre que l'ancre soit trackée
        private async Task WaitForAnchorTracking(ARAnchor anchor)
        {
            int maxWaitTime = 5000; // 5 secondes
            int waitTime = 0;
            
            while (anchor.trackingState != TrackingState.Tracking && waitTime < maxWaitTime)
            {
                await Task.Delay(100);
                waitTime += 100;
            }
            
            if (waitTime >= maxWaitTime)
            {
                Debug.LogWarning("Timeout lors du tracking de l'ancre");
            }
        }
        
        // Configurer un objet placé
        private void SetupPlacedObject(PlacedObject placedObject)
        {
            var gameObject = placedObject.GameObject;
            
            // Ajouter le composant PlacedObjectBehaviour
            var behaviour = gameObject.GetComponent<PlacedObjectBehaviour>();
            if (behaviour == null)
            {
                behaviour = gameObject.AddComponent<PlacedObjectBehaviour>();
            }
            behaviour.Initialize(placedObject);
            
            // Ajouter un collider si nécessaire
            if (enableCollisionDetection && gameObject.GetComponent<Collider>() == null)
            {
                var bounds = CalculateObjectBounds(gameObject);
                var boxCollider = gameObject.AddComponent<BoxCollider>();
                boxCollider.size = bounds.size;
                boxCollider.center = bounds.center;
            }
            
            // Configurer le layer
            gameObject.layer = LayerMask.NameToLayer("PlacedObjects");
        }
        
        // Trouver la surface la plus proche
        private DetectedSurface FindNearestSurface(Vector3 position)
        {
            if (detectionManager == null) return null;
            
            DetectedSurface nearestSurface = null;
            float nearestDistance = float.MaxValue;
            
            var surfaces = detectionManager.GetSurfacesByType(SurfaceType.Floor)
                .Concat(detectionManager.GetSurfacesByType(SurfaceType.Table))
                .Concat(detectionManager.GetSurfacesByType(SurfaceType.Platform));
            
            foreach (var surface in surfaces)
            {
                float distance = Vector3.Distance(position, surface.Position);
                if (distance < nearestDistance)
                {
                    nearestDistance = distance;
                    nearestSurface = surface;
                }
            }
            
            return nearestSurface;
        }
        
        // Vérifier si une position est sur une surface
        private bool IsPositionOnSurface(Vector3 position, DetectedSurface surface)
        {
            // Projeter la position sur le plan de la surface
            Vector3 projectedPosition = ProjectPositionOnSurface(position, surface);
            
            // Vérifier si la position projetée est dans les limites de la surface
            return IsWithinSurfaceBounds(projectedPosition, surface);
        }
        
        // Projeter une position sur une surface
        private Vector3 ProjectPositionOnSurface(Vector3 position, DetectedSurface surface)
        {
            Vector3 surfaceCenter = surface.Position;
            Vector3 surfaceNormal = surface.Normal;
            
            // Calculer la distance du point au plan
            float distance = Vector3.Dot(position - surfaceCenter, surfaceNormal);
            
            // Projeter le point sur le plan
            return position - surfaceNormal * distance;
        }
        
        // Vérifier si une position est dans les limites d'une surface
        private bool IsWithinSurfaceBounds(Vector3 position, DetectedSurface surface)
        {
            // Convertir la position en coordonnées locales de la surface
            Vector3 localPosition = surface.Plane.transform.InverseTransformPoint(position);
            
            // Vérifier les limites
            float halfWidth = surface.Size.x * 0.5f;
            float halfHeight = surface.Size.y * 0.5f;
            
            return Mathf.Abs(localPosition.x) <= halfWidth && Mathf.Abs(localPosition.z) <= halfHeight;
        }
        
        // Vérifier les collisions à une position
        private bool HasCollisionAtPosition(Vector3 position)
        {
            // Vérifier les collisions avec d'autres objets placés
            foreach (var placedObject in placedObjects.Values)
            {
                if (placedObject.GameObject != null)
                {
                    float distance = Vector3.Distance(position, placedObject.Position);
                    if (distance < objectSpacing)
                    {
                        return true;
                    }
                }
            }
            
            // Vérifier les collisions avec la géométrie de l'environnement
            Collider[] colliders = Physics.OverlapSphere(position, objectSpacing * 0.5f, placementLayerMask);
            return colliders.Length > 0;
        }
        
        // Trouver la meilleure surface pour le placement
        private DetectedSurface FindBestSurfaceForPlacement(PlacementCriteria criteria)
        {
            if (detectionManager == null) return null;
            
            var availableArenas = detectionManager.GetAvailableArenas();
            
            return availableArenas
                .Where(arena => MeetsCriteria(arena.Surface, criteria))
                .OrderByDescending(arena => CalculateSurfaceScore(arena.Surface, criteria))
                .FirstOrDefault()?.Surface;
        }
        
        // Vérifier si une surface répond aux critères
        private bool MeetsCriteria(DetectedSurface surface, PlacementCriteria criteria)
        {
            // Vérifier la taille minimale
            if (surface.Area < criteria.MinSurfaceArea)
                return false;
            
            // Vérifier le type de surface
            if (criteria.AllowedSurfaceTypes != null && !criteria.AllowedSurfaceTypes.Contains(surface.Type))
                return false;
            
            // Vérifier la qualité
            if (surface.Quality < criteria.MinQuality)
                return false;
            
            return true;
        }
        
        // Calculer le score d'une surface
        private float CalculateSurfaceScore(DetectedSurface surface, PlacementCriteria criteria)
        {
            float score = 0f;
            
            // Score basé sur la qualité
            score += (int)surface.Quality * 0.4f;
            
            // Score basé sur la taille (préférer les tailles moyennes)
            float sizeScore = 1f - Mathf.Abs(surface.Area - criteria.PreferredSurfaceArea) / criteria.PreferredSurfaceArea;
            score += sizeScore * 0.3f;
            
            // Score basé sur la distance à la caméra
            float distance = Vector3.Distance(Camera.main.transform.position, surface.Position);
            float distanceScore = 1f - Mathf.Clamp01(distance / maxPlacementDistance);
            score += distanceScore * 0.3f;
            
            return score;
        }
        
        // Calculer la position optimale sur une surface
        private Vector3 CalculateOptimalPosition(DetectedSurface surface, PlacementCriteria criteria)
        {
            Vector3 surfaceCenter = surface.Position;
            
            // Si pas de préférence spécifique, utiliser le centre
            if (criteria.PreferredPosition == Vector3.zero)
            {
                return surfaceCenter;
            }
            
            // Projeter la position préférée sur la surface
            Vector3 projectedPosition = ProjectPositionOnSurface(criteria.PreferredPosition, surface);
            
            // Vérifier si la position est dans les limites
            if (IsWithinSurfaceBounds(projectedPosition, surface))
            {
                return projectedPosition;
            }
            
            // Sinon, utiliser le centre
            return surfaceCenter;
        }
        
        // Obtenir les critères de placement par défaut
        private PlacementCriteria GetDefaultPlacementCriteria()
        {
            return new PlacementCriteria
            {
                MinSurfaceArea = 1f,
                PreferredSurfaceArea = 4f,
                MinQuality = SurfaceQuality.Fair,
                AllowedSurfaceTypes = new List<SurfaceType> { SurfaceType.Floor, SurfaceType.Table, SurfaceType.Platform },
                PreferredPosition = Vector3.zero
            };
        }
        
        // Calculer les limites d'un objet
        private Bounds CalculateObjectBounds(GameObject obj)
        {
            var renderers = obj.GetComponentsInChildren<Renderer>();
            if (renderers.Length == 0)
            {
                return new Bounds(obj.transform.position, Vector3.one);
            }
            
            Bounds bounds = renderers[0].bounds;
            foreach (var renderer in renderers)
            {
                bounds.Encapsulate(renderer.bounds);
            }
            
            return bounds;
        }
        
        // Créer l'aperçu de placement
        private void CreatePlacementPreview()
        {
            if (CurrentObjectPrefab == null) return;
            
            var previewObject = Instantiate(CurrentObjectPrefab);
            
            // Rendre l'aperçu semi-transparent
            var renderers = previewObject.GetComponentsInChildren<Renderer>();
            foreach (var renderer in renderers)
            {
                foreach (var material in renderer.materials)
                {
                    material.color = new Color(material.color.r, material.color.g, material.color.b, 0.5f);
                }
            }
            
            // Supprimer les colliders
            var colliders = previewObject.GetComponentsInChildren<Collider>();
            foreach (var collider in colliders)
            {
                Destroy(collider);
            }
            
            currentPreview = new PlacementPreview
            {
                GameObject = previewObject,
                IsVisible = false
            };
            
            previewObject.SetActive(false);
        }
        
        // Supprimer l'aperçu de placement
        private void DestroyPlacementPreview()
        {
            if (currentPreview?.GameObject != null)
            {
                Destroy(currentPreview.GameObject);
            }
            currentPreview = null;
        }
        
        // Supprimer un objet placé
        public bool RemoveObject(string objectId)
        {
            if (placedObjects.TryGetValue(objectId, out PlacedObject placedObject))
            {
                // Supprimer l'objet
                if (placedObject.GameObject != null)
                {
                    Destroy(placedObject.GameObject);
                }
                
                // Supprimer l'ancre
                if (objectAnchors.TryGetValue(objectId, out ARAnchor anchor))
                {
                    if (anchor != null)
                    {
                        Destroy(anchor.gameObject);
                    }
                    objectAnchors.Remove(objectId);
                }
                
                placedObjects.Remove(objectId);
                OnObjectRemoved?.Invoke(placedObject);
                
                Debug.Log($"Objet supprimé: {objectId}");
                return true;
            }
            
            return false;
        }
        
        // Obtenir tous les objets placés
        public List<PlacedObject> GetAllPlacedObjects()
        {
            return new List<PlacedObject>(placedObjects.Values);
        }
        
        // Obtenir un objet placé par ID
        public PlacedObject GetPlacedObject(string objectId)
        {
            placedObjects.TryGetValue(objectId, out PlacedObject placedObject);
            return placedObject;
        }
        
        void Update()
        {
            // Mettre à jour l'aperçu de placement
            if (IsPlacementMode && enablePlacementPreview && currentPreview != null)
            {
                UpdatePlacementPreview();
            }
        }
        
        // Mettre à jour l'aperçu de placement
        private void UpdatePlacementPreview()
        {
            // Utiliser le centre de l'écran pour l'aperçu
            Vector2 screenCenter = new Vector2(Screen.width * 0.5f, Screen.height * 0.5f);
            
            List<ARRaycastHit> hits = new List<ARRaycastHit>();
            if (raycastManager.Raycast(screenCenter, hits, TrackableType.PlaneWithinPolygon))
            {
                var hit = hits[0];
                var validationResult = ValidatePlacementPosition(hit.pose.position);
                
                // Positionner l'aperçu
                currentPreview.GameObject.transform.position = hit.pose.position;
                currentPreview.GameObject.transform.rotation = hit.pose.rotation;
                
                // Afficher/masquer l'aperçu selon la validation
                if (validationResult.IsValid && !currentPreview.IsVisible)
                {
                    currentPreview.GameObject.SetActive(true);
                    currentPreview.IsVisible = true;
                }
                else if (!validationResult.IsValid && currentPreview.IsVisible)
                {
                    currentPreview.GameObject.SetActive(false);
                    currentPreview.IsVisible = false;
                }
                
                OnPlacementValidated?.Invoke(hit.pose.position, validationResult.IsValid);
            }
            else if (currentPreview.IsVisible)
            {
                currentPreview.GameObject.SetActive(false);
                currentPreview.IsVisible = false;
            }
        }
        
        void OnDestroy()
        {
            // Nettoyer les objets placés
            foreach (var placedObject in placedObjects.Values)
            {
                if (placedObject.GameObject != null)
                {
                    Destroy(placedObject.GameObject);
                }
            }
            
            // Nettoyer les ancres
            foreach (var anchor in objectAnchors.Values)
            {
                if (anchor != null)
                {
                    Destroy(anchor.gameObject);
                }
            }
            
            // Nettoyer l'aperçu
            if (currentPreview?.GameObject != null)
            {
                Destroy(currentPreview.GameObject);
            }
        }
    }
    
    // Classes de données pour le placement
    public class PlacedObject
    {
        public string Id;
        public GameObject GameObject;
        public GameObject Prefab;
        public Vector3 Position;
        public Quaternion Rotation;
        public ARAnchor Anchor;
        public PlacementType PlacementType;
        public DetectedSurface Surface;
        public System.DateTime PlacedAt;
        public bool IsAnchored;
    }
    
    public class PlacementCriteria
    {
        public float MinSurfaceArea = 1f;
        public float PreferredSurfaceArea = 4f;
        public SurfaceQuality MinQuality = SurfaceQuality.Fair;
        public List<SurfaceType> AllowedSurfaceTypes;
        public Vector3 PreferredPosition = Vector3.zero;
    }
    
    public class PlacementValidationResult
    {
        public bool IsValid;
        public string ErrorMessage;
        public DetectedSurface SuggestedSurface;
    }
    
    public class PlacementPreview
    {
        public GameObject GameObject;
        public bool IsVisible;
    }
    
    public enum PlacementType
    {
        Manual,
        Automatic,
        Assisted,
        Snap
    }
    
    // Composant pour les objets placés
    public class PlacedObjectBehaviour : MonoBehaviour
    {
        private PlacedObject placedObjectData;
        
        public void Initialize(PlacedObject data)
        {
            placedObjectData = data;
        }
        
        public PlacedObject GetPlacedObjectData()
        {
            return placedObjectData;
        }
        
        void Update()
        {
            // Mettre à jour la position si l'objet a bougé
            if (placedObjectData != null && transform.position != placedObjectData.Position)
            {
                placedObjectData.Position = transform.position;
                placedObjectData.Rotation = transform.rotation;
                
                ObjectPlacementManager.Instance?.OnObjectMoved?.Invoke(placedObjectData);
            }
        }
    }
}
```

Cette implémentation complète du système de placement d'objets virtuels pour Brawl Anything fournit des fonctionnalités avancées de placement intelligent, de validation, et d'ancrage persistant. Le système s'adapte automatiquement aux conditions de l'environnement AR et garantit une expérience utilisateur fluide pour positionner les personnages de combat dans l'espace réel.


### 3.4 Interaction Tactile en AR

L'interaction tactile en réalité augmentée est cruciale pour Brawl Anything, permettant aux joueurs de contrôler leurs personnages, déclencher des attaques, et naviguer dans l'interface de jeu de manière intuitive. Cette section couvre l'implémentation d'interactions tactiles avancées adaptées à l'environnement AR.

```csharp
// Système d'interaction tactile AR pour Brawl Anything
using UnityEngine;
using UnityEngine.XR.ARFoundation;
using UnityEngine.XR.ARSubsystems;
using System.Collections.Generic;
using BrawlAnything.Core;
using BrawlAnything.AR.Placement;

namespace BrawlAnything.AR.Interaction
{
    public class ARTouchInteractionManager : MonoBehaviour
    {
        [Header("Configuration Interaction")]
        [SerializeField] private float tapThreshold = 0.1f;
        [SerializeField] private float holdThreshold = 0.5f;
        [SerializeField] private float dragThreshold = 10f;
        [SerializeField] private float pinchThreshold = 50f;
        [SerializeField] private bool enableMultiTouch = true;
        [SerializeField] private bool enableGestures = true;
        
        [Header("Feedback Visuel")]
        [SerializeField] private GameObject touchIndicatorPrefab;
        [SerializeField] private GameObject selectionIndicatorPrefab;
        [SerializeField] private LayerMask interactableLayerMask = -1;
        
        // État des interactions
        private Dictionary<int, TouchData> activeTouches;
        private List<GameObject> selectedObjects;
        private ARRaycastManager raycastManager;
        private ObjectPlacementManager placementManager;
        
        // Événements d'interaction
        public event System.Action<Vector2, ARRaycastHit> OnARTap;
        public event System.Action<Vector2, float> OnARHold;
        public event System.Action<Vector2, Vector2> OnARDrag;
        public event System.Action<float, Vector2> OnARPinch;
        public event System.Action<GameObject> OnObjectSelected;
        public event System.Action<GameObject> OnObjectDeselected;
        public event System.Action<GestureData> OnGestureDetected;
        
        private static ARTouchInteractionManager instance;
        public static ARTouchInteractionManager Instance => instance;
        
        void Awake()
        {
            if (instance == null)
            {
                instance = this;
                activeTouches = new Dictionary<int, TouchData>();
                selectedObjects = new List<GameObject>();
            }
            else
            {
                Destroy(gameObject);
            }
        }
        
        void Start()
        {
            raycastManager = ARManager.Instance?.GetComponent<ARRaycastManager>();
            placementManager = ObjectPlacementManager.Instance;
        }
        
        void Update()
        {
            ProcessTouchInput();
            UpdateTouchIndicators();
        }
        
        // Traiter les entrées tactiles
        private void ProcessTouchInput()
        {
            // Traiter chaque touche active
            for (int i = 0; i < Input.touchCount; i++)
            {
                Touch touch = Input.GetTouch(i);
                ProcessTouch(touch);
            }
            
            // Nettoyer les touches terminées
            CleanupFinishedTouches();
            
            // Détecter les gestes multi-touch
            if (enableGestures && Input.touchCount >= 2)
            {
                ProcessMultiTouchGestures();
            }
        }
        
        // Traiter une touche individuelle
        private void ProcessTouch(Touch touch)
        {
            switch (touch.phase)
            {
                case TouchPhase.Began:
                    HandleTouchBegan(touch);
                    break;
                    
                case TouchPhase.Moved:
                    HandleTouchMoved(touch);
                    break;
                    
                case TouchPhase.Stationary:
                    HandleTouchStationary(touch);
                    break;
                    
                case TouchPhase.Ended:
                    HandleTouchEnded(touch);
                    break;
                    
                case TouchPhase.Canceled:
                    HandleTouchCanceled(touch);
                    break;
            }
        }
        
        // Gérer le début d'une touche
        private void HandleTouchBegan(Touch touch)
        {
            var touchData = new TouchData
            {
                Id = touch.fingerId,
                StartPosition = touch.position,
                CurrentPosition = touch.position,
                StartTime = Time.time,
                Phase = TouchPhase.Began,
                HasMoved = false
            };
            
            activeTouches[touch.fingerId] = touchData;
            
            // Créer un indicateur visuel
            CreateTouchIndicator(touch.position);
            
            // Effectuer un raycast AR
            PerformARRaycast(touch.position, touchData);
        }
        
        // Gérer le mouvement d'une touche
        private void HandleTouchMoved(Touch touch)
        {
            if (activeTouches.TryGetValue(touch.fingerId, out TouchData touchData))
            {
                touchData.CurrentPosition = touch.position;
                touchData.Phase = TouchPhase.Moved;
                
                // Calculer la distance de déplacement
                float dragDistance = Vector2.Distance(touchData.StartPosition, touch.position);
                
                if (dragDistance > dragThreshold && !touchData.HasMoved)
                {
                    touchData.HasMoved = true;
                    HandleDragStart(touchData);
                }
                
                if (touchData.HasMoved)
                {
                    HandleDragUpdate(touchData);
                }
            }
        }
        
        // Gérer une touche stationnaire
        private void HandleTouchStationary(Touch touch)
        {
            if (activeTouches.TryGetValue(touch.fingerId, out TouchData touchData))
            {
                touchData.Phase = TouchPhase.Stationary;
                
                // Vérifier si c'est un hold
                float holdDuration = Time.time - touchData.StartTime;
                if (holdDuration > holdThreshold && !touchData.IsHold)
                {
                    touchData.IsHold = true;
                    HandleHold(touchData);
                }
            }
        }
        
        // Gérer la fin d'une touche
        private void HandleTouchEnded(Touch touch)
        {
            if (activeTouches.TryGetValue(touch.fingerId, out TouchData touchData))
            {
                touchData.CurrentPosition = touch.position;
                touchData.Phase = TouchPhase.Ended;
                touchData.EndTime = Time.time;
                
                // Déterminer le type d'interaction
                float duration = touchData.EndTime - touchData.StartTime;
                float distance = Vector2.Distance(touchData.StartPosition, touch.position);
                
                if (!touchData.HasMoved && duration < tapThreshold)
                {
                    HandleTap(touchData);
                }
                else if (touchData.HasMoved)
                {
                    HandleDragEnd(touchData);
                }
                
                // Supprimer l'indicateur visuel
                RemoveTouchIndicator(touch.fingerId);
            }
        }
        
        // Gérer l'annulation d'une touche
        private void HandleTouchCanceled(Touch touch)
        {
            if (activeTouches.ContainsKey(touch.fingerId))
            {
                activeTouches.Remove(touch.fingerId);
                RemoveTouchIndicator(touch.fingerId);
            }
        }
        
        // Effectuer un raycast AR
        private void PerformARRaycast(Vector2 screenPosition, TouchData touchData)
        {
            if (raycastManager == null) return;
            
            List<ARRaycastHit> hits = new List<ARRaycastHit>();
            
            if (raycastManager.Raycast(screenPosition, hits, TrackableType.PlaneWithinPolygon))
            {
                var hit = hits[0];
                touchData.ARHit = hit;
                touchData.HasARHit = true;
                
                // Vérifier s'il y a un objet interactable
                CheckForInteractableObject(screenPosition, touchData);
            }
        }
        
        // Vérifier les objets interactables
        private void CheckForInteractableObject(Vector2 screenPosition, TouchData touchData)
        {
            Ray ray = Camera.main.ScreenPointToRay(screenPosition);
            
            if (Physics.Raycast(ray, out RaycastHit hit, Mathf.Infinity, interactableLayerMask))
            {
                touchData.HitObject = hit.collider.gameObject;
                touchData.HasObjectHit = true;
            }
        }
        
        // Gérer un tap
        private void HandleTap(TouchData touchData)
        {
            if (touchData.HasARHit)
            {
                OnARTap?.Invoke(touchData.StartPosition, touchData.ARHit.Value);
                
                // Si on est en mode placement, placer un objet
                if (placementManager?.IsPlacementMode == true)
                {
                    _ = placementManager.PlaceObjectFromScreenAsync(touchData.StartPosition);
                }
                
                // Si on a touché un objet, le sélectionner
                if (touchData.HasObjectHit)
                {
                    SelectObject(touchData.HitObject);
                }
            }
        }
        
        // Gérer un hold
        private void HandleHold(TouchData touchData)
        {
            float holdDuration = Time.time - touchData.StartTime;
            OnARHold?.Invoke(touchData.StartPosition, holdDuration);
            
            // Afficher un menu contextuel si on tient un objet
            if (touchData.HasObjectHit)
            {
                ShowContextMenu(touchData.HitObject, touchData.StartPosition);
            }
        }
        
        // Gérer le début d'un drag
        private void HandleDragStart(TouchData touchData)
        {
            if (touchData.HasObjectHit)
            {
                // Commencer à déplacer l'objet
                StartObjectDrag(touchData.HitObject);
            }
        }
        
        // Gérer la mise à jour d'un drag
        private void HandleDragUpdate(TouchData touchData)
        {
            Vector2 dragDelta = touchData.CurrentPosition - touchData.StartPosition;
            OnARDrag?.Invoke(touchData.StartPosition, dragDelta);
            
            if (touchData.HasObjectHit)
            {
                UpdateObjectDrag(touchData.HitObject, touchData.CurrentPosition);
            }
        }
        
        // Gérer la fin d'un drag
        private void HandleDragEnd(TouchData touchData)
        {
            if (touchData.HasObjectHit)
            {
                EndObjectDrag(touchData.HitObject);
            }
        }
        
        // Traiter les gestes multi-touch
        private void ProcessMultiTouchGestures()
        {
            if (Input.touchCount == 2)
            {
                Touch touch1 = Input.GetTouch(0);
                Touch touch2 = Input.GetTouch(1);
                
                // Détecter le pinch
                DetectPinchGesture(touch1, touch2);
                
                // Détecter la rotation
                DetectRotationGesture(touch1, touch2);
            }
        }
        
        // Détecter le geste de pinch
        private void DetectPinchGesture(Touch touch1, Touch touch2)
        {
            float currentDistance = Vector2.Distance(touch1.position, touch2.position);
            
            if (touch1.phase == TouchPhase.Moved || touch2.phase == TouchPhase.Moved)
            {
                float previousDistance = Vector2.Distance(
                    touch1.position - touch1.deltaPosition,
                    touch2.position - touch2.deltaPosition
                );
                
                float deltaDistance = currentDistance - previousDistance;
                
                if (Mathf.Abs(deltaDistance) > pinchThreshold)
                {
                    Vector2 centerPoint = (touch1.position + touch2.position) * 0.5f;
                    OnARPinch?.Invoke(deltaDistance, centerPoint);
                    
                    // Appliquer le zoom/scale
                    ApplyPinchScale(deltaDistance, centerPoint);
                }
            }
        }
        
        // Détecter le geste de rotation
        private void DetectRotationGesture(Touch touch1, Touch touch2)
        {
            Vector2 currentVector = touch2.position - touch1.position;
            Vector2 previousVector = (touch2.position - touch2.deltaPosition) - (touch1.position - touch1.deltaPosition);
            
            float currentAngle = Mathf.Atan2(currentVector.y, currentVector.x) * Mathf.Rad2Deg;
            float previousAngle = Mathf.Atan2(previousVector.y, previousVector.x) * Mathf.Rad2Deg;
            
            float deltaAngle = Mathf.DeltaAngle(previousAngle, currentAngle);
            
            if (Mathf.Abs(deltaAngle) > 1f) // Seuil de rotation
            {
                var gestureData = new GestureData
                {
                    Type = GestureType.Rotation,
                    DeltaAngle = deltaAngle,
                    CenterPoint = (touch1.position + touch2.position) * 0.5f
                };
                
                OnGestureDetected?.Invoke(gestureData);
                ApplyRotationGesture(gestureData);
            }
        }
        
        // Sélectionner un objet
        private void SelectObject(GameObject obj)
        {
            if (!selectedObjects.Contains(obj))
            {
                selectedObjects.Add(obj);
                OnObjectSelected?.Invoke(obj);
                
                // Ajouter un indicateur de sélection
                AddSelectionIndicator(obj);
                
                Debug.Log($"Objet sélectionné: {obj.name}");
            }
        }
        
        // Désélectionner un objet
        private void DeselectObject(GameObject obj)
        {
            if (selectedObjects.Contains(obj))
            {
                selectedObjects.Remove(obj);
                OnObjectDeselected?.Invoke(obj);
                
                // Supprimer l'indicateur de sélection
                RemoveSelectionIndicator(obj);
                
                Debug.Log($"Objet désélectionné: {obj.name}");
            }
        }
        
        // Commencer le déplacement d'un objet
        private void StartObjectDrag(GameObject obj)
        {
            var dragComponent = obj.GetComponent<ARDraggable>();
            if (dragComponent == null)
            {
                dragComponent = obj.AddComponent<ARDraggable>();
            }
            
            dragComponent.StartDrag();
        }
        
        // Mettre à jour le déplacement d'un objet
        private void UpdateObjectDrag(GameObject obj, Vector2 screenPosition)
        {
            var dragComponent = obj.GetComponent<ARDraggable>();
            if (dragComponent != null)
            {
                dragComponent.UpdateDrag(screenPosition);
            }
        }
        
        // Terminer le déplacement d'un objet
        private void EndObjectDrag(GameObject obj)
        {
            var dragComponent = obj.GetComponent<ARDraggable>();
            if (dragComponent != null)
            {
                dragComponent.EndDrag();
            }
        }
        
        // Appliquer le scale du pinch
        private void ApplyPinchScale(float deltaDistance, Vector2 centerPoint)
        {
            // Appliquer le scale aux objets sélectionnés
            foreach (var obj in selectedObjects)
            {
                float scaleMultiplier = 1f + (deltaDistance * 0.01f);
                obj.transform.localScale *= scaleMultiplier;
            }
        }
        
        // Appliquer la rotation
        private void ApplyRotationGesture(GestureData gestureData)
        {
            foreach (var obj in selectedObjects)
            {
                obj.transform.Rotate(0, gestureData.DeltaAngle, 0);
            }
        }
        
        // Afficher un menu contextuel
        private void ShowContextMenu(GameObject obj, Vector2 screenPosition)
        {
            // Implémenter l'affichage du menu contextuel
            Debug.Log($"Menu contextuel pour: {obj.name}");
        }
        
        // Créer un indicateur de touche
        private void CreateTouchIndicator(Vector2 screenPosition)
        {
            if (touchIndicatorPrefab != null)
            {
                Vector3 worldPosition = Camera.main.ScreenToWorldPoint(new Vector3(screenPosition.x, screenPosition.y, 1f));
                Instantiate(touchIndicatorPrefab, worldPosition, Quaternion.identity);
            }
        }
        
        // Supprimer un indicateur de touche
        private void RemoveTouchIndicator(int touchId)
        {
            // Logique pour supprimer l'indicateur spécifique
        }
        
        // Ajouter un indicateur de sélection
        private void AddSelectionIndicator(GameObject obj)
        {
            if (selectionIndicatorPrefab != null)
            {
                var indicator = Instantiate(selectionIndicatorPrefab, obj.transform);
                indicator.name = "SelectionIndicator";
            }
        }
        
        // Supprimer un indicateur de sélection
        private void RemoveSelectionIndicator(GameObject obj)
        {
            var indicator = obj.transform.Find("SelectionIndicator");
            if (indicator != null)
            {
                Destroy(indicator.gameObject);
            }
        }
        
        // Mettre à jour les indicateurs visuels
        private void UpdateTouchIndicators()
        {
            // Logique pour mettre à jour les indicateurs visuels
        }
        
        // Nettoyer les touches terminées
        private void CleanupFinishedTouches()
        {
            var touchesToRemove = new List<int>();
            
            foreach (var kvp in activeTouches)
            {
                if (kvp.Value.Phase == TouchPhase.Ended || kvp.Value.Phase == TouchPhase.Canceled)
                {
                    touchesToRemove.Add(kvp.Key);
                }
            }
            
            foreach (var touchId in touchesToRemove)
            {
                activeTouches.Remove(touchId);
            }
        }
        
        // Obtenir les objets sélectionnés
        public List<GameObject> GetSelectedObjects()
        {
            return new List<GameObject>(selectedObjects);
        }
        
        // Désélectionner tous les objets
        public void DeselectAllObjects()
        {
            var objectsToDeselect = new List<GameObject>(selectedObjects);
            foreach (var obj in objectsToDeselect)
            {
                DeselectObject(obj);
            }
        }
    }
    
    // Composant pour les objets déplaçables en AR
    public class ARDraggable : MonoBehaviour
    {
        private bool isDragging = false;
        private ARRaycastManager raycastManager;
        private Vector3 dragOffset;
        
        void Start()
        {
            raycastManager = ARManager.Instance?.GetComponent<ARRaycastManager>();
        }
        
        public void StartDrag()
        {
            isDragging = true;
            dragOffset = transform.position - Camera.main.transform.position;
        }
        
        public void UpdateDrag(Vector2 screenPosition)
        {
            if (!isDragging || raycastManager == null) return;
            
            List<ARRaycastHit> hits = new List<ARRaycastHit>();
            
            if (raycastManager.Raycast(screenPosition, hits, TrackableType.PlaneWithinPolygon))
            {
                var hit = hits[0];
                transform.position = hit.pose.position;
            }
        }
        
        public void EndDrag()
        {
            isDragging = false;
        }
    }
    
    // Classes de données pour les interactions
    public class TouchData
    {
        public int Id;
        public Vector2 StartPosition;
        public Vector2 CurrentPosition;
        public float StartTime;
        public float EndTime;
        public TouchPhase Phase;
        public bool HasMoved;
        public bool IsHold;
        public bool HasARHit;
        public ARRaycastHit? ARHit;
        public bool HasObjectHit;
        public GameObject HitObject;
    }
    
    public class GestureData
    {
        public GestureType Type;
        public float DeltaAngle;
        public float Scale;
        public Vector2 CenterPoint;
        public Vector2 Direction;
    }
    
    public enum GestureType
    {
        Tap,
        Hold,
        Drag,
        Pinch,
        Rotation,
        Swipe
    }
}
```

### 3.5 Optimisation AR pour Mobile

L'optimisation des performances AR sur mobile est cruciale pour maintenir une expérience fluide dans Brawl Anything. Cette section couvre les techniques d'optimisation spécifiques aux appareils mobiles.

```csharp
// Gestionnaire d'optimisation AR pour mobile
using UnityEngine;
using UnityEngine.XR.ARFoundation;
using UnityEngine.Rendering;
using System.Collections;
using BrawlAnything.Core;

namespace BrawlAnything.AR.Optimization
{
    public class ARMobileOptimizer : MonoBehaviour
    {
        [Header("Configuration Performance")]
        [SerializeField] private int targetFrameRate = 30;
        [SerializeField] private bool enableAdaptiveQuality = true;
        [SerializeField] private bool enableOcclusion = false;
        [SerializeField] private bool enableLightEstimation = true;
        [SerializeField] private float qualityCheckInterval = 1f;
        
        [Header("Optimisations Rendering")]
        [SerializeField] private bool enableFrustumCulling = true;
        [SerializeField] private bool enableOcclusionCulling = true;
        [SerializeField] private int maxVisibleObjects = 50;
        [SerializeField] private float lodBias = 1f;
        
        // Métriques de performance
        public float CurrentFPS { get; private set; }
        public float AverageFrameTime { get; private set; }
        public PerformanceLevel CurrentPerformanceLevel { get; private set; }
        
        private ARSession arSession;
        private ARPlaneManager planeManager;
        private float lastQualityCheck;
        private Queue<float> frameTimeHistory;
        
        void Start()
        {
            InitializeOptimizer();
            StartCoroutine(MonitorPerformance());
        }
        
        private void InitializeOptimizer()
        {
            arSession = FindObjectOfType<ARSession>();
            planeManager = FindObjectOfType<ARPlaneManager>();
            frameTimeHistory = new Queue<float>();
            
            // Configurer les paramètres de base
            Application.targetFrameRate = targetFrameRate;
            QualitySettings.vSyncCount = 0;
            
            // Optimisations initiales
            ApplyInitialOptimizations();
        }
        
        private void ApplyInitialOptimizations()
        {
            // Optimisations de rendu
            QualitySettings.lodBias = lodBias;
            QualitySettings.maximumLODLevel = 2;
            
            // Optimisations de physique
            Physics.defaultSolverIterations = 4;
            Physics.defaultSolverVelocityIterations = 1;
            
            // Optimisations AR
            if (planeManager != null)
            {
                planeManager.requestedDetectionMode = PlaneDetectionMode.Horizontal;
            }
        }
        
        private IEnumerator MonitorPerformance()
        {
            while (true)
            {
                yield return new WaitForSeconds(qualityCheckInterval);
                
                UpdatePerformanceMetrics();
                
                if (enableAdaptiveQuality)
                {
                    AdjustQualitySettings();
                }
            }
        }
        
        private void UpdatePerformanceMetrics()
        {
            CurrentFPS = 1f / Time.deltaTime;
            
            frameTimeHistory.Enqueue(Time.deltaTime);
            if (frameTimeHistory.Count > 30)
            {
                frameTimeHistory.Dequeue();
            }
            
            float totalFrameTime = 0f;
            foreach (float frameTime in frameTimeHistory)
            {
                totalFrameTime += frameTime;
            }
            AverageFrameTime = totalFrameTime / frameTimeHistory.Count;
        }
        
        private void AdjustQualitySettings()
        {
            PerformanceLevel newLevel = DeterminePerformanceLevel();
            
            if (newLevel != CurrentPerformanceLevel)
            {
                CurrentPerformanceLevel = newLevel;
                ApplyPerformanceLevel(newLevel);
            }
        }
        
        private PerformanceLevel DeterminePerformanceLevel()
        {
            if (CurrentFPS >= targetFrameRate * 0.9f)
                return PerformanceLevel.High;
            else if (CurrentFPS >= targetFrameRate * 0.7f)
                return PerformanceLevel.Medium;
            else
                return PerformanceLevel.Low;
        }
        
        private void ApplyPerformanceLevel(PerformanceLevel level)
        {
            switch (level)
            {
                case PerformanceLevel.High:
                    ApplyHighQualitySettings();
                    break;
                case PerformanceLevel.Medium:
                    ApplyMediumQualitySettings();
                    break;
                case PerformanceLevel.Low:
                    ApplyLowQualitySettings();
                    break;
            }
        }
        
        private void ApplyHighQualitySettings()
        {
            QualitySettings.shadowDistance = 50f;
            QualitySettings.shadows = ShadowQuality.HardOnly;
            enableLightEstimation = true;
        }
        
        private void ApplyMediumQualitySettings()
        {
            QualitySettings.shadowDistance = 25f;
            QualitySettings.shadows = ShadowQuality.HardOnly;
            enableLightEstimation = true;
        }
        
        private void ApplyLowQualitySettings()
        {
            QualitySettings.shadowDistance = 10f;
            QualitySettings.shadows = ShadowQuality.Disable;
            enableLightEstimation = false;
        }
    }
    
    public enum PerformanceLevel
    {
        Low,
        Medium,
        High
    }
}
```

### 3.6 Intégration avec le Système de Combat

L'intégration du système AR avec les mécaniques de combat de Brawl Anything crée une expérience immersive unique où les combats se déroulent dans l'environnement réel du joueur.

```csharp
// Intégration AR-Combat pour Brawl Anything
using UnityEngine;
using BrawlAnything.Combat;
using BrawlAnything.AR.Detection;
using BrawlAnything.AR.Placement;

namespace BrawlAnything.AR.Combat
{
    public class ARCombatIntegration : MonoBehaviour
    {
        [Header("Configuration Combat AR")]
        [SerializeField] private float arenaScale = 1f;
        [SerializeField] private bool enableRealWorldPhysics = true;
        [SerializeField] private bool enableEnvironmentInteraction = true;
        
        private AdvancedDetectionManager detectionManager;
        private ObjectPlacementManager placementManager;
        private CombatManager combatManager;
        
        void Start()
        {
            detectionManager = AdvancedDetectionManager.Instance;
            placementManager = ObjectPlacementManager.Instance;
            combatManager = CombatManager.Instance;
            
            SetupCombatIntegration();
        }
        
        private void SetupCombatIntegration()
        {
            if (detectionManager != null)
            {
                detectionManager.OnArenaCreated += OnARArenaCreated;
            }
            
            if (combatManager != null)
            {
                combatManager.OnCombatStarted += OnCombatStarted;
                combatManager.OnCombatEnded += OnCombatEnded;
            }
        }
        
        private void OnARArenaCreated(CombatArena arena)
        {
            // Configurer l'arène pour le combat
            SetupArenaForCombat(arena);
        }
        
        private void SetupArenaForCombat(CombatArena arena)
        {
            // Créer les zones de spawn
            foreach (var spawnPosition in arena.SpawnZones)
            {
                CreateSpawnZone(spawnPosition);
            }
            
            // Configurer les limites de l'arène
            SetupArenaBoundaries(arena.Boundaries);
        }
        
        private void CreateSpawnZone(Vector3 position)
        {
            // Créer un indicateur visuel pour la zone de spawn
            var spawnIndicator = GameObject.CreatePrimitive(PrimitiveType.Cylinder);
            spawnIndicator.transform.position = position;
            spawnIndicator.transform.localScale = new Vector3(0.5f, 0.1f, 0.5f);
            
            var renderer = spawnIndicator.GetComponent<Renderer>();
            renderer.material.color = Color.green;
        }
        
        private void SetupArenaBoundaries(Bounds boundaries)
        {
            // Créer des limites invisibles pour l'arène
            var boundaryObject = new GameObject("Arena Boundaries");
            var boxCollider = boundaryObject.AddComponent<BoxCollider>();
            boxCollider.isTrigger = true;
            boxCollider.size = boundaries.size;
            boundaryObject.transform.position = boundaries.center;
        }
        
        private void OnCombatStarted()
        {
            // Adapter l'interface AR pour le combat
            Debug.Log("Combat AR démarré");
        }
        
        private void OnCombatEnded()
        {
            // Nettoyer les éléments de combat AR
            Debug.Log("Combat AR terminé");
        }
    }
}
```

## Ressources et Références

### Documentation Officielle
1. [AR Foundation Documentation](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@4.2/manual/index.html)
2. [ARCore Developer Guide](https://developers.google.com/ar/develop/unity)
3. [Unity XR Plugin Management](https://docs.unity3d.com/Packages/com.unity.xr.management@4.2/manual/index.html)

### Guides et Tutoriels
- Configuration AR Foundation pour Android
- Optimisation des performances AR mobile
- Détection et tracking d'objets
- Interactions utilisateur en AR

### Bonnes Pratiques
- **Performance** : Maintenir 30 FPS minimum sur mobile
- **UX** : Interfaces intuitives adaptées à l'AR
- **Stabilité** : Gestion robuste du tracking et des erreurs
- **Accessibilité** : Support de différents appareils Android

Cette documentation AR/XR complète fournit tous les éléments nécessaires pour implémenter une expérience de réalité augmentée immersive dans Brawl Anything, de la configuration de base aux optimisations avancées pour mobile.

