# SQLAlchemy et Gestion de Base de Données pour Brawl Anything

**Auteur:** Manus AI  
**Date:** 8 janvier 2025  
**Niveau:** Intermédiaire à Avancé  
**Durée estimée:** 45 minutes (version courte) / 8-10 heures (version complète)  
**Prérequis:** Python 3.8+, concepts SQL de base, FastAPI, programmation orientée objet

## Table des matières

1. [Introduction](#introduction)
2. [Version Courte - Base de Données Rapide](#version-courte---base-de-données-rapide)
3. [Cours Complet](#cours-complet)
   - [3.1 Architecture de Base de Données](#31-architecture-de-base-de-données)
   - [3.2 Modèles SQLAlchemy Avancés](#32-modèles-sqlalchemy-avancés)
   - [3.3 Relations et Associations](#33-relations-et-associations)
   - [3.4 Migrations avec Alembic](#34-migrations-avec-alembic)
   - [3.5 Patterns Repository et Unit of Work](#35-patterns-repository-et-unit-of-work)
   - [3.6 Optimisation et Performance](#36-optimisation-et-performance)
4. [Ressources et Références](#ressources-et-références)

## Introduction

SQLAlchemy 2.0 est l'ORM (Object-Relational Mapping) moderne choisi pour Brawl Anything, offrant une interface Python élégante pour interagir avec PostgreSQL. Cette architecture de données supporte les besoins complexes du jeu : gestion des utilisateurs, personnages générés par IA, historique des combats, progression des joueurs, et intégrations avec les services externes. L'approche async/await native garantit des performances optimales pour les charges de production.

### Objectifs d'apprentissage

À la fin de ce chapitre, vous serez capable de :
- Concevoir un schéma de base de données robuste pour un jeu mobile
- Implémenter des modèles SQLAlchemy 2.0 avec relations complexes
- Gérer les migrations de base de données avec Alembic
- Utiliser les patterns Repository et Unit of Work pour l'architecture
- Optimiser les performances avec indexation et requêtes efficaces
- Intégrer le cache Redis pour améliorer les temps de réponse

### Contexte dans Brawl Anything

La base de données de Brawl Anything stocke toutes les données critiques du jeu : profils utilisateur avec préférences et statistiques, personnages générés par IA avec leurs caractéristiques uniques, historique complet des combats, système de progression et classements, intégrations avec Firebase et Nakama. L'architecture doit supporter des milliers d'utilisateurs simultanés avec des opérations de lecture/écriture intensives tout en maintenant la cohérence des données.

## Version Courte - Base de Données Rapide

### Résumé Exécutif

SQLAlchemy 2.0 nécessite la définition de modèles avec déclarative mapping, la configuration de la session async, la création de migrations avec Alembic, et l'implémentation de repositories pour l'accès aux données. Pour Brawl Anything, les entités principales sont User, Character, Battle, et leurs relations.

### Setup Rapide

1. **Installation et configuration**
   ```bash
   pip install sqlalchemy[asyncio] asyncpg alembic redis
   ```

2. **Configuration de base**
   ```python
   # app/config/database.py
   from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession
   from sqlalchemy.orm import sessionmaker, declarative_base
   from sqlalchemy import MetaData
   
   # Convention de nommage pour les contraintes
   NAMING_CONVENTION = {
       "ix": "ix_%(column_0_label)s",
       "uq": "uq_%(table_name)s_%(column_0_name)s",
       "ck": "ck_%(table_name)s_%(constraint_name)s",
       "fk": "fk_%(table_name)s_%(column_0_name)s_%(referred_table_name)s",
       "pk": "pk_%(table_name)s"
   }
   
   metadata = MetaData(naming_convention=NAMING_CONVENTION)
   Base = declarative_base(metadata=metadata)
   
   # Moteur de base de données
   engine = create_async_engine(
       "postgresql+asyncpg://user:password@localhost/brawl_anything",
       echo=False,
       pool_size=10,
       max_overflow=20
   )
   
   # Session factory
   AsyncSessionLocal = sessionmaker(
       engine, class_=AsyncSession, expire_on_commit=False
   )
   
   async def get_db():
       async with AsyncSessionLocal() as session:
           try:
               yield session
           finally:
               await session.close()
   ```

3. **Modèle de base**
   ```python
   # app/models/base.py
   from sqlalchemy import Column, String, DateTime, func
   from sqlalchemy.dialects.postgresql import UUID
   from app.config.database import Base
   import uuid
   
   class BaseModel(Base):
       __abstract__ = True
       
       id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
       created_at = Column(DateTime(timezone=True), server_default=func.now())
       updated_at = Column(DateTime(timezone=True), onupdate=func.now())
   ```

4. **Modèle utilisateur simple**
   ```python
   # app/models/user.py
   from sqlalchemy import Column, String, Boolean, Integer, JSON
   from sqlalchemy.orm import relationship
   from app.models.base import BaseModel
   
   class User(BaseModel):
       __tablename__ = "users"
       
       username = Column(String(20), unique=True, nullable=False, index=True)
       email = Column(String(255), unique=True, nullable=False, index=True)
       password_hash = Column(String(255), nullable=False)
       display_name = Column(String(50))
       is_active = Column(Boolean, default=True)
       level = Column(Integer, default=1)
       experience = Column(Integer, default=0)
       preferences = Column(JSON, default=dict)
       
       # Relations
       characters = relationship("Character", back_populates="owner")
   ```

5. **Migration initiale**
   ```bash
   # Initialiser Alembic
   alembic init migrations
   
   # Créer la première migration
   alembic revision --autogenerate -m "Initial migration"
   
   # Appliquer la migration
   alembic upgrade head
   ```

### Navigation vers Version Complète

Pour une implémentation complète :
- [Architecture](#31-architecture-de-base-de-données) pour la conception avancée
- [Modèles](#32-modèles-sqlalchemy-avancés) pour les entités complexes
- [Relations](#33-relations-et-associations) pour les associations
- [Migrations](#34-migrations-avec-alembic) pour la gestion des changements
- [Patterns](#35-patterns-repository-et-unit-of-work) pour l'architecture
- [Performance](#36-optimisation-et-performance) pour l'optimisation


## Cours Complet

### 3.1 Architecture de Base de Données

L'architecture de base de données de Brawl Anything suit les principes du Domain-Driven Design avec une séparation claire entre les entités métier, les agrégats, et les services. Cette section couvre la conception du schéma, les patterns d'accès aux données, et l'intégration avec l'écosystème FastAPI.

#### Conception du Schéma

Le schéma de Brawl Anything est organisé autour de plusieurs domaines métier principaux, chacun avec ses propres tables et relations optimisées pour les patterns d'accès spécifiques au jeu.

```sql
-- Schéma conceptuel de Brawl Anything
-- Domaine Utilisateur
CREATE SCHEMA IF NOT EXISTS users;
CREATE SCHEMA IF NOT EXISTS characters;
CREATE SCHEMA IF NOT EXISTS combat;
CREATE SCHEMA IF NOT EXISTS game;
CREATE SCHEMA IF NOT EXISTS analytics;

-- Tables principales avec partitioning pour la scalabilité
-- Les tables de combat sont partitionnées par date pour les performances
-- Les tables d'analytics utilisent des vues matérialisées pour les agrégations
```

#### Configuration Avancée de la Base de Données

```python
# app/config/database.py
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession, async_sessionmaker
from sqlalchemy.orm import declarative_base, sessionmaker
from sqlalchemy.pool import NullPool, QueuePool
from sqlalchemy import MetaData, event, text
from sqlalchemy.engine import Engine
import asyncio
import logging
from typing import AsyncGenerator
import redis.asyncio as redis

from app.config.settings import settings

# Configuration du logging SQLAlchemy
logging.getLogger('sqlalchemy.engine').setLevel(logging.INFO)

# Convention de nommage pour les contraintes
NAMING_CONVENTION = {
    "ix": "ix_%(column_0_label)s",
    "uq": "uq_%(table_name)s_%(column_0_name)s", 
    "ck": "ck_%(table_name)s_%(constraint_name)s",
    "fk": "fk_%(table_name)s_%(column_0_name)s_%(referred_table_name)s",
    "pk": "pk_%(table_name)s"
}

metadata = MetaData(naming_convention=NAMING_CONVENTION)
Base = declarative_base(metadata=metadata)

class DatabaseManager:
    """Gestionnaire centralisé de la base de données"""
    
    def __init__(self):
        self.engine = None
        self.async_session_factory = None
        self.redis_client = None
        self._initialized = False
    
    async def initialize(self):
        """Initialiser les connexions à la base de données"""
        if self._initialized:
            return
        
        # Configuration du moteur PostgreSQL
        self.engine = create_async_engine(
            settings.database.DATABASE_URL,
            echo=settings.DEBUG,
            pool_size=settings.database.DATABASE_POOL_SIZE,
            max_overflow=settings.database.DATABASE_MAX_OVERFLOW,
            pool_timeout=settings.database.DATABASE_POOL_TIMEOUT,
            pool_pre_ping=True,  # Vérifier les connexions avant utilisation
            pool_recycle=3600,   # Recycler les connexions après 1h
            connect_args={
                "server_settings": {
                    "application_name": "brawl_anything_api",
                    "jit": "off"  # Désactiver JIT pour des performances prévisibles
                }
            }
        )
        
        # Factory de sessions async
        self.async_session_factory = async_sessionmaker(
            bind=self.engine,
            class_=AsyncSession,
            expire_on_commit=False,
            autoflush=True,
            autocommit=False
        )
        
        # Initialiser Redis pour le cache
        self.redis_client = redis.from_url(
            settings.database.REDIS_URL,
            encoding="utf-8",
            decode_responses=True,
            socket_keepalive=True,
            socket_keepalive_options={},
            health_check_interval=30
        )
        
        # Configurer les événements SQLAlchemy
        self._setup_engine_events()
        
        # Vérifier les connexions
        await self._verify_connections()
        
        self._initialized = True
        logging.info("✅ Base de données initialisée avec succès")
    
    def _setup_engine_events(self):
        """Configurer les événements du moteur de base de données"""
        
        @event.listens_for(self.engine.sync_engine, "connect")
        def set_sqlite_pragma(dbapi_connection, connection_record):
            """Configurer les paramètres de connexion PostgreSQL"""
            if hasattr(dbapi_connection, 'execute'):
                # Optimisations PostgreSQL
                dbapi_connection.execute("SET statement_timeout = '30s'")
                dbapi_connection.execute("SET lock_timeout = '10s'")
                dbapi_connection.execute("SET idle_in_transaction_session_timeout = '60s'")
        
        @event.listens_for(self.engine.sync_engine, "before_cursor_execute")
        def receive_before_cursor_execute(conn, cursor, statement, parameters, context, executemany):
            """Logger les requêtes lentes"""
            context._query_start_time = asyncio.get_event_loop().time()
        
        @event.listens_for(self.engine.sync_engine, "after_cursor_execute")
        def receive_after_cursor_execute(conn, cursor, statement, parameters, context, executemany):
            """Logger les requêtes lentes"""
            total = asyncio.get_event_loop().time() - context._query_start_time
            if total > 0.1:  # Logger les requêtes > 100ms
                logging.warning(f"Requête lente ({total:.3f}s): {statement[:100]}...")
    
    async def _verify_connections(self):
        """Vérifier les connexions aux bases de données"""
        try:
            # Vérifier PostgreSQL
            async with self.async_session_factory() as session:
                result = await session.execute(text("SELECT 1"))
                assert result.scalar() == 1
            
            # Vérifier Redis
            await self.redis_client.ping()
            
            logging.info("✅ Connexions aux bases de données vérifiées")
            
        except Exception as e:
            logging.error(f"❌ Erreur de connexion aux bases de données: {e}")
            raise
    
    async def get_session(self) -> AsyncGenerator[AsyncSession, None]:
        """Obtenir une session de base de données"""
        if not self._initialized:
            await self.initialize()
        
        async with self.async_session_factory() as session:
            try:
                yield session
            except Exception:
                await session.rollback()
                raise
            finally:
                await session.close()
    
    async def get_redis(self) -> redis.Redis:
        """Obtenir le client Redis"""
        if not self._initialized:
            await self.initialize()
        return self.redis_client
    
    async def close(self):
        """Fermer toutes les connexions"""
        if self.engine:
            await self.engine.dispose()
        
        if self.redis_client:
            await self.redis_client.close()
        
        self._initialized = False
        logging.info("🔌 Connexions à la base de données fermées")

# Instance globale du gestionnaire de base de données
db_manager = DatabaseManager()

# Fonctions de dépendance pour FastAPI
async def get_db() -> AsyncGenerator[AsyncSession, None]:
    """Dépendance FastAPI pour obtenir une session de base de données"""
    async for session in db_manager.get_session():
        yield session

async def get_redis() -> redis.Redis:
    """Dépendance FastAPI pour obtenir le client Redis"""
    return await db_manager.get_redis()

# Décorateur pour les transactions
def transactional(func):
    """Décorateur pour exécuter une fonction dans une transaction"""
    async def wrapper(*args, **kwargs):
        async with db_manager.get_session() as session:
            try:
                result = await func(session, *args, **kwargs)
                await session.commit()
                return result
            except Exception:
                await session.rollback()
                raise
    return wrapper

# Gestionnaire de contexte pour les transactions manuelles
class DatabaseTransaction:
    """Gestionnaire de contexte pour les transactions manuelles"""
    
    def __init__(self):
        self.session = None
    
    async def __aenter__(self) -> AsyncSession:
        self.session = db_manager.async_session_factory()
        return self.session
    
    async def __aexit__(self, exc_type, exc_val, exc_tb):
        if exc_type is not None:
            await self.session.rollback()
        else:
            await self.session.commit()
        
        await self.session.close()
        return False

# Utilitaires pour les requêtes
class QueryBuilder:
    """Constructeur de requêtes réutilisables"""
    
    @staticmethod
    def paginate(query, page: int = 1, size: int = 20):
        """Ajouter la pagination à une requête"""
        offset = (page - 1) * size
        return query.offset(offset).limit(size)
    
    @staticmethod
    def apply_filters(query, model, filters: dict):
        """Appliquer des filtres dynamiques à une requête"""
        for field, value in filters.items():
            if hasattr(model, field) and value is not None:
                column = getattr(model, field)
                if isinstance(value, list):
                    query = query.filter(column.in_(value))
                elif isinstance(value, str) and value.startswith('%') and value.endswith('%'):
                    query = query.filter(column.ilike(value))
                else:
                    query = query.filter(column == value)
        return query
    
    @staticmethod
    def apply_sorting(query, model, sort_by: str = None, sort_order: str = "asc"):
        """Appliquer le tri à une requête"""
        if sort_by and hasattr(model, sort_by):
            column = getattr(model, sort_by)
            if sort_order.lower() == "desc":
                query = query.order_by(column.desc())
            else:
                query = query.order_by(column.asc())
        return query

# Cache decorator pour les requêtes fréquentes
def cached_query(ttl: int = 300, key_prefix: str = "query"):
    """Décorateur pour mettre en cache les résultats de requêtes"""
    def decorator(func):
        async def wrapper(*args, **kwargs):
            # Générer une clé de cache basée sur les arguments
            import hashlib
            import json
            
            cache_key = f"{key_prefix}:{hashlib.md5(json.dumps(str(args) + str(kwargs), sort_keys=True).encode()).hexdigest()}"
            
            # Essayer de récupérer depuis le cache
            redis_client = await db_manager.get_redis()
            cached_result = await redis_client.get(cache_key)
            
            if cached_result:
                return json.loads(cached_result)
            
            # Exécuter la requête et mettre en cache
            result = await func(*args, **kwargs)
            await redis_client.setex(cache_key, ttl, json.dumps(result, default=str))
            
            return result
        return wrapper
    return decorator

# Monitoring des performances
class DatabaseMetrics:
    """Collecteur de métriques de base de données"""
    
    def __init__(self):
        self.query_count = 0
        self.slow_query_count = 0
        self.total_query_time = 0.0
        self.connection_pool_stats = {}
    
    def record_query(self, duration: float):
        """Enregistrer une requête"""
        self.query_count += 1
        self.total_query_time += duration
        
        if duration > 0.1:  # Requête lente > 100ms
            self.slow_query_count += 1
    
    def get_stats(self) -> dict:
        """Obtenir les statistiques"""
        avg_query_time = self.total_query_time / self.query_count if self.query_count > 0 else 0
        
        return {
            "total_queries": self.query_count,
            "slow_queries": self.slow_query_count,
            "average_query_time": avg_query_time,
            "slow_query_percentage": (self.slow_query_count / self.query_count * 100) if self.query_count > 0 else 0
        }

# Instance globale des métriques
db_metrics = DatabaseMetrics()
```

#### Modèles de Base Avancés

```python
# app/models/base.py
from sqlalchemy import Column, String, DateTime, func, Boolean, Text, Integer
from sqlalchemy.dialects.postgresql import UUID, JSONB
from sqlalchemy.ext.declarative import declared_attr
from sqlalchemy.orm import declarative_base
from datetime import datetime, timezone
import uuid
from typing import Dict, Any, Optional

from app.config.database import Base

class TimestampMixin:
    """Mixin pour les timestamps automatiques"""
    
    created_at = Column(
        DateTime(timezone=True), 
        server_default=func.now(),
        nullable=False,
        comment="Date de création de l'enregistrement"
    )
    
    updated_at = Column(
        DateTime(timezone=True),
        server_default=func.now(),
        onupdate=func.now(),
        nullable=False,
        comment="Date de dernière modification"
    )
    
    @property
    def created_at_timestamp(self) -> float:
        """Timestamp Unix de création"""
        return self.created_at.timestamp() if self.created_at else 0
    
    @property
    def updated_at_timestamp(self) -> float:
        """Timestamp Unix de modification"""
        return self.updated_at.timestamp() if self.updated_at else 0

class UUIDMixin:
    """Mixin pour les identifiants UUID"""
    
    id = Column(
        UUID(as_uuid=True),
        primary_key=True,
        default=uuid.uuid4,
        nullable=False,
        comment="Identifiant unique UUID"
    )
    
    @property
    def id_str(self) -> str:
        """ID sous forme de string"""
        return str(self.id)

class SoftDeleteMixin:
    """Mixin pour la suppression logique"""
    
    is_deleted = Column(
        Boolean,
        default=False,
        nullable=False,
        index=True,
        comment="Marqueur de suppression logique"
    )
    
    deleted_at = Column(
        DateTime(timezone=True),
        nullable=True,
        comment="Date de suppression logique"
    )
    
    def soft_delete(self):
        """Marquer comme supprimé"""
        self.is_deleted = True
        self.deleted_at = datetime.now(timezone.utc)
    
    def restore(self):
        """Restaurer un élément supprimé"""
        self.is_deleted = False
        self.deleted_at = None

class MetadataMixin:
    """Mixin pour les métadonnées flexibles"""
    
    metadata = Column(
        JSONB,
        default=dict,
        nullable=False,
        comment="Métadonnées flexibles au format JSON"
    )
    
    def set_metadata(self, key: str, value: Any):
        """Définir une métadonnée"""
        if self.metadata is None:
            self.metadata = {}
        self.metadata[key] = value
    
    def get_metadata(self, key: str, default: Any = None) -> Any:
        """Récupérer une métadonnée"""
        if self.metadata is None:
            return default
        return self.metadata.get(key, default)
    
    def remove_metadata(self, key: str):
        """Supprimer une métadonnée"""
        if self.metadata and key in self.metadata:
            del self.metadata[key]

class AuditMixin:
    """Mixin pour l'audit des modifications"""
    
    created_by = Column(
        UUID(as_uuid=True),
        nullable=True,
        comment="ID de l'utilisateur créateur"
    )
    
    updated_by = Column(
        UUID(as_uuid=True),
        nullable=True,
        comment="ID du dernier utilisateur modificateur"
    )
    
    version = Column(
        Integer,
        default=1,
        nullable=False,
        comment="Version de l'enregistrement pour l'optimistic locking"
    )
    
    def increment_version(self):
        """Incrémenter la version"""
        self.version += 1

class BaseModel(UUIDMixin, TimestampMixin, SoftDeleteMixin, MetadataMixin, AuditMixin, Base):
    """Modèle de base pour toutes les entités"""
    
    __abstract__ = True
    
    @declared_attr
    def __tablename__(cls):
        """Générer automatiquement le nom de table"""
        return cls.__name__.lower() + 's'
    
    def to_dict(self, exclude: Optional[list] = None) -> Dict[str, Any]:
        """Convertir en dictionnaire"""
        exclude = exclude or []
        result = {}
        
        for column in self.__table__.columns:
            if column.name not in exclude:
                value = getattr(self, column.name)
                if isinstance(value, datetime):
                    value = value.isoformat()
                elif isinstance(value, uuid.UUID):
                    value = str(value)
                result[column.name] = value
        
        return result
    
    def update_from_dict(self, data: Dict[str, Any], exclude: Optional[list] = None):
        """Mettre à jour depuis un dictionnaire"""
        exclude = exclude or ['id', 'created_at', 'updated_at']
        
        for key, value in data.items():
            if key not in exclude and hasattr(self, key):
                setattr(self, key, value)
    
    @classmethod
    def get_column_names(cls) -> list:
        """Obtenir les noms des colonnes"""
        return [column.name for column in cls.__table__.columns]
    
    @classmethod
    def get_relationship_names(cls) -> list:
        """Obtenir les noms des relations"""
        return [rel.key for rel in cls.__mapper__.relationships]
    
    def __repr__(self):
        """Représentation string de l'objet"""
        return f"<{self.__class__.__name__}(id={self.id})>"

class GameEntityMixin:
    """Mixin spécifique aux entités de jeu"""
    
    name = Column(
        String(100),
        nullable=False,
        comment="Nom de l'entité"
    )
    
    description = Column(
        Text,
        nullable=True,
        comment="Description de l'entité"
    )
    
    is_active = Column(
        Boolean,
        default=True,
        nullable=False,
        index=True,
        comment="Statut actif/inactif"
    )
    
    tags = Column(
        JSONB,
        default=list,
        nullable=False,
        comment="Tags pour la catégorisation"
    )
    
    def add_tag(self, tag: str):
        """Ajouter un tag"""
        if self.tags is None:
            self.tags = []
        if tag not in self.tags:
            self.tags.append(tag)
    
    def remove_tag(self, tag: str):
        """Supprimer un tag"""
        if self.tags and tag in self.tags:
            self.tags.remove(tag)
    
    def has_tag(self, tag: str) -> bool:
        """Vérifier si un tag existe"""
        return self.tags is not None and tag in self.tags

class StatsMixin:
    """Mixin pour les statistiques de jeu"""
    
    stats = Column(
        JSONB,
        default=dict,
        nullable=False,
        comment="Statistiques au format JSON"
    )
    
    def get_stat(self, stat_name: str, default: Any = 0) -> Any:
        """Récupérer une statistique"""
        if self.stats is None:
            return default
        return self.stats.get(stat_name, default)
    
    def set_stat(self, stat_name: str, value: Any):
        """Définir une statistique"""
        if self.stats is None:
            self.stats = {}
        self.stats[stat_name] = value
    
    def increment_stat(self, stat_name: str, amount: int = 1):
        """Incrémenter une statistique"""
        current_value = self.get_stat(stat_name, 0)
        self.set_stat(stat_name, current_value + amount)
    
    def get_all_stats(self) -> Dict[str, Any]:
        """Récupérer toutes les statistiques"""
        return self.stats or {}
```

Cette architecture de base de données pour Brawl Anything fournit une fondation solide et extensible qui sépare clairement les responsabilités, optimise les performances, et facilite la maintenance. L'utilisation de mixins permet de composer facilement des modèles avec les fonctionnalités nécessaires tout en évitant la duplication de code.


### 3.2 Modèles SQLAlchemy Avancés

Les modèles SQLAlchemy de Brawl Anything implémentent les entités métier complexes du jeu avec des relations sophistiquées, des validations au niveau base de données, et des optimisations de performance. Cette section couvre l'implémentation complète des modèles User, Character, Battle, et leurs entités associées.

#### Modèle Utilisateur Complet

```python
# app/models/user.py
from sqlalchemy import Column, String, Boolean, Integer, DateTime, Enum, Index, CheckConstraint, UniqueConstraint
from sqlalchemy.dialects.postgresql import JSONB, UUID
from sqlalchemy.orm import relationship, validates
from sqlalchemy.ext.hybrid import hybrid_property
from datetime import datetime, timezone
import enum
import re
from typing import Optional, Dict, Any

from app.models.base import BaseModel, GameEntityMixin, StatsMixin

class UserRole(enum.Enum):
    """Rôles utilisateur"""
    PLAYER = "player"
    MODERATOR = "moderator"
    ADMIN = "admin"
    DEVELOPER = "developer"

class UserStatus(enum.Enum):
    """Statuts utilisateur"""
    ACTIVE = "active"
    INACTIVE = "inactive"
    SUSPENDED = "suspended"
    BANNED = "banned"
    PENDING_VERIFICATION = "pending_verification"

class User(BaseModel, StatsMixin):
    """Modèle utilisateur principal"""
    
    __tablename__ = "users"
    
    # Informations de base
    username = Column(
        String(20),
        unique=True,
        nullable=False,
        index=True,
        comment="Nom d'utilisateur unique"
    )
    
    email = Column(
        String(255),
        unique=True,
        nullable=False,
        index=True,
        comment="Adresse email unique"
    )
    
    password_hash = Column(
        String(255),
        nullable=False,
        comment="Hash du mot de passe"
    )
    
    display_name = Column(
        String(50),
        nullable=True,
        comment="Nom d'affichage public"
    )
    
    # Statut et rôle
    role = Column(
        Enum(UserRole),
        default=UserRole.PLAYER,
        nullable=False,
        index=True,
        comment="Rôle de l'utilisateur"
    )
    
    status = Column(
        Enum(UserStatus),
        default=UserStatus.PENDING_VERIFICATION,
        nullable=False,
        index=True,
        comment="Statut du compte"
    )
    
    # Progression
    level = Column(
        Integer,
        default=1,
        nullable=False,
        comment="Niveau du joueur"
    )
    
    experience = Column(
        Integer,
        default=0,
        nullable=False,
        comment="Points d'expérience"
    )
    
    # Préférences utilisateur
    preferences = Column(
        JSONB,
        default=dict,
        nullable=False,
        comment="Préférences utilisateur"
    )
    
    # Informations de connexion
    last_login = Column(
        DateTime(timezone=True),
        nullable=True,
        comment="Dernière connexion"
    )
    
    login_count = Column(
        Integer,
        default=0,
        nullable=False,
        comment="Nombre de connexions"
    )
    
    # Vérification email
    email_verified = Column(
        Boolean,
        default=False,
        nullable=False,
        comment="Email vérifié"
    )
    
    email_verification_token = Column(
        String(255),
        nullable=True,
        comment="Token de vérification email"
    )
    
    # Réinitialisation mot de passe
    password_reset_token = Column(
        String(255),
        nullable=True,
        comment="Token de réinitialisation mot de passe"
    )
    
    password_reset_expires = Column(
        DateTime(timezone=True),
        nullable=True,
        comment="Expiration du token de réinitialisation"
    )
    
    # Relations
    characters = relationship(
        "Character",
        back_populates="owner",
        lazy="dynamic",
        cascade="all, delete-orphan"
    )
    
    battle_participations = relationship(
        "BattleParticipant",
        back_populates="user",
        lazy="dynamic"
    )
    
    user_sessions = relationship(
        "UserSession",
        back_populates="user",
        lazy="dynamic",
        cascade="all, delete-orphan"
    )
    
    # Contraintes
    __table_args__ = (
        CheckConstraint('level >= 1 AND level <= 1000', name='valid_level'),
        CheckConstraint('experience >= 0', name='valid_experience'),
        CheckConstraint('login_count >= 0', name='valid_login_count'),
        Index('idx_user_status_active', 'status', postgresql_where=status == UserStatus.ACTIVE),
        Index('idx_user_level_desc', 'level', postgresql_using='btree', postgresql_ops={'level': 'DESC'}),
        Index('idx_user_experience_desc', 'experience', postgresql_using='btree', postgresql_ops={'experience': 'DESC'}),
    )
    
    # Validations
    @validates('username')
    def validate_username(self, key, username):
        """Valider le nom d'utilisateur"""
        if not username:
            raise ValueError("Le nom d'utilisateur ne peut pas être vide")
        
        if len(username) < 3 or len(username) > 20:
            raise ValueError("Le nom d'utilisateur doit faire entre 3 et 20 caractères")
        
        if not re.match(r'^[a-zA-Z0-9_-]+$', username):
            raise ValueError("Le nom d'utilisateur ne peut contenir que des lettres, chiffres, tirets et underscores")
        
        return username.lower()
    
    @validates('email')
    def validate_email(self, key, email):
        """Valider l'adresse email"""
        if not email:
            raise ValueError("L'adresse email ne peut pas être vide")
        
        email_pattern = r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$'
        if not re.match(email_pattern, email):
            raise ValueError("Format d'adresse email invalide")
        
        return email.lower()
    
    @validates('level')
    def validate_level(self, key, level):
        """Valider le niveau"""
        if level < 1 or level > 1000:
            raise ValueError("Le niveau doit être entre 1 et 1000")
        return level
    
    @validates('experience')
    def validate_experience(self, key, experience):
        """Valider l'expérience"""
        if experience < 0:
            raise ValueError("L'expérience ne peut pas être négative")
        return experience
    
    # Propriétés calculées
    @hybrid_property
    def is_active(self):
        """Vérifier si l'utilisateur est actif"""
        return self.status == UserStatus.ACTIVE and not self.is_deleted
    
    @hybrid_property
    def experience_to_next_level(self):
        """Expérience nécessaire pour le niveau suivant"""
        base_xp = 1000
        next_level_xp = base_xp * self.level
        return max(0, next_level_xp - self.experience)
    
    @hybrid_property
    def total_characters(self):
        """Nombre total de personnages"""
        return self.characters.filter_by(is_deleted=False).count()
    
    @hybrid_property
    def active_characters(self):
        """Nombre de personnages actifs"""
        return self.characters.filter_by(is_deleted=False, is_active=True).count()
    
    # Méthodes métier
    def can_create_character(self) -> bool:
        """Vérifier si l'utilisateur peut créer un personnage"""
        from app.config.settings import settings
        return self.total_characters < settings.game.MAX_CHARACTERS_PER_USER
    
    def add_experience(self, amount: int) -> bool:
        """Ajouter de l'expérience et gérer les montées de niveau"""
        if amount <= 0:
            return False
        
        self.experience += amount
        
        # Vérifier les montées de niveau
        leveled_up = False
        while self.experience_to_next_level <= 0 and self.level < 1000:
            self.level += 1
            leveled_up = True
        
        return leveled_up
    
    def get_preference(self, key: str, default: Any = None) -> Any:
        """Récupérer une préférence"""
        if not self.preferences:
            return default
        return self.preferences.get(key, default)
    
    def set_preference(self, key: str, value: Any):
        """Définir une préférence"""
        if not self.preferences:
            self.preferences = {}
        self.preferences[key] = value
    
    def record_login(self):
        """Enregistrer une connexion"""
        self.last_login = datetime.now(timezone.utc)
        self.login_count += 1
    
    def is_password_reset_valid(self) -> bool:
        """Vérifier si le token de réinitialisation est valide"""
        if not self.password_reset_token or not self.password_reset_expires:
            return False
        return datetime.now(timezone.utc) < self.password_reset_expires
    
    def clear_password_reset(self):
        """Effacer les données de réinitialisation"""
        self.password_reset_token = None
        self.password_reset_expires = None

class UserSession(BaseModel):
    """Sessions utilisateur pour le tracking"""
    
    __tablename__ = "user_sessions"
    
    user_id = Column(
        UUID(as_uuid=True),
        nullable=False,
        index=True,
        comment="ID de l'utilisateur"
    )
    
    session_token = Column(
        String(255),
        unique=True,
        nullable=False,
        index=True,
        comment="Token de session"
    )
    
    refresh_token = Column(
        String(255),
        unique=True,
        nullable=True,
        comment="Token de rafraîchissement"
    )
    
    expires_at = Column(
        DateTime(timezone=True),
        nullable=False,
        comment="Date d'expiration"
    )
    
    is_active = Column(
        Boolean,
        default=True,
        nullable=False,
        comment="Session active"
    )
    
    ip_address = Column(
        String(45),
        nullable=True,
        comment="Adresse IP"
    )
    
    user_agent = Column(
        String(500),
        nullable=True,
        comment="User agent"
    )
    
    device_info = Column(
        JSONB,
        default=dict,
        nullable=False,
        comment="Informations sur l'appareil"
    )
    
    # Relations
    user = relationship("User", back_populates="user_sessions")
    
    # Contraintes
    __table_args__ = (
        Index('idx_session_user_active', 'user_id', 'is_active'),
        Index('idx_session_expires', 'expires_at'),
    )
    
    @hybrid_property
    def is_expired(self):
        """Vérifier si la session est expirée"""
        return datetime.now(timezone.utc) > self.expires_at
    
    def revoke(self):
        """Révoquer la session"""
        self.is_active = False
```

#### Modèle Personnage Avancé

```python
# app/models/character.py
from sqlalchemy import Column, String, Integer, Float, Boolean, DateTime, Enum, ForeignKey, Index, CheckConstraint, Text
from sqlalchemy.dialects.postgresql import JSONB, UUID
from sqlalchemy.orm import relationship, validates
from sqlalchemy.ext.hybrid import hybrid_property
from datetime import datetime, timezone
import enum
from typing import Dict, Any, List

from app.models.base import BaseModel, GameEntityMixin, StatsMixin

class CharacterType(enum.Enum):
    """Types de personnages"""
    WARRIOR = "warrior"
    MAGE = "mage"
    ARCHER = "archer"
    ASSASSIN = "assassin"
    TANK = "tank"
    SUPPORT = "support"
    HYBRID = "hybrid"

class CharacterRarity(enum.Enum):
    """Raretés des personnages"""
    COMMON = "common"
    UNCOMMON = "uncommon"
    RARE = "rare"
    EPIC = "epic"
    LEGENDARY = "legendary"
    MYTHIC = "mythic"

class CharacterStatus(enum.Enum):
    """Statuts des personnages"""
    ACTIVE = "active"
    INACTIVE = "inactive"
    TRAINING = "training"
    INJURED = "injured"
    RETIRED = "retired"

class Character(BaseModel, GameEntityMixin, StatsMixin):
    """Modèle de personnage principal"""
    
    __tablename__ = "characters"
    
    # Propriétaire
    owner_id = Column(
        UUID(as_uuid=True),
        ForeignKey("users.id", ondelete="CASCADE"),
        nullable=False,
        index=True,
        comment="ID du propriétaire"
    )
    
    # Informations de base
    character_type = Column(
        Enum(CharacterType),
        nullable=False,
        index=True,
        comment="Type de personnage"
    )
    
    rarity = Column(
        Enum(CharacterRarity),
        default=CharacterRarity.COMMON,
        nullable=False,
        index=True,
        comment="Rareté du personnage"
    )
    
    status = Column(
        Enum(CharacterStatus),
        default=CharacterStatus.ACTIVE,
        nullable=False,
        index=True,
        comment="Statut du personnage"
    )
    
    # Progression
    level = Column(
        Integer,
        default=1,
        nullable=False,
        comment="Niveau du personnage"
    )
    
    experience = Column(
        Integer,
        default=0,
        nullable=False,
        comment="Points d'expérience"
    )
    
    # Statistiques de base
    health = Column(
        Integer,
        nullable=False,
        comment="Points de vie"
    )
    
    attack = Column(
        Integer,
        nullable=False,
        comment="Puissance d'attaque"
    )
    
    defense = Column(
        Integer,
        nullable=False,
        comment="Défense"
    )
    
    speed = Column(
        Integer,
        nullable=False,
        comment="Vitesse"
    )
    
    # Statistiques avancées
    critical_chance = Column(
        Float,
        default=0.05,
        nullable=False,
        comment="Chance de critique (0.0-1.0)"
    )
    
    critical_damage = Column(
        Float,
        default=1.5,
        nullable=False,
        comment="Multiplicateur de dégâts critiques"
    )
    
    accuracy = Column(
        Float,
        default=0.95,
        nullable=False,
        comment="Précision (0.0-1.0)"
    )
    
    evasion = Column(
        Float,
        default=0.05,
        nullable=False,
        comment="Esquive (0.0-1.0)"
    )
    
    # Résistances élémentaires
    fire_resistance = Column(
        Float,
        default=0.0,
        nullable=False,
        comment="Résistance au feu (-1.0 à 1.0)"
    )
    
    water_resistance = Column(
        Float,
        default=0.0,
        nullable=False,
        comment="Résistance à l'eau (-1.0 à 1.0)"
    )
    
    earth_resistance = Column(
        Float,
        default=0.0,
        nullable=False,
        comment="Résistance à la terre (-1.0 à 1.0)"
    )
    
    air_resistance = Column(
        Float,
        default=0.0,
        nullable=False,
        comment="Résistance à l'air (-1.0 à 1.0)"
    )
    
    # Données IA
    ai_prompt = Column(
        JSONB,
        nullable=True,
        comment="Données de génération IA"
    )
    
    image_url = Column(
        String(500),
        nullable=True,
        comment="URL de l'image générée"
    )
    
    # Statistiques de combat
    battles_fought = Column(
        Integer,
        default=0,
        nullable=False,
        comment="Nombre de combats"
    )
    
    battles_won = Column(
        Integer,
        default=0,
        nullable=False,
        comment="Combats gagnés"
    )
    
    total_damage_dealt = Column(
        Integer,
        default=0,
        nullable=False,
        comment="Dégâts totaux infligés"
    )
    
    total_damage_received = Column(
        Integer,
        default=0,
        nullable=False,
        comment="Dégâts totaux reçus"
    )
    
    # Relations
    owner = relationship("User", back_populates="characters")
    
    abilities = relationship(
        "CharacterAbility",
        back_populates="character",
        lazy="dynamic",
        cascade="all, delete-orphan"
    )
    
    equipment = relationship(
        "CharacterEquipment",
        back_populates="character",
        uselist=False,
        cascade="all, delete-orphan"
    )
    
    battle_participations = relationship(
        "BattleParticipant",
        back_populates="character",
        lazy="dynamic"
    )
    
    # Contraintes
    __table_args__ = (
        CheckConstraint('level >= 1 AND level <= 100', name='valid_character_level'),
        CheckConstraint('experience >= 0', name='valid_character_experience'),
        CheckConstraint('health >= 1 AND health <= 1000', name='valid_health'),
        CheckConstraint('attack >= 1 AND attack <= 100', name='valid_attack'),
        CheckConstraint('defense >= 1 AND defense <= 100', name='valid_defense'),
        CheckConstraint('speed >= 1 AND speed <= 100', name='valid_speed'),
        CheckConstraint('critical_chance >= 0.0 AND critical_chance <= 1.0', name='valid_critical_chance'),
        CheckConstraint('critical_damage >= 1.0 AND critical_damage <= 5.0', name='valid_critical_damage'),
        CheckConstraint('accuracy >= 0.0 AND accuracy <= 1.0', name='valid_accuracy'),
        CheckConstraint('evasion >= 0.0 AND evasion <= 1.0', name='valid_evasion'),
        CheckConstraint('battles_won <= battles_fought', name='valid_battle_stats'),
        Index('idx_character_owner_active', 'owner_id', 'is_active'),
        Index('idx_character_type_rarity', 'character_type', 'rarity'),
        Index('idx_character_combat_power', 'health', 'attack', 'defense', 'speed'),
    )
    
    # Validations
    @validates('health', 'attack', 'defense', 'speed')
    def validate_base_stats(self, key, value):
        """Valider les statistiques de base"""
        if key == 'health':
            if value < 1 or value > 1000:
                raise ValueError("La santé doit être entre 1 et 1000")
        else:
            if value < 1 or value > 100:
                raise ValueError(f"La {key} doit être entre 1 et 100")
        return value
    
    @validates('critical_chance', 'accuracy', 'evasion')
    def validate_percentages(self, key, value):
        """Valider les pourcentages"""
        if value < 0.0 or value > 1.0:
            raise ValueError(f"La {key} doit être entre 0.0 et 1.0")
        return round(value, 3)
    
    @validates('fire_resistance', 'water_resistance', 'earth_resistance', 'air_resistance')
    def validate_resistances(self, key, value):
        """Valider les résistances"""
        if value < -1.0 or value > 1.0:
            raise ValueError(f"La {key} doit être entre -1.0 et 1.0")
        return round(value, 3)
    
    # Propriétés calculées
    @hybrid_property
    def total_stats(self):
        """Total des statistiques de base"""
        return self.health + self.attack + self.defense + self.speed
    
    @hybrid_property
    def combat_power(self):
        """Puissance de combat calculée"""
        base_power = (
            self.health * 0.3 +
            self.attack * 0.4 +
            self.defense * 0.2 +
            self.speed * 0.1
        )
        
        secondary_bonus = (
            self.critical_chance * 50 +
            (self.critical_damage - 1) * 20 +
            self.accuracy * 30 +
            self.evasion * 40
        )
        
        return round(base_power + secondary_bonus, 2)
    
    @hybrid_property
    def win_rate(self):
        """Taux de victoire"""
        if self.battles_fought == 0:
            return 0.0
        return round(self.battles_won / self.battles_fought, 3)
    
    @hybrid_property
    def damage_ratio(self):
        """Ratio dégâts infligés/reçus"""
        if self.total_damage_received == 0:
            return float('inf') if self.total_damage_dealt > 0 else 0.0
        return round(self.total_damage_dealt / self.total_damage_received, 3)
    
    @hybrid_property
    def experience_to_next_level(self):
        """Expérience nécessaire pour le niveau suivant"""
        base_xp = 500
        next_level_xp = base_xp * self.level
        return max(0, next_level_xp - self.experience)
    
    # Méthodes métier
    def add_experience(self, amount: int) -> bool:
        """Ajouter de l'expérience et gérer les montées de niveau"""
        if amount <= 0:
            return False
        
        self.experience += amount
        
        # Vérifier les montées de niveau
        leveled_up = False
        while self.experience_to_next_level <= 0 and self.level < 100:
            self.level += 1
            leveled_up = True
            
            # Bonus de statistiques à chaque niveau
            self._apply_level_up_bonus()
        
        return leveled_up
    
    def _apply_level_up_bonus(self):
        """Appliquer les bonus de montée de niveau"""
        # Bonus basé sur le type de personnage
        type_bonuses = {
            CharacterType.WARRIOR: {'health': 5, 'attack': 2, 'defense': 2, 'speed': 1},
            CharacterType.MAGE: {'health': 2, 'attack': 3, 'defense': 1, 'speed': 2},
            CharacterType.ARCHER: {'health': 3, 'attack': 3, 'defense': 1, 'speed': 3},
            CharacterType.ASSASSIN: {'health': 2, 'attack': 4, 'defense': 1, 'speed': 3},
            CharacterType.TANK: {'health': 6, 'attack': 1, 'defense': 3, 'speed': 0},
            CharacterType.SUPPORT: {'health': 4, 'attack': 1, 'defense': 2, 'speed': 2},
            CharacterType.HYBRID: {'health': 3, 'attack': 2, 'defense': 2, 'speed': 2}
        }
        
        bonuses = type_bonuses.get(self.character_type, {})
        
        self.health = min(1000, self.health + bonuses.get('health', 0))
        self.attack = min(100, self.attack + bonuses.get('attack', 0))
        self.defense = min(100, self.defense + bonuses.get('defense', 0))
        self.speed = min(100, self.speed + bonuses.get('speed', 0))
    
    def record_battle_result(self, won: bool, damage_dealt: int, damage_received: int):
        """Enregistrer le résultat d'un combat"""
        self.battles_fought += 1
        if won:
            self.battles_won += 1
        
        self.total_damage_dealt += damage_dealt
        self.total_damage_received += damage_received
    
    def can_battle(self) -> bool:
        """Vérifier si le personnage peut combattre"""
        return (
            self.status == CharacterStatus.ACTIVE and
            self.is_active and
            not self.is_deleted
        )
    
    def get_effective_stat(self, stat_name: str) -> float:
        """Obtenir une statistique avec les bonus d'équipement"""
        base_value = getattr(self, stat_name, 0)
        
        if self.equipment:
            equipment_bonus = self.equipment.get_stat_bonus(stat_name)
            return base_value + equipment_bonus
        
        return base_value

class CharacterAbility(BaseModel):
    """Capacités spéciales des personnages"""
    
    __tablename__ = "character_abilities"
    
    character_id = Column(
        UUID(as_uuid=True),
        ForeignKey("characters.id", ondelete="CASCADE"),
        nullable=False,
        index=True,
        comment="ID du personnage"
    )
    
    name = Column(
        String(50),
        nullable=False,
        comment="Nom de la capacité"
    )
    
    description = Column(
        Text,
        nullable=False,
        comment="Description de la capacité"
    )
    
    ability_type = Column(
        String(20),
        nullable=False,
        comment="Type de capacité"
    )
    
    cooldown = Column(
        Integer,
        default=0,
        nullable=False,
        comment="Temps de recharge en secondes"
    )
    
    energy_cost = Column(
        Integer,
        default=0,
        nullable=False,
        comment="Coût en énergie"
    )
    
    damage_multiplier = Column(
        Float,
        default=1.0,
        nullable=False,
        comment="Multiplicateur de dégâts"
    )
    
    effects = Column(
        JSONB,
        default=list,
        nullable=False,
        comment="Effets spéciaux"
    )
    
    # Relations
    character = relationship("Character", back_populates="abilities")
    
    # Contraintes
    __table_args__ = (
        CheckConstraint('cooldown >= 0 AND cooldown <= 100', name='valid_cooldown'),
        CheckConstraint('energy_cost >= 0 AND energy_cost <= 100', name='valid_energy_cost'),
        CheckConstraint('damage_multiplier >= 0.0 AND damage_multiplier <= 10.0', name='valid_damage_multiplier'),
        Index('idx_ability_character_type', 'character_id', 'ability_type'),
    )

class CharacterEquipment(BaseModel):
    """Équipement des personnages"""
    
    __tablename__ = "character_equipment"
    
    character_id = Column(
        UUID(as_uuid=True),
        ForeignKey("characters.id", ondelete="CASCADE"),
        nullable=False,
        unique=True,
        comment="ID du personnage"
    )
    
    weapon = Column(
        String(100),
        nullable=True,
        comment="Arme équipée"
    )
    
    armor = Column(
        String(100),
        nullable=True,
        comment="Armure équipée"
    )
    
    accessory = Column(
        String(100),
        nullable=True,
        comment="Accessoire équipé"
    )
    
    stat_bonuses = Column(
        JSONB,
        default=dict,
        nullable=False,
        comment="Bonus de statistiques"
    )
    
    special_effects = Column(
        JSONB,
        default=list,
        nullable=False,
        comment="Effets spéciaux"
    )
    
    # Relations
    character = relationship("Character", back_populates="equipment")
    
    def get_stat_bonus(self, stat_name: str) -> int:
        """Obtenir le bonus d'une statistique"""
        if not self.stat_bonuses:
            return 0
        return self.stat_bonuses.get(stat_name, 0)
    
    def set_stat_bonus(self, stat_name: str, bonus: int):
        """Définir le bonus d'une statistique"""
        if not self.stat_bonuses:
            self.stat_bonuses = {}
        self.stat_bonuses[stat_name] = bonus
    
    def has_effect(self, effect_name: str) -> bool:
        """Vérifier si un effet spécial est actif"""
        return self.special_effects and effect_name in self.special_effects
```

Ces modèles SQLAlchemy avancés pour Brawl Anything fournissent une structure de données robuste et optimisée qui supporte toutes les fonctionnalités du jeu. L'utilisation de contraintes au niveau base de données, de validations Pydantic, et de propriétés calculées garantit l'intégrité des données tout en maintenant des performances élevées.


### 3.3 Relations et Associations

Les relations entre entités dans Brawl Anything utilisent les capacités avancées de SQLAlchemy pour modéliser des associations complexes tout en maintenant les performances et l'intégrité référentielle. Cette section couvre l'implémentation des relations many-to-many, one-to-many, et les patterns d'association avancés.

#### Modèles de Combat et Relations Complexes

```python
# app/models/combat.py
from sqlalchemy import Column, String, Integer, DateTime, Enum, ForeignKey, Table, Index, CheckConstraint
from sqlalchemy.dialects.postgresql import JSONB, UUID
from sqlalchemy.orm import relationship, validates
from sqlalchemy.ext.hybrid import hybrid_property
from datetime import datetime, timezone
import enum
from typing import List, Dict, Any

from app.models.base import BaseModel

class BattleType(enum.Enum):
    """Types de combat"""
    QUICK_MATCH = "quick_match"
    RANKED = "ranked"
    TOURNAMENT = "tournament"
    FRIENDLY = "friendly"
    AI_TRAINING = "ai_training"

class BattleStatus(enum.Enum):
    """Statuts de combat"""
    WAITING = "waiting"
    IN_PROGRESS = "in_progress"
    COMPLETED = "completed"
    CANCELLED = "cancelled"
    ABANDONED = "abandoned"

class BattleResult(enum.Enum):
    """Résultats de combat"""
    VICTORY = "victory"
    DEFEAT = "defeat"
    DRAW = "draw"

# Table d'association pour les spectateurs de combat
battle_spectators = Table(
    'battle_spectators',
    BaseModel.metadata,
    Column('battle_id', UUID(as_uuid=True), ForeignKey('battles.id', ondelete='CASCADE'), primary_key=True),
    Column('user_id', UUID(as_uuid=True), ForeignKey('users.id', ondelete='CASCADE'), primary_key=True),
    Column('joined_at', DateTime(timezone=True), default=datetime.utcnow),
    Index('idx_battle_spectators_battle', 'battle_id'),
    Index('idx_battle_spectators_user', 'user_id')
)

class Battle(BaseModel):
    """Modèle de combat principal"""
    
    __tablename__ = "battles"
    
    # Configuration du combat
    battle_type = Column(
        Enum(BattleType),
        nullable=False,
        index=True,
        comment="Type de combat"
    )
    
    status = Column(
        Enum(BattleStatus),
        default=BattleStatus.WAITING,
        nullable=False,
        index=True,
        comment="Statut du combat"
    )
    
    # Timing
    started_at = Column(
        DateTime(timezone=True),
        nullable=True,
        comment="Début du combat"
    )
    
    ended_at = Column(
        DateTime(timezone=True),
        nullable=True,
        comment="Fin du combat"
    )
    
    duration_seconds = Column(
        Integer,
        nullable=True,
        comment="Durée en secondes"
    )
    
    # Configuration de jeu
    max_participants = Column(
        Integer,
        default=2,
        nullable=False,
        comment="Nombre maximum de participants"
    )
    
    arena_config = Column(
        JSONB,
        default=dict,
        nullable=False,
        comment="Configuration de l'arène"
    )
    
    game_rules = Column(
        JSONB,
        default=dict,
        nullable=False,
        comment="Règles du jeu"
    )
    
    # Résultats
    winner_id = Column(
        UUID(as_uuid=True),
        ForeignKey("users.id"),
        nullable=True,
        comment="ID du gagnant"
    )
    
    battle_data = Column(
        JSONB,
        default=dict,
        nullable=False,
        comment="Données détaillées du combat"
    )
    
    # Relations
    participants = relationship(
        "BattleParticipant",
        back_populates="battle",
        lazy="dynamic",
        cascade="all, delete-orphan"
    )
    
    spectators = relationship(
        "User",
        secondary=battle_spectators,
        lazy="dynamic",
        backref="watched_battles"
    )
    
    winner = relationship("User", foreign_keys=[winner_id])
    
    battle_events = relationship(
        "BattleEvent",
        back_populates="battle",
        lazy="dynamic",
        cascade="all, delete-orphan",
        order_by="BattleEvent.timestamp"
    )
    
    # Contraintes
    __table_args__ = (
        CheckConstraint('max_participants >= 2 AND max_participants <= 8', name='valid_max_participants'),
        CheckConstraint('duration_seconds IS NULL OR duration_seconds >= 0', name='valid_duration'),
        Index('idx_battle_type_status', 'battle_type', 'status'),
        Index('idx_battle_timing', 'started_at', 'ended_at'),
        Index('idx_battle_winner', 'winner_id'),
    )
    
    @hybrid_property
    def is_active(self):
        """Vérifier si le combat est actif"""
        return self.status in [BattleStatus.WAITING, BattleStatus.IN_PROGRESS]
    
    @hybrid_property
    def participant_count(self):
        """Nombre de participants"""
        return self.participants.count()
    
    @hybrid_property
    def is_full(self):
        """Vérifier si le combat est complet"""
        return self.participant_count >= self.max_participants
    
    def can_join(self, user_id: str) -> bool:
        """Vérifier si un utilisateur peut rejoindre"""
        if self.status != BattleStatus.WAITING:
            return False
        
        if self.is_full:
            return False
        
        # Vérifier si l'utilisateur n'est pas déjà participant
        existing = self.participants.filter_by(user_id=user_id).first()
        return existing is None
    
    def start_battle(self):
        """Démarrer le combat"""
        if self.status == BattleStatus.WAITING and self.participant_count >= 2:
            self.status = BattleStatus.IN_PROGRESS
            self.started_at = datetime.now(timezone.utc)
    
    def end_battle(self, winner_id: str = None):
        """Terminer le combat"""
        if self.status == BattleStatus.IN_PROGRESS:
            self.status = BattleStatus.COMPLETED
            self.ended_at = datetime.now(timezone.utc)
            self.winner_id = winner_id
            
            if self.started_at and self.ended_at:
                self.duration_seconds = int((self.ended_at - self.started_at).total_seconds())

class BattleParticipant(BaseModel):
    """Participants aux combats"""
    
    __tablename__ = "battle_participants"
    
    battle_id = Column(
        UUID(as_uuid=True),
        ForeignKey("battles.id", ondelete="CASCADE"),
        nullable=False,
        index=True,
        comment="ID du combat"
    )
    
    user_id = Column(
        UUID(as_uuid=True),
        ForeignKey("users.id", ondelete="CASCADE"),
        nullable=False,
        index=True,
        comment="ID de l'utilisateur"
    )
    
    character_id = Column(
        UUID(as_uuid=True),
        ForeignKey("characters.id", ondelete="CASCADE"),
        nullable=False,
        index=True,
        comment="ID du personnage"
    )
    
    # Position et équipe
    team = Column(
        Integer,
        nullable=True,
        comment="Numéro d'équipe"
    )
    
    position = Column(
        Integer,
        nullable=True,
        comment="Position dans l'équipe"
    )
    
    # Statut
    joined_at = Column(
        DateTime(timezone=True),
        default=datetime.utcnow,
        nullable=False,
        comment="Moment de participation"
    )
    
    is_ready = Column(
        Boolean,
        default=False,
        nullable=False,
        comment="Prêt à combattre"
    )
    
    # Résultats
    result = Column(
        Enum(BattleResult),
        nullable=True,
        comment="Résultat du combat"
    )
    
    damage_dealt = Column(
        Integer,
        default=0,
        nullable=False,
        comment="Dégâts infligés"
    )
    
    damage_received = Column(
        Integer,
        default=0,
        nullable=False,
        comment="Dégâts reçus"
    )
    
    abilities_used = Column(
        JSONB,
        default=list,
        nullable=False,
        comment="Capacités utilisées"
    )
    
    experience_gained = Column(
        Integer,
        default=0,
        nullable=False,
        comment="Expérience gagnée"
    )
    
    # Relations
    battle = relationship("Battle", back_populates="participants")
    user = relationship("User", back_populates="battle_participations")
    character = relationship("Character", back_populates="battle_participations")
    
    # Contraintes
    __table_args__ = (
        CheckConstraint('damage_dealt >= 0', name='valid_damage_dealt'),
        CheckConstraint('damage_received >= 0', name='valid_damage_received'),
        CheckConstraint('experience_gained >= 0', name='valid_experience_gained'),
        Index('idx_participant_battle_user', 'battle_id', 'user_id'),
        Index('idx_participant_character', 'character_id'),
        UniqueConstraint('battle_id', 'user_id', name='unique_battle_user'),
    )

class BattleEvent(BaseModel):
    """Événements de combat pour le replay"""
    
    __tablename__ = "battle_events"
    
    battle_id = Column(
        UUID(as_uuid=True),
        ForeignKey("battles.id", ondelete="CASCADE"),
        nullable=False,
        index=True,
        comment="ID du combat"
    )
    
    timestamp = Column(
        DateTime(timezone=True),
        default=datetime.utcnow,
        nullable=False,
        comment="Moment de l'événement"
    )
    
    event_type = Column(
        String(50),
        nullable=False,
        comment="Type d'événement"
    )
    
    actor_id = Column(
        UUID(as_uuid=True),
        nullable=True,
        comment="ID de l'acteur"
    )
    
    target_id = Column(
        UUID(as_uuid=True),
        nullable=True,
        comment="ID de la cible"
    )
    
    event_data = Column(
        JSONB,
        default=dict,
        nullable=False,
        comment="Données de l'événement"
    )
    
    # Relations
    battle = relationship("Battle", back_populates="battle_events")
    
    # Contraintes
    __table_args__ = (
        Index('idx_event_battle_timestamp', 'battle_id', 'timestamp'),
        Index('idx_event_type', 'event_type'),
    )
```

### 3.4 Migrations avec Alembic

Alembic gère l'évolution du schéma de base de données de Brawl Anything avec des migrations versionnées, permettant des déploiements sûrs et des rollbacks en cas de problème.

#### Configuration Alembic Avancée

```python
# alembic/env.py
from logging.config import fileConfig
from sqlalchemy import engine_from_config, pool
from alembic import context
import asyncio
from sqlalchemy.ext.asyncio import create_async_engine

# Configuration Alembic
config = context.config

# Configuration du logging
if config.config_file_name is not None:
    fileConfig(config.config_file_name)

# Importer tous les modèles pour la détection automatique
from app.models.base import Base
from app.models.user import User, UserSession
from app.models.character import Character, CharacterAbility, CharacterEquipment
from app.models.combat import Battle, BattleParticipant, BattleEvent

# Métadonnées cibles pour les migrations automatiques
target_metadata = Base.metadata

def run_migrations_offline() -> None:
    """Exécuter les migrations en mode offline"""
    url = config.get_main_option("sqlalchemy.url")
    context.configure(
        url=url,
        target_metadata=target_metadata,
        literal_binds=True,
        dialect_opts={"paramstyle": "named"},
        compare_type=True,
        compare_server_default=True,
        render_as_batch=True
    )

    with context.begin_transaction():
        context.run_migrations()

def do_run_migrations(connection):
    """Exécuter les migrations avec une connexion"""
    context.configure(
        connection=connection,
        target_metadata=target_metadata,
        compare_type=True,
        compare_server_default=True,
        render_as_batch=True
    )

    with context.begin_transaction():
        context.run_migrations()

async def run_async_migrations():
    """Exécuter les migrations en mode async"""
    connectable = create_async_engine(
        config.get_main_option("sqlalchemy.url"),
        poolclass=pool.NullPool,
    )

    async with connectable.connect() as connection:
        await connection.run_sync(do_run_migrations)

    await connectable.dispose()

def run_migrations_online() -> None:
    """Exécuter les migrations en mode online"""
    asyncio.run(run_async_migrations())

if context.is_offline_mode():
    run_migrations_offline()
else:
    run_migrations_online()
```

#### Scripts de Migration Personnalisés

```python
# scripts/migration_helpers.py
from alembic import command
from alembic.config import Config
from sqlalchemy import text
import asyncio
from app.config.database import db_manager

class MigrationManager:
    """Gestionnaire de migrations personnalisé"""
    
    def __init__(self):
        self.alembic_cfg = Config("alembic.ini")
    
    def create_migration(self, message: str, autogenerate: bool = True):
        """Créer une nouvelle migration"""
        if autogenerate:
            command.revision(self.alembic_cfg, message=message, autogenerate=True)
        else:
            command.revision(self.alembic_cfg, message=message)
    
    def upgrade_database(self, revision: str = "head"):
        """Mettre à jour la base de données"""
        command.upgrade(self.alembic_cfg, revision)
    
    def downgrade_database(self, revision: str):
        """Rétrograder la base de données"""
        command.downgrade(self.alembic_cfg, revision)
    
    def get_current_revision(self):
        """Obtenir la révision actuelle"""
        return command.current(self.alembic_cfg)
    
    def get_migration_history(self):
        """Obtenir l'historique des migrations"""
        return command.history(self.alembic_cfg)
    
    async def backup_before_migration(self):
        """Créer une sauvegarde avant migration"""
        async with db_manager.get_session() as session:
            # Créer un dump de la base de données
            backup_query = text("""
                SELECT pg_dump('brawl_anything') AS backup_data
            """)
            result = await session.execute(backup_query)
            backup_data = result.scalar()
            
            # Sauvegarder dans un fichier
            import datetime
            timestamp = datetime.datetime.now().strftime("%Y%m%d_%H%M%S")
            backup_file = f"backups/db_backup_{timestamp}.sql"
            
            with open(backup_file, 'w') as f:
                f.write(backup_data)
            
            return backup_file
    
    async def verify_migration_integrity(self):
        """Vérifier l'intégrité après migration"""
        async with db_manager.get_session() as session:
            # Vérifier les contraintes
            integrity_checks = [
                "SELECT COUNT(*) FROM users WHERE email IS NULL",
                "SELECT COUNT(*) FROM characters WHERE owner_id NOT IN (SELECT id FROM users)",
                "SELECT COUNT(*) FROM battle_participants WHERE battle_id NOT IN (SELECT id FROM battles)"
            ]
            
            for check in integrity_checks:
                result = await session.execute(text(check))
                count = result.scalar()
                if count > 0:
                    raise Exception(f"Intégrité compromise: {check} retourne {count}")
    
    async def populate_initial_data(self):
        """Peupler avec des données initiales"""
        async with db_manager.get_session() as session:
            # Créer un utilisateur admin par défaut
            admin_exists = await session.execute(
                text("SELECT COUNT(*) FROM users WHERE role = 'admin'")
            )
            
            if admin_exists.scalar() == 0:
                await session.execute(text("""
                    INSERT INTO users (id, username, email, password_hash, role, status, email_verified)
                    VALUES (
                        gen_random_uuid(),
                        'admin',
                        'admin@brawlanything.com',
                        '$2b$12$dummy_hash_for_initial_admin',
                        'admin',
                        'active',
                        true
                    )
                """))
                await session.commit()

# Exemple de migration personnalisée
"""
# migrations/versions/001_add_character_stats.py
from alembic import op
import sqlalchemy as sa
from sqlalchemy.dialects import postgresql

revision = '001'
down_revision = None
branch_labels = None
depends_on = None

def upgrade():
    # Ajouter les nouvelles colonnes de statistiques
    op.add_column('characters', sa.Column('critical_chance', sa.Float(), nullable=False, server_default='0.05'))
    op.add_column('characters', sa.Column('critical_damage', sa.Float(), nullable=False, server_default='1.5'))
    op.add_column('characters', sa.Column('accuracy', sa.Float(), nullable=False, server_default='0.95'))
    op.add_column('characters', sa.Column('evasion', sa.Float(), nullable=False, server_default='0.05'))
    
    # Ajouter les contraintes
    op.create_check_constraint(
        'valid_critical_chance',
        'characters',
        'critical_chance >= 0.0 AND critical_chance <= 1.0'
    )
    
    op.create_check_constraint(
        'valid_critical_damage',
        'characters',
        'critical_damage >= 1.0 AND critical_damage <= 5.0'
    )
    
    # Créer un index pour les requêtes de combat
    op.create_index(
        'idx_character_combat_stats',
        'characters',
        ['critical_chance', 'critical_damage', 'accuracy', 'evasion']
    )

def downgrade():
    # Supprimer l'index
    op.drop_index('idx_character_combat_stats', table_name='characters')
    
    # Supprimer les contraintes
    op.drop_constraint('valid_critical_damage', 'characters', type_='check')
    op.drop_constraint('valid_critical_chance', 'characters', type_='check')
    
    # Supprimer les colonnes
    op.drop_column('characters', 'evasion')
    op.drop_column('characters', 'accuracy')
    op.drop_column('characters', 'critical_damage')
    op.drop_column('characters', 'critical_chance')
"""
```

### 3.5 Patterns Repository et Unit of Work

Les patterns Repository et Unit of Work encapsulent l'accès aux données et la gestion des transactions pour maintenir une architecture propre et testable.

#### Implémentation du Pattern Repository

```python
# app/repositories/base.py
from abc import ABC, abstractmethod
from typing import TypeVar, Generic, List, Optional, Dict, Any
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy import select, update, delete, func
from sqlalchemy.orm import selectinload, joinedload

from app.models.base import BaseModel

T = TypeVar('T', bound=BaseModel)

class BaseRepository(Generic[T], ABC):
    """Repository de base avec opérations CRUD"""
    
    def __init__(self, session: AsyncSession, model_class: type[T]):
        self.session = session
        self.model_class = model_class
    
    async def create(self, **kwargs) -> T:
        """Créer une nouvelle entité"""
        entity = self.model_class(**kwargs)
        self.session.add(entity)
        await self.session.flush()
        await self.session.refresh(entity)
        return entity
    
    async def get_by_id(self, entity_id: str) -> Optional[T]:
        """Récupérer par ID"""
        stmt = select(self.model_class).where(
            self.model_class.id == entity_id,
            self.model_class.is_deleted == False
        )
        result = await self.session.execute(stmt)
        return result.scalar_one_or_none()
    
    async def get_all(
        self,
        offset: int = 0,
        limit: int = 100,
        filters: Optional[Dict[str, Any]] = None,
        order_by: Optional[str] = None
    ) -> List[T]:
        """Récupérer toutes les entités avec pagination"""
        stmt = select(self.model_class).where(self.model_class.is_deleted == False)
        
        # Appliquer les filtres
        if filters:
            for key, value in filters.items():
                if hasattr(self.model_class, key):
                    column = getattr(self.model_class, key)
                    if isinstance(value, list):
                        stmt = stmt.where(column.in_(value))
                    else:
                        stmt = stmt.where(column == value)
        
        # Appliquer le tri
        if order_by and hasattr(self.model_class, order_by):
            column = getattr(self.model_class, order_by)
            stmt = stmt.order_by(column)
        
        # Appliquer la pagination
        stmt = stmt.offset(offset).limit(limit)
        
        result = await self.session.execute(stmt)
        return result.scalars().all()
    
    async def count(self, filters: Optional[Dict[str, Any]] = None) -> int:
        """Compter les entités"""
        stmt = select(func.count(self.model_class.id)).where(
            self.model_class.is_deleted == False
        )
        
        if filters:
            for key, value in filters.items():
                if hasattr(self.model_class, key):
                    column = getattr(self.model_class, key)
                    stmt = stmt.where(column == value)
        
        result = await self.session.execute(stmt)
        return result.scalar()
    
    async def update(self, entity_id: str, **kwargs) -> Optional[T]:
        """Mettre à jour une entité"""
        stmt = (
            update(self.model_class)
            .where(
                self.model_class.id == entity_id,
                self.model_class.is_deleted == False
            )
            .values(**kwargs)
            .returning(self.model_class)
        )
        
        result = await self.session.execute(stmt)
        return result.scalar_one_or_none()
    
    async def delete(self, entity_id: str) -> bool:
        """Suppression logique"""
        stmt = (
            update(self.model_class)
            .where(
                self.model_class.id == entity_id,
                self.model_class.is_deleted == False
            )
            .values(is_deleted=True, deleted_at=func.now())
        )
        
        result = await self.session.execute(stmt)
        return result.rowcount > 0
    
    async def hard_delete(self, entity_id: str) -> bool:
        """Suppression physique"""
        stmt = delete(self.model_class).where(self.model_class.id == entity_id)
        result = await self.session.execute(stmt)
        return result.rowcount > 0

# app/repositories/user_repository.py
from typing import Optional, List
from sqlalchemy import select, func
from sqlalchemy.orm import selectinload

from app.repositories.base import BaseRepository
from app.models.user import User, UserStatus, UserRole

class UserRepository(BaseRepository[User]):
    """Repository pour les utilisateurs"""
    
    def __init__(self, session):
        super().__init__(session, User)
    
    async def get_by_username(self, username: str) -> Optional[User]:
        """Récupérer par nom d'utilisateur"""
        stmt = select(User).where(
            User.username == username.lower(),
            User.is_deleted == False
        )
        result = await self.session.execute(stmt)
        return result.scalar_one_or_none()
    
    async def get_by_email(self, email: str) -> Optional[User]:
        """Récupérer par email"""
        stmt = select(User).where(
            User.email == email.lower(),
            User.is_deleted == False
        )
        result = await self.session.execute(stmt)
        return result.scalar_one_or_none()
    
    async def get_with_characters(self, user_id: str) -> Optional[User]:
        """Récupérer avec les personnages"""
        stmt = (
            select(User)
            .options(selectinload(User.characters))
            .where(
                User.id == user_id,
                User.is_deleted == False
            )
        )
        result = await self.session.execute(stmt)
        return result.scalar_one_or_none()
    
    async def get_active_users(self, limit: int = 100) -> List[User]:
        """Récupérer les utilisateurs actifs"""
        stmt = (
            select(User)
            .where(
                User.status == UserStatus.ACTIVE,
                User.is_deleted == False
            )
            .order_by(User.last_login.desc())
            .limit(limit)
        )
        result = await self.session.execute(stmt)
        return result.scalars().all()
    
    async def get_leaderboard(self, limit: int = 100) -> List[User]:
        """Récupérer le classement"""
        stmt = (
            select(User)
            .where(
                User.status == UserStatus.ACTIVE,
                User.is_deleted == False
            )
            .order_by(User.level.desc(), User.experience.desc())
            .limit(limit)
        )
        result = await self.session.execute(stmt)
        return result.scalars().all()
    
    async def search_users(self, query: str, limit: int = 20) -> List[User]:
        """Rechercher des utilisateurs"""
        search_term = f"%{query.lower()}%"
        stmt = (
            select(User)
            .where(
                (User.username.ilike(search_term) | User.display_name.ilike(search_term)),
                User.status == UserStatus.ACTIVE,
                User.is_deleted == False
            )
            .order_by(User.username)
            .limit(limit)
        )
        result = await self.session.execute(stmt)
        return result.scalars().all()

# app/repositories/character_repository.py
from typing import Optional, List
from sqlalchemy import select, func
from sqlalchemy.orm import selectinload, joinedload

from app.repositories.base import BaseRepository
from app.models.character import Character, CharacterType, CharacterRarity, CharacterStatus

class CharacterRepository(BaseRepository[Character]):
    """Repository pour les personnages"""
    
    def __init__(self, session):
        super().__init__(session, Character)
    
    async def get_by_owner(self, owner_id: str) -> List[Character]:
        """Récupérer les personnages d'un propriétaire"""
        stmt = (
            select(Character)
            .where(
                Character.owner_id == owner_id,
                Character.is_deleted == False
            )
            .order_by(Character.created_at.desc())
        )
        result = await self.session.execute(stmt)
        return result.scalars().all()
    
    async def get_with_abilities(self, character_id: str) -> Optional[Character]:
        """Récupérer avec les capacités"""
        stmt = (
            select(Character)
            .options(
                selectinload(Character.abilities),
                selectinload(Character.equipment)
            )
            .where(
                Character.id == character_id,
                Character.is_deleted == False
            )
        )
        result = await self.session.execute(stmt)
        return result.scalar_one_or_none()
    
    async def get_available_for_battle(self, owner_id: str) -> List[Character]:
        """Récupérer les personnages disponibles pour le combat"""
        stmt = (
            select(Character)
            .where(
                Character.owner_id == owner_id,
                Character.status == CharacterStatus.ACTIVE,
                Character.is_active == True,
                Character.is_deleted == False
            )
            .order_by(Character.combat_power.desc())
        )
        result = await self.session.execute(stmt)
        return result.scalars().all()
    
    async def get_by_type_and_rarity(
        self,
        character_type: CharacterType,
        rarity: CharacterRarity,
        limit: int = 50
    ) -> List[Character]:
        """Récupérer par type et rareté"""
        stmt = (
            select(Character)
            .where(
                Character.character_type == character_type,
                Character.rarity == rarity,
                Character.is_active == True,
                Character.is_deleted == False
            )
            .order_by(Character.combat_power.desc())
            .limit(limit)
        )
        result = await self.session.execute(stmt)
        return result.scalars().all()
    
    async def get_top_characters(self, limit: int = 100) -> List[Character]:
        """Récupérer les meilleurs personnages"""
        stmt = (
            select(Character)
            .where(
                Character.is_active == True,
                Character.is_deleted == False
            )
            .order_by(
                Character.combat_power.desc(),
                Character.win_rate.desc(),
                Character.level.desc()
            )
            .limit(limit)
        )
        result = await self.session.execute(stmt)
        return result.scalars().all()
```

#### Pattern Unit of Work

```python
# app/repositories/unit_of_work.py
from typing import Optional
from sqlalchemy.ext.asyncio import AsyncSession
from contextlib import asynccontextmanager

from app.config.database import db_manager
from app.repositories.user_repository import UserRepository
from app.repositories.character_repository import CharacterRepository
from app.repositories.battle_repository import BattleRepository

class UnitOfWork:
    """Pattern Unit of Work pour gérer les transactions"""
    
    def __init__(self, session: AsyncSession):
        self.session = session
        self._users: Optional[UserRepository] = None
        self._characters: Optional[CharacterRepository] = None
        self._battles: Optional[BattleRepository] = None
    
    @property
    def users(self) -> UserRepository:
        if self._users is None:
            self._users = UserRepository(self.session)
        return self._users
    
    @property
    def characters(self) -> CharacterRepository:
        if self._characters is None:
            self._characters = CharacterRepository(self.session)
        return self._characters
    
    @property
    def battles(self) -> BattleRepository:
        if self._battles is None:
            self._battles = BattleRepository(self.session)
        return self._battles
    
    async def commit(self):
        """Valider la transaction"""
        await self.session.commit()
    
    async def rollback(self):
        """Annuler la transaction"""
        await self.session.rollback()
    
    async def flush(self):
        """Forcer l'écriture sans commit"""
        await self.session.flush()

@asynccontextmanager
async def get_unit_of_work():
    """Gestionnaire de contexte pour Unit of Work"""
    async with db_manager.get_session() as session:
        uow = UnitOfWork(session)
        try:
            yield uow
        except Exception:
            await uow.rollback()
            raise
        else:
            await uow.commit()
```

### 3.6 Optimisation et Performance

L'optimisation des performances de base de données est cruciale pour Brawl Anything afin de maintenir des temps de réponse rapides sous charge élevée.

#### Stratégies d'Optimisation

```python
# app/utils/database_optimization.py
from sqlalchemy import text, Index
from sqlalchemy.ext.asyncio import AsyncSession
from typing import List, Dict, Any
import asyncio
import time

class DatabaseOptimizer:
    """Optimiseur de base de données"""
    
    def __init__(self, session: AsyncSession):
        self.session = session
    
    async def analyze_slow_queries(self) -> List[Dict[str, Any]]:
        """Analyser les requêtes lentes"""
        query = text("""
            SELECT 
                query,
                calls,
                total_time,
                mean_time,
                rows
            FROM pg_stat_statements 
            WHERE mean_time > 100
            ORDER BY mean_time DESC
            LIMIT 20
        """)
        
        result = await self.session.execute(query)
        return [dict(row) for row in result]
    
    async def get_table_sizes(self) -> List[Dict[str, Any]]:
        """Obtenir les tailles des tables"""
        query = text("""
            SELECT 
                schemaname,
                tablename,
                pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) as size,
                pg_total_relation_size(schemaname||'.'||tablename) as size_bytes
            FROM pg_tables 
            WHERE schemaname = 'public'
            ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC
        """)
        
        result = await self.session.execute(query)
        return [dict(row) for row in result]
    
    async def get_index_usage(self) -> List[Dict[str, Any]]:
        """Analyser l'utilisation des index"""
        query = text("""
            SELECT 
                schemaname,
                tablename,
                indexname,
                idx_scan,
                idx_tup_read,
                idx_tup_fetch
            FROM pg_stat_user_indexes
            ORDER BY idx_scan DESC
        """)
        
        result = await self.session.execute(query)
        return [dict(row) for row in result]
    
    async def suggest_indexes(self) -> List[str]:
        """Suggérer des index manquants"""
        suggestions = []
        
        # Analyser les requêtes fréquentes sans index
        query = text("""
            SELECT DISTINCT
                schemaname,
                tablename,
                attname,
                n_distinct,
                correlation
            FROM pg_stats
            WHERE schemaname = 'public'
            AND n_distinct > 100
            AND correlation < 0.1
        """)
        
        result = await self.session.execute(query)
        for row in result:
            suggestion = f"CREATE INDEX idx_{row.tablename}_{row.attname} ON {row.tablename} ({row.attname});"
            suggestions.append(suggestion)
        
        return suggestions
    
    async def vacuum_analyze_tables(self):
        """Exécuter VACUUM ANALYZE sur toutes les tables"""
        tables = ['users', 'characters', 'battles', 'battle_participants', 'battle_events']
        
        for table in tables:
            await self.session.execute(text(f"VACUUM ANALYZE {table}"))
    
    async def update_table_statistics(self):
        """Mettre à jour les statistiques des tables"""
        await self.session.execute(text("ANALYZE"))

# Configuration des index optimisés
OPTIMIZED_INDEXES = [
    # Index pour les requêtes de combat
    Index('idx_characters_combat_lookup', 'owner_id', 'status', 'is_active', 'is_deleted'),
    Index('idx_battles_active_lookup', 'status', 'battle_type', 'created_at'),
    Index('idx_battle_participants_lookup', 'battle_id', 'user_id', 'is_ready'),
    
    # Index pour les classements
    Index('idx_users_leaderboard', 'level', 'experience', 'status', 'is_deleted'),
    Index('idx_characters_power_ranking', 'combat_power', 'win_rate', 'level'),
    
    # Index pour les recherches
    Index('idx_users_search', 'username', 'display_name', 'status'),
    Index('idx_characters_type_rarity', 'character_type', 'rarity', 'is_active'),
    
    # Index partiels pour les performances
    Index('idx_active_users', 'id', postgresql_where=text("status = 'active' AND is_deleted = false")),
    Index('idx_active_characters', 'id', postgresql_where=text("is_active = true AND is_deleted = false")),
]

# Cache de requêtes avec Redis
class QueryCache:
    """Cache de requêtes avec Redis"""
    
    def __init__(self, redis_client):
        self.redis = redis_client
        self.default_ttl = 300  # 5 minutes
    
    async def get_cached_result(self, cache_key: str):
        """Récupérer un résultat en cache"""
        cached = await self.redis.get(cache_key)
        if cached:
            import json
            return json.loads(cached)
        return None
    
    async def cache_result(self, cache_key: str, result: Any, ttl: int = None):
        """Mettre en cache un résultat"""
        import json
        ttl = ttl or self.default_ttl
        await self.redis.setex(cache_key, ttl, json.dumps(result, default=str))
    
    async def invalidate_pattern(self, pattern: str):
        """Invalider les clés correspondant à un pattern"""
        keys = await self.redis.keys(pattern)
        if keys:
            await self.redis.delete(*keys)
    
    def cache_key(self, prefix: str, *args) -> str:
        """Générer une clé de cache"""
        import hashlib
        key_data = f"{prefix}:{':'.join(map(str, args))}"
        return hashlib.md5(key_data.encode()).hexdigest()
```

## Ressources et Références

### Documentation Officielle
1. [SQLAlchemy 2.0 Documentation](https://docs.sqlalchemy.org/en/20/) - Documentation complète de l'ORM
2. [Alembic Documentation](https://alembic.sqlalchemy.org/) - Guide des migrations de base de données
3. [PostgreSQL Documentation](https://www.postgresql.org/docs/) - Documentation de la base de données

### Guides et Tutoriels
- Patterns architecturaux avec SQLAlchemy
- Optimisation des performances PostgreSQL
- Migrations de base de données en production
- Patterns Repository et Unit of Work

### Bonnes Pratiques
- **Modélisation** : Relations bien définies avec contraintes d'intégrité
- **Performance** : Index optimisés, requêtes efficaces, cache intelligent
- **Migrations** : Versioning rigoureux, tests de migration, rollback sûr
- **Architecture** : Séparation des couches, patterns éprouvés, testabilité

Cette documentation SQLAlchemy complète fournit tous les éléments nécessaires pour implémenter et maintenir une couche de données robuste et performante pour Brawl Anything, de la modélisation de base aux optimisations avancées pour la production.

