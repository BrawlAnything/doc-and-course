# Tests et Qualité de Code pour Brawl Anything

**Auteur:** Manus AI  
**Date:** 8 janvier 2025  
**Niveau:** Intermédiaire à Avancé  
**Durée estimée:** 40 minutes (version courte) / 6-7 heures (version complète)  
**Prérequis:** Python, FastAPI, pytest, concepts de testing, CI/CD

## Table des matières

1. [Introduction](#introduction)
2. [Version Courte - Tests Essentiels](#version-courte---tests-essentiels)
3. [Cours Complet](#cours-complet)
   - [3.1 Architecture de Tests](#31-architecture-de-tests)
   - [3.2 Tests Unitaires avec Pytest](#32-tests-unitaires-avec-pytest)
   - [3.3 Tests d'Intégration](#33-tests-dintégration)
   - [3.4 Tests End-to-End](#34-tests-end-to-end)
   - [3.5 Qualité de Code et Linting](#35-qualité-de-code-et-linting)
   - [3.6 CI/CD et Automatisation](#36-cicd-et-automatisation)
4. [Ressources et Références](#ressources-et-références)

## Introduction

La stratégie de tests de Brawl Anything garantit la fiabilité, la performance, et la maintenabilité du backend. Cette approche multicouche couvre les tests unitaires, d'intégration, et end-to-end avec une automatisation complète via CI/CD. L'objectif est d'atteindre une couverture de code élevée tout en maintenant des tests rapides et fiables qui supportent le développement agile.

### Objectifs d'apprentissage

À la fin de ce chapitre, vous serez capable de :
- Concevoir une architecture de tests robuste et maintenable
- Écrire des tests unitaires efficaces avec pytest et fixtures
- Implémenter des tests d'intégration pour les APIs et bases de données
- Créer des tests end-to-end pour les workflows critiques
- Mettre en place des outils de qualité de code (linting, formatting, type checking)
- Configurer un pipeline CI/CD complet avec tests automatisés

### Contexte dans Brawl Anything

Le backend de Brawl Anything gère des opérations critiques comme l'authentification, la génération de personnages par IA, les combats temps réel, et la progression des joueurs. La stratégie de tests doit couvrir ces fonctionnalités complexes tout en permettant des déploiements fréquents et sûrs. Les tests doivent être rapides pour supporter le développement itératif et robustes pour détecter les régressions.

## Version Courte - Tests Essentiels

### Résumé Exécutif

La stratégie de tests de Brawl Anything utilise pytest avec des fixtures pour les tests unitaires, TestClient FastAPI pour les tests d'API, des conteneurs Docker pour l'isolation, et GitHub Actions pour l'automatisation CI/CD. La couverture de code cible 90%+ avec des tests rapides (<30s) et fiables.

### Configuration Rapide

1. **Structure de tests**
   ```
   tests/
   ├── conftest.py              # Fixtures globales
   ├── unit/                    # Tests unitaires
   │   ├── test_models.py
   │   ├── test_services.py
   │   └── test_utils.py
   ├── integration/             # Tests d'intégration
   │   ├── test_api.py
   │   ├── test_database.py
   │   └── test_external_services.py
   ├── e2e/                     # Tests end-to-end
   │   ├── test_user_journey.py
   │   └── test_battle_flow.py
   └── fixtures/                # Données de test
       ├── users.json
       └── characters.json
   ```

2. **Configuration pytest**
   ```python
   # pytest.ini
   [tool:pytest]
   testpaths = tests
   python_files = test_*.py
   python_classes = Test*
   python_functions = test_*
   addopts = 
       --strict-markers
       --strict-config
       --cov=app
       --cov-report=term-missing
       --cov-report=html
       --cov-fail-under=90
   markers =
       unit: Unit tests
       integration: Integration tests
       e2e: End-to-end tests
       slow: Slow tests
       external: Tests requiring external services
   ```

3. **Fixtures de base**
   ```python
   # tests/conftest.py
   import pytest
   import asyncio
   from fastapi.testclient import TestClient
   from sqlalchemy import create_engine
   from sqlalchemy.orm import sessionmaker
   
   from app.main import app
   from app.database import get_db, Base
   from app.models.user import User
   from app.models.character import Character
   
   # Base de données de test
   SQLALCHEMY_DATABASE_URL = "sqlite:///./test.db"
   engine = create_engine(SQLALCHEMY_DATABASE_URL, connect_args={"check_same_thread": False})
   TestingSessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
   
   @pytest.fixture(scope="session")
   def event_loop():
       """Créer un event loop pour les tests async"""
       loop = asyncio.get_event_loop_policy().new_event_loop()
       yield loop
       loop.close()
   
   @pytest.fixture(scope="function")
   def db_session():
       """Session de base de données pour les tests"""
       Base.metadata.create_all(bind=engine)
       session = TestingSessionLocal()
       try:
           yield session
       finally:
           session.close()
           Base.metadata.drop_all(bind=engine)
   
   @pytest.fixture(scope="function")
   def client(db_session):
       """Client de test FastAPI"""
       def override_get_db():
           try:
               yield db_session
           finally:
               pass
       
       app.dependency_overrides[get_db] = override_get_db
       with TestClient(app) as test_client:
           yield test_client
       app.dependency_overrides.clear()
   
   @pytest.fixture
   def sample_user(db_session):
       """Utilisateur de test"""
       user = User(
           username="testuser",
           email="test@example.com",
           hashed_password="hashed_password_here"
       )
       db_session.add(user)
       db_session.commit()
       db_session.refresh(user)
       return user
   
   @pytest.fixture
   def sample_character(db_session, sample_user):
       """Personnage de test"""
       character = Character(
           name="Test Warrior",
           character_type="warrior",
           user_id=sample_user.id,
           health=100,
           attack=80,
           defense=70,
           speed=60
       )
       db_session.add(character)
       db_session.commit()
       db_session.refresh(character)
       return character
   ```

4. **Tests unitaires simples**
   ```python
   # tests/unit/test_models.py
   import pytest
   from app.models.user import User
   from app.models.character import Character
   
   class TestUserModel:
       def test_user_creation(self):
           """Test de création d'utilisateur"""
           user = User(
               username="testuser",
               email="test@example.com",
               hashed_password="hashed"
           )
           assert user.username == "testuser"
           assert user.email == "test@example.com"
           assert user.is_active is True
       
       def test_user_validation(self):
           """Test de validation d'utilisateur"""
           with pytest.raises(ValueError):
               User(username="", email="invalid", hashed_password="")
   
   class TestCharacterModel:
       def test_character_creation(self, sample_user):
           """Test de création de personnage"""
           character = Character(
               name="Test Warrior",
               character_type="warrior",
               user_id=sample_user.id,
               health=100,
               attack=80
           )
           assert character.name == "Test Warrior"
           assert character.combat_power > 0
       
       def test_character_level_up(self, sample_character):
           """Test de montée de niveau"""
           initial_level = sample_character.level
           sample_character.add_experience(1000)
           assert sample_character.level > initial_level
   ```

5. **Tests d'API simples**
   ```python
   # tests/integration/test_api.py
   import pytest
   
   class TestUserAPI:
       def test_create_user(self, client):
           """Test de création d'utilisateur via API"""
           response = client.post("/api/v1/users", json={
               "username": "newuser",
               "email": "new@example.com",
               "password": "securepassword123"
           })
           assert response.status_code == 201
           data = response.json()
           assert data["success"] is True
           assert data["data"]["username"] == "newuser"
       
       def test_get_user(self, client, sample_user):
           """Test de récupération d'utilisateur"""
           response = client.get(f"/api/v1/users/{sample_user.id}")
           assert response.status_code == 200
           data = response.json()
           assert data["data"]["username"] == sample_user.username
       
       def test_user_not_found(self, client):
           """Test d'utilisateur non trouvé"""
           response = client.get("/api/v1/users/nonexistent")
           assert response.status_code == 404
   ```

### Navigation vers Version Complète

Pour une implémentation complète :
- [Architecture de tests](#31-architecture-de-tests) pour la structure avancée
- [Tests unitaires](#32-tests-unitaires-avec-pytest) pour les techniques avancées
- [Tests d'intégration](#33-tests-dintégration) pour les APIs et bases de données
- [Tests E2E](#34-tests-end-to-end) pour les workflows complets
- [Qualité de code](#35-qualité-de-code-et-linting) pour les outils d'analyse
- [CI/CD](#36-cicd-et-automatisation) pour l'automatisation complète


## Cours Complet

### 3.1 Architecture de Tests

L'architecture de tests de Brawl Anything suit une approche pyramidale avec des tests rapides et nombreux à la base, et des tests plus lents mais complets au sommet. Cette structure garantit une feedback loop rapide pour les développeurs tout en maintenant une couverture complète.

#### Pyramide de Tests pour Brawl Anything

```python
# tests/architecture.py
from typing import Dict, List, Optional, Any
from enum import Enum
from dataclasses import dataclass
import pytest
from abc import ABC, abstractmethod

class TestLevel(Enum):
    """Niveaux de tests dans la pyramide"""
    UNIT = "unit"                    # 70% des tests - Rapides, isolés
    INTEGRATION = "integration"      # 20% des tests - Composants ensemble
    E2E = "e2e"                     # 10% des tests - Workflows complets
    PERFORMANCE = "performance"      # Tests de charge et performance
    SECURITY = "security"           # Tests de sécurité
    SMOKE = "smoke"                 # Tests de fumée pour déploiement

class TestCategory(Enum):
    """Catégories de tests métier"""
    USER_MANAGEMENT = "user_management"
    CHARACTER_SYSTEM = "character_system"
    BATTLE_ENGINE = "battle_engine"
    AI_INTEGRATION = "ai_integration"
    AUTHENTICATION = "authentication"
    API_ENDPOINTS = "api_endpoints"
    DATABASE_OPERATIONS = "database_operations"
    EXTERNAL_SERVICES = "external_services"

@dataclass
class TestMetrics:
    """Métriques de tests"""
    total_tests: int = 0
    passed_tests: int = 0
    failed_tests: int = 0
    skipped_tests: int = 0
    coverage_percentage: float = 0.0
    execution_time: float = 0.0
    
    @property
    def success_rate(self) -> float:
        """Taux de réussite des tests"""
        if self.total_tests == 0:
            return 0.0
        return (self.passed_tests / self.total_tests) * 100

class TestConfiguration:
    """Configuration centralisée des tests"""
    
    def __init__(self):
        self.database_url = "sqlite:///./test_brawl_anything.db"
        self.redis_url = "redis://localhost:6379/1"
        self.test_data_path = "tests/fixtures"
        self.coverage_threshold = 90.0
        self.max_test_duration = 300  # 5 minutes max
        
        # Configuration par environnement
        self.environments = {
            "unit": {
                "database": "memory",
                "external_services": "mocked",
                "parallel_execution": True,
                "timeout": 30
            },
            "integration": {
                "database": "test_db",
                "external_services": "stubbed",
                "parallel_execution": False,
                "timeout": 120
            },
            "e2e": {
                "database": "test_db",
                "external_services": "real",
                "parallel_execution": False,
                "timeout": 300
            }
        }
    
    def get_config(self, test_level: TestLevel) -> Dict[str, Any]:
        """Obtenir la configuration pour un niveau de test"""
        return self.environments.get(test_level.value, {})

class TestDataManager:
    """Gestionnaire de données de test"""
    
    def __init__(self, data_path: str = "tests/fixtures"):
        self.data_path = data_path
        self.test_data = {}
        self.load_test_data()
    
    def load_test_data(self):
        """Charger les données de test depuis les fichiers"""
        import json
        import os
        
        fixture_files = {
            "users": "users.json",
            "characters": "characters.json",
            "battles": "battles.json",
            "abilities": "abilities.json"
        }
        
        for key, filename in fixture_files.items():
            file_path = os.path.join(self.data_path, filename)
            if os.path.exists(file_path):
                with open(file_path, 'r') as f:
                    self.test_data[key] = json.load(f)
            else:
                self.test_data[key] = []
    
    def get_test_user(self, user_type: str = "standard") -> Dict[str, Any]:
        """Obtenir un utilisateur de test"""
        users = self.test_data.get("users", [])
        for user in users:
            if user.get("type") == user_type:
                return user.copy()
        
        # Utilisateur par défaut si non trouvé
        return {
            "username": f"test_user_{user_type}",
            "email": f"test_{user_type}@brawlanything.com",
            "password": "TestPassword123!",
            "display_name": f"Test {user_type.title()}",
            "type": user_type
        }
    
    def get_test_character(self, character_type: str = "warrior") -> Dict[str, Any]:
        """Obtenir un personnage de test"""
        characters = self.test_data.get("characters", [])
        for character in characters:
            if character.get("character_type") == character_type:
                return character.copy()
        
        # Personnage par défaut
        return {
            "name": f"Test {character_type.title()}",
            "character_type": character_type,
            "rarity": "common",
            "health": 100,
            "attack": 80,
            "defense": 70,
            "speed": 60
        }
    
    def get_test_battle_scenario(self, scenario_type: str = "1v1") -> Dict[str, Any]:
        """Obtenir un scénario de combat de test"""
        battles = self.test_data.get("battles", [])
        for battle in battles:
            if battle.get("type") == scenario_type:
                return battle.copy()
        
        # Scénario par défaut
        return {
            "type": scenario_type,
            "max_participants": 2 if scenario_type == "1v1" else 4,
            "duration_limit": 300,
            "victory_conditions": ["health_depletion", "timeout"]
        }

class TestEnvironmentManager:
    """Gestionnaire d'environnements de test"""
    
    def __init__(self, config: TestConfiguration):
        self.config = config
        self.active_environments = {}
    
    async def setup_environment(self, test_level: TestLevel) -> Dict[str, Any]:
        """Configurer un environnement de test"""
        env_config = self.config.get_config(test_level)
        environment = {}
        
        # Configuration de la base de données
        if env_config.get("database") == "memory":
            environment["database"] = await self._setup_memory_database()
        elif env_config.get("database") == "test_db":
            environment["database"] = await self._setup_test_database()
        
        # Configuration des services externes
        if env_config.get("external_services") == "mocked":
            environment["external_services"] = self._setup_mocked_services()
        elif env_config.get("external_services") == "stubbed":
            environment["external_services"] = self._setup_stubbed_services()
        
        # Configuration du cache
        environment["cache"] = await self._setup_test_cache()
        
        self.active_environments[test_level] = environment
        return environment
    
    async def _setup_memory_database(self) -> Any:
        """Configurer une base de données en mémoire"""
        from sqlalchemy import create_engine
        from sqlalchemy.orm import sessionmaker
        from app.database import Base
        
        engine = create_engine("sqlite:///:memory:", echo=False)
        Base.metadata.create_all(bind=engine)
        SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
        
        return {
            "engine": engine,
            "session_factory": SessionLocal
        }
    
    async def _setup_test_database(self) -> Any:
        """Configurer une base de données de test persistante"""
        from sqlalchemy import create_engine
        from sqlalchemy.orm import sessionmaker
        from app.database import Base
        
        engine = create_engine(self.config.database_url, echo=False)
        Base.metadata.drop_all(bind=engine)
        Base.metadata.create_all(bind=engine)
        SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
        
        return {
            "engine": engine,
            "session_factory": SessionLocal
        }
    
    def _setup_mocked_services(self) -> Dict[str, Any]:
        """Configurer des services mockés"""
        from unittest.mock import Mock, AsyncMock
        
        return {
            "openai_client": Mock(),
            "firebase_client": Mock(),
            "nakama_client": Mock(),
            "email_service": AsyncMock(),
            "payment_service": Mock()
        }
    
    def _setup_stubbed_services(self) -> Dict[str, Any]:
        """Configurer des services avec des stubs"""
        # Implémentation de stubs plus réalistes
        return {
            "openai_client": self._create_openai_stub(),
            "firebase_client": self._create_firebase_stub(),
            "nakama_client": self._create_nakama_stub()
        }
    
    async def _setup_test_cache(self) -> Any:
        """Configurer un cache de test"""
        try:
            import redis.asyncio as redis
            cache_client = redis.from_url(self.config.redis_url)
            await cache_client.flushdb()  # Nettoyer le cache de test
            return cache_client
        except Exception:
            # Fallback vers un cache en mémoire
            return {}
    
    def _create_openai_stub(self) -> Any:
        """Créer un stub pour OpenAI"""
        class OpenAIStub:
            async def create_character(self, prompt: str) -> Dict[str, Any]:
                return {
                    "name": "Generated Warrior",
                    "description": "A brave warrior generated by AI",
                    "stats": {"health": 100, "attack": 80, "defense": 70}
                }
            
            async def generate_battle_narrative(self, battle_data: Dict) -> str:
                return "Epic battle narrative generated by AI"
        
        return OpenAIStub()
    
    def _create_firebase_stub(self) -> Any:
        """Créer un stub pour Firebase"""
        class FirebaseStub:
            def __init__(self):
                self.data = {}
            
            async def save_user_data(self, user_id: str, data: Dict) -> bool:
                self.data[user_id] = data
                return True
            
            async def get_user_data(self, user_id: str) -> Optional[Dict]:
                return self.data.get(user_id)
        
        return FirebaseStub()
    
    def _create_nakama_stub(self) -> Any:
        """Créer un stub pour Nakama"""
        class NakamaStub:
            def __init__(self):
                self.sessions = {}
                self.matches = {}
            
            async def create_match(self, match_config: Dict) -> str:
                match_id = f"match_{len(self.matches)}"
                self.matches[match_id] = match_config
                return match_id
            
            async def join_match(self, match_id: str, user_id: str) -> bool:
                if match_id in self.matches:
                    return True
                return False
        
        return NakamaStub()
    
    async def cleanup_environment(self, test_level: TestLevel):
        """Nettoyer un environnement de test"""
        if test_level in self.active_environments:
            environment = self.active_environments[test_level]
            
            # Nettoyer la base de données
            if "database" in environment:
                db_config = environment["database"]
                if "engine" in db_config:
                    db_config["engine"].dispose()
            
            # Nettoyer le cache
            if "cache" in environment and hasattr(environment["cache"], "close"):
                await environment["cache"].close()
            
            del self.active_environments[test_level]

class BaseTestCase(ABC):
    """Classe de base pour tous les tests"""
    
    def __init__(self):
        self.config = TestConfiguration()
        self.data_manager = TestDataManager()
        self.env_manager = TestEnvironmentManager(self.config)
        self.metrics = TestMetrics()
    
    @abstractmethod
    def get_test_level(self) -> TestLevel:
        """Retourner le niveau de test"""
        pass
    
    @abstractmethod
    def get_test_category(self) -> TestCategory:
        """Retourner la catégorie de test"""
        pass
    
    async def setup_method(self):
        """Configuration avant chaque test"""
        test_level = self.get_test_level()
        self.environment = await self.env_manager.setup_environment(test_level)
    
    async def teardown_method(self):
        """Nettoyage après chaque test"""
        test_level = self.get_test_level()
        await self.env_manager.cleanup_environment(test_level)
    
    def assert_api_response(self, response, expected_status: int = 200, 
                          expected_success: bool = True):
        """Assertion standardisée pour les réponses API"""
        assert response.status_code == expected_status, \
            f"Expected status {expected_status}, got {response.status_code}"
        
        if response.headers.get("content-type", "").startswith("application/json"):
            data = response.json()
            assert "success" in data, "Response missing 'success' field"
            assert data["success"] == expected_success, \
                f"Expected success={expected_success}, got {data['success']}"
            
            if not expected_success:
                assert "error" in data, "Error response missing 'error' field"
    
    def assert_database_state(self, session, model_class, expected_count: int, 
                            filters: Dict[str, Any] = None):
        """Assertion pour l'état de la base de données"""
        query = session.query(model_class)
        
        if filters:
            for field, value in filters.items():
                query = query.filter(getattr(model_class, field) == value)
        
        actual_count = query.count()
        assert actual_count == expected_count, \
            f"Expected {expected_count} {model_class.__name__} records, got {actual_count}"

# Classes de base spécialisées
class UnitTestCase(BaseTestCase):
    """Classe de base pour les tests unitaires"""
    
    def get_test_level(self) -> TestLevel:
        return TestLevel.UNIT
    
    def get_test_category(self) -> TestCategory:
        return TestCategory.API_ENDPOINTS  # Par défaut

class IntegrationTestCase(BaseTestCase):
    """Classe de base pour les tests d'intégration"""
    
    def get_test_level(self) -> TestLevel:
        return TestLevel.INTEGRATION
    
    def get_test_category(self) -> TestCategory:
        return TestCategory.API_ENDPOINTS  # Par défaut

class E2ETestCase(BaseTestCase):
    """Classe de base pour les tests end-to-end"""
    
    def get_test_level(self) -> TestLevel:
        return TestLevel.E2E
    
    def get_test_category(self) -> TestCategory:
        return TestCategory.USER_MANAGEMENT  # Par défaut

# Décorateurs pour les tests
def test_category(category: TestCategory):
    """Décorateur pour marquer la catégorie d'un test"""
    def decorator(func):
        func._test_category = category
        return func
    return decorator

def test_level(level: TestLevel):
    """Décorateur pour marquer le niveau d'un test"""
    def decorator(func):
        func._test_level = level
        return func
    return decorator

def requires_external_service(service_name: str):
    """Décorateur pour les tests nécessitant un service externe"""
    def decorator(func):
        func._requires_external = service_name
        return pytest.mark.external(func)
    return decorator

def slow_test(func):
    """Décorateur pour les tests lents"""
    return pytest.mark.slow(func)

# Utilitaires de test
class TestUtils:
    """Utilitaires pour les tests"""
    
    @staticmethod
    def generate_test_email(prefix: str = "test") -> str:
        """Générer un email de test unique"""
        import uuid
        return f"{prefix}_{uuid.uuid4().hex[:8]}@brawlanything.test"
    
    @staticmethod
    def generate_test_username(prefix: str = "user") -> str:
        """Générer un nom d'utilisateur de test unique"""
        import uuid
        return f"{prefix}_{uuid.uuid4().hex[:8]}"
    
    @staticmethod
    def create_test_jwt_token(user_data: Dict[str, Any], 
                            secret: str = "test_secret") -> str:
        """Créer un token JWT de test"""
        import jwt
        from datetime import datetime, timedelta
        
        payload = {
            "user_id": user_data.get("id"),
            "username": user_data.get("username"),
            "exp": datetime.utcnow() + timedelta(hours=1)
        }
        
        return jwt.encode(payload, secret, algorithm="HS256")
    
    @staticmethod
    def mock_async_function(return_value: Any = None, side_effect: Any = None):
        """Créer un mock pour une fonction async"""
        from unittest.mock import AsyncMock
        
        mock = AsyncMock()
        if return_value is not None:
            mock.return_value = return_value
        if side_effect is not None:
            mock.side_effect = side_effect
        
        return mock
    
    @staticmethod
    def assert_datetime_close(dt1: datetime, dt2: datetime, 
                            tolerance_seconds: int = 5):
        """Vérifier que deux datetimes sont proches"""
        from datetime import timedelta
        
        diff = abs((dt1 - dt2).total_seconds())
        assert diff <= tolerance_seconds, \
            f"Datetimes differ by {diff} seconds, tolerance is {tolerance_seconds}"
    
    @staticmethod
    def wait_for_condition(condition_func: callable, timeout: int = 10, 
                          interval: float = 0.1) -> bool:
        """Attendre qu'une condition soit vraie"""
        import time
        
        start_time = time.time()
        while time.time() - start_time < timeout:
            if condition_func():
                return True
            time.sleep(interval)
        
        return False

# Configuration globale des tests
test_config = TestConfiguration()
test_data_manager = TestDataManager()
test_env_manager = TestEnvironmentManager(test_config)
test_utils = TestUtils()
```

Cette architecture de tests fournit une base solide et extensible pour tous les types de tests dans Brawl Anything. Elle sépare clairement les responsabilités, facilite la maintenance, et garantit une exécution fiable des tests à tous les niveaux.


### 3.2 Tests Unitaires avec Pytest

Les tests unitaires de Brawl Anything utilisent pytest avec des fixtures avancées, des mocks intelligents, et des assertions personnalisées pour tester chaque composant de manière isolée et efficace.

#### Tests des Modèles et Services

```python
# tests/unit/test_user_model.py
import pytest
from datetime import datetime, timedelta
from unittest.mock import Mock, patch
from sqlalchemy.exc import IntegrityError

from app.models.user import User, UserRole, UserStatus
from app.services.user_service import UserService
from app.schemas.user import UserCreate, UserUpdate
from tests.architecture import UnitTestCase, test_category, TestCategory

class TestUserModel(UnitTestCase):
    """Tests unitaires pour le modèle User"""
    
    def get_test_category(self) -> TestCategory:
        return TestCategory.USER_MANAGEMENT
    
    def test_user_creation_valid_data(self):
        """Test de création d'utilisateur avec données valides"""
        user = User(
            username="testuser",
            email="test@example.com",
            hashed_password="hashed_password_here",
            display_name="Test User"
        )
        
        assert user.username == "testuser"
        assert user.email == "test@example.com"
        assert user.display_name == "Test User"
        assert user.role == UserRole.PLAYER
        assert user.status == UserStatus.ACTIVE
        assert user.is_active is True
        assert user.level == 1
        assert user.experience == 0
        assert isinstance(user.created_at, datetime)
    
    def test_user_password_hashing(self):
        """Test du hachage de mot de passe"""
        user = User(
            username="testuser",
            email="test@example.com"
        )
        
        # Test de définition du mot de passe
        user.set_password("plaintext_password")
        assert user.hashed_password != "plaintext_password"
        assert user.hashed_password is not None
        assert len(user.hashed_password) > 20  # Hash bcrypt
        
        # Test de vérification du mot de passe
        assert user.verify_password("plaintext_password") is True
        assert user.verify_password("wrong_password") is False
    
    def test_user_experience_and_leveling(self):
        """Test du système d'expérience et de niveau"""
        user = User(username="testuser", email="test@example.com")
        
        # Test d'ajout d'expérience
        initial_level = user.level
        user.add_experience(500)
        
        assert user.experience == 500
        # Le niveau peut changer selon la formule de progression
        
        # Test de montée de niveau
        user.add_experience(2000)  # Assez pour monter de niveau
        assert user.level > initial_level
        assert user.experience >= 2500
    
    def test_user_validation_constraints(self):
        """Test des contraintes de validation"""
        # Username trop court
        with pytest.raises(ValueError, match="Username must be at least 3 characters"):
            User(username="ab", email="test@example.com")
        
        # Username trop long
        with pytest.raises(ValueError, match="Username must be at most 20 characters"):
            User(username="a" * 21, email="test@example.com")
        
        # Email invalide
        with pytest.raises(ValueError, match="Invalid email format"):
            User(username="testuser", email="invalid-email")
        
        # Username avec caractères invalides
        with pytest.raises(ValueError, match="Username contains invalid characters"):
            User(username="test@user", email="test@example.com")
    
    def test_user_permissions(self):
        """Test du système de permissions"""
        # Utilisateur normal
        user = User(username="player", email="player@example.com", role=UserRole.PLAYER)
        assert user.has_permission("character.create") is True
        assert user.has_permission("user.admin") is False
        
        # Administrateur
        admin = User(username="admin", email="admin@example.com", role=UserRole.ADMIN)
        assert admin.has_permission("character.create") is True
        assert admin.has_permission("user.admin") is True
        assert admin.has_permission("system.config") is True
    
    def test_user_statistics_calculation(self):
        """Test du calcul des statistiques utilisateur"""
        user = User(username="testuser", email="test@example.com")
        
        # Simuler des données de combat
        user.battles_fought = 10
        user.battles_won = 7
        user.total_damage_dealt = 5000
        user.total_damage_received = 3000
        
        stats = user.calculate_statistics()
        
        assert stats["win_rate"] == 0.7
        assert stats["average_damage_per_battle"] == 500.0
        assert stats["damage_efficiency"] == pytest.approx(1.67, rel=1e-2)
        assert "combat_rating" in stats

class TestCharacterModel(UnitTestCase):
    """Tests unitaires pour le modèle Character"""
    
    def get_test_category(self) -> TestCategory:
        return TestCategory.CHARACTER_SYSTEM
    
    def test_character_creation(self, sample_user):
        """Test de création de personnage"""
        from app.models.character import Character, CharacterType, CharacterRarity
        
        character = Character(
            name="Shadow Warrior",
            character_type=CharacterType.ASSASSIN,
            rarity=CharacterRarity.EPIC,
            user_id=sample_user.id,
            health=850,
            attack=95,
            defense=70,
            speed=88
        )
        
        assert character.name == "Shadow Warrior"
        assert character.character_type == CharacterType.ASSASSIN
        assert character.rarity == CharacterRarity.EPIC
        assert character.level == 1
        assert character.experience == 0
        assert character.combat_power > 0
    
    def test_character_combat_power_calculation(self):
        """Test du calcul de puissance de combat"""
        from app.models.character import Character, CharacterType
        
        character = Character(
            name="Test Warrior",
            character_type=CharacterType.WARRIOR,
            health=100,
            attack=80,
            defense=70,
            speed=60
        )
        
        # La formule de combat power doit être cohérente
        expected_power = (100 + 80 + 70 + 60) * 1.0  # Base multiplier
        assert character.combat_power == pytest.approx(expected_power, rel=1e-2)
        
        # Test avec bonus de rareté
        from app.models.character import CharacterRarity
        character.rarity = CharacterRarity.LEGENDARY
        assert character.combat_power > expected_power
    
    def test_character_leveling_system(self):
        """Test du système de montée de niveau des personnages"""
        from app.models.character import Character, CharacterType
        
        character = Character(
            name="Test Character",
            character_type=CharacterType.MAGE,
            health=80,
            attack=90,
            defense=60,
            speed=70
        )
        
        initial_stats = {
            "health": character.health,
            "attack": character.attack,
            "defense": character.defense,
            "speed": character.speed
        }
        
        # Monter de niveau
        character.level_up()
        
        # Vérifier que les stats ont augmenté
        assert character.level == 2
        assert character.health > initial_stats["health"]
        assert character.attack > initial_stats["attack"]
        assert character.defense > initial_stats["defense"]
        assert character.speed > initial_stats["speed"]
    
    def test_character_abilities_system(self):
        """Test du système de capacités des personnages"""
        from app.models.character import Character, CharacterType
        from app.models.ability import Ability, AbilityType
        
        character = Character(
            name="Mage Character",
            character_type=CharacterType.MAGE
        )
        
        # Ajouter une capacité
        fireball = Ability(
            name="Fireball",
            ability_type=AbilityType.OFFENSIVE,
            damage=50,
            mana_cost=20,
            cooldown=3
        )
        
        character.add_ability(fireball)
        
        assert len(character.abilities) == 1
        assert character.abilities[0].name == "Fireball"
        assert character.can_use_ability(fireball) is True
        
        # Test d'utilisation de capacité
        character.current_mana = 100
        result = character.use_ability(fireball)
        
        assert result is True
        assert character.current_mana == 80  # 100 - 20
        assert character.ability_cooldowns[fireball.id] > 0

class TestUserService(UnitTestCase):
    """Tests unitaires pour UserService"""
    
    def get_test_category(self) -> TestCategory:
        return TestCategory.USER_MANAGEMENT
    
    @pytest.fixture
    def mock_db_session(self):
        """Mock de session de base de données"""
        from unittest.mock import Mock
        session = Mock()
        session.add = Mock()
        session.commit = Mock()
        session.refresh = Mock()
        session.query = Mock()
        return session
    
    @pytest.fixture
    def user_service(self, mock_db_session):
        """Service utilisateur avec dépendances mockées"""
        service = UserService()
        service.db = mock_db_session
        return service
    
    async def test_create_user_success(self, user_service, mock_db_session):
        """Test de création d'utilisateur réussie"""
        user_data = UserCreate(
            username="newuser",
            email="new@example.com",
            password="SecurePassword123!"
        )
        
        # Mock du retour de base de données
        mock_user = User(
            id="user_123",
            username=user_data.username,
            email=user_data.email
        )
        mock_db_session.refresh.side_effect = lambda obj: setattr(obj, 'id', 'user_123')
        
        # Test de création
        result = await user_service.create_user(user_data)
        
        # Vérifications
        assert result is not None
        assert result.username == user_data.username
        assert result.email == user_data.email
        mock_db_session.add.assert_called_once()
        mock_db_session.commit.assert_called_once()
    
    async def test_create_user_duplicate_username(self, user_service, mock_db_session):
        """Test de création d'utilisateur avec username dupliqué"""
        from sqlalchemy.exc import IntegrityError
        
        user_data = UserCreate(
            username="existinguser",
            email="new@example.com",
            password="SecurePassword123!"
        )
        
        # Mock d'erreur d'intégrité
        mock_db_session.commit.side_effect = IntegrityError("", "", "")
        
        # Test de création
        with pytest.raises(ValueError, match="Username or email already exists"):
            await user_service.create_user(user_data)
    
    async def test_authenticate_user_success(self, user_service):
        """Test d'authentification réussie"""
        # Mock d'utilisateur existant
        mock_user = User(
            username="testuser",
            email="test@example.com",
            status=UserStatus.ACTIVE
        )
        mock_user.set_password("correct_password")
        
        with patch.object(user_service, 'get_user_by_username', return_value=mock_user):
            result = await user_service.authenticate_user("testuser", "correct_password")
            
            assert result is not None
            assert result.username == "testuser"
    
    async def test_authenticate_user_wrong_password(self, user_service):
        """Test d'authentification avec mauvais mot de passe"""
        mock_user = User(
            username="testuser",
            email="test@example.com",
            status=UserStatus.ACTIVE
        )
        mock_user.set_password("correct_password")
        
        with patch.object(user_service, 'get_user_by_username', return_value=mock_user):
            result = await user_service.authenticate_user("testuser", "wrong_password")
            
            assert result is None
    
    async def test_authenticate_user_inactive_account(self, user_service):
        """Test d'authentification avec compte inactif"""
        mock_user = User(
            username="testuser",
            email="test@example.com",
            status=UserStatus.SUSPENDED
        )
        mock_user.set_password("correct_password")
        
        with patch.object(user_service, 'get_user_by_username', return_value=mock_user):
            with pytest.raises(ValueError, match="Account is not active"):
                await user_service.authenticate_user("testuser", "correct_password")

class TestBattleEngine(UnitTestCase):
    """Tests unitaires pour le moteur de combat"""
    
    def get_test_category(self) -> TestCategory:
        return TestCategory.BATTLE_ENGINE
    
    @pytest.fixture
    def battle_engine(self):
        """Instance du moteur de combat"""
        from app.services.battle_engine import BattleEngine
        return BattleEngine()
    
    @pytest.fixture
    def sample_characters(self):
        """Personnages de test pour les combats"""
        from app.models.character import Character, CharacterType
        
        warrior = Character(
            name="Test Warrior",
            character_type=CharacterType.WARRIOR,
            health=120,
            attack=85,
            defense=80,
            speed=60
        )
        
        assassin = Character(
            name="Test Assassin",
            character_type=CharacterType.ASSASSIN,
            health=80,
            attack=100,
            defense=50,
            speed=95
        )
        
        return [warrior, assassin]
    
    def test_battle_initialization(self, battle_engine, sample_characters):
        """Test d'initialisation d'un combat"""
        battle = battle_engine.create_battle(
            participants=sample_characters,
            battle_type="1v1"
        )
        
        assert battle is not None
        assert len(battle.participants) == 2
        assert battle.status == "waiting"
        assert battle.current_turn == 0
    
    def test_turn_order_calculation(self, battle_engine, sample_characters):
        """Test du calcul de l'ordre des tours"""
        battle = battle_engine.create_battle(sample_characters, "1v1")
        turn_order = battle_engine.calculate_turn_order(battle)
        
        # L'assassin (speed=95) devrait jouer avant le guerrier (speed=60)
        assert turn_order[0].name == "Test Assassin"
        assert turn_order[1].name == "Test Warrior"
    
    def test_damage_calculation(self, battle_engine, sample_characters):
        """Test du calcul de dégâts"""
        attacker = sample_characters[1]  # Assassin
        defender = sample_characters[0]  # Warrior
        
        damage = battle_engine.calculate_damage(
            attacker=attacker,
            defender=defender,
            ability=None  # Attaque de base
        )
        
        # Formule de base : (attack - defense/2) * random_factor
        expected_min = (attacker.attack - defender.defense // 2) * 0.8
        expected_max = (attacker.attack - defender.defense // 2) * 1.2
        
        assert expected_min <= damage <= expected_max
        assert damage > 0
    
    def test_critical_hit_calculation(self, battle_engine, sample_characters):
        """Test du calcul de coups critiques"""
        attacker = sample_characters[1]  # Assassin (high speed = high crit chance)
        
        # Simuler plusieurs attaques pour tester les critiques
        critical_hits = 0
        total_attacks = 100
        
        for _ in range(total_attacks):
            is_critical = battle_engine.calculate_critical_hit(attacker)
            if is_critical:
                critical_hits += 1
        
        # Les assassins devraient avoir un taux de critique plus élevé
        crit_rate = critical_hits / total_attacks
        assert 0.1 <= crit_rate <= 0.4  # Entre 10% et 40%
    
    def test_battle_victory_conditions(self, battle_engine, sample_characters):
        """Test des conditions de victoire"""
        battle = battle_engine.create_battle(sample_characters, "1v1")
        
        # Simuler la mort d'un personnage
        sample_characters[0].current_health = 0
        
        winner = battle_engine.check_victory_conditions(battle)
        
        assert winner is not None
        assert winner.name == "Test Assassin"
        assert battle.status == "finished"

class TestAIIntegration(UnitTestCase):
    """Tests unitaires pour l'intégration IA"""
    
    def get_test_category(self) -> TestCategory:
        return TestCategory.AI_INTEGRATION
    
    @pytest.fixture
    def ai_service(self):
        """Service IA avec mocks"""
        from app.services.ai_service import AIService
        service = AIService()
        
        # Mock du client OpenAI
        service.openai_client = Mock()
        return service
    
    async def test_character_generation(self, ai_service):
        """Test de génération de personnage par IA"""
        # Mock de la réponse OpenAI
        mock_response = {
            "choices": [{
                "message": {
                    "content": '{"name": "Flame Guardian", "type": "warrior", "description": "A brave guardian"}'
                }
            }]
        }
        ai_service.openai_client.chat.completions.create.return_value = mock_response
        
        # Test de génération
        character_data = await ai_service.generate_character(
            prompt="Create a fire-based warrior",
            user_preferences={"type": "warrior", "element": "fire"}
        )
        
        assert character_data is not None
        assert character_data["name"] == "Flame Guardian"
        assert character_data["type"] == "warrior"
        assert "description" in character_data
    
    async def test_battle_narrative_generation(self, ai_service):
        """Test de génération de narratif de combat"""
        battle_data = {
            "participants": ["Fire Warrior", "Ice Mage"],
            "actions": [
                {"actor": "Fire Warrior", "action": "attack", "target": "Ice Mage"},
                {"actor": "Ice Mage", "action": "cast_spell", "spell": "Ice Bolt"}
            ]
        }
        
        # Mock de la réponse
        mock_response = {
            "choices": [{
                "message": {
                    "content": "The Fire Warrior charges forward with blazing sword..."
                }
            }]
        }
        ai_service.openai_client.chat.completions.create.return_value = mock_response
        
        narrative = await ai_service.generate_battle_narrative(battle_data)
        
        assert narrative is not None
        assert "Fire Warrior" in narrative
        assert len(narrative) > 50  # Narratif substantiel
    
    async def test_ai_error_handling(self, ai_service):
        """Test de gestion d'erreurs IA"""
        # Mock d'erreur OpenAI
        ai_service.openai_client.chat.completions.create.side_effect = Exception("API Error")
        
        # Test de gestion d'erreur
        with pytest.raises(Exception, match="Failed to generate character"):
            await ai_service.generate_character("test prompt")

# Tests de performance unitaires
class TestPerformance(UnitTestCase):
    """Tests de performance unitaires"""
    
    @pytest.mark.slow
    def test_user_creation_performance(self):
        """Test de performance de création d'utilisateur"""
        import time
        
        start_time = time.time()
        
        # Créer plusieurs utilisateurs
        users = []
        for i in range(100):
            user = User(
                username=f"user_{i}",
                email=f"user_{i}@example.com"
            )
            users.append(user)
        
        end_time = time.time()
        duration = end_time - start_time
        
        # Doit créer 100 utilisateurs en moins d'1 seconde
        assert duration < 1.0
        assert len(users) == 100
    
    @pytest.mark.slow
    def test_combat_calculation_performance(self):
        """Test de performance des calculs de combat"""
        from app.services.battle_engine import BattleEngine
        from app.models.character import Character, CharacterType
        import time
        
        engine = BattleEngine()
        
        # Créer des personnages de test
        characters = []
        for i in range(10):
            char = Character(
                name=f"Character_{i}",
                character_type=CharacterType.WARRIOR,
                health=100,
                attack=80,
                defense=70,
                speed=60
            )
            characters.append(char)
        
        start_time = time.time()
        
        # Simuler 1000 calculs de dégâts
        for _ in range(1000):
            attacker = characters[0]
            defender = characters[1]
            damage = engine.calculate_damage(attacker, defender)
            assert damage > 0
        
        end_time = time.time()
        duration = end_time - start_time
        
        # 1000 calculs en moins de 0.5 seconde
        assert duration < 0.5
```

### 3.3 Tests d'Intégration

Les tests d'intégration de Brawl Anything vérifient l'interaction entre les composants, les APIs, et les services externes avec des environnements de test réalistes.

#### Tests d'API et Base de Données

```python
# tests/integration/test_user_api.py
import pytest
import json
from fastapi.testclient import TestClient
from sqlalchemy.orm import Session

from tests.architecture import IntegrationTestCase, test_category, TestCategory
from app.models.user import User, UserRole, UserStatus
from app.schemas.user import UserCreate, UserUpdate

class TestUserAPI(IntegrationTestCase):
    """Tests d'intégration pour l'API utilisateur"""
    
    def get_test_category(self) -> TestCategory:
        return TestCategory.USER_MANAGEMENT
    
    def test_user_registration_flow(self, client: TestClient, db_session: Session):
        """Test du flux complet d'inscription utilisateur"""
        # Données d'inscription
        user_data = {
            "username": "newplayer",
            "email": "newplayer@brawlanything.com",
            "password": "SecurePassword123!",
            "display_name": "New Player"
        }
        
        # Test d'inscription
        response = client.post("/api/v1/auth/register", json=user_data)
        
        # Vérifications de la réponse
        self.assert_api_response(response, 201, True)
        data = response.json()
        
        assert data["data"]["username"] == user_data["username"]
        assert data["data"]["email"] == user_data["email"]
        assert data["data"]["display_name"] == user_data["display_name"]
        assert "id" in data["data"]
        assert "password" not in data["data"]  # Mot de passe non exposé
        
        # Vérifier en base de données
        user_in_db = db_session.query(User).filter(
            User.username == user_data["username"]
        ).first()
        
        assert user_in_db is not None
        assert user_in_db.email == user_data["email"]
        assert user_in_db.verify_password(user_data["password"]) is True
        assert user_in_db.status == UserStatus.ACTIVE
    
    def test_user_login_flow(self, client: TestClient, sample_user: User):
        """Test du flux de connexion utilisateur"""
        # Données de connexion
        login_data = {
            "username": sample_user.username,
            "password": "test_password"  # Mot de passe du fixture
        }
        
        # Test de connexion
        response = client.post("/api/v1/auth/login", json=login_data)
        
        # Vérifications
        self.assert_api_response(response, 200, True)
        data = response.json()
        
        assert "access_token" in data["data"]
        assert "refresh_token" in data["data"]
        assert data["data"]["token_type"] == "bearer"
        assert data["data"]["user"]["id"] == str(sample_user.id)
        
        # Vérifier que le token est valide
        token = data["data"]["access_token"]
        headers = {"Authorization": f"Bearer {token}"}
        
        profile_response = client.get("/api/v1/users/me", headers=headers)
        self.assert_api_response(profile_response, 200, True)
    
    def test_user_profile_management(self, client: TestClient, authenticated_user):
        """Test de gestion du profil utilisateur"""
        user, headers = authenticated_user
        
        # Test de récupération du profil
        response = client.get("/api/v1/users/me", headers=headers)
        self.assert_api_response(response, 200, True)
        
        profile_data = response.json()["data"]
        assert profile_data["id"] == str(user.id)
        assert profile_data["username"] == user.username
        
        # Test de mise à jour du profil
        update_data = {
            "display_name": "Updated Display Name",
            "preferences": {
                "theme": "dark",
                "notifications": True
            }
        }
        
        update_response = client.patch(
            "/api/v1/users/me", 
            json=update_data, 
            headers=headers
        )
        self.assert_api_response(update_response, 200, True)
        
        updated_profile = update_response.json()["data"]
        assert updated_profile["display_name"] == update_data["display_name"]
        assert updated_profile["preferences"] == update_data["preferences"]
    
    def test_user_list_with_pagination(self, client: TestClient, admin_user_headers):
        """Test de liste d'utilisateurs avec pagination"""
        # Créer plusieurs utilisateurs de test
        for i in range(25):
            client.post("/api/v1/users", json={
                "username": f"testuser_{i}",
                "email": f"test_{i}@example.com",
                "password": "TestPassword123!"
            })
        
        # Test de pagination
        response = client.get(
            "/api/v1/users?page=1&size=10", 
            headers=admin_user_headers
        )
        
        self.assert_api_response(response, 200, True)
        data = response.json()
        
        assert len(data["data"]) == 10
        assert data["pagination"]["page"] == 1
        assert data["pagination"]["size"] == 10
        assert data["pagination"]["total"] >= 25
        assert data["pagination"]["has_next"] is True
        
        # Test de la page suivante
        next_response = client.get(
            "/api/v1/users?page=2&size=10", 
            headers=admin_user_headers
        )
        
        self.assert_api_response(next_response, 200, True)
        next_data = next_response.json()
        
        assert len(next_data["data"]) == 10
        assert next_data["pagination"]["page"] == 2
        assert next_data["pagination"]["has_prev"] is True
    
    def test_user_search_functionality(self, client: TestClient, admin_user_headers):
        """Test de fonctionnalité de recherche d'utilisateurs"""
        # Créer des utilisateurs avec des noms spécifiques
        test_users = [
            {"username": "warrior_player", "email": "warrior@test.com"},
            {"username": "mage_master", "email": "mage@test.com"},
            {"username": "archer_ace", "email": "archer@test.com"}
        ]
        
        for user_data in test_users:
            user_data["password"] = "TestPassword123!"
            client.post("/api/v1/users", json=user_data)
        
        # Test de recherche par username
        search_response = client.get(
            "/api/v1/users?search=warrior", 
            headers=admin_user_headers
        )
        
        self.assert_api_response(search_response, 200, True)
        search_data = search_response.json()
        
        assert len(search_data["data"]) >= 1
        assert any("warrior" in user["username"].lower() for user in search_data["data"])
        
        # Test de recherche par email
        email_search_response = client.get(
            "/api/v1/users?search=mage@test.com", 
            headers=admin_user_headers
        )
        
        self.assert_api_response(email_search_response, 200, True)
        email_data = email_search_response.json()
        
        assert len(email_data["data"]) >= 1
        assert any("mage@test.com" in user["email"] for user in email_data["data"])

class TestCharacterAPI(IntegrationTestCase):
    """Tests d'intégration pour l'API personnages"""
    
    def get_test_category(self) -> TestCategory:
        return TestCategory.CHARACTER_SYSTEM
    
    def test_character_creation_flow(self, client: TestClient, authenticated_user):
        """Test du flux de création de personnage"""
        user, headers = authenticated_user
        
        # Données de création de personnage
        character_data = {
            "name": "Fire Warrior",
            "character_type": "warrior",
            "description": "A brave warrior wielding fire magic",
            "appearance": {
                "hair_color": "red",
                "eye_color": "orange",
                "skin_tone": "tan"
            }
        }
        
        # Test de création
        response = client.post(
            "/api/v1/characters", 
            json=character_data, 
            headers=headers
        )
        
        self.assert_api_response(response, 201, True)
        data = response.json()["data"]
        
        assert data["name"] == character_data["name"]
        assert data["character_type"] == character_data["character_type"]
        assert data["user_id"] == str(user.id)
        assert data["level"] == 1
        assert data["health"] > 0
        assert data["attack"] > 0
        assert data["defense"] > 0
        assert data["speed"] > 0
        assert "combat_power" in data
    
    def test_character_ai_generation(self, client: TestClient, authenticated_user):
        """Test de génération de personnage par IA"""
        user, headers = authenticated_user
        
        # Données pour génération IA
        generation_data = {
            "prompt": "Create a mystical ice mage with blue theme",
            "character_type": "mage",
            "preferences": {
                "element": "ice",
                "theme": "mystical",
                "power_level": "medium"
            }
        }
        
        # Test de génération
        response = client.post(
            "/api/v1/characters/generate", 
            json=generation_data, 
            headers=headers
        )
        
        self.assert_api_response(response, 201, True)
        data = response.json()["data"]
        
        assert data["character_type"] == "mage"
        assert data["user_id"] == str(user.id)
        assert "ice" in data["name"].lower() or "ice" in data["description"].lower()
        assert data["ai_generated"] is True
        assert "generation_prompt" in data
    
    def test_character_battle_preparation(self, client: TestClient, authenticated_user):
        """Test de préparation de personnage pour combat"""
        user, headers = authenticated_user
        
        # Créer un personnage
        character_response = client.post("/api/v1/characters", json={
            "name": "Battle Warrior",
            "character_type": "warrior"
        }, headers=headers)
        
        character_id = character_response.json()["data"]["id"]
        
        # Test de préparation pour combat
        prep_response = client.post(
            f"/api/v1/characters/{character_id}/prepare-battle",
            json={
                "battle_type": "1v1",
                "equipment": ["sword", "shield"],
                "abilities": ["power_strike", "defensive_stance"]
            },
            headers=headers
        )
        
        self.assert_api_response(prep_response, 200, True)
        prep_data = prep_response.json()["data"]
        
        assert prep_data["ready_for_battle"] is True
        assert "battle_stats" in prep_data
        assert prep_data["battle_stats"]["effective_health"] > 0
        assert prep_data["battle_stats"]["effective_attack"] > 0

class TestBattleAPI(IntegrationTestCase):
    """Tests d'intégration pour l'API de combat"""
    
    def get_test_category(self) -> TestCategory:
        return TestCategory.BATTLE_ENGINE
    
    def test_battle_creation_and_joining(self, client: TestClient, 
                                       authenticated_user, second_user):
        """Test de création et de participation à un combat"""
        user1, headers1 = authenticated_user
        user2, headers2 = second_user
        
        # Créer des personnages pour chaque utilisateur
        char1_response = client.post("/api/v1/characters", json={
            "name": "Warrior One",
            "character_type": "warrior"
        }, headers=headers1)
        char1_id = char1_response.json()["data"]["id"]
        
        char2_response = client.post("/api/v1/characters", json={
            "name": "Mage Two",
            "character_type": "mage"
        }, headers=headers2)
        char2_id = char2_response.json()["data"]["id"]
        
        # Créer un combat
        battle_response = client.post("/api/v1/battles", json={
            "battle_type": "1v1",
            "character_id": char1_id,
            "is_public": True
        }, headers=headers1)
        
        self.assert_api_response(battle_response, 201, True)
        battle_data = battle_response.json()["data"]
        battle_id = battle_data["id"]
        
        assert battle_data["status"] == "waiting"
        assert battle_data["battle_type"] == "1v1"
        assert len(battle_data["participants"]) == 1
        
        # Rejoindre le combat
        join_response = client.post(
            f"/api/v1/battles/{battle_id}/join",
            json={"character_id": char2_id},
            headers=headers2
        )
        
        self.assert_api_response(join_response, 200, True)
        join_data = join_response.json()["data"]
        
        assert join_data["status"] == "ready"
        assert len(join_data["participants"]) == 2
    
    def test_battle_execution_flow(self, client: TestClient, ready_battle):
        """Test du flux d'exécution de combat"""
        battle_id, user1_headers, user2_headers, char1_id, char2_id = ready_battle
        
        # Démarrer le combat
        start_response = client.post(
            f"/api/v1/battles/{battle_id}/start",
            headers=user1_headers
        )
        
        self.assert_api_response(start_response, 200, True)
        start_data = start_response.json()["data"]
        
        assert start_data["status"] == "active"
        assert "current_turn" in start_data
        assert "turn_order" in start_data
        
        # Exécuter une action de combat
        action_response = client.post(
            f"/api/v1/battles/{battle_id}/actions",
            json={
                "character_id": char1_id,
                "action_type": "attack",
                "target_id": char2_id
            },
            headers=user1_headers
        )
        
        self.assert_api_response(action_response, 200, True)
        action_data = action_response.json()["data"]
        
        assert "damage_dealt" in action_data
        assert "battle_log" in action_data
        assert action_data["action_executed"] is True
        
        # Vérifier l'état du combat après l'action
        status_response = client.get(
            f"/api/v1/battles/{battle_id}",
            headers=user1_headers
        )
        
        self.assert_api_response(status_response, 200, True)
        status_data = status_response.json()["data"]
        
        assert len(status_data["battle_log"]) > 0
        assert status_data["current_turn"] > 0

class TestExternalServiceIntegration(IntegrationTestCase):
    """Tests d'intégration avec les services externes"""
    
    @pytest.mark.external
    async def test_firebase_integration(self, client: TestClient, authenticated_user):
        """Test d'intégration avec Firebase"""
        user, headers = authenticated_user
        
        # Test de sauvegarde de données utilisateur sur Firebase
        save_response = client.post(
            "/api/v1/users/sync-firebase",
            json={"sync_preferences": True, "sync_progress": True},
            headers=headers
        )
        
        self.assert_api_response(save_response, 200, True)
        save_data = save_response.json()["data"]
        
        assert save_data["firebase_synced"] is True
        assert "sync_timestamp" in save_data
    
    @pytest.mark.external
    async def test_nakama_integration(self, client: TestClient, authenticated_user):
        """Test d'intégration avec Nakama"""
        user, headers = authenticated_user
        
        # Test de création de session Nakama
        session_response = client.post(
            "/api/v1/multiplayer/create-session",
            json={"session_type": "matchmaking"},
            headers=headers
        )
        
        self.assert_api_response(session_response, 201, True)
        session_data = session_response.json()["data"]
        
        assert "session_id" in session_data
        assert "nakama_token" in session_data
        assert session_data["status"] == "active"
    
    @pytest.mark.external
    async def test_ai_service_integration(self, client: TestClient, authenticated_user):
        """Test d'intégration avec les services IA"""
        user, headers = authenticated_user
        
        # Test de génération de contenu IA
        ai_response = client.post(
            "/api/v1/ai/generate-content",
            json={
                "content_type": "character_backstory",
                "parameters": {
                    "character_name": "Flame Guardian",
                    "character_type": "warrior",
                    "theme": "fire"
                }
            },
            headers=headers
        )
        
        self.assert_api_response(ai_response, 200, True)
        ai_data = ai_response.json()["data"]
        
        assert "generated_content" in ai_data
        assert len(ai_data["generated_content"]) > 100
        assert "generation_metadata" in ai_data

# Tests de performance d'intégration
class TestAPIPerformance(IntegrationTestCase):
    """Tests de performance des APIs"""
    
    @pytest.mark.slow
    def test_concurrent_user_creation(self, client: TestClient):
        """Test de création d'utilisateurs concurrents"""
        import asyncio
        import aiohttp
        import time
        
        async def create_user(session, user_index):
            """Créer un utilisateur de manière asynchrone"""
            user_data = {
                "username": f"concurrent_user_{user_index}",
                "email": f"concurrent_{user_index}@test.com",
                "password": "TestPassword123!"
            }
            
            async with session.post(
                "http://localhost:8000/api/v1/auth/register",
                json=user_data
            ) as response:
                return await response.json()
        
        async def run_concurrent_test():
            """Exécuter le test de concurrence"""
            async with aiohttp.ClientSession() as session:
                start_time = time.time()
                
                # Créer 50 utilisateurs en parallèle
                tasks = [create_user(session, i) for i in range(50)]
                results = await asyncio.gather(*tasks, return_exceptions=True)
                
                end_time = time.time()
                duration = end_time - start_time
                
                # Vérifier les résultats
                successful_creations = sum(
                    1 for result in results 
                    if isinstance(result, dict) and result.get("success", False)
                )
                
                assert successful_creations >= 45  # Au moins 90% de réussite
                assert duration < 10.0  # Moins de 10 secondes
                
                return duration, successful_creations
        
        # Exécuter le test
        duration, success_count = asyncio.run(run_concurrent_test())
        
        print(f"Created {success_count} users in {duration:.2f} seconds")
    
    @pytest.mark.slow
    def test_api_response_times(self, client: TestClient, authenticated_user):
        """Test des temps de réponse des APIs"""
        user, headers = authenticated_user
        import time
        
        endpoints_to_test = [
            ("GET", "/api/v1/users/me"),
            ("GET", "/api/v1/characters"),
            ("GET", "/api/v1/battles"),
            ("GET", "/api/v1/leaderboards/users")
        ]
        
        response_times = {}
        
        for method, endpoint in endpoints_to_test:
            start_time = time.time()
            
            if method == "GET":
                response = client.get(endpoint, headers=headers)
            
            end_time = time.time()
            duration = end_time - start_time
            
            response_times[endpoint] = duration
            
            # Vérifier que la réponse est rapide (< 500ms)
            assert duration < 0.5, f"Endpoint {endpoint} too slow: {duration:.3f}s"
            assert response.status_code < 400, f"Endpoint {endpoint} failed"
        
        print("API Response Times:")
        for endpoint, duration in response_times.items():
            print(f"  {endpoint}: {duration:.3f}s")
```

### 3.4 Tests End-to-End

Les tests end-to-end de Brawl Anything simulent des parcours utilisateur complets pour valider l'intégration de tous les composants du système.

#### Tests de Parcours Utilisateur

```python
# tests/e2e/test_user_journey.py
import pytest
import time
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

from tests.architecture import E2ETestCase, test_category, TestCategory

class TestCompleteUserJourney(E2ETestCase):
    """Tests end-to-end du parcours utilisateur complet"""
    
    def get_test_category(self) -> TestCategory:
        return TestCategory.USER_MANAGEMENT
    
    @pytest.fixture(scope="class")
    def browser(self):
        """Configuration du navigateur pour les tests E2E"""
        options = webdriver.ChromeOptions()
        options.add_argument("--headless")  # Mode sans interface
        options.add_argument("--no-sandbox")
        options.add_argument("--disable-dev-shm-usage")
        
        driver = webdriver.Chrome(options=options)
        driver.implicitly_wait(10)
        
        yield driver
        driver.quit()
    
    def test_new_user_complete_journey(self, browser, client):
        """Test du parcours complet d'un nouvel utilisateur"""
        # Étape 1: Inscription via API
        registration_data = {
            "username": "e2e_newuser",
            "email": "e2e_newuser@brawlanything.com",
            "password": "SecurePassword123!",
            "display_name": "E2E New User"
        }
        
        register_response = client.post("/api/v1/auth/register", json=registration_data)
        self.assert_api_response(register_response, 201, True)
        user_data = register_response.json()["data"]
        
        # Étape 2: Connexion
        login_response = client.post("/api/v1/auth/login", json={
            "username": registration_data["username"],
            "password": registration_data["password"]
        })
        self.assert_api_response(login_response, 200, True)
        
        auth_data = login_response.json()["data"]
        token = auth_data["access_token"]
        headers = {"Authorization": f"Bearer {token}"}
        
        # Étape 3: Création du premier personnage
        character_response = client.post("/api/v1/characters", json={
            "name": "My First Warrior",
            "character_type": "warrior",
            "description": "My very first character"
        }, headers=headers)
        self.assert_api_response(character_response, 201, True)
        
        character_data = character_response.json()["data"]
        character_id = character_data["id"]
        
        # Étape 4: Amélioration du personnage
        training_response = client.post(
            f"/api/v1/characters/{character_id}/train",
            json={"training_type": "strength", "duration": 60},
            headers=headers
        )
        self.assert_api_response(training_response, 200, True)
        
        # Étape 5: Recherche d'un combat
        battle_search_response = client.post("/api/v1/battles/search", json={
            "character_id": character_id,
            "battle_type": "1v1",
            "skill_range": "beginner"
        }, headers=headers)
        self.assert_api_response(battle_search_response, 200, True)
        
        # Étape 6: Vérification du profil final
        profile_response = client.get("/api/v1/users/me", headers=headers)
        self.assert_api_response(profile_response, 200, True)
        
        final_profile = profile_response.json()["data"]
        assert final_profile["username"] == registration_data["username"]
        assert len(final_profile["characters"]) >= 1
        assert final_profile["level"] >= 1
    
    def test_battle_complete_flow(self, client, authenticated_user, second_user):
        """Test du flux complet de combat entre deux utilisateurs"""
        user1, headers1 = authenticated_user
        user2, headers2 = second_user
        
        # Étape 1: Création des personnages
        char1_response = client.post("/api/v1/characters", json={
            "name": "Battle Warrior",
            "character_type": "warrior"
        }, headers=headers1)
        char1_id = char1_response.json()["data"]["id"]
        
        char2_response = client.post("/api/v1/characters", json={
            "name": "Battle Mage",
            "character_type": "mage"
        }, headers=headers2)
        char2_id = char2_response.json()["data"]["id"]
        
        # Étape 2: Création du combat
        battle_response = client.post("/api/v1/battles", json={
            "battle_type": "1v1",
            "character_id": char1_id,
            "is_public": True
        }, headers=headers1)
        battle_id = battle_response.json()["data"]["id"]
        
        # Étape 3: Rejoindre le combat
        join_response = client.post(
            f"/api/v1/battles/{battle_id}/join",
            json={"character_id": char2_id},
            headers=headers2
        )
        self.assert_api_response(join_response, 200, True)
        
        # Étape 4: Démarrer le combat
        start_response = client.post(
            f"/api/v1/battles/{battle_id}/start",
            headers=headers1
        )
        self.assert_api_response(start_response, 200, True)
        
        # Étape 5: Simuler plusieurs tours de combat
        battle_finished = False
        max_turns = 20
        current_turn = 0
        
        while not battle_finished and current_turn < max_turns:
            # Obtenir l'état du combat
            status_response = client.get(f"/api/v1/battles/{battle_id}", headers=headers1)
            battle_status = status_response.json()["data"]
            
            if battle_status["status"] == "finished":
                battle_finished = True
                break
            
            # Déterminer qui joue
            current_player_id = battle_status["turn_order"][battle_status["current_turn"] % 2]
            current_headers = headers1 if current_player_id == char1_id else headers2
            target_id = char2_id if current_player_id == char1_id else char1_id
            
            # Exécuter une action
            action_response = client.post(
                f"/api/v1/battles/{battle_id}/actions",
                json={
                    "character_id": current_player_id,
                    "action_type": "attack",
                    "target_id": target_id
                },
                headers=current_headers
            )
            
            if action_response.status_code == 200:
                action_data = action_response.json()["data"]
                if action_data.get("battle_finished", False):
                    battle_finished = True
            
            current_turn += 1
            time.sleep(0.1)  # Petite pause entre les actions
        
        # Étape 6: Vérifier les résultats du combat
        final_status_response = client.get(f"/api/v1/battles/{battle_id}", headers=headers1)
        final_battle = final_status_response.json()["data"]
        
        assert final_battle["status"] == "finished"
        assert "winner" in final_battle
        assert len(final_battle["battle_log"]) > 0
        
        # Étape 7: Vérifier l'expérience gagnée
        char1_after = client.get(f"/api/v1/characters/{char1_id}", headers=headers1)
        char2_after = client.get(f"/api/v1/characters/{char2_id}", headers=headers2)
        
        char1_data = char1_after.json()["data"]
        char2_data = char2_after.json()["data"]
        
        # Les deux personnages devraient avoir gagné de l'expérience
        assert char1_data["experience"] > 0
        assert char2_data["experience"] > 0
        assert char1_data["battles_fought"] >= 1
        assert char2_data["battles_fought"] >= 1

class TestAICharacterGeneration(E2ETestCase):
    """Tests end-to-end de génération de personnages par IA"""
    
    def get_test_category(self) -> TestCategory:
        return TestCategory.AI_INTEGRATION
    
    @pytest.mark.external
    def test_ai_character_creation_to_battle(self, client, authenticated_user):
        """Test complet de création de personnage IA jusqu'au combat"""
        user, headers = authenticated_user
        
        # Étape 1: Génération de personnage par IA
        generation_response = client.post("/api/v1/characters/generate", json={
            "prompt": "Create a powerful ice mage with crystal armor",
            "character_type": "mage",
            "preferences": {
                "element": "ice",
                "power_level": "high",
                "theme": "crystal"
            }
        }, headers=headers)
        
        self.assert_api_response(generation_response, 201, True)
        character_data = generation_response.json()["data"]
        character_id = character_data["id"]
        
        # Vérifier que le personnage a été généré correctement
        assert character_data["ai_generated"] is True
        assert "ice" in character_data["name"].lower() or "ice" in character_data["description"].lower()
        assert character_data["character_type"] == "mage"
        
        # Étape 2: Amélioration du personnage généré
        enhancement_response = client.post(
            f"/api/v1/characters/{character_id}/enhance",
            json={
                "enhancement_type": "ai_optimization",
                "focus": "combat_effectiveness"
            },
            headers=headers
        )
        self.assert_api_response(enhancement_response, 200, True)
        
        # Étape 3: Test en combat simulé
        simulation_response = client.post(
            f"/api/v1/characters/{character_id}/simulate-battle",
            json={
                "opponent_type": "training_dummy",
                "difficulty": "medium"
            },
            headers=headers
        )
        self.assert_api_response(simulation_response, 200, True)
        
        simulation_data = simulation_response.json()["data"]
        assert "battle_result" in simulation_data
        assert "performance_metrics" in simulation_data
        
        # Étape 4: Génération de narratif de combat par IA
        narrative_response = client.post(
            f"/api/v1/battles/{simulation_data['battle_id']}/generate-narrative",
            headers=headers
        )
        self.assert_api_response(narrative_response, 200, True)
        
        narrative_data = narrative_response.json()["data"]
        assert len(narrative_data["narrative"]) > 200
        assert character_data["name"] in narrative_data["narrative"]

class TestMobileAppIntegration(E2ETestCase):
    """Tests d'intégration avec l'application mobile"""
    
    def get_test_category(self) -> TestCategory:
        return TestCategory.EXTERNAL_SERVICES
    
    def test_mobile_sync_flow(self, client, authenticated_user):
        """Test du flux de synchronisation mobile"""
        user, headers = authenticated_user
        
        # Étape 1: Simulation de données mobiles
        mobile_data = {
            "device_id": "test_device_123",
            "platform": "android",
            "app_version": "1.2.0",
            "offline_actions": [
                {
                    "type": "character_training",
                    "character_id": "temp_char_1",
                    "training_type": "agility",
                    "timestamp": "2025-01-08T10:00:00Z"
                },
                {
                    "type": "battle_preparation",
                    "character_id": "temp_char_1",
                    "equipment_changes": ["sword_upgrade"],
                    "timestamp": "2025-01-08T10:05:00Z"
                }
            ]
        }
        
        # Étape 2: Synchronisation des données
        sync_response = client.post(
            "/api/v1/mobile/sync",
            json=mobile_data,
            headers=headers
        )
        self.assert_api_response(sync_response, 200, True)
        
        sync_data = sync_response.json()["data"]
        assert "sync_status" in sync_data
        assert "conflicts" in sync_data
        assert "server_updates" in sync_data
        
        # Étape 3: Résolution des conflits si nécessaire
        if sync_data["conflicts"]:
            resolution_response = client.post(
                "/api/v1/mobile/resolve-conflicts",
                json={
                    "resolutions": [
                        {
                            "conflict_id": conflict["id"],
                            "resolution": "use_server"
                        }
                        for conflict in sync_data["conflicts"]
                    ]
                },
                headers=headers
            )
            self.assert_api_response(resolution_response, 200, True)
        
        # Étape 4: Vérification de la synchronisation
        verification_response = client.get(
            "/api/v1/mobile/sync-status",
            headers=headers
        )
        self.assert_api_response(verification_response, 200, True)
        
        status_data = verification_response.json()["data"]
        assert status_data["last_sync"] is not None
        assert status_data["pending_actions"] == 0

class TestSystemResilience(E2ETestCase):
    """Tests de résilience du système"""
    
    @pytest.mark.slow
    def test_system_under_load(self, client):
        """Test du système sous charge"""
        import threading
        import time
        from concurrent.futures import ThreadPoolExecutor
        
        def create_user_and_character(user_index):
            """Créer un utilisateur et un personnage"""
            try:
                # Créer un utilisateur
                user_response = client.post("/api/v1/auth/register", json={
                    "username": f"load_user_{user_index}",
                    "email": f"load_{user_index}@test.com",
                    "password": "TestPassword123!"
                })
                
                if user_response.status_code != 201:
                    return False
                
                # Se connecter
                login_response = client.post("/api/v1/auth/login", json={
                    "username": f"load_user_{user_index}",
                    "password": "TestPassword123!"
                })
                
                if login_response.status_code != 200:
                    return False
                
                token = login_response.json()["data"]["access_token"]
                headers = {"Authorization": f"Bearer {token}"}
                
                # Créer un personnage
                char_response = client.post("/api/v1/characters", json={
                    "name": f"Load Character {user_index}",
                    "character_type": "warrior"
                }, headers=headers)
                
                return char_response.status_code == 201
                
            except Exception as e:
                print(f"Error in thread {user_index}: {e}")
                return False
        
        # Test avec 20 utilisateurs simultanés
        start_time = time.time()
        
        with ThreadPoolExecutor(max_workers=20) as executor:
            futures = [
                executor.submit(create_user_and_character, i) 
                for i in range(20)
            ]
            
            results = [future.result() for future in futures]
        
        end_time = time.time()
        duration = end_time - start_time
        
        success_rate = sum(results) / len(results)
        
        # Vérifications
        assert success_rate >= 0.9  # Au moins 90% de réussite
        assert duration < 30.0  # Moins de 30 secondes
        
        print(f"Load test: {success_rate:.1%} success rate in {duration:.2f}s")
    
    def test_error_recovery(self, client, authenticated_user):
        """Test de récupération d'erreurs"""
        user, headers = authenticated_user
        
        # Étape 1: Créer un personnage
        char_response = client.post("/api/v1/characters", json={
            "name": "Recovery Test Character",
            "character_type": "warrior"
        }, headers=headers)
        character_id = char_response.json()["data"]["id"]
        
        # Étape 2: Simuler une erreur de réseau pendant un combat
        battle_response = client.post("/api/v1/battles", json={
            "battle_type": "1v1",
            "character_id": character_id,
            "is_public": False
        }, headers=headers)
        battle_id = battle_response.json()["data"]["id"]
        
        # Étape 3: Tenter une action invalide (pour déclencher une erreur)
        invalid_action_response = client.post(
            f"/api/v1/battles/{battle_id}/actions",
            json={
                "character_id": "invalid_character_id",
                "action_type": "invalid_action"
            },
            headers=headers
        )
        
        # L'erreur devrait être gérée gracieusement
        assert invalid_action_response.status_code == 400
        error_data = invalid_action_response.json()
        assert error_data["success"] is False
        assert "error" in error_data
        
        # Étape 4: Vérifier que le système est toujours fonctionnel
        recovery_response = client.get(f"/api/v1/battles/{battle_id}", headers=headers)
        self.assert_api_response(recovery_response, 200, True)
        
        # Le combat devrait toujours être dans un état valide
        battle_data = recovery_response.json()["data"]
        assert battle_data["status"] in ["waiting", "ready", "active", "finished"]
```

### 3.5 Qualité de Code et Linting

Le système de qualité de code de Brawl Anything utilise des outils automatisés pour maintenir un code propre, cohérent, et sécurisé à travers tout le projet.

#### Configuration des Outils de Qualité

```python
# pyproject.toml - Configuration centralisée des outils
[tool.black]
line-length = 88
target-version = ['py311']
include = '\.pyi?$'
extend-exclude = '''
/(
  # directories
  \.eggs
  | \.git
  | \.hg
  | \.mypy_cache
  | \.tox
  | \.venv
  | build
  | dist
)/
'''

[tool.isort]
profile = "black"
multi_line_output = 3
line_length = 88
known_first_party = ["app", "tests"]
known_third_party = ["fastapi", "pydantic", "sqlalchemy"]
sections = ["FUTURE", "STDLIB", "THIRDPARTY", "FIRSTPARTY", "LOCALFOLDER"]

[tool.flake8]
max-line-length = 88
extend-ignore = ["E203", "W503", "E501"]
exclude = [".git", "__pycache__", "build", "dist", ".venv"]
per-file-ignores = [
    "__init__.py:F401",
    "tests/*:S101,S106"
]

[tool.mypy]
python_version = "3.11"
warn_return_any = true
warn_unused_configs = true
disallow_untyped_defs = true
disallow_incomplete_defs = true
check_untyped_defs = true
disallow_untyped_decorators = true
no_implicit_optional = true
warn_redundant_casts = true
warn_unused_ignores = true
warn_no_return = true
warn_unreachable = true
strict_equality = true

[[tool.mypy.overrides]]
module = "tests.*"
disallow_untyped_defs = false

[tool.bandit]
exclude_dirs = ["tests", "venv", ".venv"]
skips = ["B101", "B601"]

[tool.coverage.run]
source = ["app"]
omit = [
    "*/tests/*",
    "*/venv/*",
    "*/__pycache__/*",
    "*/migrations/*"
]

[tool.coverage.report]
exclude_lines = [
    "pragma: no cover",
    "def __repr__",
    "raise AssertionError",
    "raise NotImplementedError",
    "if __name__ == .__main__.:"
]
show_missing = true
precision = 2

[tool.pylint.messages_control]
disable = [
    "C0114",  # missing-module-docstring
    "C0116",  # missing-function-docstring
    "R0903",  # too-few-public-methods
    "R0913",  # too-many-arguments
]

[tool.pylint.format]
max-line-length = 88

[tool.pytest.ini_options]
testpaths = ["tests"]
python_files = ["test_*.py"]
python_classes = ["Test*"]
python_functions = ["test_*"]
addopts = [
    "--strict-markers",
    "--strict-config",
    "--cov=app",
    "--cov-report=term-missing",
    "--cov-report=html:htmlcov",
    "--cov-report=xml",
    "--cov-fail-under=90",
    "--durations=10"
]
markers = [
    "unit: Unit tests",
    "integration: Integration tests", 
    "e2e: End-to-end tests",
    "slow: Slow tests",
    "external: Tests requiring external services"
]
```

#### Scripts de Qualité Automatisés

```python
# scripts/quality_check.py
#!/usr/bin/env python3
"""
Script de vérification de qualité de code pour Brawl Anything
"""

import subprocess
import sys
import os
from typing import List, Tuple, Dict, Any
from dataclasses import dataclass
from pathlib import Path

@dataclass
class QualityResult:
    """Résultat d'une vérification de qualité"""
    tool: str
    success: bool
    output: str
    error: str
    duration: float

class QualityChecker:
    """Vérificateur de qualité de code"""
    
    def __init__(self, project_root: str = "."):
        self.project_root = Path(project_root)
        self.results: List[QualityResult] = []
        
        # Configuration des outils
        self.tools = {
            "black": {
                "command": ["black", "--check", "--diff", "app", "tests"],
                "description": "Code formatting check"
            },
            "isort": {
                "command": ["isort", "--check-only", "--diff", "app", "tests"],
                "description": "Import sorting check"
            },
            "flake8": {
                "command": ["flake8", "app", "tests"],
                "description": "Code style and quality check"
            },
            "mypy": {
                "command": ["mypy", "app"],
                "description": "Type checking"
            },
            "bandit": {
                "command": ["bandit", "-r", "app", "-f", "json"],
                "description": "Security vulnerability check"
            },
            "pylint": {
                "command": ["pylint", "app"],
                "description": "Code quality analysis"
            },
            "safety": {
                "command": ["safety", "check", "--json"],
                "description": "Dependency vulnerability check"
            }
        }
    
    def run_tool(self, tool_name: str, config: Dict[str, Any]) -> QualityResult:
        """Exécuter un outil de qualité"""
        import time
        
        print(f"Running {tool_name}: {config['description']}")
        
        start_time = time.time()
        try:
            result = subprocess.run(
                config["command"],
                cwd=self.project_root,
                capture_output=True,
                text=True,
                timeout=300  # 5 minutes max
            )
            
            duration = time.time() - start_time
            success = result.returncode == 0
            
            return QualityResult(
                tool=tool_name,
                success=success,
                output=result.stdout,
                error=result.stderr,
                duration=duration
            )
            
        except subprocess.TimeoutExpired:
            duration = time.time() - start_time
            return QualityResult(
                tool=tool_name,
                success=False,
                output="",
                error="Tool execution timed out",
                duration=duration
            )
        except Exception as e:
            duration = time.time() - start_time
            return QualityResult(
                tool=tool_name,
                success=False,
                output="",
                error=str(e),
                duration=duration
            )
    
    def run_all_checks(self, tools_to_run: List[str] = None) -> bool:
        """Exécuter toutes les vérifications de qualité"""
        if tools_to_run is None:
            tools_to_run = list(self.tools.keys())
        
        print("🔍 Starting code quality checks for Brawl Anything")
        print("=" * 60)
        
        all_passed = True
        
        for tool_name in tools_to_run:
            if tool_name not in self.tools:
                print(f"❌ Unknown tool: {tool_name}")
                continue
            
            result = self.run_tool(tool_name, self.tools[tool_name])
            self.results.append(result)
            
            if result.success:
                print(f"✅ {tool_name}: PASSED ({result.duration:.2f}s)")
            else:
                print(f"❌ {tool_name}: FAILED ({result.duration:.2f}s)")
                all_passed = False
                
                # Afficher les erreurs pour les outils critiques
                if tool_name in ["black", "isort", "flake8", "mypy"]:
                    print(f"   Error: {result.error}")
                    if result.output:
                        print(f"   Output: {result.output[:500]}...")
        
        return all_passed
    
    def generate_report(self) -> str:
        """Générer un rapport de qualité"""
        report = []
        report.append("# Code Quality Report - Brawl Anything")
        report.append(f"Generated on: {datetime.now().isoformat()}")
        report.append("")
        
        # Résumé
        total_tools = len(self.results)
        passed_tools = sum(1 for r in self.results if r.success)
        
        report.append("## Summary")
        report.append(f"- Total checks: {total_tools}")
        report.append(f"- Passed: {passed_tools}")
        report.append(f"- Failed: {total_tools - passed_tools}")
        report.append(f"- Success rate: {(passed_tools/total_tools)*100:.1f}%")
        report.append("")
        
        # Détails par outil
        report.append("## Detailed Results")
        for result in self.results:
            status = "✅ PASSED" if result.success else "❌ FAILED"
            report.append(f"### {result.tool} - {status}")
            report.append(f"Duration: {result.duration:.2f}s")
            
            if not result.success:
                report.append("**Error:**")
                report.append(f"```\n{result.error}\n```")
                
                if result.output:
                    report.append("**Output:**")
                    report.append(f"```\n{result.output[:1000]}\n```")
            
            report.append("")
        
        return "\n".join(report)
    
    def fix_issues(self, auto_fix: bool = False) -> bool:
        """Corriger automatiquement les problèmes détectés"""
        if not auto_fix:
            print("🔧 Auto-fix disabled. Run with --fix to enable automatic fixes.")
            return False
        
        print("🔧 Attempting to fix code quality issues...")
        
        # Corriger le formatage avec black
        print("Fixing code formatting with black...")
        subprocess.run(["black", "app", "tests"], cwd=self.project_root)
        
        # Corriger les imports avec isort
        print("Fixing import sorting with isort...")
        subprocess.run(["isort", "app", "tests"], cwd=self.project_root)
        
        print("✅ Auto-fixes applied. Please review changes and run checks again.")
        return True

class SecurityChecker:
    """Vérificateur de sécurité spécialisé"""
    
    def __init__(self, project_root: str = "."):
        self.project_root = Path(project_root)
    
    def check_secrets(self) -> List[str]:
        """Vérifier la présence de secrets dans le code"""
        import re
        
        secret_patterns = [
            r'password\s*=\s*["\'][^"\']+["\']',
            r'api_key\s*=\s*["\'][^"\']+["\']',
            r'secret_key\s*=\s*["\'][^"\']+["\']',
            r'token\s*=\s*["\'][^"\']+["\']',
            r'["\'][A-Za-z0-9]{32,}["\']',  # Long strings that might be keys
        ]
        
        issues = []
        
        for py_file in self.project_root.rglob("*.py"):
            if "venv" in str(py_file) or "__pycache__" in str(py_file):
                continue
            
            try:
                content = py_file.read_text()
                for i, line in enumerate(content.split('\n'), 1):
                    for pattern in secret_patterns:
                        if re.search(pattern, line, re.IGNORECASE):
                            issues.append(f"{py_file}:{i} - Potential secret: {line.strip()}")
            except Exception:
                continue
        
        return issues
    
    def check_sql_injection(self) -> List[str]:
        """Vérifier les vulnérabilités d'injection SQL"""
        import re
        
        sql_patterns = [
            r'f["\'].*SELECT.*{.*}.*["\']',
            r'["\'].*SELECT.*%s.*["\']',
            r'\.execute\(["\'].*\+.*["\']',
        ]
        
        issues = []
        
        for py_file in self.project_root.rglob("*.py"):
            if "venv" in str(py_file):
                continue
            
            try:
                content = py_file.read_text()
                for i, line in enumerate(content.split('\n'), 1):
                    for pattern in sql_patterns:
                        if re.search(pattern, line, re.IGNORECASE):
                            issues.append(f"{py_file}:{i} - Potential SQL injection: {line.strip()}")
            except Exception:
                continue
        
        return issues

def main():
    """Fonction principale"""
    import argparse
    from datetime import datetime
    
    parser = argparse.ArgumentParser(description="Code quality checker for Brawl Anything")
    parser.add_argument("--tools", nargs="+", help="Specific tools to run")
    parser.add_argument("--fix", action="store_true", help="Auto-fix issues when possible")
    parser.add_argument("--report", help="Generate report file")
    parser.add_argument("--security", action="store_true", help="Run additional security checks")
    
    args = parser.parse_args()
    
    # Vérifications de qualité standard
    checker = QualityChecker()
    success = checker.run_all_checks(args.tools)
    
    # Corrections automatiques si demandées
    if args.fix:
        checker.fix_issues(auto_fix=True)
    
    # Vérifications de sécurité supplémentaires
    if args.security:
        print("\n🔒 Running additional security checks...")
        security_checker = SecurityChecker()
        
        secret_issues = security_checker.check_secrets()
        if secret_issues:
            print("❌ Potential secrets found:")
            for issue in secret_issues[:10]:  # Limiter l'affichage
                print(f"   {issue}")
        else:
            print("✅ No secrets detected")
        
        sql_issues = security_checker.check_sql_injection()
        if sql_issues:
            print("❌ Potential SQL injection vulnerabilities:")
            for issue in sql_issues[:10]:
                print(f"   {issue}")
        else:
            print("✅ No SQL injection vulnerabilities detected")
    
    # Génération de rapport
    if args.report:
        report_content = checker.generate_report()
        with open(args.report, 'w') as f:
            f.write(report_content)
        print(f"📊 Report generated: {args.report}")
    
    # Affichage du résumé final
    print("\n" + "=" * 60)
    if success:
        print("🎉 All quality checks passed!")
        sys.exit(0)
    else:
        print("💥 Some quality checks failed. Please fix the issues.")
        sys.exit(1)

if __name__ == "__main__":
    main()
```

### 3.6 CI/CD et Automatisation

Le pipeline CI/CD de Brawl Anything automatise les tests, la qualité de code, et les déploiements pour garantir des livraisons rapides et fiables.

#### Configuration GitHub Actions

```yaml
# .github/workflows/ci.yml
name: CI/CD Pipeline - Brawl Anything

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main, develop ]
  release:
    types: [ published ]

env:
  PYTHON_VERSION: "3.11"
  NODE_VERSION: "18"

jobs:
  code-quality:
    name: Code Quality Checks
    runs-on: ubuntu-latest
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v4
    
    - name: Set up Python
      uses: actions/setup-python@v4
      with:
        python-version: ${{ env.PYTHON_VERSION }}
    
    - name: Cache pip dependencies
      uses: actions/cache@v3
      with:
        path: ~/.cache/pip
        key: ${{ runner.os }}-pip-${{ hashFiles('**/requirements*.txt') }}
        restore-keys: |
          ${{ runner.os }}-pip-
    
    - name: Install dependencies
      run: |
        python -m pip install --upgrade pip
        pip install -r requirements-dev.txt
    
    - name: Run code formatting check
      run: |
        black --check --diff app tests
        isort --check-only --diff app tests
    
    - name: Run linting
      run: |
        flake8 app tests
        pylint app --output-format=github
    
    - name: Run type checking
      run: mypy app
    
    - name: Run security checks
      run: |
        bandit -r app -f json -o bandit-report.json
        safety check --json --output safety-report.json
      continue-on-error: true
    
    - name: Upload security reports
      uses: actions/upload-artifact@v3
      with:
        name: security-reports
        path: |
          bandit-report.json
          safety-report.json

  unit-tests:
    name: Unit Tests
    runs-on: ubuntu-latest
    needs: code-quality
    
    strategy:
      matrix:
        python-version: ["3.10", "3.11", "3.12"]
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v4
    
    - name: Set up Python ${{ matrix.python-version }}
      uses: actions/setup-python@v4
      with:
        python-version: ${{ matrix.python-version }}
    
    - name: Install dependencies
      run: |
        python -m pip install --upgrade pip
        pip install -r requirements.txt
        pip install -r requirements-test.txt
    
    - name: Run unit tests
      run: |
        pytest tests/unit/ \
          --cov=app \
          --cov-report=xml \
          --cov-report=html \
          --junitxml=junit.xml \
          -v
    
    - name: Upload coverage to Codecov
      uses: codecov/codecov-action@v3
      with:
        file: ./coverage.xml
        flags: unittests
        name: codecov-umbrella
    
    - name: Upload test results
      uses: actions/upload-artifact@v3
      if: always()
      with:
        name: test-results-${{ matrix.python-version }}
        path: |
          junit.xml
          htmlcov/

  integration-tests:
    name: Integration Tests
    runs-on: ubuntu-latest
    needs: unit-tests
    
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: testpassword
          POSTGRES_USER: testuser
          POSTGRES_DB: brawl_anything_test
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
        ports:
          - 5432:5432
      
      redis:
        image: redis:7
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
        ports:
          - 6379:6379
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v4
    
    - name: Set up Python
      uses: actions/setup-python@v4
      with:
        python-version: ${{ env.PYTHON_VERSION }}
    
    - name: Install dependencies
      run: |
        python -m pip install --upgrade pip
        pip install -r requirements.txt
        pip install -r requirements-test.txt
    
    - name: Wait for services
      run: |
        sleep 10
        pg_isready -h localhost -p 5432 -U testuser
        redis-cli -h localhost -p 6379 ping
    
    - name: Run database migrations
      env:
        DATABASE_URL: postgresql://testuser:testpassword@localhost:5432/brawl_anything_test
        REDIS_URL: redis://localhost:6379/0
      run: |
        alembic upgrade head
    
    - name: Run integration tests
      env:
        DATABASE_URL: postgresql://testuser:testpassword@localhost:5432/brawl_anything_test
        REDIS_URL: redis://localhost:6379/0
        TESTING: true
      run: |
        pytest tests/integration/ \
          --cov=app \
          --cov-append \
          --cov-report=xml \
          --junitxml=integration-junit.xml \
          -v
    
    - name: Upload integration test results
      uses: actions/upload-artifact@v3
      if: always()
      with:
        name: integration-test-results
        path: integration-junit.xml

  e2e-tests:
    name: End-to-End Tests
    runs-on: ubuntu-latest
    needs: integration-tests
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v4
    
    - name: Set up Python
      uses: actions/setup-python@v4
      with:
        python-version: ${{ env.PYTHON_VERSION }}
    
    - name: Set up Node.js
      uses: actions/setup-node@v3
      with:
        node-version: ${{ env.NODE_VERSION }}
    
    - name: Install Python dependencies
      run: |
        python -m pip install --upgrade pip
        pip install -r requirements.txt
        pip install -r requirements-test.txt
    
    - name: Start application
      env:
        DATABASE_URL: sqlite:///./test.db
        REDIS_URL: redis://localhost:6379/0
      run: |
        uvicorn app.main:app --host 0.0.0.0 --port 8000 &
        sleep 10
        curl -f http://localhost:8000/health || exit 1
    
    - name: Run E2E tests
      run: |
        pytest tests/e2e/ \
          --junitxml=e2e-junit.xml \
          -v
    
    - name: Upload E2E test results
      uses: actions/upload-artifact@v3
      if: always()
      with:
        name: e2e-test-results
        path: e2e-junit.xml

  performance-tests:
    name: Performance Tests
    runs-on: ubuntu-latest
    needs: integration-tests
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v4
    
    - name: Set up Python
      uses: actions/setup-python@v4
      with:
        python-version: ${{ env.PYTHON_VERSION }}
    
    - name: Install dependencies
      run: |
        python -m pip install --upgrade pip
        pip install -r requirements.txt
        pip install locust
    
    - name: Start application
      env:
        DATABASE_URL: sqlite:///./test.db
      run: |
        uvicorn app.main:app --host 0.0.0.0 --port 8000 &
        sleep 10
    
    - name: Run performance tests
      run: |
        locust -f tests/performance/locustfile.py \
          --host=http://localhost:8000 \
          --users=50 \
          --spawn-rate=5 \
          --run-time=60s \
          --html=performance-report.html \
          --headless
    
    - name: Upload performance report
      uses: actions/upload-artifact@v3
      with:
        name: performance-report
        path: performance-report.html

  security-scan:
    name: Security Scanning
    runs-on: ubuntu-latest
    needs: code-quality
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v4
    
    - name: Run Trivy vulnerability scanner
      uses: aquasecurity/trivy-action@master
      with:
        scan-type: 'fs'
        scan-ref: '.'
        format: 'sarif'
        output: 'trivy-results.sarif'
    
    - name: Upload Trivy scan results to GitHub Security tab
      uses: github/codeql-action/upload-sarif@v2
      with:
        sarif_file: 'trivy-results.sarif'

  build-and-deploy:
    name: Build and Deploy
    runs-on: ubuntu-latest
    needs: [unit-tests, integration-tests]
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v4
    
    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v2
    
    - name: Login to Container Registry
      uses: docker/login-action@v2
      with:
        registry: ghcr.io
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }}
    
    - name: Extract metadata
      id: meta
      uses: docker/metadata-action@v4
      with:
        images: ghcr.io/${{ github.repository }}
        tags: |
          type=ref,event=branch
          type=ref,event=pr
          type=sha,prefix={{branch}}-
          type=raw,value=latest,enable={{is_default_branch}}
    
    - name: Build and push Docker image
      uses: docker/build-push-action@v4
      with:
        context: .
        push: true
        tags: ${{ steps.meta.outputs.tags }}
        labels: ${{ steps.meta.outputs.labels }}
        cache-from: type=gha
        cache-to: type=gha,mode=max
    
    - name: Deploy to staging
      if: github.ref == 'refs/heads/develop'
      run: |
        echo "Deploying to staging environment..."
        # Commandes de déploiement staging
    
    - name: Deploy to production
      if: github.ref == 'refs/heads/main'
      run: |
        echo "Deploying to production environment..."
        # Commandes de déploiement production

  notify:
    name: Notifications
    runs-on: ubuntu-latest
    needs: [build-and-deploy, e2e-tests, performance-tests]
    if: always()
    
    steps:
    - name: Notify Discord
      if: failure()
      uses: sarisia/actions-status-discord@v1
      with:
        webhook: ${{ secrets.DISCORD_WEBHOOK }}
        status: ${{ job.status }}
        title: "Brawl Anything CI/CD Pipeline"
        description: "Pipeline failed on ${{ github.ref }}"
        color: 0xff0000
    
    - name: Notify Slack
      if: success()
      uses: 8398a7/action-slack@v3
      with:
        status: success
        webhook_url: ${{ secrets.SLACK_WEBHOOK }}
        message: "✅ Brawl Anything deployed successfully to production!"
```

#### Scripts de Déploiement Automatisé

```python
# scripts/deploy.py
#!/usr/bin/env python3
"""
Script de déploiement automatisé pour Brawl Anything
"""

import subprocess
import sys
import os
import time
import requests
from typing import Dict, List, Optional
from dataclasses import dataclass
from pathlib import Path

@dataclass
class DeploymentConfig:
    """Configuration de déploiement"""
    environment: str
    image_tag: str
    replicas: int
    health_check_url: str
    timeout: int = 300

class DeploymentManager:
    """Gestionnaire de déploiement"""
    
    def __init__(self):
        self.environments = {
            "staging": DeploymentConfig(
                environment="staging",
                image_tag="latest",
                replicas=2,
                health_check_url="https://staging-api.brawlanything.com/health"
            ),
            "production": DeploymentConfig(
                environment="production",
                image_tag="stable",
                replicas=5,
                health_check_url="https://api.brawlanything.com/health"
            )
        }
    
    def deploy(self, environment: str, image_tag: str = None) -> bool:
        """Déployer vers un environnement"""
        if environment not in self.environments:
            print(f"❌ Unknown environment: {environment}")
            return False
        
        config = self.environments[environment]
        if image_tag:
            config.image_tag = image_tag
        
        print(f"🚀 Starting deployment to {environment}")
        print(f"   Image tag: {config.image_tag}")
        print(f"   Replicas: {config.replicas}")
        
        try:
            # Étape 1: Validation pré-déploiement
            if not self._pre_deployment_checks(config):
                return False
            
            # Étape 2: Déploiement
            if not self._execute_deployment(config):
                return False
            
            # Étape 3: Vérification post-déploiement
            if not self._post_deployment_checks(config):
                return False
            
            print(f"✅ Deployment to {environment} completed successfully!")
            return True
            
        except Exception as e:
            print(f"❌ Deployment failed: {e}")
            return False
    
    def _pre_deployment_checks(self, config: DeploymentConfig) -> bool:
        """Vérifications pré-déploiement"""
        print("🔍 Running pre-deployment checks...")
        
        # Vérifier que l'image existe
        if not self._check_image_exists(config.image_tag):
            print(f"❌ Image {config.image_tag} not found")
            return False
        
        # Vérifier l'état de l'environnement actuel
        if not self._check_environment_health(config):
            print(f"❌ Environment {config.environment} is not healthy")
            return False
        
        # Vérifier les migrations de base de données
        if not self._check_database_migrations():
            print("❌ Database migrations check failed")
            return False
        
        print("✅ Pre-deployment checks passed")
        return True
    
    def _execute_deployment(self, config: DeploymentConfig) -> bool:
        """Exécuter le déploiement"""
        print(f"📦 Deploying to {config.environment}...")
        
        # Commandes Kubernetes/Docker
        deployment_commands = [
            f"kubectl set image deployment/brawl-anything-api api=ghcr.io/brawlanything/api:{config.image_tag}",
            f"kubectl scale deployment/brawl-anything-api --replicas={config.replicas}",
            "kubectl rollout status deployment/brawl-anything-api --timeout=300s"
        ]
        
        for command in deployment_commands:
            print(f"   Running: {command}")
            result = subprocess.run(command.split(), capture_output=True, text=True)
            
            if result.returncode != 0:
                print(f"❌ Command failed: {result.stderr}")
                return False
        
        return True
    
    def _post_deployment_checks(self, config: DeploymentConfig) -> bool:
        """Vérifications post-déploiement"""
        print("🔍 Running post-deployment checks...")
        
        # Attendre que le service soit prêt
        if not self._wait_for_service_ready(config):
            return False
        
        # Tests de fumée
        if not self._run_smoke_tests(config):
            return False
        
        # Vérifier les métriques
        if not self._check_deployment_metrics(config):
            return False
        
        print("✅ Post-deployment checks passed")
        return True
    
    def _check_image_exists(self, image_tag: str) -> bool:
        """Vérifier que l'image Docker existe"""
        try:
            result = subprocess.run([
                "docker", "manifest", "inspect", 
                f"ghcr.io/brawlanything/api:{image_tag}"
            ], capture_output=True)
            return result.returncode == 0
        except Exception:
            return False
    
    def _check_environment_health(self, config: DeploymentConfig) -> bool:
        """Vérifier la santé de l'environnement"""
        try:
            response = requests.get(config.health_check_url, timeout=10)
            return response.status_code == 200
        except Exception:
            return True  # Permettre le déploiement même si l'environnement est down
    
    def _check_database_migrations(self) -> bool:
        """Vérifier les migrations de base de données"""
        try:
            result = subprocess.run([
                "alembic", "check"
            ], capture_output=True, text=True)
            return result.returncode == 0
        except Exception:
            return False
    
    def _wait_for_service_ready(self, config: DeploymentConfig) -> bool:
        """Attendre que le service soit prêt"""
        print(f"⏳ Waiting for service to be ready...")
        
        start_time = time.time()
        while time.time() - start_time < config.timeout:
            try:
                response = requests.get(config.health_check_url, timeout=5)
                if response.status_code == 200:
                    print("✅ Service is ready")
                    return True
            except Exception:
                pass
            
            time.sleep(10)
            print("   Still waiting...")
        
        print("❌ Service failed to become ready within timeout")
        return False
    
    def _run_smoke_tests(self, config: DeploymentConfig) -> bool:
        """Exécuter les tests de fumée"""
        print("🧪 Running smoke tests...")
        
        smoke_tests = [
            f"{config.health_check_url}",
            f"{config.health_check_url.replace('/health', '/api/v1/users')}",
            f"{config.health_check_url.replace('/health', '/api/v1/characters')}"
        ]
        
        for test_url in smoke_tests:
            try:
                response = requests.get(test_url, timeout=10)
                if response.status_code not in [200, 401]:  # 401 OK pour endpoints protégés
                    print(f"❌ Smoke test failed for {test_url}: {response.status_code}")
                    return False
            except Exception as e:
                print(f"❌ Smoke test failed for {test_url}: {e}")
                return False
        
        print("✅ Smoke tests passed")
        return True
    
    def _check_deployment_metrics(self, config: DeploymentConfig) -> bool:
        """Vérifier les métriques de déploiement"""
        print("📊 Checking deployment metrics...")
        
        # Vérifier que tous les pods sont prêts
        try:
            result = subprocess.run([
                "kubectl", "get", "pods", "-l", "app=brawl-anything-api",
                "-o", "jsonpath='{.items[*].status.phase}'"
            ], capture_output=True, text=True)
            
            if result.returncode == 0:
                phases = result.stdout.strip("'").split()
                running_pods = sum(1 for phase in phases if phase == "Running")
                
                if running_pods >= config.replicas:
                    print(f"✅ {running_pods}/{config.replicas} pods running")
                    return True
                else:
                    print(f"❌ Only {running_pods}/{config.replicas} pods running")
                    return False
        except Exception as e:
            print(f"❌ Failed to check pod metrics: {e}")
            return False
        
        return True
    
    def rollback(self, environment: str) -> bool:
        """Rollback vers la version précédente"""
        print(f"🔄 Rolling back {environment} to previous version...")
        
        try:
            result = subprocess.run([
                "kubectl", "rollout", "undo", "deployment/brawl-anything-api"
            ], capture_output=True, text=True)
            
            if result.returncode == 0:
                print("✅ Rollback completed successfully")
                return True
            else:
                print(f"❌ Rollback failed: {result.stderr}")
                return False
                
        except Exception as e:
            print(f"❌ Rollback failed: {e}")
            return False

def main():
    """Fonction principale"""
    import argparse
    
    parser = argparse.ArgumentParser(description="Deployment script for Brawl Anything")
    parser.add_argument("environment", choices=["staging", "production"], 
                       help="Target environment")
    parser.add_argument("--image-tag", help="Docker image tag to deploy")
    parser.add_argument("--rollback", action="store_true", 
                       help="Rollback to previous version")
    
    args = parser.parse_args()
    
    manager = DeploymentManager()
    
    if args.rollback:
        success = manager.rollback(args.environment)
    else:
        success = manager.deploy(args.environment, args.image_tag)
    
    sys.exit(0 if success else 1)

if __name__ == "__main__":
    main()
```

## Ressources et Références

### Documentation Officielle
1. [Pytest Documentation](https://docs.pytest.org/) - Framework de test Python
2. [FastAPI Testing](https://fastapi.tiangolo.com/tutorial/testing/) - Tests avec FastAPI
3. [SQLAlchemy Testing](https://docs.sqlalchemy.org/en/14/orm/session_transaction.html) - Tests de base de données
4. [GitHub Actions](https://docs.github.com/en/actions) - CI/CD avec GitHub

### Outils de Qualité
- **Formatage** : Black, isort
- **Linting** : Flake8, Pylint, Bandit
- **Type Checking** : MyPy
- **Couverture** : Coverage.py, pytest-cov
- **Sécurité** : Safety, Bandit, Trivy

### Bonnes Pratiques
- **Tests** : Pyramide de tests, fixtures réutilisables, isolation
- **CI/CD** : Pipeline rapide, tests parallèles, déploiement automatisé
- **Qualité** : Standards cohérents, revue de code, métriques
- **Sécurité** : Scan automatique, secrets management, vulnérabilités

Cette documentation complète de tests et qualité de code fournit tous les outils et processus nécessaires pour maintenir un code robuste, sécurisé et de haute qualité pour Brawl Anything, de l'écriture des tests jusqu'au déploiement automatisé en production.

