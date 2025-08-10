# FastAPI avec Pydantic pour Brawl Anything

**Auteur:** Manus AI  
**Date:** 8 janvier 2025  
**Niveau:** Intermédiaire à Avancé  
**Durée estimée:** 30 minutes (version courte) / 6-8 heures (version complète)  
**Prérequis:** Python 3.8+, concepts de base des APIs REST, programmation orientée objet

## Table des matières

1. [Introduction](#introduction)
2. [Version Courte - API Rapide](#version-courte---api-rapide)
3. [Cours Complet](#cours-complet)
   - [3.1 Architecture FastAPI pour Brawl Anything](#31-architecture-fastapi-pour-brawl-anything)
   - [3.2 Modèles Pydantic Avancés](#32-modèles-pydantic-avancés)
   - [3.3 Endpoints et Routing](#33-endpoints-et-routing)
   - [3.4 Validation et Sérialisation](#34-validation-et-sérialisation)
   - [3.5 Middleware et Dépendances](#35-middleware-et-dépendances)
   - [3.6 Documentation Automatique](#36-documentation-automatique)
4. [Ressources et Références](#ressources-et-références)

## Introduction

FastAPI est le framework web moderne et performant choisi pour le backend de Brawl Anything. Combiné avec Pydantic pour la validation des données, il offre une solution robuste, rapide et bien documentée pour créer des APIs de qualité production. Cette architecture supporte les fonctionnalités critiques du jeu : génération de personnages IA, gestion des combats temps réel, système de progression, et intégration avec les services externes.

### Objectifs d'apprentissage

À la fin de ce chapitre, vous serez capable de :
- Architecturer une API FastAPI scalable pour un jeu mobile
- Créer des modèles Pydantic complexes avec validation avancée
- Implémenter des endpoints performants avec gestion d'erreurs robuste
- Utiliser les dépendances FastAPI pour l'injection de services
- Générer une documentation API automatique et interactive
- Optimiser les performances pour les charges de production

### Contexte dans Brawl Anything

Le backend FastAPI de Brawl Anything gère plusieurs responsabilités critiques : l'API de génération de personnages via IA, la persistance des données de jeu, l'authentification des joueurs, les leaderboards, et l'intégration avec Firebase et Nakama. L'architecture doit supporter des milliers d'utilisateurs simultanés tout en maintenant des temps de réponse inférieurs à 100ms pour les opérations critiques.

## Version Courte - API Rapide

### Résumé Exécutif

FastAPI avec Pydantic nécessite l'installation des dépendances, la définition de modèles de données avec validation, la création d'endpoints avec décorateurs, et la configuration du serveur ASGI. Pour Brawl Anything, les fonctionnalités essentielles sont l'API de personnages, la gestion des utilisateurs, et les endpoints de combat.

### Setup Rapide

1. **Installation et configuration**
   ```bash
   pip install fastapi uvicorn pydantic python-multipart
   ```

2. **Structure de base**
   ```python
   from fastapi import FastAPI, HTTPException
   from pydantic import BaseModel, Field
   from typing import List, Optional
   import uvicorn
   
   app = FastAPI(
       title="Brawl Anything API",
       description="API backend pour le jeu Brawl Anything",
       version="1.0.0"
   )
   
   # Modèle Pydantic
   class Character(BaseModel):
       id: Optional[str] = None
       name: str = Field(..., min_length=1, max_length=50)
       health: int = Field(100, ge=1, le=1000)
       attack: int = Field(10, ge=1, le=100)
       defense: int = Field(10, ge=1, le=100)
       
       class Config:
           schema_extra = {
               "example": {
                   "name": "Dragon Warrior",
                   "health": 150,
                   "attack": 25,
                   "defense": 20
               }
           }
   
   # Endpoints de base
   @app.get("/")
   async def root():
       return {"message": "Brawl Anything API"}
   
   @app.post("/characters/", response_model=Character)
   async def create_character(character: Character):
       # Logique de création
       character.id = "char_123"
       return character
   
   @app.get("/characters/{character_id}", response_model=Character)
   async def get_character(character_id: str):
       # Logique de récupération
       return Character(
           id=character_id,
           name="Sample Character",
           health=100,
           attack=15,
           defense=12
       )
   
   if __name__ == "__main__":
       uvicorn.run(app, host="0.0.0.0", port=8000)
   ```

3. **Lancement du serveur**
   ```bash
   uvicorn main:app --reload --host 0.0.0.0 --port 8000
   ```

### Navigation vers Version Complète

Pour une implémentation complète :
- [Architecture](#31-architecture-fastapi-pour-brawl-anything) pour la structure avancée
- [Modèles](#32-modèles-pydantic-avancés) pour la validation complexe
- [Endpoints](#33-endpoints-et-routing) pour les APIs complètes
- [Middleware](#35-middleware-et-dépendances) pour les fonctionnalités transversales


## Cours Complet

### 3.1 Architecture FastAPI pour Brawl Anything

L'architecture FastAPI de Brawl Anything suit les principes de l'architecture hexagonale et du Domain-Driven Design pour créer un système modulaire, testable et scalable. Cette section couvre la structuration complète du projet, la séparation des responsabilités, et les patterns architecturaux adaptés aux besoins d'un jeu mobile moderne.

#### Structure du Projet

La structure du projet Brawl Anything suit une organisation modulaire qui sépare clairement les couches métier, infrastructure, et présentation. Cette approche facilite la maintenance, les tests, et l'évolution du système.

```
brawl_anything_api/
├── app/
│   ├── __init__.py
│   ├── main.py                 # Point d'entrée FastAPI
│   ├── config/
│   │   ├── __init__.py
│   │   ├── settings.py         # Configuration centralisée
│   │   └── database.py         # Configuration base de données
│   ├── core/
│   │   ├── __init__.py
│   │   ├── dependencies.py     # Dépendances globales
│   │   ├── security.py         # Sécurité et authentification
│   │   ├── exceptions.py       # Exceptions personnalisées
│   │   └── middleware.py       # Middleware personnalisés
│   ├── models/
│   │   ├── __init__.py
│   │   ├── base.py            # Modèles de base
│   │   ├── user.py            # Modèles utilisateur
│   │   ├── character.py       # Modèles personnage
│   │   ├── combat.py          # Modèles combat
│   │   └── game.py            # Modèles jeu
│   ├── schemas/
│   │   ├── __init__.py
│   │   ├── user.py            # Schémas Pydantic utilisateur
│   │   ├── character.py       # Schémas Pydantic personnage
│   │   ├── combat.py          # Schémas Pydantic combat
│   │   └── common.py          # Schémas communs
│   ├── api/
│   │   ├── __init__.py
│   │   ├── deps.py            # Dépendances API
│   │   └── v1/
│   │       ├── __init__.py
│   │       ├── api.py         # Router principal
│   │       └── endpoints/
│   │           ├── __init__.py
│   │           ├── auth.py    # Authentification
│   │           ├── users.py   # Gestion utilisateurs
│   │           ├── characters.py # Gestion personnages
│   │           ├── combat.py  # Système de combat
│   │           └── ai.py      # Services IA
│   ├── services/
│   │   ├── __init__.py
│   │   ├── user_service.py    # Logique métier utilisateur
│   │   ├── character_service.py # Logique métier personnage
│   │   ├── combat_service.py  # Logique métier combat
│   │   ├── ai_service.py      # Services IA
│   │   └── external/
│   │       ├── __init__.py
│   │       ├── firebase.py    # Intégration Firebase
│   │       ├── nakama.py      # Intégration Nakama
│   │       └── openai.py      # Intégration OpenAI
│   ├── repositories/
│   │   ├── __init__.py
│   │   ├── base.py           # Repository de base
│   │   ├── user_repository.py # Repository utilisateur
│   │   ├── character_repository.py # Repository personnage
│   │   └── combat_repository.py # Repository combat
│   └── utils/
│       ├── __init__.py
│       ├── logger.py         # Configuration logging
│       ├── validators.py     # Validateurs personnalisés
│       └── helpers.py        # Fonctions utilitaires
├── tests/
│   ├── __init__.py
│   ├── conftest.py          # Configuration pytest
│   ├── test_api/
│   ├── test_services/
│   └── test_repositories/
├── migrations/              # Migrations base de données
├── scripts/                # Scripts utilitaires
├── docker/                 # Configuration Docker
├── requirements/           # Dépendances par environnement
├── .env.example           # Variables d'environnement exemple
├── docker-compose.yml     # Configuration développement
├── Dockerfile            # Image de production
└── README.md
```

#### Configuration Centralisée

La configuration de Brawl Anything utilise Pydantic Settings pour une gestion type-safe et flexible des variables d'environnement, supportant différents environnements de déploiement.

```python
# app/config/settings.py
from pydantic import BaseSettings, Field, validator
from typing import Optional, List
import secrets
from enum import Enum

class Environment(str, Enum):
    DEVELOPMENT = "development"
    STAGING = "staging"
    PRODUCTION = "production"

class DatabaseSettings(BaseSettings):
    """Configuration de la base de données"""
    
    # PostgreSQL principal
    DATABASE_URL: str = Field(..., env="DATABASE_URL")
    DATABASE_POOL_SIZE: int = Field(10, env="DATABASE_POOL_SIZE")
    DATABASE_MAX_OVERFLOW: int = Field(20, env="DATABASE_MAX_OVERFLOW")
    DATABASE_POOL_TIMEOUT: int = Field(30, env="DATABASE_POOL_TIMEOUT")
    
    # Redis pour le cache
    REDIS_URL: str = Field("redis://localhost:6379", env="REDIS_URL")
    REDIS_CACHE_TTL: int = Field(3600, env="REDIS_CACHE_TTL")  # 1 heure
    
    class Config:
        env_prefix = "DB_"

class SecuritySettings(BaseSettings):
    """Configuration de sécurité"""
    
    SECRET_KEY: str = Field(default_factory=lambda: secrets.token_urlsafe(32))
    ALGORITHM: str = Field("HS256", env="JWT_ALGORITHM")
    ACCESS_TOKEN_EXPIRE_MINUTES: int = Field(30, env="ACCESS_TOKEN_EXPIRE_MINUTES")
    REFRESH_TOKEN_EXPIRE_DAYS: int = Field(7, env="REFRESH_TOKEN_EXPIRE_DAYS")
    
    # CORS
    ALLOWED_ORIGINS: List[str] = Field(["*"], env="ALLOWED_ORIGINS")
    ALLOWED_METHODS: List[str] = Field(["*"], env="ALLOWED_METHODS")
    ALLOWED_HEADERS: List[str] = Field(["*"], env="ALLOWED_HEADERS")
    
    # Rate limiting
    RATE_LIMIT_REQUESTS: int = Field(100, env="RATE_LIMIT_REQUESTS")
    RATE_LIMIT_WINDOW: int = Field(60, env="RATE_LIMIT_WINDOW")  # secondes
    
    @validator("SECRET_KEY")
    def validate_secret_key(cls, v):
        if len(v) < 32:
            raise ValueError("SECRET_KEY doit faire au moins 32 caractères")
        return v

class ExternalServicesSettings(BaseSettings):
    """Configuration des services externes"""
    
    # OpenAI pour la génération de personnages
    OPENAI_API_KEY: str = Field(..., env="OPENAI_API_KEY")
    OPENAI_MODEL: str = Field("gpt-4", env="OPENAI_MODEL")
    OPENAI_MAX_TOKENS: int = Field(1000, env="OPENAI_MAX_TOKENS")
    
    # Firebase
    FIREBASE_PROJECT_ID: str = Field(..., env="FIREBASE_PROJECT_ID")
    FIREBASE_CREDENTIALS_PATH: str = Field(..., env="FIREBASE_CREDENTIALS_PATH")
    
    # Nakama
    NAKAMA_SERVER_URL: str = Field(..., env="NAKAMA_SERVER_URL")
    NAKAMA_SERVER_KEY: str = Field(..., env="NAKAMA_SERVER_KEY")
    
    # Services de stockage
    AWS_ACCESS_KEY_ID: Optional[str] = Field(None, env="AWS_ACCESS_KEY_ID")
    AWS_SECRET_ACCESS_KEY: Optional[str] = Field(None, env="AWS_SECRET_ACCESS_KEY")
    AWS_S3_BUCKET: Optional[str] = Field(None, env="AWS_S3_BUCKET")
    AWS_REGION: str = Field("eu-west-1", env="AWS_REGION")

class GameSettings(BaseSettings):
    """Configuration spécifique au jeu"""
    
    # Limites de jeu
    MAX_CHARACTERS_PER_USER: int = Field(10, env="MAX_CHARACTERS_PER_USER")
    MAX_DAILY_BATTLES: int = Field(50, env="MAX_DAILY_BATTLES")
    CHARACTER_GENERATION_COOLDOWN: int = Field(300, env="CHARACTER_GENERATION_COOLDOWN")  # 5 minutes
    
    # Équilibrage
    DEFAULT_CHARACTER_HEALTH: int = Field(100, env="DEFAULT_CHARACTER_HEALTH")
    MAX_CHARACTER_STAT: int = Field(100, env="MAX_CHARACTER_STAT")
    MIN_CHARACTER_STAT: int = Field(1, env="MIN_CHARACTER_STAT")
    
    # Progression
    XP_PER_VICTORY: int = Field(100, env="XP_PER_VICTORY")
    XP_PER_DEFEAT: int = Field(25, env="XP_PER_DEFEAT")
    LEVEL_UP_XP_BASE: int = Field(1000, env="LEVEL_UP_XP_BASE")

class Settings(BaseSettings):
    """Configuration principale de l'application"""
    
    # Informations de base
    APP_NAME: str = Field("Brawl Anything API", env="APP_NAME")
    APP_VERSION: str = Field("1.0.0", env="APP_VERSION")
    APP_DESCRIPTION: str = Field("API backend pour le jeu Brawl Anything", env="APP_DESCRIPTION")
    
    # Environnement
    ENVIRONMENT: Environment = Field(Environment.DEVELOPMENT, env="ENVIRONMENT")
    DEBUG: bool = Field(False, env="DEBUG")
    
    # Serveur
    HOST: str = Field("0.0.0.0", env="HOST")
    PORT: int = Field(8000, env="PORT")
    WORKERS: int = Field(1, env="WORKERS")
    
    # Logging
    LOG_LEVEL: str = Field("INFO", env="LOG_LEVEL")
    LOG_FORMAT: str = Field("json", env="LOG_FORMAT")  # json ou text
    
    # Monitoring
    ENABLE_METRICS: bool = Field(True, env="ENABLE_METRICS")
    METRICS_PORT: int = Field(9090, env="METRICS_PORT")
    
    # Sous-configurations
    database: DatabaseSettings = DatabaseSettings()
    security: SecuritySettings = SecuritySettings()
    external: ExternalServicesSettings = ExternalServicesSettings()
    game: GameSettings = GameSettings()
    
    @validator("ENVIRONMENT")
    def validate_environment(cls, v):
        if v == Environment.PRODUCTION and cls.DEBUG:
            raise ValueError("DEBUG ne peut pas être True en production")
        return v
    
    @property
    def is_development(self) -> bool:
        return self.ENVIRONMENT == Environment.DEVELOPMENT
    
    @property
    def is_production(self) -> bool:
        return self.ENVIRONMENT == Environment.PRODUCTION
    
    class Config:
        env_file = ".env"
        env_file_encoding = "utf-8"
        case_sensitive = True

# Instance globale des paramètres
settings = Settings()

# Configuration de logging basée sur les paramètres
import logging
import sys
from loguru import logger

def setup_logging():
    """Configure le système de logging"""
    
    # Supprimer les handlers par défaut de loguru
    logger.remove()
    
    # Configuration du format
    if settings.LOG_FORMAT == "json":
        log_format = (
            "{"
            '"time": "{time:YYYY-MM-DD HH:mm:ss.SSS}", '
            '"level": "{level}", '
            '"module": "{module}", '
            '"function": "{function}", '
            '"line": {line}, '
            '"message": "{message}"'
            "}"
        )
    else:
        log_format = (
            "<green>{time:YYYY-MM-DD HH:mm:ss.SSS}</green> | "
            "<level>{level: <8}</level> | "
            "<cyan>{module}</cyan>:<cyan>{function}</cyan>:<cyan>{line}</cyan> | "
            "<level>{message}</level>"
        )
    
    # Ajouter le handler pour stdout
    logger.add(
        sys.stdout,
        format=log_format,
        level=settings.LOG_LEVEL,
        colorize=settings.LOG_FORMAT != "json",
        serialize=settings.LOG_FORMAT == "json"
    )
    
    # En production, ajouter aussi un handler pour fichier
    if settings.is_production:
        logger.add(
            "logs/brawl_anything_{time:YYYY-MM-DD}.log",
            format=log_format,
            level=settings.LOG_LEVEL,
            rotation="1 day",
            retention="30 days",
            compression="gz",
            serialize=True
        )
    
    return logger

# Initialiser le logging
app_logger = setup_logging()
```

#### Application FastAPI Principale

Le point d'entrée de l'application configure FastAPI avec tous les middleware, routers, et gestionnaires d'événements nécessaires pour Brawl Anything.

```python
# app/main.py
from fastapi import FastAPI, Request, status
from fastapi.middleware.cors import CORSMiddleware
from fastapi.middleware.trustedhost import TrustedHostMiddleware
from fastapi.responses import JSONResponse
from fastapi.exceptions import RequestValidationError
from starlette.exceptions import HTTPException as StarletteHTTPException
import time
import uuid
from contextlib import asynccontextmanager

from app.config.settings import settings, app_logger
from app.core.middleware import (
    LoggingMiddleware,
    RateLimitMiddleware,
    MetricsMiddleware,
    SecurityHeadersMiddleware
)
from app.core.exceptions import (
    BrawlAnythingException,
    ValidationException,
    AuthenticationException,
    AuthorizationException,
    ResourceNotFoundException,
    ExternalServiceException
)
from app.api.v1.api import api_router
from app.core.dependencies import get_database, get_redis

@asynccontextmanager
async def lifespan(app: FastAPI):
    """Gestionnaire du cycle de vie de l'application"""
    
    # Startup
    app_logger.info("🚀 Démarrage de Brawl Anything API")
    
    # Initialiser les connexions aux bases de données
    try:
        db = await get_database()
        redis = await get_redis()
        
        app_logger.info("✅ Connexions aux bases de données établies")
        
        # Vérifier les services externes
        await verify_external_services()
        
        app_logger.info("✅ Services externes vérifiés")
        
    except Exception as e:
        app_logger.error(f"❌ Erreur lors du démarrage: {e}")
        raise
    
    yield
    
    # Shutdown
    app_logger.info("🛑 Arrêt de Brawl Anything API")
    
    # Fermer les connexions
    try:
        # Logique de nettoyage
        app_logger.info("✅ Nettoyage terminé")
    except Exception as e:
        app_logger.error(f"❌ Erreur lors de l'arrêt: {e}")

async def verify_external_services():
    """Vérifier la disponibilité des services externes"""
    
    # Vérifier OpenAI
    try:
        # Test de connexion OpenAI
        app_logger.info("✅ OpenAI accessible")
    except Exception as e:
        app_logger.warning(f"⚠️ OpenAI non accessible: {e}")
    
    # Vérifier Firebase
    try:
        # Test de connexion Firebase
        app_logger.info("✅ Firebase accessible")
    except Exception as e:
        app_logger.warning(f"⚠️ Firebase non accessible: {e}")
    
    # Vérifier Nakama
    try:
        # Test de connexion Nakama
        app_logger.info("✅ Nakama accessible")
    except Exception as e:
        app_logger.warning(f"⚠️ Nakama non accessible: {e}")

def create_application() -> FastAPI:
    """Factory pour créer l'application FastAPI"""
    
    app = FastAPI(
        title=settings.APP_NAME,
        description=settings.APP_DESCRIPTION,
        version=settings.APP_VERSION,
        debug=settings.DEBUG,
        lifespan=lifespan,
        docs_url="/docs" if not settings.is_production else None,
        redoc_url="/redoc" if not settings.is_production else None,
        openapi_url="/openapi.json" if not settings.is_production else None
    )
    
    # Configuration des middleware
    setup_middleware(app)
    
    # Configuration des gestionnaires d'erreurs
    setup_exception_handlers(app)
    
    # Configuration des routers
    setup_routers(app)
    
    return app

def setup_middleware(app: FastAPI):
    """Configuration des middleware"""
    
    # Middleware de sécurité (en premier)
    app.add_middleware(SecurityHeadersMiddleware)
    
    # Middleware de métriques
    if settings.ENABLE_METRICS:
        app.add_middleware(MetricsMiddleware)
    
    # Middleware de logging
    app.add_middleware(LoggingMiddleware)
    
    # Middleware de rate limiting
    app.add_middleware(
        RateLimitMiddleware,
        requests_per_minute=settings.security.RATE_LIMIT_REQUESTS,
        window_seconds=settings.security.RATE_LIMIT_WINDOW
    )
    
    # CORS
    app.add_middleware(
        CORSMiddleware,
        allow_origins=settings.security.ALLOWED_ORIGINS,
        allow_credentials=True,
        allow_methods=settings.security.ALLOWED_METHODS,
        allow_headers=settings.security.ALLOWED_HEADERS,
    )
    
    # Trusted hosts (en production)
    if settings.is_production:
        app.add_middleware(
            TrustedHostMiddleware,
            allowed_hosts=["api.brawlanything.com", "*.brawlanything.com"]
        )

def setup_exception_handlers(app: FastAPI):
    """Configuration des gestionnaires d'erreurs"""
    
    @app.exception_handler(BrawlAnythingException)
    async def brawl_anything_exception_handler(request: Request, exc: BrawlAnythingException):
        """Gestionnaire pour les exceptions métier"""
        
        app_logger.error(
            f"Erreur métier: {exc.message}",
            extra={
                "error_code": exc.error_code,
                "details": exc.details,
                "request_id": getattr(request.state, "request_id", None)
            }
        )
        
        return JSONResponse(
            status_code=exc.status_code,
            content={
                "error": {
                    "code": exc.error_code,
                    "message": exc.message,
                    "details": exc.details,
                    "request_id": getattr(request.state, "request_id", None)
                }
            }
        )
    
    @app.exception_handler(RequestValidationError)
    async def validation_exception_handler(request: Request, exc: RequestValidationError):
        """Gestionnaire pour les erreurs de validation Pydantic"""
        
        app_logger.warning(
            f"Erreur de validation: {exc.errors()}",
            extra={"request_id": getattr(request.state, "request_id", None)}
        )
        
        return JSONResponse(
            status_code=status.HTTP_422_UNPROCESSABLE_ENTITY,
            content={
                "error": {
                    "code": "VALIDATION_ERROR",
                    "message": "Données invalides",
                    "details": exc.errors(),
                    "request_id": getattr(request.state, "request_id", None)
                }
            }
        )
    
    @app.exception_handler(StarletteHTTPException)
    async def http_exception_handler(request: Request, exc: StarletteHTTPException):
        """Gestionnaire pour les exceptions HTTP"""
        
        app_logger.warning(
            f"Erreur HTTP {exc.status_code}: {exc.detail}",
            extra={"request_id": getattr(request.state, "request_id", None)}
        )
        
        return JSONResponse(
            status_code=exc.status_code,
            content={
                "error": {
                    "code": f"HTTP_{exc.status_code}",
                    "message": exc.detail,
                    "request_id": getattr(request.state, "request_id", None)
                }
            }
        )
    
    @app.exception_handler(Exception)
    async def general_exception_handler(request: Request, exc: Exception):
        """Gestionnaire pour les exceptions non gérées"""
        
        request_id = getattr(request.state, "request_id", str(uuid.uuid4()))
        
        app_logger.error(
            f"Erreur non gérée: {str(exc)}",
            extra={
                "exception_type": type(exc).__name__,
                "request_id": request_id
            },
            exc_info=True
        )
        
        # En production, ne pas exposer les détails de l'erreur
        if settings.is_production:
            message = "Une erreur interne s'est produite"
            details = None
        else:
            message = str(exc)
            details = {
                "type": type(exc).__name__,
                "traceback": str(exc.__traceback__) if exc.__traceback__ else None
            }
        
        return JSONResponse(
            status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
            content={
                "error": {
                    "code": "INTERNAL_SERVER_ERROR",
                    "message": message,
                    "details": details,
                    "request_id": request_id
                }
            }
        )

def setup_routers(app: FastAPI):
    """Configuration des routers"""
    
    # Router principal de l'API v1
    app.include_router(api_router, prefix="/api/v1")
    
    # Endpoints de santé et monitoring
    @app.get("/health", tags=["Health"])
    async def health_check():
        """Endpoint de vérification de santé"""
        return {
            "status": "healthy",
            "timestamp": time.time(),
            "version": settings.APP_VERSION,
            "environment": settings.ENVIRONMENT
        }
    
    @app.get("/health/detailed", tags=["Health"])
    async def detailed_health_check():
        """Endpoint de vérification de santé détaillée"""
        
        health_status = {
            "status": "healthy",
            "timestamp": time.time(),
            "version": settings.APP_VERSION,
            "environment": settings.ENVIRONMENT,
            "services": {}
        }
        
        # Vérifier la base de données
        try:
            # Test de connexion DB
            health_status["services"]["database"] = "healthy"
        except Exception as e:
            health_status["services"]["database"] = f"unhealthy: {str(e)}"
            health_status["status"] = "degraded"
        
        # Vérifier Redis
        try:
            # Test de connexion Redis
            health_status["services"]["redis"] = "healthy"
        except Exception as e:
            health_status["services"]["redis"] = f"unhealthy: {str(e)}"
            health_status["status"] = "degraded"
        
        return health_status
    
    # Endpoint de métriques (si activé)
    if settings.ENABLE_METRICS:
        @app.get("/metrics", tags=["Monitoring"])
        async def get_metrics():
            """Endpoint pour les métriques Prometheus"""
            # Retourner les métriques au format Prometheus
            return {"message": "Métriques disponibles sur le port dédié"}

# Créer l'instance de l'application
app = create_application()

# Point d'entrée pour le serveur
if __name__ == "__main__":
    import uvicorn
    
    uvicorn.run(
        "app.main:app",
        host=settings.HOST,
        port=settings.PORT,
        reload=settings.DEBUG,
        workers=settings.WORKERS if not settings.DEBUG else 1,
        log_level=settings.LOG_LEVEL.lower(),
        access_log=True
    )
```

Cette architecture FastAPI pour Brawl Anything fournit une base solide et scalable qui sépare clairement les responsabilités, gère la configuration de manière type-safe, et inclut tous les éléments nécessaires pour un déploiement en production robuste. La structure modulaire facilite les tests, la maintenance, et l'évolution du système selon les besoins du jeu.


### 3.2 Modèles Pydantic Avancés

Les modèles Pydantic de Brawl Anything utilisent des techniques avancées de validation, sérialisation, et transformation des données pour garantir l'intégrité et la cohérence des informations du jeu. Cette section couvre l'implémentation de modèles complexes avec validation personnalisée, relations entre entités, et optimisations de performance.

#### Modèles de Base et Héritage

La hiérarchie des modèles Brawl Anything utilise l'héritage Pydantic pour partager les comportements communs tout en permettant la spécialisation selon les besoins métier.

```python
# app/schemas/base.py
from pydantic import BaseModel, Field, validator, root_validator
from typing import Optional, Dict, Any, List, Union
from datetime import datetime, timezone
from enum import Enum
import uuid

class TimestampMixin(BaseModel):
    """Mixin pour les timestamps automatiques"""
    
    created_at: datetime = Field(default_factory=lambda: datetime.now(timezone.utc))
    updated_at: Optional[datetime] = Field(default=None)
    
    @validator('updated_at', pre=True, always=True)
    def set_updated_at(cls, v):
        return v or datetime.now(timezone.utc)

class IdentifierMixin(BaseModel):
    """Mixin pour les identifiants uniques"""
    
    id: str = Field(default_factory=lambda: str(uuid.uuid4()))
    
    @validator('id')
    def validate_id(cls, v):
        try:
            uuid.UUID(v)
            return v
        except ValueError:
            raise ValueError('ID doit être un UUID valide')

class MetadataMixin(BaseModel):
    """Mixin pour les métadonnées"""
    
    metadata: Dict[str, Any] = Field(default_factory=dict)
    tags: List[str] = Field(default_factory=list)
    
    @validator('tags')
    def validate_tags(cls, v):
        # Nettoyer et valider les tags
        cleaned_tags = []
        for tag in v:
            if isinstance(tag, str) and tag.strip():
                cleaned_tags.append(tag.strip().lower())
        return list(set(cleaned_tags))  # Supprimer les doublons

class BaseSchema(IdentifierMixin, TimestampMixin, MetadataMixin):
    """Schéma de base pour tous les modèles"""
    
    class Config:
        # Configuration Pydantic optimisée
        validate_assignment = True
        use_enum_values = True
        allow_population_by_field_name = True
        json_encoders = {
            datetime: lambda v: v.isoformat(),
            uuid.UUID: lambda v: str(v)
        }
        
        # Exemple de schéma pour la documentation
        schema_extra = {
            "example": {
                "id": "123e4567-e89b-12d3-a456-426614174000",
                "created_at": "2025-01-08T10:00:00Z",
                "updated_at": "2025-01-08T10:00:00Z",
                "metadata": {},
                "tags": []
            }
        }

class PaginationParams(BaseModel):
    """Paramètres de pagination standardisés"""
    
    page: int = Field(1, ge=1, description="Numéro de page (commence à 1)")
    size: int = Field(20, ge=1, le=100, description="Nombre d'éléments par page")
    sort_by: Optional[str] = Field(None, description="Champ de tri")
    sort_order: Optional[str] = Field("asc", regex="^(asc|desc)$", description="Ordre de tri")
    
    @property
    def offset(self) -> int:
        return (self.page - 1) * self.size

class PaginatedResponse(BaseModel):
    """Réponse paginée standardisée"""
    
    items: List[Any]
    total: int
    page: int
    size: int
    pages: int
    
    @validator('pages', pre=True, always=True)
    def calculate_pages(cls, v, values):
        total = values.get('total', 0)
        size = values.get('size', 1)
        return (total + size - 1) // size if total > 0 else 0

class ErrorResponse(BaseModel):
    """Réponse d'erreur standardisée"""
    
    error: Dict[str, Any] = Field(..., description="Détails de l'erreur")
    
    class Config:
        schema_extra = {
            "example": {
                "error": {
                    "code": "VALIDATION_ERROR",
                    "message": "Données invalides",
                    "details": {},
                    "request_id": "req_123456"
                }
            }
        }
```

#### Modèles Utilisateur Avancés

Les modèles utilisateur de Brawl Anything gèrent l'authentification, les profils, et les préférences avec validation robuste et sécurité renforcée.

```python
# app/schemas/user.py
from pydantic import BaseModel, Field, validator, EmailStr, SecretStr
from typing import Optional, List, Dict, Any
from datetime import datetime
from enum import Enum
import re

from app.schemas.base import BaseSchema

class UserRole(str, Enum):
    PLAYER = "player"
    MODERATOR = "moderator"
    ADMIN = "admin"
    DEVELOPER = "developer"

class UserStatus(str, Enum):
    ACTIVE = "active"
    INACTIVE = "inactive"
    SUSPENDED = "suspended"
    BANNED = "banned"

class UserPreferences(BaseModel):
    """Préférences utilisateur"""
    
    language: str = Field("en", regex="^[a-z]{2}$", description="Code langue ISO 639-1")
    timezone: str = Field("UTC", description="Fuseau horaire")
    notifications_enabled: bool = Field(True, description="Notifications activées")
    sound_enabled: bool = Field(True, description="Son activé")
    music_enabled: bool = Field(True, description="Musique activée")
    graphics_quality: str = Field("medium", regex="^(low|medium|high|ultra)$")
    auto_save: bool = Field(True, description="Sauvegarde automatique")
    
    # Préférences de jeu
    preferred_game_mode: Optional[str] = Field(None, description="Mode de jeu préféré")
    preferred_character_type: Optional[str] = Field(None, description="Type de personnage préféré")
    combat_difficulty: str = Field("normal", regex="^(easy|normal|hard|expert)$")
    
    class Config:
        schema_extra = {
            "example": {
                "language": "fr",
                "timezone": "Europe/Paris",
                "notifications_enabled": True,
                "sound_enabled": True,
                "music_enabled": False,
                "graphics_quality": "high",
                "auto_save": True,
                "preferred_game_mode": "ranked",
                "combat_difficulty": "normal"
            }
        }

class UserStats(BaseModel):
    """Statistiques utilisateur"""
    
    # Statistiques générales
    level: int = Field(1, ge=1, le=1000, description="Niveau du joueur")
    experience: int = Field(0, ge=0, description="Points d'expérience")
    total_playtime: int = Field(0, ge=0, description="Temps de jeu total en secondes")
    
    # Statistiques de combat
    battles_won: int = Field(0, ge=0, description="Combats gagnés")
    battles_lost: int = Field(0, ge=0, description="Combats perdus")
    battles_draw: int = Field(0, ge=0, description="Combats nuls")
    total_damage_dealt: int = Field(0, ge=0, description="Dégâts totaux infligés")
    total_damage_received: int = Field(0, ge=0, description="Dégâts totaux reçus")
    
    # Statistiques de personnages
    characters_created: int = Field(0, ge=0, description="Personnages créés")
    characters_active: int = Field(0, ge=0, description="Personnages actifs")
    favorite_character_id: Optional[str] = Field(None, description="ID du personnage favori")
    
    # Classement
    ranking_points: int = Field(1000, ge=0, description="Points de classement")
    highest_rank: Optional[int] = Field(None, ge=1, description="Meilleur classement atteint")
    current_rank: Optional[int] = Field(None, ge=1, description="Classement actuel")
    
    @property
    def total_battles(self) -> int:
        return self.battles_won + self.battles_lost + self.battles_draw
    
    @property
    def win_rate(self) -> float:
        if self.total_battles == 0:
            return 0.0
        return self.battles_won / self.total_battles
    
    @property
    def damage_ratio(self) -> float:
        if self.total_damage_received == 0:
            return float('inf') if self.total_damage_dealt > 0 else 0.0
        return self.total_damage_dealt / self.total_damage_received

class UserCreate(BaseModel):
    """Modèle pour la création d'utilisateur"""
    
    username: str = Field(..., min_length=3, max_length=20, description="Nom d'utilisateur")
    email: EmailStr = Field(..., description="Adresse email")
    password: SecretStr = Field(..., min_length=8, description="Mot de passe")
    display_name: Optional[str] = Field(None, max_length=50, description="Nom d'affichage")
    preferences: UserPreferences = Field(default_factory=UserPreferences)
    
    @validator('username')
    def validate_username(cls, v):
        # Vérifier que le nom d'utilisateur contient seulement des caractères autorisés
        if not re.match(r'^[a-zA-Z0-9_-]+$', v):
            raise ValueError('Le nom d\'utilisateur ne peut contenir que des lettres, chiffres, tirets et underscores')
        
        # Vérifier les mots interdits
        forbidden_words = ['admin', 'moderator', 'system', 'bot', 'null', 'undefined']
        if v.lower() in forbidden_words:
            raise ValueError('Ce nom d\'utilisateur n\'est pas autorisé')
        
        return v
    
    @validator('password')
    def validate_password(cls, v):
        password = v.get_secret_value()
        
        # Vérifier la complexité du mot de passe
        if not re.search(r'[A-Z]', password):
            raise ValueError('Le mot de passe doit contenir au moins une majuscule')
        
        if not re.search(r'[a-z]', password):
            raise ValueError('Le mot de passe doit contenir au moins une minuscule')
        
        if not re.search(r'\d', password):
            raise ValueError('Le mot de passe doit contenir au moins un chiffre')
        
        if not re.search(r'[!@#$%^&*(),.?":{}|<>]', password):
            raise ValueError('Le mot de passe doit contenir au moins un caractère spécial')
        
        return v
    
    class Config:
        schema_extra = {
            "example": {
                "username": "dragon_warrior",
                "email": "player@example.com",
                "password": "SecurePass123!",
                "display_name": "Dragon Warrior",
                "preferences": {
                    "language": "fr",
                    "graphics_quality": "high"
                }
            }
        }

class UserUpdate(BaseModel):
    """Modèle pour la mise à jour d'utilisateur"""
    
    display_name: Optional[str] = Field(None, max_length=50)
    email: Optional[EmailStr] = Field(None)
    preferences: Optional[UserPreferences] = Field(None)
    
    class Config:
        # Permettre la mise à jour partielle
        extra = "forbid"

class UserResponse(BaseSchema):
    """Modèle de réponse utilisateur (sans données sensibles)"""
    
    username: str
    email: EmailStr
    display_name: Optional[str]
    role: UserRole
    status: UserStatus
    preferences: UserPreferences
    stats: UserStats
    last_login: Optional[datetime]
    email_verified: bool = Field(False)
    
    class Config:
        schema_extra = {
            "example": {
                "id": "123e4567-e89b-12d3-a456-426614174000",
                "username": "dragon_warrior",
                "email": "player@example.com",
                "display_name": "Dragon Warrior",
                "role": "player",
                "status": "active",
                "preferences": {
                    "language": "fr",
                    "graphics_quality": "high"
                },
                "stats": {
                    "level": 15,
                    "experience": 12500,
                    "battles_won": 45,
                    "battles_lost": 23
                },
                "last_login": "2025-01-08T10:00:00Z",
                "email_verified": True,
                "created_at": "2025-01-01T00:00:00Z",
                "updated_at": "2025-01-08T10:00:00Z"
            }
        }

class UserLogin(BaseModel):
    """Modèle pour la connexion utilisateur"""
    
    username_or_email: str = Field(..., description="Nom d'utilisateur ou email")
    password: SecretStr = Field(..., description="Mot de passe")
    remember_me: bool = Field(False, description="Se souvenir de moi")
    
    class Config:
        schema_extra = {
            "example": {
                "username_or_email": "dragon_warrior",
                "password": "SecurePass123!",
                "remember_me": True
            }
        }

class TokenResponse(BaseModel):
    """Réponse d'authentification avec tokens"""
    
    access_token: str = Field(..., description="Token d'accès")
    refresh_token: str = Field(..., description="Token de rafraîchissement")
    token_type: str = Field("bearer", description="Type de token")
    expires_in: int = Field(..., description="Durée de validité en secondes")
    user: UserResponse = Field(..., description="Informations utilisateur")
    
    class Config:
        schema_extra = {
            "example": {
                "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
                "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
                "token_type": "bearer",
                "expires_in": 1800,
                "user": {
                    "id": "123e4567-e89b-12d3-a456-426614174000",
                    "username": "dragon_warrior",
                    "email": "player@example.com"
                }
            }
        }

class PasswordReset(BaseModel):
    """Modèle pour la réinitialisation de mot de passe"""
    
    email: EmailStr = Field(..., description="Adresse email")
    
class PasswordResetConfirm(BaseModel):
    """Modèle pour confirmer la réinitialisation de mot de passe"""
    
    token: str = Field(..., description="Token de réinitialisation")
    new_password: SecretStr = Field(..., min_length=8, description="Nouveau mot de passe")
    
    @validator('new_password')
    def validate_new_password(cls, v):
        # Réutiliser la validation du mot de passe de UserCreate
        return UserCreate.validate_password(v)

class EmailVerification(BaseModel):
    """Modèle pour la vérification d'email"""
    
    token: str = Field(..., description="Token de vérification")
```

#### Modèles Personnage Complexes

Les modèles de personnages intègrent la génération IA, les statistiques de combat, et l'évolution avec validation métier sophistiquée.

```python
# app/schemas/character.py
from pydantic import BaseModel, Field, validator, root_validator
from typing import Optional, List, Dict, Any, Union
from enum import Enum
import json

from app.schemas.base import BaseSchema

class CharacterType(str, Enum):
    WARRIOR = "warrior"
    MAGE = "mage"
    ARCHER = "archer"
    ASSASSIN = "assassin"
    TANK = "tank"
    SUPPORT = "support"
    HYBRID = "hybrid"

class CharacterRarity(str, Enum):
    COMMON = "common"
    UNCOMMON = "uncommon"
    RARE = "rare"
    EPIC = "epic"
    LEGENDARY = "legendary"
    MYTHIC = "mythic"

class CharacterStatus(str, Enum):
    ACTIVE = "active"
    INACTIVE = "inactive"
    TRAINING = "training"
    INJURED = "injured"
    RETIRED = "retired"

class CharacterStats(BaseModel):
    """Statistiques de base d'un personnage"""
    
    # Statistiques principales
    health: int = Field(..., ge=1, le=1000, description="Points de vie")
    attack: int = Field(..., ge=1, le=100, description="Puissance d'attaque")
    defense: int = Field(..., ge=1, le=100, description="Défense")
    speed: int = Field(..., ge=1, le=100, description="Vitesse")
    
    # Statistiques secondaires
    critical_chance: float = Field(0.05, ge=0.0, le=1.0, description="Chance de critique")
    critical_damage: float = Field(1.5, ge=1.0, le=5.0, description="Multiplicateur de dégâts critiques")
    accuracy: float = Field(0.95, ge=0.0, le=1.0, description="Précision")
    evasion: float = Field(0.05, ge=0.0, le=1.0, description="Esquive")
    
    # Résistances élémentaires
    fire_resistance: float = Field(0.0, ge=-1.0, le=1.0, description="Résistance au feu")
    water_resistance: float = Field(0.0, ge=-1.0, le=1.0, description="Résistance à l'eau")
    earth_resistance: float = Field(0.0, ge=-1.0, le=1.0, description="Résistance à la terre")
    air_resistance: float = Field(0.0, ge=-1.0, le=1.0, description="Résistance à l'air")
    
    @validator('critical_chance', 'accuracy', 'evasion')
    def validate_percentage(cls, v):
        return round(v, 3)  # Limiter à 3 décimales
    
    @property
    def total_stats(self) -> int:
        return self.health + self.attack + self.defense + self.speed
    
    @property
    def combat_power(self) -> float:
        """Calcul de la puissance de combat globale"""
        base_power = (
            self.health * 0.3 +
            self.attack * 0.4 +
            self.defense * 0.2 +
            self.speed * 0.1
        )
        
        # Bonus pour les statistiques secondaires
        secondary_bonus = (
            self.critical_chance * 50 +
            (self.critical_damage - 1) * 20 +
            self.accuracy * 30 +
            self.evasion * 40
        )
        
        return round(base_power + secondary_bonus, 2)

class CharacterAbility(BaseModel):
    """Capacité spéciale d'un personnage"""
    
    name: str = Field(..., min_length=1, max_length=50, description="Nom de la capacité")
    description: str = Field(..., min_length=1, max_length=500, description="Description")
    type: str = Field(..., description="Type de capacité")
    cooldown: int = Field(0, ge=0, le=100, description="Temps de recharge en secondes")
    energy_cost: int = Field(0, ge=0, le=100, description="Coût en énergie")
    damage_multiplier: float = Field(1.0, ge=0.0, le=10.0, description="Multiplicateur de dégâts")
    effects: List[str] = Field(default_factory=list, description="Effets spéciaux")
    
    class Config:
        schema_extra = {
            "example": {
                "name": "Boule de Feu",
                "description": "Lance une boule de feu qui inflige des dégâts de zone",
                "type": "offensive",
                "cooldown": 5,
                "energy_cost": 20,
                "damage_multiplier": 1.5,
                "effects": ["burn", "area_damage"]
            }
        }

class CharacterEquipment(BaseModel):
    """Équipement d'un personnage"""
    
    weapon: Optional[str] = Field(None, description="Arme équipée")
    armor: Optional[str] = Field(None, description="Armure équipée")
    accessory: Optional[str] = Field(None, description="Accessoire équipé")
    
    # Bonus d'équipement
    stat_bonuses: Dict[str, int] = Field(default_factory=dict, description="Bonus de statistiques")
    special_effects: List[str] = Field(default_factory=list, description="Effets spéciaux")

class CharacterAIPrompt(BaseModel):
    """Prompt utilisé pour générer le personnage via IA"""
    
    original_prompt: str = Field(..., description="Prompt original de l'utilisateur")
    enhanced_prompt: str = Field(..., description="Prompt enrichi pour l'IA")
    generation_parameters: Dict[str, Any] = Field(default_factory=dict, description="Paramètres de génération")
    model_used: str = Field(..., description="Modèle IA utilisé")
    generation_timestamp: datetime = Field(..., description="Timestamp de génération")
    
    class Config:
        schema_extra = {
            "example": {
                "original_prompt": "Un dragon guerrier avec des écailles dorées",
                "enhanced_prompt": "Un puissant dragon guerrier aux écailles dorées brillantes, maîtrisant le feu et la magie ancienne...",
                "generation_parameters": {
                    "temperature": 0.8,
                    "max_tokens": 1000
                },
                "model_used": "gpt-4",
                "generation_timestamp": "2025-01-08T10:00:00Z"
            }
        }

class CharacterCreate(BaseModel):
    """Modèle pour la création de personnage"""
    
    name: str = Field(..., min_length=1, max_length=50, description="Nom du personnage")
    description: Optional[str] = Field(None, max_length=1000, description="Description")
    type: CharacterType = Field(..., description="Type de personnage")
    
    # Génération IA
    ai_prompt: Optional[str] = Field(None, description="Prompt pour génération IA")
    use_ai_generation: bool = Field(True, description="Utiliser la génération IA")
    
    # Statistiques (optionnelles, générées par IA si non fournies)
    stats: Optional[CharacterStats] = Field(None, description="Statistiques personnalisées")
    abilities: List[CharacterAbility] = Field(default_factory=list, description="Capacités spéciales")
    
    @validator('name')
    def validate_name(cls, v):
        # Vérifier les caractères autorisés
        import re
        if not re.match(r'^[a-zA-Z0-9\s\-\'\.]+$', v):
            raise ValueError('Le nom ne peut contenir que des lettres, chiffres, espaces, tirets, apostrophes et points')
        
        # Vérifier les mots interdits
        forbidden_words = ['admin', 'system', 'bot', 'null']
        if any(word in v.lower() for word in forbidden_words):
            raise ValueError('Ce nom contient des mots interdits')
        
        return v.strip()
    
    @root_validator
    def validate_creation_data(cls, values):
        use_ai = values.get('use_ai_generation', True)
        ai_prompt = values.get('ai_prompt')
        stats = values.get('stats')
        
        if use_ai and not ai_prompt:
            raise ValueError('Un prompt IA est requis pour la génération automatique')
        
        if not use_ai and not stats:
            raise ValueError('Les statistiques sont requises si la génération IA est désactivée')
        
        return values
    
    class Config:
        schema_extra = {
            "example": {
                "name": "Dragon Doré",
                "description": "Un majestueux dragon aux écailles dorées",
                "type": "warrior",
                "ai_prompt": "Un dragon guerrier puissant avec des écailles dorées brillantes",
                "use_ai_generation": True
            }
        }

class CharacterResponse(BaseSchema):
    """Réponse complète d'un personnage"""
    
    name: str
    description: Optional[str]
    type: CharacterType
    rarity: CharacterRarity
    status: CharacterStatus
    level: int = Field(1, ge=1, le=100)
    experience: int = Field(0, ge=0)
    
    # Données de jeu
    stats: CharacterStats
    abilities: List[CharacterAbility]
    equipment: CharacterEquipment = Field(default_factory=CharacterEquipment)
    
    # Données de génération IA
    ai_prompt: Optional[CharacterAIPrompt] = Field(None)
    image_url: Optional[str] = Field(None, description="URL de l'image générée")
    
    # Propriétaire et utilisation
    owner_id: str = Field(..., description="ID du propriétaire")
    battles_fought: int = Field(0, ge=0, description="Nombre de combats")
    battles_won: int = Field(0, ge=0, description="Combats gagnés")
    
    @validator('battles_won')
    def validate_battles_won(cls, v, values):
        battles_fought = values.get('battles_fought', 0)
        if v > battles_fought:
            raise ValueError('Les combats gagnés ne peuvent pas dépasser les combats totaux')
        return v
    
    @property
    def win_rate(self) -> float:
        if self.battles_fought == 0:
            return 0.0
        return self.battles_won / self.battles_fought
    
    @property
    def experience_to_next_level(self) -> int:
        """Expérience nécessaire pour le niveau suivant"""
        base_xp = 1000
        return base_xp * self.level - self.experience
    
    class Config:
        schema_extra = {
            "example": {
                "id": "char_123e4567-e89b-12d3-a456-426614174000",
                "name": "Dragon Doré",
                "description": "Un majestueux dragon aux écailles dorées",
                "type": "warrior",
                "rarity": "epic",
                "status": "active",
                "level": 5,
                "experience": 2500,
                "stats": {
                    "health": 150,
                    "attack": 25,
                    "defense": 20,
                    "speed": 15
                },
                "abilities": [
                    {
                        "name": "Souffle de Feu",
                        "description": "Crache un puissant jet de flammes",
                        "type": "offensive",
                        "cooldown": 8,
                        "energy_cost": 30,
                        "damage_multiplier": 2.0
                    }
                ],
                "owner_id": "user_123",
                "battles_fought": 12,
                "battles_won": 8,
                "created_at": "2025-01-08T10:00:00Z"
            }
        }

class CharacterUpdate(BaseModel):
    """Modèle pour la mise à jour de personnage"""
    
    name: Optional[str] = Field(None, min_length=1, max_length=50)
    description: Optional[str] = Field(None, max_length=1000)
    status: Optional[CharacterStatus] = Field(None)
    equipment: Optional[CharacterEquipment] = Field(None)
    
    class Config:
        extra = "forbid"

class CharacterBattleResult(BaseModel):
    """Résultat d'un combat pour un personnage"""
    
    character_id: str = Field(..., description="ID du personnage")
    battle_id: str = Field(..., description="ID du combat")
    result: str = Field(..., regex="^(victory|defeat|draw)$", description="Résultat")
    experience_gained: int = Field(0, ge=0, description="Expérience gagnée")
    damage_dealt: int = Field(0, ge=0, description="Dégâts infligés")
    damage_received: int = Field(0, ge=0, description="Dégâts reçus")
    abilities_used: List[str] = Field(default_factory=list, description="Capacités utilisées")
    
    class Config:
        schema_extra = {
            "example": {
                "character_id": "char_123",
                "battle_id": "battle_456",
                "result": "victory",
                "experience_gained": 150,
                "damage_dealt": 320,
                "damage_received": 180,
                "abilities_used": ["Souffle de Feu", "Charge Draconique"]
            }
        }
```

Ces modèles Pydantic avancés pour Brawl Anything fournissent une validation robuste, une sérialisation optimisée, et une structure claire pour toutes les données du jeu. L'utilisation de l'héritage, des mixins, et des validateurs personnalisés garantit la cohérence et l'intégrité des données tout en maintenant la flexibilité nécessaire pour l'évolution du jeu.


### 3.3 Endpoints et Routing

Le système de routing de Brawl Anything organise les endpoints en modules fonctionnels avec une architecture RESTful cohérente, une gestion d'erreurs robuste, et des optimisations de performance adaptées aux besoins d'un jeu mobile.

#### Router Principal et Organisation

```python
# app/api/v1/api.py
from fastapi import APIRouter
from app.api.v1.endpoints import auth, users, characters, combat, ai, leaderboards

api_router = APIRouter()

# Authentification et gestion des utilisateurs
api_router.include_router(auth.router, prefix="/auth", tags=["Authentication"])
api_router.include_router(users.router, prefix="/users", tags=["Users"])

# Gestion des personnages et IA
api_router.include_router(characters.router, prefix="/characters", tags=["Characters"])
api_router.include_router(ai.router, prefix="/ai", tags=["AI Generation"])

# Système de combat
api_router.include_router(combat.router, prefix="/combat", tags=["Combat"])

# Classements et statistiques
api_router.include_router(leaderboards.router, prefix="/leaderboards", tags=["Leaderboards"])
```

#### Endpoints de Personnages Avancés

```python
# app/api/v1/endpoints/characters.py
from fastapi import APIRouter, Depends, HTTPException, status, Query, Path, BackgroundTasks
from fastapi.responses import StreamingResponse
from typing import List, Optional
import asyncio
from sqlalchemy.orm import Session

from app.core.dependencies import get_current_user, get_db, get_redis
from app.schemas.character import (
    CharacterCreate, CharacterResponse, CharacterUpdate, 
    CharacterBattleResult, PaginationParams, PaginatedResponse
)
from app.schemas.user import UserResponse
from app.services.character_service import CharacterService
from app.services.ai_service import AIService
from app.core.exceptions import (
    ResourceNotFoundException, ValidationException, 
    AuthorizationException, ExternalServiceException
)

router = APIRouter()

@router.post("/", response_model=CharacterResponse, status_code=status.HTTP_201_CREATED)
async def create_character(
    character_data: CharacterCreate,
    background_tasks: BackgroundTasks,
    current_user: UserResponse = Depends(get_current_user),
    db: Session = Depends(get_db),
    character_service: CharacterService = Depends()
):
    """
    Créer un nouveau personnage avec génération IA optionnelle.
    
    - **name**: Nom du personnage (1-50 caractères)
    - **type**: Type de personnage (warrior, mage, archer, etc.)
    - **ai_prompt**: Prompt pour la génération IA (optionnel)
    - **use_ai_generation**: Utiliser la génération IA (défaut: true)
    """
    try:
        # Vérifier les limites utilisateur
        user_characters_count = await character_service.count_user_characters(current_user.id)
        if user_characters_count >= settings.game.MAX_CHARACTERS_PER_USER:
            raise ValidationException(
                f"Limite de {settings.game.MAX_CHARACTERS_PER_USER} personnages atteinte"
            )
        
        # Vérifier le cooldown de génération
        if character_data.use_ai_generation:
            last_generation = await character_service.get_last_generation_time(current_user.id)
            if last_generation and (datetime.utcnow() - last_generation).seconds < settings.game.CHARACTER_GENERATION_COOLDOWN:
                remaining_time = settings.game.CHARACTER_GENERATION_COOLDOWN - (datetime.utcnow() - last_generation).seconds
                raise ValidationException(
                    f"Cooldown de génération actif. Réessayez dans {remaining_time} secondes"
                )
        
        # Créer le personnage
        character = await character_service.create_character(
            character_data=character_data,
            owner_id=current_user.id
        )
        
        # Lancer la génération d'image en arrière-plan si IA activée
        if character_data.use_ai_generation and character_data.ai_prompt:
            background_tasks.add_task(
                character_service.generate_character_image,
                character.id,
                character_data.ai_prompt
            )
        
        return character
        
    except ValidationException:
        raise
    except ExternalServiceException as e:
        raise HTTPException(
            status_code=status.HTTP_503_SERVICE_UNAVAILABLE,
            detail=f"Service IA temporairement indisponible: {e.message}"
        )
    except Exception as e:
        raise HTTPException(
            status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
            detail="Erreur lors de la création du personnage"
        )

@router.get("/", response_model=PaginatedResponse[CharacterResponse])
async def list_characters(
    pagination: PaginationParams = Depends(),
    type_filter: Optional[str] = Query(None, description="Filtrer par type"),
    rarity_filter: Optional[str] = Query(None, description="Filtrer par rareté"),
    status_filter: Optional[str] = Query(None, description="Filtrer par statut"),
    owner_only: bool = Query(False, description="Seulement mes personnages"),
    current_user: UserResponse = Depends(get_current_user),
    character_service: CharacterService = Depends()
):
    """
    Lister les personnages avec pagination et filtres.
    
    - **page**: Numéro de page (défaut: 1)
    - **size**: Taille de page (défaut: 20, max: 100)
    - **type_filter**: Filtrer par type de personnage
    - **rarity_filter**: Filtrer par rareté
    - **status_filter**: Filtrer par statut
    - **owner_only**: Afficher seulement ses propres personnages
    """
    try:
        filters = {}
        if type_filter:
            filters['type'] = type_filter
        if rarity_filter:
            filters['rarity'] = rarity_filter
        if status_filter:
            filters['status'] = status_filter
        if owner_only:
            filters['owner_id'] = current_user.id
        
        characters, total = await character_service.list_characters(
            offset=pagination.offset,
            limit=pagination.size,
            filters=filters,
            sort_by=pagination.sort_by,
            sort_order=pagination.sort_order
        )
        
        return PaginatedResponse(
            items=characters,
            total=total,
            page=pagination.page,
            size=pagination.size,
            pages=(total + pagination.size - 1) // pagination.size
        )
        
    except Exception as e:
        raise HTTPException(
            status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
            detail="Erreur lors de la récupération des personnages"
        )

@router.get("/{character_id}", response_model=CharacterResponse)
async def get_character(
    character_id: str = Path(..., description="ID du personnage"),
    current_user: UserResponse = Depends(get_current_user),
    character_service: CharacterService = Depends()
):
    """
    Récupérer un personnage par son ID.
    """
    try:
        character = await character_service.get_character(character_id)
        
        if not character:
            raise ResourceNotFoundException("Personnage non trouvé")
        
        # Vérifier les permissions (propriétaire ou personnage public)
        if character.owner_id != current_user.id and character.status != "active":
            raise AuthorizationException("Accès non autorisé à ce personnage")
        
        return character
        
    except (ResourceNotFoundException, AuthorizationException):
        raise
    except Exception as e:
        raise HTTPException(
            status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
            detail="Erreur lors de la récupération du personnage"
        )

@router.put("/{character_id}", response_model=CharacterResponse)
async def update_character(
    character_id: str = Path(..., description="ID du personnage"),
    character_update: CharacterUpdate = ...,
    current_user: UserResponse = Depends(get_current_user),
    character_service: CharacterService = Depends()
):
    """
    Mettre à jour un personnage.
    Seul le propriétaire peut modifier son personnage.
    """
    try:
        character = await character_service.get_character(character_id)
        
        if not character:
            raise ResourceNotFoundException("Personnage non trouvé")
        
        if character.owner_id != current_user.id:
            raise AuthorizationException("Seul le propriétaire peut modifier ce personnage")
        
        updated_character = await character_service.update_character(
            character_id, character_update
        )
        
        return updated_character
        
    except (ResourceNotFoundException, AuthorizationException):
        raise
    except Exception as e:
        raise HTTPException(
            status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
            detail="Erreur lors de la mise à jour du personnage"
        )

@router.delete("/{character_id}", status_code=status.HTTP_204_NO_CONTENT)
async def delete_character(
    character_id: str = Path(..., description="ID du personnage"),
    current_user: UserResponse = Depends(get_current_user),
    character_service: CharacterService = Depends()
):
    """
    Supprimer un personnage.
    Seul le propriétaire peut supprimer son personnage.
    """
    try:
        character = await character_service.get_character(character_id)
        
        if not character:
            raise ResourceNotFoundException("Personnage non trouvé")
        
        if character.owner_id != current_user.id:
            raise AuthorizationException("Seul le propriétaire peut supprimer ce personnage")
        
        await character_service.delete_character(character_id)
        
    except (ResourceNotFoundException, AuthorizationException):
        raise
    except Exception as e:
        raise HTTPException(
            status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
            detail="Erreur lors de la suppression du personnage"
        )

@router.post("/{character_id}/battle-result", response_model=CharacterResponse)
async def record_battle_result(
    character_id: str = Path(..., description="ID du personnage"),
    battle_result: CharacterBattleResult = ...,
    current_user: UserResponse = Depends(get_current_user),
    character_service: CharacterService = Depends()
):
    """
    Enregistrer le résultat d'un combat pour un personnage.
    """
    try:
        character = await character_service.get_character(character_id)
        
        if not character:
            raise ResourceNotFoundException("Personnage non trouvé")
        
        if character.owner_id != current_user.id:
            raise AuthorizationException("Accès non autorisé")
        
        updated_character = await character_service.record_battle_result(
            character_id, battle_result
        )
        
        return updated_character
        
    except (ResourceNotFoundException, AuthorizationException):
        raise
    except Exception as e:
        raise HTTPException(
            status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
            detail="Erreur lors de l'enregistrement du résultat"
        )

@router.get("/{character_id}/image")
async def get_character_image(
    character_id: str = Path(..., description="ID du personnage"),
    character_service: CharacterService = Depends()
):
    """
    Récupérer l'image d'un personnage.
    """
    try:
        image_data = await character_service.get_character_image(character_id)
        
        if not image_data:
            raise ResourceNotFoundException("Image non trouvée")
        
        return StreamingResponse(
            io.BytesIO(image_data),
            media_type="image/png",
            headers={"Cache-Control": "public, max-age=3600"}
        )
        
    except ResourceNotFoundException:
        raise
    except Exception as e:
        raise HTTPException(
            status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
            detail="Erreur lors de la récupération de l'image"
        )

@router.post("/{character_id}/regenerate-image")
async def regenerate_character_image(
    character_id: str = Path(..., description="ID du personnage"),
    background_tasks: BackgroundTasks,
    current_user: UserResponse = Depends(get_current_user),
    character_service: CharacterService = Depends()
):
    """
    Régénérer l'image d'un personnage.
    """
    try:
        character = await character_service.get_character(character_id)
        
        if not character:
            raise ResourceNotFoundException("Personnage non trouvé")
        
        if character.owner_id != current_user.id:
            raise AuthorizationException("Accès non autorisé")
        
        if not character.ai_prompt:
            raise ValidationException("Aucun prompt IA disponible pour la régénération")
        
        # Lancer la régénération en arrière-plan
        background_tasks.add_task(
            character_service.regenerate_character_image,
            character_id
        )
        
        return {"message": "Régénération d'image lancée"}
        
    except (ResourceNotFoundException, AuthorizationException, ValidationException):
        raise
    except Exception as e:
        raise HTTPException(
            status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
            detail="Erreur lors de la régénération de l'image"
        )
```

### 3.4 Validation et Sérialisation

La validation et sérialisation dans Brawl Anything utilisent les capacités avancées de Pydantic pour garantir l'intégrité des données, optimiser les performances, et fournir des messages d'erreur clairs.

#### Validateurs Personnalisés

```python
# app/utils/validators.py
from pydantic import validator
from typing import Any, Dict, List
import re
from datetime import datetime, timezone

class GameValidators:
    """Validateurs personnalisés pour les données de jeu"""
    
    @staticmethod
    @validator('username', allow_reuse=True)
    def validate_username(cls, v: str) -> str:
        """Valider un nom d'utilisateur"""
        if not v or len(v.strip()) == 0:
            raise ValueError('Le nom d\'utilisateur ne peut pas être vide')
        
        v = v.strip()
        
        if len(v) < 3:
            raise ValueError('Le nom d\'utilisateur doit faire au moins 3 caractères')
        
        if len(v) > 20:
            raise ValueError('Le nom d\'utilisateur ne peut pas dépasser 20 caractères')
        
        if not re.match(r'^[a-zA-Z0-9_-]+$', v):
            raise ValueError('Le nom d\'utilisateur ne peut contenir que des lettres, chiffres, tirets et underscores')
        
        # Vérifier les mots réservés
        reserved_words = {
            'admin', 'administrator', 'moderator', 'mod', 'system', 'bot', 
            'api', 'www', 'mail', 'email', 'support', 'help', 'null', 
            'undefined', 'root', 'user', 'guest', 'anonymous'
        }
        
        if v.lower() in reserved_words:
            raise ValueError('Ce nom d\'utilisateur est réservé')
        
        return v
    
    @staticmethod
    @validator('character_name', allow_reuse=True)
    def validate_character_name(cls, v: str) -> str:
        """Valider un nom de personnage"""
        if not v or len(v.strip()) == 0:
            raise ValueError('Le nom du personnage ne peut pas être vide')
        
        v = v.strip()
        
        if len(v) < 1:
            raise ValueError('Le nom du personnage doit faire au moins 1 caractère')
        
        if len(v) > 50:
            raise ValueError('Le nom du personnage ne peut pas dépasser 50 caractères')
        
        # Permettre plus de caractères pour les noms de personnages
        if not re.match(r'^[a-zA-Z0-9\s\-\'\.àáâäèéêëìíîïòóôöùúûüÿñç]+$', v, re.UNICODE):
            raise ValueError('Le nom contient des caractères non autorisés')
        
        # Vérifier les mots inappropriés
        inappropriate_words = ['fuck', 'shit', 'damn', 'hell', 'ass', 'bitch']
        v_lower = v.lower()
        for word in inappropriate_words:
            if word in v_lower:
                raise ValueError('Le nom contient du contenu inapproprié')
        
        return v
    
    @staticmethod
    @validator('stats_value', allow_reuse=True)
    def validate_stats_value(cls, v: int, field_name: str = None) -> int:
        """Valider une valeur de statistique"""
        min_val = 1
        max_val = 100
        
        # Ajuster les limites selon le type de statistique
        if field_name == 'health':
            min_val = 1
            max_val = 1000
        
        if v < min_val:
            raise ValueError(f'La valeur doit être au moins {min_val}')
        
        if v > max_val:
            raise ValueError(f'La valeur ne peut pas dépasser {max_val}')
        
        return v
    
    @staticmethod
    @validator('percentage_value', allow_reuse=True)
    def validate_percentage(cls, v: float) -> float:
        """Valider un pourcentage (0.0 à 1.0)"""
        if v < 0.0:
            raise ValueError('Le pourcentage ne peut pas être négatif')
        
        if v > 1.0:
            raise ValueError('Le pourcentage ne peut pas dépasser 100%')
        
        return round(v, 3)  # Limiter à 3 décimales
    
    @staticmethod
    @validator('ai_prompt', allow_reuse=True)
    def validate_ai_prompt(cls, v: str) -> str:
        """Valider un prompt IA"""
        if not v or len(v.strip()) == 0:
            raise ValueError('Le prompt ne peut pas être vide')
        
        v = v.strip()
        
        if len(v) < 10:
            raise ValueError('Le prompt doit faire au moins 10 caractères')
        
        if len(v) > 1000:
            raise ValueError('Le prompt ne peut pas dépasser 1000 caractères')
        
        # Vérifier le contenu inapproprié
        inappropriate_patterns = [
            r'\b(nude|naked|sex|porn|xxx)\b',
            r'\b(violence|kill|murder|death)\b',
            r'\b(drug|cocaine|heroin|marijuana)\b'
        ]
        
        v_lower = v.lower()
        for pattern in inappropriate_patterns:
            if re.search(pattern, v_lower):
                raise ValueError('Le prompt contient du contenu inapproprié')
        
        return v

# Décorateurs pour appliquer les validateurs
def apply_username_validation(field_name: str = 'username'):
    """Décorateur pour appliquer la validation de nom d'utilisateur"""
    def decorator(cls):
        cls.__validators__[field_name] = GameValidators.validate_username
        return cls
    return decorator

def apply_character_name_validation(field_name: str = 'name'):
    """Décorateur pour appliquer la validation de nom de personnage"""
    def decorator(cls):
        cls.__validators__[field_name] = GameValidators.validate_character_name
        return cls
    return decorator
```

### 3.5 Middleware et Dépendances

Le système de middleware et dépendances de Brawl Anything fournit des fonctionnalités transversales comme l'authentification, le logging, les métriques, et la gestion du cache.

#### Middleware Personnalisés

```python
# app/core/middleware.py
from fastapi import Request, Response
from starlette.middleware.base import BaseHTTPMiddleware
from starlette.responses import JSONResponse
import time
import uuid
import json
from typing import Callable
import redis.asyncio as redis

from app.config.settings import settings, app_logger
from app.core.exceptions import RateLimitException

class LoggingMiddleware(BaseHTTPMiddleware):
    """Middleware de logging des requêtes"""
    
    async def dispatch(self, request: Request, call_next: Callable) -> Response:
        # Générer un ID de requête unique
        request_id = str(uuid.uuid4())
        request.state.request_id = request_id
        
        # Enregistrer le début de la requête
        start_time = time.time()
        
        # Extraire les informations de la requête
        client_ip = request.client.host if request.client else "unknown"
        user_agent = request.headers.get("user-agent", "unknown")
        
        app_logger.info(
            f"Requête reçue: {request.method} {request.url.path}",
            extra={
                "request_id": request_id,
                "method": request.method,
                "path": request.url.path,
                "query_params": str(request.query_params),
                "client_ip": client_ip,
                "user_agent": user_agent
            }
        )
        
        try:
            # Traiter la requête
            response = await call_next(request)
            
            # Calculer le temps de traitement
            process_time = time.time() - start_time
            
            # Ajouter les headers de réponse
            response.headers["X-Request-ID"] = request_id
            response.headers["X-Process-Time"] = str(process_time)
            
            # Logger la réponse
            app_logger.info(
                f"Requête traitée: {response.status_code}",
                extra={
                    "request_id": request_id,
                    "status_code": response.status_code,
                    "process_time": process_time
                }
            )
            
            return response
            
        except Exception as e:
            # Logger l'erreur
            process_time = time.time() - start_time
            
            app_logger.error(
                f"Erreur lors du traitement: {str(e)}",
                extra={
                    "request_id": request_id,
                    "error": str(e),
                    "process_time": process_time
                },
                exc_info=True
            )
            
            # Retourner une réponse d'erreur
            return JSONResponse(
                status_code=500,
                content={
                    "error": {
                        "code": "INTERNAL_SERVER_ERROR",
                        "message": "Une erreur interne s'est produite",
                        "request_id": request_id
                    }
                }
            )

class RateLimitMiddleware(BaseHTTPMiddleware):
    """Middleware de limitation de taux"""
    
    def __init__(self, app, requests_per_minute: int = 60, window_seconds: int = 60):
        super().__init__(app)
        self.requests_per_minute = requests_per_minute
        self.window_seconds = window_seconds
        self.redis_client = None
    
    async def get_redis_client(self):
        """Obtenir le client Redis"""
        if not self.redis_client:
            self.redis_client = redis.from_url(settings.database.REDIS_URL)
        return self.redis_client
    
    async def dispatch(self, request: Request, call_next: Callable) -> Response:
        # Ignorer les endpoints de santé
        if request.url.path in ["/health", "/health/detailed"]:
            return await call_next(request)
        
        # Identifier le client
        client_ip = request.client.host if request.client else "unknown"
        user_id = getattr(request.state, "user_id", None)
        
        # Utiliser l'ID utilisateur si disponible, sinon l'IP
        identifier = f"user:{user_id}" if user_id else f"ip:{client_ip}"
        
        try:
            redis_client = await self.get_redis_client()
            
            # Clé Redis pour le rate limiting
            key = f"rate_limit:{identifier}:{int(time.time() // self.window_seconds)}"
            
            # Incrémenter le compteur
            current_requests = await redis_client.incr(key)
            
            # Définir l'expiration si c'est la première requête
            if current_requests == 1:
                await redis_client.expire(key, self.window_seconds)
            
            # Vérifier la limite
            if current_requests > self.requests_per_minute:
                app_logger.warning(
                    f"Rate limit dépassé pour {identifier}",
                    extra={
                        "identifier": identifier,
                        "requests": current_requests,
                        "limit": self.requests_per_minute
                    }
                )
                
                return JSONResponse(
                    status_code=429,
                    content={
                        "error": {
                            "code": "RATE_LIMIT_EXCEEDED",
                            "message": "Trop de requêtes. Veuillez réessayer plus tard.",
                            "retry_after": self.window_seconds
                        }
                    },
                    headers={"Retry-After": str(self.window_seconds)}
                )
            
            # Ajouter les headers de rate limiting
            response = await call_next(request)
            response.headers["X-RateLimit-Limit"] = str(self.requests_per_minute)
            response.headers["X-RateLimit-Remaining"] = str(max(0, self.requests_per_minute - current_requests))
            response.headers["X-RateLimit-Reset"] = str(int(time.time()) + self.window_seconds)
            
            return response
            
        except Exception as e:
            app_logger.error(f"Erreur dans le middleware de rate limiting: {e}")
            # En cas d'erreur, laisser passer la requête
            return await call_next(request)

class SecurityHeadersMiddleware(BaseHTTPMiddleware):
    """Middleware pour ajouter les headers de sécurité"""
    
    async def dispatch(self, request: Request, call_next: Callable) -> Response:
        response = await call_next(request)
        
        # Headers de sécurité
        security_headers = {
            "X-Content-Type-Options": "nosniff",
            "X-Frame-Options": "DENY",
            "X-XSS-Protection": "1; mode=block",
            "Referrer-Policy": "strict-origin-when-cross-origin",
            "Content-Security-Policy": "default-src 'self'",
        }
        
        # Ajouter les headers seulement si pas déjà présents
        for header, value in security_headers.items():
            if header not in response.headers:
                response.headers[header] = value
        
        return response

class MetricsMiddleware(BaseHTTPMiddleware):
    """Middleware pour collecter les métriques"""
    
    def __init__(self, app):
        super().__init__(app)
        self.request_count = 0
        self.request_duration_sum = 0.0
        self.error_count = 0
    
    async def dispatch(self, request: Request, call_next: Callable) -> Response:
        start_time = time.time()
        
        try:
            response = await call_next(request)
            
            # Collecter les métriques
            duration = time.time() - start_time
            self.request_count += 1
            self.request_duration_sum += duration
            
            if response.status_code >= 400:
                self.error_count += 1
            
            # Ajouter les métriques aux headers
            response.headers["X-Request-Count"] = str(self.request_count)
            response.headers["X-Average-Duration"] = str(self.request_duration_sum / self.request_count)
            response.headers["X-Error-Rate"] = str(self.error_count / self.request_count)
            
            return response
            
        except Exception as e:
            self.error_count += 1
            raise
```

### 3.6 Documentation Automatique

FastAPI génère automatiquement une documentation interactive complète pour l'API de Brawl Anything, incluant les schémas, exemples, et tests en direct.

#### Configuration de la Documentation

```python
# app/core/docs.py
from fastapi.openapi.utils import get_openapi
from fastapi import FastAPI

def custom_openapi(app: FastAPI):
    """Générer une documentation OpenAPI personnalisée"""
    
    if app.openapi_schema:
        return app.openapi_schema
    
    openapi_schema = get_openapi(
        title="Brawl Anything API",
        version="1.0.0",
        description="""
        ## API Backend pour Brawl Anything
        
        Cette API fournit tous les services backend nécessaires pour le jeu mobile Brawl Anything,
        incluant la génération de personnages par IA, le système de combat, et la gestion des utilisateurs.
        
        ### Fonctionnalités principales
        
        * **Authentification** - Gestion complète des utilisateurs avec JWT
        * **Personnages IA** - Génération et gestion de personnages via OpenAI
        * **Combat** - Système de combat temps réel avec Nakama
        * **Progression** - Système de niveaux, expérience et classements
        * **Intégrations** - Firebase, Nakama, services cloud
        
        ### Authentification
        
        L'API utilise l'authentification JWT Bearer. Obtenez un token via `/api/v1/auth/login`
        et incluez-le dans le header `Authorization: Bearer <token>`.
        
        ### Rate Limiting
        
        L'API est limitée à 100 requêtes par minute par utilisateur/IP.
        Les headers de réponse indiquent les limites actuelles.
        
        ### Codes d'erreur
        
        L'API utilise des codes d'erreur HTTP standards avec des réponses JSON détaillées :
        
        * `400` - Requête invalide
        * `401` - Non authentifié
        * `403` - Non autorisé
        * `404` - Ressource non trouvée
        * `422` - Erreur de validation
        * `429` - Rate limit dépassé
        * `500` - Erreur serveur
        * `503` - Service indisponible
        """,
        routes=app.routes,
        servers=[
            {
                "url": "https://api.brawlanything.com",
                "description": "Serveur de production"
            },
            {
                "url": "https://staging-api.brawlanything.com",
                "description": "Serveur de staging"
            },
            {
                "url": "http://localhost:8000",
                "description": "Serveur de développement"
            }
        ]
    )
    
    # Ajouter des informations de contact et licence
    openapi_schema["info"]["contact"] = {
        "name": "Équipe Brawl Anything",
        "url": "https://brawlanything.com/contact",
        "email": "api@brawlanything.com"
    }
    
    openapi_schema["info"]["license"] = {
        "name": "Propriétaire",
        "url": "https://brawlanything.com/license"
    }
    
    # Ajouter les schémas de sécurité
    openapi_schema["components"]["securitySchemes"] = {
        "BearerAuth": {
            "type": "http",
            "scheme": "bearer",
            "bearerFormat": "JWT"
        }
    }
    
    # Ajouter des exemples personnalisés
    openapi_schema["components"]["examples"] = {
        "CharacterExample": {
            "summary": "Exemple de personnage",
            "value": {
                "name": "Dragon Doré",
                "type": "warrior",
                "ai_prompt": "Un puissant dragon aux écailles dorées"
            }
        },
        "UserExample": {
            "summary": "Exemple d'utilisateur",
            "value": {
                "username": "dragon_warrior",
                "email": "player@example.com",
                "password": "SecurePass123!"
            }
        }
    }
    
    app.openapi_schema = openapi_schema
    return app.openapi_schema

def setup_docs_metadata():
    """Métadonnées pour la documentation"""
    
    tags_metadata = [
        {
            "name": "Authentication",
            "description": "Gestion de l'authentification et des sessions utilisateur",
        },
        {
            "name": "Users",
            "description": "Gestion des profils utilisateur et préférences",
        },
        {
            "name": "Characters",
            "description": "Création et gestion des personnages générés par IA",
        },
        {
            "name": "AI Generation",
            "description": "Services de génération de contenu par intelligence artificielle",
        },
        {
            "name": "Combat",
            "description": "Système de combat et matchmaking",
        },
        {
            "name": "Leaderboards",
            "description": "Classements et statistiques globales",
        },
        {
            "name": "Health",
            "description": "Endpoints de santé et monitoring",
        }
    ]
    
    return tags_metadata
```

## Ressources et Références

### Documentation Officielle
1. [FastAPI Documentation](https://fastapi.tiangolo.com/) - Documentation complète du framework
2. [Pydantic Documentation](https://pydantic-docs.helpmanual.io/) - Guide des modèles de données
3. [Uvicorn Documentation](https://www.uvicorn.org/) - Serveur ASGI pour FastAPI

### Guides et Tutoriels
- Configuration FastAPI pour production avec Docker
- Optimisation des performances Pydantic
- Patterns architecturaux pour APIs REST
- Intégration avec bases de données async

### Bonnes Pratiques
- **Architecture** : Séparation claire des couches (API, Service, Repository)
- **Validation** : Utilisation extensive des validateurs Pydantic
- **Sécurité** : Authentification JWT, validation des entrées, headers de sécurité
- **Performance** : Async/await, cache Redis, optimisation des requêtes
- **Documentation** : Schémas OpenAPI complets avec exemples

Cette documentation FastAPI/Pydantic complète fournit tous les éléments nécessaires pour développer et maintenir l'API backend de Brawl Anything, de l'architecture de base aux optimisations avancées pour la production.

