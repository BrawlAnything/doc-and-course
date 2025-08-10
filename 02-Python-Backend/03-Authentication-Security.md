# Authentification et Sécurité pour Brawl Anything

**Auteur:** Manus AI  
**Date:** 8 janvier 2025  
**Niveau:** Avancé  
**Durée estimée:** 40 minutes (version courte) / 6-8 heures (version complète)  
**Prérequis:** FastAPI, SQLAlchemy, concepts de sécurité web, cryptographie de base

## Table des matières

1. [Introduction](#introduction)
2. [Version Courte - Sécurité Rapide](#version-courte---sécurité-rapide)
3. [Cours Complet](#cours-complet)
   - [3.1 Architecture de Sécurité](#31-architecture-de-sécurité)
   - [3.2 Authentification JWT et OAuth2](#32-authentification-jwt-et-oauth2)
   - [3.3 Gestion des Rôles et Permissions](#33-gestion-des-rôles-et-permissions)
   - [3.4 Protection API et Sécurité Web](#34-protection-api-et-sécurité-web)
   - [3.5 Chiffrement et Hachage](#35-chiffrement-et-hachage)
   - [3.6 Audit et Logging Sécurisé](#36-audit-et-logging-sécurisé)
4. [Ressources et Références](#ressources-et-références)

## Introduction

La sécurité de Brawl Anything repose sur une architecture multicouche qui protège les données utilisateur, sécurise les communications, et prévient les attaques courantes. Cette approche intègre l'authentification moderne avec JWT et OAuth2, un système de permissions granulaire, des protections contre les vulnérabilités OWASP, et un audit complet des actions sensibles. L'objectif est de maintenir la confiance des joueurs tout en offrant une expérience fluide et sécurisée.

### Objectifs d'apprentissage

À la fin de ce chapitre, vous serez capable de :
- Implémenter une authentification JWT robuste avec rotation des tokens
- Configurer OAuth2 pour l'intégration avec des providers externes
- Créer un système de permissions basé sur les rôles (RBAC)
- Protéger l'API contre les attaques courantes (CSRF, XSS, injection)
- Chiffrer les données sensibles et gérer les secrets
- Mettre en place un système d'audit et de logging sécurisé

### Contexte dans Brawl Anything

La sécurité de Brawl Anything doit protéger plusieurs types de données critiques : comptes utilisateur avec informations personnelles, personnages générés par IA avec valeur économique, historique des combats pour l'intégrité compétitive, intégrations avec services externes (Firebase, Nakama), transactions et achats in-app. L'architecture doit également supporter l'authentification mobile, les sessions multiples, et la conformité RGPD.

## Version Courte - Sécurité Rapide

### Résumé Exécutif

L'authentification Brawl Anything utilise JWT avec refresh tokens, OAuth2 pour les providers externes, RBAC pour les permissions, middleware de sécurité pour la protection API, et bcrypt pour le hachage des mots de passe. Les tokens ont une durée de vie courte avec rotation automatique.

### Setup Rapide

1. **Installation des dépendances**
   ```bash
   pip install python-jose[cryptography] passlib[bcrypt] python-multipart
   ```

2. **Configuration de base**
   ```python
   # app/config/security.py
   from passlib.context import CryptContext
   from jose import JWTError, jwt
   from datetime import datetime, timedelta
   import secrets
   
   # Configuration du hachage
   pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")
   
   # Configuration JWT
   SECRET_KEY = secrets.token_urlsafe(32)
   ALGORITHM = "HS256"
   ACCESS_TOKEN_EXPIRE_MINUTES = 30
   REFRESH_TOKEN_EXPIRE_DAYS = 7
   
   def verify_password(plain_password: str, hashed_password: str) -> bool:
       return pwd_context.verify(plain_password, hashed_password)
   
   def get_password_hash(password: str) -> str:
       return pwd_context.hash(password)
   
   def create_access_token(data: dict, expires_delta: timedelta = None):
       to_encode = data.copy()
       if expires_delta:
           expire = datetime.utcnow() + expires_delta
       else:
           expire = datetime.utcnow() + timedelta(minutes=15)
       to_encode.update({"exp": expire})
       return jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)
   ```

3. **Middleware d'authentification**
   ```python
   # app/middleware/auth.py
   from fastapi import HTTPException, status, Depends
   from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
   from jose import JWTError, jwt
   
   security = HTTPBearer()
   
   async def get_current_user(credentials: HTTPAuthorizationCredentials = Depends(security)):
       credentials_exception = HTTPException(
           status_code=status.HTTP_401_UNAUTHORIZED,
           detail="Could not validate credentials",
           headers={"WWW-Authenticate": "Bearer"},
       )
       
       try:
           payload = jwt.decode(credentials.credentials, SECRET_KEY, algorithms=[ALGORITHM])
           user_id: str = payload.get("sub")
           if user_id is None:
               raise credentials_exception
       except JWTError:
           raise credentials_exception
       
       # Récupérer l'utilisateur depuis la base de données
       # user = await get_user_by_id(user_id)
       # if user is None:
       #     raise credentials_exception
       
       return user_id
   ```

4. **Endpoints d'authentification**
   ```python
   # app/api/auth.py
   from fastapi import APIRouter, Depends, HTTPException, status
   from fastapi.security import OAuth2PasswordRequestForm
   
   router = APIRouter(prefix="/auth", tags=["authentication"])
   
   @router.post("/login")
   async def login(form_data: OAuth2PasswordRequestForm = Depends()):
       # Vérifier les identifiants
       user = await authenticate_user(form_data.username, form_data.password)
       if not user:
           raise HTTPException(
               status_code=status.HTTP_401_UNAUTHORIZED,
               detail="Incorrect username or password",
               headers={"WWW-Authenticate": "Bearer"},
           )
       
       # Créer les tokens
       access_token_expires = timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES)
       access_token = create_access_token(
           data={"sub": str(user.id)}, expires_delta=access_token_expires
       )
       
       return {
           "access_token": access_token,
           "token_type": "bearer",
           "expires_in": ACCESS_TOKEN_EXPIRE_MINUTES * 60
       }
   
   @router.post("/register")
   async def register(user_data: UserCreate):
       # Vérifier si l'utilisateur existe
       existing_user = await get_user_by_email(user_data.email)
       if existing_user:
           raise HTTPException(
               status_code=status.HTTP_400_BAD_REQUEST,
               detail="Email already registered"
           )
       
       # Créer l'utilisateur
       hashed_password = get_password_hash(user_data.password)
       user = await create_user(user_data, hashed_password)
       
       return {"message": "User created successfully", "user_id": str(user.id)}
   ```

5. **Protection des endpoints**
   ```python
   # app/api/users.py
   from fastapi import APIRouter, Depends
   
   router = APIRouter(prefix="/users", tags=["users"])
   
   @router.get("/me")
   async def get_current_user_info(current_user_id: str = Depends(get_current_user)):
       user = await get_user_by_id(current_user_id)
       return user
   
   @router.put("/me")
   async def update_current_user(
       user_update: UserUpdate,
       current_user_id: str = Depends(get_current_user)
   ):
       updated_user = await update_user(current_user_id, user_update)
       return updated_user
   ```

### Navigation vers Version Complète

Pour une implémentation complète :
- [Architecture](#31-architecture-de-sécurité) pour la conception sécurisée
- [JWT/OAuth2](#32-authentification-jwt-et-oauth2) pour l'authentification avancée
- [Permissions](#33-gestion-des-rôles-et-permissions) pour le contrôle d'accès
- [Protection API](#34-protection-api-et-sécurité-web) pour la sécurité web
- [Chiffrement](#35-chiffrement-et-hachage) pour la protection des données
- [Audit](#36-audit-et-logging-sécurisé) pour la traçabilité


## Cours Complet

### 3.1 Architecture de Sécurité

L'architecture de sécurité de Brawl Anything suit le principe de défense en profondeur avec plusieurs couches de protection qui se complètent. Cette approche multicouche garantit qu'une faille dans une couche ne compromet pas l'ensemble du système.

#### Modèle de Sécurité Multicouche

```python
# app/config/security_config.py
from typing import Dict, List, Optional
from enum import Enum
from dataclasses import dataclass
from datetime import timedelta
import secrets
import os

class SecurityLevel(Enum):
    """Niveaux de sécurité"""
    LOW = "low"
    MEDIUM = "medium"
    HIGH = "high"
    CRITICAL = "critical"

class AuthenticationMethod(Enum):
    """Méthodes d'authentification"""
    PASSWORD = "password"
    OAUTH2_GOOGLE = "oauth2_google"
    OAUTH2_FACEBOOK = "oauth2_facebook"
    OAUTH2_APPLE = "oauth2_apple"
    ANONYMOUS = "anonymous"
    API_KEY = "api_key"

@dataclass
class SecurityPolicy:
    """Politique de sécurité"""
    password_min_length: int = 8
    password_require_uppercase: bool = True
    password_require_lowercase: bool = True
    password_require_numbers: bool = True
    password_require_symbols: bool = True
    password_max_age_days: int = 90
    
    # Tokens
    access_token_expire_minutes: int = 30
    refresh_token_expire_days: int = 7
    api_key_expire_days: int = 365
    
    # Sessions
    max_concurrent_sessions: int = 5
    session_timeout_minutes: int = 60
    
    # Rate limiting
    login_attempts_per_minute: int = 5
    api_requests_per_minute: int = 100
    
    # Account security
    account_lockout_attempts: int = 5
    account_lockout_duration_minutes: int = 30
    
    # Two-factor authentication
    require_2fa_for_admin: bool = True
    require_2fa_for_high_value: bool = True

class SecurityConfiguration:
    """Configuration centralisée de la sécurité"""
    
    def __init__(self):
        self.environment = os.getenv("ENVIRONMENT", "development")
        self.debug = os.getenv("DEBUG", "false").lower() == "true"
        
        # Secrets et clés
        self.secret_key = self._get_secret_key()
        self.jwt_secret_key = self._get_jwt_secret_key()
        self.encryption_key = self._get_encryption_key()
        
        # Algorithmes
        self.jwt_algorithm = "HS256"
        self.password_hash_algorithm = "bcrypt"
        self.encryption_algorithm = "AES-256-GCM"
        
        # Politiques par environnement
        self.policies = self._get_security_policies()
        
        # Configuration CORS
        self.cors_origins = self._get_cors_origins()
        
        # Headers de sécurité
        self.security_headers = self._get_security_headers()
    
    def _get_secret_key(self) -> str:
        """Obtenir la clé secrète principale"""
        key = os.getenv("SECRET_KEY")
        if not key:
            if self.environment == "production":
                raise ValueError("SECRET_KEY must be set in production")
            key = secrets.token_urlsafe(32)
        return key
    
    def _get_jwt_secret_key(self) -> str:
        """Obtenir la clé secrète JWT"""
        key = os.getenv("JWT_SECRET_KEY")
        if not key:
            if self.environment == "production":
                raise ValueError("JWT_SECRET_KEY must be set in production")
            key = secrets.token_urlsafe(32)
        return key
    
    def _get_encryption_key(self) -> bytes:
        """Obtenir la clé de chiffrement"""
        key = os.getenv("ENCRYPTION_KEY")
        if not key:
            if self.environment == "production":
                raise ValueError("ENCRYPTION_KEY must be set in production")
            key = secrets.token_urlsafe(32)
        return key.encode()[:32]  # AES-256 nécessite 32 bytes
    
    def _get_security_policies(self) -> Dict[str, SecurityPolicy]:
        """Obtenir les politiques de sécurité par environnement"""
        policies = {
            "development": SecurityPolicy(
                password_min_length=6,
                password_require_symbols=False,
                access_token_expire_minutes=60,
                login_attempts_per_minute=10,
                require_2fa_for_admin=False
            ),
            "staging": SecurityPolicy(
                password_min_length=8,
                access_token_expire_minutes=30,
                login_attempts_per_minute=7
            ),
            "production": SecurityPolicy(
                password_min_length=12,
                password_require_symbols=True,
                access_token_expire_minutes=15,
                login_attempts_per_minute=3,
                require_2fa_for_admin=True,
                require_2fa_for_high_value=True
            )
        }
        return policies.get(self.environment, policies["production"])
    
    def _get_cors_origins(self) -> List[str]:
        """Obtenir les origines CORS autorisées"""
        if self.environment == "development":
            return ["http://localhost:3000", "http://localhost:8080"]
        elif self.environment == "staging":
            return ["https://staging.brawlanything.com"]
        else:
            return ["https://brawlanything.com", "https://www.brawlanything.com"]
    
    def _get_security_headers(self) -> Dict[str, str]:
        """Obtenir les headers de sécurité"""
        return {
            "X-Content-Type-Options": "nosniff",
            "X-Frame-Options": "DENY",
            "X-XSS-Protection": "1; mode=block",
            "Strict-Transport-Security": "max-age=31536000; includeSubDomains",
            "Content-Security-Policy": (
                "default-src 'self'; "
                "script-src 'self' 'unsafe-inline' https://apis.google.com; "
                "style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; "
                "font-src 'self' https://fonts.gstatic.com; "
                "img-src 'self' data: https:; "
                "connect-src 'self' https://api.brawlanything.com"
            ),
            "Referrer-Policy": "strict-origin-when-cross-origin",
            "Permissions-Policy": (
                "geolocation=(), microphone=(), camera=(), "
                "payment=(), usb=(), magnetometer=(), gyroscope=()"
            )
        }
    
    def get_policy(self) -> SecurityPolicy:
        """Obtenir la politique de sécurité actuelle"""
        return self.policies

# Instance globale de configuration
security_config = SecurityConfiguration()

# Gestionnaire de secrets
class SecretManager:
    """Gestionnaire centralisé des secrets"""
    
    def __init__(self):
        self.secrets_cache = {}
        self.cache_ttl = timedelta(minutes=5)
    
    def get_secret(self, key: str, default: Optional[str] = None) -> Optional[str]:
        """Récupérer un secret"""
        # Vérifier le cache
        if key in self.secrets_cache:
            secret, timestamp = self.secrets_cache[key]
            if datetime.utcnow() - timestamp < self.cache_ttl:
                return secret
        
        # Récupérer depuis l'environnement
        secret = os.getenv(key, default)
        
        # Mettre en cache
        if secret:
            self.secrets_cache[key] = (secret, datetime.utcnow())
        
        return secret
    
    def rotate_secret(self, key: str, new_value: str):
        """Faire la rotation d'un secret"""
        os.environ[key] = new_value
        if key in self.secrets_cache:
            del self.secrets_cache[key]
    
    def clear_cache(self):
        """Vider le cache des secrets"""
        self.secrets_cache.clear()

secret_manager = SecretManager()

# Validation de la configuration de sécurité
class SecurityValidator:
    """Validateur de configuration de sécurité"""
    
    @staticmethod
    def validate_password_policy(policy: SecurityPolicy) -> List[str]:
        """Valider la politique de mots de passe"""
        issues = []
        
        if policy.password_min_length < 8:
            issues.append("La longueur minimale du mot de passe devrait être d'au moins 8 caractères")
        
        if not policy.password_require_uppercase:
            issues.append("Les majuscules devraient être requises pour les mots de passe")
        
        if not policy.password_require_numbers:
            issues.append("Les chiffres devraient être requis pour les mots de passe")
        
        if policy.access_token_expire_minutes > 60:
            issues.append("La durée de vie des tokens d'accès ne devrait pas dépasser 60 minutes")
        
        return issues
    
    @staticmethod
    def validate_environment_security() -> List[str]:
        """Valider la sécurité de l'environnement"""
        issues = []
        
        if security_config.environment == "production":
            required_vars = [
                "SECRET_KEY", "JWT_SECRET_KEY", "ENCRYPTION_KEY",
                "DATABASE_URL", "REDIS_URL"
            ]
            
            for var in required_vars:
                if not os.getenv(var):
                    issues.append(f"Variable d'environnement manquante en production: {var}")
            
            if security_config.debug:
                issues.append("Le mode debug ne devrait pas être activé en production")
        
        return issues
    
    @staticmethod
    def validate_cors_configuration() -> List[str]:
        """Valider la configuration CORS"""
        issues = []
        
        if security_config.environment == "production":
            for origin in security_config.cors_origins:
                if not origin.startswith("https://"):
                    issues.append(f"Origine CORS non sécurisée en production: {origin}")
        
        return issues

# Audit de sécurité automatique
class SecurityAuditor:
    """Auditeur de sécurité automatique"""
    
    def __init__(self):
        self.validator = SecurityValidator()
    
    async def run_security_audit(self) -> Dict[str, List[str]]:
        """Exécuter un audit de sécurité complet"""
        audit_results = {
            "password_policy": [],
            "environment": [],
            "cors": [],
            "dependencies": [],
            "certificates": []
        }
        
        # Valider la politique de mots de passe
        policy = security_config.get_policy()
        audit_results["password_policy"] = self.validator.validate_password_policy(policy)
        
        # Valider l'environnement
        audit_results["environment"] = self.validator.validate_environment_security()
        
        # Valider CORS
        audit_results["cors"] = self.validator.validate_cors_configuration()
        
        # Vérifier les dépendances vulnérables
        audit_results["dependencies"] = await self._check_vulnerable_dependencies()
        
        # Vérifier les certificats SSL
        audit_results["certificates"] = await self._check_ssl_certificates()
        
        return audit_results
    
    async def _check_vulnerable_dependencies(self) -> List[str]:
        """Vérifier les dépendances vulnérables"""
        # Intégration avec des outils comme safety ou snyk
        vulnerabilities = []
        
        try:
            import subprocess
            result = subprocess.run(
                ["safety", "check", "--json"],
                capture_output=True,
                text=True,
                timeout=30
            )
            
            if result.returncode != 0:
                import json
                vulns = json.loads(result.stdout)
                for vuln in vulns:
                    vulnerabilities.append(
                        f"Vulnérabilité dans {vuln['package']}: {vuln['vulnerability']}"
                    )
        except Exception as e:
            vulnerabilities.append(f"Erreur lors de la vérification des dépendances: {e}")
        
        return vulnerabilities
    
    async def _check_ssl_certificates(self) -> List[str]:
        """Vérifier les certificats SSL"""
        issues = []
        
        if security_config.environment == "production":
            # Vérifier l'expiration des certificats
            try:
                import ssl
                import socket
                from datetime import datetime
                
                hostname = "api.brawlanything.com"
                context = ssl.create_default_context()
                
                with socket.create_connection((hostname, 443), timeout=10) as sock:
                    with context.wrap_socket(sock, server_hostname=hostname) as ssock:
                        cert = ssock.getpeercert()
                        
                        # Vérifier l'expiration
                        not_after = datetime.strptime(cert['notAfter'], '%b %d %H:%M:%S %Y %Z')
                        days_until_expiry = (not_after - datetime.utcnow()).days
                        
                        if days_until_expiry < 30:
                            issues.append(f"Certificat SSL expire dans {days_until_expiry} jours")
                        
            except Exception as e:
                issues.append(f"Erreur lors de la vérification du certificat SSL: {e}")
        
        return issues

# Métriques de sécurité
class SecurityMetrics:
    """Collecteur de métriques de sécurité"""
    
    def __init__(self):
        self.failed_login_attempts = 0
        self.successful_logins = 0
        self.blocked_requests = 0
        self.security_events = []
    
    def record_failed_login(self, username: str, ip_address: str):
        """Enregistrer une tentative de connexion échouée"""
        self.failed_login_attempts += 1
        self.security_events.append({
            "type": "failed_login",
            "username": username,
            "ip_address": ip_address,
            "timestamp": datetime.utcnow()
        })
    
    def record_successful_login(self, user_id: str, ip_address: str):
        """Enregistrer une connexion réussie"""
        self.successful_logins += 1
        self.security_events.append({
            "type": "successful_login",
            "user_id": user_id,
            "ip_address": ip_address,
            "timestamp": datetime.utcnow()
        })
    
    def record_blocked_request(self, ip_address: str, reason: str):
        """Enregistrer une requête bloquée"""
        self.blocked_requests += 1
        self.security_events.append({
            "type": "blocked_request",
            "ip_address": ip_address,
            "reason": reason,
            "timestamp": datetime.utcnow()
        })
    
    def get_security_summary(self) -> Dict[str, Any]:
        """Obtenir un résumé des métriques de sécurité"""
        total_login_attempts = self.failed_login_attempts + self.successful_logins
        success_rate = (
            self.successful_logins / total_login_attempts * 100
            if total_login_attempts > 0 else 0
        )
        
        return {
            "total_login_attempts": total_login_attempts,
            "successful_logins": self.successful_logins,
            "failed_login_attempts": self.failed_login_attempts,
            "login_success_rate": round(success_rate, 2),
            "blocked_requests": self.blocked_requests,
            "recent_events": self.security_events[-10:]  # 10 derniers événements
        }

# Instance globale des métriques
security_metrics = SecurityMetrics()
```

#### Middleware de Sécurité Centralisé

```python
# app/middleware/security_middleware.py
from fastapi import Request, Response, HTTPException, status
from fastapi.middleware.base import BaseHTTPMiddleware
from starlette.responses import JSONResponse
import time
import asyncio
from typing import Dict, Set
from collections import defaultdict, deque
from datetime import datetime, timedelta
import ipaddress
import re

from app.config.security_config import security_config, security_metrics

class SecurityMiddleware(BaseHTTPMiddleware):
    """Middleware de sécurité centralisé"""
    
    def __init__(self, app):
        super().__init__(app)
        self.rate_limiters = defaultdict(lambda: deque())
        self.blocked_ips: Set[str] = set()
        self.suspicious_patterns = [
            r'(?i)(union|select|insert|delete|drop|create|alter)',  # SQL injection
            r'(?i)(<script|javascript:|vbscript:|onload=|onerror=)',  # XSS
            r'(?i)(\.\.\/|\.\.\\)',  # Path traversal
            r'(?i)(eval\(|exec\(|system\()',  # Code injection
        ]
        self.compiled_patterns = [re.compile(pattern) for pattern in self.suspicious_patterns]
    
    async def dispatch(self, request: Request, call_next):
        """Traiter la requête avec les vérifications de sécurité"""
        start_time = time.time()
        
        try:
            # Vérifications de sécurité pré-traitement
            await self._check_ip_reputation(request)
            await self._check_rate_limiting(request)
            await self._check_malicious_patterns(request)
            await self._validate_request_size(request)
            
            # Traiter la requête
            response = await call_next(request)
            
            # Ajouter les headers de sécurité
            self._add_security_headers(response)
            
            # Enregistrer les métriques
            processing_time = time.time() - start_time
            await self._record_request_metrics(request, response, processing_time)
            
            return response
            
        except HTTPException as e:
            # Enregistrer les tentatives malveillantes
            await self._record_security_event(request, e.detail)
            raise
        except Exception as e:
            # Enregistrer les erreurs inattendues
            await self._record_security_event(request, f"Unexpected error: {str(e)}")
            raise HTTPException(
                status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
                detail="Internal server error"
            )
    
    async def _check_ip_reputation(self, request: Request):
        """Vérifier la réputation de l'IP"""
        client_ip = self._get_client_ip(request)
        
        # Vérifier si l'IP est bloquée
        if client_ip in self.blocked_ips:
            security_metrics.record_blocked_request(client_ip, "IP blocked")
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail="Access denied"
            )
        
        # Vérifier les plages d'IP privées en production
        if security_config.environment == "production":
            try:
                ip_obj = ipaddress.ip_address(client_ip)
                if ip_obj.is_private:
                    security_metrics.record_blocked_request(client_ip, "Private IP in production")
                    raise HTTPException(
                        status_code=status.HTTP_403_FORBIDDEN,
                        detail="Access denied"
                    )
            except ValueError:
                pass  # IP invalide, sera gérée ailleurs
    
    async def _check_rate_limiting(self, request: Request):
        """Vérifier les limites de taux"""
        client_ip = self._get_client_ip(request)
        current_time = datetime.utcnow()
        
        # Nettoyer les anciennes entrées
        cutoff_time = current_time - timedelta(minutes=1)
        rate_limiter = self.rate_limiters[client_ip]
        
        while rate_limiter and rate_limiter[0] < cutoff_time:
            rate_limiter.popleft()
        
        # Vérifier la limite
        policy = security_config.get_policy()
        if len(rate_limiter) >= policy.api_requests_per_minute:
            security_metrics.record_blocked_request(client_ip, "Rate limit exceeded")
            raise HTTPException(
                status_code=status.HTTP_429_TOO_MANY_REQUESTS,
                detail="Rate limit exceeded"
            )
        
        # Ajouter la requête actuelle
        rate_limiter.append(current_time)
    
    async def _check_malicious_patterns(self, request: Request):
        """Vérifier les patterns malveillants"""
        # Vérifier l'URL
        url_path = str(request.url.path)
        query_params = str(request.url.query)
        
        for pattern in self.compiled_patterns:
            if pattern.search(url_path) or pattern.search(query_params):
                client_ip = self._get_client_ip(request)
                security_metrics.record_blocked_request(client_ip, "Malicious pattern detected")
                raise HTTPException(
                    status_code=status.HTTP_400_BAD_REQUEST,
                    detail="Invalid request"
                )
        
        # Vérifier les headers
        for header_name, header_value in request.headers.items():
            for pattern in self.compiled_patterns:
                if pattern.search(header_value):
                    client_ip = self._get_client_ip(request)
                    security_metrics.record_blocked_request(client_ip, "Malicious header detected")
                    raise HTTPException(
                        status_code=status.HTTP_400_BAD_REQUEST,
                        detail="Invalid request"
                    )
    
    async def _validate_request_size(self, request: Request):
        """Valider la taille de la requête"""
        content_length = request.headers.get("content-length")
        if content_length:
            try:
                size = int(content_length)
                max_size = 10 * 1024 * 1024  # 10 MB
                
                if size > max_size:
                    client_ip = self._get_client_ip(request)
                    security_metrics.record_blocked_request(client_ip, "Request too large")
                    raise HTTPException(
                        status_code=status.HTTP_413_REQUEST_ENTITY_TOO_LARGE,
                        detail="Request too large"
                    )
            except ValueError:
                pass
    
    def _add_security_headers(self, response: Response):
        """Ajouter les headers de sécurité"""
        for header, value in security_config.security_headers.items():
            response.headers[header] = value
    
    def _get_client_ip(self, request: Request) -> str:
        """Obtenir l'IP du client"""
        # Vérifier les headers de proxy
        forwarded_for = request.headers.get("X-Forwarded-For")
        if forwarded_for:
            return forwarded_for.split(",")[0].strip()
        
        real_ip = request.headers.get("X-Real-IP")
        if real_ip:
            return real_ip
        
        return request.client.host if request.client else "unknown"
    
    async def _record_request_metrics(self, request: Request, response: Response, processing_time: float):
        """Enregistrer les métriques de requête"""
        # Ici, vous pourriez intégrer avec Prometheus, StatsD, etc.
        pass
    
    async def _record_security_event(self, request: Request, detail: str):
        """Enregistrer un événement de sécurité"""
        client_ip = self._get_client_ip(request)
        
        # Enregistrer dans les logs de sécurité
        security_event = {
            "timestamp": datetime.utcnow(),
            "ip_address": client_ip,
            "user_agent": request.headers.get("User-Agent", ""),
            "path": str(request.url.path),
            "method": request.method,
            "detail": detail
        }
        
        # Ici, vous pourriez envoyer vers un SIEM ou un service de logging
        print(f"Security Event: {security_event}")

class CSRFProtectionMiddleware(BaseHTTPMiddleware):
    """Middleware de protection CSRF"""
    
    def __init__(self, app):
        super().__init__(app)
        self.safe_methods = {"GET", "HEAD", "OPTIONS", "TRACE"}
    
    async def dispatch(self, request: Request, call_next):
        """Vérifier la protection CSRF"""
        if request.method not in self.safe_methods:
            # Vérifier le token CSRF pour les méthodes non-sûres
            csrf_token = request.headers.get("X-CSRF-Token")
            origin = request.headers.get("Origin")
            referer = request.headers.get("Referer")
            
            # Vérifier l'origine
            if origin:
                allowed_origins = security_config.cors_origins
                if origin not in allowed_origins:
                    raise HTTPException(
                        status_code=status.HTTP_403_FORBIDDEN,
                        detail="CSRF protection: Invalid origin"
                    )
            
            # Pour les API, vérifier le header personnalisé
            if not csrf_token and request.url.path.startswith("/api/"):
                api_key = request.headers.get("X-API-Key")
                if not api_key:
                    raise HTTPException(
                        status_code=status.HTTP_403_FORBIDDEN,
                        detail="CSRF protection: Missing CSRF token or API key"
                    )
        
        return await call_next(request)
```

Cette architecture de sécurité multicouche pour Brawl Anything fournit une protection robuste contre les menaces courantes tout en maintenant la flexibilité nécessaire pour un jeu mobile moderne. La configuration centralisée permet d'adapter les politiques selon l'environnement, tandis que les middleware automatisent la protection sans impact sur les performances.


### 3.2 Authentification JWT et OAuth2

L'authentification de Brawl Anything utilise JWT (JSON Web Tokens) pour les sessions locales et OAuth2 pour l'intégration avec les providers externes. Cette approche hybride offre flexibilité et sécurité tout en supportant l'authentification mobile et web.

#### Implémentation JWT Avancée

```python
# app/auth/jwt_manager.py
from jose import JWTError, jwt
from datetime import datetime, timedelta, timezone
from typing import Optional, Dict, Any, List
from enum import Enum
import secrets
import hashlib
from dataclasses import dataclass

from app.config.security_config import security_config
from app.models.user import User, UserRole

class TokenType(Enum):
    """Types de tokens"""
    ACCESS = "access"
    REFRESH = "refresh"
    EMAIL_VERIFICATION = "email_verification"
    PASSWORD_RESET = "password_reset"
    API_KEY = "api_key"

@dataclass
class TokenPayload:
    """Payload d'un token JWT"""
    user_id: str
    username: str
    email: str
    role: UserRole
    token_type: TokenType
    issued_at: datetime
    expires_at: datetime
    jti: str  # JWT ID unique
    permissions: List[str] = None
    device_id: Optional[str] = None
    session_id: Optional[str] = None

class JWTManager:
    """Gestionnaire JWT avancé avec rotation des clés"""
    
    def __init__(self):
        self.algorithm = security_config.jwt_algorithm
        self.current_key = security_config.jwt_secret_key
        self.previous_keys = []  # Pour la rotation des clés
        self.blacklisted_tokens = set()  # Tokens révoqués
    
    def create_token(
        self,
        user: User,
        token_type: TokenType,
        expires_delta: Optional[timedelta] = None,
        additional_claims: Optional[Dict[str, Any]] = None
    ) -> str:
        """Créer un token JWT"""
        now = datetime.now(timezone.utc)
        
        # Déterminer l'expiration
        if expires_delta:
            expires_at = now + expires_delta
        else:
            expires_at = self._get_default_expiration(token_type)
        
        # Créer le payload
        jti = self._generate_jti()
        payload = {
            "sub": str(user.id),
            "username": user.username,
            "email": user.email,
            "role": user.role.value,
            "token_type": token_type.value,
            "iat": now,
            "exp": expires_at,
            "jti": jti,
            "iss": "brawl-anything-api",
            "aud": "brawl-anything-client"
        }
        
        # Ajouter les permissions
        if hasattr(user, 'get_permissions'):
            payload["permissions"] = user.get_permissions()
        
        # Ajouter les claims supplémentaires
        if additional_claims:
            payload.update(additional_claims)
        
        # Encoder le token
        token = jwt.encode(payload, self.current_key, algorithm=self.algorithm)
        
        return token
    
    def verify_token(self, token: str, expected_type: Optional[TokenType] = None) -> TokenPayload:
        """Vérifier et décoder un token JWT"""
        try:
            # Vérifier si le token est blacklisté
            if token in self.blacklisted_tokens:
                raise JWTError("Token has been revoked")
            
            # Essayer avec la clé actuelle
            payload = self._decode_with_key(token, self.current_key)
            
            if payload is None:
                # Essayer avec les clés précédentes (rotation)
                for old_key in self.previous_keys:
                    payload = self._decode_with_key(token, old_key)
                    if payload:
                        break
            
            if payload is None:
                raise JWTError("Invalid token")
            
            # Vérifier le type de token
            token_type = TokenType(payload.get("token_type"))
            if expected_type and token_type != expected_type:
                raise JWTError(f"Expected {expected_type.value} token, got {token_type.value}")
            
            # Créer l'objet TokenPayload
            return TokenPayload(
                user_id=payload["sub"],
                username=payload["username"],
                email=payload["email"],
                role=UserRole(payload["role"]),
                token_type=token_type,
                issued_at=datetime.fromtimestamp(payload["iat"], tz=timezone.utc),
                expires_at=datetime.fromtimestamp(payload["exp"], tz=timezone.utc),
                jti=payload["jti"],
                permissions=payload.get("permissions", []),
                device_id=payload.get("device_id"),
                session_id=payload.get("session_id")
            )
            
        except JWTError as e:
            raise JWTError(f"Token verification failed: {str(e)}")
    
    def _decode_with_key(self, token: str, key: str) -> Optional[Dict[str, Any]]:
        """Décoder un token avec une clé spécifique"""
        try:
            return jwt.decode(
                token,
                key,
                algorithms=[self.algorithm],
                options={
                    "verify_signature": True,
                    "verify_exp": True,
                    "verify_iat": True,
                    "verify_aud": True,
                    "verify_iss": True
                },
                audience="brawl-anything-client",
                issuer="brawl-anything-api"
            )
        except JWTError:
            return None
    
    def _get_default_expiration(self, token_type: TokenType) -> datetime:
        """Obtenir l'expiration par défaut selon le type"""
        now = datetime.now(timezone.utc)
        policy = security_config.get_policy()
        
        if token_type == TokenType.ACCESS:
            return now + timedelta(minutes=policy.access_token_expire_minutes)
        elif token_type == TokenType.REFRESH:
            return now + timedelta(days=policy.refresh_token_expire_days)
        elif token_type == TokenType.EMAIL_VERIFICATION:
            return now + timedelta(hours=24)
        elif token_type == TokenType.PASSWORD_RESET:
            return now + timedelta(hours=1)
        elif token_type == TokenType.API_KEY:
            return now + timedelta(days=policy.api_key_expire_days)
        else:
            return now + timedelta(minutes=15)
    
    def _generate_jti(self) -> str:
        """Générer un JWT ID unique"""
        return secrets.token_urlsafe(32)
    
    def revoke_token(self, token: str):
        """Révoquer un token"""
        self.blacklisted_tokens.add(token)
    
    def revoke_user_tokens(self, user_id: str):
        """Révoquer tous les tokens d'un utilisateur"""
        # En production, ceci devrait être géré par une base de données
        # ou un cache Redis pour la persistance
        pass
    
    def rotate_signing_key(self, new_key: str):
        """Faire la rotation de la clé de signature"""
        self.previous_keys.append(self.current_key)
        self.current_key = new_key
        
        # Garder seulement les 3 dernières clés
        if len(self.previous_keys) > 3:
            self.previous_keys.pop(0)
    
    def create_token_pair(self, user: User) -> Dict[str, str]:
        """Créer une paire access/refresh token"""
        policy = security_config.get_policy()
        
        access_token = self.create_token(
            user,
            TokenType.ACCESS,
            timedelta(minutes=policy.access_token_expire_minutes)
        )
        
        refresh_token = self.create_token(
            user,
            TokenType.REFRESH,
            timedelta(days=policy.refresh_token_expire_days)
        )
        
        return {
            "access_token": access_token,
            "refresh_token": refresh_token,
            "token_type": "bearer",
            "expires_in": policy.access_token_expire_minutes * 60
        }

# Instance globale du gestionnaire JWT
jwt_manager = JWTManager()

# Gestionnaire OAuth2
class OAuth2Manager:
    """Gestionnaire OAuth2 pour les providers externes"""
    
    def __init__(self):
        self.providers = {
            "google": GoogleOAuth2Provider(),
            "facebook": FacebookOAuth2Provider(),
            "apple": AppleOAuth2Provider()
        }
    
    async def authenticate_with_provider(
        self,
        provider_name: str,
        authorization_code: str,
        redirect_uri: str
    ) -> Dict[str, Any]:
        """Authentifier avec un provider OAuth2"""
        if provider_name not in self.providers:
            raise ValueError(f"Provider {provider_name} not supported")
        
        provider = self.providers[provider_name]
        user_info = await provider.get_user_info(authorization_code, redirect_uri)
        
        return user_info
    
    async def link_account(self, user_id: str, provider_name: str, provider_user_id: str):
        """Lier un compte externe à un utilisateur"""
        # Enregistrer la liaison dans la base de données
        pass

class GoogleOAuth2Provider:
    """Provider OAuth2 pour Google"""
    
    def __init__(self):
        self.client_id = secret_manager.get_secret("GOOGLE_CLIENT_ID")
        self.client_secret = secret_manager.get_secret("GOOGLE_CLIENT_SECRET")
        self.token_url = "https://oauth2.googleapis.com/token"
        self.user_info_url = "https://www.googleapis.com/oauth2/v2/userinfo"
    
    async def get_user_info(self, authorization_code: str, redirect_uri: str) -> Dict[str, Any]:
        """Obtenir les informations utilisateur depuis Google"""
        import httpx
        
        # Échanger le code contre un token d'accès
        token_data = {
            "client_id": self.client_id,
            "client_secret": self.client_secret,
            "code": authorization_code,
            "grant_type": "authorization_code",
            "redirect_uri": redirect_uri
        }
        
        async with httpx.AsyncClient() as client:
            token_response = await client.post(self.token_url, data=token_data)
            token_response.raise_for_status()
            token_info = token_response.json()
            
            # Utiliser le token pour obtenir les informations utilisateur
            headers = {"Authorization": f"Bearer {token_info['access_token']}"}
            user_response = await client.get(self.user_info_url, headers=headers)
            user_response.raise_for_status()
            user_info = user_response.json()
            
            return {
                "provider": "google",
                "provider_user_id": user_info["id"],
                "email": user_info["email"],
                "name": user_info["name"],
                "picture": user_info.get("picture"),
                "verified_email": user_info.get("verified_email", False)
            }

class FacebookOAuth2Provider:
    """Provider OAuth2 pour Facebook"""
    
    def __init__(self):
        self.app_id = secret_manager.get_secret("FACEBOOK_APP_ID")
        self.app_secret = secret_manager.get_secret("FACEBOOK_APP_SECRET")
        self.token_url = "https://graph.facebook.com/v18.0/oauth/access_token"
        self.user_info_url = "https://graph.facebook.com/v18.0/me"
    
    async def get_user_info(self, authorization_code: str, redirect_uri: str) -> Dict[str, Any]:
        """Obtenir les informations utilisateur depuis Facebook"""
        import httpx
        
        # Échanger le code contre un token d'accès
        token_params = {
            "client_id": self.app_id,
            "client_secret": self.app_secret,
            "code": authorization_code,
            "redirect_uri": redirect_uri
        }
        
        async with httpx.AsyncClient() as client:
            token_response = await client.get(self.token_url, params=token_params)
            token_response.raise_for_status()
            token_info = token_response.json()
            
            # Utiliser le token pour obtenir les informations utilisateur
            user_params = {
                "access_token": token_info["access_token"],
                "fields": "id,name,email,picture"
            }
            user_response = await client.get(self.user_info_url, params=user_params)
            user_response.raise_for_status()
            user_info = user_response.json()
            
            return {
                "provider": "facebook",
                "provider_user_id": user_info["id"],
                "email": user_info.get("email"),
                "name": user_info["name"],
                "picture": user_info.get("picture", {}).get("data", {}).get("url"),
                "verified_email": True  # Facebook vérifie les emails
            }

class AppleOAuth2Provider:
    """Provider OAuth2 pour Apple Sign In"""
    
    def __init__(self):
        self.client_id = secret_manager.get_secret("APPLE_CLIENT_ID")
        self.team_id = secret_manager.get_secret("APPLE_TEAM_ID")
        self.key_id = secret_manager.get_secret("APPLE_KEY_ID")
        self.private_key = secret_manager.get_secret("APPLE_PRIVATE_KEY")
        self.token_url = "https://appleid.apple.com/auth/token"
    
    async def get_user_info(self, authorization_code: str, redirect_uri: str) -> Dict[str, Any]:
        """Obtenir les informations utilisateur depuis Apple"""
        import httpx
        from jose import jwt
        
        # Créer le client secret JWT
        client_secret = self._create_client_secret()
        
        # Échanger le code contre un token d'accès
        token_data = {
            "client_id": self.client_id,
            "client_secret": client_secret,
            "code": authorization_code,
            "grant_type": "authorization_code",
            "redirect_uri": redirect_uri
        }
        
        async with httpx.AsyncClient() as client:
            token_response = await client.post(self.token_url, data=token_data)
            token_response.raise_for_status()
            token_info = token_response.json()
            
            # Décoder l'ID token pour obtenir les informations utilisateur
            id_token = token_info["id_token"]
            # Note: En production, vous devriez vérifier la signature du token
            user_info = jwt.get_unverified_claims(id_token)
            
            return {
                "provider": "apple",
                "provider_user_id": user_info["sub"],
                "email": user_info.get("email"),
                "name": user_info.get("name"),
                "verified_email": user_info.get("email_verified", False)
            }
    
    def _create_client_secret(self) -> str:
        """Créer le client secret JWT pour Apple"""
        from jose import jwt
        
        headers = {
            "alg": "ES256",
            "kid": self.key_id
        }
        
        payload = {
            "iss": self.team_id,
            "iat": datetime.now(timezone.utc),
            "exp": datetime.now(timezone.utc) + timedelta(minutes=5),
            "aud": "https://appleid.apple.com",
            "sub": self.client_id
        }
        
        return jwt.encode(payload, self.private_key, algorithm="ES256", headers=headers)

# Instance globale du gestionnaire OAuth2
oauth2_manager = OAuth2Manager()
```

### 3.3 Gestion des Rôles et Permissions

Le système de permissions de Brawl Anything utilise un modèle RBAC (Role-Based Access Control) avec des permissions granulaires pour contrôler l'accès aux ressources et fonctionnalités.

#### Système de Permissions Granulaire

```python
# app/auth/permissions.py
from enum import Enum
from typing import Set, Dict, List, Optional
from dataclasses import dataclass
from functools import wraps
from fastapi import HTTPException, status, Depends

from app.models.user import User, UserRole
from app.auth.jwt_manager import jwt_manager, TokenPayload

class Permission(Enum):
    """Permissions système"""
    # Permissions utilisateur
    USER_READ = "user:read"
    USER_WRITE = "user:write"
    USER_DELETE = "user:delete"
    USER_ADMIN = "user:admin"
    
    # Permissions personnage
    CHARACTER_READ = "character:read"
    CHARACTER_WRITE = "character:write"
    CHARACTER_DELETE = "character:delete"
    CHARACTER_ADMIN = "character:admin"
    
    # Permissions combat
    BATTLE_READ = "battle:read"
    BATTLE_WRITE = "battle:write"
    BATTLE_MODERATE = "battle:moderate"
    BATTLE_ADMIN = "battle:admin"
    
    # Permissions système
    SYSTEM_READ = "system:read"
    SYSTEM_WRITE = "system:write"
    SYSTEM_ADMIN = "system:admin"
    
    # Permissions modération
    MODERATE_USERS = "moderate:users"
    MODERATE_CONTENT = "moderate:content"
    MODERATE_REPORTS = "moderate:reports"
    
    # Permissions développeur
    DEV_API_ACCESS = "dev:api_access"
    DEV_DEBUG = "dev:debug"
    DEV_METRICS = "dev:metrics"

@dataclass
class PermissionContext:
    """Contexte pour l'évaluation des permissions"""
    user: User
    resource_id: Optional[str] = None
    resource_type: Optional[str] = None
    action: Optional[str] = None
    additional_data: Optional[Dict] = None

class PermissionManager:
    """Gestionnaire de permissions"""
    
    def __init__(self):
        self.role_permissions = self._initialize_role_permissions()
        self.permission_hierarchy = self._initialize_permission_hierarchy()
    
    def _initialize_role_permissions(self) -> Dict[UserRole, Set[Permission]]:
        """Initialiser les permissions par rôle"""
        return {
            UserRole.PLAYER: {
                Permission.USER_READ,
                Permission.USER_WRITE,  # Propre profil seulement
                Permission.CHARACTER_READ,
                Permission.CHARACTER_WRITE,  # Propres personnages seulement
                Permission.CHARACTER_DELETE,  # Propres personnages seulement
                Permission.BATTLE_READ,
                Permission.BATTLE_WRITE,
            },
            UserRole.MODERATOR: {
                Permission.USER_READ,
                Permission.USER_WRITE,
                Permission.CHARACTER_READ,
                Permission.CHARACTER_ADMIN,
                Permission.BATTLE_READ,
                Permission.BATTLE_WRITE,
                Permission.BATTLE_MODERATE,
                Permission.MODERATE_USERS,
                Permission.MODERATE_CONTENT,
                Permission.MODERATE_REPORTS,
                Permission.SYSTEM_READ,
            },
            UserRole.ADMIN: {
                Permission.USER_READ,
                Permission.USER_WRITE,
                Permission.USER_DELETE,
                Permission.USER_ADMIN,
                Permission.CHARACTER_READ,
                Permission.CHARACTER_WRITE,
                Permission.CHARACTER_DELETE,
                Permission.CHARACTER_ADMIN,
                Permission.BATTLE_READ,
                Permission.BATTLE_WRITE,
                Permission.BATTLE_MODERATE,
                Permission.BATTLE_ADMIN,
                Permission.MODERATE_USERS,
                Permission.MODERATE_CONTENT,
                Permission.MODERATE_REPORTS,
                Permission.SYSTEM_READ,
                Permission.SYSTEM_WRITE,
                Permission.SYSTEM_ADMIN,
            },
            UserRole.DEVELOPER: {
                # Tous les permissions
                *Permission.__members__.values()
            }
        }
    
    def _initialize_permission_hierarchy(self) -> Dict[Permission, Set[Permission]]:
        """Initialiser la hiérarchie des permissions"""
        return {
            Permission.USER_ADMIN: {
                Permission.USER_READ,
                Permission.USER_WRITE,
                Permission.USER_DELETE
            },
            Permission.CHARACTER_ADMIN: {
                Permission.CHARACTER_READ,
                Permission.CHARACTER_WRITE,
                Permission.CHARACTER_DELETE
            },
            Permission.BATTLE_ADMIN: {
                Permission.BATTLE_READ,
                Permission.BATTLE_WRITE,
                Permission.BATTLE_MODERATE
            },
            Permission.SYSTEM_ADMIN: {
                Permission.SYSTEM_READ,
                Permission.SYSTEM_WRITE
            }
        }
    
    def get_user_permissions(self, user: User) -> Set[Permission]:
        """Obtenir toutes les permissions d'un utilisateur"""
        base_permissions = self.role_permissions.get(user.role, set())
        
        # Ajouter les permissions héritées
        all_permissions = set(base_permissions)
        for permission in base_permissions:
            if permission in self.permission_hierarchy:
                all_permissions.update(self.permission_hierarchy[permission])
        
        return all_permissions
    
    def has_permission(
        self,
        user: User,
        permission: Permission,
        context: Optional[PermissionContext] = None
    ) -> bool:
        """Vérifier si un utilisateur a une permission"""
        user_permissions = self.get_user_permissions(user)
        
        if permission not in user_permissions:
            return False
        
        # Vérifications contextuelles
        if context:
            return self._check_contextual_permission(user, permission, context)
        
        return True
    
    def _check_contextual_permission(
        self,
        user: User,
        permission: Permission,
        context: PermissionContext
    ) -> bool:
        """Vérifier les permissions contextuelles"""
        # Vérifications spécifiques selon le type de ressource
        if context.resource_type == "user":
            return self._check_user_permission(user, permission, context)
        elif context.resource_type == "character":
            return self._check_character_permission(user, permission, context)
        elif context.resource_type == "battle":
            return self._check_battle_permission(user, permission, context)
        
        return True
    
    def _check_user_permission(
        self,
        user: User,
        permission: Permission,
        context: PermissionContext
    ) -> bool:
        """Vérifier les permissions sur les utilisateurs"""
        # Les joueurs ne peuvent modifier que leur propre profil
        if user.role == UserRole.PLAYER:
            if permission in [Permission.USER_WRITE, Permission.USER_DELETE]:
                return context.resource_id == str(user.id)
        
        return True
    
    def _check_character_permission(
        self,
        user: User,
        permission: Permission,
        context: PermissionContext
    ) -> bool:
        """Vérifier les permissions sur les personnages"""
        # Les joueurs ne peuvent modifier que leurs propres personnages
        if user.role == UserRole.PLAYER:
            if permission in [Permission.CHARACTER_WRITE, Permission.CHARACTER_DELETE]:
                # Vérifier que le personnage appartient à l'utilisateur
                # Cette vérification devrait être faite avec la base de données
                return True  # Simplifié pour l'exemple
        
        return True
    
    def _check_battle_permission(
        self,
        user: User,
        permission: Permission,
        context: PermissionContext
    ) -> bool:
        """Vérifier les permissions sur les combats"""
        # Les joueurs ne peuvent participer qu'aux combats autorisés
        if user.role == UserRole.PLAYER:
            if permission == Permission.BATTLE_WRITE:
                # Vérifier les conditions de participation
                return True  # Simplifié pour l'exemple
        
        return True

# Instance globale du gestionnaire de permissions
permission_manager = PermissionManager()

# Décorateurs pour la vérification des permissions
def require_permission(permission: Permission, resource_type: Optional[str] = None):
    """Décorateur pour exiger une permission"""
    def decorator(func):
        @wraps(func)
        async def wrapper(*args, **kwargs):
            # Extraire l'utilisateur du contexte
            current_user = kwargs.get('current_user')
            if not current_user:
                raise HTTPException(
                    status_code=status.HTTP_401_UNAUTHORIZED,
                    detail="Authentication required"
                )
            
            # Créer le contexte de permission
            resource_id = kwargs.get('resource_id') or kwargs.get('id')
            context = PermissionContext(
                user=current_user,
                resource_id=resource_id,
                resource_type=resource_type
            )
            
            # Vérifier la permission
            if not permission_manager.has_permission(current_user, permission, context):
                raise HTTPException(
                    status_code=status.HTTP_403_FORBIDDEN,
                    detail=f"Permission {permission.value} required"
                )
            
            return await func(*args, **kwargs)
        return wrapper
    return decorator

def require_role(required_role: UserRole):
    """Décorateur pour exiger un rôle minimum"""
    def decorator(func):
        @wraps(func)
        async def wrapper(*args, **kwargs):
            current_user = kwargs.get('current_user')
            if not current_user:
                raise HTTPException(
                    status_code=status.HTTP_401_UNAUTHORIZED,
                    detail="Authentication required"
                )
            
            # Hiérarchie des rôles
            role_hierarchy = {
                UserRole.PLAYER: 0,
                UserRole.MODERATOR: 1,
                UserRole.ADMIN: 2,
                UserRole.DEVELOPER: 3
            }
            
            user_level = role_hierarchy.get(current_user.role, -1)
            required_level = role_hierarchy.get(required_role, 999)
            
            if user_level < required_level:
                raise HTTPException(
                    status_code=status.HTTP_403_FORBIDDEN,
                    detail=f"Role {required_role.value} or higher required"
                )
            
            return await func(*args, **kwargs)
        return wrapper
    return decorator

# Dépendances FastAPI pour l'authentification
async def get_current_user_from_token(token: str = Depends(jwt_manager.verify_token)) -> User:
    """Obtenir l'utilisateur actuel depuis le token"""
    try:
        payload = jwt_manager.verify_token(token)
        # Récupérer l'utilisateur depuis la base de données
        # user = await user_repository.get_by_id(payload.user_id)
        # if not user:
        #     raise HTTPException(status_code=404, detail="User not found")
        # return user
        
        # Simplifié pour l'exemple
        return User(id=payload.user_id, role=payload.role)
    except Exception as e:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid authentication credentials"
        )

async def get_current_active_user(current_user: User = Depends(get_current_user_from_token)) -> User:
    """Obtenir l'utilisateur actuel actif"""
    if not current_user.is_active:
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="Inactive user"
        )
    return current_user

async def get_current_admin_user(current_user: User = Depends(get_current_active_user)) -> User:
    """Obtenir l'utilisateur admin actuel"""
    if current_user.role not in [UserRole.ADMIN, UserRole.DEVELOPER]:
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Admin privileges required"
        )
    return current_user
```

### 3.4 Protection API et Sécurité Web

La protection API de Brawl Anything implémente plusieurs couches de sécurité pour prévenir les attaques courantes et maintenir l'intégrité du service.

#### Middleware de Protection Avancé

```python
# app/middleware/api_protection.py
from fastapi import Request, HTTPException, status
from fastapi.middleware.base import BaseHTTPMiddleware
from starlette.responses import JSONResponse
import time
import hashlib
import hmac
from typing import Dict, Set
from collections import defaultdict, deque
from datetime import datetime, timedelta
import re
import json

class APIProtectionMiddleware(BaseHTTPMiddleware):
    """Middleware de protection API avancé"""
    
    def __init__(self, app):
        super().__init__(app)
        self.request_signatures = defaultdict(lambda: deque(maxlen=1000))
        self.suspicious_ips = defaultdict(int)
        self.blocked_user_agents = {
            r'.*bot.*', r'.*crawler.*', r'.*spider.*',
            r'.*scraper.*', r'.*scanner.*'
        }
        self.compiled_ua_patterns = [re.compile(pattern, re.IGNORECASE) 
                                   for pattern in self.blocked_user_agents]
    
    async def dispatch(self, request: Request, call_next):
        """Traiter la requête avec protection API"""
        try:
            # Vérifications de sécurité
            await self._check_request_signature(request)
            await self._check_user_agent(request)
            await self._check_content_type(request)
            await self._check_request_timing(request)
            
            # Traiter la requête
            response = await call_next(request)
            
            # Post-traitement
            await self._add_api_headers(response)
            
            return response
            
        except HTTPException as e:
            return JSONResponse(
                status_code=e.status_code,
                content={"error": e.detail, "code": e.status_code}
            )
    
    async def _check_request_signature(self, request: Request):
        """Vérifier la signature de la requête pour détecter les replays"""
        client_ip = self._get_client_ip(request)
        
        # Créer une signature de la requête
        signature_data = f"{request.method}:{request.url.path}:{client_ip}"
        if request.method in ["POST", "PUT", "PATCH"]:
            body = await request.body()
            signature_data += f":{hashlib.md5(body).hexdigest()}"
        
        signature = hashlib.sha256(signature_data.encode()).hexdigest()
        
        # Vérifier les requêtes dupliquées
        recent_signatures = self.request_signatures[client_ip]
        current_time = time.time()
        
        # Nettoyer les anciennes signatures (> 1 minute)
        while recent_signatures and current_time - recent_signatures[0][1] > 60:
            recent_signatures.popleft()
        
        # Vérifier si la signature existe déjà
        for sig, timestamp in recent_signatures:
            if sig == signature and current_time - timestamp < 5:  # 5 secondes
                self.suspicious_ips[client_ip] += 1
                if self.suspicious_ips[client_ip] > 5:
                    raise HTTPException(
                        status_code=status.HTTP_429_TOO_MANY_REQUESTS,
                        detail="Duplicate request detected"
                    )
        
        # Ajouter la signature actuelle
        recent_signatures.append((signature, current_time))
    
    async def _check_user_agent(self, request: Request):
        """Vérifier le User-Agent"""
        user_agent = request.headers.get("User-Agent", "")
        
        # Bloquer les User-Agents suspects
        for pattern in self.compiled_ua_patterns:
            if pattern.match(user_agent):
                raise HTTPException(
                    status_code=status.HTTP_403_FORBIDDEN,
                    detail="Access denied"
                )
        
        # Vérifier les User-Agents vides ou trop courts
        if len(user_agent) < 10:
            raise HTTPException(
                status_code=status.HTTP_400_BAD_REQUEST,
                detail="Invalid User-Agent"
            )
    
    async def _check_content_type(self, request: Request):
        """Vérifier le Content-Type pour les requêtes avec body"""
        if request.method in ["POST", "PUT", "PATCH"]:
            content_type = request.headers.get("Content-Type", "")
            
            # Vérifier que le Content-Type est approprié
            allowed_types = [
                "application/json",
                "application/x-www-form-urlencoded",
                "multipart/form-data"
            ]
            
            if not any(allowed_type in content_type for allowed_type in allowed_types):
                raise HTTPException(
                    status_code=status.HTTP_415_UNSUPPORTED_MEDIA_TYPE,
                    detail="Unsupported Content-Type"
                )
    
    async def _check_request_timing(self, request: Request):
        """Vérifier le timing des requêtes"""
        # Ajouter un timestamp à la requête pour le monitoring
        request.state.start_time = time.time()
        
        # Vérifier les headers de timing
        if "X-Request-Start" in request.headers:
            try:
                request_start = float(request.headers["X-Request-Start"])
                current_time = time.time()
                
                # Rejeter les requêtes trop anciennes (> 30 secondes)
                if current_time - request_start > 30:
                    raise HTTPException(
                        status_code=status.HTTP_408_REQUEST_TIMEOUT,
                        detail="Request too old"
                    )
            except ValueError:
                pass  # Header invalide, ignorer
    
    async def _add_api_headers(self, response):
        """Ajouter les headers API"""
        response.headers["X-API-Version"] = "1.0"
        response.headers["X-Response-Time"] = str(int(time.time() * 1000))
        response.headers["X-Request-ID"] = self._generate_request_id()
    
    def _get_client_ip(self, request: Request) -> str:
        """Obtenir l'IP du client"""
        forwarded_for = request.headers.get("X-Forwarded-For")
        if forwarded_for:
            return forwarded_for.split(",")[0].strip()
        
        real_ip = request.headers.get("X-Real-IP")
        if real_ip:
            return real_ip
        
        return request.client.host if request.client else "unknown"
    
    def _generate_request_id(self) -> str:
        """Générer un ID de requête unique"""
        import uuid
        return str(uuid.uuid4())

# Protection contre les injections
class InputSanitizer:
    """Sanitizer pour les entrées utilisateur"""
    
    def __init__(self):
        self.sql_injection_patterns = [
            r"(\b(SELECT|INSERT|UPDATE|DELETE|DROP|CREATE|ALTER|EXEC|UNION)\b)",
            r"(--|#|/\*|\*/)",
            r"(\b(OR|AND)\s+\d+\s*=\s*\d+)",
            r"(\b(OR|AND)\s+['\"]?\w+['\"]?\s*=\s*['\"]?\w+['\"]?)"
        ]
        
        self.xss_patterns = [
            r"<script[^>]*>.*?</script>",
            r"javascript:",
            r"vbscript:",
            r"onload\s*=",
            r"onerror\s*=",
            r"onclick\s*=",
            r"onmouseover\s*="
        ]
        
        self.compiled_sql_patterns = [re.compile(pattern, re.IGNORECASE) 
                                    for pattern in self.sql_injection_patterns]
        self.compiled_xss_patterns = [re.compile(pattern, re.IGNORECASE) 
                                    for pattern in self.xss_patterns]
    
    def sanitize_input(self, input_data: str) -> str:
        """Sanitizer une entrée"""
        if not isinstance(input_data, str):
            return input_data
        
        # Vérifier les injections SQL
        for pattern in self.compiled_sql_patterns:
            if pattern.search(input_data):
                raise HTTPException(
                    status_code=status.HTTP_400_BAD_REQUEST,
                    detail="Invalid input detected"
                )
        
        # Vérifier les XSS
        for pattern in self.compiled_xss_patterns:
            if pattern.search(input_data):
                raise HTTPException(
                    status_code=status.HTTP_400_BAD_REQUEST,
                    detail="Invalid input detected"
                )
        
        # Nettoyer les caractères dangereux
        cleaned = input_data.replace("<", "&lt;").replace(">", "&gt;")
        cleaned = cleaned.replace("\"", "&quot;").replace("'", "&#x27;")
        
        return cleaned
    
    def sanitize_dict(self, data: Dict) -> Dict:
        """Sanitizer un dictionnaire récursivement"""
        if not isinstance(data, dict):
            return data
        
        sanitized = {}
        for key, value in data.items():
            if isinstance(value, str):
                sanitized[key] = self.sanitize_input(value)
            elif isinstance(value, dict):
                sanitized[key] = self.sanitize_dict(value)
            elif isinstance(value, list):
                sanitized[key] = [
                    self.sanitize_input(item) if isinstance(item, str) 
                    else self.sanitize_dict(item) if isinstance(item, dict)
                    else item
                    for item in value
                ]
            else:
                sanitized[key] = value
        
        return sanitized

# Instance globale du sanitizer
input_sanitizer = InputSanitizer()
```

### 3.5 Chiffrement et Hachage

Le système de chiffrement de Brawl Anything protège les données sensibles en transit et au repos avec des algorithmes modernes et des pratiques de sécurité éprouvées.

#### Gestionnaire de Chiffrement

```python
# app/security/encryption.py
from cryptography.fernet import Fernet
from cryptography.hazmat.primitives import hashes, serialization
from cryptography.hazmat.primitives.asymmetric import rsa, padding
from cryptography.hazmat.primitives.kdf.pbkdf2 import PBKDF2HMAC
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes
from passlib.context import CryptContext
from passlib.hash import bcrypt
import secrets
import base64
import os
from typing import Union, Tuple, Optional

from app.config.security_config import security_config

class EncryptionManager:
    """Gestionnaire de chiffrement centralisé"""
    
    def __init__(self):
        self.fernet_key = self._derive_fernet_key()
        self.fernet = Fernet(self.fernet_key)
        self.pwd_context = CryptContext(
            schemes=["bcrypt"],
            deprecated="auto",
            bcrypt__rounds=12
        )
    
    def _derive_fernet_key(self) -> bytes:
        """Dériver une clé Fernet depuis la clé maître"""
        password = security_config.encryption_key
        salt = b"brawl_anything_salt"  # En production, utiliser un salt unique
        
        kdf = PBKDF2HMAC(
            algorithm=hashes.SHA256(),
            length=32,
            salt=salt,
            iterations=100000,
        )
        
        key = base64.urlsafe_b64encode(kdf.derive(password))
        return key
    
    def encrypt_data(self, data: Union[str, bytes]) -> str:
        """Chiffrer des données avec Fernet"""
        if isinstance(data, str):
            data = data.encode('utf-8')
        
        encrypted = self.fernet.encrypt(data)
        return base64.urlsafe_b64encode(encrypted).decode('utf-8')
    
    def decrypt_data(self, encrypted_data: str) -> str:
        """Déchiffrer des données avec Fernet"""
        try:
            encrypted_bytes = base64.urlsafe_b64decode(encrypted_data.encode('utf-8'))
            decrypted = self.fernet.decrypt(encrypted_bytes)
            return decrypted.decode('utf-8')
        except Exception as e:
            raise ValueError(f"Decryption failed: {str(e)}")
    
    def hash_password(self, password: str) -> str:
        """Hacher un mot de passe avec bcrypt"""
        return self.pwd_context.hash(password)
    
    def verify_password(self, plain_password: str, hashed_password: str) -> bool:
        """Vérifier un mot de passe"""
        return self.pwd_context.verify(plain_password, hashed_password)
    
    def generate_secure_token(self, length: int = 32) -> str:
        """Générer un token sécurisé"""
        return secrets.token_urlsafe(length)
    
    def generate_api_key(self) -> str:
        """Générer une clé API"""
        prefix = "ba_"  # Brawl Anything prefix
        random_part = secrets.token_urlsafe(32)
        return f"{prefix}{random_part}"
    
    def encrypt_sensitive_field(self, value: str, field_name: str) -> str:
        """Chiffrer un champ sensible avec contexte"""
        if not value:
            return value
        
        # Ajouter le contexte pour éviter les attaques par dictionnaire
        contextualized_value = f"{field_name}:{value}"
        return self.encrypt_data(contextualized_value)
    
    def decrypt_sensitive_field(self, encrypted_value: str, field_name: str) -> str:
        """Déchiffrer un champ sensible avec contexte"""
        if not encrypted_value:
            return encrypted_value
        
        try:
            decrypted = self.decrypt_data(encrypted_value)
            prefix = f"{field_name}:"
            
            if decrypted.startswith(prefix):
                return decrypted[len(prefix):]
            else:
                raise ValueError("Invalid field context")
        except Exception:
            raise ValueError("Failed to decrypt sensitive field")

class RSAEncryption:
    """Chiffrement RSA pour les communications sécurisées"""
    
    def __init__(self):
        self.private_key = None
        self.public_key = None
        self._generate_key_pair()
    
    def _generate_key_pair(self):
        """Générer une paire de clés RSA"""
        self.private_key = rsa.generate_private_key(
            public_exponent=65537,
            key_size=2048,
        )
        self.public_key = self.private_key.public_key()
    
    def get_public_key_pem(self) -> str:
        """Obtenir la clé publique au format PEM"""
        pem = self.public_key.serialize(
            encoding=serialization.Encoding.PEM,
            format=serialization.PublicFormat.SubjectPublicKeyInfo
        )
        return pem.decode('utf-8')
    
    def encrypt_with_public_key(self, data: str, public_key_pem: str = None) -> str:
        """Chiffrer avec la clé publique"""
        if public_key_pem:
            public_key = serialization.load_pem_public_key(public_key_pem.encode('utf-8'))
        else:
            public_key = self.public_key
        
        encrypted = public_key.encrypt(
            data.encode('utf-8'),
            padding.OAEP(
                mgf=padding.MGF1(algorithm=hashes.SHA256()),
                algorithm=hashes.SHA256(),
                label=None
            )
        )
        
        return base64.b64encode(encrypted).decode('utf-8')
    
    def decrypt_with_private_key(self, encrypted_data: str) -> str:
        """Déchiffrer avec la clé privée"""
        encrypted_bytes = base64.b64decode(encrypted_data.encode('utf-8'))
        
        decrypted = self.private_key.decrypt(
            encrypted_bytes,
            padding.OAEP(
                mgf=padding.MGF1(algorithm=hashes.SHA256()),
                algorithm=hashes.SHA256(),
                label=None
            )
        )
        
        return decrypted.decode('utf-8')

class SecureStorage:
    """Stockage sécurisé pour les données sensibles"""
    
    def __init__(self, encryption_manager: EncryptionManager):
        self.encryption_manager = encryption_manager
        self.sensitive_fields = {
            'email', 'phone', 'address', 'payment_info',
            'api_key', 'secret', 'token', 'password'
        }
    
    def store_user_data(self, user_data: dict) -> dict:
        """Stocker les données utilisateur avec chiffrement sélectif"""
        stored_data = user_data.copy()
        
        for field, value in user_data.items():
            if self._is_sensitive_field(field) and value:
                stored_data[field] = self.encryption_manager.encrypt_sensitive_field(
                    str(value), field
                )
        
        return stored_data
    
    def retrieve_user_data(self, stored_data: dict) -> dict:
        """Récupérer les données utilisateur avec déchiffrement"""
        retrieved_data = stored_data.copy()
        
        for field, value in stored_data.items():
            if self._is_sensitive_field(field) and value:
                try:
                    retrieved_data[field] = self.encryption_manager.decrypt_sensitive_field(
                        value, field
                    )
                except ValueError:
                    # Données corrompues ou non chiffrées
                    retrieved_data[field] = None
        
        return retrieved_data
    
    def _is_sensitive_field(self, field_name: str) -> bool:
        """Vérifier si un champ est sensible"""
        field_lower = field_name.lower()
        return any(sensitive in field_lower for sensitive in self.sensitive_fields)

# Instances globales
encryption_manager = EncryptionManager()
rsa_encryption = RSAEncryption()
secure_storage = SecureStorage(encryption_manager)
```

### 3.6 Audit et Logging Sécurisé

Le système d'audit de Brawl Anything enregistre toutes les actions sensibles et maintient une trace complète pour la conformité et la détection d'incidents.

#### Système d'Audit Complet

```python
# app/security/audit.py
from datetime import datetime, timezone
from typing import Dict, Any, Optional, List
from enum import Enum
import json
import asyncio
from dataclasses import dataclass, asdict
import logging
from sqlalchemy import Column, String, DateTime, Text, Integer, Boolean
from sqlalchemy.dialects.postgresql import JSONB, UUID

from app.models.base import BaseModel
from app.config.security_config import security_config

class AuditEventType(Enum):
    """Types d'événements d'audit"""
    # Authentification
    LOGIN_SUCCESS = "login_success"
    LOGIN_FAILURE = "login_failure"
    LOGOUT = "logout"
    PASSWORD_CHANGE = "password_change"
    PASSWORD_RESET = "password_reset"
    
    # Autorisation
    PERMISSION_GRANTED = "permission_granted"
    PERMISSION_DENIED = "permission_denied"
    ROLE_CHANGE = "role_change"
    
    # Données
    DATA_CREATE = "data_create"
    DATA_READ = "data_read"
    DATA_UPDATE = "data_update"
    DATA_DELETE = "data_delete"
    DATA_EXPORT = "data_export"
    
    # Sécurité
    SECURITY_VIOLATION = "security_violation"
    SUSPICIOUS_ACTIVITY = "suspicious_activity"
    RATE_LIMIT_EXCEEDED = "rate_limit_exceeded"
    
    # Administration
    ADMIN_ACTION = "admin_action"
    CONFIG_CHANGE = "config_change"
    SYSTEM_EVENT = "system_event"

class AuditSeverity(Enum):
    """Niveaux de gravité"""
    LOW = "low"
    MEDIUM = "medium"
    HIGH = "high"
    CRITICAL = "critical"

@dataclass
class AuditEvent:
    """Événement d'audit"""
    event_type: AuditEventType
    severity: AuditSeverity
    user_id: Optional[str]
    session_id: Optional[str]
    ip_address: str
    user_agent: str
    resource_type: Optional[str]
    resource_id: Optional[str]
    action: str
    details: Dict[str, Any]
    timestamp: datetime
    success: bool
    error_message: Optional[str] = None

class AuditLog(BaseModel):
    """Modèle de log d'audit"""
    
    __tablename__ = "audit_logs"
    
    event_type = Column(String(50), nullable=False, index=True)
    severity = Column(String(20), nullable=False, index=True)
    user_id = Column(UUID(as_uuid=True), nullable=True, index=True)
    session_id = Column(String(255), nullable=True, index=True)
    ip_address = Column(String(45), nullable=False, index=True)
    user_agent = Column(Text, nullable=True)
    resource_type = Column(String(50), nullable=True, index=True)
    resource_id = Column(String(255), nullable=True, index=True)
    action = Column(String(100), nullable=False)
    details = Column(JSONB, nullable=False, default=dict)
    success = Column(Boolean, nullable=False, index=True)
    error_message = Column(Text, nullable=True)
    
    # Contraintes et index
    __table_args__ = (
        Index('idx_audit_timestamp_type', 'created_at', 'event_type'),
        Index('idx_audit_user_action', 'user_id', 'action'),
        Index('idx_audit_resource', 'resource_type', 'resource_id'),
        Index('idx_audit_security', 'severity', 'success', 'created_at'),
    )

class AuditLogger:
    """Logger d'audit centralisé"""
    
    def __init__(self):
        self.logger = logging.getLogger("audit")
        self.logger.setLevel(logging.INFO)
        
        # Configuration du handler pour les fichiers
        if not self.logger.handlers:
            handler = logging.FileHandler("logs/audit.log")
            formatter = logging.Formatter(
                '%(asctime)s - %(name)s - %(levelname)s - %(message)s'
            )
            handler.setFormatter(formatter)
            self.logger.addHandler(handler)
        
        self.event_queue = asyncio.Queue()
        self.processing_task = None
    
    async def start_processing(self):
        """Démarrer le traitement des événements d'audit"""
        if self.processing_task is None:
            self.processing_task = asyncio.create_task(self._process_events())
    
    async def stop_processing(self):
        """Arrêter le traitement des événements d'audit"""
        if self.processing_task:
            self.processing_task.cancel()
            try:
                await self.processing_task
            except asyncio.CancelledError:
                pass
    
    async def log_event(self, event: AuditEvent):
        """Enregistrer un événement d'audit"""
        await self.event_queue.put(event)
    
    async def _process_events(self):
        """Traiter les événements d'audit en arrière-plan"""
        while True:
            try:
                event = await self.event_queue.get()
                await self._persist_event(event)
                await self._send_alerts_if_needed(event)
                self.event_queue.task_done()
            except asyncio.CancelledError:
                break
            except Exception as e:
                self.logger.error(f"Error processing audit event: {e}")
    
    async def _persist_event(self, event: AuditEvent):
        """Persister l'événement en base de données"""
        try:
            # Ici, vous utiliseriez votre session de base de données
            # async with get_db_session() as session:
            #     audit_log = AuditLog(
            #         event_type=event.event_type.value,
            #         severity=event.severity.value,
            #         user_id=event.user_id,
            #         session_id=event.session_id,
            #         ip_address=event.ip_address,
            #         user_agent=event.user_agent,
            #         resource_type=event.resource_type,
            #         resource_id=event.resource_id,
            #         action=event.action,
            #         details=event.details,
            #         success=event.success,
            #         error_message=event.error_message
            #     )
            #     session.add(audit_log)
            #     await session.commit()
            
            # Log vers le fichier également
            self.logger.info(json.dumps(asdict(event), default=str))
            
        except Exception as e:
            self.logger.error(f"Failed to persist audit event: {e}")
    
    async def _send_alerts_if_needed(self, event: AuditEvent):
        """Envoyer des alertes pour les événements critiques"""
        if event.severity == AuditSeverity.CRITICAL:
            await self._send_critical_alert(event)
        elif event.event_type in [
            AuditEventType.SECURITY_VIOLATION,
            AuditEventType.SUSPICIOUS_ACTIVITY
        ]:
            await self._send_security_alert(event)
    
    async def _send_critical_alert(self, event: AuditEvent):
        """Envoyer une alerte critique"""
        # Intégration avec des services d'alerte (Slack, email, SMS)
        alert_message = f"CRITICAL AUDIT EVENT: {event.event_type.value} - {event.action}"
        self.logger.critical(alert_message)
        
        # Ici, vous pourriez intégrer avec des services externes
        # await slack_notifier.send_alert(alert_message)
        # await email_notifier.send_alert(alert_message)
    
    async def _send_security_alert(self, event: AuditEvent):
        """Envoyer une alerte de sécurité"""
        alert_message = f"SECURITY EVENT: {event.event_type.value} from {event.ip_address}"
        self.logger.warning(alert_message)

class AuditManager:
    """Gestionnaire d'audit principal"""
    
    def __init__(self):
        self.logger = AuditLogger()
        self.sensitive_actions = {
            'login', 'logout', 'password_change', 'role_change',
            'delete', 'admin_action', 'config_change'
        }
    
    async def log_authentication_event(
        self,
        event_type: AuditEventType,
        user_id: Optional[str],
        ip_address: str,
        user_agent: str,
        success: bool,
        details: Optional[Dict[str, Any]] = None,
        error_message: Optional[str] = None
    ):
        """Enregistrer un événement d'authentification"""
        severity = AuditSeverity.MEDIUM if success else AuditSeverity.HIGH
        
        event = AuditEvent(
            event_type=event_type,
            severity=severity,
            user_id=user_id,
            session_id=None,
            ip_address=ip_address,
            user_agent=user_agent,
            resource_type="authentication",
            resource_id=None,
            action=event_type.value,
            details=details or {},
            timestamp=datetime.now(timezone.utc),
            success=success,
            error_message=error_message
        )
        
        await self.logger.log_event(event)
    
    async def log_data_access(
        self,
        action: str,
        user_id: str,
        resource_type: str,
        resource_id: str,
        ip_address: str,
        user_agent: str,
        success: bool,
        details: Optional[Dict[str, Any]] = None,
        error_message: Optional[str] = None
    ):
        """Enregistrer un accès aux données"""
        event_type = self._get_data_event_type(action)
        severity = self._get_severity_for_action(action, success)
        
        event = AuditEvent(
            event_type=event_type,
            severity=severity,
            user_id=user_id,
            session_id=None,
            ip_address=ip_address,
            user_agent=user_agent,
            resource_type=resource_type,
            resource_id=resource_id,
            action=action,
            details=details or {},
            timestamp=datetime.now(timezone.utc),
            success=success,
            error_message=error_message
        )
        
        await self.logger.log_event(event)
    
    async def log_security_event(
        self,
        event_type: AuditEventType,
        ip_address: str,
        user_agent: str,
        details: Dict[str, Any],
        user_id: Optional[str] = None
    ):
        """Enregistrer un événement de sécurité"""
        event = AuditEvent(
            event_type=event_type,
            severity=AuditSeverity.HIGH,
            user_id=user_id,
            session_id=None,
            ip_address=ip_address,
            user_agent=user_agent,
            resource_type="security",
            resource_id=None,
            action=event_type.value,
            details=details,
            timestamp=datetime.now(timezone.utc),
            success=False  # Les événements de sécurité sont des échecs par nature
        )
        
        await self.logger.log_event(event)
    
    def _get_data_event_type(self, action: str) -> AuditEventType:
        """Obtenir le type d'événement pour une action sur les données"""
        action_lower = action.lower()
        
        if 'create' in action_lower or 'add' in action_lower:
            return AuditEventType.DATA_CREATE
        elif 'read' in action_lower or 'get' in action_lower or 'view' in action_lower:
            return AuditEventType.DATA_READ
        elif 'update' in action_lower or 'edit' in action_lower or 'modify' in action_lower:
            return AuditEventType.DATA_UPDATE
        elif 'delete' in action_lower or 'remove' in action_lower:
            return AuditEventType.DATA_DELETE
        elif 'export' in action_lower:
            return AuditEventType.DATA_EXPORT
        else:
            return AuditEventType.DATA_READ  # Par défaut
    
    def _get_severity_for_action(self, action: str, success: bool) -> AuditSeverity:
        """Obtenir la gravité pour une action"""
        if not success:
            return AuditSeverity.MEDIUM
        
        action_lower = action.lower()
        
        if any(sensitive in action_lower for sensitive in self.sensitive_actions):
            return AuditSeverity.HIGH
        elif 'delete' in action_lower:
            return AuditSeverity.HIGH
        elif 'update' in action_lower or 'create' in action_lower:
            return AuditSeverity.MEDIUM
        else:
            return AuditSeverity.LOW
    
    async def get_audit_report(
        self,
        start_date: datetime,
        end_date: datetime,
        user_id: Optional[str] = None,
        event_types: Optional[List[AuditEventType]] = None,
        severity: Optional[AuditSeverity] = None
    ) -> List[Dict[str, Any]]:
        """Générer un rapport d'audit"""
        # Ici, vous feriez une requête à la base de données
        # Cette méthode retournerait les événements d'audit filtrés
        pass

# Instance globale du gestionnaire d'audit
audit_manager = AuditManager()

# Décorateur pour l'audit automatique
def audit_action(action: str, resource_type: str = None):
    """Décorateur pour auditer automatiquement les actions"""
    def decorator(func):
        @wraps(func)
        async def wrapper(*args, **kwargs):
            # Extraire les informations de contexte
            request = kwargs.get('request')
            current_user = kwargs.get('current_user')
            resource_id = kwargs.get('id') or kwargs.get('resource_id')
            
            ip_address = "unknown"
            user_agent = "unknown"
            user_id = None
            
            if request:
                ip_address = request.client.host if request.client else "unknown"
                user_agent = request.headers.get("User-Agent", "unknown")
            
            if current_user:
                user_id = str(current_user.id)
            
            success = False
            error_message = None
            
            try:
                result = await func(*args, **kwargs)
                success = True
                return result
            except Exception as e:
                error_message = str(e)
                raise
            finally:
                # Enregistrer l'événement d'audit
                await audit_manager.log_data_access(
                    action=action,
                    user_id=user_id,
                    resource_type=resource_type or "unknown",
                    resource_id=str(resource_id) if resource_id else "unknown",
                    ip_address=ip_address,
                    user_agent=user_agent,
                    success=success,
                    error_message=error_message
                )
        
        return wrapper
    return decorator
```

## Ressources et Références

### Documentation Officielle
1. [FastAPI Security](https://fastapi.tiangolo.com/tutorial/security/) - Guide de sécurité FastAPI
2. [OWASP API Security](https://owasp.org/www-project-api-security/) - Top 10 des vulnérabilités API
3. [JWT.io](https://jwt.io/) - Introduction aux JSON Web Tokens
4. [OAuth 2.0 RFC](https://tools.ietf.org/html/rfc6749) - Spécification OAuth 2.0

### Guides et Standards
- NIST Cybersecurity Framework
- ISO 27001 pour la gestion de la sécurité
- RGPD pour la protection des données
- PCI DSS pour les paiements

### Bonnes Pratiques
- **Authentification** : JWT avec rotation, OAuth2 pour providers externes
- **Autorisation** : RBAC granulaire, permissions contextuelles
- **Protection** : Middleware multicouche, validation stricte des entrées
- **Chiffrement** : AES-256 pour les données, RSA pour les communications
- **Audit** : Logging complet, alertes automatiques, conformité

Cette documentation de sécurité complète fournit tous les éléments nécessaires pour implémenter et maintenir un système d'authentification et de sécurité robuste pour Brawl Anything, de l'authentification de base aux audits avancés pour la conformité réglementaire.

