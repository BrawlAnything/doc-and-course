# Design d'API et Bonnes Pratiques pour Brawl Anything

**Auteur:** Manus AI  
**Date:** 8 janvier 2025  
**Niveau:** Intermédiaire  
**Durée estimée:** 35 minutes (version courte) / 5-6 heures (version complète)  
**Prérequis:** FastAPI, concepts REST, HTTP, JSON, documentation API

## Table des matières

1. [Introduction](#introduction)
2. [Version Courte - API Design Rapide](#version-courte---api-design-rapide)
3. [Cours Complet](#cours-complet)
   - [3.1 Principes REST et Conventions](#31-principes-rest-et-conventions)
   - [3.2 Versioning et Rétrocompatibilité](#32-versioning-et-rétrocompatibilité)
   - [3.3 Gestion d'Erreurs Standardisée](#33-gestion-derreurs-standardisée)
   - [3.4 Rate Limiting et Throttling](#34-rate-limiting-et-throttling)
   - [3.5 Documentation et Contrats API](#35-documentation-et-contrats-api)
   - [3.6 Monitoring et Métriques API](#36-monitoring-et-métriques-api)
4. [Ressources et Références](#ressources-et-références)

## Introduction

Le design d'API de Brawl Anything suit les principes REST modernes avec des conventions cohérentes, une gestion d'erreurs standardisée, et une documentation interactive complète. Cette approche garantit une expérience développeur optimale, facilite l'intégration avec les clients mobiles et web, et maintient la compatibilité lors des évolutions. L'API est conçue pour être intuitive, performante, et évolutive pour supporter la croissance du jeu.

### Objectifs d'apprentissage

À la fin de ce chapitre, vous serez capable de :
- Concevoir des APIs REST cohérentes et intuitives
- Implémenter un système de versioning robuste
- Créer une gestion d'erreurs standardisée et informative
- Mettre en place du rate limiting adaptatif
- Générer une documentation API interactive et complète
- Monitorer les performances et l'utilisation de l'API

### Contexte dans Brawl Anything

L'API de Brawl Anything doit supporter plusieurs types de clients : applications mobiles iOS/Android, interface web d'administration, intégrations tierces, et outils de développement. Elle gère des opérations critiques comme l'authentification, la gestion des personnages, les combats temps réel, et les statistiques. La conception doit optimiser les performances mobiles tout en maintenant la flexibilité pour les évolutions futures.

## Version Courte - API Design Rapide

### Résumé Exécutif

L'API Brawl Anything utilise REST avec des URLs cohérentes, des codes de statut HTTP appropriés, un versioning par header, une gestion d'erreurs standardisée avec codes d'erreur métier, et une documentation OpenAPI automatique. Le rate limiting est adaptatif selon le type d'utilisateur.

### Design Rapide

1. **Structure d'URL cohérente**
   ```
   GET    /api/v1/users                    # Liste des utilisateurs
   GET    /api/v1/users/{id}               # Utilisateur spécifique
   POST   /api/v1/users                    # Créer un utilisateur
   PUT    /api/v1/users/{id}               # Mettre à jour un utilisateur
   DELETE /api/v1/users/{id}               # Supprimer un utilisateur
   
   GET    /api/v1/users/{id}/characters    # Personnages d'un utilisateur
   POST   /api/v1/characters               # Créer un personnage
   GET    /api/v1/characters/{id}/battles  # Combats d'un personnage
   ```

2. **Réponses standardisées**
   ```python
   # app/api/responses.py
   from typing import Any, Optional, List, Dict
   from pydantic import BaseModel
   from fastapi import status
   
   class APIResponse(BaseModel):
       success: bool
       data: Optional[Any] = None
       message: Optional[str] = None
       errors: Optional[List[str]] = None
       meta: Optional[Dict[str, Any]] = None
   
   class PaginatedResponse(APIResponse):
       data: List[Any]
       meta: Dict[str, Any]  # page, size, total, has_next, has_prev
   
   def success_response(data: Any = None, message: str = None, meta: Dict = None):
       return APIResponse(success=True, data=data, message=message, meta=meta)
   
   def error_response(message: str, errors: List[str] = None, status_code: int = 400):
       return APIResponse(success=False, message=message, errors=errors)
   ```

3. **Gestion d'erreurs simple**
   ```python
   # app/api/exceptions.py
   from fastapi import HTTPException, status
   
   class APIException(HTTPException):
       def __init__(self, status_code: int, message: str, error_code: str = None):
           self.error_code = error_code
           super().__init__(status_code=status_code, detail=message)
   
   class ValidationError(APIException):
       def __init__(self, message: str, field: str = None):
           super().__init__(status.HTTP_400_BAD_REQUEST, message, "VALIDATION_ERROR")
           self.field = field
   
   class NotFoundError(APIException):
       def __init__(self, resource: str, resource_id: str = None):
           message = f"{resource} not found"
           if resource_id:
               message += f" with id {resource_id}"
           super().__init__(status.HTTP_404_NOT_FOUND, message, "NOT_FOUND")
   ```

4. **Endpoints avec bonnes pratiques**
   ```python
   # app/api/users.py
   from fastapi import APIRouter, Depends, Query, Path
   from typing import Optional
   
   router = APIRouter(prefix="/api/v1/users", tags=["users"])
   
   @router.get("", response_model=PaginatedResponse)
   async def list_users(
       page: int = Query(1, ge=1, description="Page number"),
       size: int = Query(20, ge=1, le=100, description="Page size"),
       search: Optional[str] = Query(None, description="Search term"),
       role: Optional[str] = Query(None, description="Filter by role")
   ):
       # Logique de récupération avec pagination
       users = await user_service.get_users(page, size, search, role)
       return success_response(
           data=users.items,
           meta={
               "page": page,
               "size": size,
               "total": users.total,
               "has_next": users.has_next,
               "has_prev": users.has_prev
           }
       )
   
   @router.get("/{user_id}", response_model=APIResponse)
   async def get_user(
       user_id: str = Path(..., description="User ID")
   ):
       user = await user_service.get_user_by_id(user_id)
       if not user:
           raise NotFoundError("User", user_id)
       return success_response(data=user)
   ```

5. **Rate limiting basique**
   ```python
   # app/middleware/rate_limit.py
   from fastapi import Request, HTTPException, status
   from collections import defaultdict, deque
   from datetime import datetime, timedelta
   
   class RateLimiter:
       def __init__(self):
           self.requests = defaultdict(lambda: deque())
       
       def is_allowed(self, key: str, limit: int, window: int) -> bool:
           now = datetime.utcnow()
           cutoff = now - timedelta(seconds=window)
           
           # Nettoyer les anciennes requêtes
           requests = self.requests[key]
           while requests and requests[0] < cutoff:
               requests.popleft()
           
           # Vérifier la limite
           if len(requests) >= limit:
               return False
           
           # Ajouter la requête actuelle
           requests.append(now)
           return True
   
   rate_limiter = RateLimiter()
   
   def rate_limit(limit: int = 100, window: int = 60):
       def decorator(func):
           async def wrapper(request: Request, *args, **kwargs):
               client_ip = request.client.host
               if not rate_limiter.is_allowed(client_ip, limit, window):
                   raise HTTPException(
                       status_code=status.HTTP_429_TOO_MANY_REQUESTS,
                       detail="Rate limit exceeded"
                   )
               return await func(request, *args, **kwargs)
           return wrapper
       return decorator
   ```

### Navigation vers Version Complète

Pour une implémentation complète :
- [Principes REST](#31-principes-rest-et-conventions) pour la conception avancée
- [Versioning](#32-versioning-et-rétrocompatibilité) pour l'évolution de l'API
- [Gestion d'erreurs](#33-gestion-derreurs-standardisée) pour le debugging
- [Rate limiting](#34-rate-limiting-et-throttling) pour la protection
- [Documentation](#35-documentation-et-contrats-api) pour l'adoption
- [Monitoring](#36-monitoring-et-métriques-api) pour l'optimisation


## Cours Complet

### 3.1 Principes REST et Conventions

L'API de Brawl Anything suit les principes REST avec des conventions cohérentes qui facilitent l'utilisation et la maintenance. Cette section couvre la conception d'URLs, l'utilisation des méthodes HTTP, et les patterns d'API modernes.

#### Architecture REST pour Brawl Anything

```python
# app/api/design_patterns.py
from typing import Dict, List, Optional, Any
from enum import Enum
from dataclasses import dataclass
from fastapi import Query, Path, Body
from pydantic import BaseModel, Field

class HTTPMethod(Enum):
    """Méthodes HTTP et leur usage"""
    GET = "GET"        # Récupération de données (idempotent, safe)
    POST = "POST"      # Création de ressources
    PUT = "PUT"        # Mise à jour complète (idempotent)
    PATCH = "PATCH"    # Mise à jour partielle
    DELETE = "DELETE"  # Suppression (idempotent)
    HEAD = "HEAD"      # Métadonnées seulement
    OPTIONS = "OPTIONS" # Méthodes supportées

@dataclass
class APIEndpoint:
    """Définition d'un endpoint API"""
    path: str
    method: HTTPMethod
    description: str
    resource_type: str
    operation: str
    requires_auth: bool = True
    rate_limit: Optional[int] = None

class APIDesignPatterns:
    """Patterns de design API pour Brawl Anything"""
    
    def __init__(self):
        self.base_url = "/api/v1"
        self.endpoints = self._define_endpoints()
    
    def _define_endpoints(self) -> List[APIEndpoint]:
        """Définir tous les endpoints de l'API"""
        return [
            # Gestion des utilisateurs
            APIEndpoint(
                path="/users",
                method=HTTPMethod.GET,
                description="Liste paginée des utilisateurs",
                resource_type="user",
                operation="list",
                requires_auth=True,
                rate_limit=100
            ),
            APIEndpoint(
                path="/users/{user_id}",
                method=HTTPMethod.GET,
                description="Détails d'un utilisateur",
                resource_type="user",
                operation="read"
            ),
            APIEndpoint(
                path="/users",
                method=HTTPMethod.POST,
                description="Créer un nouvel utilisateur",
                resource_type="user",
                operation="create",
                requires_auth=False,  # Inscription publique
                rate_limit=5  # Limite stricte pour éviter le spam
            ),
            APIEndpoint(
                path="/users/{user_id}",
                method=HTTPMethod.PUT,
                description="Mettre à jour un utilisateur (complet)",
                resource_type="user",
                operation="update"
            ),
            APIEndpoint(
                path="/users/{user_id}",
                method=HTTPMethod.PATCH,
                description="Mettre à jour un utilisateur (partiel)",
                resource_type="user",
                operation="partial_update"
            ),
            APIEndpoint(
                path="/users/{user_id}",
                method=HTTPMethod.DELETE,
                description="Supprimer un utilisateur",
                resource_type="user",
                operation="delete"
            ),
            
            # Relations utilisateur-personnages
            APIEndpoint(
                path="/users/{user_id}/characters",
                method=HTTPMethod.GET,
                description="Personnages d'un utilisateur",
                resource_type="character",
                operation="list_by_user"
            ),
            APIEndpoint(
                path="/users/{user_id}/characters",
                method=HTTPMethod.POST,
                description="Créer un personnage pour un utilisateur",
                resource_type="character",
                operation="create_for_user"
            ),
            
            # Gestion des personnages
            APIEndpoint(
                path="/characters",
                method=HTTPMethod.GET,
                description="Liste des personnages avec filtres",
                resource_type="character",
                operation="list"
            ),
            APIEndpoint(
                path="/characters/{character_id}",
                method=HTTPMethod.GET,
                description="Détails d'un personnage",
                resource_type="character",
                operation="read"
            ),
            APIEndpoint(
                path="/characters/{character_id}/abilities",
                method=HTTPMethod.GET,
                description="Capacités d'un personnage",
                resource_type="ability",
                operation="list_by_character"
            ),
            
            # Système de combat
            APIEndpoint(
                path="/battles",
                method=HTTPMethod.GET,
                description="Liste des combats",
                resource_type="battle",
                operation="list"
            ),
            APIEndpoint(
                path="/battles",
                method=HTTPMethod.POST,
                description="Créer un nouveau combat",
                resource_type="battle",
                operation="create"
            ),
            APIEndpoint(
                path="/battles/{battle_id}/join",
                method=HTTPMethod.POST,
                description="Rejoindre un combat",
                resource_type="battle",
                operation="join"
            ),
            APIEndpoint(
                path="/battles/{battle_id}/leave",
                method=HTTPMethod.POST,
                description="Quitter un combat",
                resource_type="battle",
                operation="leave"
            ),
            APIEndpoint(
                path="/battles/{battle_id}/start",
                method=HTTPMethod.POST,
                description="Démarrer un combat",
                resource_type="battle",
                operation="start"
            ),
            
            # Actions de combat temps réel
            APIEndpoint(
                path="/battles/{battle_id}/actions",
                method=HTTPMethod.POST,
                description="Exécuter une action de combat",
                resource_type="battle_action",
                operation="execute",
                rate_limit=10  # Limite pour éviter le spam d'actions
            ),
            
            # Statistiques et classements
            APIEndpoint(
                path="/leaderboards/users",
                method=HTTPMethod.GET,
                description="Classement des utilisateurs",
                resource_type="leaderboard",
                operation="users"
            ),
            APIEndpoint(
                path="/leaderboards/characters",
                method=HTTPMethod.GET,
                description="Classement des personnages",
                resource_type="leaderboard",
                operation="characters"
            ),
            
            # Recherche
            APIEndpoint(
                path="/search/users",
                method=HTTPMethod.GET,
                description="Rechercher des utilisateurs",
                resource_type="user",
                operation="search"
            ),
            APIEndpoint(
                path="/search/characters",
                method=HTTPMethod.GET,
                description="Rechercher des personnages",
                resource_type="character",
                operation="search"
            ),
        ]
    
    def get_endpoint_by_path_and_method(self, path: str, method: str) -> Optional[APIEndpoint]:
        """Récupérer un endpoint par chemin et méthode"""
        for endpoint in self.endpoints:
            if endpoint.path == path and endpoint.method.value == method:
                return endpoint
        return None
    
    def get_endpoints_by_resource(self, resource_type: str) -> List[APIEndpoint]:
        """Récupérer tous les endpoints d'un type de ressource"""
        return [ep for ep in self.endpoints if ep.resource_type == resource_type]

# Conventions de nommage
class NamingConventions:
    """Conventions de nommage pour l'API"""
    
    @staticmethod
    def resource_name(singular: str) -> str:
        """Nom de ressource (pluriel pour les collections)"""
        # Règles de pluralisation simples
        if singular.endswith('y'):
            return singular[:-1] + 'ies'
        elif singular.endswith(('s', 'sh', 'ch', 'x', 'z')):
            return singular + 'es'
        else:
            return singular + 's'
    
    @staticmethod
    def field_name(name: str) -> str:
        """Nom de champ (snake_case)"""
        import re
        # Convertir CamelCase en snake_case
        s1 = re.sub('(.)([A-Z][a-z]+)', r'\1_\2', name)
        return re.sub('([a-z0-9])([A-Z])', r'\1_\2', s1).lower()
    
    @staticmethod
    def endpoint_name(resource: str, operation: str) -> str:
        """Nom d'endpoint pour la documentation"""
        operations_map = {
            'list': f'List {resource}',
            'create': f'Create {resource}',
            'read': f'Get {resource}',
            'update': f'Update {resource}',
            'delete': f'Delete {resource}',
            'search': f'Search {resource}'
        }
        return operations_map.get(operation, f'{operation.title()} {resource}')

# Modèles de requête et réponse standardisés
class BaseRequest(BaseModel):
    """Modèle de base pour les requêtes"""
    
    class Config:
        # Permettre les champs supplémentaires mais les ignorer
        extra = "ignore"
        # Utiliser les alias pour la sérialisation
        allow_population_by_field_name = True

class BaseResponse(BaseModel):
    """Modèle de base pour les réponses"""
    success: bool = Field(description="Indique si la requête a réussi")
    timestamp: str = Field(description="Timestamp de la réponse")
    request_id: Optional[str] = Field(description="ID unique de la requête")
    
    class Config:
        schema_extra = {
            "example": {
                "success": True,
                "timestamp": "2025-01-08T10:30:00Z",
                "request_id": "req_123456789"
            }
        }

class DataResponse(BaseResponse):
    """Réponse avec données"""
    data: Any = Field(description="Données de la réponse")
    
    class Config:
        schema_extra = {
            "example": {
                "success": True,
                "timestamp": "2025-01-08T10:30:00Z",
                "request_id": "req_123456789",
                "data": {"id": "123", "name": "Example"}
            }
        }

class ListResponse(BaseResponse):
    """Réponse pour les listes paginées"""
    data: List[Any] = Field(description="Liste des éléments")
    pagination: Dict[str, Any] = Field(description="Informations de pagination")
    
    class Config:
        schema_extra = {
            "example": {
                "success": True,
                "timestamp": "2025-01-08T10:30:00Z",
                "request_id": "req_123456789",
                "data": [{"id": "1", "name": "Item 1"}],
                "pagination": {
                    "page": 1,
                    "size": 20,
                    "total": 100,
                    "pages": 5,
                    "has_next": True,
                    "has_prev": False
                }
            }
        }

class ErrorResponse(BaseResponse):
    """Réponse d'erreur standardisée"""
    success: bool = Field(default=False, description="Toujours false pour les erreurs")
    error: Dict[str, Any] = Field(description="Détails de l'erreur")
    
    class Config:
        schema_extra = {
            "example": {
                "success": False,
                "timestamp": "2025-01-08T10:30:00Z",
                "request_id": "req_123456789",
                "error": {
                    "code": "VALIDATION_ERROR",
                    "message": "Invalid input data",
                    "details": {
                        "field": "email",
                        "reason": "Invalid email format"
                    }
                }
            }
        }

# Paramètres de requête standardisés
class PaginationParams(BaseModel):
    """Paramètres de pagination standardisés"""
    page: int = Field(1, ge=1, description="Numéro de page (commence à 1)")
    size: int = Field(20, ge=1, le=100, description="Nombre d'éléments par page")
    
    @property
    def offset(self) -> int:
        """Calculer l'offset pour la base de données"""
        return (self.page - 1) * self.size

class SortingParams(BaseModel):
    """Paramètres de tri standardisés"""
    sort_by: Optional[str] = Field(None, description="Champ de tri")
    sort_order: str = Field("asc", regex="^(asc|desc)$", description="Ordre de tri")

class FilterParams(BaseModel):
    """Paramètres de filtrage de base"""
    search: Optional[str] = Field(None, description="Terme de recherche")
    created_after: Optional[str] = Field(None, description="Filtrer par date de création (ISO 8601)")
    created_before: Optional[str] = Field(None, description="Filtrer par date de création (ISO 8601)")

# Décorateurs pour les endpoints
def api_endpoint(
    summary: str,
    description: str = None,
    response_model: type = None,
    status_code: int = 200,
    tags: List[str] = None
):
    """Décorateur pour standardiser les endpoints"""
    def decorator(func):
        # Ajouter les métadonnées FastAPI
        func.__annotations__['summary'] = summary
        func.__annotations__['description'] = description or summary
        func.__annotations__['response_model'] = response_model
        func.__annotations__['status_code'] = status_code
        func.__annotations__['tags'] = tags or []
        
        return func
    return decorator

# Utilitaires pour la construction d'URLs
class URLBuilder:
    """Constructeur d'URLs pour l'API"""
    
    def __init__(self, base_url: str = "/api/v1"):
        self.base_url = base_url.rstrip('/')
    
    def build_resource_url(self, resource: str, resource_id: str = None) -> str:
        """Construire une URL de ressource"""
        url = f"{self.base_url}/{resource}"
        if resource_id:
            url += f"/{resource_id}"
        return url
    
    def build_nested_url(self, parent_resource: str, parent_id: str, 
                        child_resource: str, child_id: str = None) -> str:
        """Construire une URL de ressource imbriquée"""
        url = f"{self.base_url}/{parent_resource}/{parent_id}/{child_resource}"
        if child_id:
            url += f"/{child_id}"
        return url
    
    def build_action_url(self, resource: str, resource_id: str, action: str) -> str:
        """Construire une URL d'action"""
        return f"{self.base_url}/{resource}/{resource_id}/{action}"
    
    def build_search_url(self, resource: str) -> str:
        """Construire une URL de recherche"""
        return f"{self.base_url}/search/{resource}"

# Validation des paramètres d'URL
class URLValidation:
    """Validation des paramètres d'URL"""
    
    @staticmethod
    def validate_uuid(value: str) -> bool:
        """Valider un UUID"""
        import uuid
        try:
            uuid.UUID(value)
            return True
        except ValueError:
            return False
    
    @staticmethod
    def validate_slug(value: str) -> bool:
        """Valider un slug (lettres, chiffres, tirets)"""
        import re
        return bool(re.match(r'^[a-z0-9-]+$', value))
    
    @staticmethod
    def validate_resource_id(value: str, id_type: str = "uuid") -> bool:
        """Valider un ID de ressource"""
        if id_type == "uuid":
            return URLValidation.validate_uuid(value)
        elif id_type == "slug":
            return URLValidation.validate_slug(value)
        elif id_type == "int":
            return value.isdigit()
        else:
            return True  # Pas de validation spécifique

# Instances globales
api_design = APIDesignPatterns()
naming = NamingConventions()
url_builder = URLBuilder()
url_validation = URLValidation()
```

#### Implémentation des Endpoints REST

```python
# app/api/v1/users.py
from fastapi import APIRouter, Depends, Query, Path, Body, HTTPException, status
from typing import Optional, List
from datetime import datetime

from app.api.design_patterns import (
    DataResponse, ListResponse, ErrorResponse,
    PaginationParams, SortingParams, FilterParams,
    api_endpoint, url_builder
)
from app.models.user import User, UserRole, UserStatus
from app.schemas.user import UserCreate, UserUpdate, UserResponse
from app.services.user_service import UserService
from app.auth.dependencies import get_current_user, require_permission
from app.auth.permissions import Permission

router = APIRouter(prefix="/api/v1/users", tags=["Users"])

@router.get(
    "",
    response_model=ListResponse,
    summary="List users",
    description="Retrieve a paginated list of users with optional filtering and sorting"
)
@api_endpoint(
    summary="List users",
    description="Get paginated list of users with search and filtering capabilities",
    response_model=ListResponse,
    tags=["Users"]
)
async def list_users(
    # Pagination
    pagination: PaginationParams = Depends(),
    # Tri
    sorting: SortingParams = Depends(),
    # Filtres
    search: Optional[str] = Query(None, description="Search in username, email, or display name"),
    role: Optional[UserRole] = Query(None, description="Filter by user role"),
    status: Optional[UserStatus] = Query(None, description="Filter by user status"),
    created_after: Optional[datetime] = Query(None, description="Filter users created after this date"),
    created_before: Optional[datetime] = Query(None, description="Filter users created before this date"),
    # Authentification
    current_user: User = Depends(get_current_user),
    # Service
    user_service: UserService = Depends()
):
    """
    Récupérer une liste paginée d'utilisateurs avec filtres optionnels.
    
    **Filtres disponibles:**
    - `search`: Recherche dans username, email, display_name
    - `role`: Filtrer par rôle utilisateur
    - `status`: Filtrer par statut de compte
    - `created_after/before`: Filtrer par date de création
    
    **Tri disponible:**
    - `sort_by`: username, email, created_at, level, experience
    - `sort_order`: asc, desc
    
    **Permissions requises:** USER_READ
    """
    # Vérifier les permissions
    if not current_user.has_permission(Permission.USER_READ):
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Permission USER_READ required"
        )
    
    # Construire les filtres
    filters = {}
    if search:
        filters['search'] = search
    if role:
        filters['role'] = role
    if status:
        filters['status'] = status
    if created_after:
        filters['created_after'] = created_after
    if created_before:
        filters['created_before'] = created_before
    
    # Récupérer les utilisateurs
    result = await user_service.get_users_paginated(
        page=pagination.page,
        size=pagination.size,
        sort_by=sorting.sort_by,
        sort_order=sorting.sort_order,
        filters=filters
    )
    
    return ListResponse(
        success=True,
        timestamp=datetime.utcnow().isoformat(),
        data=[UserResponse.from_orm(user) for user in result.items],
        pagination={
            "page": pagination.page,
            "size": pagination.size,
            "total": result.total,
            "pages": result.pages,
            "has_next": result.has_next,
            "has_prev": result.has_prev
        }
    )

@router.get(
    "/{user_id}",
    response_model=DataResponse,
    summary="Get user by ID",
    description="Retrieve detailed information about a specific user"
)
async def get_user(
    user_id: str = Path(..., description="User ID (UUID format)"),
    include_stats: bool = Query(False, description="Include user statistics"),
    include_characters: bool = Query(False, description="Include user characters"),
    current_user: User = Depends(get_current_user),
    user_service: UserService = Depends()
):
    """
    Récupérer les détails d'un utilisateur spécifique.
    
    **Options d'inclusion:**
    - `include_stats`: Inclure les statistiques de jeu
    - `include_characters`: Inclure la liste des personnages
    
    **Permissions requises:** USER_READ (ou propriétaire du compte)
    """
    # Validation de l'ID
    if not url_validation.validate_uuid(user_id):
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="Invalid user ID format"
        )
    
    # Vérifier les permissions
    if not (current_user.has_permission(Permission.USER_READ) or 
            str(current_user.id) == user_id):
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Permission denied"
        )
    
    # Récupérer l'utilisateur
    user = await user_service.get_user_by_id(
        user_id,
        include_stats=include_stats,
        include_characters=include_characters
    )
    
    if not user:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"User not found with id {user_id}"
        )
    
    return DataResponse(
        success=True,
        timestamp=datetime.utcnow().isoformat(),
        data=UserResponse.from_orm(user)
    )

@router.post(
    "",
    response_model=DataResponse,
    status_code=status.HTTP_201_CREATED,
    summary="Create new user",
    description="Create a new user account"
)
async def create_user(
    user_data: UserCreate = Body(..., description="User creation data"),
    user_service: UserService = Depends()
):
    """
    Créer un nouveau compte utilisateur.
    
    **Données requises:**
    - `username`: Nom d'utilisateur unique (3-20 caractères)
    - `email`: Adresse email valide et unique
    - `password`: Mot de passe (8+ caractères)
    - `display_name`: Nom d'affichage optionnel
    
    **Validation automatique:**
    - Unicité du username et email
    - Force du mot de passe
    - Format de l'email
    """
    try:
        # Créer l'utilisateur
        user = await user_service.create_user(user_data)
        
        return DataResponse(
            success=True,
            timestamp=datetime.utcnow().isoformat(),
            data=UserResponse.from_orm(user)
        )
        
    except ValueError as e:
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail=str(e)
        )
    except Exception as e:
        raise HTTPException(
            status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
            detail="Failed to create user"
        )

@router.put(
    "/{user_id}",
    response_model=DataResponse,
    summary="Update user (complete)",
    description="Completely update a user's information"
)
async def update_user(
    user_id: str = Path(..., description="User ID"),
    user_data: UserUpdate = Body(..., description="Complete user data"),
    current_user: User = Depends(get_current_user),
    user_service: UserService = Depends()
):
    """
    Mise à jour complète d'un utilisateur (PUT).
    
    **Comportement PUT:**
    - Remplace toutes les données modifiables
    - Les champs non fournis sont réinitialisés aux valeurs par défaut
    - Opération idempotente
    
    **Permissions requises:** USER_WRITE (ou propriétaire du compte)
    """
    # Validation et permissions
    if not url_validation.validate_uuid(user_id):
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="Invalid user ID format"
        )
    
    if not (current_user.has_permission(Permission.USER_WRITE) or 
            str(current_user.id) == user_id):
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Permission denied"
        )
    
    try:
        user = await user_service.update_user_complete(user_id, user_data)
        if not user:
            raise HTTPException(
                status_code=status.HTTP_404_NOT_FOUND,
                detail=f"User not found with id {user_id}"
            )
        
        return DataResponse(
            success=True,
            timestamp=datetime.utcnow().isoformat(),
            data=UserResponse.from_orm(user)
        )
        
    except ValueError as e:
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail=str(e)
        )

@router.patch(
    "/{user_id}",
    response_model=DataResponse,
    summary="Update user (partial)",
    description="Partially update a user's information"
)
async def patch_user(
    user_id: str = Path(..., description="User ID"),
    user_data: dict = Body(..., description="Partial user data"),
    current_user: User = Depends(get_current_user),
    user_service: UserService = Depends()
):
    """
    Mise à jour partielle d'un utilisateur (PATCH).
    
    **Comportement PATCH:**
    - Met à jour seulement les champs fournis
    - Les autres champs restent inchangés
    - Plus flexible que PUT
    
    **Champs modifiables:**
    - `display_name`: Nom d'affichage
    - `preferences`: Préférences utilisateur
    - `status`: Statut du compte (admin seulement)
    """
    # Validation et permissions similaires à PUT
    if not url_validation.validate_uuid(user_id):
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="Invalid user ID format"
        )
    
    if not (current_user.has_permission(Permission.USER_WRITE) or 
            str(current_user.id) == user_id):
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Permission denied"
        )
    
    try:
        user = await user_service.update_user_partial(user_id, user_data)
        if not user:
            raise HTTPException(
                status_code=status.HTTP_404_NOT_FOUND,
                detail=f"User not found with id {user_id}"
            )
        
        return DataResponse(
            success=True,
            timestamp=datetime.utcnow().isoformat(),
            data=UserResponse.from_orm(user)
        )
        
    except ValueError as e:
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail=str(e)
        )

@router.delete(
    "/{user_id}",
    response_model=DataResponse,
    summary="Delete user",
    description="Delete a user account (soft delete)"
)
async def delete_user(
    user_id: str = Path(..., description="User ID"),
    force: bool = Query(False, description="Force hard delete (admin only)"),
    current_user: User = Depends(get_current_user),
    user_service: UserService = Depends()
):
    """
    Supprimer un compte utilisateur.
    
    **Types de suppression:**
    - Par défaut: Suppression logique (soft delete)
    - `force=true`: Suppression physique (admin seulement)
    
    **Permissions requises:** USER_DELETE (ou propriétaire du compte)
    """
    # Validation et permissions
    if not url_validation.validate_uuid(user_id):
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="Invalid user ID format"
        )
    
    # Vérifier les permissions pour la suppression forcée
    if force and not current_user.has_permission(Permission.USER_ADMIN):
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Admin permission required for hard delete"
        )
    
    if not (current_user.has_permission(Permission.USER_DELETE) or 
            str(current_user.id) == user_id):
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Permission denied"
        )
    
    try:
        success = await user_service.delete_user(user_id, hard_delete=force)
        if not success:
            raise HTTPException(
                status_code=status.HTTP_404_NOT_FOUND,
                detail=f"User not found with id {user_id}"
            )
        
        return DataResponse(
            success=True,
            timestamp=datetime.utcnow().isoformat(),
            data={"deleted": True, "user_id": user_id, "hard_delete": force}
        )
        
    except Exception as e:
        raise HTTPException(
            status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
            detail="Failed to delete user"
        )

# Endpoints de relations
@router.get(
    "/{user_id}/characters",
    response_model=ListResponse,
    summary="Get user characters",
    description="Retrieve all characters belonging to a user"
)
async def get_user_characters(
    user_id: str = Path(..., description="User ID"),
    include_stats: bool = Query(False, description="Include character statistics"),
    status_filter: Optional[str] = Query(None, description="Filter by character status"),
    current_user: User = Depends(get_current_user),
    user_service: UserService = Depends()
):
    """
    Récupérer tous les personnages d'un utilisateur.
    
    **Filtres disponibles:**
    - `status_filter`: active, inactive, training, injured, retired
    - `include_stats`: Inclure les statistiques de combat
    
    **URL construite:** `/api/v1/users/{user_id}/characters`
    """
    # Validation et logique similaire aux autres endpoints
    if not url_validation.validate_uuid(user_id):
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="Invalid user ID format"
        )
    
    # Vérifier que l'utilisateur existe et les permissions
    user = await user_service.get_user_by_id(user_id)
    if not user:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"User not found with id {user_id}"
        )
    
    if not (current_user.has_permission(Permission.CHARACTER_READ) or 
            str(current_user.id) == user_id):
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Permission denied"
        )
    
    # Récupérer les personnages
    characters = await user_service.get_user_characters(
        user_id,
        include_stats=include_stats,
        status_filter=status_filter
    )
    
    return ListResponse(
        success=True,
        timestamp=datetime.utcnow().isoformat(),
        data=characters,
        pagination={
            "page": 1,
            "size": len(characters),
            "total": len(characters),
            "pages": 1,
            "has_next": False,
            "has_prev": False
        }
    )
```

Cette implémentation REST pour Brawl Anything démontre les bonnes pratiques modernes : URLs cohérentes, utilisation appropriée des méthodes HTTP, gestion des erreurs standardisée, validation des entrées, et documentation complète. Les endpoints supportent la pagination, le tri, les filtres, et les relations entre ressources de manière intuitive.


### 3.2 Versioning et Rétrocompatibilité

Le système de versioning de Brawl Anything garantit l'évolution de l'API sans casser les intégrations existantes. Cette approche utilise le versioning par header avec support de multiples versions simultanées.

#### Stratégie de Versioning

```python
# app/api/versioning.py
from typing import Dict, List, Optional, Any
from enum import Enum
from dataclasses import dataclass
from fastapi import Request, HTTPException, status
from packaging import version
import re

class VersioningStrategy(Enum):
    """Stratégies de versioning supportées"""
    HEADER = "header"           # X-API-Version: 1.0
    URL_PATH = "url_path"       # /api/v1/users
    QUERY_PARAM = "query"       # ?version=1.0
    ACCEPT_HEADER = "accept"    # Accept: application/vnd.api+json;version=1.0

@dataclass
class APIVersion:
    """Définition d'une version d'API"""
    major: int
    minor: int
    patch: int = 0
    status: str = "stable"  # stable, deprecated, beta, alpha
    release_date: str = None
    deprecation_date: str = None
    sunset_date: str = None
    
    @property
    def version_string(self) -> str:
        """Version sous forme de string"""
        return f"{self.major}.{self.minor}.{self.patch}"
    
    @property
    def is_deprecated(self) -> bool:
        """Vérifier si la version est dépréciée"""
        return self.status == "deprecated"
    
    @property
    def is_supported(self) -> bool:
        """Vérifier si la version est supportée"""
        return self.status in ["stable", "deprecated", "beta"]

class VersionManager:
    """Gestionnaire de versions d'API"""
    
    def __init__(self):
        self.versions = self._initialize_versions()
        self.default_version = self.versions["1.0"]
        self.current_version = self.versions["1.2"]
        self.strategy = VersioningStrategy.HEADER
    
    def _initialize_versions(self) -> Dict[str, APIVersion]:
        """Initialiser les versions supportées"""
        return {
            "1.0": APIVersion(
                major=1, minor=0, patch=0,
                status="deprecated",
                release_date="2024-01-01",
                deprecation_date="2024-12-01",
                sunset_date="2025-06-01"
            ),
            "1.1": APIVersion(
                major=1, minor=1, patch=0,
                status="stable",
                release_date="2024-06-01"
            ),
            "1.2": APIVersion(
                major=1, minor=2, patch=0,
                status="stable",
                release_date="2024-12-01"
            ),
            "2.0": APIVersion(
                major=2, minor=0, patch=0,
                status="beta",
                release_date="2025-01-01"
            )
        }
    
    def parse_version_from_request(self, request: Request) -> APIVersion:
        """Extraire la version depuis la requête"""
        version_string = None
        
        if self.strategy == VersioningStrategy.HEADER:
            version_string = request.headers.get("X-API-Version")
        elif self.strategy == VersioningStrategy.URL_PATH:
            # Extraire depuis l'URL /api/v1.2/...
            path_match = re.search(r'/api/v(\d+\.\d+)/', request.url.path)
            if path_match:
                version_string = path_match.group(1)
        elif self.strategy == VersioningStrategy.QUERY_PARAM:
            version_string = request.query_params.get("version")
        elif self.strategy == VersioningStrategy.ACCEPT_HEADER:
            accept_header = request.headers.get("Accept", "")
            version_match = re.search(r'version=(\d+\.\d+)', accept_header)
            if version_match:
                version_string = version_match.group(1)
        
        # Utiliser la version par défaut si non spécifiée
        if not version_string:
            return self.default_version
        
        # Valider et retourner la version
        return self.get_version(version_string)
    
    def get_version(self, version_string: str) -> APIVersion:
        """Obtenir une version par son string"""
        # Normaliser la version (1.0.0 -> 1.0)
        normalized = self._normalize_version_string(version_string)
        
        if normalized not in self.versions:
            raise HTTPException(
                status_code=status.HTTP_400_BAD_REQUEST,
                detail=f"Unsupported API version: {version_string}"
            )
        
        api_version = self.versions[normalized]
        
        # Vérifier si la version est supportée
        if not api_version.is_supported:
            raise HTTPException(
                status_code=status.HTTP_410_GONE,
                detail=f"API version {version_string} is no longer supported"
            )
        
        return api_version
    
    def _normalize_version_string(self, version_string: str) -> str:
        """Normaliser une string de version"""
        # Supprimer le préfixe 'v' si présent
        if version_string.startswith('v'):
            version_string = version_string[1:]
        
        # Convertir 1.0.0 en 1.0
        parts = version_string.split('.')
        if len(parts) >= 2:
            return f"{parts[0]}.{parts[1]}"
        
        return version_string
    
    def get_supported_versions(self) -> List[APIVersion]:
        """Obtenir toutes les versions supportées"""
        return [v for v in self.versions.values() if v.is_supported]
    
    def get_deprecation_warnings(self, api_version: APIVersion) -> Optional[Dict[str, str]]:
        """Obtenir les avertissements de dépréciation"""
        if api_version.is_deprecated:
            return {
                "warning": f"API version {api_version.version_string} is deprecated",
                "deprecation_date": api_version.deprecation_date,
                "sunset_date": api_version.sunset_date,
                "upgrade_to": self.current_version.version_string
            }
        return None

# Instance globale du gestionnaire de versions
version_manager = VersionManager()

# Middleware de versioning
class VersioningMiddleware:
    """Middleware pour gérer le versioning"""
    
    def __init__(self, app):
        self.app = app
        self.version_manager = version_manager
    
    async def __call__(self, scope, receive, send):
        """Traiter la requête avec versioning"""
        if scope["type"] == "http":
            request = Request(scope, receive)
            
            try:
                # Extraire et valider la version
                api_version = self.version_manager.parse_version_from_request(request)
                
                # Ajouter la version au scope pour les handlers
                scope["api_version"] = api_version
                
                # Créer la réponse
                async def send_wrapper(message):
                    if message["type"] == "http.response.start":
                        # Ajouter les headers de version
                        headers = dict(message.get("headers", []))
                        headers[b"X-API-Version"] = api_version.version_string.encode()
                        headers[b"X-API-Status"] = api_version.status.encode()
                        
                        # Ajouter les avertissements de dépréciation
                        warnings = self.version_manager.get_deprecation_warnings(api_version)
                        if warnings:
                            headers[b"X-API-Deprecation-Warning"] = warnings["warning"].encode()
                            if warnings.get("sunset_date"):
                                headers[b"X-API-Sunset-Date"] = warnings["sunset_date"].encode()
                        
                        message["headers"] = list(headers.items())
                    
                    await send(message)
                
                await self.app(scope, receive, send_wrapper)
                
            except HTTPException as e:
                # Gérer les erreurs de versioning
                response = {
                    "type": "http.response.start",
                    "status": e.status_code,
                    "headers": [[b"content-type", b"application/json"]]
                }
                await send(response)
                
                body = {
                    "error": {
                        "code": "VERSION_ERROR",
                        "message": e.detail,
                        "supported_versions": [
                            v.version_string for v in self.version_manager.get_supported_versions()
                        ]
                    }
                }
                
                await send({
                    "type": "http.response.body",
                    "body": json.dumps(body).encode()
                })
        else:
            await self.app(scope, receive, send)

# Adaptateurs pour la rétrocompatibilité
class CompatibilityAdapter:
    """Adaptateur pour maintenir la rétrocompatibilité"""
    
    def __init__(self):
        self.field_mappings = self._initialize_field_mappings()
        self.response_transformers = self._initialize_response_transformers()
    
    def _initialize_field_mappings(self) -> Dict[str, Dict[str, str]]:
        """Mappings des champs entre versions"""
        return {
            "1.0": {
                # Mappings pour la version 1.0
                "display_name": "displayName",  # camelCase en v1.0
                "created_at": "createdAt",
                "updated_at": "updatedAt",
                "user_id": "userId"
            },
            "1.1": {
                # Pas de changements majeurs en 1.1
            },
            "1.2": {
                # Nouveaux champs en 1.2, pas de mappings nécessaires
            }
        }
    
    def _initialize_response_transformers(self) -> Dict[str, callable]:
        """Transformateurs de réponse par version"""
        return {
            "1.0": self._transform_response_v1_0,
            "1.1": self._transform_response_v1_1,
            "1.2": self._transform_response_v1_2
        }
    
    def adapt_request(self, data: Dict[str, Any], api_version: APIVersion) -> Dict[str, Any]:
        """Adapter une requête pour la version interne"""
        version_key = api_version.version_string
        
        if version_key not in self.field_mappings:
            return data
        
        mappings = self.field_mappings[version_key]
        adapted_data = {}
        
        for key, value in data.items():
            # Mapper les champs si nécessaire
            internal_key = self._reverse_mapping(key, mappings)
            adapted_data[internal_key] = value
        
        return adapted_data
    
    def adapt_response(self, data: Any, api_version: APIVersion) -> Any:
        """Adapter une réponse pour la version demandée"""
        version_key = api_version.version_string
        
        if version_key in self.response_transformers:
            transformer = self.response_transformers[version_key]
            return transformer(data)
        
        return data
    
    def _reverse_mapping(self, external_key: str, mappings: Dict[str, str]) -> str:
        """Trouver la clé interne depuis la clé externe"""
        for internal_key, external_mapped in mappings.items():
            if external_mapped == external_key:
                return internal_key
        return external_key
    
    def _transform_response_v1_0(self, data: Any) -> Any:
        """Transformer pour la version 1.0"""
        if isinstance(data, dict):
            transformed = {}
            mappings = self.field_mappings["1.0"]
            
            for key, value in data.items():
                # Mapper les champs
                external_key = mappings.get(key, key)
                transformed[external_key] = self._transform_response_v1_0(value)
            
            # Supprimer les champs non supportés en v1.0
            unsupported_fields = ["metadata", "preferences", "two_factor_enabled"]
            for field in unsupported_fields:
                transformed.pop(field, None)
            
            return transformed
        
        elif isinstance(data, list):
            return [self._transform_response_v1_0(item) for item in data]
        
        return data
    
    def _transform_response_v1_1(self, data: Any) -> Any:
        """Transformer pour la version 1.1"""
        # Pas de transformations majeures en 1.1
        return data
    
    def _transform_response_v1_2(self, data: Any) -> Any:
        """Transformer pour la version 1.2 (version actuelle)"""
        # Pas de transformation nécessaire
        return data

# Instance globale de l'adaptateur
compatibility_adapter = CompatibilityAdapter()

# Décorateur pour la gestion de version
def version_aware(func):
    """Décorateur pour rendre une fonction consciente de la version"""
    @wraps(func)
    async def wrapper(request: Request, *args, **kwargs):
        # Obtenir la version depuis le scope
        api_version = getattr(request.scope, "api_version", version_manager.default_version)
        
        # Ajouter la version aux kwargs
        kwargs["api_version"] = api_version
        
        # Exécuter la fonction
        result = await func(request, *args, **kwargs)
        
        # Adapter la réponse si nécessaire
        if hasattr(result, "data"):
            result.data = compatibility_adapter.adapt_response(result.data, api_version)
        
        return result
    
    return wrapper
```

### 3.3 Gestion d'Erreurs Standardisée

Le système de gestion d'erreurs de Brawl Anything fournit des messages cohérents, des codes d'erreur métier, et des détails de debugging pour faciliter l'intégration et le dépannage.

#### Système d'Erreurs Complet

```python
# app/api/error_handling.py
from typing import Dict, List, Optional, Any, Union
from enum import Enum
from dataclasses import dataclass
from fastapi import HTTPException, Request, status
from fastapi.responses import JSONResponse
from fastapi.exceptions import RequestValidationError
from starlette.exceptions import HTTPException as StarletteHTTPException
import traceback
import logging
from datetime import datetime

class ErrorCategory(Enum):
    """Catégories d'erreurs"""
    VALIDATION = "validation"
    AUTHENTICATION = "authentication"
    AUTHORIZATION = "authorization"
    NOT_FOUND = "not_found"
    CONFLICT = "conflict"
    RATE_LIMIT = "rate_limit"
    BUSINESS_LOGIC = "business_logic"
    EXTERNAL_SERVICE = "external_service"
    INTERNAL_ERROR = "internal_error"

class ErrorSeverity(Enum):
    """Niveaux de gravité des erreurs"""
    LOW = "low"
    MEDIUM = "medium"
    HIGH = "high"
    CRITICAL = "critical"

@dataclass
class ErrorDetail:
    """Détail d'une erreur spécifique"""
    field: Optional[str] = None
    code: Optional[str] = None
    message: str = ""
    value: Optional[Any] = None

@dataclass
class APIError:
    """Structure d'erreur API standardisée"""
    code: str
    message: str
    category: ErrorCategory
    severity: ErrorSeverity
    http_status: int
    details: List[ErrorDetail] = None
    context: Dict[str, Any] = None
    timestamp: str = None
    request_id: str = None
    
    def __post_init__(self):
        if self.timestamp is None:
            self.timestamp = datetime.utcnow().isoformat()
        if self.details is None:
            self.details = []
        if self.context is None:
            self.context = {}

class ErrorCodes:
    """Codes d'erreur standardisés pour Brawl Anything"""
    
    # Erreurs de validation (4000-4099)
    VALIDATION_ERROR = "BA4000"
    INVALID_FORMAT = "BA4001"
    MISSING_FIELD = "BA4002"
    INVALID_VALUE = "BA4003"
    FIELD_TOO_LONG = "BA4004"
    FIELD_TOO_SHORT = "BA4005"
    
    # Erreurs d'authentification (4100-4199)
    INVALID_CREDENTIALS = "BA4100"
    TOKEN_EXPIRED = "BA4101"
    TOKEN_INVALID = "BA4102"
    ACCOUNT_LOCKED = "BA4103"
    ACCOUNT_DISABLED = "BA4104"
    EMAIL_NOT_VERIFIED = "BA4105"
    
    # Erreurs d'autorisation (4200-4299)
    INSUFFICIENT_PERMISSIONS = "BA4200"
    RESOURCE_ACCESS_DENIED = "BA4201"
    OPERATION_NOT_ALLOWED = "BA4202"
    ROLE_REQUIRED = "BA4203"
    
    # Erreurs de ressources (4300-4399)
    RESOURCE_NOT_FOUND = "BA4300"
    USER_NOT_FOUND = "BA4301"
    CHARACTER_NOT_FOUND = "BA4302"
    BATTLE_NOT_FOUND = "BA4303"
    
    # Erreurs de conflit (4400-4499)
    RESOURCE_CONFLICT = "BA4400"
    USERNAME_TAKEN = "BA4401"
    EMAIL_TAKEN = "BA4402"
    CHARACTER_NAME_TAKEN = "BA4403"
    BATTLE_ALREADY_STARTED = "BA4404"
    
    # Erreurs de limite (4500-4599)
    RATE_LIMIT_EXCEEDED = "BA4500"
    QUOTA_EXCEEDED = "BA4501"
    TOO_MANY_REQUESTS = "BA4502"
    
    # Erreurs métier (4600-4699)
    INSUFFICIENT_LEVEL = "BA4600"
    CHARACTER_NOT_READY = "BA4601"
    BATTLE_FULL = "BA4602"
    INVALID_BATTLE_STATE = "BA4603"
    COOLDOWN_ACTIVE = "BA4604"
    
    # Erreurs de service externe (5000-5099)
    EXTERNAL_SERVICE_ERROR = "BA5000"
    AI_SERVICE_UNAVAILABLE = "BA5001"
    PAYMENT_SERVICE_ERROR = "BA5002"
    
    # Erreurs internes (5100-5199)
    INTERNAL_SERVER_ERROR = "BA5100"
    DATABASE_ERROR = "BA5101"
    CACHE_ERROR = "BA5102"
    CONFIGURATION_ERROR = "BA5103"

class ErrorFactory:
    """Factory pour créer des erreurs standardisées"""
    
    @staticmethod
    def validation_error(
        message: str,
        field: str = None,
        value: Any = None,
        code: str = ErrorCodes.VALIDATION_ERROR
    ) -> APIError:
        """Créer une erreur de validation"""
        details = []
        if field:
            details.append(ErrorDetail(
                field=field,
                code=code,
                message=message,
                value=value
            ))
        
        return APIError(
            code=code,
            message=message,
            category=ErrorCategory.VALIDATION,
            severity=ErrorSeverity.LOW,
            http_status=status.HTTP_400_BAD_REQUEST,
            details=details
        )
    
    @staticmethod
    def authentication_error(
        message: str = "Authentication failed",
        code: str = ErrorCodes.INVALID_CREDENTIALS
    ) -> APIError:
        """Créer une erreur d'authentification"""
        return APIError(
            code=code,
            message=message,
            category=ErrorCategory.AUTHENTICATION,
            severity=ErrorSeverity.MEDIUM,
            http_status=status.HTTP_401_UNAUTHORIZED
        )
    
    @staticmethod
    def authorization_error(
        message: str = "Access denied",
        required_permission: str = None,
        code: str = ErrorCodes.INSUFFICIENT_PERMISSIONS
    ) -> APIError:
        """Créer une erreur d'autorisation"""
        context = {}
        if required_permission:
            context["required_permission"] = required_permission
        
        return APIError(
            code=code,
            message=message,
            category=ErrorCategory.AUTHORIZATION,
            severity=ErrorSeverity.MEDIUM,
            http_status=status.HTTP_403_FORBIDDEN,
            context=context
        )
    
    @staticmethod
    def not_found_error(
        resource_type: str,
        resource_id: str = None,
        code: str = ErrorCodes.RESOURCE_NOT_FOUND
    ) -> APIError:
        """Créer une erreur de ressource non trouvée"""
        message = f"{resource_type.title()} not found"
        if resource_id:
            message += f" with id {resource_id}"
        
        context = {"resource_type": resource_type}
        if resource_id:
            context["resource_id"] = resource_id
        
        return APIError(
            code=code,
            message=message,
            category=ErrorCategory.NOT_FOUND,
            severity=ErrorSeverity.LOW,
            http_status=status.HTTP_404_NOT_FOUND,
            context=context
        )
    
    @staticmethod
    def conflict_error(
        message: str,
        conflicting_field: str = None,
        conflicting_value: Any = None,
        code: str = ErrorCodes.RESOURCE_CONFLICT
    ) -> APIError:
        """Créer une erreur de conflit"""
        details = []
        if conflicting_field:
            details.append(ErrorDetail(
                field=conflicting_field,
                code=code,
                message=message,
                value=conflicting_value
            ))
        
        return APIError(
            code=code,
            message=message,
            category=ErrorCategory.CONFLICT,
            severity=ErrorSeverity.MEDIUM,
            http_status=status.HTTP_409_CONFLICT,
            details=details
        )
    
    @staticmethod
    def rate_limit_error(
        message: str = "Rate limit exceeded",
        retry_after: int = None,
        code: str = ErrorCodes.RATE_LIMIT_EXCEEDED
    ) -> APIError:
        """Créer une erreur de limite de taux"""
        context = {}
        if retry_after:
            context["retry_after"] = retry_after
        
        return APIError(
            code=code,
            message=message,
            category=ErrorCategory.RATE_LIMIT,
            severity=ErrorSeverity.MEDIUM,
            http_status=status.HTTP_429_TOO_MANY_REQUESTS,
            context=context
        )
    
    @staticmethod
    def business_logic_error(
        message: str,
        code: str = ErrorCodes.INVALID_BATTLE_STATE,
        context: Dict[str, Any] = None
    ) -> APIError:
        """Créer une erreur de logique métier"""
        return APIError(
            code=code,
            message=message,
            category=ErrorCategory.BUSINESS_LOGIC,
            severity=ErrorSeverity.MEDIUM,
            http_status=status.HTTP_422_UNPROCESSABLE_ENTITY,
            context=context or {}
        )
    
    @staticmethod
    def internal_error(
        message: str = "Internal server error",
        code: str = ErrorCodes.INTERNAL_SERVER_ERROR,
        original_exception: Exception = None
    ) -> APIError:
        """Créer une erreur interne"""
        context = {}
        if original_exception:
            context["exception_type"] = type(original_exception).__name__
            # Ne pas exposer les détails en production
            if settings.DEBUG:
                context["exception_message"] = str(original_exception)
                context["traceback"] = traceback.format_exc()
        
        return APIError(
            code=code,
            message=message,
            category=ErrorCategory.INTERNAL_ERROR,
            severity=ErrorSeverity.HIGH,
            http_status=status.HTTP_500_INTERNAL_SERVER_ERROR,
            context=context
        )

class ErrorHandler:
    """Gestionnaire d'erreurs centralisé"""
    
    def __init__(self):
        self.logger = logging.getLogger("api.errors")
        self.error_factory = ErrorFactory()
    
    async def handle_http_exception(self, request: Request, exc: HTTPException) -> JSONResponse:
        """Gérer les exceptions HTTP"""
        # Convertir en APIError si ce n'est pas déjà fait
        if hasattr(exc, 'api_error'):
            api_error = exc.api_error
        else:
            api_error = self._convert_http_exception(exc)
        
        # Ajouter l'ID de requête
        api_error.request_id = self._get_request_id(request)
        
        # Logger l'erreur
        await self._log_error(request, api_error, exc)
        
        # Créer la réponse
        return self._create_error_response(api_error)
    
    async def handle_validation_error(self, request: Request, exc: RequestValidationError) -> JSONResponse:
        """Gérer les erreurs de validation Pydantic"""
        details = []
        
        for error in exc.errors():
            field_path = ".".join(str(loc) for loc in error["loc"])
            details.append(ErrorDetail(
                field=field_path,
                code=ErrorCodes.VALIDATION_ERROR,
                message=error["msg"],
                value=error.get("input")
            ))
        
        api_error = APIError(
            code=ErrorCodes.VALIDATION_ERROR,
            message="Validation failed",
            category=ErrorCategory.VALIDATION,
            severity=ErrorSeverity.LOW,
            http_status=status.HTTP_422_UNPROCESSABLE_ENTITY,
            details=details,
            request_id=self._get_request_id(request)
        )
        
        await self._log_error(request, api_error, exc)
        return self._create_error_response(api_error)
    
    async def handle_generic_exception(self, request: Request, exc: Exception) -> JSONResponse:
        """Gérer les exceptions génériques"""
        api_error = self.error_factory.internal_error(
            original_exception=exc
        )
        api_error.request_id = self._get_request_id(request)
        
        await self._log_error(request, api_error, exc)
        return self._create_error_response(api_error)
    
    def _convert_http_exception(self, exc: HTTPException) -> APIError:
        """Convertir une HTTPException en APIError"""
        # Mapper les codes de statut aux catégories
        status_to_category = {
            400: ErrorCategory.VALIDATION,
            401: ErrorCategory.AUTHENTICATION,
            403: ErrorCategory.AUTHORIZATION,
            404: ErrorCategory.NOT_FOUND,
            409: ErrorCategory.CONFLICT,
            422: ErrorCategory.VALIDATION,
            429: ErrorCategory.RATE_LIMIT,
            500: ErrorCategory.INTERNAL_ERROR
        }
        
        category = status_to_category.get(exc.status_code, ErrorCategory.INTERNAL_ERROR)
        severity = ErrorSeverity.HIGH if exc.status_code >= 500 else ErrorSeverity.MEDIUM
        
        return APIError(
            code=f"BA{exc.status_code}",
            message=exc.detail,
            category=category,
            severity=severity,
            http_status=exc.status_code
        )
    
    def _get_request_id(self, request: Request) -> str:
        """Obtenir l'ID de requête"""
        return getattr(request.state, "request_id", "unknown")
    
    async def _log_error(self, request: Request, api_error: APIError, original_exception: Exception):
        """Logger une erreur"""
        log_data = {
            "request_id": api_error.request_id,
            "error_code": api_error.code,
            "error_message": api_error.message,
            "error_category": api_error.category.value,
            "error_severity": api_error.severity.value,
            "http_status": api_error.http_status,
            "request_method": request.method,
            "request_url": str(request.url),
            "user_agent": request.headers.get("User-Agent"),
            "client_ip": request.client.host if request.client else None
        }
        
        # Choisir le niveau de log selon la gravité
        if api_error.severity == ErrorSeverity.CRITICAL:
            self.logger.critical("Critical API error", extra=log_data, exc_info=original_exception)
        elif api_error.severity == ErrorSeverity.HIGH:
            self.logger.error("High severity API error", extra=log_data, exc_info=original_exception)
        elif api_error.severity == ErrorSeverity.MEDIUM:
            self.logger.warning("Medium severity API error", extra=log_data)
        else:
            self.logger.info("Low severity API error", extra=log_data)
    
    def _create_error_response(self, api_error: APIError) -> JSONResponse:
        """Créer une réponse d'erreur JSON"""
        response_data = {
            "success": False,
            "timestamp": api_error.timestamp,
            "request_id": api_error.request_id,
            "error": {
                "code": api_error.code,
                "message": api_error.message,
                "category": api_error.category.value,
                "severity": api_error.severity.value
            }
        }
        
        # Ajouter les détails si présents
        if api_error.details:
            response_data["error"]["details"] = [
                {
                    "field": detail.field,
                    "code": detail.code,
                    "message": detail.message,
                    "value": detail.value
                }
                for detail in api_error.details
            ]
        
        # Ajouter le contexte si présent (seulement en debug)
        if api_error.context and settings.DEBUG:
            response_data["error"]["context"] = api_error.context
        
        # Headers spéciaux pour certains types d'erreurs
        headers = {}
        if api_error.category == ErrorCategory.RATE_LIMIT:
            retry_after = api_error.context.get("retry_after", 60)
            headers["Retry-After"] = str(retry_after)
        
        return JSONResponse(
            status_code=api_error.http_status,
            content=response_data,
            headers=headers
        )

# Instance globale du gestionnaire d'erreurs
error_handler = ErrorHandler()

# Exceptions personnalisées
class BrawlAnythingException(HTTPException):
    """Exception de base pour Brawl Anything"""
    
    def __init__(self, api_error: APIError):
        self.api_error = api_error
        super().__init__(status_code=api_error.http_status, detail=api_error.message)

class ValidationException(BrawlAnythingException):
    """Exception de validation"""
    
    def __init__(self, message: str, field: str = None, value: Any = None):
        api_error = ErrorFactory.validation_error(message, field, value)
        super().__init__(api_error)

class BusinessLogicException(BrawlAnythingException):
    """Exception de logique métier"""
    
    def __init__(self, message: str, code: str = ErrorCodes.INVALID_BATTLE_STATE):
        api_error = ErrorFactory.business_logic_error(message, code)
        super().__init__(api_error)

class ResourceNotFoundException(BrawlAnythingException):
    """Exception de ressource non trouvée"""
    
    def __init__(self, resource_type: str, resource_id: str = None):
        api_error = ErrorFactory.not_found_error(resource_type, resource_id)
        super().__init__(api_error)

# Décorateur pour la gestion d'erreurs
def handle_errors(func):
    """Décorateur pour gérer automatiquement les erreurs"""
    @wraps(func)
    async def wrapper(*args, **kwargs):
        try:
            return await func(*args, **kwargs)
        except BrawlAnythingException:
            # Re-lever les exceptions personnalisées
            raise
        except ValueError as e:
            # Convertir les ValueError en exceptions de validation
            raise ValidationException(str(e))
        except Exception as e:
            # Convertir les autres exceptions en erreurs internes
            api_error = ErrorFactory.internal_error(original_exception=e)
            raise BrawlAnythingException(api_error)
    
    return wrapper
```

### 3.4 Rate Limiting et Throttling

Le système de rate limiting de Brawl Anything protège l'API contre les abus tout en permettant une utilisation normale. Il utilise des algorithmes adaptatifs et des limites différenciées selon le type d'utilisateur.

#### Implémentation du Rate Limiting

```python
# app/api/rate_limiting.py
from typing import Dict, Optional, Tuple, List
from enum import Enum
from dataclasses import dataclass
from datetime import datetime, timedelta
from collections import defaultdict, deque
import asyncio
import redis.asyncio as redis
import json
import hashlib
from fastapi import Request, HTTPException, status

class RateLimitAlgorithm(Enum):
    """Algorithmes de rate limiting"""
    FIXED_WINDOW = "fixed_window"
    SLIDING_WINDOW = "sliding_window"
    TOKEN_BUCKET = "token_bucket"
    LEAKY_BUCKET = "leaky_bucket"

class RateLimitScope(Enum):
    """Portées du rate limiting"""
    GLOBAL = "global"
    PER_IP = "per_ip"
    PER_USER = "per_user"
    PER_ENDPOINT = "per_endpoint"
    PER_API_KEY = "per_api_key"

@dataclass
class RateLimitRule:
    """Règle de rate limiting"""
    name: str
    limit: int                    # Nombre de requêtes autorisées
    window: int                   # Fenêtre de temps en secondes
    scope: RateLimitScope
    algorithm: RateLimitAlgorithm = RateLimitAlgorithm.SLIDING_WINDOW
    burst_limit: Optional[int] = None  # Limite de burst
    priority: int = 0             # Priorité (plus élevé = plus prioritaire)
    
    @property
    def key_prefix(self) -> str:
        """Préfixe pour les clés Redis"""
        return f"rate_limit:{self.name}:{self.scope.value}"

class RateLimitConfig:
    """Configuration du rate limiting pour Brawl Anything"""
    
    def __init__(self):
        self.rules = self._initialize_rules()
        self.user_tier_multipliers = {
            "free": 1.0,
            "premium": 2.0,
            "vip": 5.0,
            "admin": 10.0
        }
    
    def _initialize_rules(self) -> List[RateLimitRule]:
        """Initialiser les règles de rate limiting"""
        return [
            # Limites globales
            RateLimitRule(
                name="global_requests",
                limit=10000,
                window=60,
                scope=RateLimitScope.GLOBAL,
                priority=1
            ),
            
            # Limites par IP
            RateLimitRule(
                name="ip_requests",
                limit=100,
                window=60,
                scope=RateLimitScope.PER_IP,
                burst_limit=150,
                priority=2
            ),
            
            # Limites par utilisateur
            RateLimitRule(
                name="user_requests",
                limit=200,
                window=60,
                scope=RateLimitScope.PER_USER,
                burst_limit=300,
                priority=3
            ),
            
            # Limites spécifiques aux endpoints
            RateLimitRule(
                name="auth_login",
                limit=5,
                window=60,
                scope=RateLimitScope.PER_IP,
                algorithm=RateLimitAlgorithm.FIXED_WINDOW,
                priority=10
            ),
            
            RateLimitRule(
                name="auth_register",
                limit=3,
                window=300,  # 5 minutes
                scope=RateLimitScope.PER_IP,
                priority=10
            ),
            
            RateLimitRule(
                name="battle_actions",
                limit=10,
                window=1,    # 1 seconde
                scope=RateLimitScope.PER_USER,
                algorithm=RateLimitAlgorithm.TOKEN_BUCKET,
                priority=8
            ),
            
            RateLimitRule(
                name="character_creation",
                limit=5,
                window=3600, # 1 heure
                scope=RateLimitScope.PER_USER,
                priority=7
            ),
            
            RateLimitRule(
                name="search_requests",
                limit=30,
                window=60,
                scope=RateLimitScope.PER_USER,
                priority=5
            ),
            
            # Limites pour les clés API
            RateLimitRule(
                name="api_key_requests",
                limit=1000,
                window=60,
                scope=RateLimitScope.PER_API_KEY,
                burst_limit=1500,
                priority=4
            )
        ]
    
    def get_rule_by_name(self, name: str) -> Optional[RateLimitRule]:
        """Obtenir une règle par nom"""
        for rule in self.rules:
            if rule.name == name:
                return rule
        return None
    
    def get_applicable_rules(self, endpoint: str, method: str) -> List[RateLimitRule]:
        """Obtenir les règles applicables à un endpoint"""
        applicable_rules = []
        
        # Règles globales et par IP/utilisateur toujours applicables
        for rule in self.rules:
            if rule.scope in [RateLimitScope.GLOBAL, RateLimitScope.PER_IP, 
                             RateLimitScope.PER_USER, RateLimitScope.PER_API_KEY]:
                if rule.name in ["global_requests", "ip_requests", "user_requests", "api_key_requests"]:
                    applicable_rules.append(rule)
        
        # Règles spécifiques aux endpoints
        endpoint_rules = {
            "/auth/login": ["auth_login"],
            "/auth/register": ["auth_register"],
            "/battles/*/actions": ["battle_actions"],
            "/characters": ["character_creation"] if method == "POST" else [],
            "/search/*": ["search_requests"]
        }
        
        for pattern, rule_names in endpoint_rules.items():
            if self._match_endpoint_pattern(endpoint, pattern):
                for rule_name in rule_names:
                    rule = self.get_rule_by_name(rule_name)
                    if rule:
                        applicable_rules.append(rule)
        
        # Trier par priorité (plus élevé en premier)
        applicable_rules.sort(key=lambda r: r.priority, reverse=True)
        return applicable_rules
    
    def _match_endpoint_pattern(self, endpoint: str, pattern: str) -> bool:
        """Vérifier si un endpoint correspond à un pattern"""
        import fnmatch
        return fnmatch.fnmatch(endpoint, pattern)

class RateLimiter:
    """Rate limiter principal"""
    
    def __init__(self, redis_client: redis.Redis):
        self.redis = redis_client
        self.config = RateLimitConfig()
        self.local_cache = defaultdict(lambda: deque())
        
    async def check_rate_limit(
        self,
        request: Request,
        endpoint: str,
        user_id: Optional[str] = None,
        api_key: Optional[str] = None
    ) -> Tuple[bool, Dict[str, Any]]:
        """
        Vérifier les limites de taux pour une requête.
        
        Returns:
            Tuple[bool, Dict]: (is_allowed, rate_limit_info)
        """
        # Obtenir les règles applicables
        applicable_rules = self.config.get_applicable_rules(endpoint, request.method)
        
        rate_limit_info = {
            "rules_checked": [],
            "limits": {},
            "reset_times": {}
        }
        
        # Vérifier chaque règle
        for rule in applicable_rules:
            key = self._generate_key(rule, request, user_id, api_key)
            
            # Ajuster la limite selon le tier utilisateur
            effective_limit = self._get_effective_limit(rule, user_id)
            
            # Vérifier la limite selon l'algorithme
            is_allowed, current_count, reset_time = await self._check_rule(
                rule, key, effective_limit
            )
            
            # Enregistrer les informations
            rate_limit_info["rules_checked"].append(rule.name)
            rate_limit_info["limits"][rule.name] = {
                "limit": effective_limit,
                "remaining": max(0, effective_limit - current_count),
                "current": current_count
            }
            rate_limit_info["reset_times"][rule.name] = reset_time
            
            # Si une règle est violée, refuser la requête
            if not is_allowed:
                return False, rate_limit_info
        
        return True, rate_limit_info
    
    async def _check_rule(
        self,
        rule: RateLimitRule,
        key: str,
        limit: int
    ) -> Tuple[bool, int, datetime]:
        """Vérifier une règle spécifique"""
        if rule.algorithm == RateLimitAlgorithm.SLIDING_WINDOW:
            return await self._check_sliding_window(rule, key, limit)
        elif rule.algorithm == RateLimitAlgorithm.FIXED_WINDOW:
            return await self._check_fixed_window(rule, key, limit)
        elif rule.algorithm == RateLimitAlgorithm.TOKEN_BUCKET:
            return await self._check_token_bucket(rule, key, limit)
        else:
            # Par défaut, utiliser sliding window
            return await self._check_sliding_window(rule, key, limit)
    
    async def _check_sliding_window(
        self,
        rule: RateLimitRule,
        key: str,
        limit: int
    ) -> Tuple[bool, int, datetime]:
        """Algorithme sliding window avec Redis"""
        now = datetime.utcnow()
        window_start = now - timedelta(seconds=rule.window)
        
        # Script Lua pour l'atomicité
        lua_script = """
        local key = KEYS[1]
        local window_start = tonumber(ARGV[1])
        local now = tonumber(ARGV[2])
        local limit = tonumber(ARGV[3])
        local window_size = tonumber(ARGV[4])
        
        -- Supprimer les entrées expirées
        redis.call('ZREMRANGEBYSCORE', key, 0, window_start)
        
        -- Compter les requêtes actuelles
        local current_count = redis.call('ZCARD', key)
        
        -- Vérifier la limite
        if current_count < limit then
            -- Ajouter la requête actuelle
            redis.call('ZADD', key, now, now)
            redis.call('EXPIRE', key, window_size)
            return {1, current_count + 1}
        else
            return {0, current_count}
        end
        """
        
        result = await self.redis.eval(
            lua_script,
            1,
            key,
            window_start.timestamp(),
            now.timestamp(),
            limit,
            rule.window
        )
        
        is_allowed = bool(result[0])
        current_count = result[1]
        reset_time = now + timedelta(seconds=rule.window)
        
        return is_allowed, current_count, reset_time
    
    async def _check_fixed_window(
        self,
        rule: RateLimitRule,
        key: str,
        limit: int
    ) -> Tuple[bool, int, datetime]:
        """Algorithme fixed window avec Redis"""
        now = datetime.utcnow()
        window_key = f"{key}:{int(now.timestamp() // rule.window)}"
        
        # Script Lua pour l'atomicité
        lua_script = """
        local key = KEYS[1]
        local limit = tonumber(ARGV[1])
        local window_size = tonumber(ARGV[2])
        
        local current_count = redis.call('GET', key)
        if current_count == false then
            current_count = 0
        else
            current_count = tonumber(current_count)
        end
        
        if current_count < limit then
            redis.call('INCR', key)
            redis.call('EXPIRE', key, window_size)
            return {1, current_count + 1}
        else
            return {0, current_count}
        end
        """
        
        result = await self.redis.eval(
            lua_script,
            1,
            window_key,
            limit,
            rule.window
        )
        
        is_allowed = bool(result[0])
        current_count = result[1]
        
        # Calculer le temps de reset (début de la prochaine fenêtre)
        current_window = int(now.timestamp() // rule.window)
        reset_time = datetime.fromtimestamp((current_window + 1) * rule.window)
        
        return is_allowed, current_count, reset_time
    
    async def _check_token_bucket(
        self,
        rule: RateLimitRule,
        key: str,
        limit: int
    ) -> Tuple[bool, int, datetime]:
        """Algorithme token bucket avec Redis"""
        now = datetime.utcnow()
        
        # Script Lua pour l'algorithme token bucket
        lua_script = """
        local key = KEYS[1]
        local capacity = tonumber(ARGV[1])
        local refill_rate = tonumber(ARGV[2])
        local now = tonumber(ARGV[3])
        
        local bucket = redis.call('HMGET', key, 'tokens', 'last_refill')
        local tokens = tonumber(bucket[1]) or capacity
        local last_refill = tonumber(bucket[2]) or now
        
        -- Calculer les tokens à ajouter
        local time_passed = now - last_refill
        local tokens_to_add = math.floor(time_passed * refill_rate)
        tokens = math.min(capacity, tokens + tokens_to_add)
        
        if tokens >= 1 then
            -- Consommer un token
            tokens = tokens - 1
            redis.call('HMSET', key, 'tokens', tokens, 'last_refill', now)
            redis.call('EXPIRE', key, 3600)  -- Expire après 1 heure d'inactivité
            return {1, capacity - tokens}
        else
            -- Pas de tokens disponibles
            redis.call('HMSET', key, 'tokens', tokens, 'last_refill', now)
            redis.call('EXPIRE', key, 3600)
            return {0, capacity - tokens}
        end
        """
        
        # Taux de remplissage : limit tokens par window secondes
        refill_rate = limit / rule.window
        
        result = await self.redis.eval(
            lua_script,
            1,
            key,
            limit,  # capacity
            refill_rate,
            now.timestamp()
        )
        
        is_allowed = bool(result[0])
        current_usage = result[1]
        
        # Estimer le temps de reset (quand le prochain token sera disponible)
        if not is_allowed:
            reset_time = now + timedelta(seconds=1/refill_rate)
        else:
            reset_time = now + timedelta(seconds=rule.window)
        
        return is_allowed, current_usage, reset_time
    
    def _generate_key(
        self,
        rule: RateLimitRule,
        request: Request,
        user_id: Optional[str],
        api_key: Optional[str]
    ) -> str:
        """Générer une clé pour le rate limiting"""
        base_key = rule.key_prefix
        
        if rule.scope == RateLimitScope.GLOBAL:
            return f"{base_key}:global"
        elif rule.scope == RateLimitScope.PER_IP:
            client_ip = request.client.host if request.client else "unknown"
            return f"{base_key}:ip:{client_ip}"
        elif rule.scope == RateLimitScope.PER_USER:
            if user_id:
                return f"{base_key}:user:{user_id}"
            else:
                # Fallback sur IP si pas d'utilisateur
                client_ip = request.client.host if request.client else "unknown"
                return f"{base_key}:ip:{client_ip}"
        elif rule.scope == RateLimitScope.PER_API_KEY:
            if api_key:
                # Hasher la clé API pour la sécurité
                hashed_key = hashlib.sha256(api_key.encode()).hexdigest()[:16]
                return f"{base_key}:apikey:{hashed_key}"
            else:
                return f"{base_key}:no_key"
        elif rule.scope == RateLimitScope.PER_ENDPOINT:
            endpoint = request.url.path
            return f"{base_key}:endpoint:{endpoint}"
        
        return f"{base_key}:unknown"
    
    def _get_effective_limit(self, rule: RateLimitRule, user_id: Optional[str]) -> int:
        """Obtenir la limite effective selon le tier utilisateur"""
        if not user_id:
            return rule.limit
        
        # En production, récupérer le tier depuis la base de données
        # Pour l'exemple, on utilise "free" par défaut
        user_tier = "free"  # await get_user_tier(user_id)
        
        multiplier = self.config.user_tier_multipliers.get(user_tier, 1.0)
        return int(rule.limit * multiplier)

# Middleware de rate limiting
class RateLimitMiddleware:
    """Middleware pour appliquer le rate limiting"""
    
    def __init__(self, app, redis_client: redis.Redis):
        self.app = app
        self.rate_limiter = RateLimiter(redis_client)
    
    async def __call__(self, scope, receive, send):
        """Traiter la requête avec rate limiting"""
        if scope["type"] == "http":
            request = Request(scope, receive)
            
            # Extraire les informations de la requête
            endpoint = request.url.path
            user_id = getattr(request.state, "user_id", None)
            api_key = request.headers.get("X-API-Key")
            
            # Vérifier les limites
            is_allowed, rate_limit_info = await self.rate_limiter.check_rate_limit(
                request, endpoint, user_id, api_key
            )
            
            if not is_allowed:
                # Créer une réponse d'erreur de rate limit
                error_response = {
                    "success": False,
                    "error": {
                        "code": "RATE_LIMIT_EXCEEDED",
                        "message": "Rate limit exceeded",
                        "rate_limit_info": rate_limit_info
                    }
                }
                
                # Headers de rate limiting
                headers = [
                    [b"content-type", b"application/json"],
                    [b"x-ratelimit-limit", str(rate_limit_info["limits"]).encode()],
                    [b"x-ratelimit-remaining", b"0"],
                ]
                
                # Ajouter Retry-After si disponible
                if rate_limit_info["reset_times"]:
                    next_reset = min(rate_limit_info["reset_times"].values())
                    retry_after = int((next_reset - datetime.utcnow()).total_seconds())
                    headers.append([b"retry-after", str(max(1, retry_after)).encode()])
                
                await send({
                    "type": "http.response.start",
                    "status": 429,
                    "headers": headers
                })
                
                await send({
                    "type": "http.response.body",
                    "body": json.dumps(error_response).encode()
                })
                return
            
            # Ajouter les informations de rate limit au scope
            scope["rate_limit_info"] = rate_limit_info
            
            # Continuer avec la requête
            async def send_wrapper(message):
                if message["type"] == "http.response.start":
                    # Ajouter les headers de rate limiting
                    headers = dict(message.get("headers", []))
                    
                    # Ajouter les informations de rate limiting
                    for rule_name, limit_info in rate_limit_info["limits"].items():
                        headers[f"X-RateLimit-{rule_name}-Limit".encode()] = str(limit_info["limit"]).encode()
                        headers[f"X-RateLimit-{rule_name}-Remaining".encode()] = str(limit_info["remaining"]).encode()
                    
                    message["headers"] = list(headers.items())
                
                await send(message)
            
            await self.app(scope, receive, send_wrapper)
        else:
            await self.app(scope, receive, send)

# Décorateur pour le rate limiting spécifique
def rate_limit(rule_name: str, custom_limit: int = None):
    """Décorateur pour appliquer un rate limiting spécifique"""
    def decorator(func):
        @wraps(func)
        async def wrapper(request: Request, *args, **kwargs):
            # Obtenir les informations de rate limit depuis le scope
            rate_limit_info = getattr(request.scope, "rate_limit_info", {})
            
            # Vérifier si la règle spécifique a été violée
            if rule_name in rate_limit_info.get("rules_checked", []):
                limits = rate_limit_info.get("limits", {})
                if rule_name in limits and limits[rule_name]["remaining"] <= 0:
                    raise HTTPException(
                        status_code=status.HTTP_429_TOO_MANY_REQUESTS,
                        detail=f"Rate limit exceeded for {rule_name}"
                    )
            
            return await func(request, *args, **kwargs)
        return wrapper
    return decorator
```

### 3.5 Documentation et Contrats API

La documentation de l'API Brawl Anything utilise OpenAPI 3.0 avec des extensions personnalisées pour fournir une documentation interactive complète et des contrats API précis.

#### Génération de Documentation Avancée

```python
# app/api/documentation.py
from typing import Dict, List, Optional, Any, Union
from fastapi import FastAPI
from fastapi.openapi.utils import get_openapi
from fastapi.openapi.docs import get_swagger_ui_html, get_redoc_html
from fastapi.responses import HTMLResponse
import json
from datetime import datetime

class APIDocumentationGenerator:
    """Générateur de documentation API avancée"""
    
    def __init__(self, app: FastAPI):
        self.app = app
        self.custom_openapi_schema = None
    
    def generate_openapi_schema(self) -> Dict[str, Any]:
        """Générer le schéma OpenAPI personnalisé"""
        if self.custom_openapi_schema:
            return self.custom_openapi_schema
        
        # Générer le schéma de base
        openapi_schema = get_openapi(
            title="Brawl Anything API",
            version="1.2.0",
            description=self._get_api_description(),
            routes=self.app.routes,
            servers=[
                {
                    "url": "https://api.brawlanything.com",
                    "description": "Production server"
                },
                {
                    "url": "https://staging-api.brawlanything.com",
                    "description": "Staging server"
                },
                {
                    "url": "http://localhost:8000",
                    "description": "Development server"
                }
            ]
        )
        
        # Ajouter les extensions personnalisées
        self._add_custom_extensions(openapi_schema)
        self._add_security_schemes(openapi_schema)
        self._add_response_examples(openapi_schema)
        self._add_error_responses(openapi_schema)
        self._add_rate_limiting_info(openapi_schema)
        
        self.custom_openapi_schema = openapi_schema
        return openapi_schema
    
    def _get_api_description(self) -> str:
        """Description complète de l'API"""
        return """
# Brawl Anything API

API REST moderne pour le jeu mobile Brawl Anything. Cette API permet de gérer les utilisateurs, 
personnages, combats, et toutes les fonctionnalités du jeu.

## Fonctionnalités principales

- **Gestion des utilisateurs** : Inscription, authentification, profils
- **Personnages générés par IA** : Création, modification, statistiques
- **Système de combat** : Combats temps réel, matchmaking, historique
- **Progression** : Niveaux, expérience, classements
- **Intégrations** : Firebase, Nakama, services IA

## Authentification

L'API utilise JWT (JSON Web Tokens) pour l'authentification. Incluez le token dans le header :
```
Authorization: Bearer <your_jwt_token>
```

## Versioning

L'API supporte le versioning via le header `X-API-Version`. Versions supportées :
- `1.0` (dépréciée, sunset le 2025-06-01)
- `1.1` (stable)
- `1.2` (stable, recommandée)
- `2.0` (beta)

## Rate Limiting

Des limites de taux sont appliquées pour protéger l'API :
- **Utilisateurs gratuits** : 200 req/min
- **Utilisateurs premium** : 400 req/min
- **Clés API** : 1000 req/min

## Codes d'erreur

Tous les codes d'erreur suivent le format `BA####` :
- `BA4xxx` : Erreurs client (400-499)
- `BA5xxx` : Erreurs serveur (500-599)

## Support

- **Documentation** : https://docs.brawlanything.com
- **Discord** : https://discord.gg/brawlanything
- **Email** : api-support@brawlanything.com
        """
    
    def _add_custom_extensions(self, schema: Dict[str, Any]):
        """Ajouter les extensions personnalisées"""
        schema["x-api-id"] = "brawl-anything-api"
        schema["x-api-category"] = "gaming"
        schema["x-api-status"] = "stable"
        schema["x-api-audience"] = "public"
        schema["x-api-lifecycle"] = "production"
        
        # Informations de contact étendues
        schema["info"]["contact"] = {
            "name": "Brawl Anything API Team",
            "url": "https://brawlanything.com/contact",
            "email": "api-support@brawlanything.com",
            "x-discord": "https://discord.gg/brawlanything",
            "x-github": "https://github.com/brawlanything/api"
        }
        
        # Licence
        schema["info"]["license"] = {
            "name": "Proprietary",
            "url": "https://brawlanything.com/license"
        }
        
        # Termes de service
        schema["info"]["termsOfService"] = "https://brawlanything.com/terms"
        
        # Extensions pour les outils
        schema["x-logo"] = {
            "url": "https://brawlanything.com/logo.png",
            "altText": "Brawl Anything Logo"
        }
    
    def _add_security_schemes(self, schema: Dict[str, Any]):
        """Ajouter les schémas de sécurité"""
        if "components" not in schema:
            schema["components"] = {}
        
        schema["components"]["securitySchemes"] = {
            "BearerAuth": {
                "type": "http",
                "scheme": "bearer",
                "bearerFormat": "JWT",
                "description": "JWT token obtenu via /auth/login"
            },
            "ApiKeyAuth": {
                "type": "apiKey",
                "in": "header",
                "name": "X-API-Key",
                "description": "Clé API pour les intégrations tierces"
            },
            "OAuth2": {
                "type": "oauth2",
                "flows": {
                    "authorizationCode": {
                        "authorizationUrl": "https://api.brawlanything.com/oauth/authorize",
                        "tokenUrl": "https://api.brawlanything.com/oauth/token",
                        "scopes": {
                            "read": "Lecture des données",
                            "write": "Écriture des données",
                            "admin": "Administration"
                        }
                    }
                }
            }
        }
        
        # Sécurité par défaut
        schema["security"] = [
            {"BearerAuth": []},
            {"ApiKeyAuth": []}
        ]
    
    def _add_response_examples(self, schema: Dict[str, Any]):
        """Ajouter des exemples de réponses"""
        if "components" not in schema:
            schema["components"] = {}
        
        schema["components"]["examples"] = {
            "UserResponse": {
                "summary": "Réponse utilisateur standard",
                "value": {
                    "success": True,
                    "timestamp": "2025-01-08T10:30:00Z",
                    "request_id": "req_123456789",
                    "data": {
                        "id": "550e8400-e29b-41d4-a716-446655440000",
                        "username": "player123",
                        "email": "player@example.com",
                        "display_name": "Epic Player",
                        "level": 25,
                        "experience": 12500,
                        "role": "player",
                        "status": "active",
                        "created_at": "2024-01-15T08:00:00Z",
                        "updated_at": "2025-01-08T10:30:00Z"
                    }
                }
            },
            "CharacterResponse": {
                "summary": "Réponse personnage standard",
                "value": {
                    "success": True,
                    "timestamp": "2025-01-08T10:30:00Z",
                    "data": {
                        "id": "char_123456789",
                        "name": "Shadow Warrior",
                        "character_type": "assassin",
                        "rarity": "epic",
                        "level": 15,
                        "health": 850,
                        "attack": 95,
                        "defense": 70,
                        "speed": 88,
                        "combat_power": 1247.5,
                        "win_rate": 0.73,
                        "battles_fought": 42,
                        "battles_won": 31
                    }
                }
            },
            "ErrorResponse": {
                "summary": "Réponse d'erreur standard",
                "value": {
                    "success": False,
                    "timestamp": "2025-01-08T10:30:00Z",
                    "request_id": "req_123456789",
                    "error": {
                        "code": "BA4001",
                        "message": "Validation failed",
                        "category": "validation",
                        "severity": "low",
                        "details": [
                            {
                                "field": "email",
                                "code": "BA4001",
                                "message": "Invalid email format",
                                "value": "invalid-email"
                            }
                        ]
                    }
                }
            }
        }
    
    def _add_error_responses(self, schema: Dict[str, Any]):
        """Ajouter les réponses d'erreur communes"""
        if "components" not in schema:
            schema["components"] = {}
        
        if "responses" not in schema["components"]:
            schema["components"]["responses"] = {}
        
        common_errors = {
            "400": {
                "description": "Requête invalide",
                "content": {
                    "application/json": {
                        "schema": {"$ref": "#/components/schemas/ErrorResponse"},
                        "examples": {
                            "validation_error": {"$ref": "#/components/examples/ErrorResponse"}
                        }
                    }
                }
            },
            "401": {
                "description": "Non authentifié",
                "content": {
                    "application/json": {
                        "schema": {"$ref": "#/components/schemas/ErrorResponse"},
                        "example": {
                            "success": False,
                            "error": {
                                "code": "BA4100",
                                "message": "Authentication required",
                                "category": "authentication"
                            }
                        }
                    }
                }
            },
            "403": {
                "description": "Accès refusé",
                "content": {
                    "application/json": {
                        "schema": {"$ref": "#/components/schemas/ErrorResponse"}
                    }
                }
            },
            "404": {
                "description": "Ressource non trouvée",
                "content": {
                    "application/json": {
                        "schema": {"$ref": "#/components/schemas/ErrorResponse"}
                    }
                }
            },
            "429": {
                "description": "Limite de taux dépassée",
                "headers": {
                    "Retry-After": {
                        "description": "Nombre de secondes à attendre",
                        "schema": {"type": "integer"}
                    },
                    "X-RateLimit-Limit": {
                        "description": "Limite de requêtes",
                        "schema": {"type": "integer"}
                    },
                    "X-RateLimit-Remaining": {
                        "description": "Requêtes restantes",
                        "schema": {"type": "integer"}
                    }
                },
                "content": {
                    "application/json": {
                        "schema": {"$ref": "#/components/schemas/ErrorResponse"}
                    }
                }
            },
            "500": {
                "description": "Erreur interne du serveur",
                "content": {
                    "application/json": {
                        "schema": {"$ref": "#/components/schemas/ErrorResponse"}
                    }
                }
            }
        }
        
        schema["components"]["responses"].update(common_errors)
    
    def _add_rate_limiting_info(self, schema: Dict[str, Any]):
        """Ajouter les informations de rate limiting"""
        # Ajouter les headers de rate limiting aux réponses
        for path_info in schema.get("paths", {}).values():
            for method_info in path_info.values():
                if isinstance(method_info, dict) and "responses" in method_info:
                    for response_code, response_info in method_info["responses"].items():
                        if response_code.startswith("2"):  # Réponses de succès
                            if "headers" not in response_info:
                                response_info["headers"] = {}
                            
                            response_info["headers"].update({
                                "X-RateLimit-Limit": {
                                    "description": "Limite de requêtes par fenêtre",
                                    "schema": {"type": "integer"}
                                },
                                "X-RateLimit-Remaining": {
                                    "description": "Requêtes restantes dans la fenêtre",
                                    "schema": {"type": "integer"}
                                },
                                "X-RateLimit-Reset": {
                                    "description": "Timestamp de reset de la fenêtre",
                                    "schema": {"type": "integer"}
                                }
                            })

class CustomDocsGenerator:
    """Générateur de documentation personnalisée"""
    
    def __init__(self, app: FastAPI):
        self.app = app
        self.doc_generator = APIDocumentationGenerator(app)
    
    def get_swagger_ui_html(self, openapi_url: str, title: str) -> HTMLResponse:
        """Générer l'interface Swagger UI personnalisée"""
        return get_swagger_ui_html(
            openapi_url=openapi_url,
            title=f"{title} - Interactive API Documentation",
            swagger_js_url="https://cdn.jsdelivr.net/npm/swagger-ui-dist@4.15.5/swagger-ui-bundle.js",
            swagger_css_url="https://cdn.jsdelivr.net/npm/swagger-ui-dist@4.15.5/swagger-ui.css",
            swagger_ui_parameters={
                "deepLinking": True,
                "displayRequestDuration": True,
                "docExpansion": "none",
                "operationsSorter": "alpha",
                "filter": True,
                "showExtensions": True,
                "showCommonExtensions": True,
                "tryItOutEnabled": True
            }
        )
    
    def get_redoc_html(self, openapi_url: str, title: str) -> HTMLResponse:
        """Générer l'interface ReDoc personnalisée"""
        return get_redoc_html(
            openapi_url=openapi_url,
            title=f"{title} - API Reference",
            redoc_js_url="https://cdn.jsdelivr.net/npm/redoc@2.0.0/bundles/redoc.standalone.js",
            redoc_favicon_url="https://brawlanything.com/favicon.ico",
            with_google_fonts=True
        )
    
    def generate_postman_collection(self) -> Dict[str, Any]:
        """Générer une collection Postman"""
        openapi_schema = self.doc_generator.generate_openapi_schema()
        
        collection = {
            "info": {
                "name": "Brawl Anything API",
                "description": openapi_schema["info"]["description"],
                "version": openapi_schema["info"]["version"],
                "schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
            },
            "auth": {
                "type": "bearer",
                "bearer": [
                    {
                        "key": "token",
                        "value": "{{jwt_token}}",
                        "type": "string"
                    }
                ]
            },
            "variable": [
                {
                    "key": "base_url",
                    "value": "https://api.brawlanything.com",
                    "type": "string"
                },
                {
                    "key": "jwt_token",
                    "value": "",
                    "type": "string"
                }
            ],
            "item": []
        }
        
        # Convertir les endpoints OpenAPI en requêtes Postman
        for path, methods in openapi_schema.get("paths", {}).items():
            folder = {
                "name": path.split("/")[2] if len(path.split("/")) > 2 else "Root",
                "item": []
            }
            
            for method, details in methods.items():
                if method.upper() in ["GET", "POST", "PUT", "PATCH", "DELETE"]:
                    request = {
                        "name": details.get("summary", f"{method.upper()} {path}"),
                        "request": {
                            "method": method.upper(),
                            "header": [
                                {
                                    "key": "Content-Type",
                                    "value": "application/json"
                                }
                            ],
                            "url": {
                                "raw": "{{base_url}}" + path,
                                "host": ["{{base_url}}"],
                                "path": path.split("/")[1:]
                            }
                        }
                    }
                    
                    # Ajouter le body pour les méthodes qui en ont besoin
                    if method.upper() in ["POST", "PUT", "PATCH"]:
                        request["request"]["body"] = {
                            "mode": "raw",
                            "raw": json.dumps({}, indent=2)
                        }
                    
                    folder["item"].append(request)
            
            if folder["item"]:
                collection["item"].append(folder)
        
        return collection

# Instance globale du générateur de documentation
docs_generator = None

def setup_documentation(app: FastAPI):
    """Configurer la documentation pour l'application"""
    global docs_generator
    docs_generator = CustomDocsGenerator(app)
    
    # Remplacer la fonction openapi par défaut
    def custom_openapi():
        return docs_generator.doc_generator.generate_openapi_schema()
    
    app.openapi = custom_openapi
    
    return docs_generator
```

### 3.6 Monitoring et Métriques API

Le système de monitoring de Brawl Anything collecte des métriques détaillées sur les performances, l'utilisation, et la santé de l'API pour optimiser l'expérience utilisateur et détecter les problèmes.

#### Système de Métriques Complet

```python
# app/api/monitoring.py
from typing import Dict, List, Optional, Any, Callable
from dataclasses import dataclass, field
from datetime import datetime, timedelta
from collections import defaultdict, deque
import time
import asyncio
import json
from enum import Enum
from fastapi import Request, Response
from fastapi.middleware.base import BaseHTTPMiddleware
import logging

class MetricType(Enum):
    """Types de métriques"""
    COUNTER = "counter"
    GAUGE = "gauge"
    HISTOGRAM = "histogram"
    TIMER = "timer"

@dataclass
class Metric:
    """Métrique individuelle"""
    name: str
    type: MetricType
    value: float
    timestamp: datetime
    labels: Dict[str, str] = field(default_factory=dict)
    
    def to_dict(self) -> Dict[str, Any]:
        """Convertir en dictionnaire"""
        return {
            "name": self.name,
            "type": self.type.value,
            "value": self.value,
            "timestamp": self.timestamp.isoformat(),
            "labels": self.labels
        }

class MetricsCollector:
    """Collecteur de métriques centralisé"""
    
    def __init__(self):
        self.metrics: Dict[str, List[Metric]] = defaultdict(list)
        self.counters: Dict[str, float] = defaultdict(float)
        self.gauges: Dict[str, float] = defaultdict(float)
        self.histograms: Dict[str, List[float]] = defaultdict(list)
        self.timers: Dict[str, List[float]] = defaultdict(list)
        
        # Configuration
        self.max_metrics_per_type = 1000
        self.retention_period = timedelta(hours=24)
        
        # Métriques API spécifiques
        self.api_metrics = {
            "requests_total": 0,
            "requests_per_endpoint": defaultdict(int),
            "response_times": defaultdict(list),
            "error_rates": defaultdict(int),
            "active_connections": 0,
            "rate_limit_hits": 0,
            "authentication_failures": 0
        }
    
    def increment_counter(self, name: str, value: float = 1.0, labels: Dict[str, str] = None):
        """Incrémenter un compteur"""
        key = self._generate_key(name, labels)
        self.counters[key] += value
        
        metric = Metric(
            name=name,
            type=MetricType.COUNTER,
            value=self.counters[key],
            timestamp=datetime.utcnow(),
            labels=labels or {}
        )
        
        self._store_metric(metric)
    
    def set_gauge(self, name: str, value: float, labels: Dict[str, str] = None):
        """Définir une jauge"""
        key = self._generate_key(name, labels)
        self.gauges[key] = value
        
        metric = Metric(
            name=name,
            type=MetricType.GAUGE,
            value=value,
            timestamp=datetime.utcnow(),
            labels=labels or {}
        )
        
        self._store_metric(metric)
    
    def record_histogram(self, name: str, value: float, labels: Dict[str, str] = None):
        """Enregistrer une valeur d'histogramme"""
        key = self._generate_key(name, labels)
        self.histograms[key].append(value)
        
        # Limiter la taille de l'histogramme
        if len(self.histograms[key]) > self.max_metrics_per_type:
            self.histograms[key] = self.histograms[key][-self.max_metrics_per_type:]
        
        metric = Metric(
            name=name,
            type=MetricType.HISTOGRAM,
            value=value,
            timestamp=datetime.utcnow(),
            labels=labels or {}
        )
        
        self._store_metric(metric)
    
    def record_timer(self, name: str, duration: float, labels: Dict[str, str] = None):
        """Enregistrer une durée"""
        key = self._generate_key(name, labels)
        self.timers[key].append(duration)
        
        # Limiter la taille du timer
        if len(self.timers[key]) > self.max_metrics_per_type:
            self.timers[key] = self.timers[key][-self.max_metrics_per_type:]
        
        metric = Metric(
            name=name,
            type=MetricType.TIMER,
            value=duration,
            timestamp=datetime.utcnow(),
            labels=labels or {}
        )
        
        self._store_metric(metric)
    
    def _generate_key(self, name: str, labels: Dict[str, str] = None) -> str:
        """Générer une clé unique pour la métrique"""
        if not labels:
            return name
        
        label_str = ",".join(f"{k}={v}" for k, v in sorted(labels.items()))
        return f"{name}[{label_str}]"
    
    def _store_metric(self, metric: Metric):
        """Stocker une métrique"""
        self.metrics[metric.name].append(metric)
        
        # Nettoyer les anciennes métriques
        cutoff_time = datetime.utcnow() - self.retention_period
        self.metrics[metric.name] = [
            m for m in self.metrics[metric.name]
            if m.timestamp > cutoff_time
        ]
    
    def get_metrics_summary(self) -> Dict[str, Any]:
        """Obtenir un résumé des métriques"""
        summary = {
            "timestamp": datetime.utcnow().isoformat(),
            "counters": dict(self.counters),
            "gauges": dict(self.gauges),
            "api_metrics": dict(self.api_metrics)
        }
        
        # Calculer les statistiques des histogrammes
        histogram_stats = {}
        for key, values in self.histograms.items():
            if values:
                histogram_stats[key] = {
                    "count": len(values),
                    "min": min(values),
                    "max": max(values),
                    "avg": sum(values) / len(values),
                    "p50": self._percentile(values, 50),
                    "p95": self._percentile(values, 95),
                    "p99": self._percentile(values, 99)
                }
        summary["histograms"] = histogram_stats
        
        # Calculer les statistiques des timers
        timer_stats = {}
        for key, values in self.timers.items():
            if values:
                timer_stats[key] = {
                    "count": len(values),
                    "min_ms": min(values) * 1000,
                    "max_ms": max(values) * 1000,
                    "avg_ms": (sum(values) / len(values)) * 1000,
                    "p50_ms": self._percentile(values, 50) * 1000,
                    "p95_ms": self._percentile(values, 95) * 1000,
                    "p99_ms": self._percentile(values, 99) * 1000
                }
        summary["timers"] = timer_stats
        
        return summary
    
    def _percentile(self, values: List[float], percentile: int) -> float:
        """Calculer un percentile"""
        if not values:
            return 0.0
        
        sorted_values = sorted(values)
        index = int((percentile / 100) * len(sorted_values))
        index = min(index, len(sorted_values) - 1)
        return sorted_values[index]
    
    def export_prometheus_format(self) -> str:
        """Exporter les métriques au format Prometheus"""
        lines = []
        
        # Compteurs
        for key, value in self.counters.items():
            lines.append(f"# TYPE {key} counter")
            lines.append(f"{key} {value}")
        
        # Jauges
        for key, value in self.gauges.items():
            lines.append(f"# TYPE {key} gauge")
            lines.append(f"{key} {value}")
        
        # Histogrammes (simplifiés)
        for key, values in self.histograms.items():
            if values:
                lines.append(f"# TYPE {key} histogram")
                lines.append(f"{key}_count {len(values)}")
                lines.append(f"{key}_sum {sum(values)}")
        
        return "\n".join(lines)

class APIMetricsMiddleware(BaseHTTPMiddleware):
    """Middleware pour collecter les métriques API"""
    
    def __init__(self, app, metrics_collector: MetricsCollector):
        super().__init__(app)
        self.metrics = metrics_collector
        self.active_requests = 0
    
    async def dispatch(self, request: Request, call_next: Callable) -> Response:
        """Traiter la requête avec collecte de métriques"""
        start_time = time.time()
        self.active_requests += 1
        
        # Métriques de début de requête
        self.metrics.increment_counter(
            "api_requests_total",
            labels={
                "method": request.method,
                "endpoint": self._normalize_endpoint(request.url.path)
            }
        )
        
        self.metrics.set_gauge("api_active_requests", self.active_requests)
        
        try:
            # Traiter la requête
            response = await call_next(request)
            
            # Calculer la durée
            duration = time.time() - start_time
            
            # Métriques de fin de requête
            self._record_response_metrics(request, response, duration)
            
            return response
            
        except Exception as e:
            # Métriques d'erreur
            duration = time.time() - start_time
            self._record_error_metrics(request, e, duration)
            raise
            
        finally:
            self.active_requests -= 1
            self.metrics.set_gauge("api_active_requests", self.active_requests)
    
    def _record_response_metrics(self, request: Request, response: Response, duration: float):
        """Enregistrer les métriques de réponse"""
        endpoint = self._normalize_endpoint(request.url.path)
        status_class = f"{response.status_code // 100}xx"
        
        labels = {
            "method": request.method,
            "endpoint": endpoint,
            "status_code": str(response.status_code),
            "status_class": status_class
        }
        
        # Durée de réponse
        self.metrics.record_timer("api_request_duration", duration, labels)
        
        # Compteur de réponses par statut
        self.metrics.increment_counter("api_responses_total", labels=labels)
        
        # Taille de la réponse
        content_length = response.headers.get("content-length")
        if content_length:
            self.metrics.record_histogram(
                "api_response_size_bytes",
                float(content_length),
                labels
            )
        
        # Métriques spécifiques aux erreurs
        if response.status_code >= 400:
            self.metrics.increment_counter(
                "api_errors_total",
                labels={
                    "method": request.method,
                    "endpoint": endpoint,
                    "error_type": self._classify_error(response.status_code)
                }
            )
    
    def _record_error_metrics(self, request: Request, exception: Exception, duration: float):
        """Enregistrer les métriques d'erreur"""
        endpoint = self._normalize_endpoint(request.url.path)
        
        labels = {
            "method": request.method,
            "endpoint": endpoint,
            "exception_type": type(exception).__name__
        }
        
        self.metrics.increment_counter("api_exceptions_total", labels=labels)
        self.metrics.record_timer("api_request_duration", duration, labels)
    
    def _normalize_endpoint(self, path: str) -> str:
        """Normaliser le chemin d'endpoint pour les métriques"""
        # Remplacer les IDs par des placeholders
        import re
        
        # UUID pattern
        path = re.sub(r'/[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}', '/{id}', path)
        
        # Numeric IDs
        path = re.sub(r'/\d+', '/{id}', path)
        
        return path
    
    def _classify_error(self, status_code: int) -> str:
        """Classifier le type d'erreur"""
        if status_code == 400:
            return "bad_request"
        elif status_code == 401:
            return "unauthorized"
        elif status_code == 403:
            return "forbidden"
        elif status_code == 404:
            return "not_found"
        elif status_code == 429:
            return "rate_limited"
        elif 400 <= status_code < 500:
            return "client_error"
        elif 500 <= status_code < 600:
            return "server_error"
        else:
            return "unknown"

class HealthChecker:
    """Vérificateur de santé de l'API"""
    
    def __init__(self, metrics_collector: MetricsCollector):
        self.metrics = metrics_collector
        self.checks = {}
        self.register_default_checks()
    
    def register_check(self, name: str, check_func: Callable[[], bool], critical: bool = False):
        """Enregistrer une vérification de santé"""
        self.checks[name] = {
            "func": check_func,
            "critical": critical,
            "last_result": None,
            "last_check": None
        }
    
    def register_default_checks(self):
        """Enregistrer les vérifications par défaut"""
        self.register_check("database", self._check_database, critical=True)
        self.register_check("redis", self._check_redis, critical=True)
        self.register_check("external_apis", self._check_external_apis, critical=False)
        self.register_check("disk_space", self._check_disk_space, critical=False)
        self.register_check("memory_usage", self._check_memory_usage, critical=False)
    
    async def run_health_checks(self) -> Dict[str, Any]:
        """Exécuter toutes les vérifications de santé"""
        results = {
            "status": "healthy",
            "timestamp": datetime.utcnow().isoformat(),
            "checks": {},
            "metrics": self.metrics.get_metrics_summary()
        }
        
        overall_healthy = True
        
        for name, check_info in self.checks.items():
            try:
                start_time = time.time()
                is_healthy = await self._run_check(check_info["func"])
                duration = time.time() - start_time
                
                check_result = {
                    "status": "healthy" if is_healthy else "unhealthy",
                    "critical": check_info["critical"],
                    "duration_ms": round(duration * 1000, 2),
                    "last_check": datetime.utcnow().isoformat()
                }
                
                # Mettre à jour les informations de vérification
                check_info["last_result"] = is_healthy
                check_info["last_check"] = datetime.utcnow()
                
                # Enregistrer les métriques
                self.metrics.record_timer(f"health_check_{name}", duration)
                self.metrics.set_gauge(
                    f"health_check_{name}_status",
                    1.0 if is_healthy else 0.0
                )
                
                if not is_healthy and check_info["critical"]:
                    overall_healthy = False
                
            except Exception as e:
                check_result = {
                    "status": "error",
                    "critical": check_info["critical"],
                    "error": str(e),
                    "last_check": datetime.utcnow().isoformat()
                }
                
                if check_info["critical"]:
                    overall_healthy = False
            
            results["checks"][name] = check_result
        
        results["status"] = "healthy" if overall_healthy else "unhealthy"
        return results
    
    async def _run_check(self, check_func: Callable) -> bool:
        """Exécuter une vérification individuelle"""
        if asyncio.iscoroutinefunction(check_func):
            return await check_func()
        else:
            return check_func()
    
    async def _check_database(self) -> bool:
        """Vérifier la connexion à la base de données"""
        try:
            # Ici, vous feriez une requête simple à la base de données
            # from app.database import get_db_session
            # async with get_db_session() as session:
            #     await session.execute("SELECT 1")
            return True
        except Exception:
            return False
    
    async def _check_redis(self) -> bool:
        """Vérifier la connexion à Redis"""
        try:
            # Ici, vous feriez un ping à Redis
            # from app.cache import get_redis
            # redis_client = await get_redis()
            # await redis_client.ping()
            return True
        except Exception:
            return False
    
    async def _check_external_apis(self) -> bool:
        """Vérifier les APIs externes"""
        try:
            # Vérifier les services externes (OpenAI, Firebase, etc.)
            return True
        except Exception:
            return False
    
    def _check_disk_space(self) -> bool:
        """Vérifier l'espace disque"""
        try:
            import shutil
            total, used, free = shutil.disk_usage("/")
            free_percent = (free / total) * 100
            return free_percent > 10  # Au moins 10% d'espace libre
        except Exception:
            return False
    
    def _check_memory_usage(self) -> bool:
        """Vérifier l'utilisation mémoire"""
        try:
            import psutil
            memory = psutil.virtual_memory()
            return memory.percent < 90  # Moins de 90% d'utilisation
        except Exception:
            return False

# Instances globales
metrics_collector = MetricsCollector()
health_checker = HealthChecker(metrics_collector)

# Décorateur pour mesurer les performances
def measure_performance(metric_name: str, labels: Dict[str, str] = None):
    """Décorateur pour mesurer les performances d'une fonction"""
    def decorator(func):
        @wraps(func)
        async def wrapper(*args, **kwargs):
            start_time = time.time()
            try:
                result = await func(*args, **kwargs)
                duration = time.time() - start_time
                metrics_collector.record_timer(metric_name, duration, labels)
                return result
            except Exception as e:
                duration = time.time() - start_time
                error_labels = (labels or {}).copy()
                error_labels["error"] = type(e).__name__
                metrics_collector.record_timer(f"{metric_name}_error", duration, error_labels)
                raise
        return wrapper
    return decorator
```

## Ressources et Références

### Documentation Officielle
1. [REST API Design Guide](https://restfulapi.net/) - Guide complet du design REST
2. [OpenAPI Specification](https://swagger.io/specification/) - Spécification OpenAPI 3.0
3. [HTTP Status Codes](https://httpstatuses.com/) - Guide des codes de statut HTTP
4. [API Design Patterns](https://microservice-api-patterns.org/) - Patterns de design d'API

### Standards et Bonnes Pratiques
- RFC 7231 (HTTP/1.1 Semantics)
- RFC 6585 (Additional HTTP Status Codes)
- JSON:API Specification
- Google API Design Guide

### Outils et Ressources
- **Documentation** : Swagger/OpenAPI, ReDoc, Postman
- **Testing** : Insomnia, Postman, curl
- **Monitoring** : Prometheus, Grafana, DataDog
- **Rate Limiting** : Redis, Nginx, CloudFlare

### Bonnes Pratiques
- **URLs** : Cohérentes, prévisibles, hiérarchiques
- **Méthodes HTTP** : Utilisation sémantique correcte
- **Versioning** : Stratégie claire, rétrocompatibilité
- **Erreurs** : Messages informatifs, codes standardisés
- **Documentation** : Interactive, complète, à jour
- **Performance** : Monitoring continu, optimisation proactive

Cette documentation de design d'API complète fournit tous les éléments nécessaires pour concevoir, implémenter et maintenir une API REST moderne et robuste pour Brawl Anything, de la conception initiale au monitoring en production.

