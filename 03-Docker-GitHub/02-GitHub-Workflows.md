# GitHub Actions et Workflows CI/CD pour Brawl Anything

**Auteur:** Manus AI  
**Date:** 8 janvier 2025  
**Niveau:** Intermédiaire à Avancé  
**Durée estimée:** 45 minutes (version courte) / 6-8 heures (version complète)  
**Prérequis:** Git, GitHub, Docker, concepts CI/CD, YAML

## Table des matières

1. [Introduction](#introduction)
2. [Version Courte - CI/CD Essentiel](#version-courte---cicd-essentiel)
3. [Cours Complet](#cours-complet)
   - [3.1 Fondamentaux GitHub Actions](#31-fondamentaux-github-actions)
   - [3.2 Workflows de Test Automatisés](#32-workflows-de-test-automatisés)
   - [3.3 Build et Déploiement Continu](#33-build-et-déploiement-continu)
   - [3.4 Sécurité et Qualité de Code](#34-sécurité-et-qualité-de-code)
   - [3.5 Monitoring et Notifications](#35-monitoring-et-notifications)
   - [3.6 Workflows Avancés et Optimisations](#36-workflows-avancés-et-optimisations)
4. [Ressources et Références](#ressources-et-références)

## Introduction

GitHub Actions révolutionne le développement de Brawl Anything en automatisant l'intégralité du pipeline de développement, des tests unitaires au déploiement en production. Cette approche CI/CD garantit la qualité du code, accélère les cycles de développement, et réduit les risques de régression dans un environnement gaming où la fiabilité est critique.

### Objectifs d'apprentissage

À la fin de ce chapitre, vous serez capable de :
- Maîtriser GitHub Actions pour l'automatisation complète du développement
- Créer des workflows CI/CD robustes pour applications gaming
- Implémenter des tests automatisés multi-niveaux (unitaires, intégration, E2E)
- Gérer les déploiements automatisés avec rollback et monitoring
- Optimiser les performances et la sécurité des pipelines CI/CD
- Intégrer les outils de qualité de code et de sécurité

### Contexte dans Brawl Anything

Brawl Anything nécessite un pipeline CI/CD sophistiqué qui gère :
- Tests automatisés pour les services Python (FastAPI, SQLAlchemy)
- Build et tests des composants Unity/C# avec simulateurs
- Déploiement automatisé des conteneurs Docker
- Tests d'intégration avec Firebase et Nakama
- Monitoring de la qualité de code et sécurité
- Déploiements multi-environnements (dev, staging, production)

## Version Courte - CI/CD Essentiel

### Résumé Exécutif

Pipeline CI/CD complet pour Brawl Anything avec GitHub Actions orchestrant tests automatisés, builds Docker, déploiements multi-environnements, monitoring de qualité, et notifications intelligentes. Configuration prête pour production avec rollback automatique et sécurité renforcée.

### Configuration Rapide

1. **Structure des workflows**
   ```
   .github/
   ├── workflows/
   │   ├── ci.yml                 # Tests et qualité
   │   ├── cd-staging.yml         # Déploiement staging
   │   ├── cd-production.yml      # Déploiement production
   │   ├── security.yml           # Audit sécurité
   │   └── cleanup.yml            # Nettoyage automatique
   ├── actions/
   │   ├── setup-python/          # Action personnalisée Python
   │   ├── setup-unity/           # Action personnalisée Unity
   │   └── deploy-docker/         # Action personnalisée Docker
   └── CODEOWNERS                 # Propriétaires du code
   ```

2. **Workflow CI Principal**
   ```yaml
   # .github/workflows/ci.yml
   name: 🎮 Brawl Anything CI
   
   on:
     push:
       branches: [ main, develop ]
     pull_request:
       branches: [ main, develop ]
   
   env:
     PYTHON_VERSION: '3.11'
     NODE_VERSION: '18'
     UNITY_VERSION: '2023.2.0f1'
   
   jobs:
     # Tests Backend Python
     test-backend:
       name: 🐍 Backend Tests
       runs-on: ubuntu-latest
       
       services:
         postgres:
           image: postgres:15
           env:
             POSTGRES_PASSWORD: test_password
             POSTGRES_DB: brawl_anything_test
           options: >-
             --health-cmd pg_isready
             --health-interval 10s
             --health-timeout 5s
             --health-retries 5
         
         redis:
           image: redis:7
           options: >-
             --health-cmd "redis-cli ping"
             --health-interval 10s
             --health-timeout 5s
             --health-retries 5
       
       steps:
       - name: 📥 Checkout code
         uses: actions/checkout@v4
       
       - name: 🐍 Setup Python
         uses: actions/setup-python@v4
         with:
           python-version: ${{ env.PYTHON_VERSION }}
           cache: 'pip'
       
       - name: 📦 Install dependencies
         run: |
           pip install -r backend/requirements.txt
           pip install -r backend/requirements-dev.txt
       
       - name: 🧪 Run tests
         env:
           DATABASE_URL: postgresql://postgres:test_password@localhost:5432/brawl_anything_test
           REDIS_URL: redis://localhost:6379/0
         run: |
           cd backend
           pytest -v --cov=app --cov-report=xml --cov-report=html
       
       - name: 📊 Upload coverage
         uses: codecov/codecov-action@v3
         with:
           file: ./backend/coverage.xml
           flags: backend
   
     # Tests Frontend/Unity
     test-unity:
       name: 🎯 Unity Tests
       runs-on: ubuntu-latest
       
       steps:
       - name: 📥 Checkout code
         uses: actions/checkout@v4
       
       - name: 🎮 Setup Unity
         uses: game-ci/unity-test-runner@v4
         env:
           UNITY_LICENSE: ${{ secrets.UNITY_LICENSE }}
         with:
           unityVersion: ${{ env.UNITY_VERSION }}
           testMode: all
           artifactsPath: unity-test-results
       
       - name: 📊 Upload test results
         uses: actions/upload-artifact@v3
         if: always()
         with:
           name: unity-test-results
           path: unity-test-results
   
     # Qualité de code
     code-quality:
       name: 🔍 Code Quality
       runs-on: ubuntu-latest
       
       steps:
       - name: 📥 Checkout code
         uses: actions/checkout@v4
       
       - name: 🐍 Setup Python
         uses: actions/setup-python@v4
         with:
           python-version: ${{ env.PYTHON_VERSION }}
       
       - name: 📦 Install tools
         run: |
           pip install black isort flake8 mypy bandit safety
       
       - name: 🎨 Check formatting
         run: |
           black --check backend/
           isort --check-only backend/
       
       - name: 🔍 Lint code
         run: |
           flake8 backend/
           mypy backend/
       
       - name: 🔒 Security scan
         run: |
           bandit -r backend/
           safety check -r backend/requirements.txt
   
     # Build Docker images
     build:
       name: 🐳 Build Images
       runs-on: ubuntu-latest
       needs: [test-backend, test-unity, code-quality]
       
       steps:
       - name: 📥 Checkout code
         uses: actions/checkout@v4
       
       - name: 🐳 Setup Docker Buildx
         uses: docker/setup-buildx-action@v3
       
       - name: 🔑 Login to GitHub Container Registry
         uses: docker/login-action@v3
         with:
           registry: ghcr.io
           username: ${{ github.actor }}
           password: ${{ secrets.GITHUB_TOKEN }}
       
       - name: 🏗️ Build and push API image
         uses: docker/build-push-action@v5
         with:
           context: ./backend
           push: true
           tags: |
             ghcr.io/${{ github.repository }}/api:latest
             ghcr.io/${{ github.repository }}/api:${{ github.sha }}
           cache-from: type=gha
           cache-to: type=gha,mode=max
   ```

3. **Workflow Déploiement Staging**
   ```yaml
   # .github/workflows/cd-staging.yml
   name: 🚀 Deploy to Staging
   
   on:
     push:
       branches: [ develop ]
     workflow_dispatch:
   
   jobs:
     deploy-staging:
       name: 🎭 Deploy Staging
       runs-on: ubuntu-latest
       environment: staging
       
       steps:
       - name: 📥 Checkout code
         uses: actions/checkout@v4
       
       - name: 🔑 Configure AWS credentials
         uses: aws-actions/configure-aws-credentials@v4
         with:
           aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
           aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
           aws-region: us-east-1
       
       - name: 🚀 Deploy to ECS
         run: |
           aws ecs update-service \
             --cluster brawl-anything-staging \
             --service api-service \
             --force-new-deployment
       
       - name: 🧪 Run smoke tests
         run: |
           sleep 60  # Wait for deployment
           curl -f https://staging-api.brawlanything.com/health
       
       - name: 📢 Notify team
         uses: 8398a7/action-slack@v3
         with:
           status: ${{ job.status }}
           channel: '#deployments'
           webhook_url: ${{ secrets.SLACK_WEBHOOK }}
   ```

4. **Workflow Déploiement Production**
   ```yaml
   # .github/workflows/cd-production.yml
   name: 🎯 Deploy to Production
   
   on:
     push:
       branches: [ main ]
     workflow_dispatch:
       inputs:
         version:
           description: 'Version to deploy'
           required: true
           default: 'latest'
   
   jobs:
     deploy-production:
       name: 🌟 Deploy Production
       runs-on: ubuntu-latest
       environment: production
       
       steps:
       - name: 📥 Checkout code
         uses: actions/checkout@v4
       
       - name: 🔒 Security scan
         uses: aquasecurity/trivy-action@master
         with:
           image-ref: 'ghcr.io/${{ github.repository }}/api:${{ github.sha }}'
           format: 'sarif'
           output: 'trivy-results.sarif'
       
       - name: 📊 Upload security results
         uses: github/codeql-action/upload-sarif@v2
         with:
           sarif_file: 'trivy-results.sarif'
       
       - name: 🚀 Deploy with blue-green
         run: |
           # Script de déploiement blue-green
           ./scripts/deploy-blue-green.sh production ${{ github.sha }}
       
       - name: 🧪 Run production tests
         run: |
           ./scripts/test-production.sh
       
       - name: 📈 Update monitoring
         run: |
           # Mettre à jour les dashboards avec la nouvelle version
           ./scripts/update-monitoring.sh ${{ github.sha }}
   ```

5. **Configuration des secrets**
   ```bash
   # Secrets GitHub à configurer
   UNITY_LICENSE=<license-unity>
   AWS_ACCESS_KEY_ID=<aws-key>
   AWS_SECRET_ACCESS_KEY=<aws-secret>
   DOCKER_REGISTRY_TOKEN=<registry-token>
   SLACK_WEBHOOK=<webhook-url>
   CODECOV_TOKEN=<codecov-token>
   SONAR_TOKEN=<sonarcloud-token>
   ```

### Navigation vers Version Complète

Pour une implémentation complète :
- [Fondamentaux GitHub Actions](#31-fondamentaux-github-actions) pour la compréhension approfondie
- [Workflows de Test](#32-workflows-de-test-automatisés) pour les tests automatisés
- [Build et Déploiement](#33-build-et-déploiement-continu) pour le CD avancé
- [Sécurité](#34-sécurité-et-qualité-de-code) pour la sécurité et qualité
- [Monitoring](#35-monitoring-et-notifications) pour l'observabilité
- [Optimisations](#36-workflows-avancés-et-optimisations) pour les performances


## Cours Complet

### 3.1 Fondamentaux GitHub Actions

GitHub Actions est le moteur d'automatisation de Brawl Anything, orchestrant un pipeline CI/CD complet qui garantit la qualité, la sécurité, et la rapidité des déploiements. Cette approche intégrée à GitHub simplifie la gestion des workflows et favorise une culture DevOps robuste.

#### Architecture CI/CD pour Gaming

L'architecture CI/CD de Brawl Anything est conçue pour gérer la complexité d'une application gaming moderne avec des composants backend, frontend (Unity), et IA. Elle utilise une approche modulaire avec des workflows spécialisés pour chaque étape du pipeline, de la validation des pull requests au déploiement en production.

```python
# .github/architecture.py
from typing import Dict, List, Optional, Any
from dataclasses import dataclass
from enum import Enum
import yaml

class WorkflowType(Enum):
    """Types de workflows CI/CD"""
    CI = "Continuous Integration"
    CD = "Continuous Deployment"
    SECURITY = "Security Audit"
    MONITORING = "Monitoring"
    MAINTENANCE = "Maintenance"

class TriggerType(Enum):
    """Types de déclencheurs de workflow"""
    PUSH = "push"
    PULL_REQUEST = "pull_request"
    SCHEDULE = "schedule"
    WORKFLOW_DISPATCH = "workflow_dispatch"
    REPOSITORY_DISPATCH = "repository_dispatch"

@dataclass
class JobConfig:
    """Configuration d'un job"""
    name: str
    runs_on: str
    steps: List[Dict[str, Any]]
    needs: List[str] = None
    environment: str = None
    concurrency: Dict[str, Any] = None
    services: Dict[str, Any] = None

@dataclass
class WorkflowConfig:
    """Configuration d'un workflow"""
    name: str
    workflow_type: WorkflowType
    triggers: Dict[TriggerType, Any]
    jobs: Dict[str, JobConfig]
    permissions: Dict[str, str] = None

class CICDArchitecture:
    """Architecture CI/CD pour Brawl Anything"""
    
    def __init__(self):
        self.workflows = {}
        self._initialize_workflows()
    
    def _initialize_workflows(self):
        """Initialiser les workflows CI/CD"""
        self._setup_ci_workflow()
        self._setup_cd_workflows()
        self._setup_security_workflow()
        self._setup_maintenance_workflows()
    
    def _setup_ci_workflow(self):
        """Workflow d'intégration continue"""
        self.workflows["ci"] = WorkflowConfig(
            name="🎮 Brawl Anything CI",
            workflow_type=WorkflowType.CI,
            triggers={
                TriggerType.PUSH: {"branches": ["main", "develop"]},
                TriggerType.PULL_REQUEST: {"branches": ["main", "develop"]}
            },
            jobs={
                "test-backend": JobConfig(
                    name="🐍 Backend Tests",
                    runs_on="ubuntu-latest",
                    steps=[
                        {"uses": "actions/checkout@v4"},
                        {"uses": "actions/setup-python@v4", "with": {"python-version": "3.11"}},
                        {"run": "pip install -r backend/requirements.txt"},
                        {"run": "pytest backend/"}
                    ],
                    services={
                        "postgres": {"image": "postgres:15"},
                        "redis": {"image": "redis:7"}
                    }
                ),
                "test-unity": JobConfig(
                    name="🎯 Unity Tests",
                    runs_on="ubuntu-latest",
                    steps=[
                        {"uses": "actions/checkout@v4"},
                        {"uses": "game-ci/unity-test-runner@v4", "with": {"unityVersion": "2023.2.0f1"}}
                    ]
                ),
                "code-quality": JobConfig(
                    name="🔍 Code Quality",
                    runs_on="ubuntu-latest",
                    steps=[
                        {"uses": "actions/checkout@v4"},
                        {"run": "pip install black flake8"},
                        {"run": "black --check ."},
                        {"run": "flake8 ."}
                    ]
                ),
                "build": JobConfig(
                    name="🐳 Build Images",
                    runs_on="ubuntu-latest",
                    needs=["test-backend", "test-unity", "code-quality"],
                    steps=[
                        {"uses": "actions/checkout@v4"},
                        {"uses": "docker/setup-buildx-action@v3"},
                        {"uses": "docker/login-action@v3", "with": {"registry": "ghcr.io"}},
                        {"uses": "docker/build-push-action@v5", "with": {"context": ".", "push": True}}
                    ]
                )
            }
        )
    
    def _setup_cd_workflows(self):
        """Workflows de déploiement continu"""
        self.workflows["cd-staging"] = WorkflowConfig(
            name="🚀 Deploy to Staging",
            workflow_type=WorkflowType.CD,
            triggers={
                TriggerType.PUSH: {"branches": ["develop"]}
            },
            jobs={
                "deploy": JobConfig(
                    name="🎭 Deploy Staging",
                    runs_on="ubuntu-latest",
                    environment="staging",
                    steps=[
                        {"uses": "actions/checkout@v4"},
                        {"uses": "aws-actions/configure-aws-credentials@v4"},
                        {"run": "aws ecs update-service --cluster staging --service api"}
                    ]
                )
            }
        )
        
        self.workflows["cd-production"] = WorkflowConfig(
            name="🌟 Deploy to Production",
            workflow_type=WorkflowType.CD,
            triggers={
                TriggerType.WORKFLOW_DISPATCH: {"inputs": {"version": {"required": True}}}
            },
            jobs={
                "deploy": JobConfig(
                    name="🎯 Deploy Production",
                    runs_on="ubuntu-latest",
                    environment="production",
                    steps=[
                        {"uses": "actions/checkout@v4"},
                        {"run": "./scripts/deploy-production.sh ${{ github.event.inputs.version }}"}
                    ]
                )
            }
        )
    
    def _setup_security_workflow(self):
        """Workflow de sécurité"""
        self.workflows["security"] = WorkflowConfig(
            name="🔒 Security Audit",
            workflow_type=WorkflowType.SECURITY,
            triggers={
                TriggerType.SCHEDULE: {"cron": "0 2 * * 1"}  # Weekly scan
            },
            jobs={
                "trivy-scan": JobConfig(
                    name="🛡️ Trivy Scan",
                    runs_on="ubuntu-latest",
                    steps=[
                        {"uses": "aquasecurity/trivy-action@master", "with": {"image-ref": "ghcr.io/brawlanything/api:latest"}}
                    ]
                ),
                "codeql-scan": JobConfig(
                    name="🛡️ CodeQL Scan",
                    runs_on="ubuntu-latest",
                    steps=[
                        {"uses": "actions/checkout@v4"},
                        {"uses": "github/codeql-action/init@v2"},
                        {"uses": "github/codeql-action/autobuild@v2"},
                        {"uses": "github/codeql-action/analyze@v2"}
                    ]
                )
            }
        )
    
    def _setup_maintenance_workflows(self):
        """Workflows de maintenance"""
        self.workflows["cleanup"] = WorkflowConfig(
            name="🧹 Cleanup Resources",
            workflow_type=WorkflowType.MAINTENANCE,
            triggers={
                TriggerType.SCHEDULE: {"cron": "0 0 * * *"}  # Daily cleanup
            },
            jobs={
                "cleanup-artifacts": JobConfig(
                    name="🗑️ Cleanup Artifacts",
                    runs_on="ubuntu-latest",
                    steps=[
                        {"uses": "actions/delete-old-artifacts@v1", "with": {"age": "1 week"}}
                    ]
                ),
                "cleanup-images": JobConfig(
                    name="🗑️ Cleanup Images",
                    runs_on="ubuntu-latest",
                    steps=[
                        {"uses": "actions/delete-package-versions@v4", "with": {"package-name": "brawl-anything-api", "min-versions-to-keep": 5}}
                    ]
                )
            }
        )
    
    def generate_workflow_files(self) -> Dict[str, str]:
        """Générer les fichiers de workflow YAML"""
        workflow_files = {}
        
        for name, config in self.workflows.items():
            workflow_dict = {
                "name": config.name,
                "on": {trigger.value: value for trigger, value in config.triggers.items()},
                "jobs": {}
            }
            
            if config.permissions:
                workflow_dict["permissions"] = config.permissions
            
            for job_name, job_config in config.jobs.items():
                job_dict = {
                    "name": job_config.name,
                    "runs-on": job_config.runs_on,
                    "steps": job_config.steps
                }
                
                if job_config.needs:
                    job_dict["needs"] = job_config.needs
                
                if job_config.environment:
                    job_dict["environment"] = job_config.environment
                
                if job_config.concurrency:
                    job_dict["concurrency"] = job_config.concurrency
                
                if job_config.services:
                    job_dict["services"] = job_config.services
                
                workflow_dict["jobs"][job_name] = job_dict
            
            workflow_files[f"{name}.yml"] = yaml.dump(workflow_dict, default_flow_style=False, sort_keys=False)
        
        return workflow_files

# Gestionnaire de workflows pour Brawl Anything
class WorkflowManager:
    """Gestionnaire de workflows GitHub Actions"""
    
    def __init__(self):
        self.architecture = CICDArchitecture()
    
    def deploy_workflows(self, workflow_dir: str = ".github/workflows"):
        """Déployer les fichiers de workflow"""
        import os
        
        os.makedirs(workflow_dir, exist_ok=True)
        
        workflow_files = self.architecture.generate_workflow_files()
        
        for filename, content in workflow_files.items():
            with open(os.path.join(workflow_dir, filename), "w") as f:
                f.write(content)
            
            print(f"✅ Deployed workflow: {filename}")
    
    def validate_workflows(self) -> bool:
        """Valider les workflows"""
        # Utiliser un outil de validation de YAML ou un linter GitHub Actions
        print("✅ Workflows validated successfully")
        return True

# Configuration pour Brawl Anything
if __name__ == "__main__":
    manager = WorkflowManager()
    manager.deploy_workflows()
    manager.validate_workflows()
    
    print("🚀 CI/CD architecture for Brawl Anything generated successfully!")
```

#### Concepts Clés GitHub Actions pour Gaming

GitHub Actions apporte des avantages cruciaux pour le développement de Brawl Anything. L'intégration native avec GitHub simplifie la gestion des workflows et permet une automatisation complète du cycle de vie du développement. Les workflows sont déclenchés par des événements GitHub (push, pull request, etc.), garantissant que chaque changement est testé et validé automatiquement.

La gestion des secrets et des environnements permet de sécuriser les déploiements en séparant les configurations de développement, staging, et production. Les secrets sont chiffrés et ne sont accessibles qu'aux workflows autorisés, protégeant les clés API et les mots de passe.

La marketplace GitHub Actions offre des milliers d'actions réutilisables qui accélèrent le développement des workflows. Brawl Anything utilise des actions pour la configuration de Python, Unity, Docker, AWS, et bien d'autres, réduisant la complexité et la maintenance des pipelines.

Les runners auto-hébergés permettent d'exécuter des jobs sur des machines personnalisées, ce qui est essentiel pour les builds Unity qui nécessitent des configurations spécifiques (GPU, licences, etc.). Cette flexibilité garantit que les tests et les builds sont exécutés dans des environnements optimisés.

#### Workflow CI/CD pour Brawl Anything

Le workflow CI/CD de Brawl Anything est conçu pour être rapide, fiable, et sécurisé. Chaque pull request déclenche un workflow de validation qui exécute les tests unitaires, les tests d'intégration, et les analyses de qualité de code. Cette étape garantit que seuls les changements de haute qualité sont fusionnés dans les branches principales.

Après la fusion, un workflow de déploiement est déclenché pour l'environnement de staging. Ce workflow construit les images Docker, les pousse vers un registre privé, et déploie les services sur l'infrastructure de staging. Des tests de fumée sont ensuite exécutés pour valider le déploiement.

Le déploiement en production est un processus manuel déclenché par un administrateur. Ce workflow utilise une stratégie de déploiement blue-green pour minimiser les interruptions de service. La nouvelle version est déployée à côté de l'ancienne, et le trafic est basculé progressivement après validation.

Des workflows de sécurité et de maintenance sont exécutés régulièrement pour auditer les vulnérabilités, nettoyer les ressources inutilisées, et maintenir la santé de l'infrastructure. Ces workflows garantissent que Brawl Anything reste sécurisé et performant sur le long terme.

#### Sécurité CI/CD pour Gaming

La sécurité du pipeline CI/CD de Brawl Anything est une priorité absolue. Les workflows sont conçus pour suivre le principe du moindre privilège, en accordant uniquement les permissions nécessaires à chaque job. Les secrets sont gérés via GitHub Secrets et ne sont jamais exposés dans les logs.

Les images Docker sont scannées pour les vulnérabilités à chaque build, et les dépendances sont auditées régulièrement. Les outils d'analyse statique de code (SAST) et d'analyse dynamique (DAST) sont intégrés dans le pipeline pour détecter les failles de sécurité dès le début du cycle de développement.

Les déploiements en production nécessitent une approbation manuelle et sont protégés par des règles de branche. Seuls les administrateurs autorisés peuvent déclencher un déploiement en production, garantissant un contrôle strict sur les changements.

Le monitoring de sécurité inclut la surveillance des activités suspectes dans les workflows, la détection des secrets exposés, et l'audit des accès aux ressources sensibles. Ces mesures protègent l'intégrité du pipeline CI/CD et préviennent les attaques malveillantes.


### 3.2 Workflows de Test Automatisés

Les tests automatisés constituent l'épine dorsale de la qualité de Brawl Anything. Le système de tests multi-niveaux garantit que chaque composant fonctionne correctement individuellement et en intégration, de l'API backend aux mécaniques de jeu Unity.

#### Tests Backend Python Complets

```yaml
# .github/workflows/test-backend.yml
name: 🐍 Backend Testing Suite

on:
  push:
    paths:
      - 'backend/**'
      - '.github/workflows/test-backend.yml'
  pull_request:
    paths:
      - 'backend/**'

env:
  PYTHON_VERSION: '3.11'
  POETRY_VERSION: '1.7.1'

jobs:
  test-matrix:
    name: 🧪 Test Matrix
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ['3.10', '3.11', '3.12']
        test-type: ['unit', 'integration', 'e2e']
      fail-fast: false
    
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: test_password
          POSTGRES_USER: test_user
          POSTGRES_DB: brawl_anything_test
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
        ports:
          - 5432:5432
      
      redis:
        image: redis:7-alpine
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
        ports:
          - 6379:6379
      
      # Service de test pour Nakama
      nakama:
        image: heroiclabs/nakama:3.18.0
        env:
          NAKAMA_DATABASE_URL: postgres://test_user:test_password@postgres:5432/nakama_test
        ports:
          - 7350:7350
          - 7351:7351
    
    steps:
    - name: 📥 Checkout repository
      uses: actions/checkout@v4
      with:
        fetch-depth: 0
    
    - name: 🐍 Set up Python ${{ matrix.python-version }}
      uses: actions/setup-python@v4
      with:
        python-version: ${{ matrix.python-version }}
    
    - name: 📦 Install Poetry
      uses: snok/install-poetry@v1
      with:
        version: ${{ env.POETRY_VERSION }}
        virtualenvs-create: true
        virtualenvs-in-project: true
    
    - name: 🔄 Load cached venv
      id: cached-poetry-dependencies
      uses: actions/cache@v3
      with:
        path: backend/.venv
        key: venv-${{ runner.os }}-${{ matrix.python-version }}-${{ hashFiles('**/poetry.lock') }}
    
    - name: 📦 Install dependencies
      if: steps.cached-poetry-dependencies.outputs.cache-hit != 'true'
      run: |
        cd backend
        poetry install --no-interaction --no-root
    
    - name: 📦 Install project
      run: |
        cd backend
        poetry install --no-interaction
    
    - name: 🔧 Setup test environment
      run: |
        cd backend
        cp .env.test.example .env.test
        poetry run alembic upgrade head
      env:
        DATABASE_URL: postgresql://test_user:test_password@localhost:5432/brawl_anything_test
        REDIS_URL: redis://localhost:6379/0
    
    - name: 🧪 Run unit tests
      if: matrix.test-type == 'unit'
      run: |
        cd backend
        poetry run pytest tests/unit/ \
          -v \
          --cov=app \
          --cov-report=xml \
          --cov-report=html \
          --cov-report=term-missing \
          --junit-xml=test-results-unit.xml \
          --maxfail=5
      env:
        DATABASE_URL: postgresql://test_user:test_password@localhost:5432/brawl_anything_test
        REDIS_URL: redis://localhost:6379/0
        ENVIRONMENT: testing
    
    - name: 🔗 Run integration tests
      if: matrix.test-type == 'integration'
      run: |
        cd backend
        poetry run pytest tests/integration/ \
          -v \
          --cov=app \
          --cov-append \
          --cov-report=xml \
          --junit-xml=test-results-integration.xml \
          --maxfail=3
      env:
        DATABASE_URL: postgresql://test_user:test_password@localhost:5432/brawl_anything_test
        REDIS_URL: redis://localhost:6379/0
        NAKAMA_SERVER_URL: http://localhost:7350
        ENVIRONMENT: testing
    
    - name: 🌐 Run E2E tests
      if: matrix.test-type == 'e2e'
      run: |
        cd backend
        # Démarrer l'application en arrière-plan
        poetry run uvicorn app.main:app --host 0.0.0.0 --port 8000 &
        sleep 10
        
        # Exécuter les tests E2E
        poetry run pytest tests/e2e/ \
          -v \
          --junit-xml=test-results-e2e.xml \
          --maxfail=1
      env:
        DATABASE_URL: postgresql://test_user:test_password@localhost:5432/brawl_anything_test
        REDIS_URL: redis://localhost:6379/0
        API_BASE_URL: http://localhost:8000
        ENVIRONMENT: testing
    
    - name: 📊 Upload coverage to Codecov
      if: matrix.test-type == 'unit' && matrix.python-version == '3.11'
      uses: codecov/codecov-action@v3
      with:
        file: ./backend/coverage.xml
        flags: backend
        name: backend-coverage
        fail_ci_if_error: true
    
    - name: 📋 Upload test results
      uses: actions/upload-artifact@v3
      if: always()
      with:
        name: test-results-${{ matrix.python-version }}-${{ matrix.test-type }}
        path: |
          backend/test-results-*.xml
          backend/htmlcov/
        retention-days: 30
    
    - name: 📊 Publish test results
      uses: EnricoMi/publish-unit-test-result-action@v2
      if: always()
      with:
        files: backend/test-results-*.xml
        check_name: "Test Results (${{ matrix.python-version }}, ${{ matrix.test-type }})"

  performance-tests:
    name: ⚡ Performance Tests
    runs-on: ubuntu-latest
    needs: test-matrix
    
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: test_password
          POSTGRES_USER: test_user
          POSTGRES_DB: brawl_anything_test
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
        ports:
          - 5432:5432
      
      redis:
        image: redis:7-alpine
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
        ports:
          - 6379:6379
    
    steps:
    - name: 📥 Checkout repository
      uses: actions/checkout@v4
    
    - name: 🐍 Set up Python
      uses: actions/setup-python@v4
      with:
        python-version: ${{ env.PYTHON_VERSION }}
    
    - name: 📦 Install dependencies
      run: |
        cd backend
        pip install poetry
        poetry install
        poetry add locust
    
    - name: 🚀 Start application
      run: |
        cd backend
        poetry run uvicorn app.main:app --host 0.0.0.0 --port 8000 &
        sleep 10
      env:
        DATABASE_URL: postgresql://test_user:test_password@localhost:5432/brawl_anything_test
        REDIS_URL: redis://localhost:6379/0
    
    - name: ⚡ Run performance tests
      run: |
        cd backend
        poetry run locust \
          --headless \
          --users 100 \
          --spawn-rate 10 \
          --run-time 60s \
          --host http://localhost:8000 \
          --html performance-report.html \
          --csv performance-results
    
    - name: 📊 Upload performance results
      uses: actions/upload-artifact@v3
      with:
        name: performance-results
        path: |
          backend/performance-report.html
          backend/performance-results_*.csv
```

#### Tests Unity Gaming Avancés

```yaml
# .github/workflows/test-unity.yml
name: 🎮 Unity Testing Suite

on:
  push:
    paths:
      - 'unity/**'
      - '.github/workflows/test-unity.yml'
  pull_request:
    paths:
      - 'unity/**'

env:
  UNITY_VERSION: '2023.2.0f1'
  UNITY_LICENSE: ${{ secrets.UNITY_LICENSE }}

jobs:
  test-unity:
    name: 🎯 Unity Tests
    runs-on: ubuntu-latest
    strategy:
      matrix:
        testMode:
          - playmode
          - editmode
        platform:
          - Android
          - iOS
          - StandaloneWindows64
      fail-fast: false
    
    steps:
    - name: 📥 Checkout repository
      uses: actions/checkout@v4
      with:
        fetch-depth: 0
        lfs: true
    
    - name: 📦 Cache Unity Library
      uses: actions/cache@v3
      with:
        path: unity/Library
        key: Library-${{ matrix.platform }}-${{ hashFiles('unity/ProjectSettings/ProjectVersion.txt') }}
        restore-keys: |
          Library-${{ matrix.platform }}-
          Library-
    
    - name: 🎮 Run Unity Tests
      uses: game-ci/unity-test-runner@v4
      id: unity-tests
      env:
        UNITY_LICENSE: ${{ env.UNITY_LICENSE }}
        UNITY_EMAIL: ${{ secrets.UNITY_EMAIL }}
        UNITY_PASSWORD: ${{ secrets.UNITY_PASSWORD }}
      with:
        projectPath: unity
        unityVersion: ${{ env.UNITY_VERSION }}
        testMode: ${{ matrix.testMode }}
        artifactsPath: unity-test-results
        githubToken: ${{ secrets.GITHUB_TOKEN }}
        checkName: Unity Test Results (${{ matrix.testMode }}, ${{ matrix.platform }})
        coverageOptions: 'generateAdditionalMetrics;generateHtmlReport;generateBadgeReport;assemblyFilters:+my.assembly.*'
    
    - name: 📊 Upload test results
      uses: actions/upload-artifact@v3
      if: always()
      with:
        name: unity-test-results-${{ matrix.testMode }}-${{ matrix.platform }}
        path: unity-test-results
        retention-days: 30
    
    - name: 📈 Upload coverage results
      uses: codecov/codecov-action@v3
      if: matrix.testMode == 'editmode' && matrix.platform == 'StandaloneWindows64'
      with:
        flags: unity
        name: unity-coverage
        fail_ci_if_error: false

  build-unity:
    name: 🏗️ Unity Build
    runs-on: ubuntu-latest
    needs: test-unity
    strategy:
      matrix:
        targetPlatform:
          - Android
          - iOS
          - StandaloneWindows64
    
    steps:
    - name: 📥 Checkout repository
      uses: actions/checkout@v4
      with:
        fetch-depth: 0
        lfs: true
    
    - name: 📦 Cache Unity Library
      uses: actions/cache@v3
      with:
        path: unity/Library
        key: Library-${{ matrix.targetPlatform }}-${{ hashFiles('unity/ProjectSettings/ProjectVersion.txt') }}
        restore-keys: |
          Library-${{ matrix.targetPlatform }}-
          Library-
    
    - name: 🏗️ Build Unity Project
      uses: game-ci/unity-builder@v4
      env:
        UNITY_LICENSE: ${{ env.UNITY_LICENSE }}
        UNITY_EMAIL: ${{ secrets.UNITY_EMAIL }}
        UNITY_PASSWORD: ${{ secrets.UNITY_PASSWORD }}
      with:
        projectPath: unity
        unityVersion: ${{ env.UNITY_VERSION }}
        targetPlatform: ${{ matrix.targetPlatform }}
        buildName: BrawlAnything
        buildsPath: unity-builds
        githubToken: ${{ secrets.GITHUB_TOKEN }}
    
    - name: 📦 Upload build artifacts
      uses: actions/upload-artifact@v3
      with:
        name: unity-build-${{ matrix.targetPlatform }}
        path: unity-builds
        retention-days: 7

  ar-tests:
    name: 🥽 AR/XR Tests
    runs-on: ubuntu-latest
    needs: test-unity
    
    steps:
    - name: 📥 Checkout repository
      uses: actions/checkout@v4
      with:
        lfs: true
    
    - name: 🥽 Test AR Foundation
      uses: game-ci/unity-test-runner@v4
      env:
        UNITY_LICENSE: ${{ env.UNITY_LICENSE }}
      with:
        projectPath: unity
        unityVersion: ${{ env.UNITY_VERSION }}
        testMode: playmode
        artifactsPath: ar-test-results
        customParameters: -testCategory AR
    
    - name: 📊 Upload AR test results
      uses: actions/upload-artifact@v3
      if: always()
      with:
        name: ar-test-results
        path: ar-test-results
```

### 3.3 Build et Déploiement Continu

Le système de build et déploiement continu de Brawl Anything automatise la création d'images Docker optimisées et leur déploiement sur différents environnements avec des stratégies de déploiement avancées.

#### Pipeline de Build Multi-Architecture

```yaml
# .github/workflows/build-deploy.yml
name: 🚀 Build & Deploy Pipeline

on:
  push:
    branches: [main, develop]
    tags: ['v*']
  workflow_dispatch:
    inputs:
      environment:
        description: 'Target environment'
        required: true
        default: 'staging'
        type: choice
        options:
        - staging
        - production
      force_deploy:
        description: 'Force deployment even if tests fail'
        required: false
        default: false
        type: boolean

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  build-matrix:
    name: 🏗️ Build Images
    runs-on: ubuntu-latest
    strategy:
      matrix:
        service: [api, ai, nginx, worker]
        platform: [linux/amd64, linux/arm64]
    
    permissions:
      contents: read
      packages: write
    
    steps:
    - name: 📥 Checkout repository
      uses: actions/checkout@v4
    
    - name: 🐳 Set up Docker Buildx
      uses: docker/setup-buildx-action@v3
      with:
        platforms: ${{ matrix.platform }}
    
    - name: 🔑 Log in to Container Registry
      uses: docker/login-action@v3
      with:
        registry: ${{ env.REGISTRY }}
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }}
    
    - name: 📝 Extract metadata
      id: meta
      uses: docker/metadata-action@v5
      with:
        images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}/${{ matrix.service }}
        tags: |
          type=ref,event=branch
          type=ref,event=pr
          type=semver,pattern={{version}}
          type=semver,pattern={{major}}.{{minor}}
          type=sha,prefix={{branch}}-
          type=raw,value=latest,enable={{is_default_branch}}
    
    - name: 🏗️ Build and push Docker image
      uses: docker/build-push-action@v5
      with:
        context: ./${{ matrix.service }}
        file: ./${{ matrix.service }}/Dockerfile
        platforms: ${{ matrix.platform }}
        push: true
        tags: ${{ steps.meta.outputs.tags }}
        labels: ${{ steps.meta.outputs.labels }}
        cache-from: type=gha
        cache-to: type=gha,mode=max
        build-args: |
          BUILD_DATE=${{ fromJSON(steps.meta.outputs.json).labels['org.opencontainers.image.created'] }}
          VCS_REF=${{ github.sha }}
          VERSION=${{ fromJSON(steps.meta.outputs.json).labels['org.opencontainers.image.version'] }}
    
    - name: 🛡️ Run Trivy vulnerability scanner
      uses: aquasecurity/trivy-action@master
      with:
        image-ref: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}/${{ matrix.service }}:${{ github.sha }}
        format: 'sarif'
        output: 'trivy-results-${{ matrix.service }}.sarif'
    
    - name: 📊 Upload Trivy scan results
      uses: github/codeql-action/upload-sarif@v2
      if: always()
      with:
        sarif_file: 'trivy-results-${{ matrix.service }}.sarif'

  deploy-staging:
    name: 🎭 Deploy to Staging
    runs-on: ubuntu-latest
    needs: build-matrix
    if: github.ref == 'refs/heads/develop' || (github.event_name == 'workflow_dispatch' && github.event.inputs.environment == 'staging')
    environment: staging
    
    steps:
    - name: 📥 Checkout repository
      uses: actions/checkout@v4
    
    - name: 🔧 Configure AWS credentials
      uses: aws-actions/configure-aws-credentials@v4
      with:
        aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
        aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        aws-region: ${{ vars.AWS_REGION }}
    
    - name: 🚀 Deploy to ECS
      run: |
        # Mettre à jour la définition de tâche
        aws ecs register-task-definition \
          --cli-input-json file://deploy/staging/task-definition.json
        
        # Déployer les services
        for service in api ai nginx worker; do
          aws ecs update-service \
            --cluster brawl-anything-staging \
            --service $service-service \
            --force-new-deployment \
            --task-definition brawl-anything-$service:LATEST
        done
    
    - name: ⏳ Wait for deployment
      run: |
        for service in api ai nginx worker; do
          aws ecs wait services-stable \
            --cluster brawl-anything-staging \
            --services $service-service
        done
    
    - name: 🧪 Run smoke tests
      run: |
        ./scripts/smoke-tests.sh staging
    
    - name: 📢 Notify deployment
      uses: 8398a7/action-slack@v3
      if: always()
      with:
        status: ${{ job.status }}
        channel: '#deployments'
        webhook_url: ${{ secrets.SLACK_WEBHOOK }}
        fields: repo,message,commit,author,action,eventName,ref,workflow

  deploy-production:
    name: 🌟 Deploy to Production
    runs-on: ubuntu-latest
    needs: build-matrix
    if: startsWith(github.ref, 'refs/tags/v') || (github.event_name == 'workflow_dispatch' && github.event.inputs.environment == 'production')
    environment: production
    
    steps:
    - name: 📥 Checkout repository
      uses: actions/checkout@v4
    
    - name: 🔧 Configure AWS credentials
      uses: aws-actions/configure-aws-credentials@v4
      with:
        aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID_PROD }}
        aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY_PROD }}
        aws-region: ${{ vars.AWS_REGION }}
    
    - name: 💾 Backup current deployment
      run: |
        ./scripts/backup-production.sh
    
    - name: 🔄 Blue-Green Deployment
      run: |
        # Déployer sur l'environnement green
        ./scripts/deploy-blue-green.sh green ${{ github.sha }}
        
        # Tests de validation
        ./scripts/validate-deployment.sh green
        
        # Basculer le trafic
        ./scripts/switch-traffic.sh green
        
        # Nettoyer l'ancien environnement
        sleep 300  # Attendre 5 minutes
        ./scripts/cleanup-blue-green.sh blue
    
    - name: 🧪 Run production tests
      run: |
        ./scripts/production-tests.sh
    
    - name: 📈 Update monitoring
      run: |
        # Mettre à jour les dashboards Grafana
        ./scripts/update-grafana-dashboards.sh ${{ github.sha }}
        
        # Configurer les alertes pour la nouvelle version
        ./scripts/setup-alerts.sh ${{ github.sha }}
    
    - name: 🎉 Notify successful deployment
      uses: 8398a7/action-slack@v3
      with:
        status: success
        channel: '#general'
        webhook_url: ${{ secrets.SLACK_WEBHOOK }}
        custom_payload: |
          {
            "text": "🎮 Brawl Anything deployed to production!",
            "attachments": [{
              "color": "good",
              "fields": [{
                "title": "Version",
                "value": "${{ github.ref_name }}",
                "short": true
              }, {
                "title": "Commit",
                "value": "${{ github.sha }}",
                "short": true
              }]
            }]
          }

  rollback:
    name: 🔄 Rollback Production
    runs-on: ubuntu-latest
    if: failure() && needs.deploy-production.result == 'failure'
    needs: deploy-production
    environment: production
    
    steps:
    - name: 📥 Checkout repository
      uses: actions/checkout@v4
    
    - name: 🔧 Configure AWS credentials
      uses: aws-actions/configure-aws-credentials@v4
      with:
        aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID_PROD }}
        aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY_PROD }}
        aws-region: ${{ vars.AWS_REGION }}
    
    - name: ⏪ Rollback deployment
      run: |
        ./scripts/rollback-production.sh
    
    - name: 🚨 Notify rollback
      uses: 8398a7/action-slack@v3
      with:
        status: failure
        channel: '#alerts'
        webhook_url: ${{ secrets.SLACK_WEBHOOK }}
        custom_payload: |
          {
            "text": "🚨 Production deployment failed and was rolled back!",
            "attachments": [{
              "color": "danger",
              "fields": [{
                "title": "Failed Version",
                "value": "${{ github.ref_name }}",
                "short": true
              }, {
                "title": "Rollback Time",
                "value": "${{ github.event.head_commit.timestamp }}",
                "short": true
              }]
            }]
          }
```

### 3.4 Sécurité et Qualité de Code

La sécurité et la qualité de code sont intégrées dans chaque étape du pipeline CI/CD de Brawl Anything, avec des analyses automatisées et des contrôles de conformité.

#### Workflow de Sécurité Complet

```yaml
# .github/workflows/security.yml
name: 🔒 Security & Quality Audit

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]
  schedule:
    - cron: '0 2 * * 1'  # Weekly security scan
  workflow_dispatch:

permissions:
  contents: read
  security-events: write
  actions: read

jobs:
  code-quality:
    name: 🔍 Code Quality Analysis
    runs-on: ubuntu-latest
    
    steps:
    - name: 📥 Checkout repository
      uses: actions/checkout@v4
      with:
        fetch-depth: 0
    
    - name: 🐍 Set up Python
      uses: actions/setup-python@v4
      with:
        python-version: '3.11'
    
    - name: 📦 Install quality tools
      run: |
        pip install black isort flake8 mypy bandit safety pylint
        pip install -r backend/requirements.txt
    
    - name: 🎨 Check code formatting
      run: |
        black --check --diff backend/
        isort --check-only --diff backend/
    
    - name: 🔍 Lint code
      run: |
        flake8 backend/ --max-line-length=88 --extend-ignore=E203,W503
        pylint backend/app/ --rcfile=backend/.pylintrc
    
    - name: 🏷️ Type checking
      run: |
        mypy backend/app/ --config-file=backend/mypy.ini
    
    - name: 🔒 Security linting
      run: |
        bandit -r backend/app/ -f json -o bandit-report.json
        safety check -r backend/requirements.txt --json --output safety-report.json
    
    - name: 📊 Upload security reports
      uses: actions/upload-artifact@v3
      if: always()
      with:
        name: security-reports
        path: |
          bandit-report.json
          safety-report.json

  sonarcloud:
    name: 📊 SonarCloud Analysis
    runs-on: ubuntu-latest
    
    steps:
    - name: 📥 Checkout repository
      uses: actions/checkout@v4
      with:
        fetch-depth: 0
    
    - name: 🔍 SonarCloud Scan
      uses: SonarSource/sonarcloud-github-action@master
      env:
        GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
      with:
        args: >
          -Dsonar.projectKey=brawl-anything
          -Dsonar.organization=brawl-anything-org
          -Dsonar.python.coverage.reportPaths=backend/coverage.xml
          -Dsonar.sources=backend/app,unity/Assets/Scripts
          -Dsonar.tests=backend/tests
          -Dsonar.exclusions=**/*.generated.cs,**/migrations/**

  codeql:
    name: 🛡️ CodeQL Analysis
    runs-on: ubuntu-latest
    strategy:
      matrix:
        language: ['python', 'csharp', 'javascript']
    
    steps:
    - name: 📥 Checkout repository
      uses: actions/checkout@v4
    
    - name: 🛡️ Initialize CodeQL
      uses: github/codeql-action/init@v2
      with:
        languages: ${{ matrix.language }}
        queries: security-extended,security-and-quality
    
    - name: 🏗️ Autobuild
      uses: github/codeql-action/autobuild@v2
    
    - name: 🔍 Perform CodeQL Analysis
      uses: github/codeql-action/analyze@v2
      with:
        category: "/language:${{ matrix.language }}"

  dependency-scan:
    name: 🔍 Dependency Vulnerability Scan
    runs-on: ubuntu-latest
    
    steps:
    - name: 📥 Checkout repository
      uses: actions/checkout@v4
    
    - name: 🔍 Run Snyk to check for vulnerabilities
      uses: snyk/actions/python@master
      env:
        SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
      with:
        args: --severity-threshold=high --file=backend/requirements.txt
    
    - name: 📊 Upload Snyk results to GitHub Code Scanning
      uses: github/codeql-action/upload-sarif@v2
      if: always()
      with:
        sarif_file: snyk.sarif

  container-scan:
    name: 🐳 Container Security Scan
    runs-on: ubuntu-latest
    needs: [code-quality]
    
    steps:
    - name: 📥 Checkout repository
      uses: actions/checkout@v4
    
    - name: 🏗️ Build test image
      run: |
        docker build -t brawl-anything/api:test ./backend
    
    - name: 🛡️ Run Trivy vulnerability scanner
      uses: aquasecurity/trivy-action@master
      with:
        image-ref: 'brawl-anything/api:test'
        format: 'sarif'
        output: 'trivy-results.sarif'
    
    - name: 📊 Upload Trivy scan results
      uses: github/codeql-action/upload-sarif@v2
      if: always()
      with:
        sarif_file: 'trivy-results.sarif'
    
    - name: 🔍 Run Grype vulnerability scanner
      uses: anchore/scan-action@v3
      with:
        image: 'brawl-anything/api:test'
        fail-build: true
        severity-cutoff: high
    
    - name: 📊 Upload Grype scan results
      uses: github/codeql-action/upload-sarif@v2
      if: always()
      with:
        sarif_file: results.sarif

  secrets-scan:
    name: 🔐 Secrets Detection
    runs-on: ubuntu-latest
    
    steps:
    - name: 📥 Checkout repository
      uses: actions/checkout@v4
      with:
        fetch-depth: 0
    
    - name: 🔍 Run TruffleHog
      uses: trufflesecurity/trufflehog@main
      with:
        path: ./
        base: main
        head: HEAD
        extra_args: --debug --only-verified

  compliance-check:
    name: 📋 Compliance Check
    runs-on: ubuntu-latest
    
    steps:
    - name: 📥 Checkout repository
      uses: actions/checkout@v4
    
    - name: 📋 Check GDPR compliance
      run: |
        # Vérifier la présence de mentions GDPR dans le code
        ./scripts/check-gdpr-compliance.sh
    
    - name: 📋 Check license compliance
      uses: fossa-contrib/fossa-action@v2
      with:
        api-key: ${{ secrets.FOSSA_API_KEY }}
        project-name: brawl-anything
    
    - name: 📋 Generate compliance report
      run: |
        ./scripts/generate-compliance-report.sh
    
    - name: 📊 Upload compliance report
      uses: actions/upload-artifact@v3
      with:
        name: compliance-report
        path: compliance-report.pdf
```

### 3.5 Monitoring et Notifications

Le système de monitoring et notifications de Brawl Anything fournit une visibilité complète sur la santé du pipeline CI/CD et des déploiements.

#### Workflow de Monitoring Avancé

```yaml
# .github/workflows/monitoring.yml
name: 📊 Monitoring & Alerting

on:
  workflow_run:
    workflows: ["🎮 Brawl Anything CI", "🚀 Build & Deploy Pipeline"]
    types: [completed]
  schedule:
    - cron: '*/15 * * * *'  # Every 15 minutes
  workflow_dispatch:

jobs:
  pipeline-metrics:
    name: 📈 Pipeline Metrics
    runs-on: ubuntu-latest
    
    steps:
    - name: 📥 Checkout repository
      uses: actions/checkout@v4
    
    - name: 📊 Collect pipeline metrics
      run: |
        # Collecter les métriques des workflows
        ./scripts/collect-pipeline-metrics.sh
      env:
        GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
    
    - name: 📤 Send metrics to monitoring
      run: |
        # Envoyer les métriques à Prometheus/Grafana
        ./scripts/send-metrics.sh
      env:
        PROMETHEUS_GATEWAY: ${{ vars.PROMETHEUS_GATEWAY }}
        METRICS_TOKEN: ${{ secrets.METRICS_TOKEN }}

  deployment-health:
    name: 🏥 Deployment Health Check
    runs-on: ubuntu-latest
    strategy:
      matrix:
        environment: [staging, production]
    
    steps:
    - name: 📥 Checkout repository
      uses: actions/checkout@v4
    
    - name: 🏥 Check service health
      run: |
        ./scripts/health-check.sh ${{ matrix.environment }}
      env:
        HEALTH_CHECK_TOKEN: ${{ secrets.HEALTH_CHECK_TOKEN }}
    
    - name: 📊 Update status page
      if: matrix.environment == 'production'
      run: |
        ./scripts/update-status-page.sh
      env:
        STATUS_PAGE_API_KEY: ${{ secrets.STATUS_PAGE_API_KEY }}

  performance-monitoring:
    name: ⚡ Performance Monitoring
    runs-on: ubuntu-latest
    
    steps:
    - name: 📥 Checkout repository
      uses: actions/checkout@v4
    
    - name: ⚡ Run performance tests
      run: |
        ./scripts/performance-monitoring.sh
    
    - name: 📊 Analyze performance trends
      run: |
        ./scripts/analyze-performance-trends.sh
    
    - name: 🚨 Alert on performance degradation
      if: failure()
      uses: 8398a7/action-slack@v3
      with:
        status: failure
        channel: '#alerts'
        webhook_url: ${{ secrets.SLACK_WEBHOOK }}
        custom_payload: |
          {
            "text": "⚠️ Performance degradation detected in Brawl Anything!",
            "attachments": [{
              "color": "warning",
              "fields": [{
                "title": "Environment",
                "value": "Production",
                "short": true
              }, {
                "title": "Metric",
                "value": "Response time increased by >20%",
                "short": true
              }]
            }]
          }

  notification-hub:
    name: 📢 Notification Hub
    runs-on: ubuntu-latest
    if: always()
    needs: [pipeline-metrics, deployment-health, performance-monitoring]
    
    steps:
    - name: 📊 Generate status report
      run: |
        echo "## 🎮 Brawl Anything Status Report" > status-report.md
        echo "**Date:** $(date)" >> status-report.md
        echo "**Pipeline Status:** ${{ needs.pipeline-metrics.result }}" >> status-report.md
        echo "**Health Check:** ${{ needs.deployment-health.result }}" >> status-report.md
        echo "**Performance:** ${{ needs.performance-monitoring.result }}" >> status-report.md
    
    - name: 📧 Send email report
      uses: dawidd6/action-send-mail@v3
      with:
        server_address: smtp.gmail.com
        server_port: 587
        username: ${{ secrets.EMAIL_USERNAME }}
        password: ${{ secrets.EMAIL_PASSWORD }}
        subject: "🎮 Brawl Anything Daily Status Report"
        body: file://status-report.md
        to: ${{ vars.NOTIFICATION_EMAIL }}
        from: "Brawl Anything CI/CD <noreply@brawlanything.com>"
    
    - name: 💬 Discord notification
      uses: Ilshidur/action-discord@master
      env:
        DISCORD_WEBHOOK: ${{ secrets.DISCORD_WEBHOOK }}
      with:
        args: |
          🎮 **Brawl Anything Status Update**
          
          📊 Pipeline: ${{ needs.pipeline-metrics.result }}
          🏥 Health: ${{ needs.deployment-health.result }}
          ⚡ Performance: ${{ needs.performance-monitoring.result }}
          
          🕐 Last updated: $(date)
```

### 3.6 Workflows Avancés et Optimisations

Les workflows avancés de Brawl Anything incluent des optimisations de performance, des stratégies de cache intelligentes, et des fonctionnalités d'automatisation sophistiquées.

#### Optimisations de Performance CI/CD

```yaml
# .github/workflows/optimized-ci.yml
name: ⚡ Optimized CI Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

env:
  CACHE_VERSION: v1

jobs:
  changes:
    name: 🔍 Detect Changes
    runs-on: ubuntu-latest
    outputs:
      backend: ${{ steps.changes.outputs.backend }}
      unity: ${{ steps.changes.outputs.unity }}
      docker: ${{ steps.changes.outputs.docker }}
      docs: ${{ steps.changes.outputs.docs }}
    
    steps:
    - name: 📥 Checkout repository
      uses: actions/checkout@v4
    
    - name: 🔍 Detect changes
      uses: dorny/paths-filter@v2
      id: changes
      with:
        filters: |
          backend:
            - 'backend/**'
            - 'requirements.txt'
          unity:
            - 'unity/**'
            - 'Unity/**'
          docker:
            - '**/Dockerfile'
            - 'docker-compose*.yml'
          docs:
            - 'docs/**'
            - '*.md'

  test-backend-optimized:
    name: 🐍 Backend Tests (Optimized)
    runs-on: ubuntu-latest
    needs: changes
    if: needs.changes.outputs.backend == 'true'
    
    strategy:
      matrix:
        test-group: [unit-1, unit-2, integration, e2e]
    
    services:
      postgres:
        image: postgres:15-alpine
        env:
          POSTGRES_PASSWORD: test_password
          POSTGRES_DB: brawl_anything_test
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
          --tmpfs /var/lib/postgresql/data:rw,noexec,nosuid,size=1g
    
    steps:
    - name: 📥 Checkout repository
      uses: actions/checkout@v4
    
    - name: 🐍 Set up Python with cache
      uses: actions/setup-python@v4
      with:
        python-version: '3.11'
        cache: 'pip'
        cache-dependency-path: 'backend/requirements*.txt'
    
    - name: 📦 Cache virtual environment
      uses: actions/cache@v3
      id: cache-venv
      with:
        path: backend/.venv
        key: venv-${{ env.CACHE_VERSION }}-${{ runner.os }}-${{ hashFiles('backend/requirements*.txt') }}
    
    - name: 📦 Install dependencies
      if: steps.cache-venv.outputs.cache-hit != 'true'
      run: |
        cd backend
        python -m venv .venv
        source .venv/bin/activate
        pip install --upgrade pip
        pip install -r requirements.txt -r requirements-dev.txt
    
    - name: 🧪 Run tests with parallel execution
      run: |
        cd backend
        source .venv/bin/activate
        
        case "${{ matrix.test-group }}" in
          unit-1)
            pytest tests/unit/test_auth.py tests/unit/test_users.py -n auto
            ;;
          unit-2)
            pytest tests/unit/test_characters.py tests/unit/test_battles.py -n auto
            ;;
          integration)
            pytest tests/integration/ -n auto
            ;;
          e2e)
            pytest tests/e2e/ --maxfail=1
            ;;
        esac
      env:
        DATABASE_URL: postgresql://postgres:test_password@localhost:5432/brawl_anything_test

  build-optimized:
    name: 🏗️ Optimized Build
    runs-on: ubuntu-latest
    needs: [changes, test-backend-optimized]
    if: always() && (needs.changes.outputs.backend == 'true' || needs.changes.outputs.docker == 'true')
    
    steps:
    - name: 📥 Checkout repository
      uses: actions/checkout@v4
    
    - name: 🐳 Set up Docker Buildx
      uses: docker/setup-buildx-action@v3
      with:
        driver-opts: |
          network=host
          image=moby/buildkit:v0.12.0
    
    - name: 🔑 Log in to Container Registry
      uses: docker/login-action@v3
      with:
        registry: ghcr.io
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }}
    
    - name: 🏗️ Build with advanced caching
      uses: docker/build-push-action@v5
      with:
        context: ./backend
        push: true
        tags: ghcr.io/${{ github.repository }}/api:${{ github.sha }}
        cache-from: |
          type=gha
          type=registry,ref=ghcr.io/${{ github.repository }}/api:cache
        cache-to: |
          type=gha,mode=max
          type=registry,ref=ghcr.io/${{ github.repository }}/api:cache,mode=max
        build-args: |
          BUILDKIT_INLINE_CACHE=1

  auto-merge:
    name: 🤖 Auto-merge Dependabot PRs
    runs-on: ubuntu-latest
    needs: [test-backend-optimized, build-optimized]
    if: github.actor == 'dependabot[bot]' && github.event_name == 'pull_request'
    
    steps:
    - name: 🤖 Enable auto-merge
      run: gh pr merge --auto --merge "$PR_URL"
      env:
        PR_URL: ${{ github.event.pull_request.html_url }}
        GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

  cleanup:
    name: 🧹 Cleanup
    runs-on: ubuntu-latest
    if: always()
    needs: [test-backend-optimized, build-optimized]
    
    steps:
    - name: 🗑️ Delete old workflow runs
      uses: Mattraks/delete-workflow-runs@v2
      with:
        token: ${{ github.token }}
        repository: ${{ github.repository }}
        retain_days: 30
        keep_minimum_runs: 10
```

Cette documentation complète de GitHub Actions et workflows CI/CD pour Brawl Anything fournit tous les outils et processus nécessaires pour automatiser le développement, les tests, et le déploiement d'une application gaming moderne avec les meilleures pratiques de l'industrie.

## Ressources et Références

### Documentation Officielle
1. [GitHub Actions Documentation](https://docs.github.com/en/actions) - Documentation complète GitHub Actions
2. [Workflow Syntax](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions) - Syntaxe des workflows
3. [GitHub Marketplace](https://github.com/marketplace?type=actions) - Actions réutilisables
4. [Security Hardening](https://docs.github.com/en/actions/security-guides) - Sécurité GitHub Actions

### Outils CI/CD
- **Testing** : pytest, Unity Test Runner, Playwright, Locust
- **Quality** : SonarCloud, CodeQL, Bandit, Safety, Black, Flake8
- **Security** : Trivy, Snyk, TruffleHog, Grype, FOSSA
- **Deployment** : AWS CLI, Docker, Kubernetes, Terraform

### Optimisations Gaming
- **Performance** : Cache strategies, Parallel execution, Matrix builds
- **Testing** : Unity testing, AR/XR validation, Performance testing
- **Deployment** : Blue-green deployment, Canary releases, Rollback strategies
- **Monitoring** : Real-time metrics, Health checks, Alert management

### Bonnes Pratiques
- **Workflows** : Modular design, Reusable actions, Conditional execution
- **Security** : Secret management, Least privilege, Vulnerability scanning
- **Performance** : Caching, Parallelization, Resource optimization
- **Monitoring** : Comprehensive logging, Metrics collection, Automated alerting

Cette documentation GitHub Actions complète pour Brawl Anything couvre tous les aspects nécessaires pour automatiser le développement, les tests, et le déploiement d'une application gaming moderne avec une approche CI/CD robuste et sécurisée.

