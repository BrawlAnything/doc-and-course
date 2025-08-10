# Déploiement avec Nginx pour Brawl Anything

**Auteur:** Manus AI  
**Date:** 8 janvier 2025  
**Niveau:** Intermédiaire à Avancé  
**Durée estimée:** 45 minutes (version courte) / 8-9 heures (version complète)  
**Prérequis:** Linux, Nginx, Docker, SSL/TLS, concepts de reverse proxy

## Table des matières

1. [Introduction](#introduction)
2. [Version Courte - Déploiement Rapide](#version-courte---déploiement-rapide)
3. [Cours Complet](#cours-complet)
   - [3.1 Architecture de Déploiement](#31-architecture-de-déploiement)
   - [3.2 Configuration Nginx Avancée](#32-configuration-nginx-avancée)
   - [3.3 Load Balancing et Haute Disponibilité](#33-load-balancing-et-haute-disponibilité)
   - [3.4 SSL/TLS et Sécurité](#34-ssltls-et-sécurité)
   - [3.5 Monitoring et Logging](#35-monitoring-et-logging)
   - [3.6 Optimisation Performance](#36-optimisation-performance)
4. [Ressources et Références](#ressources-et-références)

## Introduction

Le déploiement de Brawl Anything en production nécessite une architecture robuste avec Nginx comme reverse proxy, load balancer, et serveur de fichiers statiques. Cette configuration garantit la performance, la sécurité, et la scalabilité pour supporter des milliers de joueurs simultanés avec des temps de réponse optimaux.

### Objectifs d'apprentissage

À la fin de ce chapitre, vous serez capable de :
- Concevoir une architecture de déploiement scalable avec Nginx
- Configurer un reverse proxy avec load balancing intelligent
- Implémenter SSL/TLS avec renouvellement automatique
- Optimiser les performances pour les applications gaming
- Mettre en place un monitoring complet avec alertes
- Gérer les déploiements zero-downtime avec blue-green deployment

### Contexte dans Brawl Anything

Brawl Anything nécessite une infrastructure capable de gérer :
- Des pics de trafic lors des événements gaming
- Des connexions WebSocket temps réel pour les combats
- La distribution de contenu statique (images, assets)
- La sécurité contre les attaques DDoS et bot
- La haute disponibilité avec failover automatique

## Version Courte - Déploiement Rapide

### Résumé Exécutif

Configuration Nginx pour Brawl Anything avec reverse proxy vers FastAPI, load balancing, SSL automatique via Let's Encrypt, cache statique optimisé, et monitoring intégré. Déploiement via Docker Compose avec configuration zero-downtime.

### Configuration Rapide

1. **Structure de déploiement**
   ```
   /opt/brawl-anything/
   ├── docker-compose.yml
   ├── nginx/
   │   ├── nginx.conf
   │   ├── sites-available/
   │   │   └── brawl-anything.conf
   │   └── ssl/
   ├── app/
   │   └── Dockerfile
   └── scripts/
       ├── deploy.sh
       └── backup.sh
   ```

2. **Docker Compose de base**
   ```yaml
   # docker-compose.yml
   version: '3.8'
   
   services:
     nginx:
       image: nginx:alpine
       ports:
         - "80:80"
         - "443:443"
       volumes:
         - ./nginx/nginx.conf:/etc/nginx/nginx.conf
         - ./nginx/sites-available:/etc/nginx/sites-available
         - ./nginx/ssl:/etc/nginx/ssl
         - static_files:/var/www/static
       depends_on:
         - app
       restart: unless-stopped
   
     app:
       build: ./app
       expose:
         - "8000"
       environment:
         - DATABASE_URL=postgresql://user:pass@db:5432/brawl_anything
         - REDIS_URL=redis://redis:6379/0
       depends_on:
         - db
         - redis
       restart: unless-stopped
       deploy:
         replicas: 3
   
     db:
       image: postgres:15
       environment:
         POSTGRES_DB: brawl_anything
         POSTGRES_USER: brawl_user
         POSTGRES_PASSWORD: secure_password
       volumes:
         - postgres_data:/var/lib/postgresql/data
       restart: unless-stopped
   
     redis:
       image: redis:7-alpine
       restart: unless-stopped
   
   volumes:
     postgres_data:
     static_files:
   ```

3. **Configuration Nginx de base**
   ```nginx
   # nginx/nginx.conf
   user nginx;
   worker_processes auto;
   error_log /var/log/nginx/error.log warn;
   pid /var/run/nginx.pid;
   
   events {
       worker_connections 1024;
       use epoll;
       multi_accept on;
   }
   
   http {
       include /etc/nginx/mime.types;
       default_type application/octet-stream;
       
       # Logging
       log_format main '$remote_addr - $remote_user [$time_local] "$request" '
                       '$status $body_bytes_sent "$http_referer" '
                       '"$http_user_agent" "$http_x_forwarded_for"';
       access_log /var/log/nginx/access.log main;
       
       # Performance
       sendfile on;
       tcp_nopush on;
       tcp_nodelay on;
       keepalive_timeout 65;
       types_hash_max_size 2048;
       
       # Gzip compression
       gzip on;
       gzip_vary on;
       gzip_min_length 1024;
       gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;
       
       # Rate limiting
       limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;
       limit_req_zone $binary_remote_addr zone=auth:10m rate=5r/s;
       
       # Upstream servers
       upstream brawl_anything_backend {
           least_conn;
           server app:8000 max_fails=3 fail_timeout=30s;
       }
       
       include /etc/nginx/sites-available/*.conf;
   }
   ```

4. **Configuration site Brawl Anything**
   ```nginx
   # nginx/sites-available/brawl-anything.conf
   server {
       listen 80;
       server_name api.brawlanything.com;
       return 301 https://$server_name$request_uri;
   }
   
   server {
       listen 443 ssl http2;
       server_name api.brawlanything.com;
       
       # SSL Configuration
       ssl_certificate /etc/nginx/ssl/fullchain.pem;
       ssl_certificate_key /etc/nginx/ssl/privkey.pem;
       ssl_protocols TLSv1.2 TLSv1.3;
       ssl_ciphers ECDHE-RSA-AES256-GCM-SHA512:DHE-RSA-AES256-GCM-SHA512;
       ssl_prefer_server_ciphers off;
       
       # Security headers
       add_header X-Frame-Options DENY;
       add_header X-Content-Type-Options nosniff;
       add_header X-XSS-Protection "1; mode=block";
       add_header Strict-Transport-Security "max-age=31536000; includeSubDomains";
       
       # API endpoints
       location /api/ {
           limit_req zone=api burst=20 nodelay;
           proxy_pass http://brawl_anything_backend;
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
           proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
           proxy_set_header X-Forwarded-Proto $scheme;
           
           # WebSocket support
           proxy_http_version 1.1;
           proxy_set_header Upgrade $http_upgrade;
           proxy_set_header Connection "upgrade";
       }
       
       # Authentication endpoints (stricter rate limiting)
       location /api/v1/auth/ {
           limit_req zone=auth burst=10 nodelay;
           proxy_pass http://brawl_anything_backend;
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
           proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
           proxy_set_header X-Forwarded-Proto $scheme;
       }
       
       # Static files
       location /static/ {
           alias /var/www/static/;
           expires 1y;
           add_header Cache-Control "public, immutable";
           gzip_static on;
       }
       
       # Health check
       location /health {
           access_log off;
           proxy_pass http://brawl_anything_backend;
       }
   }
   ```

5. **Script de déploiement simple**
   ```bash
   #!/bin/bash
   # scripts/deploy.sh
   
   set -e
   
   echo "🚀 Deploying Brawl Anything..."
   
   # Pull latest images
   docker-compose pull
   
   # Build application
   docker-compose build app
   
   # Deploy with zero downtime
   docker-compose up -d --scale app=3 --no-recreate nginx db redis
   docker-compose up -d --scale app=3
   
   # Wait for health check
   echo "⏳ Waiting for application to be ready..."
   for i in {1..30}; do
       if curl -f http://localhost/health > /dev/null 2>&1; then
           echo "✅ Application is ready!"
           break
       fi
       sleep 2
   done
   
   # Cleanup old containers
   docker system prune -f
   
   echo "🎉 Deployment completed!"
   ```

### Navigation vers Version Complète

Pour une implémentation complète :
- [Architecture de déploiement](#31-architecture-de-déploiement) pour la structure avancée
- [Configuration Nginx](#32-configuration-nginx-avancée) pour les optimisations
- [Load Balancing](#33-load-balancing-et-haute-disponibilité) pour la scalabilité
- [SSL/TLS](#34-ssltls-et-sécurité) pour la sécurité avancée
- [Monitoring](#35-monitoring-et-logging) pour l'observabilité
- [Optimisation](#36-optimisation-performance) pour les performances


## Cours Complet

### 3.1 Architecture de Déploiement

L'architecture de déploiement de Brawl Anything utilise une approche microservices avec Nginx comme point d'entrée unique, garantissant la scalabilité, la sécurité, et la performance pour une application gaming moderne.

#### Architecture Globale

```python
# deployment/architecture.py
from typing import Dict, List, Optional, Any
from dataclasses import dataclass
from enum import Enum
import yaml
import json

class ServiceType(Enum):
    """Types de services dans l'architecture"""
    WEB_SERVER = "web_server"
    API_SERVER = "api_server"
    DATABASE = "database"
    CACHE = "cache"
    MESSAGE_QUEUE = "message_queue"
    LOAD_BALANCER = "load_balancer"
    MONITORING = "monitoring"

class Environment(Enum):
    """Environnements de déploiement"""
    DEVELOPMENT = "development"
    STAGING = "staging"
    PRODUCTION = "production"

@dataclass
class ServiceConfig:
    """Configuration d'un service"""
    name: str
    service_type: ServiceType
    image: str
    replicas: int
    cpu_limit: str
    memory_limit: str
    ports: List[int]
    environment_vars: Dict[str, str]
    volumes: List[str]
    health_check: Dict[str, Any]

class DeploymentArchitecture:
    """Architecture de déploiement pour Brawl Anything"""
    
    def __init__(self, environment: Environment):
        self.environment = environment
        self.services = {}
        self.networks = {}
        self.volumes = {}
        self._initialize_architecture()
    
    def _initialize_architecture(self):
        """Initialiser l'architecture selon l'environnement"""
        if self.environment == Environment.PRODUCTION:
            self._setup_production_architecture()
        elif self.environment == Environment.STAGING:
            self._setup_staging_architecture()
        else:
            self._setup_development_architecture()
    
    def _setup_production_architecture(self):
        """Configuration production avec haute disponibilité"""
        # Nginx Load Balancer
        self.services["nginx"] = ServiceConfig(
            name="nginx",
            service_type=ServiceType.LOAD_BALANCER,
            image="nginx:alpine",
            replicas=2,
            cpu_limit="500m",
            memory_limit="512Mi",
            ports=[80, 443],
            environment_vars={},
            volumes=[
                "./nginx/nginx.conf:/etc/nginx/nginx.conf",
                "./nginx/sites-available:/etc/nginx/sites-available",
                "./nginx/ssl:/etc/nginx/ssl",
                "static_files:/var/www/static"
            ],
            health_check={
                "test": ["CMD", "nginx", "-t"],
                "interval": "30s",
                "timeout": "10s",
                "retries": 3
            }
        )
        
        # API Servers (multiple instances)
        self.services["api"] = ServiceConfig(
            name="brawl-anything-api",
            service_type=ServiceType.API_SERVER,
            image="ghcr.io/brawlanything/api:latest",
            replicas=5,
            cpu_limit="1000m",
            memory_limit="2Gi",
            ports=[8000],
            environment_vars={
                "DATABASE_URL": "postgresql://user:pass@db-primary:5432/brawl_anything",
                "REDIS_URL": "redis://redis-cluster:6379/0",
                "ENVIRONMENT": "production",
                "LOG_LEVEL": "INFO"
            },
            volumes=[
                "app_logs:/app/logs",
                "static_files:/app/static"
            ],
            health_check={
                "test": ["CMD", "curl", "-f", "http://localhost:8000/health"],
                "interval": "30s",
                "timeout": "10s",
                "retries": 3,
                "start_period": "60s"
            }
        )
        
        # Database Cluster (Primary + Replica)
        self.services["db-primary"] = ServiceConfig(
            name="postgres-primary",
            service_type=ServiceType.DATABASE,
            image="postgres:15",
            replicas=1,
            cpu_limit="2000m",
            memory_limit="4Gi",
            ports=[5432],
            environment_vars={
                "POSTGRES_DB": "brawl_anything",
                "POSTGRES_USER": "brawl_user",
                "POSTGRES_PASSWORD": "${DB_PASSWORD}",
                "POSTGRES_REPLICATION_USER": "replicator",
                "POSTGRES_REPLICATION_PASSWORD": "${REPLICATION_PASSWORD}"
            },
            volumes=[
                "postgres_primary_data:/var/lib/postgresql/data",
                "./postgres/postgresql.conf:/etc/postgresql/postgresql.conf",
                "./postgres/pg_hba.conf:/etc/postgresql/pg_hba.conf"
            ],
            health_check={
                "test": ["CMD-SHELL", "pg_isready -U brawl_user -d brawl_anything"],
                "interval": "30s",
                "timeout": "10s",
                "retries": 5
            }
        )
        
        self.services["db-replica"] = ServiceConfig(
            name="postgres-replica",
            service_type=ServiceType.DATABASE,
            image="postgres:15",
            replicas=2,
            cpu_limit="1000m",
            memory_limit="2Gi",
            ports=[5432],
            environment_vars={
                "PGUSER": "replicator",
                "POSTGRES_PASSWORD": "${REPLICATION_PASSWORD}",
                "POSTGRES_MASTER_SERVICE": "db-primary",
                "POSTGRES_REPLICA_MODE": "slave"
            },
            volumes=[
                "postgres_replica_data:/var/lib/postgresql/data"
            ],
            health_check={
                "test": ["CMD-SHELL", "pg_isready -U replicator"],
                "interval": "30s",
                "timeout": "10s",
                "retries": 5
            }
        )
        
        # Redis Cluster
        self.services["redis-cluster"] = ServiceConfig(
            name="redis-cluster",
            service_type=ServiceType.CACHE,
            image="redis:7-alpine",
            replicas=3,
            cpu_limit="500m",
            memory_limit="1Gi",
            ports=[6379],
            environment_vars={
                "REDIS_CLUSTER_ENABLED": "yes",
                "REDIS_CLUSTER_REQUIRE_FULL_COVERAGE": "no"
            },
            volumes=[
                "redis_data:/data",
                "./redis/redis.conf:/usr/local/etc/redis/redis.conf"
            ],
            health_check={
                "test": ["CMD", "redis-cli", "ping"],
                "interval": "30s",
                "timeout": "10s",
                "retries": 3
            }
        )
        
        # Monitoring Stack
        self.services["prometheus"] = ServiceConfig(
            name="prometheus",
            service_type=ServiceType.MONITORING,
            image="prom/prometheus:latest",
            replicas=1,
            cpu_limit="1000m",
            memory_limit="2Gi",
            ports=[9090],
            environment_vars={},
            volumes=[
                "./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml",
                "prometheus_data:/prometheus"
            ],
            health_check={
                "test": ["CMD", "wget", "--quiet", "--tries=1", "--spider", "http://localhost:9090/-/healthy"],
                "interval": "30s",
                "timeout": "10s",
                "retries": 3
            }
        )
        
        self.services["grafana"] = ServiceConfig(
            name="grafana",
            service_type=ServiceType.MONITORING,
            image="grafana/grafana:latest",
            replicas=1,
            cpu_limit="500m",
            memory_limit="1Gi",
            ports=[3000],
            environment_vars={
                "GF_SECURITY_ADMIN_PASSWORD": "${GRAFANA_PASSWORD}",
                "GF_INSTALL_PLUGINS": "grafana-piechart-panel"
            },
            volumes=[
                "grafana_data:/var/lib/grafana",
                "./monitoring/grafana/dashboards:/etc/grafana/provisioning/dashboards",
                "./monitoring/grafana/datasources:/etc/grafana/provisioning/datasources"
            ],
            health_check={
                "test": ["CMD-SHELL", "curl -f http://localhost:3000/api/health"],
                "interval": "30s",
                "timeout": "10s",
                "retries": 3
            }
        )
    
    def _setup_staging_architecture(self):
        """Configuration staging simplifiée"""
        # Configuration similaire à production mais avec moins de répliques
        self._setup_production_architecture()
        
        # Réduire les répliques pour staging
        self.services["api"].replicas = 2
        self.services["db-replica"].replicas = 1
        self.services["redis-cluster"].replicas = 1
        
        # Réduire les ressources
        for service in self.services.values():
            service.cpu_limit = str(int(service.cpu_limit.rstrip('m')) // 2) + 'm'
            service.memory_limit = str(int(service.memory_limit.rstrip('Gi')) // 2) + 'Gi'
    
    def _setup_development_architecture(self):
        """Configuration développement minimale"""
        # Configuration simple pour développement local
        self.services["nginx"] = ServiceConfig(
            name="nginx",
            service_type=ServiceType.LOAD_BALANCER,
            image="nginx:alpine",
            replicas=1,
            cpu_limit="100m",
            memory_limit="128Mi",
            ports=[80, 443],
            environment_vars={},
            volumes=[
                "./nginx/nginx.conf:/etc/nginx/nginx.conf",
                "./nginx/sites-available:/etc/nginx/sites-available"
            ],
            health_check={
                "test": ["CMD", "nginx", "-t"],
                "interval": "30s",
                "timeout": "10s",
                "retries": 3
            }
        )
        
        self.services["api"] = ServiceConfig(
            name="brawl-anything-api",
            service_type=ServiceType.API_SERVER,
            image="brawl-anything-api:dev",
            replicas=1,
            cpu_limit="500m",
            memory_limit="1Gi",
            ports=[8000],
            environment_vars={
                "DATABASE_URL": "postgresql://dev:dev@db:5432/brawl_anything_dev",
                "REDIS_URL": "redis://redis:6379/0",
                "ENVIRONMENT": "development",
                "LOG_LEVEL": "DEBUG"
            },
            volumes=[
                "./app:/app",
                "dev_logs:/app/logs"
            ],
            health_check={
                "test": ["CMD", "curl", "-f", "http://localhost:8000/health"],
                "interval": "30s",
                "timeout": "10s",
                "retries": 3
            }
        )
        
        self.services["db"] = ServiceConfig(
            name="postgres-dev",
            service_type=ServiceType.DATABASE,
            image="postgres:15",
            replicas=1,
            cpu_limit="200m",
            memory_limit="512Mi",
            ports=[5432],
            environment_vars={
                "POSTGRES_DB": "brawl_anything_dev",
                "POSTGRES_USER": "dev",
                "POSTGRES_PASSWORD": "dev"
            },
            volumes=[
                "postgres_dev_data:/var/lib/postgresql/data"
            ],
            health_check={
                "test": ["CMD-SHELL", "pg_isready -U dev -d brawl_anything_dev"],
                "interval": "30s",
                "timeout": "10s",
                "retries": 3
            }
        )
        
        self.services["redis"] = ServiceConfig(
            name="redis-dev",
            service_type=ServiceType.CACHE,
            image="redis:7-alpine",
            replicas=1,
            cpu_limit="100m",
            memory_limit="256Mi",
            ports=[6379],
            environment_vars={},
            volumes=[
                "redis_dev_data:/data"
            ],
            health_check={
                "test": ["CMD", "redis-cli", "ping"],
                "interval": "30s",
                "timeout": "10s",
                "retries": 3
            }
        )
    
    def generate_docker_compose(self) -> str:
        """Générer le fichier docker-compose.yml"""
        compose_config = {
            "version": "3.8",
            "services": {},
            "volumes": {},
            "networks": {
                "brawl_anything_network": {
                    "driver": "bridge"
                }
            }
        }
        
        # Générer les services
        for service_name, service_config in self.services.items():
            compose_service = {
                "image": service_config.image,
                "container_name": service_config.name,
                "restart": "unless-stopped",
                "networks": ["brawl_anything_network"]
            }
            
            if service_config.ports:
                if service_name == "nginx":
                    compose_service["ports"] = [f"{port}:{port}" for port in service_config.ports]
                else:
                    compose_service["expose"] = service_config.ports
            
            if service_config.environment_vars:
                compose_service["environment"] = service_config.environment_vars
            
            if service_config.volumes:
                compose_service["volumes"] = service_config.volumes
            
            if service_config.health_check:
                compose_service["healthcheck"] = service_config.health_check
            
            if service_config.replicas > 1:
                compose_service["deploy"] = {
                    "replicas": service_config.replicas,
                    "resources": {
                        "limits": {
                            "cpus": service_config.cpu_limit,
                            "memory": service_config.memory_limit
                        }
                    }
                }
            
            compose_config["services"][service_name] = compose_service
        
        # Générer les volumes
        volume_names = set()
        for service_config in self.services.values():
            for volume in service_config.volumes:
                if ":" in volume and not volume.startswith("./"):
                    volume_name = volume.split(":")[0]
                    volume_names.add(volume_name)
        
        for volume_name in volume_names:
            compose_config["volumes"][volume_name] = {}
        
        return yaml.dump(compose_config, default_flow_style=False, sort_keys=False)
    
    def generate_kubernetes_manifests(self) -> Dict[str, str]:
        """Générer les manifests Kubernetes"""
        manifests = {}
        
        for service_name, service_config in self.services.items():
            # Deployment
            deployment = {
                "apiVersion": "apps/v1",
                "kind": "Deployment",
                "metadata": {
                    "name": f"{service_name}-deployment",
                    "labels": {
                        "app": service_name,
                        "environment": self.environment.value
                    }
                },
                "spec": {
                    "replicas": service_config.replicas,
                    "selector": {
                        "matchLabels": {
                            "app": service_name
                        }
                    },
                    "template": {
                        "metadata": {
                            "labels": {
                                "app": service_name
                            }
                        },
                        "spec": {
                            "containers": [{
                                "name": service_name,
                                "image": service_config.image,
                                "ports": [{"containerPort": port} for port in service_config.ports],
                                "env": [
                                    {"name": key, "value": value}
                                    for key, value in service_config.environment_vars.items()
                                ],
                                "resources": {
                                    "limits": {
                                        "cpu": service_config.cpu_limit,
                                        "memory": service_config.memory_limit
                                    }
                                }
                            }]
                        }
                    }
                }
            }
            
            # Service
            k8s_service = {
                "apiVersion": "v1",
                "kind": "Service",
                "metadata": {
                    "name": f"{service_name}-service",
                    "labels": {
                        "app": service_name
                    }
                },
                "spec": {
                    "selector": {
                        "app": service_name
                    },
                    "ports": [
                        {
                            "port": port,
                            "targetPort": port,
                            "protocol": "TCP"
                        }
                        for port in service_config.ports
                    ]
                }
            }
            
            if service_name == "nginx":
                k8s_service["spec"]["type"] = "LoadBalancer"
            
            manifests[f"{service_name}-deployment.yaml"] = yaml.dump(deployment)
            manifests[f"{service_name}-service.yaml"] = yaml.dump(k8s_service)
        
        return manifests

# Configuration spécifique pour Brawl Anything
class BrawlAnythingDeployment:
    """Déploiement spécialisé pour Brawl Anything"""
    
    def __init__(self, environment: Environment):
        self.environment = environment
        self.architecture = DeploymentArchitecture(environment)
        
    def setup_gaming_optimizations(self):
        """Optimisations spécifiques au gaming"""
        # Configuration Nginx pour WebSocket et faible latence
        nginx_config = """
        # Optimisations gaming dans nginx.conf
        worker_processes auto;
        worker_rlimit_nofile 65535;
        
        events {
            worker_connections 4096;
            use epoll;
            multi_accept on;
        }
        
        http {
            # Optimisations pour gaming
            tcp_nopush on;
            tcp_nodelay on;
            keepalive_timeout 30;
            keepalive_requests 1000;
            
            # Buffer sizes pour WebSocket
            proxy_buffering off;
            proxy_buffer_size 4k;
            proxy_buffers 8 4k;
            proxy_busy_buffers_size 8k;
            
            # Timeouts optimisés
            proxy_connect_timeout 5s;
            proxy_send_timeout 60s;
            proxy_read_timeout 60s;
            
            # WebSocket keep-alive
            proxy_set_header Connection "upgrade";
            proxy_set_header Upgrade $http_upgrade;
            proxy_http_version 1.1;
        }
        """
        
        return nginx_config
    
    def setup_monitoring_for_gaming(self):
        """Configuration monitoring spécifique au gaming"""
        prometheus_config = """
        # prometheus.yml pour gaming metrics
        global:
          scrape_interval: 5s  # Fréquence élevée pour gaming
          evaluation_interval: 5s
        
        scrape_configs:
          - job_name: 'brawl-anything-api'
            static_configs:
              - targets: ['api:8000']
            metrics_path: '/metrics'
            scrape_interval: 5s
            
          - job_name: 'nginx'
            static_configs:
              - targets: ['nginx:9113']
            scrape_interval: 10s
            
          - job_name: 'postgres'
            static_configs:
              - targets: ['postgres-exporter:9187']
            scrape_interval: 15s
            
          - job_name: 'redis'
            static_configs:
              - targets: ['redis-exporter:9121']
            scrape_interval: 10s
        
        rule_files:
          - "gaming_alerts.yml"
        
        alerting:
          alertmanagers:
            - static_configs:
                - targets:
                  - alertmanager:9093
        """
        
        gaming_alerts = """
        # gaming_alerts.yml
        groups:
        - name: gaming_performance
          rules:
          - alert: HighLatency
            expr: histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m])) > 0.1
            for: 30s
            labels:
              severity: warning
            annotations:
              summary: "High API latency detected"
              description: "95th percentile latency is {{ $value }}s"
              
          - alert: LowFrameRate
            expr: rate(battle_frames_processed_total[1m]) < 30
            for: 1m
            labels:
              severity: critical
            annotations:
              summary: "Low battle frame rate"
              description: "Battle processing at {{ $value }} FPS"
              
          - alert: HighConcurrentBattles
            expr: active_battles_total > 1000
            for: 2m
            labels:
              severity: warning
            annotations:
              summary: "High number of concurrent battles"
              description: "{{ $value }} battles active"
        """
        
        return prometheus_config, gaming_alerts
```

### 3.2 Configuration Nginx Avancée

La configuration Nginx pour Brawl Anything optimise les performances gaming, la sécurité, et la gestion du trafic temps réel avec des fonctionnalités avancées.

#### Configuration Nginx Complète

```nginx
# nginx/nginx.conf - Configuration principale optimisée pour gaming
user nginx;
worker_processes auto;
worker_rlimit_nofile 65535;
error_log /var/log/nginx/error.log warn;
pid /var/run/nginx.pid;

# Optimisations système
worker_priority -5;
worker_cpu_affinity auto;

events {
    worker_connections 4096;
    use epoll;
    multi_accept on;
    accept_mutex off;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;
    
    # Logging format avancé pour gaming
    log_format gaming '$remote_addr - $remote_user [$time_local] "$request" '
                     '$status $body_bytes_sent "$http_referer" '
                     '"$http_user_agent" "$http_x_forwarded_for" '
                     'rt=$request_time uct="$upstream_connect_time" '
                     'uht="$upstream_header_time" urt="$upstream_response_time" '
                     'battle_id="$http_x_battle_id" user_id="$http_x_user_id"';
    
    access_log /var/log/nginx/access.log gaming buffer=32k flush=5s;
    
    # Performance optimizations
    sendfile on;
    sendfile_max_chunk 1m;
    tcp_nopush on;
    tcp_nodelay on;
    keepalive_timeout 30;
    keepalive_requests 1000;
    types_hash_max_size 2048;
    server_tokens off;
    
    # Buffer sizes optimisés pour gaming
    client_body_buffer_size 16k;
    client_header_buffer_size 1k;
    client_max_body_size 50m;
    large_client_header_buffers 4 16k;
    
    # Proxy buffers pour WebSocket
    proxy_buffering off;
    proxy_buffer_size 4k;
    proxy_buffers 8 4k;
    proxy_busy_buffers_size 8k;
    proxy_max_temp_file_size 0;
    
    # Timeouts optimisés pour gaming
    client_body_timeout 12;
    client_header_timeout 12;
    send_timeout 10;
    proxy_connect_timeout 5s;
    proxy_send_timeout 60s;
    proxy_read_timeout 60s;
    
    # Compression optimisée
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_comp_level 6;
    gzip_types
        text/plain
        text/css
        text/xml
        text/javascript
        application/json
        application/javascript
        application/xml+rss
        application/atom+xml
        image/svg+xml;
    
    # Brotli compression (si module disponible)
    brotli on;
    brotli_comp_level 6;
    brotli_types
        text/plain
        text/css
        application/json
        application/javascript
        text/xml
        application/xml
        application/xml+rss
        text/javascript;
    
    # Rate limiting zones pour gaming
    limit_req_zone $binary_remote_addr zone=api:10m rate=20r/s;
    limit_req_zone $binary_remote_addr zone=auth:10m rate=5r/s;
    limit_req_zone $binary_remote_addr zone=battle:10m rate=50r/s;
    limit_req_zone $binary_remote_addr zone=websocket:10m rate=100r/s;
    
    # Connection limiting
    limit_conn_zone $binary_remote_addr zone=perip:10m;
    limit_conn_zone $server_name zone=perserver:10m;
    
    # Geo-blocking pour certaines régions (optionnel)
    geo $blocked_country {
        default 0;
        # Ajouter des pays à bloquer si nécessaire
        # CN 1;  # Exemple: bloquer la Chine
    }
    
    # Map pour détection de bots
    map $http_user_agent $is_bot {
        default 0;
        ~*bot 1;
        ~*crawler 1;
        ~*spider 1;
        ~*scraper 1;
    }
    
    # Map pour WebSocket upgrade
    map $http_upgrade $connection_upgrade {
        default upgrade;
        '' close;
    }
    
    # Upstream configurations avec health checks
    upstream brawl_anything_api {
        least_conn;
        keepalive 32;
        keepalive_requests 1000;
        keepalive_timeout 60s;
        
        server api-1:8000 max_fails=3 fail_timeout=30s weight=1;
        server api-2:8000 max_fails=3 fail_timeout=30s weight=1;
        server api-3:8000 max_fails=3 fail_timeout=30s weight=1;
        server api-4:8000 max_fails=3 fail_timeout=30s weight=1 backup;
        server api-5:8000 max_fails=3 fail_timeout=30s weight=1 backup;
    }
    
    upstream brawl_anything_websocket {
        ip_hash;  # Sticky sessions pour WebSocket
        keepalive 16;
        
        server api-1:8000 max_fails=2 fail_timeout=10s;
        server api-2:8000 max_fails=2 fail_timeout=10s;
        server api-3:8000 max_fails=2 fail_timeout=10s;
    }
    
    # Cache zones
    proxy_cache_path /var/cache/nginx/api levels=1:2 keys_zone=api_cache:10m 
                     max_size=1g inactive=60m use_temp_path=off;
    proxy_cache_path /var/cache/nginx/static levels=1:2 keys_zone=static_cache:10m 
                     max_size=5g inactive=1d use_temp_path=off;
    
    # Security headers map
    map $sent_http_content_type $security_headers {
        default "X-Frame-Options: DENY; X-Content-Type-Options: nosniff; X-XSS-Protection: 1; mode=block";
        ~image/ "X-Content-Type-Options: nosniff";
        ~font/ "X-Content-Type-Options: nosniff";
    }
    
    include /etc/nginx/sites-available/*.conf;
}

# Stream block pour TCP/UDP load balancing (si nécessaire)
stream {
    # Configuration pour Nakama ou autres services TCP
    upstream nakama_servers {
        server nakama-1:7350 max_fails=3 fail_timeout=30s;
        server nakama-2:7350 max_fails=3 fail_timeout=30s;
        server nakama-3:7350 max_fails=3 fail_timeout=30s;
    }
    
    server {
        listen 7350;
        proxy_pass nakama_servers;
        proxy_timeout 1s;
        proxy_responses 1;
        error_log /var/log/nginx/nakama.log;
    }
}
```

#### Configuration Site Brawl Anything Avancée

```nginx
# nginx/sites-available/brawl-anything.conf
# Configuration complète pour api.brawlanything.com

# Redirection HTTP vers HTTPS
server {
    listen 80;
    listen [::]:80;
    server_name api.brawlanything.com *.api.brawlanything.com;
    
    # Gestion Let's Encrypt
    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
        try_files $uri =404;
    }
    
    # Redirection HTTPS
    location / {
        return 301 https://$server_name$request_uri;
    }
}

# Configuration HTTPS principale
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name api.brawlanything.com;
    
    # SSL Configuration avancée
    ssl_certificate /etc/nginx/ssl/fullchain.pem;
    ssl_certificate_key /etc/nginx/ssl/privkey.pem;
    ssl_trusted_certificate /etc/nginx/ssl/chain.pem;
    
    # SSL Security
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384;
    ssl_prefer_server_ciphers off;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 1d;
    ssl_session_tickets off;
    
    # OCSP Stapling
    ssl_stapling on;
    ssl_stapling_verify on;
    resolver 8.8.8.8 8.8.4.4 valid=300s;
    resolver_timeout 5s;
    
    # Security headers
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
    add_header X-Frame-Options DENY always;
    add_header X-Content-Type-Options nosniff always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; font-src 'self' data:; connect-src 'self' wss: https:;" always;
    
    # Rate limiting
    limit_conn perip 20;
    limit_conn perserver 1000;
    
    # Bot protection
    if ($is_bot) {
        return 429 "Too Many Requests";
    }
    
    # Geo-blocking
    if ($blocked_country) {
        return 403 "Access Denied";
    }
    
    # API endpoints avec cache intelligent
    location /api/v1/ {
        # Rate limiting par endpoint
        location ~ ^/api/v1/(auth|register|login) {
            limit_req zone=auth burst=10 nodelay;
            proxy_pass http://brawl_anything_api;
            include /etc/nginx/proxy_params;
        }
        
        location ~ ^/api/v1/battles/.*/actions {
            limit_req zone=battle burst=100 nodelay;
            proxy_pass http://brawl_anything_api;
            include /etc/nginx/proxy_params;
            
            # Pas de cache pour les actions de combat
            proxy_cache off;
            add_header X-Cache-Status "BYPASS";
        }
        
        # Cache pour les données statiques
        location ~ ^/api/v1/(characters|users|leaderboards) {
            limit_req zone=api burst=50 nodelay;
            proxy_pass http://brawl_anything_api;
            include /etc/nginx/proxy_params;
            
            # Cache conditionnel
            proxy_cache api_cache;
            proxy_cache_valid 200 302 5m;
            proxy_cache_valid 404 1m;
            proxy_cache_use_stale error timeout updating http_500 http_502 http_503 http_504;
            proxy_cache_lock on;
            proxy_cache_lock_timeout 5s;
            
            # Headers de cache
            add_header X-Cache-Status $upstream_cache_status;
            proxy_cache_bypass $http_pragma $http_authorization;
            proxy_no_cache $http_pragma $http_authorization;
        }
        
        # Default API handling
        limit_req zone=api burst=30 nodelay;
        proxy_pass http://brawl_anything_api;
        include /etc/nginx/proxy_params;
    }
    
    # WebSocket pour combats temps réel
    location /ws/ {
        limit_req zone=websocket burst=200 nodelay;
        
        proxy_pass http://brawl_anything_websocket;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # WebSocket specific timeouts
        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
        
        # Disable buffering for real-time
        proxy_buffering off;
        proxy_cache off;
    }
    
    # Static files avec cache agressif
    location /static/ {
        alias /var/www/static/;
        
        # Cache headers
        expires 1y;
        add_header Cache-Control "public, immutable";
        add_header Vary "Accept-Encoding";
        
        # Compression
        gzip_static on;
        brotli_static on;
        
        # Security
        add_header X-Content-Type-Options nosniff;
        
        # Try compressed versions first
        try_files $uri $uri.br $uri.gz $uri =404;
        
        # Specific handling for different file types
        location ~* \.(jpg|jpeg|png|gif|ico|svg)$ {
            expires 1M;
            add_header Cache-Control "public, immutable";
        }
        
        location ~* \.(css|js)$ {
            expires 1y;
            add_header Cache-Control "public, immutable";
        }
        
        location ~* \.(woff|woff2|ttf|eot)$ {
            expires 1y;
            add_header Cache-Control "public, immutable";
            add_header Access-Control-Allow-Origin "*";
        }
    }
    
    # Health check endpoint
    location /health {
        access_log off;
        proxy_pass http://brawl_anything_api;
        proxy_set_header Host $host;
        
        # Cache health checks
        proxy_cache api_cache;
        proxy_cache_valid 200 30s;
        proxy_cache_key "health_check";
    }
    
    # Metrics endpoint (protégé)
    location /metrics {
        allow 10.0.0.0/8;
        allow 172.16.0.0/12;
        allow 192.168.0.0/16;
        deny all;
        
        proxy_pass http://brawl_anything_api;
        proxy_set_header Host $host;
    }
    
    # Admin interface (protégé)
    location /admin/ {
        # Authentification basique ou IP whitelisting
        auth_basic "Admin Area";
        auth_basic_user_file /etc/nginx/.htpasswd;
        
        # Ou restriction IP
        # allow 203.0.113.0/24;
        # deny all;
        
        proxy_pass http://brawl_anything_api;
        include /etc/nginx/proxy_params;
    }
    
    # Documentation API
    location /docs {
        proxy_pass http://brawl_anything_api;
        include /etc/nginx/proxy_params;
        
        # Cache documentation
        proxy_cache api_cache;
        proxy_cache_valid 200 1h;
    }
    
    # Robots.txt
    location = /robots.txt {
        alias /var/www/static/robots.txt;
        expires 1d;
    }
    
    # Favicon
    location = /favicon.ico {
        alias /var/www/static/favicon.ico;
        expires 1M;
        access_log off;
    }
    
    # Error pages personnalisées
    error_page 404 /404.html;
    error_page 500 502 503 504 /50x.html;
    
    location = /404.html {
        root /var/www/error;
        internal;
    }
    
    location = /50x.html {
        root /var/www/error;
        internal;
    }
}

# Configuration pour sous-domaines (staging, dev, etc.)
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name staging.api.brawlanything.com;
    
    # SSL partagé
    ssl_certificate /etc/nginx/ssl/fullchain.pem;
    ssl_certificate_key /etc/nginx/ssl/privkey.pem;
    
    # Headers de staging
    add_header X-Environment "staging" always;
    add_header X-Robots-Tag "noindex, nofollow" always;
    
    # Configuration similaire mais vers staging backend
    location / {
        proxy_pass http://staging_backend;
        include /etc/nginx/proxy_params;
    }
}
```

#### Fichier de Configuration Proxy

```nginx
# nginx/proxy_params - Paramètres proxy réutilisables
proxy_set_header Host $host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
proxy_set_header X-Forwarded-Host $host;
proxy_set_header X-Forwarded-Port $server_port;

# Headers pour debugging
proxy_set_header X-Request-ID $request_id;
proxy_set_header X-Original-URI $request_uri;

# Headers de sécurité
proxy_set_header X-Frame-Options DENY;
proxy_set_header X-Content-Type-Options nosniff;

# Timeouts
proxy_connect_timeout 5s;
proxy_send_timeout 60s;
proxy_read_timeout 60s;

# Retry logic
proxy_next_upstream error timeout invalid_header http_500 http_502 http_503 http_504;
proxy_next_upstream_tries 3;
proxy_next_upstream_timeout 10s;
```

### 3.3 Load Balancing et Haute Disponibilité

Le système de load balancing de Brawl Anything assure une distribution intelligente du trafic et une haute disponibilité avec failover automatique.

#### Configuration Load Balancing Avancée

```nginx
# nginx/conf.d/load_balancing.conf
# Configuration avancée de load balancing pour Brawl Anything

# Upstream principal avec algorithmes adaptatifs
upstream brawl_anything_api {
    # Algorithme least_conn pour équilibrer la charge
    least_conn;
    
    # Keep-alive connections pour performance
    keepalive 64;
    keepalive_requests 10000;
    keepalive_timeout 60s;
    
    # Serveurs principaux
    server api-1:8000 max_fails=3 fail_timeout=30s weight=3;
    server api-2:8000 max_fails=3 fail_timeout=30s weight=3;
    server api-3:8000 max_fails=3 fail_timeout=30s weight=3;
    
    # Serveurs de secours
    server api-4:8000 max_fails=2 fail_timeout=20s weight=2 backup;
    server api-5:8000 max_fails=2 fail_timeout=20s weight=2 backup;
    
    # Serveur de maintenance (désactivé par défaut)
    server maintenance:8000 down;
}

# Upstream spécialisé pour WebSocket (sticky sessions)
upstream brawl_anything_websocket {
    # IP hash pour maintenir les sessions WebSocket
    ip_hash;
    
    # Serveurs optimisés pour WebSocket
    server ws-1:8000 max_fails=2 fail_timeout=10s;
    server ws-2:8000 max_fails=2 fail_timeout=10s;
    server ws-3:8000 max_fails=2 fail_timeout=10s;
    
    # Keep-alive pour WebSocket
    keepalive 32;
    keepalive_timeout 300s;
}

# Upstream pour les tâches lourdes (génération IA)
upstream brawl_anything_ai {
    # Least connections pour les tâches CPU-intensives
    least_conn;
    
    server ai-1:8000 max_fails=1 fail_timeout=60s weight=1;
    server ai-2:8000 max_fails=1 fail_timeout=60s weight=1;
    server ai-3:8000 max_fails=1 fail_timeout=60s weight=1;
    
    # Timeout plus long pour l'IA
    keepalive 8;
    keepalive_timeout 120s;
}

# Upstream pour les fichiers statiques
upstream brawl_anything_static {
    # Round robin pour les fichiers statiques
    server static-1:8080 max_fails=2 fail_timeout=30s;
    server static-2:8080 max_fails=2 fail_timeout=30s;
    server static-3:8080 max_fails=2 fail_timeout=30s;
    
    keepalive 16;
}

# Configuration de health checks personnalisés
map $upstream_addr $health_check_uri {
    ~^api- /health/api;
    ~^ws- /health/websocket;
    ~^ai- /health/ai;
    ~^static- /health/static;
    default /health;
}

# Load balancing géographique
geo $geo_backend {
    default "us";
    # Europe
    0.0.0.0/0 "us";  # Default US
    # Ajouter des ranges IP spécifiques pour d'autres régions
}

map $geo_backend $backend_pool {
    "us" brawl_anything_api;
    "eu" brawl_anything_api_eu;
    "asia" brawl_anything_api_asia;
    default brawl_anything_api;
}
```

#### Script de Health Check Avancé

```python
# scripts/health_check.py
#!/usr/bin/env python3
"""
Health check avancé pour les serveurs Brawl Anything
"""

import asyncio
import aiohttp
import time
import json
import logging
from typing import Dict, List, Optional, Tuple
from dataclasses import dataclass
from enum import Enum

class HealthStatus(Enum):
    HEALTHY = "healthy"
    DEGRADED = "degraded"
    UNHEALTHY = "unhealthy"
    UNKNOWN = "unknown"

@dataclass
class ServerHealth:
    """État de santé d'un serveur"""
    server_id: str
    status: HealthStatus
    response_time: float
    last_check: float
    error_count: int
    consecutive_failures: int
    metadata: Dict[str, any]

class HealthChecker:
    """Vérificateur de santé pour les serveurs"""
    
    def __init__(self):
        self.servers = {}
        self.check_interval = 10  # secondes
        self.timeout = 5  # secondes
        self.max_consecutive_failures = 3
        
        # Configuration des checks par type de serveur
        self.check_configs = {
            "api": {
                "endpoint": "/health",
                "expected_status": 200,
                "timeout": 5,
                "checks": ["database", "redis", "external_services"]
            },
            "websocket": {
                "endpoint": "/health/websocket",
                "expected_status": 200,
                "timeout": 3,
                "checks": ["websocket_connections", "message_queue"]
            },
            "ai": {
                "endpoint": "/health/ai",
                "expected_status": 200,
                "timeout": 15,
                "checks": ["ai_models", "gpu_status", "queue_length"]
            },
            "static": {
                "endpoint": "/health",
                "expected_status": 200,
                "timeout": 2,
                "checks": ["disk_space", "file_access"]
            }
        }
    
    async def check_server_health(self, server_url: str, server_type: str) -> ServerHealth:
        """Vérifier la santé d'un serveur"""
        config = self.check_configs.get(server_type, self.check_configs["api"])
        server_id = f"{server_type}_{server_url.split('/')[-1]}"
        
        start_time = time.time()
        
        try:
            async with aiohttp.ClientSession(timeout=aiohttp.ClientTimeout(total=config["timeout"])) as session:
                async with session.get(f"{server_url}{config['endpoint']}") as response:
                    response_time = time.time() - start_time
                    
                    if response.status == config["expected_status"]:
                        # Analyser la réponse détaillée
                        try:
                            health_data = await response.json()
                            detailed_status = self._analyze_detailed_health(health_data, config["checks"])
                            
                            return ServerHealth(
                                server_id=server_id,
                                status=detailed_status,
                                response_time=response_time,
                                last_check=time.time(),
                                error_count=0,
                                consecutive_failures=0,
                                metadata=health_data
                            )
                        except json.JSONDecodeError:
                            # Réponse non-JSON mais status OK
                            return ServerHealth(
                                server_id=server_id,
                                status=HealthStatus.HEALTHY,
                                response_time=response_time,
                                last_check=time.time(),
                                error_count=0,
                                consecutive_failures=0,
                                metadata={"raw_response": await response.text()}
                            )
                    else:
                        return ServerHealth(
                            server_id=server_id,
                            status=HealthStatus.UNHEALTHY,
                            response_time=response_time,
                            last_check=time.time(),
                            error_count=1,
                            consecutive_failures=1,
                            metadata={"http_status": response.status}
                        )
                        
        except asyncio.TimeoutError:
            return ServerHealth(
                server_id=server_id,
                status=HealthStatus.UNHEALTHY,
                response_time=config["timeout"],
                last_check=time.time(),
                error_count=1,
                consecutive_failures=1,
                metadata={"error": "timeout"}
            )
        except Exception as e:
            return ServerHealth(
                server_id=server_id,
                status=HealthStatus.UNHEALTHY,
                response_time=time.time() - start_time,
                last_check=time.time(),
                error_count=1,
                consecutive_failures=1,
                metadata={"error": str(e)}
            )
    
    def _analyze_detailed_health(self, health_data: Dict, required_checks: List[str]) -> HealthStatus:
        """Analyser les données de santé détaillées"""
        if not isinstance(health_data, dict):
            return HealthStatus.DEGRADED
        
        # Vérifier les composants requis
        components = health_data.get("components", {})
        failed_components = []
        degraded_components = []
        
        for check in required_checks:
            component_status = components.get(check, {}).get("status", "unknown")
            
            if component_status == "unhealthy":
                failed_components.append(check)
            elif component_status == "degraded":
                degraded_components.append(check)
        
        # Déterminer le statut global
        if failed_components:
            return HealthStatus.UNHEALTHY
        elif degraded_components:
            return HealthStatus.DEGRADED
        else:
            return HealthStatus.HEALTHY
    
    async def update_nginx_upstream(self, server_health: ServerHealth):
        """Mettre à jour la configuration Nginx upstream"""
        # Cette fonction communiquerait avec Nginx Plus API
        # ou utiliserait nginx-upstream-conf pour la configuration dynamique
        
        if server_health.status == HealthStatus.UNHEALTHY:
            if server_health.consecutive_failures >= self.max_consecutive_failures:
                await self._mark_server_down(server_health.server_id)
        elif server_health.status == HealthStatus.HEALTHY:
            await self._mark_server_up(server_health.server_id)
    
    async def _mark_server_down(self, server_id: str):
        """Marquer un serveur comme indisponible"""
        logging.warning(f"Marking server {server_id} as DOWN")
        # Implémentation spécifique selon la méthode de configuration Nginx
        
    async def _mark_server_up(self, server_id: str):
        """Marquer un serveur comme disponible"""
        logging.info(f"Marking server {server_id} as UP")
        # Implémentation spécifique selon la méthode de configuration Nginx
    
    async def run_continuous_checks(self, servers: Dict[str, str]):
        """Exécuter des vérifications continues"""
        logging.info("Starting continuous health checks")
        
        while True:
            tasks = []
            
            for server_type, server_url in servers.items():
                task = self.check_server_health(server_url, server_type)
                tasks.append(task)
            
            # Exécuter tous les checks en parallèle
            health_results = await asyncio.gather(*tasks, return_exceptions=True)
            
            # Traiter les résultats
            for result in health_results:
                if isinstance(result, ServerHealth):
                    await self.update_nginx_upstream(result)
                    self.servers[result.server_id] = result
                    
                    # Log des changements d'état
                    if result.status != HealthStatus.HEALTHY:
                        logging.warning(f"Server {result.server_id} status: {result.status.value}")
            
            # Attendre avant le prochain cycle
            await asyncio.sleep(self.check_interval)

# Configuration pour Brawl Anything
async def main():
    """Fonction principale"""
    servers = {
        "api": "http://api-1:8000",
        "websocket": "http://ws-1:8000",
        "ai": "http://ai-1:8000",
        "static": "http://static-1:8080"
    }
    
    health_checker = HealthChecker()
    await health_checker.run_continuous_checks(servers)

if __name__ == "__main__":
    logging.basicConfig(level=logging.INFO)
    asyncio.run(main())
```

### 3.4 SSL/TLS et Sécurité

Configuration SSL/TLS avancée avec sécurité renforcée pour protéger les données des joueurs et les communications temps réel.

#### Configuration SSL Complète

```bash
#!/bin/bash
# scripts/setup_ssl.sh
# Configuration SSL automatisée pour Brawl Anything

set -e

DOMAIN="api.brawlanything.com"
EMAIL="admin@brawlanything.com"
NGINX_DIR="/etc/nginx"
SSL_DIR="${NGINX_DIR}/ssl"
CERTBOT_DIR="/var/www/certbot"

echo "🔒 Setting up SSL for Brawl Anything"

# Créer les répertoires nécessaires
mkdir -p "${SSL_DIR}"
mkdir -p "${CERTBOT_DIR}"

# Installer Certbot si nécessaire
if ! command -v certbot &> /dev/null; then
    echo "Installing Certbot..."
    apt-get update
    apt-get install -y certbot python3-certbot-nginx
fi

# Générer un certificat temporaire pour le premier démarrage
if [ ! -f "${SSL_DIR}/fullchain.pem" ]; then
    echo "Generating temporary self-signed certificate..."
    openssl req -x509 -nodes -days 1 -newkey rsa:2048 \
        -keyout "${SSL_DIR}/privkey.pem" \
        -out "${SSL_DIR}/fullchain.pem" \
        -subj "/C=US/ST=State/L=City/O=BrawlAnything/CN=${DOMAIN}"
fi

# Démarrer Nginx avec la configuration temporaire
echo "Starting Nginx with temporary certificate..."
nginx -t && nginx -s reload || nginx

# Obtenir le vrai certificat Let's Encrypt
echo "Obtaining Let's Encrypt certificate..."
certbot certonly \
    --webroot \
    --webroot-path="${CERTBOT_DIR}" \
    --email "${EMAIL}" \
    --agree-tos \
    --no-eff-email \
    --domains "${DOMAIN}" \
    --domains "staging.${DOMAIN}" \
    --domains "dev.${DOMAIN}"

# Copier les certificats vers le répertoire Nginx
if [ -f "/etc/letsencrypt/live/${DOMAIN}/fullchain.pem" ]; then
    cp "/etc/letsencrypt/live/${DOMAIN}/fullchain.pem" "${SSL_DIR}/"
    cp "/etc/letsencrypt/live/${DOMAIN}/privkey.pem" "${SSL_DIR}/"
    cp "/etc/letsencrypt/live/${DOMAIN}/chain.pem" "${SSL_DIR}/"
    
    # Permissions sécurisées
    chmod 644 "${SSL_DIR}/fullchain.pem"
    chmod 644 "${SSL_DIR}/chain.pem"
    chmod 600 "${SSL_DIR}/privkey.pem"
    chown root:root "${SSL_DIR}"/*
fi

# Recharger Nginx avec les vrais certificats
echo "Reloading Nginx with real certificates..."
nginx -t && nginx -s reload

# Configurer le renouvellement automatique
echo "Setting up automatic renewal..."
cat > /etc/cron.d/certbot-renew << EOF
# Renouvellement automatique des certificats Let's Encrypt
0 12 * * * root certbot renew --quiet --post-hook "nginx -s reload"
EOF

# Test de renouvellement
echo "Testing certificate renewal..."
certbot renew --dry-run

echo "✅ SSL setup completed successfully!"
```

#### Configuration SSL Nginx Avancée

```nginx
# nginx/conf.d/ssl.conf
# Configuration SSL/TLS avancée pour Brawl Anything

# Configuration SSL globale
ssl_protocols TLSv1.2 TLSv1.3;
ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384;
ssl_prefer_server_ciphers off;

# Session SSL
ssl_session_cache shared:SSL:50m;
ssl_session_timeout 1d;
ssl_session_tickets off;

# OCSP Stapling
ssl_stapling on;
ssl_stapling_verify on;
ssl_trusted_certificate /etc/nginx/ssl/chain.pem;

# Resolvers pour OCSP
resolver 8.8.8.8 8.8.4.4 1.1.1.1 1.0.0.1 valid=300s;
resolver_timeout 5s;

# Diffie-Hellman parameters pour Perfect Forward Secrecy
ssl_dhparam /etc/nginx/ssl/dhparam.pem;

# Headers de sécurité SSL
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
add_header X-Frame-Options DENY always;
add_header X-Content-Type-Options nosniff always;
add_header X-XSS-Protection "1; mode=block" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;

# Content Security Policy pour gaming
add_header Content-Security-Policy "
    default-src 'self';
    script-src 'self' 'unsafe-inline' 'unsafe-eval' https://cdn.brawlanything.com;
    style-src 'self' 'unsafe-inline' https://fonts.googleapis.com;
    img-src 'self' data: https: blob:;
    font-src 'self' https://fonts.gstatic.com;
    connect-src 'self' wss: https: ws:;
    media-src 'self' https: blob:;
    object-src 'none';
    base-uri 'self';
    form-action 'self';
    frame-ancestors 'none';
    upgrade-insecure-requests;
" always;

# Certificate Transparency
add_header Expect-CT "max-age=86400, enforce, report-uri=\"https://api.brawlanything.com/ct-report\"" always;

# Feature Policy pour sécurité gaming
add_header Permissions-Policy "
    geolocation=(),
    microphone=(),
    camera=(),
    magnetometer=(),
    gyroscope=(),
    speaker=(self),
    vibrate=(self),
    fullscreen=(self),
    payment=()
" always;
```

#### Script de Génération DH Parameters

```bash
#!/bin/bash
# scripts/generate_dhparam.sh
# Génération des paramètres Diffie-Hellman pour Perfect Forward Secrecy

SSL_DIR="/etc/nginx/ssl"
DHPARAM_FILE="${SSL_DIR}/dhparam.pem"

echo "🔐 Generating Diffie-Hellman parameters (this may take a while)..."

# Créer le répertoire si nécessaire
mkdir -p "${SSL_DIR}"

# Générer les paramètres DH 4096 bits (plus sécurisé)
openssl dhparam -out "${DHPARAM_FILE}" 4096

# Permissions sécurisées
chmod 644 "${DHPARAM_FILE}"
chown root:root "${DHPARAM_FILE}"

echo "✅ Diffie-Hellman parameters generated successfully!"
echo "File: ${DHPARAM_FILE}"
```

### 3.5 Monitoring et Logging

Système de monitoring complet pour surveiller les performances, la sécurité, et la santé de l'infrastructure Brawl Anything.

#### Configuration Prometheus pour Gaming

```yaml
# monitoring/prometheus.yml
# Configuration Prometheus optimisée pour gaming metrics

global:
  scrape_interval: 5s      # Fréquence élevée pour gaming
  evaluation_interval: 5s
  external_labels:
    cluster: 'brawl-anything-prod'
    environment: 'production'

# Règles d'alerting
rule_files:
  - "alerts/gaming_alerts.yml"
  - "alerts/infrastructure_alerts.yml"
  - "alerts/security_alerts.yml"

# Configuration Alertmanager
alerting:
  alertmanagers:
    - static_configs:
        - targets:
          - alertmanager:9093

# Jobs de scraping
scrape_configs:
  # API Servers
  - job_name: 'brawl-anything-api'
    static_configs:
      - targets: 
        - 'api-1:8000'
        - 'api-2:8000'
        - 'api-3:8000'
        - 'api-4:8000'
        - 'api-5:8000'
    metrics_path: '/metrics'
    scrape_interval: 5s
    scrape_timeout: 4s
    
  # Nginx metrics
  - job_name: 'nginx'
    static_configs:
      - targets: ['nginx-exporter:9113']
    scrape_interval: 10s
    
  # PostgreSQL metrics
  - job_name: 'postgres'
    static_configs:
      - targets: ['postgres-exporter:9187']
    scrape_interval: 15s
    
  # Redis metrics
  - job_name: 'redis'
    static_configs:
      - targets: ['redis-exporter:9121']
    scrape_interval: 10s
    
  # Node metrics
  - job_name: 'node'
    static_configs:
      - targets: 
        - 'node-exporter-1:9100'
        - 'node-exporter-2:9100'
        - 'node-exporter-3:9100'
    scrape_interval: 15s
    
  # Gaming-specific metrics
  - job_name: 'battle-metrics'
    static_configs:
      - targets: ['battle-metrics:8080']
    metrics_path: '/battle-metrics'
    scrape_interval: 1s  # Très fréquent pour les combats
    
  # AI service metrics
  - job_name: 'ai-services'
    static_configs:
      - targets: 
        - 'ai-1:8000'
        - 'ai-2:8000'
        - 'ai-3:8000'
    metrics_path: '/ai-metrics'
    scrape_interval: 30s

# Configuration de stockage
storage:
  tsdb:
    retention.time: 30d
    retention.size: 100GB
    wal-compression: true
```

#### Alertes Gaming Spécialisées

```yaml
# monitoring/alerts/gaming_alerts.yml
# Alertes spécialisées pour les métriques gaming

groups:
- name: gaming_performance
  rules:
  
  # Latence API critique pour gaming
  - alert: HighAPILatency
    expr: histogram_quantile(0.95, rate(http_request_duration_seconds_bucket{job="brawl-anything-api"}[2m])) > 0.1
    for: 30s
    labels:
      severity: warning
      component: api
    annotations:
      summary: "High API latency detected"
      description: "95th percentile API latency is {{ $value }}s (threshold: 0.1s)"
      runbook_url: "https://docs.brawlanything.com/runbooks/high-latency"
      
  # Latence critique pour combats temps réel
  - alert: CriticalBattleLatency
    expr: histogram_quantile(0.95, rate(battle_action_duration_seconds_bucket[1m])) > 0.05
    for: 15s
    labels:
      severity: critical
      component: battle
    annotations:
      summary: "Critical battle latency detected"
      description: "Battle action latency is {{ $value }}s (threshold: 0.05s)"
      
  # Taux de frame rate bas
  - alert: LowBattleFrameRate
    expr: rate(battle_frames_processed_total[1m]) < 30
    for: 1m
    labels:
      severity: warning
      component: battle
    annotations:
      summary: "Low battle frame rate"
      description: "Battle processing at {{ $value }} FPS (threshold: 30 FPS)"
      
  # Nombre élevé de combats simultanés
  - alert: HighConcurrentBattles
    expr: active_battles_total > 1000
    for: 2m
    labels:
      severity: warning
      component: battle
    annotations:
      summary: "High number of concurrent battles"
      description: "{{ $value }} battles active (threshold: 1000)"
      
  # Échecs de génération IA
  - alert: AIGenerationFailures
    expr: rate(ai_generation_failures_total[5m]) > 0.1
    for: 2m
    labels:
      severity: warning
      component: ai
    annotations:
      summary: "High AI generation failure rate"
      description: "AI generation failing at {{ $value }} per second"
      
  # Queue IA trop longue
  - alert: AIQueueTooLong
    expr: ai_generation_queue_length > 100
    for: 5m
    labels:
      severity: warning
      component: ai
    annotations:
      summary: "AI generation queue too long"
      description: "{{ $value }} requests in AI queue (threshold: 100)"

- name: gaming_availability
  rules:
  
  # Service indisponible
  - alert: ServiceDown
    expr: up{job=~"brawl-anything-.*"} == 0
    for: 1m
    labels:
      severity: critical
      component: "{{ $labels.job }}"
    annotations:
      summary: "Service {{ $labels.job }} is down"
      description: "Service {{ $labels.job }} on {{ $labels.instance }} has been down for more than 1 minute"
      
  # Trop d'erreurs 5xx
  - alert: HighErrorRate
    expr: rate(http_requests_total{status=~"5.."}[5m]) / rate(http_requests_total[5m]) > 0.05
    for: 2m
    labels:
      severity: warning
      component: api
    annotations:
      summary: "High error rate detected"
      description: "Error rate is {{ $value | humanizePercentage }} (threshold: 5%)"
      
  # WebSocket disconnections élevées
  - alert: HighWebSocketDisconnections
    expr: rate(websocket_disconnections_total[5m]) > 10
    for: 2m
    labels:
      severity: warning
      component: websocket
    annotations:
      summary: "High WebSocket disconnection rate"
      description: "{{ $value }} disconnections per second (threshold: 10/s)"

- name: gaming_resources
  rules:
  
  # Utilisation CPU élevée
  - alert: HighCPUUsage
    expr: 100 - (avg by(instance) (irate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 80
    for: 5m
    labels:
      severity: warning
      component: system
    annotations:
      summary: "High CPU usage on {{ $labels.instance }}"
      description: "CPU usage is {{ $value }}% (threshold: 80%)"
      
  # Utilisation mémoire élevée
  - alert: HighMemoryUsage
    expr: (1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100 > 85
    for: 5m
    labels:
      severity: warning
      component: system
    annotations:
      summary: "High memory usage on {{ $labels.instance }}"
      description: "Memory usage is {{ $value }}% (threshold: 85%)"
      
  # Espace disque faible
  - alert: LowDiskSpace
    expr: (1 - (node_filesystem_avail_bytes / node_filesystem_size_bytes)) * 100 > 90
    for: 5m
    labels:
      severity: critical
      component: system
    annotations:
      summary: "Low disk space on {{ $labels.instance }}"
      description: "Disk usage is {{ $value }}% (threshold: 90%)"
```

#### Configuration Grafana Gaming Dashboard

```json
{
  "dashboard": {
    "id": null,
    "title": "Brawl Anything - Gaming Performance",
    "tags": ["gaming", "performance", "brawl-anything"],
    "timezone": "browser",
    "panels": [
      {
        "id": 1,
        "title": "Active Battles",
        "type": "stat",
        "targets": [
          {
            "expr": "active_battles_total",
            "legendFormat": "Active Battles"
          }
        ],
        "fieldConfig": {
          "defaults": {
            "color": {
              "mode": "thresholds"
            },
            "thresholds": {
              "steps": [
                {"color": "green", "value": null},
                {"color": "yellow", "value": 500},
                {"color": "red", "value": 1000}
              ]
            }
          }
        }
      },
      {
        "id": 2,
        "title": "API Response Time",
        "type": "timeseries",
        "targets": [
          {
            "expr": "histogram_quantile(0.50, rate(http_request_duration_seconds_bucket{job=\"brawl-anything-api\"}[5m]))",
            "legendFormat": "50th percentile"
          },
          {
            "expr": "histogram_quantile(0.95, rate(http_request_duration_seconds_bucket{job=\"brawl-anything-api\"}[5m]))",
            "legendFormat": "95th percentile"
          },
          {
            "expr": "histogram_quantile(0.99, rate(http_request_duration_seconds_bucket{job=\"brawl-anything-api\"}[5m]))",
            "legendFormat": "99th percentile"
          }
        ],
        "fieldConfig": {
          "defaults": {
            "unit": "s",
            "min": 0
          }
        }
      },
      {
        "id": 3,
        "title": "Battle Frame Rate",
        "type": "timeseries",
        "targets": [
          {
            "expr": "rate(battle_frames_processed_total[1m])",
            "legendFormat": "FPS"
          }
        ],
        "fieldConfig": {
          "defaults": {
            "unit": "fps",
            "min": 0,
            "thresholds": {
              "steps": [
                {"color": "red", "value": null},
                {"color": "yellow", "value": 30},
                {"color": "green", "value": 60}
              ]
            }
          }
        }
      },
      {
        "id": 4,
        "title": "WebSocket Connections",
        "type": "timeseries",
        "targets": [
          {
            "expr": "websocket_connections_active",
            "legendFormat": "Active Connections"
          },
          {
            "expr": "rate(websocket_connections_total[5m])",
            "legendFormat": "New Connections/sec"
          }
        ]
      },
      {
        "id": 5,
        "title": "AI Generation Queue",
        "type": "timeseries",
        "targets": [
          {
            "expr": "ai_generation_queue_length",
            "legendFormat": "Queue Length"
          },
          {
            "expr": "rate(ai_generation_completed_total[5m])",
            "legendFormat": "Completions/sec"
          }
        ]
      },
      {
        "id": 6,
        "title": "Error Rates",
        "type": "timeseries",
        "targets": [
          {
            "expr": "rate(http_requests_total{status=~\"4..\"}[5m])",
            "legendFormat": "4xx Errors/sec"
          },
          {
            "expr": "rate(http_requests_total{status=~\"5..\"}[5m])",
            "legendFormat": "5xx Errors/sec"
          }
        ]
      }
    ],
    "time": {
      "from": "now-1h",
      "to": "now"
    },
    "refresh": "5s"
  }
}
```

### 3.6 Optimisation Performance

Optimisations avancées pour maximiser les performances de Brawl Anything en production avec focus sur la latence gaming.

#### Configuration Nginx Haute Performance

```nginx
# nginx/conf.d/performance.conf
# Optimisations performance pour gaming

# Optimisations worker
worker_processes auto;
worker_rlimit_nofile 65535;
worker_priority -5;
worker_cpu_affinity auto;

events {
    # Optimisations événements
    worker_connections 8192;
    use epoll;
    multi_accept on;
    accept_mutex off;
    
    # Optimisations réseau
    worker_aio_requests 32;
}

http {
    # Optimisations TCP
    tcp_nopush on;
    tcp_nodelay on;
    sendfile on;
    sendfile_max_chunk 2m;
    
    # Optimisations keep-alive
    keepalive_timeout 30;
    keepalive_requests 10000;
    
    # Optimisations buffers
    client_body_buffer_size 128k;
    client_max_body_size 50m;
    client_header_buffer_size 3m;
    large_client_header_buffers 4 256k;
    
    # Optimisations proxy
    proxy_buffering on;
    proxy_buffer_size 128k;
    proxy_buffers 4 256k;
    proxy_busy_buffers_size 256k;
    proxy_temp_file_write_size 256k;
    proxy_max_temp_file_size 1024m;
    
    # Cache de connexions upstream
    upstream_keepalive_cache_size 1024;
    upstream_keepalive_cache_timeout 60s;
    
    # Optimisations compression
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_comp_level 6;
    gzip_buffers 16 8k;
    gzip_http_version 1.1;
    gzip_types
        text/plain
        text/css
        text/xml
        text/javascript
        application/json
        application/javascript
        application/xml+rss
        application/atom+xml
        image/svg+xml
        application/x-font-ttf
        application/vnd.ms-fontobject
        font/opentype;
    
    # Cache de fichiers ouverts
    open_file_cache max=10000 inactive=60s;
    open_file_cache_valid 120s;
    open_file_cache_min_uses 2;
    open_file_cache_errors on;
    
    # Optimisations SSL
    ssl_buffer_size 4k;
    ssl_session_cache shared:SSL:50m;
    ssl_session_timeout 1d;
    ssl_session_tickets off;
    
    # Préchargement DNS
    resolver 8.8.8.8 8.8.4.4 valid=300s;
    resolver_timeout 5s;
    
    # Optimisations spécifiques gaming
    location /api/v1/battles/ {
        # Pas de buffering pour les actions temps réel
        proxy_buffering off;
        proxy_cache off;
        
        # Timeouts optimisés pour gaming
        proxy_connect_timeout 1s;
        proxy_send_timeout 5s;
        proxy_read_timeout 5s;
        
        # Headers optimisés
        proxy_set_header Connection "";
        proxy_http_version 1.1;
        
        proxy_pass http://brawl_anything_api;
    }
    
    # Cache agressif pour assets statiques
    location ~* \.(jpg|jpeg|png|gif|ico|css|js|woff|woff2)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
        add_header Vary "Accept-Encoding";
        
        # Compression statique
        gzip_static on;
        brotli_static on;
        
        # Cache Nginx
        proxy_cache static_cache;
        proxy_cache_valid 200 1y;
        proxy_cache_use_stale error timeout updating;
        proxy_cache_lock on;
        
        # Préchargement
        add_header Link "</static/critical.css>; rel=preload; as=style" always;
        add_header Link "</static/app.js>; rel=preload; as=script" always;
    }
}
```

#### Script d'Optimisation Système

```bash
#!/bin/bash
# scripts/optimize_system.sh
# Optimisations système pour Brawl Anything

set -e

echo "🚀 Optimizing system for Brawl Anything gaming performance"

# Optimisations réseau
echo "Optimizing network settings..."

# TCP optimizations
cat >> /etc/sysctl.conf << EOF
# TCP optimizations for gaming
net.core.rmem_max = 134217728
net.core.wmem_max = 134217728
net.core.netdev_max_backlog = 5000
net.core.somaxconn = 65535
net.ipv4.tcp_rmem = 4096 87380 134217728
net.ipv4.tcp_wmem = 4096 65536 134217728
net.ipv4.tcp_congestion_control = bbr
net.ipv4.tcp_slow_start_after_idle = 0
net.ipv4.tcp_tw_reuse = 1
net.ipv4.tcp_fin_timeout = 15
net.ipv4.tcp_keepalive_time = 300
net.ipv4.tcp_keepalive_probes = 5
net.ipv4.tcp_keepalive_intvl = 15
net.ipv4.tcp_max_syn_backlog = 8192
net.ipv4.tcp_max_tw_buckets = 2000000
net.ipv4.tcp_fastopen = 3
net.ipv4.tcp_mtu_probing = 1

# Memory optimizations
vm.swappiness = 10
vm.dirty_ratio = 15
vm.dirty_background_ratio = 5
vm.overcommit_memory = 1

# File descriptor limits
fs.file-max = 2097152
fs.nr_open = 2097152
EOF

# Appliquer les changements
sysctl -p

# Optimisations limites utilisateur
echo "Optimizing user limits..."
cat >> /etc/security/limits.conf << EOF
# Limits for Brawl Anything
nginx soft nofile 65535
nginx hard nofile 65535
www-data soft nofile 65535
www-data hard nofile 65535
root soft nofile 65535
root hard nofile 65535

# Process limits
nginx soft nproc 32768
nginx hard nproc 32768
www-data soft nproc 32768
www-data hard nproc 32768
EOF

# Optimisations systemd pour Nginx
echo "Optimizing systemd for Nginx..."
mkdir -p /etc/systemd/system/nginx.service.d
cat > /etc/systemd/system/nginx.service.d/override.conf << EOF
[Service]
LimitNOFILE=65535
LimitNPROC=32768
LimitCORE=infinity
LimitMEMLOCK=infinity

# CPU affinity (ajuster selon le nombre de cores)
CPUAffinity=0-7

# Priority
Nice=-5
IOSchedulingClass=1
IOSchedulingPriority=4
EOF

# Optimisations disque
echo "Optimizing disk I/O..."

# Scheduler I/O pour SSD
for disk in /sys/block/*/queue/scheduler; do
    echo mq-deadline > "$disk" 2>/dev/null || echo noop > "$disk" 2>/dev/null || true
done

# Optimisations mount pour performance
if ! grep -q "noatime" /etc/fstab; then
    echo "Adding noatime to fstab..."
    sed -i 's/defaults/defaults,noatime/' /etc/fstab
fi

# Optimisations CPU
echo "Optimizing CPU settings..."

# CPU governor pour performance
echo performance > /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor 2>/dev/null || true

# Désactiver CPU idle states pour latence minimale (optionnel, consomme plus)
# echo 1 > /sys/devices/system/cpu/cpu*/cpuidle/state*/disable 2>/dev/null || true

# Optimisations mémoire
echo "Optimizing memory settings..."

# Huge pages pour performance (si supporté)
if [ -d /sys/kernel/mm/hugepages ]; then
    echo 1024 > /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages
fi

# Optimisations IRQ
echo "Optimizing IRQ handling..."

# IRQ affinity pour cartes réseau
for irq in $(grep eth /proc/interrupts | cut -d: -f1); do
    echo 2 > /proc/irq/$irq/smp_affinity 2>/dev/null || true
done

# Recharger systemd
systemctl daemon-reload

echo "✅ System optimization completed!"
echo "Please reboot the system to apply all changes."
```

#### Configuration Cache Redis Optimisée

```python
# config/redis_optimization.py
"""
Configuration Redis optimisée pour Brawl Anything
"""

REDIS_CONFIG = """
# redis.conf optimisé pour gaming

# Mémoire
maxmemory 4gb
maxmemory-policy allkeys-lru
maxmemory-samples 10

# Persistence optimisée pour performance
save 900 1
save 300 10
save 60 10000
stop-writes-on-bgsave-error no
rdbcompression yes
rdbchecksum yes

# AOF pour durabilité
appendonly yes
appendfilename "appendonly.aof"
appendfsync everysec
no-appendfsync-on-rewrite no
auto-aof-rewrite-percentage 100
auto-aof-rewrite-min-size 64mb

# Réseau
tcp-keepalive 300
tcp-backlog 511
timeout 0

# Performance
hash-max-ziplist-entries 512
hash-max-ziplist-value 64
list-max-ziplist-size -2
list-compress-depth 0
set-max-intset-entries 512
zset-max-ziplist-entries 128
zset-max-ziplist-value 64

# Clients
maxclients 10000

# Logging
loglevel notice
logfile /var/log/redis/redis-server.log

# Sécurité
protected-mode yes
requirepass your_secure_password_here

# Optimisations gaming spécifiques
# Latence minimale
latency-monitor-threshold 100

# Slow log pour debugging
slowlog-log-slower-than 10000
slowlog-max-len 128

# Client output buffer limits
client-output-buffer-limit normal 0 0 0
client-output-buffer-limit replica 256mb 64mb 60
client-output-buffer-limit pubsub 32mb 8mb 60

# HyperLogLog
hll-sparse-max-bytes 3000

# Streams
stream-node-max-bytes 4096
stream-node-max-entries 100

# Active rehashing
activerehashing yes

# Jemalloc optimizations
jemalloc-bg-thread yes

# Lazy freeing
lazyfree-lazy-eviction yes
lazyfree-lazy-expire yes
lazyfree-lazy-server-del yes
replica-lazy-flush yes

# Threading (Redis 6+)
io-threads 4
io-threads-do-reads yes
"""

def apply_redis_optimizations():
    """Appliquer les optimisations Redis"""
    import subprocess
    import os
    
    # Écrire la configuration
    with open('/etc/redis/redis.conf', 'w') as f:
        f.write(REDIS_CONFIG)
    
    # Optimisations système pour Redis
    sysctl_settings = {
        'vm.overcommit_memory': '1',
        'net.core.somaxconn': '65535',
        'net.ipv4.tcp_max_syn_backlog': '65535'
    }
    
    for setting, value in sysctl_settings.items():
        subprocess.run(['sysctl', '-w', f'{setting}={value}'])
    
    # Désactiver transparent huge pages
    thp_paths = [
        '/sys/kernel/mm/transparent_hugepage/enabled',
        '/sys/kernel/mm/transparent_hugepage/defrag'
    ]
    
    for path in thp_paths:
        if os.path.exists(path):
            with open(path, 'w') as f:
                f.write('never')
    
    print("✅ Redis optimizations applied")

if __name__ == "__main__":
    apply_redis_optimizations()
```

## Ressources et Références

### Documentation Officielle
1. [Nginx Documentation](https://nginx.org/en/docs/) - Documentation complète Nginx
2. [Let's Encrypt](https://letsencrypt.org/docs/) - Certificats SSL gratuits
3. [Prometheus Monitoring](https://prometheus.io/docs/) - Système de monitoring
4. [Grafana Dashboards](https://grafana.com/docs/) - Visualisation de métriques

### Outils de Déploiement
- **Conteneurisation** : Docker, Docker Compose, Kubernetes
- **Monitoring** : Prometheus, Grafana, AlertManager
- **SSL/TLS** : Let's Encrypt, Certbot, OpenSSL
- **Load Balancing** : Nginx, HAProxy, Traefik

### Optimisations Gaming
- **Latence** : TCP optimizations, kernel tuning, CPU affinity
- **Throughput** : Buffer tuning, compression, caching
- **Scalabilité** : Horizontal scaling, auto-scaling, CDN
- **Sécurité** : DDoS protection, rate limiting, WAF

### Bonnes Pratiques
- **Déploiement** : Blue-green, canary, rolling updates
- **Monitoring** : SLI/SLO, alerting, observability
- **Sécurité** : Defense in depth, least privilege, automation
- **Performance** : Profiling, benchmarking, optimization

Cette documentation complète de déploiement avec Nginx fournit tous les éléments nécessaires pour déployer Brawl Anything en production avec une architecture robuste, sécurisée, et optimisée pour les performances gaming, de la configuration de base jusqu'aux optimisations avancées et au monitoring complet.

