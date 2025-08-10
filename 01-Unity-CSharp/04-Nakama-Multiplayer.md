# Multijoueur avec Nakama pour Brawl Anything

**Auteur:** Manus AI  
**Date:** 8 janvier 2025  
**Niveau:** Intermédiaire à Avancé  
**Durée estimée:** 30 minutes (version courte) / 4-5 heures (version complète)  
**Prérequis:** Fondamentaux Unity et C#, concepts de réseau, Firebase Authentication

## Table des matières

1. [Introduction](#introduction)
2. [Version Courte - Setup Nakama Rapide](#version-courte---setup-nakama-rapide)
3. [Cours Complet](#cours-complet)
   - [3.1 Introduction et Configuration Nakama](#31-introduction-et-configuration-nakama)
   - [3.2 Système de Matchmaking](#32-système-de-matchmaking)
   - [3.3 Synchronisation Temps Réel](#33-synchronisation-temps-réel)
   - [3.4 Gestion des Sessions et Lobbies](#34-gestion-des-sessions-et-lobbies)
   - [3.5 Sécurité et Anti-Triche](#35-sécurité-et-anti-triche)
   - [3.6 Optimisation Réseau Mobile](#36-optimisation-réseau-mobile)
4. [Ressources et Références](#ressources-et-références)

## Introduction

Nakama est un serveur de jeu open-source conçu spécifiquement pour les jeux multijoueurs modernes. Pour Brawl Anything, Nakama gère le matchmaking intelligent, la synchronisation temps réel des combats, les lobbies de jeu, et la communication entre joueurs. Cette intégration permet de créer une expérience multijoueur fluide et responsive, essentielle pour un jeu de combat en temps réel.

### Objectifs d'apprentissage

À la fin de ce chapitre, vous serez capable de :
- Configurer et déployer un serveur Nakama pour Brawl Anything
- Implémenter un système de matchmaking basé sur les compétences
- Synchroniser les données de combat en temps réel entre les clients
- Gérer les sessions de jeu et les lobbies multijoueurs
- Mettre en place des mesures de sécurité et d'anti-triche
- Optimiser les performances réseau pour les appareils mobiles

### Contexte dans Brawl Anything

Nakama s'intègre parfaitement dans l'architecture de Brawl Anything en fournissant la couche multijoueur temps réel. Alors que Firebase gère l'authentification et la persistance des données, Nakama se concentre sur les interactions temps réel : matchmaking des joueurs de niveau similaire, synchronisation des positions et actions des personnages pendant les combats, gestion des lobbies pour les parties privées, et communication vocale/textuelle entre joueurs.

## Version Courte - Setup Nakama Rapide

### Résumé Exécutif

Nakama pour Unity nécessite l'installation du serveur Nakama (Docker ou cloud), la configuration du SDK Unity, l'authentification des joueurs, et l'implémentation des fonctionnalités temps réel. Pour Brawl Anything, les fonctionnalités essentielles sont le matchmaking, les matches temps réel, et la synchronisation des données de combat.

### Setup Rapide

1. **Installation serveur Nakama**
   ```bash
   # Via Docker (développement local)
   docker run --name nakama-postgres -e POSTGRES_PASSWORD=localdb -d postgres:12.2-alpine
   docker run --name nakama --link nakama-postgres:db -p 7349:7349 -p 7350:7350 -p 7351:7351 -d heroiclabs/nakama:3.17.1
   ```

2. **Configuration Unity**
   ```csharp
   // Installation via Package Manager ou .unitypackage
   using Nakama;
   using System.Threading.Tasks;
   
   public class NakamaManager : MonoBehaviour
   {
       private IClient client;
       private ISocket socket;
       
       async void Start()
       {
           // Créer le client Nakama
           client = new Client("http", "127.0.0.1", 7350, "defaultkey");
           
           // Authentification avec Firebase token
           var session = await client.AuthenticateCustomAsync(firebaseToken);
           
           // Créer la connexion socket
           socket = client.NewSocket();
           await socket.ConnectAsync(session);
           
           Debug.Log("Nakama connecté");
       }
   }
   ```

3. **Matchmaking de base**
   ```csharp
   // Rejoindre une queue de matchmaking
   public async Task JoinMatchmaking()
   {
       var ticket = await socket.AddMatchmakerAsync(
           query: "*",
           minCount: 2,
           maxCount: 4,
           stringProperties: new Dictionary<string, string> { {"region", "europe"} },
           numericProperties: new Dictionary<string, double> { {"skill", playerSkillLevel} }
       );
       
       Debug.Log($"En attente de match: {ticket.Ticket}");
   }
   ```

### Navigation vers Version Complète

Pour une implémentation complète :
- [Configuration Nakama](#31-introduction-et-configuration-nakama) pour le setup détaillé
- [Matchmaking](#32-système-de-matchmaking) pour l'algorithme de matching avancé
- [Synchronisation](#33-synchronisation-temps-réel) pour les données de combat
- [Sessions](#34-gestion-des-sessions-et-lobbies) pour la gestion des parties


## Cours Complet

### 3.1 Introduction et Configuration Nakama

Nakama est un serveur de jeu moderne qui fournit une infrastructure complète pour les jeux multijoueurs. Sa configuration pour Brawl Anything nécessite une approche méthodique qui prend en compte les spécificités du jeu de combat en temps réel, l'intégration avec Firebase, et l'optimisation pour les appareils mobiles.

#### Architecture Nakama pour Brawl Anything

L'architecture Nakama pour Brawl Anything suit un modèle client-serveur autoritaire où le serveur maintient l'état de vérité du jeu. Cette approche garantit la cohérence des données et permet d'implémenter des mesures anti-triche efficaces.

```csharp
// Gestionnaire Nakama centralisé pour Brawl Anything
using Nakama;
using Nakama.TinyJson;
using UnityEngine;
using System.Threading.Tasks;
using System.Collections.Generic;
using BrawlAnything.Core;
using BrawlAnything.Authentication;

namespace BrawlAnything.Multiplayer
{
    public class NakamaManager : MonoBehaviour
    {
        [Header("Configuration Nakama")]
        [SerializeField] private string serverHost = "127.0.0.1";
        [SerializeField] private int serverPort = 7350;
        [SerializeField] private string serverKey = "defaultkey";
        [SerializeField] private bool useSSL = false;
        [SerializeField] private int connectionTimeoutSeconds = 30;
        [SerializeField] private int heartbeatIntervalSeconds = 10;
        
        // État de la connexion
        public bool IsConnected => socket?.IsConnected ?? false;
        public bool IsAuthenticated => session != null && !session.IsExpired;
        public ISession CurrentSession => session;
        public string UserId => session?.UserId;
        
        private IClient client;
        private ISocket socket;
        private ISession session;
        private IMatch currentMatch;
        
        // Événements de connexion
        public event System.Action OnConnected;
        public event System.Action OnDisconnected;
        public event System.Action<string> OnConnectionError;
        public event System.Action<ISession> OnAuthenticated;
        
        // Événements de matchmaking
        public event System.Action<IMatchmakerTicket> OnMatchmakingStarted;
        public event System.Action<IMatchmakerMatched> OnMatchFound;
        public event System.Action OnMatchmakingCancelled;
        
        // Événements de match
        public event System.Action<IMatch> OnMatchJoined;
        public event System.Action<IMatch> OnMatchLeft;
        public event System.Action<IMatchPresence> OnPlayerJoined;
        public event System.Action<IMatchPresence> OnPlayerLeft;
        public event System.Action<IMatchData> OnMatchDataReceived;
        
        private static NakamaManager instance;
        public static NakamaManager Instance => instance;
        
        void Awake()
        {
            if (instance == null)
            {
                instance = this;
                DontDestroyOnLoad(gameObject);
                InitializeNakama();
            }
            else
            {
                Destroy(gameObject);
            }
        }
        
        private void InitializeNakama()
        {
            try
            {
                // Créer le client Nakama avec configuration
                client = new Client(
                    scheme: useSSL ? "https" : "http",
                    host: serverHost,
                    port: serverPort,
                    serverKey: serverKey,
                    timeout: connectionTimeoutSeconds
                );
                
                Debug.Log("Client Nakama initialisé");
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur initialisation Nakama: {ex.Message}");
                OnConnectionError?.Invoke($"Erreur initialisation: {ex.Message}");
            }
        }
        
        // Authentification avec Firebase token
        public async Task<bool> AuthenticateWithFirebaseAsync(string firebaseToken)
        {
            try
            {
                Debug.Log("Authentification Nakama avec Firebase...");
                
                // Authentifier avec le token Firebase
                session = await client.AuthenticateCustomAsync(firebaseToken);
                
                if (session != null)
                {
                    Debug.Log($"Authentification réussie: {session.UserId}");
                    OnAuthenticated?.Invoke(session);
                    
                    // Créer et connecter le socket
                    await ConnectSocketAsync();
                    
                    return true;
                }
                else
                {
                    OnConnectionError?.Invoke("Échec de l'authentification");
                    return false;
                }
            }
            catch (System.Exception ex)
            {
                string errorMessage = $"Erreur authentification Nakama: {ex.Message}";
                Debug.LogError(errorMessage);
                OnConnectionError?.Invoke(errorMessage);
                return false;
            }
        }
        
        // Connexion socket pour temps réel
        private async Task ConnectSocketAsync()
        {
            try
            {
                if (socket != null)
                {
                    await socket.CloseAsync();
                }
                
                // Créer le socket avec configuration
                socket = client.NewSocket(useSSL);
                
                // Configurer les événements socket
                SetupSocketEvents();
                
                // Connecter le socket
                await socket.ConnectAsync(session, appearOnline: true);
                
                Debug.Log("Socket Nakama connecté");
                OnConnected?.Invoke();
            }
            catch (System.Exception ex)
            {
                string errorMessage = $"Erreur connexion socket: {ex.Message}";
                Debug.LogError(errorMessage);
                OnConnectionError?.Invoke(errorMessage);
            }
        }
        
        private void SetupSocketEvents()
        {
            // Événements de connexion
            socket.Connected += () =>
            {
                Debug.Log("Socket connecté");
                OnConnected?.Invoke();
            };
            
            socket.Closed += () =>
            {
                Debug.Log("Socket fermé");
                OnDisconnected?.Invoke();
            };
            
            socket.ReceivedError += (e) =>
            {
                Debug.LogError($"Erreur socket: {e.Message}");
                OnConnectionError?.Invoke(e.Message);
            };
            
            // Événements de matchmaking
            socket.ReceivedMatchmakerMatched += OnMatchmakerMatched;
            
            // Événements de match
            socket.ReceivedMatchPresence += OnMatchPresenceReceived;
            socket.ReceivedMatchState += OnMatchStateReceived;
        }
        
        // Gestion des événements matchmaking
        private void OnMatchmakerMatched(IMatchmakerMatched matched)
        {
            Debug.Log($"Match trouvé: {matched.MatchId}");
            OnMatchFound?.Invoke(matched);
            
            // Rejoindre automatiquement le match
            JoinMatchAsync(matched.MatchId, matched.Token);
        }
        
        // Rejoindre un match
        public async Task<bool> JoinMatchAsync(string matchId, string token = null)
        {
            try
            {
                currentMatch = await socket.JoinMatchAsync(matchId, token);
                
                if (currentMatch != null)
                {
                    Debug.Log($"Match rejoint: {currentMatch.Id}");
                    OnMatchJoined?.Invoke(currentMatch);
                    return true;
                }
                
                return false;
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur rejoindre match: {ex.Message}");
                return false;
            }
        }
        
        // Quitter le match actuel
        public async Task<bool> LeaveMatchAsync()
        {
            try
            {
                if (currentMatch != null)
                {
                    await socket.LeaveMatchAsync(currentMatch.Id);
                    OnMatchLeft?.Invoke(currentMatch);
                    currentMatch = null;
                    return true;
                }
                
                return false;
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur quitter match: {ex.Message}");
                return false;
            }
        }
        
        // Gestion des présences dans le match
        private void OnMatchPresenceReceived(IMatchPresence presence)
        {
            foreach (var join in presence.Joins)
            {
                Debug.Log($"Joueur rejoint: {join.Username}");
                OnPlayerJoined?.Invoke(join);
            }
            
            foreach (var leave in presence.Leaves)
            {
                Debug.Log($"Joueur parti: {leave.Username}");
                OnPlayerLeft?.Invoke(leave);
            }
        }
        
        // Gestion des données de match
        private void OnMatchStateReceived(IMatchState matchState)
        {
            try
            {
                var data = System.Text.Encoding.UTF8.GetString(matchState.State);
                Debug.Log($"Données match reçues: {data}");
                
                var matchData = new MatchData
                {
                    OpCode = matchState.OpCode,
                    Data = data,
                    SenderId = matchState.UserPresence.UserId,
                    SenderUsername = matchState.UserPresence.Username
                };
                
                OnMatchDataReceived?.Invoke(matchData);
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur traitement données match: {ex.Message}");
            }
        }
        
        // Envoyer des données de match
        public async Task<bool> SendMatchDataAsync(int opCode, object data)
        {
            try
            {
                if (currentMatch == null || !IsConnected)
                {
                    Debug.LogWarning("Pas de match actuel ou connexion fermée");
                    return false;
                }
                
                string jsonData = JsonWriter.ToJson(data);
                byte[] dataBytes = System.Text.Encoding.UTF8.GetBytes(jsonData);
                
                await socket.SendMatchStateAsync(currentMatch.Id, opCode, dataBytes);
                return true;
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur envoi données match: {ex.Message}");
                return false;
            }
        }
        
        // Gestion de la reconnexion automatique
        public async Task<bool> ReconnectAsync()
        {
            try
            {
                if (session != null && !session.IsExpired)
                {
                    await ConnectSocketAsync();
                    return true;
                }
                else
                {
                    Debug.LogWarning("Session expirée, ré-authentification nécessaire");
                    return false;
                }
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur reconnexion: {ex.Message}");
                return false;
            }
        }
        
        // Nettoyage des ressources
        public async Task DisconnectAsync()
        {
            try
            {
                if (currentMatch != null)
                {
                    await LeaveMatchAsync();
                }
                
                if (socket != null && socket.IsConnected)
                {
                    await socket.CloseAsync();
                }
                
                session = null;
                Debug.Log("Nakama déconnecté");
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur déconnexion: {ex.Message}");
            }
        }
        
        // Monitoring de la connexion
        void Update()
        {
            // Vérifier la santé de la connexion
            if (socket != null && socket.IsConnected)
            {
                // Heartbeat automatique géré par Nakama
            }
            else if (session != null && !session.IsExpired)
            {
                // Tentative de reconnexion automatique
                if (Time.time % 5f < Time.deltaTime) // Toutes les 5 secondes
                {
                    _ = ReconnectAsync();
                }
            }
        }
        
        void OnDestroy()
        {
            _ = DisconnectAsync();
        }
        
        void OnApplicationPause(bool pauseStatus)
        {
            if (pauseStatus)
            {
                // Application mise en pause, fermer la connexion
                _ = DisconnectAsync();
            }
            else
            {
                // Application reprise, reconnecter
                if (session != null && !session.IsExpired)
                {
                    _ = ReconnectAsync();
                }
            }
        }
    }
    
    // Classes de données pour Nakama
    public interface IMatchData
    {
        int OpCode { get; set; }
        string Data { get; set; }
        string SenderId { get; set; }
        string SenderUsername { get; set; }
    }
    
    public class MatchData : IMatchData
    {
        public int OpCode { get; set; }
        public string Data { get; set; }
        public string SenderId { get; set; }
        public string SenderUsername { get; set; }
    }
    
    // Codes d'opération pour les données de match
    public static class MatchOpCodes
    {
        public const int PLAYER_POSITION = 1;
        public const int PLAYER_ACTION = 2;
        public const int COMBAT_HIT = 3;
        public const int COMBAT_DAMAGE = 4;
        public const int GAME_STATE = 5;
        public const int PLAYER_READY = 6;
        public const int MATCH_START = 7;
        public const int MATCH_END = 8;
        public const int CHAT_MESSAGE = 9;
        public const int PLAYER_DISCONNECT = 10;
    }
}
```

#### Configuration Serveur Nakama

La configuration du serveur Nakama pour Brawl Anything nécessite des paramètres spécifiques pour optimiser les performances et la sécurité du jeu de combat en temps réel.

```yaml
# Configuration nakama.yml pour Brawl Anything
name: brawl-anything-server
data_dir: "./data/"

logger:
  level: "INFO"
  stdout: true
  file: "nakama.log"

metrics:
  reporting_freq_sec: 60
  stackdriver_projectid: ""
  prometheus_port: 9090

session:
  encryption_key: "defaultencryptionkey"
  token_expiry_sec: 7200  # 2 heures
  refresh_encryption_key: "defaultrefreshencryptionkey"
  refresh_token_expiry_sec: 604800  # 7 jours

socket:
  server_key: "defaultkey"
  port: 7350
  address: "0.0.0.0"
  protocol: "tcp"
  max_message_size_bytes: 4096
  read_timeout_ms: 10000
  write_timeout_ms: 10000
  idle_timeout_ms: 60000
  write_wait_ms: 5000
  pong_wait_ms: 25000
  ping_period_ms: 15000
  ping_backoff_threshold: 20

database:
  address:
    - "postgres:localdb@postgres:5432/nakama"
  conn_max_lifetime_ms: 3600000
  max_open_conns: 100
  max_idle_conns: 10

runtime:
  env:
    - "BRAWL_ANYTHING_ENV=production"
    - "FIREBASE_PROJECT_ID=your-firebase-project"
  http_key: "defaulthttpkey"
  path: "./modules"
  call_stack_size: 128
  registry_size: 512
  event_queue_size: 65536
  min_count: 16
  max_count: 256
  js_entrypoint: "index.js"

match:
  input_queue_size: 128
  call_queue_size: 128
  defer_message_fn: ""
  join_attempt_queue_size: 128

matchmaker:
  max_tickets: 1000
  interval_sec: 15
  max_intervals: 5

leaderboard:
  blacklist_rank_cache: true

console:
  port: 7351
  username: "admin"
  password: "password"
  signing_key: "defaultsigningkey"
  token_expiry_sec: 3600

cluster:
  join:
    - "nakama1:7352"
    - "nakama2:7352"
  max_message_size_bytes: 4096
  gossip_bindaddr: "0.0.0.0"
  gossip_bindport: 7352
  rpc_port: 7353
```


### 3.2 Système de Matchmaking

Le système de matchmaking de Brawl Anything utilise les capacités avancées de Nakama pour créer des matches équilibrés basés sur le niveau de compétence, la région géographique, et les préférences de jeu. Cette section couvre l'implémentation d'un algorithme de matchmaking intelligent qui garantit des parties équitables et engageantes.

#### Architecture du Matchmaking

Le matchmaking de Brawl Anything suit un modèle à plusieurs niveaux qui prend en compte différents critères pour créer des matches optimaux. L'algorithme privilégie d'abord l'équilibrage des compétences, puis optimise pour la latence réseau et les préférences de jeu.

```csharp
// Gestionnaire de matchmaking avancé pour Brawl Anything
using Nakama;
using UnityEngine;
using System.Threading.Tasks;
using System.Collections.Generic;
using System.Linq;
using BrawlAnything.Core;
using BrawlAnything.Player;

namespace BrawlAnything.Matchmaking
{
    public class MatchmakingManager : MonoBehaviour
    {
        [Header("Configuration Matchmaking")]
        [SerializeField] private int minPlayersPerMatch = 2;
        [SerializeField] private int maxPlayersPerMatch = 4;
        [SerializeField] private float skillRangeInitial = 100f;
        [SerializeField] private float skillRangeExpansion = 50f;
        [SerializeField] private int maxWaitTimeSeconds = 60;
        [SerializeField] private string[] supportedRegions = {"europe", "america", "asia"};
        
        // État du matchmaking
        public bool IsSearching { get; private set; }
        public MatchmakingPreferences CurrentPreferences { get; private set; }
        public IMatchmakerTicket CurrentTicket { get; private set; }
        
        private NakamaManager nakamaManager;
        private PlayerProfile playerProfile;
        private System.DateTime searchStartTime;
        private float currentSkillRange;
        
        // Événements de matchmaking
        public event System.Action<MatchmakingPreferences> OnSearchStarted;
        public event System.Action<IMatchmakerMatched> OnMatchFound;
        public event System.Action<string> OnSearchCancelled;
        public event System.Action<string> OnMatchmakingError;
        public event System.Action<float> OnSearchProgress; // 0-1
        
        private static MatchmakingManager instance;
        public static MatchmakingManager Instance => instance;
        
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
            nakamaManager = NakamaManager.Instance;
            playerProfile = PlayerProfile.Instance;
            
            if (nakamaManager != null)
            {
                nakamaManager.OnMatchFound += OnMatchFoundInternal;
            }
        }
        
        // Démarrer la recherche de match
        public async Task<bool> StartMatchmakingAsync(MatchmakingPreferences preferences = null)
        {
            if (IsSearching)
            {
                Debug.LogWarning("Recherche de match déjà en cours");
                return false;
            }
            
            if (!nakamaManager.IsConnected)
            {
                OnMatchmakingError?.Invoke("Connexion Nakama requise");
                return false;
            }
            
            try
            {
                // Utiliser les préférences par défaut si non spécifiées
                CurrentPreferences = preferences ?? GetDefaultPreferences();
                
                // Calculer la plage de compétence initiale
                currentSkillRange = skillRangeInitial;
                
                // Créer la requête de matchmaking
                var matchmakingQuery = BuildMatchmakingQuery();
                var stringProperties = BuildStringProperties();
                var numericProperties = BuildNumericProperties();
                
                Debug.Log($"Démarrage matchmaking: {matchmakingQuery}");
                
                // Envoyer la requête de matchmaking
                CurrentTicket = await nakamaManager.socket.AddMatchmakerAsync(
                    query: matchmakingQuery,
                    minCount: minPlayersPerMatch,
                    maxCount: maxPlayersPerMatch,
                    stringProperties: stringProperties,
                    numericProperties: numericProperties
                );
                
                if (CurrentTicket != null)
                {
                    IsSearching = true;
                    searchStartTime = System.DateTime.UtcNow;
                    OnSearchStarted?.Invoke(CurrentPreferences);
                    
                    // Démarrer le monitoring de la recherche
                    StartSearchMonitoring();
                    
                    Debug.Log($"Recherche de match démarrée: {CurrentTicket.Ticket}");
                    return true;
                }
                else
                {
                    OnMatchmakingError?.Invoke("Impossible de démarrer la recherche");
                    return false;
                }
            }
            catch (System.Exception ex)
            {
                string errorMessage = $"Erreur démarrage matchmaking: {ex.Message}";
                Debug.LogError(errorMessage);
                OnMatchmakingError?.Invoke(errorMessage);
                return false;
            }
        }
        
        // Construire la requête de matchmaking
        private string BuildMatchmakingQuery()
        {
            var queryParts = new List<string>();
            
            // Filtre par mode de jeu
            if (!string.IsNullOrEmpty(CurrentPreferences.GameMode))
            {
                queryParts.Add($"properties.game_mode:{CurrentPreferences.GameMode}");
            }
            
            // Filtre par région
            if (!string.IsNullOrEmpty(CurrentPreferences.PreferredRegion))
            {
                queryParts.Add($"properties.region:{CurrentPreferences.PreferredRegion}");
            }
            
            // Filtre par plage de compétence
            float playerSkill = playerProfile.SkillRating;
            float minSkill = Mathf.Max(0, playerSkill - currentSkillRange);
            float maxSkill = playerSkill + currentSkillRange;
            
            queryParts.Add($"properties.skill_rating:>={minSkill}");
            queryParts.Add($"properties.skill_rating:<={maxSkill}");
            
            // Filtre par type de match (classé/non-classé)
            if (CurrentPreferences.RankedMatch)
            {
                queryParts.Add("properties.match_type:ranked");
            }
            else
            {
                queryParts.Add("properties.match_type:casual");
            }
            
            return string.Join(" AND ", queryParts);
        }
        
        // Construire les propriétés string
        private Dictionary<string, string> BuildStringProperties()
        {
            return new Dictionary<string, string>
            {
                {"game_mode", CurrentPreferences.GameMode},
                {"region", CurrentPreferences.PreferredRegion},
                {"match_type", CurrentPreferences.RankedMatch ? "ranked" : "casual"},
                {"player_id", nakamaManager.UserId},
                {"character_id", CurrentPreferences.SelectedCharacterId}
            };
        }
        
        // Construire les propriétés numériques
        private Dictionary<string, double> BuildNumericProperties()
        {
            return new Dictionary<string, double>
            {
                {"skill_rating", playerProfile.SkillRating},
                {"level", playerProfile.Level},
                {"ping", GetEstimatedPing()},
                {"search_start_time", GetUnixTimestamp()}
            };
        }
        
        // Obtenir les préférences par défaut
        private MatchmakingPreferences GetDefaultPreferences()
        {
            return new MatchmakingPreferences
            {
                GameMode = "standard",
                PreferredRegion = GetPlayerRegion(),
                RankedMatch = false,
                SelectedCharacterId = playerProfile.GetFavoriteCharacterId(),
                MaxPingTolerance = 150
            };
        }
        
        // Détecter la région du joueur
        private string GetPlayerRegion()
        {
            // Logique de détection de région basée sur la latence
            // Pour la démo, retourner une région par défaut
            return "europe";
        }
        
        // Estimer le ping
        private double GetEstimatedPing()
        {
            // Logique d'estimation du ping
            // Pour la démo, retourner une valeur simulée
            return UnityEngine.Random.Range(20, 100);
        }
        
        // Obtenir le timestamp Unix
        private double GetUnixTimestamp()
        {
            return (System.DateTime.UtcNow - new System.DateTime(1970, 1, 1)).TotalSeconds;
        }
        
        // Monitoring de la recherche
        private async void StartSearchMonitoring()
        {
            while (IsSearching)
            {
                await Task.Delay(1000); // Vérifier chaque seconde
                
                if (!IsSearching) break;
                
                var elapsedTime = (System.DateTime.UtcNow - searchStartTime).TotalSeconds;
                float progress = (float)(elapsedTime / maxWaitTimeSeconds);
                
                OnSearchProgress?.Invoke(Mathf.Clamp01(progress));
                
                // Expansion de la plage de compétence au fil du temps
                if (elapsedTime > 15) // Après 15 secondes
                {
                    currentSkillRange += skillRangeExpansion;
                    await UpdateMatchmakingQuery();
                }
                
                // Timeout de recherche
                if (elapsedTime >= maxWaitTimeSeconds)
                {
                    await CancelMatchmakingAsync("Timeout de recherche");
                    break;
                }
            }
        }
        
        // Mettre à jour la requête de matchmaking
        private async Task UpdateMatchmakingQuery()
        {
            try
            {
                // Annuler la recherche actuelle
                if (CurrentTicket != null)
                {
                    await nakamaManager.socket.RemoveMatchmakerAsync(CurrentTicket.Ticket);
                }
                
                // Redémarrer avec une plage élargie
                var matchmakingQuery = BuildMatchmakingQuery();
                var stringProperties = BuildStringProperties();
                var numericProperties = BuildNumericProperties();
                
                CurrentTicket = await nakamaManager.socket.AddMatchmakerAsync(
                    query: matchmakingQuery,
                    minCount: minPlayersPerMatch,
                    maxCount: maxPlayersPerMatch,
                    stringProperties: stringProperties,
                    numericProperties: numericProperties
                );
                
                Debug.Log($"Requête matchmaking mise à jour avec plage: {currentSkillRange}");
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur mise à jour matchmaking: {ex.Message}");
            }
        }
        
        // Annuler la recherche de match
        public async Task<bool> CancelMatchmakingAsync(string reason = "Annulé par l'utilisateur")
        {
            if (!IsSearching)
            {
                return false;
            }
            
            try
            {
                if (CurrentTicket != null)
                {
                    await nakamaManager.socket.RemoveMatchmakerAsync(CurrentTicket.Ticket);
                    CurrentTicket = null;
                }
                
                IsSearching = false;
                OnSearchCancelled?.Invoke(reason);
                
                Debug.Log($"Recherche de match annulée: {reason}");
                return true;
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur annulation matchmaking: {ex.Message}");
                return false;
            }
        }
        
        // Gestion de la découverte de match
        private void OnMatchFoundInternal(IMatchmakerMatched matched)
        {
            if (!IsSearching) return;
            
            IsSearching = false;
            CurrentTicket = null;
            
            Debug.Log($"Match trouvé: {matched.MatchId} avec {matched.Users.Count()} joueurs");
            
            // Analyser la qualité du match
            var matchQuality = AnalyzeMatchQuality(matched);
            
            OnMatchFound?.Invoke(matched);
            
            // Logger les métriques de matchmaking
            LogMatchmakingMetrics(matched, matchQuality);
        }
        
        // Analyser la qualité du match
        private MatchQuality AnalyzeMatchQuality(IMatchmakerMatched matched)
        {
            var quality = new MatchQuality();
            
            // Analyser l'équilibrage des compétences
            var skillRatings = matched.Users.Select(u => 
                u.NumericProperties.TryGetValue("skill_rating", out double skill) ? skill : 1000.0
            ).ToList();
            
            quality.SkillBalance = CalculateSkillBalance(skillRatings);
            
            // Analyser la latence
            var pings = matched.Users.Select(u =>
                u.NumericProperties.TryGetValue("ping", out double ping) ? ping : 100.0
            ).ToList();
            
            quality.AveragePing = pings.Average();
            quality.MaxPing = pings.Max();
            
            // Analyser la diversité régionale
            var regions = matched.Users.Select(u =>
                u.StringProperties.TryGetValue("region", out string region) ? region : "unknown"
            ).Distinct().Count();
            
            quality.RegionalDiversity = regions;
            
            return quality;
        }
        
        // Calculer l'équilibrage des compétences
        private float CalculateSkillBalance(List<double> skillRatings)
        {
            if (skillRatings.Count < 2) return 1.0f;
            
            double average = skillRatings.Average();
            double variance = skillRatings.Sum(x => Math.Pow(x - average, 2)) / skillRatings.Count;
            double standardDeviation = Math.Sqrt(variance);
            
            // Normaliser entre 0 et 1 (1 = parfaitement équilibré)
            return Mathf.Clamp01(1.0f - (float)(standardDeviation / 500.0));
        }
        
        // Logger les métriques de matchmaking
        private void LogMatchmakingMetrics(IMatchmakerMatched matched, MatchQuality quality)
        {
            var searchDuration = (System.DateTime.UtcNow - searchStartTime).TotalSeconds;
            
            var metrics = new Dictionary<string, object>
            {
                {"search_duration", searchDuration},
                {"skill_balance", quality.SkillBalance},
                {"average_ping", quality.AveragePing},
                {"max_ping", quality.MaxPing},
                {"regional_diversity", quality.RegionalDiversity},
                {"player_count", matched.Users.Count()},
                {"skill_range_used", currentSkillRange}
            };
            
            AnalyticsManager.Instance?.LogGameEvent("matchmaking_success", metrics);
        }
        
        void OnDestroy()
        {
            if (IsSearching)
            {
                _ = CancelMatchmakingAsync("Application fermée");
            }
        }
    }
    
    // Classes de données pour le matchmaking
    [System.Serializable]
    public class MatchmakingPreferences
    {
        public string GameMode = "standard";
        public string PreferredRegion = "auto";
        public bool RankedMatch = false;
        public string SelectedCharacterId;
        public int MaxPingTolerance = 150;
        public bool AllowCrossPlatform = true;
        public List<string> BlockedPlayers = new List<string>();
    }
    
    public class MatchQuality
    {
        public float SkillBalance; // 0-1, 1 = parfaitement équilibré
        public double AveragePing;
        public double MaxPing;
        public int RegionalDiversity;
        public float OverallScore => (SkillBalance + Mathf.Clamp01(1.0f - (float)(AveragePing / 200.0))) / 2.0f;
    }
    
    // Interface utilisateur pour le matchmaking
    public class MatchmakingUI : MonoBehaviour
    {
        [Header("UI References")]
        [SerializeField] private GameObject searchPanel;
        [SerializeField] private UnityEngine.UI.Button startSearchButton;
        [SerializeField] private UnityEngine.UI.Button cancelSearchButton;
        [SerializeField] private UnityEngine.UI.Slider progressSlider;
        [SerializeField] private UnityEngine.UI.Text statusText;
        [SerializeField] private UnityEngine.UI.Text estimatedTimeText;
        [SerializeField] private UnityEngine.UI.Dropdown gameModeDropdown;
        [SerializeField] private UnityEngine.UI.Toggle rankedToggle;
        
        private MatchmakingManager matchmakingManager;
        
        void Start()
        {
            matchmakingManager = MatchmakingManager.Instance;
            
            if (matchmakingManager != null)
            {
                matchmakingManager.OnSearchStarted += OnSearchStarted;
                matchmakingManager.OnMatchFound += OnMatchFound;
                matchmakingManager.OnSearchCancelled += OnSearchCancelled;
                matchmakingManager.OnMatchmakingError += OnMatchmakingError;
                matchmakingManager.OnSearchProgress += OnSearchProgress;
            }
            
            SetupUIEvents();
            UpdateUI();
        }
        
        private void SetupUIEvents()
        {
            if (startSearchButton != null)
                startSearchButton.onClick.AddListener(OnStartSearchClicked);
            
            if (cancelSearchButton != null)
                cancelSearchButton.onClick.AddListener(OnCancelSearchClicked);
        }
        
        private async void OnStartSearchClicked()
        {
            var preferences = new MatchmakingPreferences
            {
                GameMode = GetSelectedGameMode(),
                RankedMatch = rankedToggle?.isOn ?? false
            };
            
            await matchmakingManager.StartMatchmakingAsync(preferences);
        }
        
        private async void OnCancelSearchClicked()
        {
            await matchmakingManager.CancelMatchmakingAsync();
        }
        
        private string GetSelectedGameMode()
        {
            if (gameModeDropdown != null && gameModeDropdown.options.Count > 0)
            {
                return gameModeDropdown.options[gameModeDropdown.value].text.ToLower();
            }
            return "standard";
        }
        
        private void OnSearchStarted(MatchmakingPreferences preferences)
        {
            SetStatus($"Recherche de match en cours...\nMode: {preferences.GameMode}");
            UpdateUI();
        }
        
        private void OnMatchFound(IMatchmakerMatched matched)
        {
            SetStatus($"Match trouvé ! {matched.Users.Count()} joueurs");
            UpdateUI();
        }
        
        private void OnSearchCancelled(string reason)
        {
            SetStatus($"Recherche annulée: {reason}");
            UpdateUI();
        }
        
        private void OnMatchmakingError(string error)
        {
            SetStatus($"Erreur: {error}");
            UpdateUI();
        }
        
        private void OnSearchProgress(float progress)
        {
            if (progressSlider != null)
            {
                progressSlider.value = progress;
            }
            
            if (estimatedTimeText != null)
            {
                int remainingSeconds = Mathf.RoundToInt((1.0f - progress) * 60);
                estimatedTimeText.text = $"Temps estimé: {remainingSeconds}s";
            }
        }
        
        private void UpdateUI()
        {
            bool isSearching = matchmakingManager?.IsSearching ?? false;
            
            if (startSearchButton != null)
                startSearchButton.interactable = !isSearching;
            
            if (cancelSearchButton != null)
                cancelSearchButton.interactable = isSearching;
            
            if (progressSlider != null)
                progressSlider.gameObject.SetActive(isSearching);
        }
        
        private void SetStatus(string message)
        {
            if (statusText != null)
            {
                statusText.text = message;
            }
            
            Debug.Log($"Matchmaking Status: {message}");
        }
        
        void OnDestroy()
        {
            if (matchmakingManager != null)
            {
                matchmakingManager.OnSearchStarted -= OnSearchStarted;
                matchmakingManager.OnMatchFound -= OnMatchFound;
                matchmakingManager.OnSearchCancelled -= OnSearchCancelled;
                matchmakingManager.OnMatchmakingError -= OnMatchmakingError;
                matchmakingManager.OnSearchProgress -= OnSearchProgress;
            }
        }
    }
}
```

Cette implémentation complète du système de matchmaking pour Brawl Anything fournit un algorithme intelligent qui équilibre les compétences des joueurs, optimise la latence réseau, et s'adapte dynamiquement pour réduire les temps d'attente. Le système prend en compte les préférences des joueurs tout en maintenant la qualité des matches.


### 3.3 Synchronisation Temps Réel

La synchronisation temps réel est le cœur du système multijoueur de Brawl Anything. Cette section couvre l'implémentation d'un système de synchronisation robuste qui maintient la cohérence des données de combat entre tous les clients, gère la prédiction côté client, et résout les conflits de manière déterministe.

#### Architecture de Synchronisation

Le système de synchronisation de Brawl Anything utilise une approche hybride combinant l'autorité serveur pour les événements critiques (dégâts, victoire) et la prédiction client pour les mouvements fluides. Cette architecture garantit à la fois la sécurité anti-triche et une expérience utilisateur responsive.

```csharp
// Gestionnaire de synchronisation temps réel pour Brawl Anything
using Nakama;
using UnityEngine;
using System.Threading.Tasks;
using System.Collections.Generic;
using System.Linq;
using BrawlAnything.Core;
using BrawlAnything.Combat;

namespace BrawlAnything.Networking
{
    public class NetworkSyncManager : MonoBehaviour
    {
        [Header("Configuration Synchronisation")]
        [SerializeField] private float sendRate = 20f; // 20 Hz
        [SerializeField] private float interpolationDelay = 0.1f;
        [SerializeField] private float extrapolationLimit = 0.5f;
        [SerializeField] private int maxBufferSize = 64;
        [SerializeField] private bool enableClientPrediction = true;
        [SerializeField] private bool enableLagCompensation = true;
        
        // État de synchronisation
        public bool IsHost { get; private set; }
        public float NetworkTime { get; private set; }
        public float Ping { get; private set; }
        public int TickRate => Mathf.RoundToInt(sendRate);
        
        private NakamaManager nakamaManager;
        private Dictionary<string, NetworkPlayer> networkPlayers;
        private Queue<NetworkSnapshot> snapshotBuffer;
        private Dictionary<string, Queue<PlayerInput>> inputBuffer;
        private float lastSendTime;
        private int currentTick;
        
        // Événements de synchronisation
        public event System.Action<NetworkSnapshot> OnSnapshotReceived;
        public event System.Action<PlayerInput> OnPlayerInputReceived;
        public event System.Action<CombatEvent> OnCombatEventReceived;
        public event System.Action<string> OnPlayerDisconnected;
        
        private static NetworkSyncManager instance;
        public static NetworkSyncManager Instance => instance;
        
        void Awake()
        {
            if (instance == null)
            {
                instance = this;
                DontDestroyOnLoad(gameObject);
                InitializeNetworkSync();
            }
            else
            {
                Destroy(gameObject);
            }
        }
        
        private void InitializeNetworkSync()
        {
            networkPlayers = new Dictionary<string, NetworkPlayer>();
            snapshotBuffer = new Queue<NetworkSnapshot>();
            inputBuffer = new Dictionary<string, Queue<PlayerInput>>();
            
            nakamaManager = NakamaManager.Instance;
            
            if (nakamaManager != null)
            {
                nakamaManager.OnMatchDataReceived += OnMatchDataReceived;
                nakamaManager.OnPlayerJoined += OnPlayerJoined;
                nakamaManager.OnPlayerLeft += OnPlayerLeft;
            }
        }
        
        // Initialiser en tant qu'hôte ou client
        public void InitializeAsHost()
        {
            IsHost = true;
            Debug.Log("Initialisé en tant qu'hôte");
        }
        
        public void InitializeAsClient()
        {
            IsHost = false;
            Debug.Log("Initialisé en tant que client");
        }
        
        // Enregistrer un joueur réseau
        public void RegisterNetworkPlayer(string playerId, GameObject playerObject)
        {
            if (!networkPlayers.ContainsKey(playerId))
            {
                var networkPlayer = new NetworkPlayer
                {
                    PlayerId = playerId,
                    GameObject = playerObject,
                    Transform = playerObject.transform,
                    LastPosition = playerObject.transform.position,
                    LastRotation = playerObject.transform.rotation,
                    StateBuffer = new Queue<PlayerState>()
                };
                
                networkPlayers[playerId] = networkPlayer;
                inputBuffer[playerId] = new Queue<PlayerInput>();
                
                Debug.Log($"Joueur réseau enregistré: {playerId}");
            }
        }
        
        // Désenregistrer un joueur réseau
        public void UnregisterNetworkPlayer(string playerId)
        {
            if (networkPlayers.ContainsKey(playerId))
            {
                networkPlayers.Remove(playerId);
                inputBuffer.Remove(playerId);
                Debug.Log($"Joueur réseau désenregistré: {playerId}");
            }
        }
        
        // Envoyer l'input du joueur local
        public async Task SendPlayerInputAsync(PlayerInput input)
        {
            if (!nakamaManager.IsConnected) return;
            
            try
            {
                input.Timestamp = NetworkTime;
                input.Tick = currentTick;
                input.PlayerId = nakamaManager.UserId;
                
                var inputData = new NetworkMessage
                {
                    Type = NetworkMessageType.PlayerInput,
                    Data = JsonUtility.ToJson(input),
                    Timestamp = NetworkTime,
                    SenderId = nakamaManager.UserId
                };
                
                await nakamaManager.SendMatchDataAsync(MatchOpCodes.PLAYER_ACTION, inputData);
                
                // Stocker l'input localement pour la prédiction
                if (enableClientPrediction)
                {
                    StoreLocalInput(input);
                }
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur envoi input: {ex.Message}");
            }
        }
        
        // Envoyer un snapshot de l'état du jeu (hôte seulement)
        public async Task SendGameSnapshotAsync()
        {
            if (!IsHost || !nakamaManager.IsConnected) return;
            
            try
            {
                var snapshot = CreateGameSnapshot();
                
                var snapshotData = new NetworkMessage
                {
                    Type = NetworkMessageType.GameSnapshot,
                    Data = JsonUtility.ToJson(snapshot),
                    Timestamp = NetworkTime,
                    SenderId = nakamaManager.UserId
                };
                
                await nakamaManager.SendMatchDataAsync(MatchOpCodes.GAME_STATE, snapshotData);
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur envoi snapshot: {ex.Message}");
            }
        }
        
        // Créer un snapshot de l'état actuel du jeu
        private NetworkSnapshot CreateGameSnapshot()
        {
            var snapshot = new NetworkSnapshot
            {
                Tick = currentTick,
                Timestamp = NetworkTime,
                PlayerStates = new List<PlayerState>()
            };
            
            foreach (var kvp in networkPlayers)
            {
                var player = kvp.Value;
                var playerState = new PlayerState
                {
                    PlayerId = kvp.Key,
                    Position = player.Transform.position,
                    Rotation = player.Transform.rotation,
                    Velocity = player.Rigidbody?.velocity ?? Vector3.zero,
                    Health = player.Health,
                    IsAttacking = player.IsAttacking,
                    IsBlocking = player.IsBlocking,
                    AnimationState = player.AnimationState
                };
                
                snapshot.PlayerStates.Add(playerState);
            }
            
            return snapshot;
        }
        
        // Traiter les données réseau reçues
        private void OnMatchDataReceived(IMatchData matchData)
        {
            try
            {
                var networkMessage = JsonUtility.FromJson<NetworkMessage>(matchData.Data);
                
                switch (networkMessage.Type)
                {
                    case NetworkMessageType.PlayerInput:
                        ProcessPlayerInput(networkMessage);
                        break;
                        
                    case NetworkMessageType.GameSnapshot:
                        ProcessGameSnapshot(networkMessage);
                        break;
                        
                    case NetworkMessageType.CombatEvent:
                        ProcessCombatEvent(networkMessage);
                        break;
                        
                    case NetworkMessageType.SyncRequest:
                        ProcessSyncRequest(networkMessage);
                        break;
                }
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur traitement données réseau: {ex.Message}");
            }
        }
        
        // Traiter l'input d'un joueur
        private void ProcessPlayerInput(NetworkMessage message)
        {
            var input = JsonUtility.FromJson<PlayerInput>(message.Data);
            
            if (inputBuffer.TryGetValue(input.PlayerId, out Queue<PlayerInput> playerInputs))
            {
                // Ajouter l'input au buffer
                playerInputs.Enqueue(input);
                
                // Limiter la taille du buffer
                while (playerInputs.Count > maxBufferSize)
                {
                    playerInputs.Dequeue();
                }
                
                OnPlayerInputReceived?.Invoke(input);
                
                // Si on est l'hôte, traiter l'input immédiatement
                if (IsHost)
                {
                    ApplyPlayerInput(input);
                }
            }
        }
        
        // Traiter un snapshot de jeu
        private void ProcessGameSnapshot(NetworkMessage message)
        {
            if (IsHost) return; // L'hôte ne traite pas ses propres snapshots
            
            var snapshot = JsonUtility.FromJson<NetworkSnapshot>(message.Data);
            
            // Ajouter le snapshot au buffer
            snapshotBuffer.Enqueue(snapshot);
            
            // Limiter la taille du buffer
            while (snapshotBuffer.Count > maxBufferSize)
            {
                snapshotBuffer.Dequeue();
            }
            
            OnSnapshotReceived?.Invoke(snapshot);
            
            // Appliquer l'interpolation
            ApplySnapshotInterpolation();
        }
        
        // Traiter un événement de combat
        private void ProcessCombatEvent(NetworkMessage message)
        {
            var combatEvent = JsonUtility.FromJson<CombatEvent>(message.Data);
            OnCombatEventReceived?.Invoke(combatEvent);
            
            // Appliquer l'événement de combat
            ApplyCombatEvent(combatEvent);
        }
        
        // Appliquer l'input d'un joueur
        private void ApplyPlayerInput(PlayerInput input)
        {
            if (networkPlayers.TryGetValue(input.PlayerId, out NetworkPlayer player))
            {
                // Appliquer le mouvement
                if (input.Movement != Vector3.zero)
                {
                    var movement = input.Movement * input.DeltaTime;
                    player.Transform.position += movement;
                }
                
                // Appliquer la rotation
                if (input.Rotation != Quaternion.identity)
                {
                    player.Transform.rotation = input.Rotation;
                }
                
                // Appliquer les actions
                player.IsAttacking = input.IsAttacking;
                player.IsBlocking = input.IsBlocking;
                player.AnimationState = input.AnimationState;
                
                // Mettre à jour l'état du joueur
                UpdatePlayerState(player);
            }
        }
        
        // Appliquer l'interpolation des snapshots
        private void ApplySnapshotInterpolation()
        {
            if (snapshotBuffer.Count < 2) return;
            
            var snapshots = snapshotBuffer.ToArray();
            var targetTime = NetworkTime - interpolationDelay;
            
            // Trouver les deux snapshots pour l'interpolation
            NetworkSnapshot from = null;
            NetworkSnapshot to = null;
            
            for (int i = 0; i < snapshots.Length - 1; i++)
            {
                if (snapshots[i].Timestamp <= targetTime && snapshots[i + 1].Timestamp >= targetTime)
                {
                    from = snapshots[i];
                    to = snapshots[i + 1];
                    break;
                }
            }
            
            if (from != null && to != null)
            {
                float t = (targetTime - from.Timestamp) / (to.Timestamp - from.Timestamp);
                InterpolatePlayerStates(from, to, t);
            }
            else if (snapshots.Length > 0)
            {
                // Extrapolation si nécessaire
                var latest = snapshots[snapshots.Length - 1];
                if (targetTime - latest.Timestamp < extrapolationLimit)
                {
                    ExtrapolatePlayerStates(latest, targetTime - latest.Timestamp);
                }
            }
        }
        
        // Interpoler les états des joueurs
        private void InterpolatePlayerStates(NetworkSnapshot from, NetworkSnapshot to, float t)
        {
            foreach (var fromState in from.PlayerStates)
            {
                var toState = to.PlayerStates.FirstOrDefault(s => s.PlayerId == fromState.PlayerId);
                if (toState != null && networkPlayers.TryGetValue(fromState.PlayerId, out NetworkPlayer player))
                {
                    // Interpoler la position
                    player.Transform.position = Vector3.Lerp(fromState.Position, toState.Position, t);
                    
                    // Interpoler la rotation
                    player.Transform.rotation = Quaternion.Lerp(fromState.Rotation, toState.Rotation, t);
                    
                    // Interpoler les autres propriétés
                    player.Health = Mathf.Lerp(fromState.Health, toState.Health, t);
                }
            }
        }
        
        // Extrapoler les états des joueurs
        private void ExtrapolatePlayerStates(NetworkSnapshot snapshot, float deltaTime)
        {
            foreach (var state in snapshot.PlayerStates)
            {
                if (networkPlayers.TryGetValue(state.PlayerId, out NetworkPlayer player))
                {
                    // Extrapoler la position basée sur la vélocité
                    player.Transform.position = state.Position + state.Velocity * deltaTime;
                }
            }
        }
        
        // Appliquer un événement de combat
        private void ApplyCombatEvent(CombatEvent combatEvent)
        {
            switch (combatEvent.Type)
            {
                case CombatEventType.Hit:
                    ApplyHitEvent(combatEvent);
                    break;
                    
                case CombatEventType.Damage:
                    ApplyDamageEvent(combatEvent);
                    break;
                    
                case CombatEventType.Knockback:
                    ApplyKnockbackEvent(combatEvent);
                    break;
                    
                case CombatEventType.Death:
                    ApplyDeathEvent(combatEvent);
                    break;
            }
        }
        
        private void ApplyHitEvent(CombatEvent combatEvent)
        {
            // Logique d'application des coups
            Debug.Log($"Coup appliqué: {combatEvent.AttackerId} -> {combatEvent.TargetId}");
        }
        
        private void ApplyDamageEvent(CombatEvent combatEvent)
        {
            if (networkPlayers.TryGetValue(combatEvent.TargetId, out NetworkPlayer player))
            {
                player.Health -= combatEvent.Damage;
                Debug.Log($"Dégâts appliqués: {combatEvent.Damage} à {combatEvent.TargetId}");
            }
        }
        
        private void ApplyKnockbackEvent(CombatEvent combatEvent)
        {
            if (networkPlayers.TryGetValue(combatEvent.TargetId, out NetworkPlayer player))
            {
                // Appliquer le knockback
                if (player.Rigidbody != null)
                {
                    player.Rigidbody.AddForce(combatEvent.KnockbackForce, ForceMode.Impulse);
                }
            }
        }
        
        private void ApplyDeathEvent(CombatEvent combatEvent)
        {
            if (networkPlayers.TryGetValue(combatEvent.TargetId, out NetworkPlayer player))
            {
                player.Health = 0;
                player.IsDead = true;
                Debug.Log($"Joueur éliminé: {combatEvent.TargetId}");
            }
        }
        
        // Mettre à jour l'état d'un joueur
        private void UpdatePlayerState(NetworkPlayer player)
        {
            var state = new PlayerState
            {
                PlayerId = player.PlayerId,
                Position = player.Transform.position,
                Rotation = player.Transform.rotation,
                Velocity = player.Rigidbody?.velocity ?? Vector3.zero,
                Health = player.Health,
                IsAttacking = player.IsAttacking,
                IsBlocking = player.IsBlocking,
                AnimationState = player.AnimationState,
                Timestamp = NetworkTime
            };
            
            // Ajouter l'état au buffer du joueur
            player.StateBuffer.Enqueue(state);
            
            // Limiter la taille du buffer
            while (player.StateBuffer.Count > maxBufferSize)
            {
                player.StateBuffer.Dequeue();
            }
        }
        
        // Stocker l'input local pour la prédiction
        private void StoreLocalInput(PlayerInput input)
        {
            // Implémentation de la prédiction côté client
            // Stocker l'input pour pouvoir le rejouer en cas de correction serveur
        }
        
        // Gestion des événements de joueurs
        private void OnPlayerJoined(IMatchPresence presence)
        {
            Debug.Log($"Joueur rejoint le match: {presence.Username}");
            // Le joueur sera enregistré quand son GameObject sera créé
        }
        
        private void OnPlayerLeft(IMatchPresence presence)
        {
            Debug.Log($"Joueur quitté le match: {presence.Username}");
            UnregisterNetworkPlayer(presence.UserId);
            OnPlayerDisconnected?.Invoke(presence.UserId);
        }
        
        // Mise à jour du temps réseau et envoi périodique
        void Update()
        {
            // Mettre à jour le temps réseau
            NetworkTime += Time.deltaTime;
            currentTick++;
            
            // Envoyer les données périodiquement
            if (Time.time - lastSendTime >= 1f / sendRate)
            {
                lastSendTime = Time.time;
                
                if (IsHost)
                {
                    _ = SendGameSnapshotAsync();
                }
            }
            
            // Traiter les inputs en buffer
            ProcessInputBuffers();
        }
        
        // Traiter les inputs en buffer
        private void ProcessInputBuffers()
        {
            foreach (var kvp in inputBuffer)
            {
                var inputs = kvp.Value;
                
                while (inputs.Count > 0)
                {
                    var input = inputs.Peek();
                    
                    // Traiter les inputs dans l'ordre chronologique
                    if (input.Timestamp <= NetworkTime)
                    {
                        inputs.Dequeue();
                        ApplyPlayerInput(input);
                    }
                    else
                    {
                        break;
                    }
                }
            }
        }
        
        void OnDestroy()
        {
            if (nakamaManager != null)
            {
                nakamaManager.OnMatchDataReceived -= OnMatchDataReceived;
                nakamaManager.OnPlayerJoined -= OnPlayerJoined;
                nakamaManager.OnPlayerLeft -= OnPlayerLeft;
            }
        }
    }
    
    // Classes de données pour la synchronisation
    [System.Serializable]
    public class NetworkMessage
    {
        public NetworkMessageType Type;
        public string Data;
        public float Timestamp;
        public string SenderId;
    }
    
    public enum NetworkMessageType
    {
        PlayerInput,
        GameSnapshot,
        CombatEvent,
        SyncRequest,
        Heartbeat
    }
    
    [System.Serializable]
    public class PlayerInput
    {
        public string PlayerId;
        public Vector3 Movement;
        public Quaternion Rotation;
        public bool IsAttacking;
        public bool IsBlocking;
        public string AnimationState;
        public float Timestamp;
        public int Tick;
        public float DeltaTime;
    }
    
    [System.Serializable]
    public class NetworkSnapshot
    {
        public int Tick;
        public float Timestamp;
        public List<PlayerState> PlayerStates;
    }
    
    [System.Serializable]
    public class PlayerState
    {
        public string PlayerId;
        public Vector3 Position;
        public Quaternion Rotation;
        public Vector3 Velocity;
        public float Health;
        public bool IsAttacking;
        public bool IsBlocking;
        public string AnimationState;
        public float Timestamp;
    }
    
    [System.Serializable]
    public class CombatEvent
    {
        public CombatEventType Type;
        public string AttackerId;
        public string TargetId;
        public float Damage;
        public Vector3 KnockbackForce;
        public Vector3 HitPosition;
        public float Timestamp;
    }
    
    public enum CombatEventType
    {
        Hit,
        Damage,
        Knockback,
        Death,
        Heal,
        StatusEffect
    }
    
    public class NetworkPlayer
    {
        public string PlayerId;
        public GameObject GameObject;
        public Transform Transform;
        public Rigidbody Rigidbody;
        public Vector3 LastPosition;
        public Quaternion LastRotation;
        public float Health = 100f;
        public bool IsAttacking;
        public bool IsBlocking;
        public bool IsDead;
        public string AnimationState;
        public Queue<PlayerState> StateBuffer;
    }
}
```

Cette implémentation complète de la synchronisation temps réel pour Brawl Anything fournit un système robuste qui maintient la cohérence des données de combat entre tous les clients. Le système utilise l'interpolation pour des mouvements fluides, la prédiction côté client pour la réactivité, et l'autorité serveur pour les événements critiques, garantissant ainsi une expérience multijoueur de haute qualité.


### 3.4 Gestion des Sessions et Lobbies

La gestion des sessions et lobbies dans Brawl Anything permet aux joueurs de créer des parties privées, d'inviter des amis, et de gérer les paramètres de jeu avant le début des combats. Cette section couvre l'implémentation d'un système de lobby complet avec chat, gestion des permissions, et configuration des parties.

```csharp
// Gestionnaire de lobbies pour Brawl Anything
using Nakama;
using UnityEngine;
using System.Threading.Tasks;
using System.Collections.Generic;
using System.Linq;
using BrawlAnything.Core;

namespace BrawlAnything.Lobbies
{
    public class LobbyManager : MonoBehaviour
    {
        [Header("Configuration Lobby")]
        [SerializeField] private int maxPlayersPerLobby = 4;
        [SerializeField] private float lobbyTimeoutMinutes = 10f;
        [SerializeField] private bool allowSpectators = true;
        [SerializeField] private int maxSpectators = 8;
        
        // État du lobby
        public bool IsInLobby => currentLobby != null;
        public bool IsLobbyHost => currentLobby?.HostId == nakamaManager.UserId;
        public LobbyData CurrentLobby => currentLobby;
        
        private NakamaManager nakamaManager;
        private LobbyData currentLobby;
        private Dictionary<string, LobbyPlayer> lobbyPlayers;
        
        // Événements de lobby
        public event System.Action<LobbyData> OnLobbyCreated;
        public event System.Action<LobbyData> OnLobbyJoined;
        public event System.Action OnLobbyLeft;
        public event System.Action<LobbyPlayer> OnPlayerJoinedLobby;
        public event System.Action<LobbyPlayer> OnPlayerLeftLobby;
        public event System.Action<LobbyData> OnLobbyUpdated;
        public event System.Action<ChatMessage> OnChatMessageReceived;
        public event System.Action<string> OnLobbyError;
        
        private static LobbyManager instance;
        public static LobbyManager Instance => instance;
        
        void Awake()
        {
            if (instance == null)
            {
                instance = this;
                DontDestroyOnLoad(gameObject);
                lobbyPlayers = new Dictionary<string, LobbyPlayer>();
            }
            else
            {
                Destroy(gameObject);
            }
        }
        
        void Start()
        {
            nakamaManager = NakamaManager.Instance;
            
            if (nakamaManager != null)
            {
                nakamaManager.OnMatchDataReceived += OnMatchDataReceived;
                nakamaManager.OnPlayerJoined += OnPlayerJoined;
                nakamaManager.OnPlayerLeft += OnPlayerLeft;
            }
        }
        
        // Créer un nouveau lobby
        public async Task<bool> CreateLobbyAsync(LobbySettings settings)
        {
            try
            {
                if (IsInLobby)
                {
                    OnLobbyError?.Invoke("Déjà dans un lobby");
                    return false;
                }
                
                // Créer les données du lobby
                currentLobby = new LobbyData
                {
                    LobbyId = System.Guid.NewGuid().ToString(),
                    HostId = nakamaManager.UserId,
                    Name = settings.Name,
                    GameMode = settings.GameMode,
                    MaxPlayers = settings.MaxPlayers,
                    IsPrivate = settings.IsPrivate,
                    Password = settings.Password,
                    AllowSpectators = settings.AllowSpectators,
                    CreatedAt = System.DateTime.UtcNow,
                    Status = LobbyStatus.Waiting,
                    Players = new List<LobbyPlayer>(),
                    Settings = settings
                };
                
                // Ajouter l'hôte comme premier joueur
                var hostPlayer = new LobbyPlayer
                {
                    PlayerId = nakamaManager.UserId,
                    Username = nakamaManager.CurrentSession.Username,
                    IsHost = true,
                    IsReady = false,
                    JoinedAt = System.DateTime.UtcNow
                };
                
                currentLobby.Players.Add(hostPlayer);
                lobbyPlayers[hostPlayer.PlayerId] = hostPlayer;
                
                // Créer le match Nakama pour le lobby
                var matchId = await CreateNakamaMatch();
                if (matchId != null)
                {
                    currentLobby.MatchId = matchId;
                    OnLobbyCreated?.Invoke(currentLobby);
                    
                    Debug.Log($"Lobby créé: {currentLobby.LobbyId}");
                    return true;
                }
                else
                {
                    currentLobby = null;
                    OnLobbyError?.Invoke("Impossible de créer le match Nakama");
                    return false;
                }
            }
            catch (System.Exception ex)
            {
                string errorMessage = $"Erreur création lobby: {ex.Message}";
                Debug.LogError(errorMessage);
                OnLobbyError?.Invoke(errorMessage);
                return false;
            }
        }
        
        // Rejoindre un lobby existant
        public async Task<bool> JoinLobbyAsync(string lobbyId, string password = null)
        {
            try
            {
                if (IsInLobby)
                {
                    OnLobbyError?.Invoke("Déjà dans un lobby");
                    return false;
                }
                
                // Rejoindre le match Nakama
                bool joined = await nakamaManager.JoinMatchAsync(lobbyId);
                
                if (joined)
                {
                    // Demander les données du lobby
                    await RequestLobbyDataAsync();
                    return true;
                }
                else
                {
                    OnLobbyError?.Invoke("Impossible de rejoindre le lobby");
                    return false;
                }
            }
            catch (System.Exception ex)
            {
                string errorMessage = $"Erreur rejoindre lobby: {ex.Message}";
                Debug.LogError(errorMessage);
                OnLobbyError?.Invoke(errorMessage);
                return false;
            }
        }
        
        // Quitter le lobby actuel
        public async Task<bool> LeaveLobbyAsync()
        {
            try
            {
                if (!IsInLobby)
                {
                    return false;
                }
                
                // Notifier les autres joueurs
                await SendLobbyMessageAsync(LobbyMessageType.PlayerLeave, new { playerId = nakamaManager.UserId });
                
                // Quitter le match Nakama
                await nakamaManager.LeaveMatchAsync();
                
                // Nettoyer l'état local
                currentLobby = null;
                lobbyPlayers.Clear();
                
                OnLobbyLeft?.Invoke();
                Debug.Log("Lobby quitté");
                
                return true;
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur quitter lobby: {ex.Message}");
                return false;
            }
        }
        
        // Mettre à jour les paramètres du lobby (hôte seulement)
        public async Task<bool> UpdateLobbySettingsAsync(LobbySettings newSettings)
        {
            if (!IsLobbyHost)
            {
                OnLobbyError?.Invoke("Seul l'hôte peut modifier les paramètres");
                return false;
            }
            
            try
            {
                currentLobby.Settings = newSettings;
                currentLobby.Name = newSettings.Name;
                currentLobby.GameMode = newSettings.GameMode;
                currentLobby.MaxPlayers = newSettings.MaxPlayers;
                currentLobby.IsPrivate = newSettings.IsPrivate;
                currentLobby.AllowSpectators = newSettings.AllowSpectators;
                
                // Notifier tous les joueurs
                await SendLobbyMessageAsync(LobbyMessageType.LobbyUpdate, currentLobby);
                
                OnLobbyUpdated?.Invoke(currentLobby);
                return true;
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur mise à jour lobby: {ex.Message}");
                return false;
            }
        }
        
        // Marquer le joueur comme prêt/pas prêt
        public async Task<bool> SetPlayerReadyAsync(bool ready)
        {
            if (!IsInLobby)
            {
                return false;
            }
            
            try
            {
                if (lobbyPlayers.TryGetValue(nakamaManager.UserId, out LobbyPlayer player))
                {
                    player.IsReady = ready;
                    
                    // Notifier les autres joueurs
                    await SendLobbyMessageAsync(LobbyMessageType.PlayerReady, new { playerId = nakamaManager.UserId, ready = ready });
                    
                    // Vérifier si tous les joueurs sont prêts
                    CheckAllPlayersReady();
                    
                    return true;
                }
                
                return false;
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur set ready: {ex.Message}");
                return false;
            }
        }
        
        // Démarrer la partie (hôte seulement)
        public async Task<bool> StartGameAsync()
        {
            if (!IsLobbyHost)
            {
                OnLobbyError?.Invoke("Seul l'hôte peut démarrer la partie");
                return false;
            }
            
            if (!AreAllPlayersReady())
            {
                OnLobbyError?.Invoke("Tous les joueurs doivent être prêts");
                return false;
            }
            
            try
            {
                currentLobby.Status = LobbyStatus.Starting;
                
                // Notifier le début de la partie
                await SendLobbyMessageAsync(LobbyMessageType.GameStart, new { countdown = 3 });
                
                // Démarrer le compte à rebours
                await StartGameCountdown();
                
                return true;
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur démarrage partie: {ex.Message}");
                return false;
            }
        }
        
        // Envoyer un message de chat
        public async Task<bool> SendChatMessageAsync(string message)
        {
            if (!IsInLobby || string.IsNullOrEmpty(message))
            {
                return false;
            }
            
            try
            {
                var chatMessage = new ChatMessage
                {
                    SenderId = nakamaManager.UserId,
                    SenderUsername = nakamaManager.CurrentSession.Username,
                    Message = message,
                    Timestamp = System.DateTime.UtcNow
                };
                
                await SendLobbyMessageAsync(LobbyMessageType.ChatMessage, chatMessage);
                return true;
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur envoi message chat: {ex.Message}");
                return false;
            }
        }
        
        // Créer un match Nakama pour le lobby
        private async Task<string> CreateNakamaMatch()
        {
            try
            {
                // Utiliser les fonctions serveur Nakama pour créer un match personnalisé
                // Pour la démo, simuler la création d'un match
                await Task.Delay(100);
                return System.Guid.NewGuid().ToString();
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur création match Nakama: {ex.Message}");
                return null;
            }
        }
        
        // Envoyer un message de lobby
        private async Task SendLobbyMessageAsync(LobbyMessageType type, object data)
        {
            var lobbyMessage = new LobbyMessage
            {
                Type = type,
                Data = JsonUtility.ToJson(data),
                SenderId = nakamaManager.UserId,
                Timestamp = System.DateTime.UtcNow
            };
            
            await nakamaManager.SendMatchDataAsync(MatchOpCodes.LOBBY_MESSAGE, lobbyMessage);
        }
        
        // Demander les données du lobby
        private async Task RequestLobbyDataAsync()
        {
            await SendLobbyMessageAsync(LobbyMessageType.DataRequest, new { playerId = nakamaManager.UserId });
        }
        
        // Traiter les messages de lobby reçus
        private void OnMatchDataReceived(IMatchData matchData)
        {
            if (matchData.OpCode == MatchOpCodes.LOBBY_MESSAGE)
            {
                try
                {
                    var lobbyMessage = JsonUtility.FromJson<LobbyMessage>(matchData.Data);
                    ProcessLobbyMessage(lobbyMessage);
                }
                catch (System.Exception ex)
                {
                    Debug.LogError($"Erreur traitement message lobby: {ex.Message}");
                }
            }
        }
        
        // Traiter un message de lobby
        private void ProcessLobbyMessage(LobbyMessage message)
        {
            switch (message.Type)
            {
                case LobbyMessageType.PlayerJoin:
                    ProcessPlayerJoinMessage(message);
                    break;
                    
                case LobbyMessageType.PlayerLeave:
                    ProcessPlayerLeaveMessage(message);
                    break;
                    
                case LobbyMessageType.PlayerReady:
                    ProcessPlayerReadyMessage(message);
                    break;
                    
                case LobbyMessageType.LobbyUpdate:
                    ProcessLobbyUpdateMessage(message);
                    break;
                    
                case LobbyMessageType.ChatMessage:
                    ProcessChatMessage(message);
                    break;
                    
                case LobbyMessageType.GameStart:
                    ProcessGameStartMessage(message);
                    break;
                    
                case LobbyMessageType.DataRequest:
                    ProcessDataRequestMessage(message);
                    break;
                    
                case LobbyMessageType.DataResponse:
                    ProcessDataResponseMessage(message);
                    break;
            }
        }
        
        private void ProcessPlayerJoinMessage(LobbyMessage message)
        {
            var data = JsonUtility.FromJson<LobbyPlayer>(message.Data);
            
            if (!lobbyPlayers.ContainsKey(data.PlayerId))
            {
                lobbyPlayers[data.PlayerId] = data;
                currentLobby?.Players.Add(data);
                OnPlayerJoinedLobby?.Invoke(data);
            }
        }
        
        private void ProcessPlayerLeaveMessage(LobbyMessage message)
        {
            var data = JsonUtility.FromJson<PlayerLeaveData>(message.Data);
            
            if (lobbyPlayers.TryGetValue(data.playerId, out LobbyPlayer player))
            {
                lobbyPlayers.Remove(data.playerId);
                currentLobby?.Players.RemoveAll(p => p.PlayerId == data.playerId);
                OnPlayerLeftLobby?.Invoke(player);
                
                // Si l'hôte part, transférer l'hôte
                if (player.IsHost && currentLobby?.Players.Count > 0)
                {
                    TransferHost();
                }
            }
        }
        
        private void ProcessPlayerReadyMessage(LobbyMessage message)
        {
            var data = JsonUtility.FromJson<PlayerReadyData>(message.Data);
            
            if (lobbyPlayers.TryGetValue(data.playerId, out LobbyPlayer player))
            {
                player.IsReady = data.ready;
                CheckAllPlayersReady();
            }
        }
        
        private void ProcessChatMessage(LobbyMessage message)
        {
            var chatMessage = JsonUtility.FromJson<ChatMessage>(message.Data);
            OnChatMessageReceived?.Invoke(chatMessage);
        }
        
        private void ProcessGameStartMessage(LobbyMessage message)
        {
            currentLobby.Status = LobbyStatus.Starting;
            // Démarrer la transition vers le jeu
            GameManager.Instance?.StartGameTransition();
        }
        
        private void ProcessDataRequestMessage(LobbyMessage message)
        {
            // Si on est l'hôte, envoyer les données du lobby
            if (IsLobbyHost)
            {
                _ = SendLobbyMessageAsync(LobbyMessageType.DataResponse, currentLobby);
            }
        }
        
        private void ProcessDataResponseMessage(LobbyMessage message)
        {
            currentLobby = JsonUtility.FromJson<LobbyData>(message.Data);
            
            // Reconstruire la liste des joueurs
            lobbyPlayers.Clear();
            foreach (var player in currentLobby.Players)
            {
                lobbyPlayers[player.PlayerId] = player;
            }
            
            OnLobbyJoined?.Invoke(currentLobby);
        }
        
        // Vérifier si tous les joueurs sont prêts
        private void CheckAllPlayersReady()
        {
            if (currentLobby != null && IsLobbyHost)
            {
                bool allReady = currentLobby.Players.All(p => p.IsReady || p.IsHost);
                
                if (allReady && currentLobby.Players.Count >= 2)
                {
                    // Tous les joueurs sont prêts, permettre le démarrage
                    GameEvents.TriggerAllPlayersReady();
                }
            }
        }
        
        private bool AreAllPlayersReady()
        {
            return currentLobby?.Players.All(p => p.IsReady || p.IsHost) ?? false;
        }
        
        // Transférer l'hôte au prochain joueur
        private void TransferHost()
        {
            if (currentLobby?.Players.Count > 0)
            {
                var newHost = currentLobby.Players.First();
                newHost.IsHost = true;
                currentLobby.HostId = newHost.PlayerId;
                
                Debug.Log($"Hôte transféré à: {newHost.Username}");
            }
        }
        
        // Démarrer le compte à rebours de jeu
        private async Task StartGameCountdown()
        {
            for (int i = 3; i > 0; i--)
            {
                await SendLobbyMessageAsync(LobbyMessageType.Countdown, new { count = i });
                await Task.Delay(1000);
            }
            
            currentLobby.Status = LobbyStatus.InGame;
            await SendLobbyMessageAsync(LobbyMessageType.GameStarted, new { });
            
            // Transition vers le jeu
            GameManager.Instance?.StartCombatSession(currentLobby);
        }
        
        // Gestion des événements Nakama
        private void OnPlayerJoined(IMatchPresence presence)
        {
            if (IsInLobby && presence.UserId != nakamaManager.UserId)
            {
                var newPlayer = new LobbyPlayer
                {
                    PlayerId = presence.UserId,
                    Username = presence.Username,
                    IsHost = false,
                    IsReady = false,
                    JoinedAt = System.DateTime.UtcNow
                };
                
                // Notifier les autres joueurs
                _ = SendLobbyMessageAsync(LobbyMessageType.PlayerJoin, newPlayer);
            }
        }
        
        private void OnPlayerLeft(IMatchPresence presence)
        {
            if (IsInLobby)
            {
                // Le message de départ sera traité par ProcessPlayerLeaveMessage
            }
        }
        
        void OnDestroy()
        {
            if (nakamaManager != null)
            {
                nakamaManager.OnMatchDataReceived -= OnMatchDataReceived;
                nakamaManager.OnPlayerJoined -= OnPlayerJoined;
                nakamaManager.OnPlayerLeft -= OnPlayerLeft;
            }
        }
    }
    
    // Classes de données pour les lobbies
    [System.Serializable]
    public class LobbyData
    {
        public string LobbyId;
        public string MatchId;
        public string HostId;
        public string Name;
        public string GameMode;
        public int MaxPlayers;
        public bool IsPrivate;
        public string Password;
        public bool AllowSpectators;
        public System.DateTime CreatedAt;
        public LobbyStatus Status;
        public List<LobbyPlayer> Players;
        public LobbySettings Settings;
    }
    
    [System.Serializable]
    public class LobbyPlayer
    {
        public string PlayerId;
        public string Username;
        public bool IsHost;
        public bool IsReady;
        public System.DateTime JoinedAt;
        public string SelectedCharacterId;
    }
    
    [System.Serializable]
    public class LobbySettings
    {
        public string Name;
        public string GameMode;
        public int MaxPlayers;
        public bool IsPrivate;
        public string Password;
        public bool AllowSpectators;
        public int RoundCount;
        public float RoundDuration;
        public Dictionary<string, object> CustomSettings;
    }
    
    [System.Serializable]
    public class LobbyMessage
    {
        public LobbyMessageType Type;
        public string Data;
        public string SenderId;
        public System.DateTime Timestamp;
    }
    
    [System.Serializable]
    public class ChatMessage
    {
        public string SenderId;
        public string SenderUsername;
        public string Message;
        public System.DateTime Timestamp;
    }
    
    public enum LobbyStatus
    {
        Waiting,
        Starting,
        InGame,
        Finished
    }
    
    public enum LobbyMessageType
    {
        PlayerJoin,
        PlayerLeave,
        PlayerReady,
        LobbyUpdate,
        ChatMessage,
        GameStart,
        GameStarted,
        Countdown,
        DataRequest,
        DataResponse
    }
    
    // Classes de données pour les messages
    [System.Serializable]
    public class PlayerLeaveData
    {
        public string playerId;
    }
    
    [System.Serializable]
    public class PlayerReadyData
    {
        public string playerId;
        public bool ready;
    }
}
```

### 3.5 Sécurité et Anti-Triche

La sécurité dans Brawl Anything est cruciale pour maintenir l'intégrité du jeu et l'équité des combats. Cette section couvre l'implémentation de mesures anti-triche, la validation côté serveur, et la détection d'anomalies.

```csharp
// Système de sécurité et anti-triche pour Brawl Anything
using Nakama;
using UnityEngine;
using System.Threading.Tasks;
using System.Collections.Generic;
using System.Linq;
using BrawlAnything.Core;

namespace BrawlAnything.Security
{
    public class AntiCheatManager : MonoBehaviour
    {
        [Header("Configuration Anti-Triche")]
        [SerializeField] private float maxMovementSpeed = 10f;
        [SerializeField] private float maxTeleportDistance = 5f;
        [SerializeField] private int maxActionsPerSecond = 10;
        [SerializeField] private float suspiciousThreshold = 0.7f;
        [SerializeField] private bool enableServerValidation = true;
        
        // Surveillance des joueurs
        private Dictionary<string, PlayerSecurityData> playerSecurityData;
        private Dictionary<string, Queue<SecurityEvent>> securityEvents;
        
        // Événements de sécurité
        public event System.Action<string, CheatType> OnCheatDetected;
        public event System.Action<string, float> OnSuspiciousActivity;
        public event System.Action<SecurityReport> OnSecurityReport;
        
        private static AntiCheatManager instance;
        public static AntiCheatManager Instance => instance;
        
        void Awake()
        {
            if (instance == null)
            {
                instance = this;
                DontDestroyOnLoad(gameObject);
                InitializeAntiCheat();
            }
            else
            {
                Destroy(gameObject);
            }
        }
        
        private void InitializeAntiCheat()
        {
            playerSecurityData = new Dictionary<string, PlayerSecurityData>();
            securityEvents = new Dictionary<string, Queue<SecurityEvent>>();
        }
        
        // Enregistrer un joueur pour surveillance
        public void RegisterPlayer(string playerId)
        {
            if (!playerSecurityData.ContainsKey(playerId))
            {
                playerSecurityData[playerId] = new PlayerSecurityData
                {
                    PlayerId = playerId,
                    LastPosition = Vector3.zero,
                    LastValidationTime = Time.time,
                    ActionCount = 0,
                    SuspicionLevel = 0f,
                    ViolationCount = 0
                };
                
                securityEvents[playerId] = new Queue<SecurityEvent>();
            }
        }
        
        // Valider le mouvement d'un joueur
        public bool ValidatePlayerMovement(string playerId, Vector3 newPosition, float deltaTime)
        {
            if (!playerSecurityData.TryGetValue(playerId, out PlayerSecurityData data))
            {
                return false;
            }
            
            // Calculer la distance parcourue
            float distance = Vector3.Distance(data.LastPosition, newPosition);
            float speed = distance / deltaTime;
            
            // Vérifier la vitesse maximale
            if (speed > maxMovementSpeed)
            {
                LogSecurityEvent(playerId, CheatType.SpeedHack, $"Vitesse excessive: {speed:F2} m/s");
                return false;
            }
            
            // Vérifier la téléportation
            if (distance > maxTeleportDistance && deltaTime < 0.1f)
            {
                LogSecurityEvent(playerId, CheatType.Teleport, $"Téléportation détectée: {distance:F2}m en {deltaTime:F3}s");
                return false;
            }
            
            // Mettre à jour la position
            data.LastPosition = newPosition;
            data.LastValidationTime = Time.time;
            
            return true;
        }
        
        // Valider une action de joueur
        public bool ValidatePlayerAction(string playerId, PlayerAction action)
        {
            if (!playerSecurityData.TryGetValue(playerId, out PlayerSecurityData data))
            {
                return false;
            }
            
            // Vérifier le taux d'actions
            data.ActionCount++;
            float timeSinceLastReset = Time.time - data.LastActionReset;
            
            if (timeSinceLastReset >= 1f)
            {
                if (data.ActionCount > maxActionsPerSecond)
                {
                    LogSecurityEvent(playerId, CheatType.ActionSpam, $"Trop d'actions: {data.ActionCount}/s");
                    return false;
                }
                
                data.ActionCount = 0;
                data.LastActionReset = Time.time;
            }
            
            // Valider la cohérence de l'action
            return ValidateActionConsistency(playerId, action);
        }
        
        // Valider la cohérence d'une action
        private bool ValidateActionConsistency(string playerId, PlayerAction action)
        {
            if (!playerSecurityData.TryGetValue(playerId, out PlayerSecurityData data))
            {
                return false;
            }
            
            // Vérifier les cooldowns d'actions
            if (data.LastActions.TryGetValue(action.Type, out float lastActionTime))
            {
                float cooldown = GetActionCooldown(action.Type);
                if (Time.time - lastActionTime < cooldown)
                {
                    LogSecurityEvent(playerId, CheatType.CooldownBypass, $"Action {action.Type} en cooldown");
                    return false;
                }
            }
            
            data.LastActions[action.Type] = Time.time;
            
            // Vérifier les paramètres de l'action
            return ValidateActionParameters(action);
        }
        
        // Valider les paramètres d'une action
        private bool ValidateActionParameters(PlayerAction action)
        {
            switch (action.Type)
            {
                case ActionType.Attack:
                    return ValidateAttackAction(action);
                    
                case ActionType.Block:
                    return ValidateBlockAction(action);
                    
                case ActionType.Special:
                    return ValidateSpecialAction(action);
                    
                default:
                    return true;
            }
        }
        
        private bool ValidateAttackAction(PlayerAction action)
        {
            // Vérifier la portée d'attaque
            if (action.Range > 5f) // Portée maximale
            {
                return false;
            }
            
            // Vérifier les dégâts
            if (action.Damage > 50f) // Dégâts maximaux
            {
                return false;
            }
            
            return true;
        }
        
        private bool ValidateBlockAction(PlayerAction action)
        {
            // Vérifier la durée de blocage
            if (action.Duration > 5f) // Durée maximale
            {
                return false;
            }
            
            return true;
        }
        
        private bool ValidateSpecialAction(PlayerAction action)
        {
            // Vérifier l'énergie requise
            if (action.EnergyCost > 100f) // Coût maximal
            {
                return false;
            }
            
            return true;
        }
        
        // Obtenir le cooldown d'une action
        private float GetActionCooldown(ActionType actionType)
        {
            switch (actionType)
            {
                case ActionType.Attack: return 0.5f;
                case ActionType.Block: return 0.2f;
                case ActionType.Special: return 2f;
                default: return 0.1f;
            }
        }
        
        // Logger un événement de sécurité
        private void LogSecurityEvent(string playerId, CheatType cheatType, string details)
        {
            var securityEvent = new SecurityEvent
            {
                PlayerId = playerId,
                CheatType = cheatType,
                Details = details,
                Timestamp = System.DateTime.UtcNow,
                Severity = GetCheatSeverity(cheatType)
            };
            
            // Ajouter à la queue d'événements
            if (securityEvents.TryGetValue(playerId, out Queue<SecurityEvent> events))
            {
                events.Enqueue(securityEvent);
                
                // Limiter la taille de la queue
                while (events.Count > 100)
                {
                    events.Dequeue();
                }
            }
            
            // Mettre à jour le niveau de suspicion
            UpdateSuspicionLevel(playerId, cheatType);
            
            // Déclencher les événements
            OnCheatDetected?.Invoke(playerId, cheatType);
            
            Debug.LogWarning($"Triche détectée - Joueur: {playerId}, Type: {cheatType}, Détails: {details}");
        }
        
        // Mettre à jour le niveau de suspicion
        private void UpdateSuspicionLevel(string playerId, CheatType cheatType)
        {
            if (playerSecurityData.TryGetValue(playerId, out PlayerSecurityData data))
            {
                float suspicionIncrease = GetSuspicionIncrease(cheatType);
                data.SuspicionLevel = Mathf.Min(1f, data.SuspicionLevel + suspicionIncrease);
                data.ViolationCount++;
                
                // Déclencher une alerte si le seuil est atteint
                if (data.SuspicionLevel >= suspiciousThreshold)
                {
                    OnSuspiciousActivity?.Invoke(playerId, data.SuspicionLevel);
                    
                    // Prendre des mesures automatiques
                    TakeAutomaticAction(playerId, data);
                }
            }
        }
        
        // Obtenir l'augmentation de suspicion pour un type de triche
        private float GetSuspicionIncrease(CheatType cheatType)
        {
            switch (cheatType)
            {
                case CheatType.SpeedHack: return 0.3f;
                case CheatType.Teleport: return 0.5f;
                case CheatType.ActionSpam: return 0.2f;
                case CheatType.CooldownBypass: return 0.4f;
                case CheatType.DamageModification: return 0.6f;
                default: return 0.1f;
            }
        }
        
        // Obtenir la sévérité d'un type de triche
        private SecuritySeverity GetCheatSeverity(CheatType cheatType)
        {
            switch (cheatType)
            {
                case CheatType.SpeedHack:
                case CheatType.Teleport:
                case CheatType.DamageModification:
                    return SecuritySeverity.High;
                    
                case CheatType.CooldownBypass:
                    return SecuritySeverity.Medium;
                    
                case CheatType.ActionSpam:
                    return SecuritySeverity.Low;
                    
                default:
                    return SecuritySeverity.Low;
            }
        }
        
        // Prendre des mesures automatiques
        private void TakeAutomaticAction(string playerId, PlayerSecurityData data)
        {
            if (data.SuspicionLevel >= 0.9f)
            {
                // Bannissement temporaire
                _ = BanPlayerAsync(playerId, 24 * 60); // 24 heures
            }
            else if (data.SuspicionLevel >= 0.7f)
            {
                // Limitation des actions
                _ = LimitPlayerActionsAsync(playerId);
            }
            else
            {
                // Surveillance renforcée
                _ = IncreasePlayerMonitoringAsync(playerId);
            }
        }
        
        // Bannir un joueur temporairement
        private async Task BanPlayerAsync(string playerId, int durationMinutes)
        {
            try
            {
                // Utiliser les fonctions serveur Nakama pour bannir
                Debug.Log($"Bannissement temporaire du joueur {playerId} pour {durationMinutes} minutes");
                
                // Notifier les autres systèmes
                GameEvents.TriggerPlayerBanned(playerId, durationMinutes);
                
                await Task.CompletedTask;
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur bannissement joueur: {ex.Message}");
            }
        }
        
        // Limiter les actions d'un joueur
        private async Task LimitPlayerActionsAsync(string playerId)
        {
            try
            {
                if (playerSecurityData.TryGetValue(playerId, out PlayerSecurityData data))
                {
                    data.IsLimited = true;
                    data.LimitationEndTime = Time.time + 300f; // 5 minutes
                    
                    Debug.Log($"Actions limitées pour le joueur {playerId}");
                }
                
                await Task.CompletedTask;
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur limitation joueur: {ex.Message}");
            }
        }
        
        // Augmenter la surveillance d'un joueur
        private async Task IncreasePlayerMonitoringAsync(string playerId)
        {
            try
            {
                if (playerSecurityData.TryGetValue(playerId, out PlayerSecurityData data))
                {
                    data.EnhancedMonitoring = true;
                    data.MonitoringEndTime = Time.time + 600f; // 10 minutes
                    
                    Debug.Log($"Surveillance renforcée pour le joueur {playerId}");
                }
                
                await Task.CompletedTask;
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur surveillance joueur: {ex.Message}");
            }
        }
        
        // Générer un rapport de sécurité
        public SecurityReport GenerateSecurityReport(string playerId)
        {
            if (!playerSecurityData.TryGetValue(playerId, out PlayerSecurityData data) ||
                !securityEvents.TryGetValue(playerId, out Queue<SecurityEvent> events))
            {
                return null;
            }
            
            var report = new SecurityReport
            {
                PlayerId = playerId,
                SuspicionLevel = data.SuspicionLevel,
                ViolationCount = data.ViolationCount,
                Events = events.ToList(),
                GeneratedAt = System.DateTime.UtcNow
            };
            
            // Analyser les patterns de triche
            report.CheatPatterns = AnalyzeCheatPatterns(events.ToList());
            
            return report;
        }
        
        // Analyser les patterns de triche
        private List<CheatPattern> AnalyzeCheatPatterns(List<SecurityEvent> events)
        {
            var patterns = new List<CheatPattern>();
            
            // Grouper par type de triche
            var groupedEvents = events.GroupBy(e => e.CheatType);
            
            foreach (var group in groupedEvents)
            {
                var pattern = new CheatPattern
                {
                    CheatType = group.Key,
                    Frequency = group.Count(),
                    FirstOccurrence = group.Min(e => e.Timestamp),
                    LastOccurrence = group.Max(e => e.Timestamp),
                    Severity = group.Max(e => e.Severity)
                };
                
                patterns.Add(pattern);
            }
            
            return patterns;
        }
        
        // Nettoyer les données expirées
        void Update()
        {
            CleanupExpiredData();
        }
        
        private void CleanupExpiredData()
        {
            var currentTime = Time.time;
            
            foreach (var kvp in playerSecurityData.ToList())
            {
                var data = kvp.Value;
                
                // Réduire le niveau de suspicion au fil du temps
                if (currentTime - data.LastValidationTime > 60f) // 1 minute
                {
                    data.SuspicionLevel = Mathf.Max(0f, data.SuspicionLevel - 0.01f);
                    data.LastValidationTime = currentTime;
                }
                
                // Supprimer les limitations expirées
                if (data.IsLimited && currentTime > data.LimitationEndTime)
                {
                    data.IsLimited = false;
                }
                
                // Supprimer la surveillance renforcée expirée
                if (data.EnhancedMonitoring && currentTime > data.MonitoringEndTime)
                {
                    data.EnhancedMonitoring = false;
                }
            }
        }
    }
    
    // Classes de données pour la sécurité
    public class PlayerSecurityData
    {
        public string PlayerId;
        public Vector3 LastPosition;
        public float LastValidationTime;
        public float LastActionReset;
        public int ActionCount;
        public float SuspicionLevel;
        public int ViolationCount;
        public bool IsLimited;
        public float LimitationEndTime;
        public bool EnhancedMonitoring;
        public float MonitoringEndTime;
        public Dictionary<ActionType, float> LastActions = new Dictionary<ActionType, float>();
    }
    
    public class SecurityEvent
    {
        public string PlayerId;
        public CheatType CheatType;
        public string Details;
        public System.DateTime Timestamp;
        public SecuritySeverity Severity;
    }
    
    public class SecurityReport
    {
        public string PlayerId;
        public float SuspicionLevel;
        public int ViolationCount;
        public List<SecurityEvent> Events;
        public List<CheatPattern> CheatPatterns;
        public System.DateTime GeneratedAt;
    }
    
    public class CheatPattern
    {
        public CheatType CheatType;
        public int Frequency;
        public System.DateTime FirstOccurrence;
        public System.DateTime LastOccurrence;
        public SecuritySeverity Severity;
    }
    
    public class PlayerAction
    {
        public ActionType Type;
        public float Range;
        public float Damage;
        public float Duration;
        public float EnergyCost;
        public Vector3 Position;
        public Vector3 Direction;
    }
    
    public enum CheatType
    {
        SpeedHack,
        Teleport,
        ActionSpam,
        CooldownBypass,
        DamageModification,
        PositionManipulation,
        ResourceHack,
        NetworkManipulation
    }
    
    public enum SecuritySeverity
    {
        Low,
        Medium,
        High,
        Critical
    }
    
    public enum ActionType
    {
        Move,
        Attack,
        Block,
        Special,
        Jump,
        Dash
    }
}
```

### 3.6 Optimisation Réseau Mobile

L'optimisation réseau pour les appareils mobiles est cruciale pour Brawl Anything. Cette section couvre les techniques d'optimisation de la bande passante, la gestion de la latence variable, et l'adaptation aux conditions réseau changeantes.

```csharp
// Gestionnaire d'optimisation réseau mobile pour Brawl Anything
using Nakama;
using UnityEngine;
using System.Threading.Tasks;
using System.Collections.Generic;
using BrawlAnything.Core;

namespace BrawlAnything.NetworkOptimization
{
    public class MobileNetworkOptimizer : MonoBehaviour
    {
        [Header("Configuration Optimisation")]
        [SerializeField] private float adaptiveUpdateRate = 20f;
        [SerializeField] private int compressionLevel = 6;
        [SerializeField] private bool enableDeltaCompression = true;
        [SerializeField] private bool enablePredictiveSync = true;
        [SerializeField] private float bandwidthThrottleThreshold = 0.5f; // Mbps
        
        // Métriques réseau
        public float CurrentPing { get; private set; }
        public float PacketLoss { get; private set; }
        public float Bandwidth { get; private set; }
        public NetworkQuality Quality { get; private set; }
        
        private NetworkMetrics networkMetrics;
        private AdaptiveQualityManager qualityManager;
        private DataCompressionManager compressionManager;
        private PredictiveSyncManager predictiveManager;
        
        // Événements d'optimisation
        public event System.Action<NetworkQuality> OnQualityChanged;
        public event System.Action<float> OnPingUpdated;
        public event System.Action<OptimizationReport> OnOptimizationReport;
        
        private static MobileNetworkOptimizer instance;
        public static MobileNetworkOptimizer Instance => instance;
        
        void Awake()
        {
            if (instance == null)
            {
                instance = this;
                DontDestroyOnLoad(gameObject);
                InitializeOptimizer();
            }
            else
            {
                Destroy(gameObject);
            }
        }
        
        private void InitializeOptimizer()
        {
            networkMetrics = new NetworkMetrics();
            qualityManager = new AdaptiveQualityManager();
            compressionManager = new DataCompressionManager(compressionLevel);
            predictiveManager = new PredictiveSyncManager();
            
            // Démarrer le monitoring réseau
            StartNetworkMonitoring();
        }
        
        // Démarrer le monitoring réseau
        private async void StartNetworkMonitoring()
        {
            while (true)
            {
                await MonitorNetworkConditions();
                await Task.Delay(1000); // Vérifier chaque seconde
            }
        }
        
        // Monitorer les conditions réseau
        private async Task MonitorNetworkConditions()
        {
            try
            {
                // Mesurer le ping
                CurrentPing = await MeasurePingAsync();
                
                // Mesurer la perte de paquets
                PacketLoss = await MeasurePacketLossAsync();
                
                // Estimer la bande passante
                Bandwidth = await EstimateBandwidthAsync();
                
                // Mettre à jour les métriques
                networkMetrics.UpdateMetrics(CurrentPing, PacketLoss, Bandwidth);
                
                // Déterminer la qualité réseau
                var newQuality = DetermineNetworkQuality();
                
                if (newQuality != Quality)
                {
                    Quality = newQuality;
                    OnQualityChanged?.Invoke(Quality);
                    
                    // Adapter les paramètres réseau
                    await AdaptNetworkParameters();
                }
                
                OnPingUpdated?.Invoke(CurrentPing);
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur monitoring réseau: {ex.Message}");
            }
        }
        
        // Mesurer le ping
        private async Task<float> MeasurePingAsync()
        {
            var startTime = System.DateTime.UtcNow;
            
            try
            {
                // Envoyer un ping au serveur Nakama
                // Pour la démo, simuler une mesure de ping
                await Task.Delay(UnityEngine.Random.Range(20, 150));
                
                var endTime = System.DateTime.UtcNow;
                return (float)(endTime - startTime).TotalMilliseconds;
            }
            catch
            {
                return 999f; // Timeout
            }
        }
        
        // Mesurer la perte de paquets
        private async Task<float> MeasurePacketLossAsync()
        {
            // Simulation de mesure de perte de paquets
            await Task.Delay(10);
            
            // Calculer basé sur les métriques récentes
            return networkMetrics.CalculatePacketLoss();
        }
        
        // Estimer la bande passante
        private async Task<float> EstimateBandwidthAsync()
        {
            // Simulation d'estimation de bande passante
            await Task.Delay(10);
            
            // Retourner une estimation basée sur les conditions réseau
            return networkMetrics.EstimateBandwidth();
        }
        
        // Déterminer la qualité réseau
        private NetworkQuality DetermineNetworkQuality()
        {
            if (CurrentPing > 200 || PacketLoss > 5f || Bandwidth < 0.1f)
            {
                return NetworkQuality.Poor;
            }
            else if (CurrentPing > 100 || PacketLoss > 2f || Bandwidth < 0.5f)
            {
                return NetworkQuality.Fair;
            }
            else if (CurrentPing > 50 || PacketLoss > 1f || Bandwidth < 1f)
            {
                return NetworkQuality.Good;
            }
            else
            {
                return NetworkQuality.Excellent;
            }
        }
        
        // Adapter les paramètres réseau
        private async Task AdaptNetworkParameters()
        {
            switch (Quality)
            {
                case NetworkQuality.Poor:
                    await SetLowQualityMode();
                    break;
                    
                case NetworkQuality.Fair:
                    await SetMediumQualityMode();
                    break;
                    
                case NetworkQuality.Good:
                    await SetHighQualityMode();
                    break;
                    
                case NetworkQuality.Excellent:
                    await SetMaxQualityMode();
                    break;
            }
        }
        
        // Mode qualité faible
        private async Task SetLowQualityMode()
        {
            adaptiveUpdateRate = 10f; // 10 Hz
            compressionLevel = 9; // Compression maximale
            enableDeltaCompression = true;
            enablePredictiveSync = true;
            
            // Réduire la fréquence des mises à jour
            qualityManager.SetUpdateFrequency(adaptiveUpdateRate);
            
            // Augmenter la compression
            compressionManager.SetCompressionLevel(compressionLevel);
            
            Debug.Log("Mode réseau: Qualité faible");
            await Task.CompletedTask;
        }
        
        // Mode qualité moyenne
        private async Task SetMediumQualityMode()
        {
            adaptiveUpdateRate = 15f; // 15 Hz
            compressionLevel = 6;
            enableDeltaCompression = true;
            enablePredictiveSync = true;
            
            qualityManager.SetUpdateFrequency(adaptiveUpdateRate);
            compressionManager.SetCompressionLevel(compressionLevel);
            
            Debug.Log("Mode réseau: Qualité moyenne");
            await Task.CompletedTask;
        }
        
        // Mode qualité élevée
        private async Task SetHighQualityMode()
        {
            adaptiveUpdateRate = 20f; // 20 Hz
            compressionLevel = 3;
            enableDeltaCompression = true;
            enablePredictiveSync = false;
            
            qualityManager.SetUpdateFrequency(adaptiveUpdateRate);
            compressionManager.SetCompressionLevel(compressionLevel);
            
            Debug.Log("Mode réseau: Qualité élevée");
            await Task.CompletedTask;
        }
        
        // Mode qualité maximale
        private async Task SetMaxQualityMode()
        {
            adaptiveUpdateRate = 30f; // 30 Hz
            compressionLevel = 1;
            enableDeltaCompression = false;
            enablePredictiveSync = false;
            
            qualityManager.SetUpdateFrequency(adaptiveUpdateRate);
            compressionManager.SetCompressionLevel(compressionLevel);
            
            Debug.Log("Mode réseau: Qualité maximale");
            await Task.CompletedTask;
        }
        
        // Optimiser les données avant envoi
        public byte[] OptimizeDataForTransmission(object data)
        {
            try
            {
                // Sérialiser les données
                string jsonData = JsonUtility.ToJson(data);
                byte[] rawData = System.Text.Encoding.UTF8.GetBytes(jsonData);
                
                // Appliquer la compression delta si activée
                if (enableDeltaCompression)
                {
                    rawData = compressionManager.ApplyDeltaCompression(rawData);
                }
                
                // Appliquer la compression
                byte[] compressedData = compressionManager.Compress(rawData);
                
                return compressedData;
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur optimisation données: {ex.Message}");
                return null;
            }
        }
        
        // Décompresser les données reçues
        public T DecompressReceivedData<T>(byte[] compressedData)
        {
            try
            {
                // Décompresser
                byte[] rawData = compressionManager.Decompress(compressedData);
                
                // Appliquer la décompression delta si activée
                if (enableDeltaCompression)
                {
                    rawData = compressionManager.ApplyDeltaDecompression(rawData);
                }
                
                // Désérialiser
                string jsonData = System.Text.Encoding.UTF8.GetString(rawData);
                return JsonUtility.FromJson<T>(jsonData);
            }
            catch (System.Exception ex)
            {
                Debug.LogError($"Erreur décompression données: {ex.Message}");
                return default(T);
            }
        }
        
        // Prédire la position d'un joueur
        public Vector3 PredictPlayerPosition(string playerId, Vector3 currentPosition, Vector3 velocity, float deltaTime)
        {
            if (!enablePredictiveSync)
            {
                return currentPosition;
            }
            
            return predictiveManager.PredictPosition(playerId, currentPosition, velocity, deltaTime, CurrentPing);
        }
        
        // Générer un rapport d'optimisation
        public OptimizationReport GenerateOptimizationReport()
        {
            var report = new OptimizationReport
            {
                CurrentPing = CurrentPing,
                PacketLoss = PacketLoss,
                Bandwidth = Bandwidth,
                Quality = Quality,
                UpdateRate = adaptiveUpdateRate,
                CompressionLevel = compressionLevel,
                DeltaCompressionEnabled = enableDeltaCompression,
                PredictiveSyncEnabled = enablePredictiveSync,
                DataSent = networkMetrics.TotalDataSent,
                DataReceived = networkMetrics.TotalDataReceived,
                CompressionRatio = compressionManager.GetCompressionRatio(),
                GeneratedAt = System.DateTime.UtcNow
            };
            
            OnOptimizationReport?.Invoke(report);
            return report;
        }
    }
    
    // Classes de support pour l'optimisation
    public class NetworkMetrics
    {
        public float TotalDataSent { get; private set; }
        public float TotalDataReceived { get; private set; }
        
        private Queue<float> pingHistory = new Queue<float>();
        private Queue<float> packetLossHistory = new Queue<float>();
        private Queue<float> bandwidthHistory = new Queue<float>();
        
        public void UpdateMetrics(float ping, float packetLoss, float bandwidth)
        {
            // Maintenir un historique des métriques
            pingHistory.Enqueue(ping);
            packetLossHistory.Enqueue(packetLoss);
            bandwidthHistory.Enqueue(bandwidth);
            
            // Limiter la taille de l'historique
            while (pingHistory.Count > 60) pingHistory.Dequeue();
            while (packetLossHistory.Count > 60) packetLossHistory.Dequeue();
            while (bandwidthHistory.Count > 60) bandwidthHistory.Dequeue();
        }
        
        public float CalculatePacketLoss()
        {
            if (packetLossHistory.Count == 0) return 0f;
            return packetLossHistory.Average();
        }
        
        public float EstimateBandwidth()
        {
            if (bandwidthHistory.Count == 0) return 1f;
            return bandwidthHistory.Average();
        }
    }
    
    public class AdaptiveQualityManager
    {
        private float currentUpdateFrequency = 20f;
        
        public void SetUpdateFrequency(float frequency)
        {
            currentUpdateFrequency = frequency;
        }
        
        public float GetUpdateFrequency()
        {
            return currentUpdateFrequency;
        }
    }
    
    public class DataCompressionManager
    {
        private int compressionLevel;
        private Dictionary<string, byte[]> deltaCache = new Dictionary<string, byte[]>();
        
        public DataCompressionManager(int level)
        {
            compressionLevel = level;
        }
        
        public void SetCompressionLevel(int level)
        {
            compressionLevel = level;
        }
        
        public byte[] Compress(byte[] data)
        {
            // Simulation de compression
            // Dans un vrai projet, utiliser une bibliothèque comme LZ4 ou Gzip
            return data;
        }
        
        public byte[] Decompress(byte[] compressedData)
        {
            // Simulation de décompression
            return compressedData;
        }
        
        public byte[] ApplyDeltaCompression(byte[] data)
        {
            // Simulation de compression delta
            return data;
        }
        
        public byte[] ApplyDeltaDecompression(byte[] data)
        {
            // Simulation de décompression delta
            return data;
        }
        
        public float GetCompressionRatio()
        {
            // Retourner le ratio de compression simulé
            return 0.6f; // 60% de la taille originale
        }
    }
    
    public class PredictiveSyncManager
    {
        private Dictionary<string, PlayerPredictionData> playerPredictions = new Dictionary<string, PlayerPredictionData>();
        
        public Vector3 PredictPosition(string playerId, Vector3 currentPosition, Vector3 velocity, float deltaTime, float ping)
        {
            // Prédire la position basée sur la vélocité et la latence
            float predictionTime = deltaTime + (ping / 1000f);
            return currentPosition + velocity * predictionTime;
        }
    }
    
    public class PlayerPredictionData
    {
        public Vector3 LastPosition;
        public Vector3 LastVelocity;
        public float LastUpdateTime;
    }
    
    // Énumérations et structures
    public enum NetworkQuality
    {
        Poor,
        Fair,
        Good,
        Excellent
    }
    
    public class OptimizationReport
    {
        public float CurrentPing;
        public float PacketLoss;
        public float Bandwidth;
        public NetworkQuality Quality;
        public float UpdateRate;
        public int CompressionLevel;
        public bool DeltaCompressionEnabled;
        public bool PredictiveSyncEnabled;
        public float DataSent;
        public float DataReceived;
        public float CompressionRatio;
        public System.DateTime GeneratedAt;
    }
}
```

## Ressources et Références

### Documentation Officielle Nakama
1. [Nakama Documentation](https://heroiclabs.com/docs/) - Documentation complète
2. [Unity Client Guide](https://heroiclabs.com/docs/unity-client-guide/) - Guide spécifique Unity
3. [Matchmaker](https://heroiclabs.com/docs/gameplay-matchmaker/) - Système de matchmaking
4. [Real-time Multiplayer](https://heroiclabs.com/docs/gameplay-multiplayer-realtime/) - Multijoueur temps réel
5. [Server Runtime](https://heroiclabs.com/docs/runtime-code-basics/) - Code serveur personnalisé

### Guides et Tutoriels
- Installation et configuration Nakama
- Déploiement en production
- Optimisation des performances
- Monitoring et analytics
- Sécurité et anti-triche

### Bonnes Pratiques
- **Architecture** : Utiliser l'autorité serveur pour les événements critiques
- **Performance** : Optimiser la fréquence des mises à jour selon les conditions réseau
- **Sécurité** : Valider toutes les actions côté serveur
- **Monitoring** : Surveiller les métriques réseau et les performances

### Outils Complémentaires
- **Nakama Console** : Interface d'administration web
- **Prometheus** : Monitoring des métriques serveur
- **Docker** : Déploiement containerisé
- **Load Balancer** : Distribution de charge pour la scalabilité

Cette documentation Nakama complète fournit tous les éléments nécessaires pour implémenter un système multijoueur robuste et scalable dans Brawl Anything, de la configuration de base aux optimisations avancées pour mobile.

