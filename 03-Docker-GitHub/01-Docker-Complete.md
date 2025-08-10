# Docker et Docker Compose pour Brawl Anything

**Auteur:** Manus AI  
**Date:** 8 janvier 2025  
**Niveau:** Débutant à Avancé  
**Durée estimée:** 60 minutes (version courte) / 10-12 heures (version complète)  
**Prérequis:** Concepts de base des conteneurs, ligne de commande, développement web

## Table des matières

1. [Introduction](#introduction)
2. [Version Courte - Docker Essentiel](#version-courte---docker-essentiel)
3. [Cours Complet](#cours-complet)
   - [3.1 Fondamentaux Docker](#31-fondamentaux-docker)
   - [3.2 Dockerfile Avancé](#32-dockerfile-avancé)
   - [3.3 Docker Compose Multi-Services](#33-docker-compose-multi-services)
   - [3.4 Réseaux et Volumes](#34-réseaux-et-volumes)
   - [3.5 Optimisation et Sécurité](#35-optimisation-et-sécurité)
   - [3.6 Production et Orchestration](#36-production-et-orchestration)
4. [Ressources et Références](#ressources-et-références)

## Introduction

Docker révolutionne le déploiement de Brawl Anything en garantissant la cohérence entre les environnements de développement, test, et production. Cette approche containerisée élimine les problèmes de "ça marche sur ma machine" tout en facilitant la scalabilité et la maintenance de l'infrastructure gaming complexe.

### Objectifs d'apprentissage

À la fin de ce chapitre, vous serez capable de :
- Maîtriser Docker et Docker Compose pour le développement gaming
- Créer des Dockerfiles optimisés pour les applications Python et Unity
- Orchestrer des architectures multi-services avec Docker Compose
- Implémenter des stratégies de déploiement robustes et sécurisées
- Optimiser les performances et la sécurité des conteneurs
- Gérer la production avec des outils d'orchestration avancés

### Contexte dans Brawl Anything

Brawl Anything utilise une architecture microservices complexe incluant :
- Backend FastAPI avec base de données PostgreSQL
- Cache Redis pour les sessions temps réel
- Services IA pour la génération de personnages
- Nginx comme reverse proxy et load balancer
- Services de monitoring et logging
- Intégrations externes (Firebase, Nakama)

Docker simplifie cette complexité en encapsulant chaque service dans des conteneurs isolés, reproductibles, et facilement déployables.

## Version Courte - Docker Essentiel

### Résumé Exécutif

Configuration Docker complète pour Brawl Anything avec multi-stage builds, Docker Compose orchestrant tous les services, volumes persistants, réseaux isolés, et configuration prête pour la production avec monitoring intégré.

### Installation Rapide

1. **Installation Docker et Docker Compose**
   ```bash
   # Ubuntu/Debian
   curl -fsSL https://get.docker.com -o get-docker.sh
   sudo sh get-docker.sh
   sudo usermod -aG docker $USER
   
   # Docker Compose
   sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
   sudo chmod +x /usr/local/bin/docker-compose
   
   # Vérification
   docker --version
   docker-compose --version
   ```

2. **Structure de projet Brawl Anything**
   ```
   brawl-anything/
   ├── docker-compose.yml
   ├── docker-compose.prod.yml
   ├── .env
   ├── .env.example
   ├── backend/
   │   ├── Dockerfile
   │   ├── Dockerfile.prod
   │   ├── requirements.txt
   │   └── app/
   ├── nginx/
   │   ├── Dockerfile
   │   ├── nginx.conf
   │   └── sites-available/
   ├── monitoring/
   │   ├── prometheus/
   │   └── grafana/
   └── scripts/
       ├── deploy.sh
       └── backup.sh
   ```

3. **Dockerfile Backend Optimisé**
   ```dockerfile
   # backend/Dockerfile
   FROM python:3.11-slim as base
   
   # Variables d'environnement
   ENV PYTHONUNBUFFERED=1 \
       PYTHONDONTWRITEBYTECODE=1 \
       PIP_NO_CACHE_DIR=1 \
       PIP_DISABLE_PIP_VERSION_CHECK=1
   
   # Dépendances système
   RUN apt-get update && apt-get install -y \
       build-essential \
       curl \
       && rm -rf /var/lib/apt/lists/*
   
   # Stage de développement
   FROM base as development
   
   WORKDIR /app
   
   # Installation des dépendances
   COPY requirements.txt .
   RUN pip install -r requirements.txt
   
   # Code de l'application
   COPY . .
   
   # Port d'exposition
   EXPOSE 8000
   
   # Commande par défaut
   CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--reload"]
   
   # Stage de production
   FROM base as production
   
   # Utilisateur non-root pour sécurité
   RUN groupadd -r appuser && useradd -r -g appuser appuser
   
   WORKDIR /app
   
   # Installation des dépendances de production uniquement
   COPY requirements.txt .
   RUN pip install --no-dev -r requirements.txt
   
   # Code de l'application
   COPY --chown=appuser:appuser . .
   
   # Changement d'utilisateur
   USER appuser
   
   # Health check
   HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 \
       CMD curl -f http://localhost:8000/health || exit 1
   
   EXPOSE 8000
   
   CMD ["gunicorn", "app.main:app", "-w", "4", "-k", "uvicorn.workers.UvicornWorker", "--bind", "0.0.0.0:8000"]
   ```

4. **Docker Compose Complet**
   ```yaml
   # docker-compose.yml
   version: '3.8'
   
   services:
     # Backend API
     api:
       build:
         context: ./backend
         dockerfile: Dockerfile
         target: development
       ports:
         - "8000:8000"
       environment:
         - DATABASE_URL=postgresql://brawl_user:${DB_PASSWORD}@db:5432/brawl_anything
         - REDIS_URL=redis://redis:6379/0
         - ENVIRONMENT=development
       volumes:
         - ./backend:/app
         - api_logs:/app/logs
       depends_on:
         - db
         - redis
       networks:
         - brawl_network
       restart: unless-stopped
   
     # Base de données PostgreSQL
     db:
       image: postgres:15-alpine
       environment:
         POSTGRES_DB: brawl_anything
         POSTGRES_USER: brawl_user
         POSTGRES_PASSWORD: ${DB_PASSWORD}
       volumes:
         - postgres_data:/var/lib/postgresql/data
         - ./database/init.sql:/docker-entrypoint-initdb.d/init.sql
       ports:
         - "5432:5432"
       networks:
         - brawl_network
       restart: unless-stopped
       healthcheck:
         test: ["CMD-SHELL", "pg_isready -U brawl_user -d brawl_anything"]
         interval: 30s
         timeout: 10s
         retries: 5
   
     # Cache Redis
     redis:
       image: redis:7-alpine
       command: redis-server --appendonly yes --requirepass ${REDIS_PASSWORD}
       volumes:
         - redis_data:/data
         - ./redis/redis.conf:/usr/local/etc/redis/redis.conf
       ports:
         - "6379:6379"
       networks:
         - brawl_network
       restart: unless-stopped
       healthcheck:
         test: ["CMD", "redis-cli", "--raw", "incr", "ping"]
         interval: 30s
         timeout: 10s
         retries: 3
   
     # Nginx Reverse Proxy
     nginx:
       build:
         context: ./nginx
         dockerfile: Dockerfile
       ports:
         - "80:80"
         - "443:443"
       volumes:
         - ./nginx/nginx.conf:/etc/nginx/nginx.conf
         - ./nginx/sites-available:/etc/nginx/sites-available
         - nginx_logs:/var/log/nginx
         - static_files:/var/www/static
       depends_on:
         - api
       networks:
         - brawl_network
       restart: unless-stopped
   
     # Monitoring - Prometheus
     prometheus:
       image: prom/prometheus:latest
       ports:
         - "9090:9090"
       volumes:
         - ./monitoring/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml
         - prometheus_data:/prometheus
       command:
         - '--config.file=/etc/prometheus/prometheus.yml'
         - '--storage.tsdb.path=/prometheus'
         - '--web.console.libraries=/etc/prometheus/console_libraries'
         - '--web.console.templates=/etc/prometheus/consoles'
         - '--storage.tsdb.retention.time=200h'
         - '--web.enable-lifecycle'
       networks:
         - brawl_network
       restart: unless-stopped
   
     # Monitoring - Grafana
     grafana:
       image: grafana/grafana:latest
       ports:
         - "3000:3000"
       environment:
         - GF_SECURITY_ADMIN_PASSWORD=${GRAFANA_PASSWORD}
       volumes:
         - grafana_data:/var/lib/grafana
         - ./monitoring/grafana/dashboards:/etc/grafana/provisioning/dashboards
         - ./monitoring/grafana/datasources:/etc/grafana/provisioning/datasources
       networks:
         - brawl_network
       restart: unless-stopped
   
   # Volumes persistants
   volumes:
     postgres_data:
     redis_data:
     api_logs:
     nginx_logs:
     prometheus_data:
     grafana_data:
     static_files:
   
   # Réseaux
   networks:
     brawl_network:
       driver: bridge
       ipam:
         config:
           - subnet: 172.20.0.0/16
   ```

5. **Configuration d'environnement**
   ```bash
   # .env
   # Base de données
   DB_PASSWORD=secure_db_password_here
   
   # Redis
   REDIS_PASSWORD=secure_redis_password_here
   
   # Monitoring
   GRAFANA_PASSWORD=secure_grafana_password_here
   
   # API Keys (pour production)
   OPENAI_API_KEY=your_openai_api_key
   FIREBASE_CONFIG=your_firebase_config
   NAKAMA_SERVER_KEY=your_nakama_key
   
   # Environnement
   ENVIRONMENT=development
   DEBUG=true
   LOG_LEVEL=DEBUG
   ```

6. **Scripts de gestion**
   ```bash
   #!/bin/bash
   # scripts/dev.sh - Démarrage développement
   
   echo "🚀 Starting Brawl Anything development environment"
   
   # Vérifier que Docker est en cours d'exécution
   if ! docker info > /dev/null 2>&1; then
       echo "❌ Docker is not running. Please start Docker first."
       exit 1
   fi
   
   # Créer le fichier .env s'il n'existe pas
   if [ ! -f .env ]; then
       cp .env.example .env
       echo "📝 Created .env file. Please update it with your configuration."
   fi
   
   # Construire et démarrer les services
   docker-compose up --build -d
   
   # Attendre que les services soient prêts
   echo "⏳ Waiting for services to be ready..."
   sleep 10
   
   # Vérifier la santé des services
   docker-compose ps
   
   # Afficher les logs
   echo "📋 Service logs:"
   docker-compose logs --tail=20
   
   echo "✅ Development environment is ready!"
   echo "🌐 API: http://localhost:8000"
   echo "📊 Grafana: http://localhost:3000 (admin/password from .env)"
   echo "📈 Prometheus: http://localhost:9090"
   ```

### Navigation vers Version Complète

Pour une implémentation complète :
- [Fondamentaux Docker](#31-fondamentaux-docker) pour la compréhension approfondie
- [Dockerfile Avancé](#32-dockerfile-avancé) pour l'optimisation des images
- [Docker Compose](#33-docker-compose-multi-services) pour l'orchestration complexe
- [Réseaux et Volumes](#34-réseaux-et-volumes) pour l'architecture avancée
- [Optimisation](#35-optimisation-et-sécurité) pour la performance et sécurité
- [Production](#36-production-et-orchestration) pour le déploiement à grande échelle


## Cours Complet

### 3.1 Fondamentaux Docker

Docker transforme le développement et le déploiement de Brawl Anything en encapsulant chaque composant dans des conteneurs légers, portables, et isolés. Cette approche garantit la cohérence entre tous les environnements tout en simplifiant la gestion des dépendances complexes.

#### Architecture Docker pour Gaming

L'architecture Docker de Brawl Anything suit une approche microservices où chaque composant métier est isolé dans son propre conteneur, permettant un développement, un test, et un déploiement indépendants. Cette séparation facilite la scalabilité horizontale et la maintenance de l'application gaming.

```python
# docker/architecture.py
from typing import Dict, List, Optional, Any
from dataclasses import dataclass
from enum import Enum
import yaml
import json

class ContainerType(Enum):
    """Types de conteneurs dans l'architecture"""
    WEB_SERVER = "web_server"
    API_SERVER = "api_server"
    DATABASE = "database"
    CACHE = "cache"
    MONITORING = "monitoring"
    PROXY = "proxy"
    AI_SERVICE = "ai_service"

class Environment(Enum):
    """Environnements de déploiement"""
    DEVELOPMENT = "development"
    TESTING = "testing"
    STAGING = "staging"
    PRODUCTION = "production"

@dataclass
class ContainerConfig:
    """Configuration d'un conteneur"""
    name: str
    container_type: ContainerType
    image: str
    tag: str
    ports: List[int]
    environment_vars: Dict[str, str]
    volumes: List[str]
    networks: List[str]
    depends_on: List[str]
    health_check: Dict[str, Any]
    resource_limits: Dict[str, str]

class DockerArchitecture:
    """Architecture Docker pour Brawl Anything"""
    
    def __init__(self, environment: Environment):
        self.environment = environment
        self.containers = {}
        self.networks = {}
        self.volumes = {}
        self._initialize_architecture()
    
    def _initialize_architecture(self):
        """Initialiser l'architecture selon l'environnement"""
        # Configuration de base commune
        self._setup_base_containers()
        
        # Ajustements par environnement
        if self.environment == Environment.PRODUCTION:
            self._setup_production_optimizations()
        elif self.environment == Environment.DEVELOPMENT:
            self._setup_development_features()
    
    def _setup_base_containers(self):
        """Configuration des conteneurs de base"""
        
        # API Backend
        self.containers["api"] = ContainerConfig(
            name="brawl-anything-api",
            container_type=ContainerType.API_SERVER,
            image="brawl-anything/api",
            tag="latest",
            ports=[8000],
            environment_vars={
                "DATABASE_URL": "postgresql://brawl_user:${DB_PASSWORD}@db:5432/brawl_anything",
                "REDIS_URL": "redis://redis:6379/0",
                "ENVIRONMENT": self.environment.value,
                "PYTHONUNBUFFERED": "1"
            },
            volumes=[
                "./backend:/app",
                "api_logs:/app/logs",
                "static_files:/app/static"
            ],
            networks=["brawl_network"],
            depends_on=["db", "redis"],
            health_check={
                "test": ["CMD", "curl", "-f", "http://localhost:8000/health"],
                "interval": "30s",
                "timeout": "10s",
                "retries": 3,
                "start_period": "60s"
            },
            resource_limits={
                "memory": "2g",
                "cpus": "1.0"
            }
        )
        
        # Base de données PostgreSQL
        self.containers["db"] = ContainerConfig(
            name="brawl-anything-db",
            container_type=ContainerType.DATABASE,
            image="postgres",
            tag="15-alpine",
            ports=[5432],
            environment_vars={
                "POSTGRES_DB": "brawl_anything",
                "POSTGRES_USER": "brawl_user",
                "POSTGRES_PASSWORD": "${DB_PASSWORD}",
                "POSTGRES_INITDB_ARGS": "--encoding=UTF-8 --lc-collate=C --lc-ctype=C"
            },
            volumes=[
                "postgres_data:/var/lib/postgresql/data",
                "./database/init.sql:/docker-entrypoint-initdb.d/init.sql",
                "./database/postgresql.conf:/etc/postgresql/postgresql.conf"
            ],
            networks=["brawl_network"],
            depends_on=[],
            health_check={
                "test": ["CMD-SHELL", "pg_isready -U brawl_user -d brawl_anything"],
                "interval": "30s",
                "timeout": "10s",
                "retries": 5
            },
            resource_limits={
                "memory": "1g",
                "cpus": "0.5"
            }
        )
        
        # Cache Redis
        self.containers["redis"] = ContainerConfig(
            name="brawl-anything-redis",
            container_type=ContainerType.CACHE,
            image="redis",
            tag="7-alpine",
            ports=[6379],
            environment_vars={},
            volumes=[
                "redis_data:/data",
                "./redis/redis.conf:/usr/local/etc/redis/redis.conf"
            ],
            networks=["brawl_network"],
            depends_on=[],
            health_check={
                "test": ["CMD", "redis-cli", "ping"],
                "interval": "30s",
                "timeout": "10s",
                "retries": 3
            },
            resource_limits={
                "memory": "512m",
                "cpus": "0.25"
            }
        )
        
        # Nginx Reverse Proxy
        self.containers["nginx"] = ContainerConfig(
            name="brawl-anything-nginx",
            container_type=ContainerType.PROXY,
            image="nginx",
            tag="alpine",
            ports=[80, 443],
            environment_vars={},
            volumes=[
                "./nginx/nginx.conf:/etc/nginx/nginx.conf",
                "./nginx/sites-available:/etc/nginx/sites-available",
                "nginx_logs:/var/log/nginx",
                "static_files:/var/www/static"
            ],
            networks=["brawl_network"],
            depends_on=["api"],
            health_check={
                "test": ["CMD", "nginx", "-t"],
                "interval": "30s",
                "timeout": "10s",
                "retries": 3
            },
            resource_limits={
                "memory": "256m",
                "cpus": "0.25"
            }
        )
        
        # Service IA
        self.containers["ai"] = ContainerConfig(
            name="brawl-anything-ai",
            container_type=ContainerType.AI_SERVICE,
            image="brawl-anything/ai",
            tag="latest",
            ports=[8001],
            environment_vars={
                "OPENAI_API_KEY": "${OPENAI_API_KEY}",
                "MODEL_CACHE_DIR": "/app/models",
                "REDIS_URL": "redis://redis:6379/1"
            },
            volumes=[
                "./ai:/app",
                "ai_models:/app/models",
                "ai_logs:/app/logs"
            ],
            networks=["brawl_network"],
            depends_on=["redis"],
            health_check={
                "test": ["CMD", "curl", "-f", "http://localhost:8001/health"],
                "interval": "60s",
                "timeout": "30s",
                "retries": 3,
                "start_period": "120s"
            },
            resource_limits={
                "memory": "4g",
                "cpus": "2.0"
            }
        )
    
    def _setup_production_optimizations(self):
        """Optimisations pour la production"""
        # Augmenter les ressources pour la production
        self.containers["api"].resource_limits = {"memory": "4g", "cpus": "2.0"}
        self.containers["db"].resource_limits = {"memory": "2g", "cpus": "1.0"}
        self.containers["redis"].resource_limits = {"memory": "1g", "cpus": "0.5"}
        
        # Ajouter des répliques pour la haute disponibilité
        self.containers["api"].environment_vars["WORKERS"] = "4"
        
        # Configuration de sécurité renforcée
        for container in self.containers.values():
            container.environment_vars["SECURITY_MODE"] = "strict"
    
    def _setup_development_features(self):
        """Fonctionnalités pour le développement"""
        # Hot reload pour le développement
        self.containers["api"].volumes.append("./backend:/app")
        self.containers["api"].environment_vars["DEBUG"] = "true"
        self.containers["api"].environment_vars["RELOAD"] = "true"
        
        # Ports exposés pour debugging
        self.containers["db"].ports = [5432]
        self.containers["redis"].ports = [6379]
    
    def generate_docker_compose(self) -> str:
        """Générer le fichier docker-compose.yml"""
        compose_config = {
            "version": "3.8",
            "services": {},
            "volumes": {},
            "networks": {}
        }
        
        # Générer les services
        for container_name, container_config in self.containers.items():
            service_config = {
                "image": f"{container_config.image}:{container_config.tag}",
                "container_name": container_config.name,
                "restart": "unless-stopped"
            }
            
            # Ports
            if container_config.ports:
                service_config["ports"] = [f"{port}:{port}" for port in container_config.ports]
            
            # Variables d'environnement
            if container_config.environment_vars:
                service_config["environment"] = container_config.environment_vars
            
            # Volumes
            if container_config.volumes:
                service_config["volumes"] = container_config.volumes
            
            # Réseaux
            if container_config.networks:
                service_config["networks"] = container_config.networks
            
            # Dépendances
            if container_config.depends_on:
                service_config["depends_on"] = container_config.depends_on
            
            # Health check
            if container_config.health_check:
                service_config["healthcheck"] = container_config.health_check
            
            # Limites de ressources
            if container_config.resource_limits:
                service_config["deploy"] = {
                    "resources": {
                        "limits": container_config.resource_limits
                    }
                }
            
            compose_config["services"][container_name] = service_config
        
        # Générer les volumes
        volume_names = set()
        for container_config in self.containers.values():
            for volume in container_config.volumes:
                if ":" in volume and not volume.startswith("./"):
                    volume_name = volume.split(":")[0]
                    volume_names.add(volume_name)
        
        for volume_name in volume_names:
            compose_config["volumes"][volume_name] = {}
        
        # Générer les réseaux
        compose_config["networks"]["brawl_network"] = {
            "driver": "bridge",
            "ipam": {
                "config": [{"subnet": "172.20.0.0/16"}]
            }
        }
        
        return yaml.dump(compose_config, default_flow_style=False, sort_keys=False)

# Gestionnaire de conteneurs pour Brawl Anything
class ContainerManager:
    """Gestionnaire de conteneurs Docker"""
    
    def __init__(self, architecture: DockerArchitecture):
        self.architecture = architecture
        self.running_containers = {}
    
    def build_images(self, force_rebuild: bool = False) -> bool:
        """Construire les images Docker"""
        import subprocess
        
        build_commands = {
            "api": "docker build -t brawl-anything/api:latest ./backend",
            "ai": "docker build -t brawl-anything/ai:latest ./ai",
            "nginx": "docker build -t brawl-anything/nginx:latest ./nginx"
        }
        
        for service, command in build_commands.items():
            if force_rebuild:
                command += " --no-cache"
            
            print(f"🔨 Building {service} image...")
            result = subprocess.run(command.split(), capture_output=True, text=True)
            
            if result.returncode != 0:
                print(f"❌ Failed to build {service}: {result.stderr}")
                return False
            else:
                print(f"✅ Successfully built {service}")
        
        return True
    
    def start_services(self, services: List[str] = None) -> bool:
        """Démarrer les services"""
        import subprocess
        
        if services is None:
            services = list(self.architecture.containers.keys())
        
        # Générer le docker-compose.yml
        compose_content = self.architecture.generate_docker_compose()
        with open("docker-compose.yml", "w") as f:
            f.write(compose_content)
        
        # Démarrer les services
        command = ["docker-compose", "up", "-d"] + services
        
        print(f"🚀 Starting services: {', '.join(services)}")
        result = subprocess.run(command, capture_output=True, text=True)
        
        if result.returncode != 0:
            print(f"❌ Failed to start services: {result.stderr}")
            return False
        
        print("✅ Services started successfully")
        return True
    
    def stop_services(self, services: List[str] = None) -> bool:
        """Arrêter les services"""
        import subprocess
        
        if services is None:
            command = ["docker-compose", "down"]
        else:
            command = ["docker-compose", "stop"] + services
        
        print("🛑 Stopping services...")
        result = subprocess.run(command, capture_output=True, text=True)
        
        if result.returncode != 0:
            print(f"❌ Failed to stop services: {result.stderr}")
            return False
        
        print("✅ Services stopped successfully")
        return True
    
    def get_service_logs(self, service: str, lines: int = 100) -> str:
        """Obtenir les logs d'un service"""
        import subprocess
        
        command = ["docker-compose", "logs", "--tail", str(lines), service]
        result = subprocess.run(command, capture_output=True, text=True)
        
        return result.stdout if result.returncode == 0 else result.stderr
    
    def execute_command(self, service: str, command: str) -> str:
        """Exécuter une commande dans un conteneur"""
        import subprocess
        
        docker_command = ["docker-compose", "exec", service] + command.split()
        result = subprocess.run(docker_command, capture_output=True, text=True)
        
        return result.stdout if result.returncode == 0 else result.stderr
    
    def health_check(self) -> Dict[str, bool]:
        """Vérifier la santé de tous les services"""
        import subprocess
        
        health_status = {}
        
        for service_name in self.architecture.containers.keys():
            command = ["docker-compose", "ps", "-q", service_name]
            result = subprocess.run(command, capture_output=True, text=True)
            
            if result.returncode == 0 and result.stdout.strip():
                # Vérifier le statut du conteneur
                container_id = result.stdout.strip()
                inspect_command = ["docker", "inspect", "--format", "{{.State.Health.Status}}", container_id]
                inspect_result = subprocess.run(inspect_command, capture_output=True, text=True)
                
                if inspect_result.returncode == 0:
                    health_status[service_name] = inspect_result.stdout.strip() == "healthy"
                else:
                    # Pas de health check défini, vérifier si le conteneur est en cours d'exécution
                    status_command = ["docker", "inspect", "--format", "{{.State.Status}}", container_id]
                    status_result = subprocess.run(status_command, capture_output=True, text=True)
                    health_status[service_name] = status_result.stdout.strip() == "running"
            else:
                health_status[service_name] = False
        
        return health_status

# Utilitaires Docker pour Brawl Anything
class DockerUtils:
    """Utilitaires Docker"""
    
    @staticmethod
    def cleanup_unused_resources():
        """Nettoyer les ressources Docker inutilisées"""
        import subprocess
        
        commands = [
            ["docker", "system", "prune", "-f"],
            ["docker", "volume", "prune", "-f"],
            ["docker", "network", "prune", "-f"]
        ]
        
        for command in commands:
            subprocess.run(command, capture_output=True)
        
        print("🧹 Docker cleanup completed")
    
    @staticmethod
    def backup_volumes(backup_dir: str = "./backups"):
        """Sauvegarder les volumes Docker"""
        import subprocess
        import os
        from datetime import datetime
        
        os.makedirs(backup_dir, exist_ok=True)
        timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
        
        volumes = ["postgres_data", "redis_data", "static_files"]
        
        for volume in volumes:
            backup_file = f"{backup_dir}/{volume}_{timestamp}.tar"
            command = [
                "docker", "run", "--rm",
                "-v", f"{volume}:/data",
                "-v", f"{os.path.abspath(backup_dir)}:/backup",
                "alpine",
                "tar", "czf", f"/backup/{volume}_{timestamp}.tar.gz", "-C", "/data", "."
            ]
            
            result = subprocess.run(command, capture_output=True, text=True)
            
            if result.returncode == 0:
                print(f"✅ Backed up {volume}")
            else:
                print(f"❌ Failed to backup {volume}: {result.stderr}")
    
    @staticmethod
    def restore_volume(volume_name: str, backup_file: str):
        """Restaurer un volume depuis une sauvegarde"""
        import subprocess
        import os
        
        if not os.path.exists(backup_file):
            print(f"❌ Backup file {backup_file} not found")
            return False
        
        command = [
            "docker", "run", "--rm",
            "-v", f"{volume_name}:/data",
            "-v", f"{os.path.abspath(os.path.dirname(backup_file))}:/backup",
            "alpine",
            "sh", "-c", f"cd /data && tar xzf /backup/{os.path.basename(backup_file)} --strip 1"
        ]
        
        result = subprocess.run(command, capture_output=True, text=True)
        
        if result.returncode == 0:
            print(f"✅ Restored {volume_name}")
            return True
        else:
            print(f"❌ Failed to restore {volume_name}: {result.stderr}")
            return False

# Configuration pour Brawl Anything
def setup_brawl_anything_docker(environment: Environment = Environment.DEVELOPMENT):
    """Configuration Docker pour Brawl Anything"""
    
    # Créer l'architecture
    architecture = DockerArchitecture(environment)
    
    # Créer le gestionnaire
    manager = ContainerManager(architecture)
    
    # Générer les fichiers de configuration
    compose_content = architecture.generate_docker_compose()
    
    # Sauvegarder la configuration
    filename = f"docker-compose.{environment.value}.yml"
    with open(filename, "w") as f:
        f.write(compose_content)
    
    print(f"✅ Generated {filename}")
    
    return architecture, manager

# Exemple d'utilisation
if __name__ == "__main__":
    # Configuration pour développement
    dev_arch, dev_manager = setup_brawl_anything_docker(Environment.DEVELOPMENT)
    
    # Configuration pour production
    prod_arch, prod_manager = setup_brawl_anything_docker(Environment.PRODUCTION)
    
    print("🐳 Docker configuration for Brawl Anything generated successfully!")
```

Cette architecture Docker pour Brawl Anything fournit une base solide et extensible pour le développement, le test, et le déploiement de l'application gaming. Elle sépare clairement les responsabilités, facilite la scalabilité, et garantit la cohérence entre tous les environnements.

#### Concepts Clés Docker pour Gaming

Docker apporte des avantages spécifiques au développement gaming qui transforment la façon dont Brawl Anything est développé et déployé. L'isolation des processus garantit que les services critiques comme le moteur de combat ne sont pas affectés par les autres composants, tandis que la reproductibilité élimine les problèmes de configuration entre les environnements de développement et de production.

La containerisation permet également une scalabilité granulaire où chaque service peut être mis à l'échelle indépendamment selon les besoins. Par exemple, les services IA peuvent être répliqués sur des machines avec GPU tandis que les services de base de données restent sur des instances optimisées pour le stockage.

L'approche microservices facilite les déploiements continus essentiels pour un jeu en ligne où les mises à jour doivent être déployées sans interruption de service. Chaque composant peut être mis à jour, testé, et déployé indépendamment, réduisant les risques et permettant des cycles de développement plus rapides.

La gestion des dépendances devient triviale avec Docker car chaque service embarque ses propres dépendances dans l'image, éliminant les conflits de versions et les problèmes de compatibilité. Ceci est particulièrement important pour Brawl Anything qui utilise des bibliothèques IA spécialisées, des bases de données spécifiques, et des services externes avec des exigences particulières.

#### Workflow Docker pour Brawl Anything

Le workflow Docker de Brawl Anything suit un cycle de développement optimisé qui commence par la création d'images de base légères et sécurisées. Les développeurs travaillent avec des conteneurs de développement qui incluent des outils de debugging et de hot-reload, permettant un développement rapide et efficace.

Les tests sont exécutés dans des conteneurs isolés qui reproduisent exactement l'environnement de production, garantissant que les tests sont fiables et représentatifs. Cette approche élimine les faux positifs et négatifs causés par les différences d'environnement.

Le processus de build utilise des multi-stage builds pour optimiser la taille des images et séparer les dépendances de développement des dépendances de production. Cette technique réduit significativement la surface d'attaque et améliore les performances de déploiement.

La stratégie de déploiement utilise des images immutables taguées avec des versions sémantiques, permettant des rollbacks rapides et fiables en cas de problème. Les déploiements blue-green et canary sont facilités par la nature stateless des conteneurs Docker.

#### Sécurité Docker pour Gaming

La sécurité Docker pour Brawl Anything suit les meilleures pratiques de l'industrie adaptées aux spécificités du gaming. Les conteneurs s'exécutent avec des utilisateurs non-root et des capabilities limitées, réduisant l'impact potentiel des vulnérabilités.

Les images sont scannées automatiquement pour détecter les vulnérabilités connues, et les mises à jour de sécurité sont appliquées régulièrement. Les secrets comme les clés API et les mots de passe sont gérés via des systèmes dédiés et ne sont jamais inclus dans les images.

Les réseaux Docker sont segmentés pour isoler les services sensibles comme la base de données des services publics comme l'API. Cette approche defense-in-depth limite la propagation des attaques et protège les données critiques des joueurs.

Le monitoring de sécurité inclut la surveillance des comportements anormaux des conteneurs, la détection d'intrusion, et l'audit des accès aux ressources sensibles. Ces mesures sont essentielles pour maintenir la confiance des joueurs et protéger l'intégrité du jeu.


### 3.2 Dockerfile Avancé

La création de Dockerfiles optimisés pour Brawl Anything nécessite une approche sophistiquée qui équilibre performance, sécurité, et maintenabilité. Les multi-stage builds permettent de créer des images de production légères tout en conservant les outils de développement nécessaires.

#### Dockerfile Backend FastAPI Optimisé

```dockerfile
# backend/Dockerfile
# Multi-stage build pour Brawl Anything API

# Stage 1: Base image avec dépendances système
FROM python:3.11-slim as base

# Métadonnées
LABEL maintainer="Brawl Anything Team <dev@brawlanything.com>"
LABEL version="1.0.0"
LABEL description="Brawl Anything FastAPI Backend"

# Variables d'environnement globales
ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1 \
    PIP_DEFAULT_TIMEOUT=100

# Installation des dépendances système
RUN apt-get update && apt-get install -y \
    # Dépendances de compilation
    build-essential \
    gcc \
    g++ \
    # Outils réseau et debugging
    curl \
    wget \
    netcat-openbsd \
    # Dépendances pour PostgreSQL
    libpq-dev \
    # Dépendances pour les images (Pillow)
    libjpeg-dev \
    libpng-dev \
    libfreetype6-dev \
    # Dépendances pour les calculs scientifiques
    libopenblas-dev \
    liblapack-dev \
    # Nettoyage
    && rm -rf /var/lib/apt/lists/* \
    && apt-get clean

# Stage 2: Dependencies installation
FROM base as dependencies

# Répertoire de travail
WORKDIR /app

# Copie des fichiers de dépendances
COPY requirements.txt requirements-dev.txt ./

# Installation des dépendances Python
RUN pip install --upgrade pip setuptools wheel && \
    pip install -r requirements.txt

# Stage 3: Development environment
FROM dependencies as development

# Installation des dépendances de développement
RUN pip install -r requirements-dev.txt

# Outils de développement supplémentaires
RUN pip install \
    ipython \
    jupyter \
    pytest-xdist \
    pytest-cov \
    black \
    isort \
    flake8 \
    mypy

# Configuration pour le développement
ENV ENVIRONMENT=development \
    DEBUG=true \
    LOG_LEVEL=DEBUG \
    RELOAD=true

# Copie du code source (sera monté en volume en dev)
COPY . .

# Port d'exposition
EXPOSE 8000

# Script d'entrée pour le développement
COPY scripts/dev-entrypoint.sh /usr/local/bin/
RUN chmod +x /usr/local/bin/dev-entrypoint.sh

# Commande par défaut pour le développement
CMD ["dev-entrypoint.sh"]

# Stage 4: Testing environment
FROM dependencies as testing

# Installation des dépendances de test
RUN pip install \
    pytest \
    pytest-asyncio \
    pytest-cov \
    pytest-mock \
    httpx \
    factory-boy

# Configuration pour les tests
ENV ENVIRONMENT=testing \
    DEBUG=false \
    LOG_LEVEL=INFO

# Copie du code source
COPY . .

# Commande pour les tests
CMD ["pytest", "-v", "--cov=app", "--cov-report=html", "--cov-report=term"]

# Stage 5: Production build
FROM base as production-build

WORKDIR /app

# Installation des dépendances de production uniquement
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copie du code source
COPY . .

# Compilation des assets statiques si nécessaire
RUN python -m compileall app/

# Stage 6: Production runtime
FROM python:3.11-slim as production

# Métadonnées de production
LABEL stage="production"

# Variables d'environnement de production
ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    ENVIRONMENT=production \
    DEBUG=false \
    LOG_LEVEL=INFO

# Installation des dépendances runtime uniquement
RUN apt-get update && apt-get install -y \
    # Dépendances runtime minimales
    libpq5 \
    libjpeg62-turbo \
    libpng16-16 \
    libfreetype6 \
    libopenblas0 \
    # Outils de monitoring
    curl \
    # Nettoyage
    && rm -rf /var/lib/apt/lists/* \
    && apt-get clean

# Création d'un utilisateur non-root pour la sécurité
RUN groupadd -r appuser && \
    useradd -r -g appuser -d /app -s /bin/bash appuser && \
    mkdir -p /app/logs /app/static /app/uploads && \
    chown -R appuser:appuser /app

# Répertoire de travail
WORKDIR /app

# Copie des dépendances depuis le stage de build
COPY --from=production-build /usr/local/lib/python3.11/site-packages /usr/local/lib/python3.11/site-packages
COPY --from=production-build /usr/local/bin /usr/local/bin

# Copie du code de l'application
COPY --from=production-build --chown=appuser:appuser /app .

# Changement vers l'utilisateur non-root
USER appuser

# Health check optimisé
HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 \
    CMD curl -f http://localhost:8000/health || exit 1

# Port d'exposition
EXPOSE 8000

# Script d'entrée pour la production
COPY --chown=appuser:appuser scripts/prod-entrypoint.sh /usr/local/bin/
USER root
RUN chmod +x /usr/local/bin/prod-entrypoint.sh
USER appuser

# Commande par défaut pour la production
CMD ["prod-entrypoint.sh"]
```

#### Scripts d'Entrée Optimisés

```bash
#!/bin/bash
# scripts/dev-entrypoint.sh
# Script d'entrée pour l'environnement de développement

set -e

echo "🚀 Starting Brawl Anything API in development mode"

# Attendre que la base de données soit prête
echo "⏳ Waiting for database..."
while ! nc -z db 5432; do
    sleep 1
done
echo "✅ Database is ready"

# Attendre que Redis soit prêt
echo "⏳ Waiting for Redis..."
while ! nc -z redis 6379; do
    sleep 1
done
echo "✅ Redis is ready"

# Exécuter les migrations de base de données
echo "🔄 Running database migrations..."
alembic upgrade head

# Créer les données de test si nécessaire
if [ "$CREATE_TEST_DATA" = "true" ]; then
    echo "📊 Creating test data..."
    python scripts/create_test_data.py
fi

# Démarrer l'application avec hot reload
echo "🎮 Starting Brawl Anything API with hot reload..."
exec uvicorn app.main:app \
    --host 0.0.0.0 \
    --port 8000 \
    --reload \
    --reload-dir app \
    --log-level debug
```

```bash
#!/bin/bash
# scripts/prod-entrypoint.sh
# Script d'entrée pour l'environnement de production

set -e

echo "🚀 Starting Brawl Anything API in production mode"

# Vérifications de santé des services
echo "🔍 Checking service dependencies..."

# Vérifier la base de données
if ! nc -z db 5432; then
    echo "❌ Database is not available"
    exit 1
fi

# Vérifier Redis
if ! nc -z redis 6379; then
    echo "❌ Redis is not available"
    exit 1
fi

# Exécuter les migrations de base de données
echo "🔄 Running database migrations..."
alembic upgrade head

# Vérifier l'intégrité de l'application
echo "🧪 Running health checks..."
python -c "
import sys
from app.core.config import settings
from app.core.database import engine
from sqlalchemy import text

try:
    with engine.connect() as conn:
        conn.execute(text('SELECT 1'))
    print('✅ Database connection successful')
except Exception as e:
    print(f'❌ Database connection failed: {e}')
    sys.exit(1)
"

# Optimisations de performance
echo "⚡ Applying performance optimizations..."

# Précompilation des templates Jinja2 si utilisés
if [ -d "app/templates" ]; then
    python -c "
from jinja2 import Environment, FileSystemLoader
env = Environment(loader=FileSystemLoader('app/templates'))
env.compile_templates('app/templates_compiled')
"
fi

# Préchauffage du cache Redis si nécessaire
python -c "
from app.core.cache import cache_manager
cache_manager.warmup()
print('✅ Cache warmed up')
"

# Démarrer l'application avec Gunicorn
echo "🎮 Starting Brawl Anything API with Gunicorn..."

# Calcul automatique du nombre de workers
WORKERS=${WORKERS:-$(python -c "import multiprocessing; print(min(4, multiprocessing.cpu_count() * 2 + 1))")}

exec gunicorn app.main:app \
    --bind 0.0.0.0:8000 \
    --workers $WORKERS \
    --worker-class uvicorn.workers.UvicornWorker \
    --worker-connections 1000 \
    --max-requests 1000 \
    --max-requests-jitter 100 \
    --timeout 30 \
    --keep-alive 2 \
    --log-level info \
    --access-logfile - \
    --error-logfile - \
    --capture-output
```

#### Dockerfile Service IA Spécialisé

```dockerfile
# ai/Dockerfile
# Dockerfile optimisé pour les services IA de Brawl Anything

FROM nvidia/cuda:11.8-runtime-ubuntu22.04 as base

# Métadonnées
LABEL maintainer="Brawl Anything AI Team"
LABEL description="Brawl Anything AI Character Generation Service"
LABEL gpu-support="true"

# Variables d'environnement
ENV DEBIAN_FRONTEND=noninteractive \
    PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    CUDA_VISIBLE_DEVICES=0

# Installation des dépendances système
RUN apt-get update && apt-get install -y \
    python3.11 \
    python3.11-dev \
    python3-pip \
    # Dépendances pour les modèles IA
    libgl1-mesa-glx \
    libglib2.0-0 \
    libsm6 \
    libxext6 \
    libxrender-dev \
    libgomp1 \
    # Outils de développement
    git \
    curl \
    wget \
    && rm -rf /var/lib/apt/lists/*

# Installation de Python et pip
RUN update-alternatives --install /usr/bin/python python /usr/bin/python3.11 1 && \
    update-alternatives --install /usr/bin/pip pip /usr/bin/pip3 1

# Stage pour les dépendances IA
FROM base as ai-dependencies

WORKDIR /app

# Copie des requirements
COPY requirements-ai.txt .

# Installation des dépendances IA (PyTorch, Transformers, etc.)
RUN pip install --upgrade pip && \
    pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118 && \
    pip install -r requirements-ai.txt

# Téléchargement des modèles pré-entraînés
RUN python -c "
from transformers import AutoTokenizer, AutoModel
from diffusers import StableDiffusionPipeline

# Télécharger les modèles pour la génération de texte
tokenizer = AutoTokenizer.from_pretrained('gpt2')
model = AutoModel.from_pretrained('gpt2')

# Télécharger les modèles pour la génération d'images
pipeline = StableDiffusionPipeline.from_pretrained('runwayml/stable-diffusion-v1-5')

print('✅ AI models downloaded successfully')
"

# Stage de production IA
FROM ai-dependencies as ai-production

# Création d'un utilisateur pour la sécurité
RUN groupadd -r aiuser && \
    useradd -r -g aiuser -d /app -s /bin/bash aiuser && \
    mkdir -p /app/models /app/cache /app/logs && \
    chown -R aiuser:aiuser /app

# Copie du code de l'application
COPY --chown=aiuser:aiuser . .

# Changement vers l'utilisateur non-root
USER aiuser

# Configuration des modèles
ENV TRANSFORMERS_CACHE=/app/cache \
    HF_HOME=/app/cache \
    MODEL_CACHE_DIR=/app/models

# Health check spécialisé pour l'IA
HEALTHCHECK --interval=60s --timeout=30s --start-period=120s --retries=3 \
    CMD python -c "
import torch
import requests
print(f'CUDA available: {torch.cuda.is_available()}')
response = requests.get('http://localhost:8001/health')
exit(0 if response.status_code == 200 else 1)
"

EXPOSE 8001

# Commande optimisée pour l'IA
CMD ["python", "-m", "uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8001", "--workers", "1"]
```

### 3.3 Docker Compose Multi-Services

Docker Compose orchestrer l'architecture complexe de Brawl Anything en définissant et gérant tous les services nécessaires dans un environnement cohérent et reproductible. Cette approche déclarative simplifie le déploiement et la gestion des dépendances entre services.

#### Configuration Docker Compose Complète

```yaml
# docker-compose.yml
# Configuration complète pour Brawl Anything

version: '3.8'

# Configuration des services
services:
  # API Backend Principal
  api:
    build:
      context: ./backend
      dockerfile: Dockerfile
      target: ${BUILD_TARGET:-development}
      args:
        - BUILD_DATE=${BUILD_DATE}
        - VCS_REF=${VCS_REF}
    image: brawl-anything/api:${TAG:-latest}
    container_name: brawl-anything-api
    restart: unless-stopped
    ports:
      - "${API_PORT:-8000}:8000"
    environment:
      # Base de données
      - DATABASE_URL=postgresql://${DB_USER:-brawl_user}:${DB_PASSWORD}@db:5432/${DB_NAME:-brawl_anything}
      - DATABASE_POOL_SIZE=${DATABASE_POOL_SIZE:-20}
      - DATABASE_MAX_OVERFLOW=${DATABASE_MAX_OVERFLOW:-30}
      
      # Cache Redis
      - REDIS_URL=redis://:${REDIS_PASSWORD}@redis:6379/0
      - REDIS_CACHE_TTL=${REDIS_CACHE_TTL:-3600}
      
      # Configuration de l'application
      - ENVIRONMENT=${ENVIRONMENT:-development}
      - DEBUG=${DEBUG:-true}
      - LOG_LEVEL=${LOG_LEVEL:-DEBUG}
      - SECRET_KEY=${SECRET_KEY}
      
      # Services externes
      - OPENAI_API_KEY=${OPENAI_API_KEY}
      - FIREBASE_CONFIG=${FIREBASE_CONFIG}
      - NAKAMA_SERVER_KEY=${NAKAMA_SERVER_KEY}
      
      # Monitoring
      - SENTRY_DSN=${SENTRY_DSN}
      - PROMETHEUS_ENABLED=${PROMETHEUS_ENABLED:-true}
    volumes:
      - ./backend:/app:${VOLUME_MODE:-rw}
      - api_logs:/app/logs
      - static_files:/app/static
      - uploads:/app/uploads
    networks:
      - brawl_network
      - monitoring_network
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 60s
    deploy:
      resources:
        limits:
          memory: ${API_MEMORY_LIMIT:-2g}
          cpus: '${API_CPU_LIMIT:-1.0}'
        reservations:
          memory: ${API_MEMORY_RESERVATION:-1g}
          cpus: '${API_CPU_RESERVATION:-0.5}'

  # Service IA pour génération de personnages
  ai:
    build:
      context: ./ai
      dockerfile: Dockerfile
      target: ai-production
    image: brawl-anything/ai:${TAG:-latest}
    container_name: brawl-anything-ai
    restart: unless-stopped
    ports:
      - "${AI_PORT:-8001}:8001"
    environment:
      - OPENAI_API_KEY=${OPENAI_API_KEY}
      - HUGGINGFACE_TOKEN=${HUGGINGFACE_TOKEN}
      - MODEL_CACHE_DIR=/app/models
      - CUDA_VISIBLE_DEVICES=${CUDA_DEVICES:-0}
      - TORCH_CUDA_ARCH_LIST=${TORCH_CUDA_ARCH_LIST:-"7.5;8.0;8.6"}
    volumes:
      - ai_models:/app/models
      - ai_cache:/app/cache
      - ai_logs:/app/logs
    networks:
      - brawl_network
    depends_on:
      - redis
    healthcheck:
      test: ["CMD", "python", "-c", "import requests; requests.get('http://localhost:8001/health')"]
      interval: 60s
      timeout: 30s
      retries: 3
      start_period: 120s
    deploy:
      resources:
        limits:
          memory: 8g
          cpus: '4.0'
        reservations:
          memory: 4g
          cpus: '2.0'
      # Réservation GPU si disponible
      # devices:
      #   - driver: nvidia
      #     count: 1
      #     capabilities: [gpu]

  # Base de données PostgreSQL
  db:
    image: postgres:15-alpine
    container_name: brawl-anything-db
    restart: unless-stopped
    ports:
      - "${DB_PORT:-5432}:5432"
    environment:
      - POSTGRES_DB=${DB_NAME:-brawl_anything}
      - POSTGRES_USER=${DB_USER:-brawl_user}
      - POSTGRES_PASSWORD=${DB_PASSWORD}
      - POSTGRES_INITDB_ARGS=--encoding=UTF-8 --lc-collate=C --lc-ctype=C
      - PGDATA=/var/lib/postgresql/data/pgdata
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./database/init.sql:/docker-entrypoint-initdb.d/01-init.sql
      - ./database/seed.sql:/docker-entrypoint-initdb.d/02-seed.sql
      - ./database/postgresql.conf:/etc/postgresql/postgresql.conf
      - ./database/pg_hba.conf:/etc/postgresql/pg_hba.conf
    networks:
      - brawl_network
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER:-brawl_user} -d ${DB_NAME:-brawl_anything}"]
      interval: 30s
      timeout: 10s
      retries: 5
      start_period: 30s
    deploy:
      resources:
        limits:
          memory: ${DB_MEMORY_LIMIT:-2g}
          cpus: '${DB_CPU_LIMIT:-1.0}'
        reservations:
          memory: ${DB_MEMORY_RESERVATION:-1g}
          cpus: '${DB_CPU_RESERVATION:-0.5}'

  # Cache Redis
  redis:
    image: redis:7-alpine
    container_name: brawl-anything-redis
    restart: unless-stopped
    ports:
      - "${REDIS_PORT:-6379}:6379"
    command: >
      redis-server 
      --requirepass ${REDIS_PASSWORD}
      --appendonly yes
      --appendfsync everysec
      --maxmemory ${REDIS_MAX_MEMORY:-1gb}
      --maxmemory-policy allkeys-lru
    volumes:
      - redis_data:/data
      - ./redis/redis.conf:/usr/local/etc/redis/redis.conf
    networks:
      - brawl_network
    healthcheck:
      test: ["CMD", "redis-cli", "--raw", "incr", "ping"]
      interval: 30s
      timeout: 10s
      retries: 3
    deploy:
      resources:
        limits:
          memory: ${REDIS_MEMORY_LIMIT:-1g}
          cpus: '${REDIS_CPU_LIMIT:-0.5}'

  # Nginx Reverse Proxy
  nginx:
    build:
      context: ./nginx
      dockerfile: Dockerfile
    image: brawl-anything/nginx:${TAG:-latest}
    container_name: brawl-anything-nginx
    restart: unless-stopped
    ports:
      - "${HTTP_PORT:-80}:80"
      - "${HTTPS_PORT:-443}:443"
    environment:
      - NGINX_ENVSUBST_TEMPLATE_DIR=/etc/nginx/templates
      - NGINX_ENVSUBST_OUTPUT_DIR=/etc/nginx/conf.d
      - API_UPSTREAM=api:8000
      - AI_UPSTREAM=ai:8001
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf
      - ./nginx/templates:/etc/nginx/templates
      - ./nginx/ssl:/etc/nginx/ssl
      - nginx_logs:/var/log/nginx
      - static_files:/var/www/static:ro
      - certbot_webroot:/var/www/certbot
    networks:
      - brawl_network
    depends_on:
      - api
      - ai
    healthcheck:
      test: ["CMD", "nginx", "-t"]
      interval: 30s
      timeout: 10s
      retries: 3

  # Monitoring - Prometheus
  prometheus:
    image: prom/prometheus:latest
    container_name: brawl-anything-prometheus
    restart: unless-stopped
    ports:
      - "${PROMETHEUS_PORT:-9090}:9090"
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--web.console.libraries=/etc/prometheus/console_libraries'
      - '--web.console.templates=/etc/prometheus/consoles'
      - '--storage.tsdb.retention.time=${PROMETHEUS_RETENTION:-30d}'
      - '--web.enable-lifecycle'
      - '--web.enable-admin-api'
    volumes:
      - ./monitoring/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml
      - ./monitoring/prometheus/rules:/etc/prometheus/rules
      - prometheus_data:/prometheus
    networks:
      - monitoring_network
      - brawl_network
    healthcheck:
      test: ["CMD", "wget", "--quiet", "--tries=1", "--spider", "http://localhost:9090/-/healthy"]
      interval: 30s
      timeout: 10s
      retries: 3

  # Monitoring - Grafana
  grafana:
    image: grafana/grafana:latest
    container_name: brawl-anything-grafana
    restart: unless-stopped
    ports:
      - "${GRAFANA_PORT:-3000}:3000"
    environment:
      - GF_SECURITY_ADMIN_USER=${GRAFANA_USER:-admin}
      - GF_SECURITY_ADMIN_PASSWORD=${GRAFANA_PASSWORD}
      - GF_INSTALL_PLUGINS=grafana-piechart-panel,grafana-worldmap-panel
      - GF_USERS_ALLOW_SIGN_UP=false
      - GF_ANALYTICS_REPORTING_ENABLED=false
    volumes:
      - grafana_data:/var/lib/grafana
      - ./monitoring/grafana/dashboards:/etc/grafana/provisioning/dashboards
      - ./monitoring/grafana/datasources:/etc/grafana/provisioning/datasources
    networks:
      - monitoring_network
    depends_on:
      - prometheus
    healthcheck:
      test: ["CMD-SHELL", "curl -f http://localhost:3000/api/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  # Exporters pour monitoring
  node-exporter:
    image: prom/node-exporter:latest
    container_name: brawl-anything-node-exporter
    restart: unless-stopped
    ports:
      - "9100:9100"
    command:
      - '--path.procfs=/host/proc'
      - '--path.rootfs=/rootfs'
      - '--path.sysfs=/host/sys'
      - '--collector.filesystem.mount-points-exclude=^/(sys|proc|dev|host|etc)($$|/)'
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    networks:
      - monitoring_network

  postgres-exporter:
    image: prometheuscommunity/postgres-exporter:latest
    container_name: brawl-anything-postgres-exporter
    restart: unless-stopped
    ports:
      - "9187:9187"
    environment:
      - DATA_SOURCE_NAME=postgresql://${DB_USER:-brawl_user}:${DB_PASSWORD}@db:5432/${DB_NAME:-brawl_anything}?sslmode=disable
    networks:
      - brawl_network
      - monitoring_network
    depends_on:
      - db

  redis-exporter:
    image: oliver006/redis_exporter:latest
    container_name: brawl-anything-redis-exporter
    restart: unless-stopped
    ports:
      - "9121:9121"
    environment:
      - REDIS_ADDR=redis://redis:6379
      - REDIS_PASSWORD=${REDIS_PASSWORD}
    networks:
      - brawl_network
      - monitoring_network
    depends_on:
      - redis

  # Service de backup automatique
  backup:
    build:
      context: ./backup
      dockerfile: Dockerfile
    image: brawl-anything/backup:${TAG:-latest}
    container_name: brawl-anything-backup
    restart: unless-stopped
    environment:
      - BACKUP_SCHEDULE=${BACKUP_SCHEDULE:-0 2 * * *}
      - BACKUP_RETENTION_DAYS=${BACKUP_RETENTION_DAYS:-30}
      - S3_BUCKET=${BACKUP_S3_BUCKET}
      - AWS_ACCESS_KEY_ID=${AWS_ACCESS_KEY_ID}
      - AWS_SECRET_ACCESS_KEY=${AWS_SECRET_ACCESS_KEY}
    volumes:
      - postgres_data:/backup/postgres:ro
      - redis_data:/backup/redis:ro
      - static_files:/backup/static:ro
      - backup_storage:/backup/output
    networks:
      - brawl_network
    depends_on:
      - db
      - redis

# Configuration des volumes
volumes:
  # Données persistantes
  postgres_data:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: ${DATA_DIR:-./data}/postgres
  
  redis_data:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: ${DATA_DIR:-./data}/redis
  
  # Logs
  api_logs:
    driver: local
  nginx_logs:
    driver: local
  ai_logs:
    driver: local
  
  # Fichiers statiques et uploads
  static_files:
    driver: local
  uploads:
    driver: local
  
  # Modèles IA
  ai_models:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: ${AI_MODELS_DIR:-./data/ai_models}
  ai_cache:
    driver: local
  
  # Monitoring
  prometheus_data:
    driver: local
  grafana_data:
    driver: local
  
  # Backup
  backup_storage:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: ${BACKUP_DIR:-./backups}
  
  # SSL/TLS
  certbot_webroot:
    driver: local

# Configuration des réseaux
networks:
  # Réseau principal pour les services de l'application
  brawl_network:
    driver: bridge
    ipam:
      config:
        - subnet: 172.20.0.0/16
          gateway: 172.20.0.1
    driver_opts:
      com.docker.network.bridge.name: brawl-br0
      com.docker.network.driver.mtu: 1500
  
  # Réseau isolé pour le monitoring
  monitoring_network:
    driver: bridge
    ipam:
      config:
        - subnet: 172.21.0.0/16
          gateway: 172.21.0.1
    driver_opts:
      com.docker.network.bridge.name: monitoring-br0
```

### 3.4 Réseaux et Volumes

La gestion des réseaux et volumes Docker pour Brawl Anything assure l'isolation sécurisée des services tout en permettant la communication nécessaire et la persistance des données critiques.

#### Configuration Réseau Avancée

```yaml
# docker-compose.networks.yml
# Configuration réseau avancée pour Brawl Anything

version: '3.8'

networks:
  # Réseau frontend (DMZ)
  frontend_network:
    driver: bridge
    ipam:
      config:
        - subnet: 172.18.0.0/16
          gateway: 172.18.0.1
    driver_opts:
      com.docker.network.bridge.name: frontend-br0
      com.docker.network.bridge.enable_icc: "true"
      com.docker.network.bridge.enable_ip_masquerade: "true"
      com.docker.network.driver.mtu: 1500
    labels:
      - "com.brawlanything.network.type=frontend"
      - "com.brawlanything.network.security=dmz"

  # Réseau backend (services internes)
  backend_network:
    driver: bridge
    ipam:
      config:
        - subnet: 172.19.0.0/16
          gateway: 172.19.0.1
    driver_opts:
      com.docker.network.bridge.name: backend-br0
      com.docker.network.bridge.enable_icc: "true"
      com.docker.network.bridge.enable_ip_masquerade: "false"
    labels:
      - "com.brawlanything.network.type=backend"
      - "com.brawlanything.network.security=internal"

  # Réseau base de données (haute sécurité)
  database_network:
    driver: bridge
    ipam:
      config:
        - subnet: 172.20.0.0/16
          gateway: 172.20.0.1
    driver_opts:
      com.docker.network.bridge.name: database-br0
      com.docker.network.bridge.enable_icc: "false"
      com.docker.network.bridge.enable_ip_masquerade: "false"
    labels:
      - "com.brawlanything.network.type=database"
      - "com.brawlanything.network.security=restricted"

  # Réseau monitoring (isolé)
  monitoring_network:
    driver: bridge
    ipam:
      config:
        - subnet: 172.21.0.0/16
          gateway: 172.21.0.1
    driver_opts:
      com.docker.network.bridge.name: monitoring-br0
    labels:
      - "com.brawlanything.network.type=monitoring"
      - "com.brawlanything.network.security=isolated"

  # Réseau externe pour services tiers
  external_network:
    driver: bridge
    ipam:
      config:
        - subnet: 172.22.0.0/16
          gateway: 172.22.0.1
    labels:
      - "com.brawlanything.network.type=external"
```

#### Gestion des Volumes Optimisée

```python
# scripts/volume_manager.py
"""
Gestionnaire de volumes Docker pour Brawl Anything
"""

import os
import subprocess
import json
from typing import Dict, List, Optional
from datetime import datetime
import logging

class VolumeManager:
    """Gestionnaire de volumes Docker"""
    
    def __init__(self):
        self.logger = logging.getLogger(__name__)
        self.volume_configs = {
            "postgres_data": {
                "type": "database",
                "backup_priority": "high",
                "encryption": True,
                "compression": True
            },
            "redis_data": {
                "type": "cache",
                "backup_priority": "medium",
                "encryption": False,
                "compression": True
            },
            "static_files": {
                "type": "assets",
                "backup_priority": "low",
                "encryption": False,
                "compression": False
            },
            "ai_models": {
                "type": "models",
                "backup_priority": "medium",
                "encryption": False,
                "compression": True
            },
            "uploads": {
                "type": "user_data",
                "backup_priority": "high",
                "encryption": True,
                "compression": True
            }
        }
    
    def create_volume(self, name: str, driver: str = "local", 
                     driver_opts: Dict[str, str] = None) -> bool:
        """Créer un volume Docker"""
        try:
            cmd = ["docker", "volume", "create"]
            
            if driver != "local":
                cmd.extend(["--driver", driver])
            
            if driver_opts:
                for key, value in driver_opts.items():
                    cmd.extend(["--opt", f"{key}={value}"])
            
            cmd.append(name)
            
            result = subprocess.run(cmd, capture_output=True, text=True)
            
            if result.returncode == 0:
                self.logger.info(f"✅ Volume {name} created successfully")
                return True
            else:
                self.logger.error(f"❌ Failed to create volume {name}: {result.stderr}")
                return False
                
        except Exception as e:
            self.logger.error(f"❌ Error creating volume {name}: {e}")
            return False
    
    def backup_volume(self, volume_name: str, backup_path: str) -> bool:
        """Sauvegarder un volume"""
        try:
            timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
            backup_file = f"{backup_path}/{volume_name}_{timestamp}.tar.gz"
            
            # Créer le répertoire de sauvegarde
            os.makedirs(backup_path, exist_ok=True)
            
            # Configuration de sauvegarde
            config = self.volume_configs.get(volume_name, {})
            
            # Commande de base
            cmd = [
                "docker", "run", "--rm",
                "-v", f"{volume_name}:/data:ro",
                "-v", f"{os.path.abspath(backup_path)}:/backup",
                "alpine"
            ]
            
            # Construction de la commande tar
            tar_cmd = ["tar", "czf", f"/backup/{volume_name}_{timestamp}.tar.gz", "-C", "/data", "."]
            
            # Ajout de la compression si configurée
            if config.get("compression", False):
                tar_cmd[1] = "czf"  # Compression gzip
            
            cmd.extend(tar_cmd)
            
            result = subprocess.run(cmd, capture_output=True, text=True)
            
            if result.returncode == 0:
                # Chiffrement si requis
                if config.get("encryption", False):
                    self._encrypt_backup(backup_file)
                
                self.logger.info(f"✅ Volume {volume_name} backed up to {backup_file}")
                return True
            else:
                self.logger.error(f"❌ Failed to backup volume {volume_name}: {result.stderr}")
                return False
                
        except Exception as e:
            self.logger.error(f"❌ Error backing up volume {volume_name}: {e}")
            return False
    
    def restore_volume(self, volume_name: str, backup_file: str) -> bool:
        """Restaurer un volume depuis une sauvegarde"""
        try:
            if not os.path.exists(backup_file):
                self.logger.error(f"❌ Backup file {backup_file} not found")
                return False
            
            # Déchiffrement si nécessaire
            config = self.volume_configs.get(volume_name, {})
            if config.get("encryption", False):
                backup_file = self._decrypt_backup(backup_file)
            
            cmd = [
                "docker", "run", "--rm",
                "-v", f"{volume_name}:/data",
                "-v", f"{os.path.abspath(os.path.dirname(backup_file))}:/backup",
                "alpine",
                "sh", "-c", f"cd /data && tar xzf /backup/{os.path.basename(backup_file)}"
            ]
            
            result = subprocess.run(cmd, capture_output=True, text=True)
            
            if result.returncode == 0:
                self.logger.info(f"✅ Volume {volume_name} restored from {backup_file}")
                return True
            else:
                self.logger.error(f"❌ Failed to restore volume {volume_name}: {result.stderr}")
                return False
                
        except Exception as e:
            self.logger.error(f"❌ Error restoring volume {volume_name}: {e}")
            return False
    
    def _encrypt_backup(self, backup_file: str) -> str:
        """Chiffrer une sauvegarde"""
        try:
            encrypted_file = f"{backup_file}.enc"
            
            # Utilisation de GPG pour le chiffrement
            cmd = [
                "gpg", "--symmetric", "--cipher-algo", "AES256",
                "--compress-algo", "2", "--s2k-mode", "3",
                "--s2k-digest-algo", "SHA512", "--s2k-count", "65011712",
                "--force-mdc", "--quiet", "--no-greeting",
                "--output", encrypted_file, backup_file
            ]
            
            result = subprocess.run(cmd, capture_output=True, text=True)
            
            if result.returncode == 0:
                # Supprimer le fichier non chiffré
                os.remove(backup_file)
                self.logger.info(f"✅ Backup encrypted: {encrypted_file}")
                return encrypted_file
            else:
                self.logger.error(f"❌ Failed to encrypt backup: {result.stderr}")
                return backup_file
                
        except Exception as e:
            self.logger.error(f"❌ Error encrypting backup: {e}")
            return backup_file
    
    def _decrypt_backup(self, encrypted_file: str) -> str:
        """Déchiffrer une sauvegarde"""
        try:
            decrypted_file = encrypted_file.replace(".enc", "")
            
            cmd = [
                "gpg", "--decrypt", "--quiet", "--no-greeting",
                "--output", decrypted_file, encrypted_file
            ]
            
            result = subprocess.run(cmd, capture_output=True, text=True)
            
            if result.returncode == 0:
                self.logger.info(f"✅ Backup decrypted: {decrypted_file}")
                return decrypted_file
            else:
                self.logger.error(f"❌ Failed to decrypt backup: {result.stderr}")
                return encrypted_file
                
        except Exception as e:
            self.logger.error(f"❌ Error decrypting backup: {e}")
            return encrypted_file
    
    def cleanup_old_backups(self, backup_path: str, retention_days: int = 30):
        """Nettoyer les anciennes sauvegardes"""
        try:
            import time
            
            current_time = time.time()
            retention_seconds = retention_days * 24 * 3600
            
            for filename in os.listdir(backup_path):
                file_path = os.path.join(backup_path, filename)
                
                if os.path.isfile(file_path):
                    file_age = current_time - os.path.getmtime(file_path)
                    
                    if file_age > retention_seconds:
                        os.remove(file_path)
                        self.logger.info(f"🗑️ Removed old backup: {filename}")
            
            self.logger.info(f"✅ Cleanup completed for backups older than {retention_days} days")
            
        except Exception as e:
            self.logger.error(f"❌ Error during backup cleanup: {e}")
    
    def get_volume_info(self, volume_name: str) -> Dict:
        """Obtenir les informations d'un volume"""
        try:
            cmd = ["docker", "volume", "inspect", volume_name]
            result = subprocess.run(cmd, capture_output=True, text=True)
            
            if result.returncode == 0:
                return json.loads(result.stdout)[0]
            else:
                return {}
                
        except Exception as e:
            self.logger.error(f"❌ Error getting volume info: {e}")
            return {}
    
    def monitor_volume_usage(self) -> Dict[str, Dict]:
        """Surveiller l'utilisation des volumes"""
        usage_info = {}
        
        for volume_name in self.volume_configs.keys():
            try:
                cmd = [
                    "docker", "run", "--rm",
                    "-v", f"{volume_name}:/data:ro",
                    "alpine",
                    "df", "-h", "/data"
                ]
                
                result = subprocess.run(cmd, capture_output=True, text=True)
                
                if result.returncode == 0:
                    lines = result.stdout.strip().split('\n')
                    if len(lines) >= 2:
                        fields = lines[1].split()
                        usage_info[volume_name] = {
                            "size": fields[1],
                            "used": fields[2],
                            "available": fields[3],
                            "use_percent": fields[4]
                        }
                
            except Exception as e:
                self.logger.error(f"❌ Error monitoring volume {volume_name}: {e}")
        
        return usage_info

# Script de gestion des volumes
def main():
    """Fonction principale de gestion des volumes"""
    import argparse
    
    parser = argparse.ArgumentParser(description="Gestionnaire de volumes Brawl Anything")
    parser.add_argument("action", choices=["backup", "restore", "cleanup", "monitor"])
    parser.add_argument("--volume", help="Nom du volume")
    parser.add_argument("--backup-path", default="./backups", help="Chemin des sauvegardes")
    parser.add_argument("--backup-file", help="Fichier de sauvegarde pour la restauration")
    parser.add_argument("--retention-days", type=int, default=30, help="Jours de rétention")
    
    args = parser.parse_args()
    
    # Configuration du logging
    logging.basicConfig(level=logging.INFO, format='%(asctime)s - %(levelname)s - %(message)s')
    
    manager = VolumeManager()
    
    if args.action == "backup":
        if not args.volume:
            # Sauvegarder tous les volumes
            for volume_name in manager.volume_configs.keys():
                manager.backup_volume(volume_name, args.backup_path)
        else:
            manager.backup_volume(args.volume, args.backup_path)
    
    elif args.action == "restore":
        if not args.volume or not args.backup_file:
            print("❌ Volume name and backup file required for restore")
            return
        manager.restore_volume(args.volume, args.backup_file)
    
    elif args.action == "cleanup":
        manager.cleanup_old_backups(args.backup_path, args.retention_days)
    
    elif args.action == "monitor":
        usage_info = manager.monitor_volume_usage()
        print("📊 Volume Usage Information:")
        for volume, info in usage_info.items():
            print(f"  {volume}: {info['used']}/{info['size']} ({info['use_percent']})")

if __name__ == "__main__":
    main()
```

### 3.5 Optimisation et Sécurité

L'optimisation et la sécurité des conteneurs Docker pour Brawl Anything nécessitent une approche multicouche qui couvre les images, les conteneurs, les réseaux, et l'orchestration.

#### Optimisations de Performance

```python
# scripts/docker_optimizer.py
"""
Optimiseur Docker pour Brawl Anything
"""

import subprocess
import json
import os
from typing import Dict, List, Any
import logging

class DockerOptimizer:
    """Optimiseur de performance Docker"""
    
    def __init__(self):
        self.logger = logging.getLogger(__name__)
        
    def optimize_images(self) -> bool:
        """Optimiser les images Docker"""
        try:
            # Nettoyer les images inutilisées
            self._cleanup_unused_images()
            
            # Optimiser les layers
            self._optimize_image_layers()
            
            # Compresser les images
            self._compress_images()
            
            return True
            
        except Exception as e:
            self.logger.error(f"❌ Error optimizing images: {e}")
            return False
    
    def _cleanup_unused_images(self):
        """Nettoyer les images inutilisées"""
        commands = [
            ["docker", "image", "prune", "-f"],
            ["docker", "system", "prune", "-f", "--volumes"]
        ]
        
        for cmd in commands:
            subprocess.run(cmd, capture_output=True)
        
        self.logger.info("✅ Cleaned up unused images")
    
    def _optimize_image_layers(self):
        """Optimiser les layers d'images"""
        # Analyser les images pour détecter les optimisations possibles
        images = self._get_brawl_anything_images()
        
        for image in images:
            self._analyze_image_layers(image)
    
    def _get_brawl_anything_images(self) -> List[str]:
        """Obtenir les images Brawl Anything"""
        cmd = ["docker", "images", "--format", "{{.Repository}}:{{.Tag}}", "--filter", "reference=brawl-anything/*"]
        result = subprocess.run(cmd, capture_output=True, text=True)
        
        if result.returncode == 0:
            return result.stdout.strip().split('\n')
        return []
    
    def _analyze_image_layers(self, image: str):
        """Analyser les layers d'une image"""
        cmd = ["docker", "history", "--no-trunc", image]
        result = subprocess.run(cmd, capture_output=True, text=True)
        
        if result.returncode == 0:
            lines = result.stdout.strip().split('\n')[1:]  # Skip header
            large_layers = []
            
            for line in lines:
                parts = line.split()
                if len(parts) >= 2:
                    size_str = parts[1]
                    if 'MB' in size_str or 'GB' in size_str:
                        try:
                            size_num = float(size_str.replace('MB', '').replace('GB', ''))
                            if 'GB' in size_str or size_num > 100:  # > 100MB
                                large_layers.append((size_str, line))
                        except ValueError:
                            pass
            
            if large_layers:
                self.logger.warning(f"⚠️ Large layers found in {image}:")
                for size, layer in large_layers:
                    self.logger.warning(f"  {size}: {layer[:100]}...")
    
    def _compress_images(self):
        """Compresser les images"""
        # Utiliser docker-squash pour réduire les layers
        images = self._get_brawl_anything_images()
        
        for image in images:
            try:
                cmd = ["docker-squash", "-t", f"{image}-optimized", image]
                result = subprocess.run(cmd, capture_output=True, text=True)
                
                if result.returncode == 0:
                    self.logger.info(f"✅ Compressed image: {image}")
                
            except FileNotFoundError:
                self.logger.warning("⚠️ docker-squash not found. Install with: pip install docker-squash")
                break
    
    def optimize_containers(self) -> bool:
        """Optimiser les conteneurs en cours d'exécution"""
        try:
            containers = self._get_running_containers()
            
            for container in containers:
                self._optimize_container_resources(container)
                self._optimize_container_networking(container)
            
            return True
            
        except Exception as e:
            self.logger.error(f"❌ Error optimizing containers: {e}")
            return False
    
    def _get_running_containers(self) -> List[Dict]:
        """Obtenir les conteneurs en cours d'exécution"""
        cmd = ["docker", "ps", "--format", "{{json .}}"]
        result = subprocess.run(cmd, capture_output=True, text=True)
        
        containers = []
        if result.returncode == 0:
            for line in result.stdout.strip().split('\n'):
                if line:
                    containers.append(json.loads(line))
        
        return containers
    
    def _optimize_container_resources(self, container: Dict):
        """Optimiser les ressources d'un conteneur"""
        container_id = container['ID']
        
        # Obtenir les statistiques actuelles
        cmd = ["docker", "stats", "--no-stream", "--format", "{{json .}}", container_id]
        result = subprocess.run(cmd, capture_output=True, text=True)
        
        if result.returncode == 0:
            stats = json.loads(result.stdout.strip())
            
            # Analyser l'utilisation des ressources
            cpu_percent = float(stats['CPUPerc'].rstrip('%'))
            mem_usage = stats['MemUsage']
            
            if cpu_percent > 80:
                self.logger.warning(f"⚠️ High CPU usage in {container['Names']}: {cpu_percent}%")
            
            if 'GiB' in mem_usage and float(mem_usage.split('/')[0].replace('GiB', '')) > 2:
                self.logger.warning(f"⚠️ High memory usage in {container['Names']}: {mem_usage}")
    
    def _optimize_container_networking(self, container: Dict):
        """Optimiser le réseau d'un conteneur"""
        container_id = container['ID']
        
        # Vérifier la configuration réseau
        cmd = ["docker", "inspect", container_id]
        result = subprocess.run(cmd, capture_output=True, text=True)
        
        if result.returncode == 0:
            inspect_data = json.loads(result.stdout)[0]
            network_settings = inspect_data.get('NetworkSettings', {})
            
            # Vérifier les réseaux attachés
            networks = network_settings.get('Networks', {})
            if len(networks) > 2:
                self.logger.warning(f"⚠️ Container {container['Names']} attached to many networks: {list(networks.keys())}")

class DockerSecurityManager:
    """Gestionnaire de sécurité Docker"""
    
    def __init__(self):
        self.logger = logging.getLogger(__name__)
    
    def security_audit(self) -> Dict[str, List[str]]:
        """Audit de sécurité complet"""
        issues = {
            "critical": [],
            "high": [],
            "medium": [],
            "low": []
        }
        
        # Vérifier les images
        self._audit_images(issues)
        
        # Vérifier les conteneurs
        self._audit_containers(issues)
        
        # Vérifier les réseaux
        self._audit_networks(issues)
        
        # Vérifier les volumes
        self._audit_volumes(issues)
        
        return issues
    
    def _audit_images(self, issues: Dict[str, List[str]]):
        """Auditer les images"""
        # Vérifier les images avec des vulnérabilités
        cmd = ["docker", "images", "--format", "{{.Repository}}:{{.Tag}}"]
        result = subprocess.run(cmd, capture_output=True, text=True)
        
        if result.returncode == 0:
            images = result.stdout.strip().split('\n')
            
            for image in images:
                if image and not image.startswith('<none>'):
                    # Vérifier si l'image utilise latest tag
                    if image.endswith(':latest'):
                        issues["medium"].append(f"Image uses 'latest' tag: {image}")
                    
                    # Vérifier la taille de l'image
                    size_cmd = ["docker", "images", "--format", "{{.Size}}", image]
                    size_result = subprocess.run(size_cmd, capture_output=True, text=True)
                    
                    if size_result.returncode == 0:
                        size_str = size_result.stdout.strip()
                        if 'GB' in size_str:
                            try:
                                size_gb = float(size_str.replace('GB', ''))
                                if size_gb > 2:
                                    issues["low"].append(f"Large image size: {image} ({size_str})")
                            except ValueError:
                                pass
    
    def _audit_containers(self, issues: Dict[str, List[str]]):
        """Auditer les conteneurs"""
        cmd = ["docker", "ps", "-a", "--format", "{{json .}}"]
        result = subprocess.run(cmd, capture_output=True, text=True)
        
        if result.returncode == 0:
            for line in result.stdout.strip().split('\n'):
                if line:
                    container = json.loads(line)
                    container_id = container['ID']
                    
                    # Inspecter le conteneur
                    inspect_cmd = ["docker", "inspect", container_id]
                    inspect_result = subprocess.run(inspect_cmd, capture_output=True, text=True)
                    
                    if inspect_result.returncode == 0:
                        inspect_data = json.loads(inspect_result.stdout)[0]
                        
                        # Vérifier si le conteneur s'exécute en tant que root
                        config = inspect_data.get('Config', {})
                        user = config.get('User', '')
                        
                        if not user or user == 'root' or user == '0':
                            issues["high"].append(f"Container running as root: {container['Names']}")
                        
                        # Vérifier les capabilities
                        host_config = inspect_data.get('HostConfig', {})
                        cap_add = host_config.get('CapAdd', [])
                        
                        if cap_add:
                            issues["medium"].append(f"Container has additional capabilities: {container['Names']} - {cap_add}")
                        
                        # Vérifier les montages
                        mounts = inspect_data.get('Mounts', [])
                        for mount in mounts:
                            if mount.get('RW', False) and mount.get('Source', '').startswith('/'):
                                if mount['Source'] in ['/var/run/docker.sock', '/proc', '/sys']:
                                    issues["critical"].append(f"Dangerous mount in {container['Names']}: {mount['Source']}")
    
    def _audit_networks(self, issues: Dict[str, List[str]]):
        """Auditer les réseaux"""
        cmd = ["docker", "network", "ls", "--format", "{{json .}}"]
        result = subprocess.run(cmd, capture_output=True, text=True)
        
        if result.returncode == 0:
            for line in result.stdout.strip().split('\n'):
                if line:
                    network = json.loads(line)
                    
                    # Vérifier les réseaux bridge par défaut
                    if network['Name'] == 'bridge' and network['Driver'] == 'bridge':
                        # Vérifier si des conteneurs utilisent le réseau par défaut
                        inspect_cmd = ["docker", "network", "inspect", "bridge"]
                        inspect_result = subprocess.run(inspect_cmd, capture_output=True, text=True)
                        
                        if inspect_result.returncode == 0:
                            network_data = json.loads(inspect_result.stdout)[0]
                            containers = network_data.get('Containers', {})
                            
                            if containers:
                                issues["medium"].append("Containers using default bridge network")
    
    def _audit_volumes(self, issues: Dict[str, List[str]]):
        """Auditer les volumes"""
        cmd = ["docker", "volume", "ls", "--format", "{{json .}}"]
        result = subprocess.run(cmd, capture_output=True, text=True)
        
        if result.returncode == 0:
            for line in result.stdout.strip().split('\n'):
                if line:
                    volume = json.loads(line)
                    
                    # Vérifier les volumes orphelins
                    inspect_cmd = ["docker", "volume", "inspect", volume['Name']]
                    inspect_result = subprocess.run(inspect_cmd, capture_output=True, text=True)
                    
                    if inspect_result.returncode == 0:
                        volume_data = json.loads(inspect_result.stdout)[0]
                        
                        # Vérifier si le volume est utilisé
                        usage_cmd = ["docker", "ps", "-a", "--filter", f"volume={volume['Name']}", "--format", "{{.Names}}"]
                        usage_result = subprocess.run(usage_cmd, capture_output=True, text=True)
                        
                        if usage_result.returncode == 0 and not usage_result.stdout.strip():
                            issues["low"].append(f"Orphaned volume: {volume['Name']}")
    
    def apply_security_hardening(self) -> bool:
        """Appliquer le durcissement de sécurité"""
        try:
            # Configurer les paramètres de sécurité Docker daemon
            self._configure_docker_daemon_security()
            
            # Appliquer les politiques de sécurité
            self._apply_security_policies()
            
            return True
            
        except Exception as e:
            self.logger.error(f"❌ Error applying security hardening: {e}")
            return False
    
    def _configure_docker_daemon_security(self):
        """Configurer la sécurité du daemon Docker"""
        daemon_config = {
            "icc": False,
            "userland-proxy": False,
            "no-new-privileges": True,
            "seccomp-profile": "/etc/docker/seccomp.json",
            "apparmor-profile": "docker-default"
        }
        
        config_path = "/etc/docker/daemon.json"
        
        try:
            # Lire la configuration existante
            existing_config = {}
            if os.path.exists(config_path):
                with open(config_path, 'r') as f:
                    existing_config = json.load(f)
            
            # Fusionner les configurations
            existing_config.update(daemon_config)
            
            # Écrire la nouvelle configuration
            with open(config_path, 'w') as f:
                json.dump(existing_config, f, indent=2)
            
            self.logger.info("✅ Docker daemon security configuration updated")
            
        except Exception as e:
            self.logger.error(f"❌ Error configuring Docker daemon: {e}")
    
    def _apply_security_policies(self):
        """Appliquer les politiques de sécurité"""
        # Créer un profil AppArmor personnalisé pour Brawl Anything
        apparmor_profile = """
#include <tunables/global>

profile brawl-anything-container flags=(attach_disconnected,mediate_deleted) {
  #include <abstractions/base>
  
  # Deny dangerous capabilities
  deny capability sys_admin,
  deny capability sys_module,
  deny capability sys_rawio,
  
  # Allow necessary file access
  /app/** r,
  /tmp/** rw,
  /var/log/** w,
  
  # Deny sensitive system access
  deny /proc/sys/** w,
  deny /sys/** w,
  deny /dev/mem r,
  deny /dev/kmem r,
}
"""
        
        try:
            with open("/etc/apparmor.d/brawl-anything-container", "w") as f:
                f.write(apparmor_profile)
            
            # Charger le profil
            subprocess.run(["apparmor_parser", "-r", "/etc/apparmor.d/brawl-anything-container"], 
                         capture_output=True)
            
            self.logger.info("✅ AppArmor profile applied")
            
        except Exception as e:
            self.logger.error(f"❌ Error applying AppArmor profile: {e}")

### 3.6 Production et Orchestration

Le déploiement en production de Brawl Anything nécessite une orchestration sophistiquée qui gère la scalabilité, la haute disponibilité, et les déploiements zero-downtime.

#### Configuration Kubernetes pour Production

```yaml
# k8s/namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: brawl-anything
  labels:
    name: brawl-anything
    environment: production

---
# k8s/configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: brawl-anything-config
  namespace: brawl-anything
data:
  DATABASE_HOST: "postgres-service"
  DATABASE_PORT: "5432"
  DATABASE_NAME: "brawl_anything"
  REDIS_HOST: "redis-service"
  REDIS_PORT: "6379"
  ENVIRONMENT: "production"
  LOG_LEVEL: "INFO"

---
# k8s/secrets.yaml
apiVersion: v1
kind: Secret
metadata:
  name: brawl-anything-secrets
  namespace: brawl-anything
type: Opaque
data:
  DATABASE_PASSWORD: <base64-encoded-password>
  REDIS_PASSWORD: <base64-encoded-password>
  SECRET_KEY: <base64-encoded-secret>
  OPENAI_API_KEY: <base64-encoded-api-key>

---
# k8s/api-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: brawl-anything-api
  namespace: brawl-anything
  labels:
    app: brawl-anything-api
    version: v1
spec:
  replicas: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 2
      maxUnavailable: 1
  selector:
    matchLabels:
      app: brawl-anything-api
  template:
    metadata:
      labels:
        app: brawl-anything-api
        version: v1
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        fsGroup: 1000
      containers:
      - name: api
        image: brawl-anything/api:v1.0.0
        imagePullPolicy: Always
        ports:
        - containerPort: 8000
          name: http
        env:
        - name: DATABASE_URL
          value: "postgresql://$(DATABASE_USER):$(DATABASE_PASSWORD)@$(DATABASE_HOST):$(DATABASE_PORT)/$(DATABASE_NAME)"
        envFrom:
        - configMapRef:
            name: brawl-anything-config
        - secretRef:
            name: brawl-anything-secrets
        resources:
          requests:
            memory: "1Gi"
            cpu: "500m"
          limits:
            memory: "2Gi"
            cpu: "1000m"
        livenessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 60
          periodSeconds: 30
          timeoutSeconds: 10
          failureThreshold: 3
        readinessProbe:
          httpGet:
            path: /ready
            port: 8000
          initialDelaySeconds: 30
          periodSeconds: 10
          timeoutSeconds: 5
          failureThreshold: 3
        securityContext:
          allowPrivilegeEscalation: false
          readOnlyRootFilesystem: true
          capabilities:
            drop:
            - ALL
        volumeMounts:
        - name: tmp
          mountPath: /tmp
        - name: logs
          mountPath: /app/logs
      volumes:
      - name: tmp
        emptyDir: {}
      - name: logs
        emptyDir: {}

---
# k8s/api-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: brawl-anything-api-service
  namespace: brawl-anything
  labels:
    app: brawl-anything-api
spec:
  selector:
    app: brawl-anything-api
  ports:
  - port: 8000
    targetPort: 8000
    protocol: TCP
    name: http
  type: ClusterIP

---
# k8s/api-hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: brawl-anything-api-hpa
  namespace: brawl-anything
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: brawl-anything-api
  minReplicas: 3
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 60
      policies:
      - type: Percent
        value: 100
        periodSeconds: 15
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
      - type: Percent
        value: 10
        periodSeconds: 60

---
# k8s/ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: brawl-anything-ingress
  namespace: brawl-anything
  annotations:
    kubernetes.io/ingress.class: nginx
    cert-manager.io/cluster-issuer: letsencrypt-prod
    nginx.ingress.kubernetes.io/rate-limit: "100"
    nginx.ingress.kubernetes.io/rate-limit-window: "1m"
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/force-ssl-redirect: "true"
spec:
  tls:
  - hosts:
    - api.brawlanything.com
    secretName: brawl-anything-tls
  rules:
  - host: api.brawlanything.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: brawl-anything-api-service
            port:
              number: 8000
```

#### Scripts de Déploiement Automatisé

```bash
#!/bin/bash
# scripts/deploy-production.sh
# Script de déploiement production pour Brawl Anything

set -e

# Configuration
NAMESPACE="brawl-anything"
IMAGE_TAG="${1:-latest}"
ENVIRONMENT="production"
BACKUP_ENABLED="${BACKUP_ENABLED:-true}"
MONITORING_ENABLED="${MONITORING_ENABLED:-true}"

echo "🚀 Deploying Brawl Anything to production"
echo "📦 Image tag: $IMAGE_TAG"
echo "🌍 Environment: $ENVIRONMENT"

# Vérifications préalables
echo "🔍 Running pre-deployment checks..."

# Vérifier que kubectl est configuré
if ! kubectl cluster-info > /dev/null 2>&1; then
    echo "❌ kubectl is not configured or cluster is not accessible"
    exit 1
fi

# Vérifier que le namespace existe
if ! kubectl get namespace $NAMESPACE > /dev/null 2>&1; then
    echo "📁 Creating namespace $NAMESPACE"
    kubectl create namespace $NAMESPACE
fi

# Vérifier les images
echo "🔍 Checking image availability..."
if ! docker pull "brawl-anything/api:$IMAGE_TAG" > /dev/null 2>&1; then
    echo "❌ Image brawl-anything/api:$IMAGE_TAG not found"
    exit 1
fi

# Backup avant déploiement
if [ "$BACKUP_ENABLED" = "true" ]; then
    echo "💾 Creating backup before deployment..."
    ./scripts/backup-production.sh
fi

# Déploiement des secrets et configmaps
echo "🔐 Deploying secrets and configmaps..."
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/secrets.yaml

# Déploiement de la base de données (si première installation)
if ! kubectl get deployment postgres -n $NAMESPACE > /dev/null 2>&1; then
    echo "🗄️ Deploying database..."
    kubectl apply -f k8s/postgres-deployment.yaml
    
    # Attendre que la base de données soit prête
    kubectl wait --for=condition=available --timeout=300s deployment/postgres -n $NAMESPACE
fi

# Déploiement de Redis (si première installation)
if ! kubectl get deployment redis -n $NAMESPACE > /dev/null 2>&1; then
    echo "🔄 Deploying Redis..."
    kubectl apply -f k8s/redis-deployment.yaml
    
    # Attendre que Redis soit prêt
    kubectl wait --for=condition=available --timeout=300s deployment/redis -n $NAMESPACE
fi

# Mise à jour de l'image dans les manifests
echo "📝 Updating image tag in manifests..."
sed -i "s|brawl-anything/api:.*|brawl-anything/api:$IMAGE_TAG|g" k8s/api-deployment.yaml

# Déploiement de l'API avec rolling update
echo "🔄 Deploying API with rolling update..."
kubectl apply -f k8s/api-deployment.yaml
kubectl apply -f k8s/api-service.yaml
kubectl apply -f k8s/api-hpa.yaml

# Attendre que le déploiement soit terminé
echo "⏳ Waiting for deployment to complete..."
kubectl rollout status deployment/brawl-anything-api -n $NAMESPACE --timeout=600s

# Vérifier la santé des pods
echo "🏥 Checking pod health..."
kubectl get pods -n $NAMESPACE -l app=brawl-anything-api

# Test de santé de l'API
echo "🧪 Running health checks..."
API_URL="https://api.brawlanything.com"

for i in {1..30}; do
    if curl -f "$API_URL/health" > /dev/null 2>&1; then
        echo "✅ API health check passed"
        break
    fi
    
    if [ $i -eq 30 ]; then
        echo "❌ API health check failed after 30 attempts"
        exit 1
    fi
    
    echo "⏳ Waiting for API to be ready... ($i/30)"
    sleep 10
done

# Déploiement de l'ingress
echo "🌐 Deploying ingress..."
kubectl apply -f k8s/ingress.yaml

# Déploiement du monitoring si activé
if [ "$MONITORING_ENABLED" = "true" ]; then
    echo "📊 Deploying monitoring stack..."
    kubectl apply -f k8s/monitoring/
fi

# Tests post-déploiement
echo "🧪 Running post-deployment tests..."
./scripts/test-production.sh

# Nettoyage des anciennes versions
echo "🧹 Cleaning up old resources..."
kubectl delete replicaset -n $NAMESPACE -l app=brawl-anything-api --field-selector='status.replicas=0'

echo "🎉 Deployment completed successfully!"
echo "🌐 API URL: $API_URL"
echo "📊 Monitoring: https://grafana.brawlanything.com"

# Envoyer une notification (Slack, Discord, etc.)
if [ -n "$WEBHOOK_URL" ]; then
    curl -X POST -H 'Content-type: application/json' \
        --data "{\"text\":\"🎮 Brawl Anything deployed successfully to production (version: $IMAGE_TAG)\"}" \
        "$WEBHOOK_URL"
fi
```

Cette documentation complète de Docker et Docker Compose pour Brawl Anything fournit tous les outils et processus nécessaires pour développer, tester, et déployer l'application gaming dans des environnements containerisés, de la configuration locale jusqu'à l'orchestration Kubernetes en production.

## Ressources et Références

### Documentation Officielle
1. [Docker Documentation](https://docs.docker.com/) - Documentation complète Docker
2. [Docker Compose Reference](https://docs.docker.com/compose/) - Guide Docker Compose
3. [Kubernetes Documentation](https://kubernetes.io/docs/) - Orchestration Kubernetes
4. [Docker Security](https://docs.docker.com/engine/security/) - Sécurité Docker

### Outils et Utilitaires
- **Build Tools** : Docker BuildKit, Multi-stage builds, Docker Squash
- **Orchestration** : Docker Compose, Docker Swarm, Kubernetes
- **Monitoring** : Prometheus, Grafana, cAdvisor, Docker Stats
- **Sécurité** : Docker Bench, Clair, Trivy, AppArmor

### Optimisations Gaming
- **Performance** : Resource limits, CPU affinity, Memory optimization
- **Networking** : Custom networks, Load balancing, Service mesh
- **Storage** : Volume optimization, Backup strategies, Data persistence
- **Scalabilité** : Horizontal scaling, Auto-scaling, Load distribution

### Bonnes Pratiques
- **Images** : Multi-stage builds, Layer optimization, Security scanning
- **Conteneurs** : Non-root users, Resource limits, Health checks
- **Déploiement** : Rolling updates, Blue-green deployment, Canary releases
- **Monitoring** : Logging, Metrics, Alerting, Observability

Cette documentation Docker complète pour Brawl Anything couvre tous les aspects nécessaires pour containeriser, orchestrer, et déployer une application gaming moderne avec les meilleures pratiques de l'industrie.

