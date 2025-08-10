# Intégration Firebase pour Brawl Anything

**Auteur:** Manus AI  
**Date:** 8 janvier 2025  
**Niveau:** Intermédiaire  
**Durée estimée:** 25 minutes (version courte) / 3-4 heures (version complète)  
**Prérequis:** Fondamentaux Unity et C#, compte Google Cloud Platform

## Table des matières

1. [Introduction](#introduction)
2. [Version Courte - Setup Firebase Rapide](#version-courte---setup-firebase-rapide)
3. [Cours Complet](#cours-complet)
   - [3.1 Configuration Firebase pour Unity](#31-configuration-firebase-pour-unity)
   - [3.2 Authentication Firebase](#32-authentication-firebase)
   - [3.3 Firestore pour Données Temps Réel](#33-firestore-pour-données-temps-réel)
   - [3.4 Firebase Storage pour Assets](#34-firebase-storage-pour-assets)
   - [3.5 Remote Config et A/B Testing](#35-remote-config-et-ab-testing)
   - [3.6 Analytics et Crash Reporting](#36-analytics-et-crash-reporting)
4. [Ressources et Références](#ressources-et-références)

## Introduction

Firebase est la plateforme backend-as-a-service (BaaS) de Google qui fournit une suite complète d'outils pour le développement d'applications mobiles et web. Pour Brawl Anything, Firebase joue un rôle central en gérant l'authentification des utilisateurs, le stockage des données de jeu, les assets générés par IA, la configuration à distance, et l'analytics. Cette intégration permet de créer une expérience utilisateur riche sans avoir à développer et maintenir une infrastructure backend complexe.

### Objectifs d'apprentissage

À la fin de ce chapitre, vous serez capable de :
- Configurer Firebase pour un projet Unity Android
- Implémenter l'authentification multi-méthodes (Google, Email, Guest)
- Utiliser Firestore pour stocker et synchroniser les données de jeu
- Gérer les assets dynamiques avec Firebase Storage
- Configurer Remote Config pour les mises à jour en temps réel
- Intégrer Analytics et Crash Reporting pour le monitoring

### Contexte dans Brawl Anything

Firebase s'intègre parfaitement dans l'architecture de Brawl Anything en fournissant les services backend essentiels. L'authentification Firebase permet aux joueurs de sauvegarder leur progression et de jouer sur plusieurs appareils. Firestore stocke les données des personnages générés par IA, les statistiques de combat, et les préférences utilisateur. Firebase Storage héberge les modèles 3D et textures des personnages créés dynamiquement. Remote Config permet d'ajuster l'équilibrage du jeu et d'activer de nouvelles fonctionnalités sans mise à jour de l'application.

## Version Courte - Setup Firebase Rapide

### Résumé Exécutif

Firebase pour Unity nécessite la création d'un projet Firebase, le téléchargement du fichier de configuration, l'installation du SDK Unity, et l'initialisation des services requis. Pour Brawl Anything, les services essentiels sont Authentication, Firestore, Storage, Remote Config, et Analytics.

### Setup Rapide

1. **Création du projet Firebase**
   ```bash
   # Aller sur https://console.firebase.google.com/
   # Créer un nouveau projet "brawl-anything"
   # Ajouter une application Android avec le package name Unity
   ```

2. **Configuration Unity**
   ```csharp
   // Télécharger google-services.json et le placer dans Assets/
   // Importer Firebase SDK via Package Manager ou .unitypackage
   
   using Firebase;
   using Firebase.Auth;
   using Firebase.Firestore;
   
   public class FirebaseManager : MonoBehaviour
   {
       void Start()
       {
           FirebaseApp.CheckAndFixDependenciesAsync().ContinueWith(task =>
           {
               if (task.Result == DependencyStatus.Available)
               {
                   Debug.Log("Firebase initialisé avec succès");
                   InitializeFirebaseServices();
               }
           });
       }
       
       private void InitializeFirebaseServices()
       {
           // Initialiser les services Firebase
           FirebaseAuth.DefaultInstance.StateChanged += OnAuthStateChanged;
           FirebaseFirestore.DefaultInstance.Settings.PersistenceEnabled = true;
       }
   }
   ```

3. **Authentification de base**
   ```csharp
   // Connexion anonyme rapide
   public void SignInAnonymously()
   {
       FirebaseAuth.DefaultInstance.SignInAnonymouslyAsync().ContinueWith(task =>
       {
           if (task.IsCompletedSuccessfully)
           {
               Debug.Log($"Utilisateur connecté: {task.Result.User.UserId}");
           }
       });
   }
   ```

### Navigation vers Version Complète

Pour une implémentation complète :
- [Configuration Firebase](#31-configuration-firebase-pour-unity) pour le setup détaillé
- [Authentication](#32-authentication-firebase) pour tous les modes de connexion
- [Firestore](#33-firestore-pour-données-temps-réel) pour la gestion des données
- [Storage](#34-firebase-storage-pour-assets) pour les assets dynamiques


## Cours Complet

### 3.1 Configuration Firebase pour Unity

La configuration Firebase pour Unity nécessite une approche méthodique qui assure une intégration robuste et sécurisée. Cette configuration implique la création du projet Firebase, la configuration des services, l'installation du SDK Unity, et la mise en place de l'architecture de sécurité appropriée pour Brawl Anything.

#### Création et Configuration du Projet Firebase

La première étape consiste à créer un projet Firebase optimisé pour les besoins spécifiques de Brawl Anything. Cette configuration doit prendre en compte les aspects de performance, de sécurité, et de scalabilité nécessaires pour un jeu multijoueur avec génération de contenu par IA.

```csharp
// Gestionnaire Firebase centralisé pour Brawl Anything
using Firebase;
using Firebase.Extensions;
using UnityEngine;
using System.Threading.Tasks;
using BrawlAnything.Core;

namespace BrawlAnything.Firebase
{
    public class FirebaseManager : MonoBehaviour
    {
        [Header("Configuration Firebase")]
        [SerializeField] private bool enableOfflineMode = true;
        [SerializeField] private bool enableAnalytics = true;
        [SerializeField] private bool enableCrashlytics = true;
        
        // État de Firebase
        public bool IsInitialized { get; private set; }
        public FirebaseApp App { get; private set; }
        
        // Événements pour notifier l'état de Firebase
        public event System.Action OnFirebaseInitialized;
        public event System.Action<string> OnFirebaseError;
        
        private static FirebaseManager instance;
        public static FirebaseManager Instance => instance;
        
        void Awake()
        {
            if (instance == null)
            {
                instance = this;
                DontDestroyOnLoad(gameObject);
                InitializeFirebase();
            }
            else
            {
                Destroy(gameObject);
            }
        }
        
        private async void InitializeFirebase()
        {
            try
            {
                Debug.Log("Initialisation de Firebase...");
                
                // Vérifier et corriger les dépendances Firebase
                var dependencyStatus = await FirebaseApp.CheckAndFixDependenciesAsync();
                
                if (dependencyStatus == DependencyStatus.Available)
                {
                    // Initialiser l'application Firebase
                    App = FirebaseApp.DefaultInstance;
                    
                    // Configurer les paramètres globaux
                    ConfigureFirebaseSettings();
                    
                    // Initialiser les services Firebase
                    await InitializeFirebaseServices();
                    
                    IsInitialized = true;
                    OnFirebaseInitialized?.Invoke();
                    
                    Debug.Log("Firebase initialisé avec succès");
                }
                else
                {
                    string errorMessage = $"Impossible de résoudre les dépendances Firebase: {dependencyStatus}";
                    Debug.LogError(errorMessage);
                    OnFirebaseError?.Invoke(errorMessage);
                }
            }
            catch (System.Exception ex)
            {
                string errorMessage = $"Erreur lors de l'initialisation Firebase: {ex.Message}";
                Debug.LogError(errorMessage);
                OnFirebaseError?.Invoke(errorMessage);
            }
        }
        
        private void ConfigureFirebaseSettings()
        {
            // Configuration des paramètres Firebase pour Brawl Anything
            
            // Activer le mode hors ligne pour Firestore si demandé
            if (enableOfflineMode)
            {
                var firestoreSettings = new Firebase.Firestore.FirestoreSettings
                {
                    PersistenceEnabled = true,
                    CacheSizeBytes = 100 * 1024 * 1024 // 100 MB de cache
                };
                
                Firebase.Firestore.FirebaseFirestore.DefaultInstance.Settings = firestoreSettings;
            }
            
            // Configuration Analytics
            if (enableAnalytics)
            {
                Firebase.Analytics.FirebaseAnalytics.SetAnalyticsCollectionEnabled(true);
                Firebase.Analytics.FirebaseAnalytics.SetUserId(SystemInfo.deviceUniqueIdentifier);
            }
            
            // Configuration Crashlytics
            if (enableCrashlytics)
            {
                Firebase.Crashlytics.Crashlytics.SetCrashlyticsCollectionEnabled(true);
                Firebase.Crashlytics.Crashlytics.SetUserId(SystemInfo.deviceUniqueIdentifier);
            }
        }
        
        private async Task InitializeFirebaseServices()
        {
            // Initialiser les services Firebase dans l'ordre de dépendance
            
            // 1. Authentication (base pour tous les autres services)
            await InitializeAuthentication();
            
            // 2. Firestore (base de données)
            await InitializeFirestore();
            
            // 3. Storage (assets et fichiers)
            await InitializeStorage();
            
            // 4. Remote Config (configuration dynamique)
            await InitializeRemoteConfig();
            
            // 5. Functions (si nécessaire pour l'IA)
            await InitializeFunctions();
            
            Debug.Log("Tous les services Firebase initialisés");
        }
        
        private async Task InitializeAuthentication()
        {
            try
            {
                var auth = Firebase.Auth.FirebaseAuth.DefaultInstance;
                
                // Configurer les fournisseurs d'authentification
                ConfigureAuthProviders();
                
                // Écouter les changements d'état d'authentification
                auth.StateChanged += OnAuthStateChanged;
                auth.IdTokenChanged += OnIdTokenChanged;
                
                Debug.Log("Firebase Authentication initialisé");
                await Task.CompletedTask;
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur initialisation Authentication: {ex.Message}");
                throw;
            }
        }
        
        private void ConfigureAuthProviders()
        {
            // Configuration des fournisseurs d'authentification pour Brawl Anything
            
            // Google Sign-In (principal pour Android)
            // Configuration dans google-services.json
            
            // Email/Password (backup)
            // Activé dans la console Firebase
            
            // Anonymous (pour les invités)
            // Activé dans la console Firebase
        }
        
        private void OnAuthStateChanged(object sender, System.EventArgs eventArgs)
        {
            var auth = Firebase.Auth.FirebaseAuth.DefaultInstance;
            if (auth.CurrentUser != null)
            {
                Debug.Log($"Utilisateur connecté: {auth.CurrentUser.UserId}");
                
                // Notifier les autres systèmes de la connexion
                GameEvents.TriggerUserAuthenticated(auth.CurrentUser);
            }
            else
            {
                Debug.Log("Utilisateur déconnecté");
                GameEvents.TriggerUserSignedOut();
            }
        }
        
        private void OnIdTokenChanged(object sender, System.EventArgs eventArgs)
        {
            var auth = Firebase.Auth.FirebaseAuth.DefaultInstance;
            if (auth.CurrentUser != null)
            {
                // Rafraîchir le token pour maintenir l'authentification
                auth.CurrentUser.TokenAsync(false).ContinueWithOnMainThread(task =>
                {
                    if (task.IsCompletedSuccessfully)
                    {
                        string idToken = task.Result;
                        // Utiliser le token pour les requêtes authentifiées
                        UpdateAuthenticationToken(idToken);
                    }
                });
            }
        }
        
        private void UpdateAuthenticationToken(string idToken)
        {
            // Mettre à jour le token d'authentification dans les autres services
            // Utilisé pour les requêtes sécurisées vers le backend
        }
        
        private async Task InitializeFirestore()
        {
            try
            {
                var firestore = Firebase.Firestore.FirebaseFirestore.DefaultInstance;
                
                // Tester la connexion Firestore
                var testDoc = firestore.Collection("system").Document("test");
                await testDoc.SetAsync(new { timestamp = Firebase.Firestore.FieldValue.ServerTimestamp });
                
                Debug.Log("Firestore initialisé et testé");
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur initialisation Firestore: {ex.Message}");
                throw;
            }
        }
        
        private async Task InitializeStorage()
        {
            try
            {
                var storage = Firebase.Storage.FirebaseStorage.DefaultInstance;
                
                // Configurer les paramètres de Storage
                storage.MaxDownloadRetryTime = System.TimeSpan.FromSeconds(60);
                storage.MaxUploadRetryTime = System.TimeSpan.FromSeconds(120);
                
                // Tester la connexion Storage
                var testRef = storage.GetReferenceFromUrl("gs://your-project-id.appspot.com/test.txt");
                
                Debug.Log("Firebase Storage initialisé");
                await Task.CompletedTask;
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur initialisation Storage: {ex.Message}");
                throw;
            }
        }
        
        private async Task InitializeRemoteConfig()
        {
            try
            {
                var remoteConfig = Firebase.RemoteConfig.FirebaseRemoteConfig.DefaultInstance;
                
                // Configurer les valeurs par défaut
                var defaults = new System.Collections.Generic.Dictionary<string, object>
                {
                    {"game_version", "1.0.0"},
                    {"max_players_per_match", 4},
                    {"combat_duration_seconds", 180},
                    {"character_generation_enabled", true},
                    {"maintenance_mode", false}
                };
                
                remoteConfig.SetDefaultsAsync(defaults);
                
                // Configurer les paramètres de fetch
                var configSettings = new Firebase.RemoteConfig.ConfigSettings
                {
                    MinimumFetchInternalInMilliseconds = 3600000 // 1 heure en production
                };
                
                remoteConfig.SetConfigSettingsAsync(configSettings);
                
                // Fetch initial des valeurs
                await remoteConfig.FetchAsync();
                await remoteConfig.ActivateAsync();
                
                Debug.Log("Remote Config initialisé");
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur initialisation Remote Config: {ex.Message}");
                throw;
            }
        }
        
        private async Task InitializeFunctions()
        {
            try
            {
                var functions = Firebase.Functions.FirebaseFunctions.DefaultInstance;
                
                // Configurer la région si nécessaire (pour optimiser la latence)
                // functions = Firebase.Functions.FirebaseFunctions.GetInstance("europe-west1");
                
                Debug.Log("Firebase Functions initialisé");
                await Task.CompletedTask;
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur initialisation Functions: {ex.Message}");
                throw;
            }
        }
        
        // Méthodes utilitaires pour la gestion des erreurs
        public void LogFirebaseError(string context, System.Exception exception)
        {
            string errorMessage = $"Erreur Firebase [{context}]: {exception.Message}";
            Debug.LogError(errorMessage);
            
            // Envoyer l'erreur à Crashlytics si activé
            if (enableCrashlytics && IsInitialized)
            {
                Firebase.Crashlytics.Crashlytics.LogException(exception);
                Firebase.Crashlytics.Crashlytics.Log(errorMessage);
            }
            
            OnFirebaseError?.Invoke(errorMessage);
        }
        
        public void LogFirebaseEvent(string eventName, System.Collections.Generic.Dictionary<string, object> parameters = null)
        {
            if (enableAnalytics && IsInitialized)
            {
                if (parameters != null)
                {
                    Firebase.Analytics.FirebaseAnalytics.LogEvent(eventName, parameters.ToArray());
                }
                else
                {
                    Firebase.Analytics.FirebaseAnalytics.LogEvent(eventName);
                }
            }
        }
        
        void OnDestroy()
        {
            // Nettoyer les événements pour éviter les fuites mémoire
            if (Firebase.Auth.FirebaseAuth.DefaultInstance != null)
            {
                Firebase.Auth.FirebaseAuth.DefaultInstance.StateChanged -= OnAuthStateChanged;
                Firebase.Auth.FirebaseAuth.DefaultInstance.IdTokenChanged -= OnIdTokenChanged;
            }
        }
    }
    
    // Extension pour faciliter la conversion des dictionnaires
    public static class DictionaryExtensions
    {
        public static Firebase.Analytics.Parameter[] ToArray(this System.Collections.Generic.Dictionary<string, object> dict)
        {
            var parameters = new Firebase.Analytics.Parameter[dict.Count];
            int index = 0;
            
            foreach (var kvp in dict)
            {
                parameters[index] = new Firebase.Analytics.Parameter(kvp.Key, kvp.Value.ToString());
                index++;
            }
            
            return parameters;
        }
    }
}
```

#### Configuration de Sécurité Firebase

La sécurité Firebase pour Brawl Anything nécessite une configuration minutieuse des règles de sécurité pour Firestore et Storage. Ces règles protègent les données des joueurs tout en permettant les fonctionnalités nécessaires au jeu.

```javascript
// Règles de sécurité Firestore pour Brawl Anything
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Règles pour les profils utilisateur
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
      
      // Permettre la lecture publique de certains champs pour le multijoueur
      allow read: if request.auth != null && 
                     resource.data.keys().hasOnly(['displayName', 'avatar', 'level', 'publicStats']);
    }
    
    // Règles pour les personnages générés par IA
    match /characters/{characterId} {
      allow read: if request.auth != null;
      allow write: if request.auth != null && 
                      request.auth.uid == resource.data.createdBy;
      allow create: if request.auth != null && 
                       request.auth.uid == request.resource.data.createdBy;
    }
    
    // Règles pour les sessions de combat
    match /combatSessions/{sessionId} {
      allow read, write: if request.auth != null && 
                            request.auth.uid in resource.data.participants;
      allow create: if request.auth != null && 
                       request.auth.uid in request.resource.data.participants;
    }
    
    // Règles pour les statistiques de jeu
    match /gameStats/{statId} {
      allow read: if request.auth != null;
      allow write: if request.auth != null && 
                      request.auth.uid == resource.data.userId;
    }
    
    // Règles pour les données publiques (leaderboards, etc.)
    match /public/{document=**} {
      allow read: if true;
      allow write: if false; // Seules les Cloud Functions peuvent écrire
    }
  }
}
```

```javascript
// Règles de sécurité Storage pour Brawl Anything
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    // Assets de personnages générés par IA
    match /characters/{userId}/{characterId}/{allPaths=**} {
      allow read: if request.auth != null;
      allow write: if request.auth != null && request.auth.uid == userId;
    }
    
    // Avatars utilisateur
    match /avatars/{userId}/{allPaths=**} {
      allow read: if request.auth != null;
      allow write: if request.auth != null && 
                      request.auth.uid == userId &&
                      request.resource.size < 5 * 1024 * 1024; // Max 5MB
    }
    
    // Assets publics (textures, modèles par défaut)
    match /public/{allPaths=**} {
      allow read: if true;
      allow write: if false; // Seuls les administrateurs peuvent écrire
    }
    
    // Captures d'écran de combat
    match /screenshots/{userId}/{allPaths=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```


### 3.2 Authentication Firebase

L'authentification Firebase pour Brawl Anything doit supporter plusieurs méthodes de connexion pour maximiser l'accessibilité tout en maintenant la sécurité. Le système d'authentification gère les connexions Google, email/mot de passe, et anonymes, avec une migration transparente entre les modes pour améliorer l'expérience utilisateur.

#### Architecture du Système d'Authentification

Le système d'authentification de Brawl Anything utilise une approche progressive qui permet aux utilisateurs de commencer en mode anonyme et de migrer vers une authentification complète sans perdre leur progression. Cette approche réduit les frictions d'entrée tout en encourageant l'engagement à long terme.

```csharp
// Gestionnaire d'authentification complet pour Brawl Anything
using Firebase.Auth;
using Firebase.Extensions;
using UnityEngine;
using System.Threading.Tasks;
using System.Collections.Generic;
using BrawlAnything.Core;

namespace BrawlAnything.Authentication
{
    public class AuthenticationManager : MonoBehaviour
    {
        [Header("Configuration Authentication")]
        [SerializeField] private bool enableGoogleSignIn = true;
        [SerializeField] private bool enableEmailSignIn = true;
        [SerializeField] private bool enableAnonymousSignIn = true;
        [SerializeField] private bool autoSignInAnonymous = true;
        
        // État de l'authentification
        public bool IsAuthenticated => currentUser != null;
        public bool IsAnonymous => currentUser != null && currentUser.IsAnonymous;
        public FirebaseUser CurrentUser => currentUser;
        
        private FirebaseAuth auth;
        private FirebaseUser currentUser;
        
        // Événements d'authentification
        public event System.Action<FirebaseUser> OnUserSignedIn;
        public event System.Action OnUserSignedOut;
        public event System.Action<string> OnAuthenticationError;
        public event System.Action<FirebaseUser> OnUserUpgraded; // Anonyme vers compte complet
        
        private static AuthenticationManager instance;
        public static AuthenticationManager Instance => instance;
        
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
        
        void Start()
        {
            InitializeAuthentication();
        }
        
        private void InitializeAuthentication()
        {
            auth = FirebaseAuth.DefaultInstance;
            
            // Écouter les changements d'état d'authentification
            auth.StateChanged += OnAuthStateChanged;
            auth.IdTokenChanged += OnIdTokenChanged;
            
            // Vérifier s'il y a un utilisateur déjà connecté
            if (auth.CurrentUser != null)
            {
                currentUser = auth.CurrentUser;
                OnUserSignedIn?.Invoke(currentUser);
            }
            else if (autoSignInAnonymous && enableAnonymousSignIn)
            {
                // Connexion automatique en mode anonyme
                SignInAnonymouslyAsync();
            }
        }
        
        private void OnAuthStateChanged(object sender, System.EventArgs eventArgs)
        {
            if (auth.CurrentUser != currentUser)
            {
                bool wasSignedIn = currentUser != null;
                currentUser = auth.CurrentUser;
                
                if (currentUser != null && !wasSignedIn)
                {
                    Debug.Log($"Utilisateur connecté: {currentUser.UserId}");
                    OnUserSignedIn?.Invoke(currentUser);
                    
                    // Logger l'événement de connexion
                    LogAuthenticationEvent("user_sign_in", new Dictionary<string, object>
                    {
                        {"method", GetAuthenticationMethod(currentUser)},
                        {"is_anonymous", currentUser.IsAnonymous}
                    });
                }
                else if (currentUser == null && wasSignedIn)
                {
                    Debug.Log("Utilisateur déconnecté");
                    OnUserSignedOut?.Invoke();
                    
                    LogAuthenticationEvent("user_sign_out", null);
                }
            }
        }
        
        private void OnIdTokenChanged(object sender, System.EventArgs eventArgs)
        {
            // Le token ID a changé, mettre à jour les services qui en dépendent
            if (currentUser != null)
            {
                RefreshUserToken();
            }
        }
        
        private async void RefreshUserToken()
        {
            try
            {
                var tokenResult = await currentUser.TokenAsync(false);
                // Notifier les autres services du nouveau token
                GameEvents.TriggerAuthTokenRefreshed(tokenResult);
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur lors du rafraîchissement du token: {ex.Message}");
            }
        }
        
        // Connexion anonyme
        public async Task<bool> SignInAnonymouslyAsync()
        {
            if (!enableAnonymousSignIn)
            {
                Debug.LogWarning("Connexion anonyme désactivée");
                return false;
            }
            
            try
            {
                Debug.Log("Connexion anonyme en cours...");
                
                var result = await auth.SignInAnonymouslyAsync();
                
                if (result.User != null)
                {
                    Debug.Log($"Connexion anonyme réussie: {result.User.UserId}");
                    return true;
                }
                else
                {
                    OnAuthenticationError?.Invoke("Échec de la connexion anonyme");
                    return false;
                }
            }
            catch (System.Exception ex)
            {
                string errorMessage = $"Erreur connexion anonyme: {ex.Message}";
                Debug.LogError(errorMessage);
                OnAuthenticationError?.Invoke(errorMessage);
                return false;
            }
        }
        
        // Connexion Google
        public async Task<bool> SignInWithGoogleAsync()
        {
            if (!enableGoogleSignIn)
            {
                Debug.LogWarning("Connexion Google désactivée");
                return false;
            }
            
            try
            {
                Debug.Log("Connexion Google en cours...");
                
                // Utiliser Google Sign-In pour Unity
                var googleSignIn = await PerformGoogleSignIn();
                
                if (googleSignIn != null)
                {
                    var credential = GoogleAuthProvider.GetCredential(googleSignIn.IdToken, googleSignIn.AccessToken);
                    
                    // Si l'utilisateur était anonyme, lier les comptes
                    if (IsAnonymous)
                    {
                        return await LinkAnonymousAccountAsync(credential);
                    }
                    else
                    {
                        var result = await auth.SignInWithCredentialAsync(credential);
                        return result.User != null;
                    }
                }
                
                return false;
            }
            catch (System.Exception ex)
            {
                string errorMessage = $"Erreur connexion Google: {ex.Message}";
                Debug.LogError(errorMessage);
                OnAuthenticationError?.Invoke(errorMessage);
                return false;
            }
        }
        
        private async Task<GoogleSignInResult> PerformGoogleSignIn()
        {
            // Simulation de Google Sign-In
            // Dans un vrai projet, utiliser le plugin Google Sign-In pour Unity
            await Task.Delay(1000); // Simulation du processus de connexion
            
            // Retourner un résultat simulé
            return new GoogleSignInResult
            {
                IdToken = "simulated_id_token",
                AccessToken = "simulated_access_token"
            };
        }
        
        // Connexion Email/Mot de passe
        public async Task<bool> SignInWithEmailAsync(string email, string password)
        {
            if (!enableEmailSignIn)
            {
                Debug.LogWarning("Connexion email désactivée");
                return false;
            }
            
            try
            {
                Debug.Log($"Connexion email en cours pour: {email}");
                
                var result = await auth.SignInWithEmailAndPasswordAsync(email, password);
                
                if (result.User != null)
                {
                    Debug.Log($"Connexion email réussie: {result.User.UserId}");
                    return true;
                }
                else
                {
                    OnAuthenticationError?.Invoke("Échec de la connexion email");
                    return false;
                }
            }
            catch (System.Exception ex)
            {
                string errorMessage = GetFriendlyErrorMessage(ex);
                Debug.LogError($"Erreur connexion email: {ex.Message}");
                OnAuthenticationError?.Invoke(errorMessage);
                return false;
            }
        }
        
        // Création de compte Email/Mot de passe
        public async Task<bool> CreateAccountWithEmailAsync(string email, string password, string displayName = null)
        {
            if (!enableEmailSignIn)
            {
                Debug.LogWarning("Création de compte email désactivée");
                return false;
            }
            
            try
            {
                Debug.Log($"Création de compte pour: {email}");
                
                var result = await auth.CreateUserWithEmailAndPasswordAsync(email, password);
                
                if (result.User != null)
                {
                    // Mettre à jour le profil si un nom d'affichage est fourni
                    if (!string.IsNullOrEmpty(displayName))
                    {
                        var profile = new UserProfile
                        {
                            DisplayName = displayName
                        };
                        
                        await result.User.UpdateUserProfileAsync(profile);
                    }
                    
                    Debug.Log($"Compte créé avec succès: {result.User.UserId}");
                    return true;
                }
                else
                {
                    OnAuthenticationError?.Invoke("Échec de la création de compte");
                    return false;
                }
            }
            catch (System.Exception ex)
            {
                string errorMessage = GetFriendlyErrorMessage(ex);
                Debug.LogError($"Erreur création de compte: {ex.Message}");
                OnAuthenticationError?.Invoke(errorMessage);
                return false;
            }
        }
        
        // Migration d'un compte anonyme vers un compte complet
        private async Task<bool> LinkAnonymousAccountAsync(Credential credential)
        {
            try
            {
                Debug.Log("Migration du compte anonyme en cours...");
                
                var result = await currentUser.LinkWithCredentialAsync(credential);
                
                if (result.User != null)
                {
                    Debug.Log($"Migration réussie vers: {result.User.UserId}");
                    OnUserUpgraded?.Invoke(result.User);
                    
                    LogAuthenticationEvent("account_upgrade", new Dictionary<string, object>
                    {
                        {"from_method", "anonymous"},
                        {"to_method", GetAuthenticationMethod(result.User)}
                    });
                    
                    return true;
                }
                
                return false;
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur migration compte: {ex.Message}");
                
                // Si la migration échoue, essayer une connexion normale
                try
                {
                    var result = await auth.SignInWithCredentialAsync(credential);
                    
                    if (result.User != null)
                    {
                        Debug.Log("Connexion normale réussie après échec de migration");
                        // Note: Les données du compte anonyme seront perdues
                        return true;
                    }
                }
                catch (System.Exception ex2)
                {
                    Debug.LogError($"Erreur connexion après échec migration: {ex2.Message}");
                }
                
                OnAuthenticationError?.Invoke("Erreur lors de la migration du compte");
                return false;
            }
        }
        
        // Déconnexion
        public async Task<bool> SignOutAsync()
        {
            try
            {
                auth.SignOut();
                
                // Nettoyer les données locales si nécessaire
                await ClearLocalUserData();
                
                Debug.Log("Déconnexion réussie");
                return true;
            }
            catch (System.Exception ex)
            {
                string errorMessage = $"Erreur déconnexion: {ex.Message}";
                Debug.LogError(errorMessage);
                OnAuthenticationError?.Invoke(errorMessage);
                return false;
            }
        }
        
        // Réinitialisation de mot de passe
        public async Task<bool> SendPasswordResetEmailAsync(string email)
        {
            try
            {
                await auth.SendPasswordResetEmailAsync(email);
                Debug.Log($"Email de réinitialisation envoyé à: {email}");
                return true;
            }
            catch (System.Exception ex)
            {
                string errorMessage = GetFriendlyErrorMessage(ex);
                Debug.LogError($"Erreur envoi email réinitialisation: {ex.Message}");
                OnAuthenticationError?.Invoke(errorMessage);
                return false;
            }
        }
        
        // Mise à jour du profil utilisateur
        public async Task<bool> UpdateUserProfileAsync(string displayName = null, string photoUrl = null)
        {
            if (currentUser == null)
            {
                OnAuthenticationError?.Invoke("Aucun utilisateur connecté");
                return false;
            }
            
            try
            {
                var profile = new UserProfile();
                
                if (!string.IsNullOrEmpty(displayName))
                {
                    profile.DisplayName = displayName;
                }
                
                if (!string.IsNullOrEmpty(photoUrl))
                {
                    profile.PhotoUrl = new System.Uri(photoUrl);
                }
                
                await currentUser.UpdateUserProfileAsync(profile);
                
                Debug.Log("Profil utilisateur mis à jour");
                return true;
            }
            catch (System.Exception ex)
            {
                string errorMessage = $"Erreur mise à jour profil: {ex.Message}";
                Debug.LogError(errorMessage);
                OnAuthenticationError?.Invoke(errorMessage);
                return false;
            }
        }
        
        // Méthodes utilitaires
        private string GetAuthenticationMethod(FirebaseUser user)
        {
            if (user.IsAnonymous) return "anonymous";
            
            foreach (var provider in user.ProviderData)
            {
                switch (provider.ProviderId)
                {
                    case "google.com":
                        return "google";
                    case "password":
                        return "email";
                    case "facebook.com":
                        return "facebook";
                }
            }
            
            return "unknown";
        }
        
        private string GetFriendlyErrorMessage(System.Exception ex)
        {
            // Convertir les erreurs Firebase en messages utilisateur-friendly
            string message = ex.Message.ToLower();
            
            if (message.Contains("email") && message.Contains("already"))
                return "Cette adresse email est déjà utilisée";
            
            if (message.Contains("password") && message.Contains("weak"))
                return "Le mot de passe est trop faible";
            
            if (message.Contains("invalid") && message.Contains("email"))
                return "Adresse email invalide";
            
            if (message.Contains("user") && message.Contains("not found"))
                return "Aucun compte trouvé avec cette adresse email";
            
            if (message.Contains("wrong") && message.Contains("password"))
                return "Mot de passe incorrect";
            
            if (message.Contains("network"))
                return "Problème de connexion réseau";
            
            return "Erreur d'authentification";
        }
        
        private async Task ClearLocalUserData()
        {
            // Nettoyer les données utilisateur locales lors de la déconnexion
            PlayerPrefs.DeleteKey("user_preferences");
            PlayerPrefs.DeleteKey("cached_user_data");
            PlayerPrefs.Save();
            
            await Task.CompletedTask;
        }
        
        private void LogAuthenticationEvent(string eventName, Dictionary<string, object> parameters)
        {
            if (FirebaseManager.Instance != null)
            {
                FirebaseManager.Instance.LogFirebaseEvent(eventName, parameters);
            }
        }
        
        void OnDestroy()
        {
            if (auth != null)
            {
                auth.StateChanged -= OnAuthStateChanged;
                auth.IdTokenChanged -= OnIdTokenChanged;
            }
        }
        
        // Classes de support
        private class GoogleSignInResult
        {
            public string IdToken { get; set; }
            public string AccessToken { get; set; }
        }
    }
    
    // Interface utilisateur pour l'authentification
    public class AuthenticationUI : MonoBehaviour
    {
        [Header("UI References")]
        [SerializeField] private GameObject loginPanel;
        [SerializeField] private GameObject signupPanel;
        [SerializeField] private UnityEngine.UI.Button googleSignInButton;
        [SerializeField] private UnityEngine.UI.Button emailSignInButton;
        [SerializeField] private UnityEngine.UI.Button anonymousSignInButton;
        [SerializeField] private UnityEngine.UI.InputField emailInput;
        [SerializeField] private UnityEngine.UI.InputField passwordInput;
        [SerializeField] private UnityEngine.UI.Text statusText;
        
        private AuthenticationManager authManager;
        
        void Start()
        {
            authManager = AuthenticationManager.Instance;
            
            if (authManager != null)
            {
                // S'abonner aux événements d'authentification
                authManager.OnUserSignedIn += OnUserSignedIn;
                authManager.OnUserSignedOut += OnUserSignedOut;
                authManager.OnAuthenticationError += OnAuthenticationError;
                authManager.OnUserUpgraded += OnUserUpgraded;
            }
            
            SetupUIEvents();
        }
        
        private void SetupUIEvents()
        {
            if (googleSignInButton != null)
                googleSignInButton.onClick.AddListener(OnGoogleSignInClicked);
            
            if (emailSignInButton != null)
                emailSignInButton.onClick.AddListener(OnEmailSignInClicked);
            
            if (anonymousSignInButton != null)
                anonymousSignInButton.onClick.AddListener(OnAnonymousSignInClicked);
        }
        
        private async void OnGoogleSignInClicked()
        {
            SetStatus("Connexion Google en cours...");
            bool success = await authManager.SignInWithGoogleAsync();
            
            if (!success)
            {
                SetStatus("Échec de la connexion Google");
            }
        }
        
        private async void OnEmailSignInClicked()
        {
            string email = emailInput.text;
            string password = passwordInput.text;
            
            if (string.IsNullOrEmpty(email) || string.IsNullOrEmpty(password))
            {
                SetStatus("Veuillez remplir tous les champs");
                return;
            }
            
            SetStatus("Connexion en cours...");
            bool success = await authManager.SignInWithEmailAsync(email, password);
            
            if (!success)
            {
                SetStatus("Échec de la connexion");
            }
        }
        
        private async void OnAnonymousSignInClicked()
        {
            SetStatus("Connexion anonyme en cours...");
            bool success = await authManager.SignInAnonymouslyAsync();
            
            if (!success)
            {
                SetStatus("Échec de la connexion anonyme");
            }
        }
        
        private void OnUserSignedIn(FirebaseUser user)
        {
            SetStatus($"Connecté: {user.DisplayName ?? "Utilisateur"}");
            
            // Masquer les panneaux de connexion
            if (loginPanel != null) loginPanel.SetActive(false);
            if (signupPanel != null) signupPanel.SetActive(false);
            
            // Transition vers le jeu
            GameManager.Instance?.StartCharacterSelection();
        }
        
        private void OnUserSignedOut()
        {
            SetStatus("Déconnecté");
            
            // Afficher les panneaux de connexion
            if (loginPanel != null) loginPanel.SetActive(true);
        }
        
        private void OnAuthenticationError(string error)
        {
            SetStatus($"Erreur: {error}");
        }
        
        private void OnUserUpgraded(FirebaseUser user)
        {
            SetStatus($"Compte mis à niveau: {user.DisplayName ?? "Utilisateur"}");
        }
        
        private void SetStatus(string message)
        {
            if (statusText != null)
            {
                statusText.text = message;
            }
            
            Debug.Log($"Auth Status: {message}");
        }
        
        void OnDestroy()
        {
            if (authManager != null)
            {
                authManager.OnUserSignedIn -= OnUserSignedIn;
                authManager.OnUserSignedOut -= OnUserSignedOut;
                authManager.OnAuthenticationError -= OnAuthenticationError;
                authManager.OnUserUpgraded -= OnUserUpgraded;
            }
        }
    }
}
```

Cette implémentation complète de l'authentification Firebase pour Brawl Anything offre une expérience utilisateur fluide avec support de multiples méthodes de connexion, migration transparente des comptes anonymes, et gestion robuste des erreurs. Le système est conçu pour maximiser l'engagement utilisateur tout en maintenant la sécurité des données.


### 3.3 Firestore pour Données Temps Réel

Firestore est la base de données NoSQL de Firebase qui permet de stocker et synchroniser les données en temps réel entre les clients. Pour Brawl Anything, Firestore gère les profils utilisateur, les personnages générés par IA, les sessions de combat, les statistiques de jeu, et les leaderboards. L'architecture Firestore doit être optimisée pour les performances, la scalabilité, et la cohérence des données dans un environnement multijoueur.

#### Architecture des Données Firestore

L'architecture des données Firestore pour Brawl Anything suit un modèle dénormalisé optimisé pour les lectures fréquentes et les mises à jour temps réel. Cette approche privilégie la performance et la réactivité au détriment de la normalisation stricte, ce qui est approprié pour un jeu en temps réel.

```csharp
// Gestionnaire Firestore pour Brawl Anything
using Firebase.Firestore;
using Firebase.Extensions;
using UnityEngine;
using System.Threading.Tasks;
using System.Collections.Generic;
using System.Linq;
using BrawlAnything.Core;
using BrawlAnything.Authentication;

namespace BrawlAnything.Database
{
    public class FirestoreManager : MonoBehaviour
    {
        [Header("Configuration Firestore")]
        [SerializeField] private bool enableOfflineMode = true;
        [SerializeField] private int maxCacheSize = 100; // MB
        [SerializeField] private bool enableRealTimeUpdates = true;
        
        private FirebaseFirestore db;
        private Dictionary<string, ListenerRegistration> activeListeners;
        
        // Collections principales
        private const string USERS_COLLECTION = "users";
        private const string CHARACTERS_COLLECTION = "characters";
        private const string COMBAT_SESSIONS_COLLECTION = "combatSessions";
        private const string GAME_STATS_COLLECTION = "gameStats";
        private const string LEADERBOARDS_COLLECTION = "leaderboards";
        
        // Événements pour les mises à jour temps réel
        public event System.Action<UserProfile> OnUserProfileUpdated;
        public event System.Action<CharacterData> OnCharacterUpdated;
        public event System.Action<CombatSession> OnCombatSessionUpdated;
        
        private static FirestoreManager instance;
        public static FirestoreManager Instance => instance;
        
        void Awake()
        {
            if (instance == null)
            {
                instance = this;
                DontDestroyOnLoad(gameObject);
                activeListeners = new Dictionary<string, ListenerRegistration>();
                InitializeFirestore();
            }
            else
            {
                Destroy(gameObject);
            }
        }
        
        private void InitializeFirestore()
        {
            db = FirebaseFirestore.DefaultInstance;
            
            // Configurer les paramètres Firestore
            if (enableOfflineMode)
            {
                var settings = new FirestoreSettings
                {
                    PersistenceEnabled = true,
                    CacheSizeBytes = maxCacheSize * 1024 * 1024
                };
                
                db.Settings = settings;
            }
            
            Debug.Log("Firestore initialisé");
        }
        
        // Gestion des profils utilisateur
        public async Task<UserProfile> GetUserProfileAsync(string userId)
        {
            try
            {
                var docRef = db.Collection(USERS_COLLECTION).Document(userId);
                var snapshot = await docRef.GetSnapshotAsync();
                
                if (snapshot.Exists)
                {
                    return snapshot.ConvertTo<UserProfile>();
                }
                else
                {
                    // Créer un nouveau profil utilisateur
                    return await CreateUserProfileAsync(userId);
                }
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur récupération profil utilisateur: {ex.Message}");
                return null;
            }
        }
        
        public async Task<UserProfile> CreateUserProfileAsync(string userId)
        {
            try
            {
                var userProfile = new UserProfile
                {
                    UserId = userId,
                    DisplayName = "Nouveau Joueur",
                    Level = 1,
                    Experience = 0,
                    CreatedAt = Timestamp.GetCurrentTimestamp(),
                    LastLoginAt = Timestamp.GetCurrentTimestamp(),
                    TotalMatches = 0,
                    Wins = 0,
                    Losses = 0,
                    CharacterIds = new List<string>(),
                    Preferences = new UserPreferences
                    {
                        SoundEnabled = true,
                        MusicEnabled = true,
                        NotificationsEnabled = true,
                        GraphicsQuality = "Medium"
                    }
                };
                
                var docRef = db.Collection(USERS_COLLECTION).Document(userId);
                await docRef.SetAsync(userProfile);
                
                Debug.Log($"Profil utilisateur créé: {userId}");
                return userProfile;
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur création profil utilisateur: {ex.Message}");
                return null;
            }
        }
        
        public async Task<bool> UpdateUserProfileAsync(UserProfile userProfile)
        {
            try
            {
                var docRef = db.Collection(USERS_COLLECTION).Document(userProfile.UserId);
                await docRef.SetAsync(userProfile, SetOptions.MergeAll);
                
                Debug.Log($"Profil utilisateur mis à jour: {userProfile.UserId}");
                return true;
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur mise à jour profil utilisateur: {ex.Message}");
                return false;
            }
        }
        
        // Gestion des personnages
        public async Task<CharacterData> CreateCharacterAsync(CharacterData character)
        {
            try
            {
                // Générer un ID unique pour le personnage
                var docRef = db.Collection(CHARACTERS_COLLECTION).Document();
                character.CharacterId = docRef.Id;
                character.CreatedAt = Timestamp.GetCurrentTimestamp();
                
                await docRef.SetAsync(character);
                
                // Ajouter le personnage à la liste de l'utilisateur
                await AddCharacterToUserAsync(character.CreatedBy, character.CharacterId);
                
                Debug.Log($"Personnage créé: {character.CharacterId}");
                return character;
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur création personnage: {ex.Message}");
                return null;
            }
        }
        
        public async Task<List<CharacterData>> GetUserCharactersAsync(string userId)
        {
            try
            {
                var query = db.Collection(CHARACTERS_COLLECTION)
                             .WhereEqualTo("CreatedBy", userId)
                             .OrderByDescending("CreatedAt");
                
                var snapshot = await query.GetSnapshotAsync();
                var characters = new List<CharacterData>();
                
                foreach (var doc in snapshot.Documents)
                {
                    characters.Add(doc.ConvertTo<CharacterData>());
                }
                
                return characters;
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur récupération personnages utilisateur: {ex.Message}");
                return new List<CharacterData>();
            }
        }
        
        private async Task AddCharacterToUserAsync(string userId, string characterId)
        {
            try
            {
                var userRef = db.Collection(USERS_COLLECTION).Document(userId);
                await userRef.UpdateAsync("CharacterIds", FieldValue.ArrayUnion(characterId));
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur ajout personnage à l'utilisateur: {ex.Message}");
            }
        }
        
        // Gestion des sessions de combat
        public async Task<CombatSession> CreateCombatSessionAsync(List<string> participantIds)
        {
            try
            {
                var session = new CombatSession
                {
                    Participants = participantIds,
                    Status = CombatStatus.Waiting,
                    CreatedAt = Timestamp.GetCurrentTimestamp(),
                    MaxDuration = 180, // 3 minutes
                    CurrentRound = 1,
                    MaxRounds = 3
                };
                
                var docRef = db.Collection(COMBAT_SESSIONS_COLLECTION).Document();
                session.SessionId = docRef.Id;
                
                await docRef.SetAsync(session);
                
                Debug.Log($"Session de combat créée: {session.SessionId}");
                return session;
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur création session combat: {ex.Message}");
                return null;
            }
        }
        
        public async Task<bool> UpdateCombatSessionAsync(CombatSession session)
        {
            try
            {
                var docRef = db.Collection(COMBAT_SESSIONS_COLLECTION).Document(session.SessionId);
                await docRef.SetAsync(session, SetOptions.MergeAll);
                
                return true;
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur mise à jour session combat: {ex.Message}");
                return false;
            }
        }
        
        // Écoute temps réel des sessions de combat
        public void ListenToCombatSession(string sessionId, System.Action<CombatSession> onUpdate)
        {
            if (!enableRealTimeUpdates) return;
            
            var docRef = db.Collection(COMBAT_SESSIONS_COLLECTION).Document(sessionId);
            
            var listener = docRef.Listen(snapshot =>
            {
                if (snapshot.Exists)
                {
                    var session = snapshot.ConvertTo<CombatSession>();
                    onUpdate?.Invoke(session);
                    OnCombatSessionUpdated?.Invoke(session);
                }
            });
            
            // Stocker le listener pour pouvoir l'arrêter plus tard
            activeListeners[$"combat_session_{sessionId}"] = listener;
        }
        
        public void StopListeningToCombatSession(string sessionId)
        {
            string key = $"combat_session_{sessionId}";
            if (activeListeners.TryGetValue(key, out ListenerRegistration listener))
            {
                listener.Stop();
                activeListeners.Remove(key);
            }
        }
        
        // Gestion des statistiques de jeu
        public async Task<bool> UpdateGameStatsAsync(string userId, GameStats stats)
        {
            try
            {
                var docRef = db.Collection(GAME_STATS_COLLECTION).Document(userId);
                await docRef.SetAsync(stats, SetOptions.MergeAll);
                
                // Mettre à jour les leaderboards
                await UpdateLeaderboardsAsync(userId, stats);
                
                return true;
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur mise à jour statistiques: {ex.Message}");
                return false;
            }
        }
        
        private async Task UpdateLeaderboardsAsync(string userId, GameStats stats)
        {
            try
            {
                // Leaderboard des victoires
                var winsLeaderboard = db.Collection(LEADERBOARDS_COLLECTION).Document("wins");
                await winsLeaderboard.UpdateAsync($"players.{userId}", new Dictionary<string, object>
                {
                    {"wins", stats.TotalWins},
                    {"displayName", stats.DisplayName},
                    {"lastUpdated", Timestamp.GetCurrentTimestamp()}
                });
                
                // Leaderboard de l'expérience
                var xpLeaderboard = db.Collection(LEADERBOARDS_COLLECTION).Document("experience");
                await xpLeaderboard.UpdateAsync($"players.{userId}", new Dictionary<string, object>
                {
                    {"experience", stats.TotalExperience},
                    {"level", stats.Level},
                    {"displayName", stats.DisplayName},
                    {"lastUpdated", Timestamp.GetCurrentTimestamp()}
                });
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur mise à jour leaderboards: {ex.Message}");
            }
        }
        
        // Requêtes de leaderboard
        public async Task<List<LeaderboardEntry>> GetLeaderboardAsync(string leaderboardType, int limit = 10)
        {
            try
            {
                var docRef = db.Collection(LEADERBOARDS_COLLECTION).Document(leaderboardType);
                var snapshot = await docRef.GetSnapshotAsync();
                
                if (snapshot.Exists)
                {
                    var data = snapshot.GetValue<Dictionary<string, object>>("players");
                    var entries = new List<LeaderboardEntry>();
                    
                    foreach (var kvp in data)
                    {
                        var playerData = kvp.Value as Dictionary<string, object>;
                        entries.Add(new LeaderboardEntry
                        {
                            UserId = kvp.Key,
                            DisplayName = playerData["displayName"].ToString(),
                            Score = System.Convert.ToInt32(playerData[GetScoreField(leaderboardType)]),
                            LastUpdated = (Timestamp)playerData["lastUpdated"]
                        });
                    }
                    
                    return entries.OrderByDescending(e => e.Score).Take(limit).ToList();
                }
                
                return new List<LeaderboardEntry>();
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur récupération leaderboard: {ex.Message}");
                return new List<LeaderboardEntry>();
            }
        }
        
        private string GetScoreField(string leaderboardType)
        {
            switch (leaderboardType)
            {
                case "wins": return "wins";
                case "experience": return "experience";
                default: return "score";
            }
        }
        
        // Transactions pour les opérations atomiques
        public async Task<bool> ExecuteTransactionAsync(System.Func<Transaction, Task> transactionFunction)
        {
            try
            {
                await db.RunTransactionAsync(transactionFunction);
                return true;
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur transaction: {ex.Message}");
                return false;
            }
        }
        
        // Exemple de transaction pour un combat
        public async Task<bool> ProcessCombatResultAsync(string winnerId, string loserId, int experienceGained)
        {
            return await ExecuteTransactionAsync(async transaction =>
            {
                // Récupérer les profils des joueurs
                var winnerRef = db.Collection(USERS_COLLECTION).Document(winnerId);
                var loserRef = db.Collection(USERS_COLLECTION).Document(loserId);
                
                var winnerSnapshot = await transaction.GetSnapshotAsync(winnerRef);
                var loserSnapshot = await transaction.GetSnapshotAsync(loserRef);
                
                if (winnerSnapshot.Exists && loserSnapshot.Exists)
                {
                    var winnerProfile = winnerSnapshot.ConvertTo<UserProfile>();
                    var loserProfile = loserSnapshot.ConvertTo<UserProfile>();
                    
                    // Mettre à jour les statistiques du gagnant
                    winnerProfile.Wins++;
                    winnerProfile.TotalMatches++;
                    winnerProfile.Experience += experienceGained;
                    
                    // Calculer le nouveau niveau
                    int newLevel = CalculateLevel(winnerProfile.Experience);
                    if (newLevel > winnerProfile.Level)
                    {
                        winnerProfile.Level = newLevel;
                        // Déclencher un événement de montée de niveau
                        GameEvents.TriggerLevelUp(winnerId, newLevel);
                    }
                    
                    // Mettre à jour les statistiques du perdant
                    loserProfile.Losses++;
                    loserProfile.TotalMatches++;
                    loserProfile.Experience += experienceGained / 2; // Moins d'XP pour le perdant
                    
                    // Appliquer les mises à jour
                    transaction.Set(winnerRef, winnerProfile);
                    transaction.Set(loserRef, loserProfile);
                }
            });
        }
        
        private int CalculateLevel(int experience)
        {
            // Formule simple pour calculer le niveau basé sur l'expérience
            return Mathf.FloorToInt(Mathf.Sqrt(experience / 100f)) + 1;
        }
        
        // Nettoyage des listeners
        public void StopAllListeners()
        {
            foreach (var listener in activeListeners.Values)
            {
                listener.Stop();
            }
            activeListeners.Clear();
        }
        
        void OnDestroy()
        {
            StopAllListeners();
        }
    }
    
    // Classes de données pour Firestore
    [FirestoreData]
    public class UserProfile
    {
        [FirestoreProperty] public string UserId { get; set; }
        [FirestoreProperty] public string DisplayName { get; set; }
        [FirestoreProperty] public int Level { get; set; }
        [FirestoreProperty] public int Experience { get; set; }
        [FirestoreProperty] public Timestamp CreatedAt { get; set; }
        [FirestoreProperty] public Timestamp LastLoginAt { get; set; }
        [FirestoreProperty] public int TotalMatches { get; set; }
        [FirestoreProperty] public int Wins { get; set; }
        [FirestoreProperty] public int Losses { get; set; }
        [FirestoreProperty] public List<string> CharacterIds { get; set; }
        [FirestoreProperty] public UserPreferences Preferences { get; set; }
    }
    
    [FirestoreData]
    public class UserPreferences
    {
        [FirestoreProperty] public bool SoundEnabled { get; set; }
        [FirestoreProperty] public bool MusicEnabled { get; set; }
        [FirestoreProperty] public bool NotificationsEnabled { get; set; }
        [FirestoreProperty] public string GraphicsQuality { get; set; }
    }
    
    [FirestoreData]
    public class CharacterData
    {
        [FirestoreProperty] public string CharacterId { get; set; }
        [FirestoreProperty] public string CreatedBy { get; set; }
        [FirestoreProperty] public string Name { get; set; }
        [FirestoreProperty] public string SourceObject { get; set; }
        [FirestoreProperty] public string ModelUrl { get; set; }
        [FirestoreProperty] public string TextureUrl { get; set; }
        [FirestoreProperty] public CharacterStats Stats { get; set; }
        [FirestoreProperty] public Timestamp CreatedAt { get; set; }
        [FirestoreProperty] public int TimesUsed { get; set; }
        [FirestoreProperty] public bool IsPublic { get; set; }
    }
    
    [FirestoreData]
    public class CharacterStats
    {
        [FirestoreProperty] public float Health { get; set; }
        [FirestoreProperty] public float Attack { get; set; }
        [FirestoreProperty] public float Defense { get; set; }
        [FirestoreProperty] public float Speed { get; set; }
        [FirestoreProperty] public float Special { get; set; }
    }
    
    [FirestoreData]
    public class CombatSession
    {
        [FirestoreProperty] public string SessionId { get; set; }
        [FirestoreProperty] public List<string> Participants { get; set; }
        [FirestoreProperty] public CombatStatus Status { get; set; }
        [FirestoreProperty] public Timestamp CreatedAt { get; set; }
        [FirestoreProperty] public Timestamp StartedAt { get; set; }
        [FirestoreProperty] public Timestamp EndedAt { get; set; }
        [FirestoreProperty] public int MaxDuration { get; set; }
        [FirestoreProperty] public int CurrentRound { get; set; }
        [FirestoreProperty] public int MaxRounds { get; set; }
        [FirestoreProperty] public string WinnerId { get; set; }
        [FirestoreProperty] public Dictionary<string, object> GameData { get; set; }
    }
    
    public enum CombatStatus
    {
        Waiting,
        Starting,
        InProgress,
        Paused,
        Finished,
        Cancelled
    }
    
    [FirestoreData]
    public class GameStats
    {
        [FirestoreProperty] public string UserId { get; set; }
        [FirestoreProperty] public string DisplayName { get; set; }
        [FirestoreProperty] public int Level { get; set; }
        [FirestoreProperty] public int TotalExperience { get; set; }
        [FirestoreProperty] public int TotalMatches { get; set; }
        [FirestoreProperty] public int TotalWins { get; set; }
        [FirestoreProperty] public int TotalLosses { get; set; }
        [FirestoreProperty] public float WinRate { get; set; }
        [FirestoreProperty] public int CharactersCreated { get; set; }
        [FirestoreProperty] public Timestamp LastUpdated { get; set; }
    }
    
    public class LeaderboardEntry
    {
        public string UserId { get; set; }
        public string DisplayName { get; set; }
        public int Score { get; set; }
        public Timestamp LastUpdated { get; set; }
    }
}
```

Cette implémentation Firestore pour Brawl Anything fournit une base de données robuste et scalable qui supporte les fonctionnalités temps réel nécessaires pour un jeu multijoueur. L'architecture privilégie les performances et la cohérence des données tout en maintenant la flexibilité pour les évolutions futures du jeu.


### 3.4 Firebase Storage pour Assets

Firebase Storage fournit un stockage cloud sécurisé et scalable pour les assets de Brawl Anything, particulièrement les modèles 3D et textures des personnages générés par IA. Cette section couvre l'upload, le téléchargement, la mise en cache, et l'optimisation des assets pour les appareils mobiles.

```csharp
// Gestionnaire Firebase Storage pour Brawl Anything
using Firebase.Storage;
using Firebase.Extensions;
using UnityEngine;
using System.Threading.Tasks;
using System.Collections.Generic;
using System.IO;
using BrawlAnything.Core;

namespace BrawlAnything.Storage
{
    public class FirebaseStorageManager : MonoBehaviour
    {
        [Header("Configuration Storage")]
        [SerializeField] private string storageBucket = "your-project-id.appspot.com";
        [SerializeField] private int maxConcurrentDownloads = 3;
        [SerializeField] private long maxCacheSize = 500 * 1024 * 1024; // 500 MB
        
        private FirebaseStorage storage;
        private Dictionary<string, byte[]> memoryCache;
        private Dictionary<string, Task<byte[]>> downloadTasks;
        private Queue<DownloadRequest> downloadQueue;
        
        // Événements pour le suivi des téléchargements
        public event System.Action<string, float> OnDownloadProgress;
        public event System.Action<string, byte[]> OnDownloadCompleted;
        public event System.Action<string, string> OnDownloadError;
        public event System.Action<string, float> OnUploadProgress;
        public event System.Action<string, string> OnUploadCompleted;
        
        private static FirebaseStorageManager instance;
        public static FirebaseStorageManager Instance => instance;
        
        void Awake()
        {
            if (instance == null)
            {
                instance = this;
                DontDestroyOnLoad(gameObject);
                InitializeStorage();
            }
            else
            {
                Destroy(gameObject);
            }
        }
        
        private void InitializeStorage()
        {
            storage = FirebaseStorage.DefaultInstance;
            memoryCache = new Dictionary<string, byte[]>();
            downloadTasks = new Dictionary<string, Task<byte[]>>();
            downloadQueue = new Queue<DownloadRequest>();
            
            // Configurer les timeouts
            storage.MaxDownloadRetryTime = System.TimeSpan.FromSeconds(60);
            storage.MaxUploadRetryTime = System.TimeSpan.FromSeconds(120);
            
            Debug.Log("Firebase Storage initialisé");
        }
        
        // Upload d'un personnage généré par IA
        public async Task<string> UploadCharacterAssetAsync(string userId, string characterId, byte[] assetData, string fileName)
        {
            try
            {
                string path = $"characters/{userId}/{characterId}/{fileName}";
                var storageRef = storage.GetReferenceFromUrl($"gs://{storageBucket}/{path}");
                
                // Métadonnées pour l'asset
                var metadata = new MetadataChange
                {
                    ContentType = GetContentType(fileName),
                    CustomMetadata = new Dictionary<string, string>
                    {
                        {"uploadedBy", userId},
                        {"characterId", characterId},
                        {"uploadTime", System.DateTime.UtcNow.ToString("O")}
                    }
                };
                
                // Upload avec suivi du progrès
                var uploadTask = storageRef.PutBytesAsync(assetData, metadata);
                
                uploadTask.Progress += (sender, progress) =>
                {
                    float percentage = (float)progress.BytesTransferred / progress.TotalByteCount;
                    OnUploadProgress?.Invoke(path, percentage);
                };
                
                await uploadTask;
                
                // Obtenir l'URL de téléchargement
                var downloadUrl = await storageRef.GetDownloadUrlAsync();
                
                OnUploadCompleted?.Invoke(path, downloadUrl.ToString());
                Debug.Log($"Asset uploadé avec succès: {path}");
                
                return downloadUrl.ToString();
            }
            catch (System.Exception ex)
            {
                string errorMessage = $"Erreur upload asset: {ex.Message}";
                Debug.LogError(errorMessage);
                OnDownloadError?.Invoke($"characters/{userId}/{characterId}/{fileName}", errorMessage);
                return null;
            }
        }
        
        // Téléchargement d'asset avec cache
        public async Task<byte[]> DownloadAssetAsync(string downloadUrl, bool useCache = true)
        {
            try
            {
                // Vérifier le cache mémoire
                if (useCache && memoryCache.TryGetValue(downloadUrl, out byte[] cachedData))
                {
                    Debug.Log($"Asset trouvé en cache: {downloadUrl}");
                    OnDownloadCompleted?.Invoke(downloadUrl, cachedData);
                    return cachedData;
                }
                
                // Vérifier si le téléchargement est déjà en cours
                if (downloadTasks.TryGetValue(downloadUrl, out Task<byte[]> existingTask))
                {
                    return await existingTask;
                }
                
                // Commencer le téléchargement
                var downloadTask = PerformDownloadAsync(downloadUrl);
                downloadTasks[downloadUrl] = downloadTask;
                
                var data = await downloadTask;
                
                // Nettoyer la tâche terminée
                downloadTasks.Remove(downloadUrl);
                
                // Mettre en cache si demandé
                if (useCache && data != null)
                {
                    await CacheAssetAsync(downloadUrl, data);
                }
                
                OnDownloadCompleted?.Invoke(downloadUrl, data);
                return data;
            }
            catch (System.Exception ex)
            {
                downloadTasks.Remove(downloadUrl);
                string errorMessage = $"Erreur téléchargement asset: {ex.Message}";
                Debug.LogError(errorMessage);
                OnDownloadError?.Invoke(downloadUrl, errorMessage);
                return null;
            }
        }
        
        private async Task<byte[]> PerformDownloadAsync(string downloadUrl)
        {
            var storageRef = storage.GetReferenceFromUrl(downloadUrl);
            
            // Télécharger avec suivi du progrès
            var downloadTask = storageRef.GetBytesAsync(0);
            
            downloadTask.Progress += (sender, progress) =>
            {
                if (progress.TotalByteCount > 0)
                {
                    float percentage = (float)progress.BytesTransferred / progress.TotalByteCount;
                    OnDownloadProgress?.Invoke(downloadUrl, percentage);
                }
            };
            
            return await downloadTask;
        }
        
        // Gestion du cache local
        private async Task CacheAssetAsync(string url, byte[] data)
        {
            // Cache mémoire
            memoryCache[url] = data;
            
            // Vérifier la taille du cache et nettoyer si nécessaire
            await CleanCacheIfNeededAsync();
            
            // Cache disque (optionnel pour la persistance)
            await SaveToDiskCacheAsync(url, data);
        }
        
        private async Task CleanCacheIfNeededAsync()
        {
            long currentCacheSize = 0;
            foreach (var data in memoryCache.Values)
            {
                currentCacheSize += data.Length;
            }
            
            if (currentCacheSize > maxCacheSize)
            {
                // Supprimer les assets les moins récemment utilisés
                // Implémentation LRU simplifiée
                var keysToRemove = new List<string>();
                long sizeToRemove = currentCacheSize - (maxCacheSize * 0.8f); // Nettoyer jusqu'à 80% de la capacité
                
                foreach (var kvp in memoryCache)
                {
                    keysToRemove.Add(kvp.Key);
                    sizeToRemove -= kvp.Value.Length;
                    
                    if (sizeToRemove <= 0) break;
                }
                
                foreach (var key in keysToRemove)
                {
                    memoryCache.Remove(key);
                }
                
                Debug.Log($"Cache nettoyé: {keysToRemove.Count} assets supprimés");
            }
            
            await Task.CompletedTask;
        }
        
        private async Task SaveToDiskCacheAsync(string url, byte[] data)
        {
            try
            {
                string fileName = System.Convert.ToBase64String(System.Text.Encoding.UTF8.GetBytes(url));
                string filePath = Path.Combine(Application.persistentDataPath, "AssetCache", fileName);
                
                Directory.CreateDirectory(Path.GetDirectoryName(filePath));
                await File.WriteAllBytesAsync(filePath, data);
            }
            catch (System.Exception ex)
            {
                Debug.LogWarning($"Impossible de sauvegarder en cache disque: {ex.Message}");
            }
        }
        
        // Téléchargement par lot pour optimiser les performances
        public async Task<Dictionary<string, byte[]>> DownloadMultipleAssetsAsync(List<string> urls)
        {
            var results = new Dictionary<string, byte[]>();
            var tasks = new List<Task>();
            
            foreach (var url in urls)
            {
                tasks.Add(Task.Run(async () =>
                {
                    var data = await DownloadAssetAsync(url);
                    if (data != null)
                    {
                        lock (results)
                        {
                            results[url] = data;
                        }
                    }
                }));
                
                // Limiter le nombre de téléchargements simultanés
                if (tasks.Count >= maxConcurrentDownloads)
                {
                    await Task.WhenAny(tasks);
                    tasks.RemoveAll(t => t.IsCompleted);
                }
            }
            
            await Task.WhenAll(tasks);
            return results;
        }
        
        private string GetContentType(string fileName)
        {
            string extension = Path.GetExtension(fileName).ToLower();
            
            switch (extension)
            {
                case ".png": return "image/png";
                case ".jpg":
                case ".jpeg": return "image/jpeg";
                case ".fbx": return "application/octet-stream";
                case ".obj": return "application/octet-stream";
                case ".mtl": return "text/plain";
                default: return "application/octet-stream";
            }
        }
        
        private class DownloadRequest
        {
            public string Url { get; set; }
            public TaskCompletionSource<byte[]> TaskSource { get; set; }
        }
    }
}
```

### 3.5 Remote Config et A/B Testing

Firebase Remote Config permet de modifier les paramètres de Brawl Anything en temps réel sans mise à jour de l'application. Cette fonctionnalité est cruciale pour l'équilibrage du jeu, l'activation de nouvelles fonctionnalités, et les tests A/B.

```csharp
// Gestionnaire Remote Config pour Brawl Anything
using Firebase.RemoteConfig;
using Firebase.Extensions;
using UnityEngine;
using System.Threading.Tasks;
using System.Collections.Generic;
using BrawlAnything.Core;

namespace BrawlAnything.Configuration
{
    public class RemoteConfigManager : MonoBehaviour
    {
        [Header("Configuration Remote Config")]
        [SerializeField] private bool enableDeveloperMode = false;
        [SerializeField] private int fetchTimeoutSeconds = 60;
        [SerializeField] private int minimumFetchIntervalHours = 1;
        
        private FirebaseRemoteConfig remoteConfig;
        private Dictionary<string, object> defaultValues;
        
        // Configuration de jeu
        public float CombatDuration => remoteConfig.GetValue("combat_duration").DoubleValue;
        public int MaxPlayersPerMatch => (int)remoteConfig.GetValue("max_players_per_match").DoubleValue;
        public bool CharacterGenerationEnabled => remoteConfig.GetValue("character_generation_enabled").BooleanValue;
        public bool MaintenanceMode => remoteConfig.GetValue("maintenance_mode").BooleanValue;
        public string GameVersion => remoteConfig.GetValue("game_version").StringValue;
        
        // Équilibrage des personnages
        public float BaseCharacterHealth => remoteConfig.GetValue("base_character_health").DoubleValue;
        public float BaseAttackPower => remoteConfig.GetValue("base_attack_power").DoubleValue;
        public float ExperienceMultiplier => remoteConfig.GetValue("experience_multiplier").DoubleValue;
        
        // Événements
        public event System.Action OnConfigUpdated;
        public event System.Action<string> OnConfigError;
        
        private static RemoteConfigManager instance;
        public static RemoteConfigManager Instance => instance;
        
        void Awake()
        {
            if (instance == null)
            {
                instance = this;
                DontDestroyOnLoad(gameObject);
                InitializeRemoteConfig();
            }
            else
            {
                Destroy(gameObject);
            }
        }
        
        private async void InitializeRemoteConfig()
        {
            remoteConfig = FirebaseRemoteConfig.DefaultInstance;
            
            // Définir les valeurs par défaut
            SetupDefaultValues();
            
            // Configurer les paramètres
            var configSettings = new ConfigSettings
            {
                MinimumFetchInternalInMilliseconds = (ulong)(minimumFetchIntervalHours * 3600000),
                FetchTimeoutInMilliseconds = (ulong)(fetchTimeoutSeconds * 1000)
            };
            
            if (enableDeveloperMode)
            {
                configSettings.MinimumFetchInternalInMilliseconds = 0; // Pas de cache en mode développeur
            }
            
            await remoteConfig.SetConfigSettingsAsync(configSettings);
            await remoteConfig.SetDefaultsAsync(defaultValues);
            
            // Fetch initial
            await FetchAndActivateAsync();
            
            Debug.Log("Remote Config initialisé");
        }
        
        private void SetupDefaultValues()
        {
            defaultValues = new Dictionary<string, object>
            {
                // Configuration générale
                {"game_version", "1.0.0"},
                {"maintenance_mode", false},
                {"character_generation_enabled", true},
                
                // Configuration de combat
                {"combat_duration", 180.0}, // 3 minutes
                {"max_players_per_match", 4},
                {"max_rounds_per_match", 3},
                
                // Équilibrage des personnages
                {"base_character_health", 100.0},
                {"base_attack_power", 25.0},
                {"base_defense_power", 15.0},
                {"base_speed", 5.0},
                
                // Système d'expérience
                {"experience_multiplier", 1.0},
                {"level_up_experience_base", 100},
                {"level_up_experience_multiplier", 1.5},
                
                // Économie du jeu
                {"daily_login_bonus", 50},
                {"match_win_bonus", 100},
                {"match_participation_bonus", 25},
                
                // Fonctionnalités
                {"enable_ar_mode", true},
                {"enable_multiplayer", true},
                {"enable_character_marketplace", false},
                
                // A/B Testing
                {"ui_theme", "default"},
                {"tutorial_version", "v1"},
                {"onboarding_flow", "standard"}
            };
        }
        
        public async Task<bool> FetchAndActivateAsync()
        {
            try
            {
                Debug.Log("Récupération de la configuration distante...");
                
                await remoteConfig.FetchAsync();
                bool activated = await remoteConfig.ActivateAsync();
                
                if (activated)
                {
                    Debug.Log("Configuration distante activée");
                    OnConfigUpdated?.Invoke();
                    
                    // Vérifier le mode maintenance
                    if (MaintenanceMode)
                    {
                        GameEvents.TriggerMaintenanceMode(true);
                    }
                    
                    // Logger les valeurs importantes
                    LogConfigValues();
                    
                    return true;
                }
                else
                {
                    Debug.Log("Aucune nouvelle configuration disponible");
                    return false;
                }
            }
            catch (System.Exception ex)
            {
                string errorMessage = $"Erreur Remote Config: {ex.Message}";
                Debug.LogError(errorMessage);
                OnConfigError?.Invoke(errorMessage);
                return false;
            }
        }
        
        private void LogConfigValues()
        {
            Debug.Log($"Configuration active:");
            Debug.Log($"- Version du jeu: {GameVersion}");
            Debug.Log($"- Mode maintenance: {MaintenanceMode}");
            Debug.Log($"- Durée de combat: {CombatDuration}s");
            Debug.Log($"- Joueurs max par match: {MaxPlayersPerMatch}");
            Debug.Log($"- Génération de personnages: {CharacterGenerationEnabled}");
        }
        
        // Méthodes pour accéder aux valeurs de configuration
        public T GetConfigValue<T>(string key, T defaultValue = default(T))
        {
            try
            {
                var configValue = remoteConfig.GetValue(key);
                
                if (typeof(T) == typeof(bool))
                {
                    return (T)(object)configValue.BooleanValue;
                }
                else if (typeof(T) == typeof(int))
                {
                    return (T)(object)(int)configValue.DoubleValue;
                }
                else if (typeof(T) == typeof(float))
                {
                    return (T)(object)(float)configValue.DoubleValue;
                }
                else if (typeof(T) == typeof(double))
                {
                    return (T)(object)configValue.DoubleValue;
                }
                else if (typeof(T) == typeof(string))
                {
                    return (T)(object)configValue.StringValue;
                }
                
                return defaultValue;
            }
            catch (System.Exception ex)
            {
                Debug.LogWarning($"Erreur récupération config {key}: {ex.Message}");
                return defaultValue;
            }
        }
        
        // Configuration spécifique pour l'équilibrage
        public CharacterBalanceConfig GetCharacterBalanceConfig()
        {
            return new CharacterBalanceConfig
            {
                BaseHealth = (float)BaseCharacterHealth,
                BaseAttack = (float)BaseAttackPower,
                BaseDefense = GetConfigValue<float>("base_defense_power", 15f),
                BaseSpeed = GetConfigValue<float>("base_speed", 5f),
                HealthMultiplier = GetConfigValue<float>("health_multiplier", 1f),
                AttackMultiplier = GetConfigValue<float>("attack_multiplier", 1f),
                DefenseMultiplier = GetConfigValue<float>("defense_multiplier", 1f),
                SpeedMultiplier = GetConfigValue<float>("speed_multiplier", 1f)
            };
        }
        
        // Configuration pour les tests A/B
        public string GetABTestVariant(string testName)
        {
            return GetConfigValue<string>($"ab_test_{testName}", "control");
        }
        
        public bool IsFeatureEnabled(string featureName)
        {
            return GetConfigValue<bool>($"feature_{featureName}", false);
        }
        
        // Mise à jour périodique de la configuration
        public async void StartPeriodicFetch(int intervalMinutes = 30)
        {
            while (true)
            {
                await Task.Delay(intervalMinutes * 60 * 1000);
                await FetchAndActivateAsync();
            }
        }
    }
    
    [System.Serializable]
    public class CharacterBalanceConfig
    {
        public float BaseHealth;
        public float BaseAttack;
        public float BaseDefense;
        public float BaseSpeed;
        public float HealthMultiplier;
        public float AttackMultiplier;
        public float DefenseMultiplier;
        public float SpeedMultiplier;
    }
}
```

### 3.6 Analytics et Crash Reporting

Firebase Analytics et Crashlytics fournissent des insights essentiels sur le comportement des joueurs et la stabilité de l'application. Cette section couvre l'implémentation du tracking d'événements, l'analyse des performances, et la gestion des crashes.

```csharp
// Gestionnaire Analytics et Crashlytics pour Brawl Anything
using Firebase.Analytics;
using Firebase.Crashlytics;
using UnityEngine;
using System.Collections.Generic;
using BrawlAnything.Core;

namespace BrawlAnything.Analytics
{
    public class AnalyticsManager : MonoBehaviour
    {
        [Header("Configuration Analytics")]
        [SerializeField] private bool enableAnalytics = true;
        [SerializeField] private bool enableCrashlytics = true;
        [SerializeField] private bool enableDebugLogging = false;
        
        private static AnalyticsManager instance;
        public static AnalyticsManager Instance => instance;
        
        void Awake()
        {
            if (instance == null)
            {
                instance = this;
                DontDestroyOnLoad(gameObject);
                InitializeAnalytics();
            }
            else
            {
                Destroy(gameObject);
            }
        }
        
        private void InitializeAnalytics()
        {
            if (enableAnalytics)
            {
                FirebaseAnalytics.SetAnalyticsCollectionEnabled(true);
                FirebaseAnalytics.SetUserId(SystemInfo.deviceUniqueIdentifier);
                
                // Propriétés utilisateur par défaut
                FirebaseAnalytics.SetUserProperty("device_model", SystemInfo.deviceModel);
                FirebaseAnalytics.SetUserProperty("operating_system", SystemInfo.operatingSystem);
                FirebaseAnalytics.SetUserProperty("graphics_device", SystemInfo.graphicsDeviceName);
            }
            
            if (enableCrashlytics)
            {
                Crashlytics.SetCrashlyticsCollectionEnabled(true);
                Crashlytics.SetUserId(SystemInfo.deviceUniqueIdentifier);
                
                // Informations de contexte
                Crashlytics.SetCustomKey("device_model", SystemInfo.deviceModel);
                Crashlytics.SetCustomKey("unity_version", Application.unityVersion);
                Crashlytics.SetCustomKey("app_version", Application.version);
            }
            
            Debug.Log("Analytics et Crashlytics initialisés");
        }
        
        // Événements de jeu
        public void LogGameEvent(string eventName, Dictionary<string, object> parameters = null)
        {
            if (!enableAnalytics) return;
            
            try
            {
                if (parameters != null && parameters.Count > 0)
                {
                    var analyticsParams = ConvertToAnalyticsParameters(parameters);
                    FirebaseAnalytics.LogEvent(eventName, analyticsParams);
                }
                else
                {
                    FirebaseAnalytics.LogEvent(eventName);
                }
                
                if (enableDebugLogging)
                {
                    Debug.Log($"Analytics Event: {eventName}");
                }
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur logging analytics: {ex.Message}");
            }
        }
        
        // Événements spécifiques à Brawl Anything
        public void LogUserSignIn(string method, bool isNewUser)
        {
            LogGameEvent("login", new Dictionary<string, object>
            {
                {"method", method},
                {"is_new_user", isNewUser}
            });
        }
        
        public void LogCharacterCreated(string characterType, string sourceObject)
        {
            LogGameEvent("character_created", new Dictionary<string, object>
            {
                {"character_type", characterType},
                {"source_object", sourceObject},
                {"creation_method", "ai_generation"}
            });
        }
        
        public void LogCombatStarted(int playerCount, string gameMode)
        {
            LogGameEvent("combat_started", new Dictionary<string, object>
            {
                {"player_count", playerCount},
                {"game_mode", gameMode}
            });
        }
        
        public void LogCombatEnded(string result, float duration, int playerCount)
        {
            LogGameEvent("combat_ended", new Dictionary<string, object>
            {
                {"result", result},
                {"duration_seconds", duration},
                {"player_count", playerCount}
            });
        }
        
        public void LogLevelUp(int newLevel, int experience)
        {
            LogGameEvent(FirebaseAnalytics.EventLevelUp, new Dictionary<string, object>
            {
                {FirebaseAnalytics.ParameterLevel, newLevel},
                {"total_experience", experience}
            });
        }
        
        public void LogPurchase(string itemId, string currency, double value)
        {
            LogGameEvent(FirebaseAnalytics.EventPurchase, new Dictionary<string, object>
            {
                {FirebaseAnalytics.ParameterItemId, itemId},
                {FirebaseAnalytics.ParameterCurrency, currency},
                {FirebaseAnalytics.ParameterValue, value}
            });
        }
        
        public void LogARSessionStarted(bool isSupported)
        {
            LogGameEvent("ar_session_started", new Dictionary<string, object>
            {
                {"ar_supported", isSupported},
                {"device_model", SystemInfo.deviceModel}
            });
        }
        
        public void LogPerformanceMetrics(float fps, float memoryUsage, float batteryLevel)
        {
            LogGameEvent("performance_metrics", new Dictionary<string, object>
            {
                {"fps", fps},
                {"memory_usage_mb", memoryUsage},
                {"battery_level", batteryLevel}
            });
        }
        
        // Gestion des erreurs et crashes
        public void LogError(string context, string errorMessage, bool isFatal = false)
        {
            if (enableCrashlytics)
            {
                Crashlytics.Log($"[{context}] {errorMessage}");
                
                if (isFatal)
                {
                    Crashlytics.LogException(new System.Exception($"{context}: {errorMessage}"));
                }
            }
            
            LogGameEvent("error_occurred", new Dictionary<string, object>
            {
                {"context", context},
                {"error_type", isFatal ? "fatal" : "non_fatal"},
                {"error_message", errorMessage}
            });
        }
        
        public void LogException(System.Exception exception, string context = "")
        {
            if (enableCrashlytics)
            {
                if (!string.IsNullOrEmpty(context))
                {
                    Crashlytics.SetCustomKey("error_context", context);
                }
                
                Crashlytics.LogException(exception);
            }
            
            LogGameEvent("exception_occurred", new Dictionary<string, object>
            {
                {"exception_type", exception.GetType().Name},
                {"context", context},
                {"stack_trace", exception.StackTrace?.Substring(0, Mathf.Min(500, exception.StackTrace.Length))}
            });
        }
        
        // Propriétés utilisateur
        public void SetUserProperty(string name, string value)
        {
            if (enableAnalytics)
            {
                FirebaseAnalytics.SetUserProperty(name, value);
            }
        }
        
        public void SetUserLevel(int level)
        {
            SetUserProperty("user_level", level.ToString());
            
            if (enableCrashlytics)
            {
                Crashlytics.SetCustomKey("user_level", level);
            }
        }
        
        public void SetUserExperience(int experience)
        {
            SetUserProperty("user_experience", experience.ToString());
        }
        
        // Conversion des paramètres
        private Parameter[] ConvertToAnalyticsParameters(Dictionary<string, object> parameters)
        {
            var analyticsParams = new Parameter[parameters.Count];
            int index = 0;
            
            foreach (var kvp in parameters)
            {
                if (kvp.Value is string stringValue)
                {
                    analyticsParams[index] = new Parameter(kvp.Key, stringValue);
                }
                else if (kvp.Value is int intValue)
                {
                    analyticsParams[index] = new Parameter(kvp.Key, intValue);
                }
                else if (kvp.Value is long longValue)
                {
                    analyticsParams[index] = new Parameter(kvp.Key, longValue);
                }
                else if (kvp.Value is float floatValue)
                {
                    analyticsParams[index] = new Parameter(kvp.Key, floatValue);
                }
                else if (kvp.Value is double doubleValue)
                {
                    analyticsParams[index] = new Parameter(kvp.Key, doubleValue);
                }
                else if (kvp.Value is bool boolValue)
                {
                    analyticsParams[index] = new Parameter(kvp.Key, boolValue ? "true" : "false");
                }
                else
                {
                    analyticsParams[index] = new Parameter(kvp.Key, kvp.Value?.ToString() ?? "null");
                }
                
                index++;
            }
            
            return analyticsParams;
        }
        
        // Monitoring automatique des performances
        void Start()
        {
            if (enableAnalytics)
            {
                InvokeRepeating(nameof(LogPerformanceMetricsAutomatically), 60f, 60f); // Toutes les minutes
            }
        }
        
        private void LogPerformanceMetricsAutomatically()
        {
            float fps = 1f / Time.deltaTime;
            float memoryUsage = (System.GC.GetTotalMemory(false) / 1024f / 1024f); // MB
            float batteryLevel = SystemInfo.batteryLevel;
            
            LogPerformanceMetrics(fps, memoryUsage, batteryLevel);
        }
    }
}
```

## Ressources et Références

### Documentation Officielle Firebase
1. [Firebase Unity SDK](https://firebase.google.com/docs/unity/setup) - Configuration et installation
2. [Firebase Authentication](https://firebase.google.com/docs/auth/unity/start) - Guide d'authentification Unity
3. [Cloud Firestore](https://firebase.google.com/docs/firestore/quickstart) - Base de données temps réel
4. [Firebase Storage](https://firebase.google.com/docs/storage/unity/start) - Stockage cloud
5. [Remote Config](https://firebase.google.com/docs/remote-config/unity/use-config) - Configuration à distance
6. [Firebase Analytics](https://firebase.google.com/docs/analytics/unity/start) - Analytics et événements

### Guides et Tutoriels
- Firebase Console : Interface de gestion des projets
- Firebase CLI : Outils en ligne de commande
- Firebase Emulator Suite : Tests locaux
- Firebase Extensions : Fonctionnalités pré-construites

### Bonnes Pratiques
- **Sécurité** : Toujours utiliser les règles de sécurité appropriées
- **Performance** : Optimiser les requêtes Firestore et la taille du cache
- **Coûts** : Surveiller l'utilisation pour éviter les dépassements
- **Monitoring** : Utiliser Analytics et Crashlytics pour le suivi

### Outils Complémentaires
- **Firebase Admin SDK** : Gestion côté serveur
- **Firebase Functions** : Code backend serverless
- **Firebase Hosting** : Hébergement web
- **Firebase Test Lab** : Tests automatisés sur appareils réels

Cette documentation Firebase complète fournit tous les éléments nécessaires pour intégrer efficacement Firebase dans Brawl Anything, de la configuration initiale aux fonctionnalités avancées comme l'analytics et le monitoring des performances.

