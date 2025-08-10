# 🚀 Guide de Démarrage Rapide - Brawl Anything

**Durée:** 2-3 heures  
**Niveau:** Tous niveaux  
**Objectif:** Mettre en place l'environnement complet et créer votre première application Brawl Anything

## 🎯 Objectif

Ce guide vous permet de démarrer rapidement avec Brawl Anything en configurant l'environnement de développement complet et en créant une application fonctionnelle en quelques heures.

## ⚡ Installation Express

### 1. Prérequis Système (10 minutes)

```bash
# Vérifier les versions requises
python --version  # 3.11+
node --version    # 18+
git --version     # 2.30+
docker --version  # 20.10+
```

### 2. Installation Unity (15 minutes)

1. **Télécharger Unity Hub** : [unity.com/download](https://unity.com/download)
2. **Installer Unity 2023.2.0f1** via Unity Hub
3. **Modules requis** : Android Build Support, iOS Build Support

### 3. Configuration Python (10 minutes)

```bash
# Installer Poetry (gestionnaire de dépendances)
curl -sSL https://install.python-poetry.org | python3 -

# Vérifier l'installation
poetry --version
```

### 4. Configuration Docker (10 minutes)

1. **Télécharger Docker Desktop** : [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop/)
2. **Démarrer Docker Desktop**
3. **Vérifier** : `docker run hello-world`

## 🏗️ Projet de Démarrage (60 minutes)

### Étape 1: Cloner le Template (5 minutes)

```bash
# Cloner le repository template
git clone https://github.com/brawl-anything/template.git brawl-anything-quickstart
cd brawl-anything-quickstart

# Structure du projet
brawl-anything-quickstart/
├── unity/                 # Projet Unity
├── backend/              # API Python
├── docker-compose.yml    # Services locaux
├── .github/workflows/    # CI/CD
└── docs/                # Documentation
```

### Étape 2: Configuration Backend (20 minutes)

```bash
# Aller dans le dossier backend
cd backend

# Installer les dépendances
poetry install

# Configurer l'environnement
cp .env.example .env

# Démarrer les services de développement
docker-compose up -d postgres redis

# Appliquer les migrations
poetry run alembic upgrade head

# Démarrer l'API
poetry run uvicorn app.main:app --reload
```

**✅ Test** : Ouvrir [http://localhost:8000/docs](http://localhost:8000/docs) pour voir l'API

### Étape 3: Configuration Unity (25 minutes)

```bash
# Retourner au dossier racine
cd ..

# Ouvrir Unity Hub et ajouter le projet
# Chemin: ./unity/
```

**Dans Unity :**
1. **Ouvrir le projet** `./unity/`
2. **Importer les packages** (Firebase, Nakama, AR Foundation)
3. **Configurer Firebase** :
   - Créer un projet Firebase
   - Télécharger `google-services.json`
   - Placer dans `Assets/StreamingAssets/`
4. **Build et Run** sur votre appareil

### Étape 4: Test Complet (10 minutes)

```bash
# Démarrer tous les services
docker-compose up -d

# Vérifier les services
curl http://localhost:8000/health    # API Backend
curl http://localhost:3000           # Grafana (monitoring)
curl http://localhost:9090           # Prometheus (métriques)
```

**✅ Validation** : Tous les services répondent correctement

## 🎮 Premier Combat Brawl Anything (30 minutes)

### 1. Créer un Personnage (10 minutes)

**Dans Unity :**
```csharp
// Exemple de création de personnage
var characterData = new CharacterData
{
    Name = "Mon Premier Guerrier",
    Type = CharacterType.Warrior,
    Level = 1
};

await CharacterService.CreateCharacter(characterData);
```

**Via API :**
```bash
curl -X POST http://localhost:8000/api/v1/characters \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Mon Premier Guerrier",
    "type": "warrior",
    "level": 1
  }'
```

### 2. Lancer un Combat (10 minutes)

**Dans Unity :**
```csharp
// Démarrer un combat
var battle = await BattleService.StartBattle(
    playerId: "player1",
    characterId: "char1",
    opponentId: "char2"
);
```

### 3. Mode AR (10 minutes)

**Dans Unity :**
1. **Activer AR** dans la scène
2. **Scanner l'environnement** pour détecter les plans
3. **Placer l'arène** de combat
4. **Lancer le combat** en réalité augmentée

## 🔧 Configuration Avancée (45 minutes)

### Firebase Setup Complet (15 minutes)

```bash
# Installer Firebase CLI
npm install -g firebase-tools

# Se connecter à Firebase
firebase login

# Initialiser le projet
firebase init

# Configurer les services
firebase use --add your-project-id
```

**Services à activer :**
- Authentication (Google, Email)
- Firestore Database
- Cloud Storage
- Cloud Functions

### Nakama Setup (15 minutes)

```bash
# Démarrer Nakama avec Docker
docker run --name nakama-postgres -e POSTGRES_PASSWORD=localdb -d postgres:12.2-alpine

docker run --name nakama \
  --link nakama-postgres:db \
  -p 7349:7349 -p 7350:7350 -p 7351:7351 \
  heroiclabs/nakama:3.18.0 \
  --database.address postgres:localdb@db:5432/postgres
```

**Configuration Unity :**
```csharp
// Connexion Nakama
var client = new Client("http", "localhost", 7350, "defaultkey");
var session = await client.AuthenticateDeviceAsync(SystemInfo.deviceUniqueIdentifier);
```

### CI/CD Setup (15 minutes)

```yaml
# .github/workflows/quickstart.yml
name: 🚀 Quickstart CI/CD

on:
  push:
    branches: [main]

jobs:
  test-and-deploy:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    
    - name: 🐍 Setup Python
      uses: actions/setup-python@v4
      with:
        python-version: '3.11'
    
    - name: 🧪 Run tests
      run: |
        cd backend
        poetry install
        poetry run pytest
    
    - name: 🐳 Build Docker
      run: |
        docker build -t brawl-anything:latest ./backend
    
    - name: 🚀 Deploy
      run: |
        echo "Deployment successful!"
```

## 📊 Monitoring et Debug (15 minutes)

### Grafana Dashboards

1. **Ouvrir Grafana** : [http://localhost:3000](http://localhost:3000)
2. **Login** : admin/admin
3. **Importer dashboards** :
   - API Performance
   - Unity Metrics
   - System Health

### Logs et Debug

```bash
# Logs API
docker-compose logs -f api

# Logs base de données
docker-compose logs -f postgres

# Métriques Prometheus
curl http://localhost:9090/metrics
```

## 🎯 Prochaines Étapes

### Apprentissage Approfondi
1. **[Module Unity/C#](./01-Unity-CSharp/)** - Maîtriser le développement gaming
2. **[Module Python](./02-Python-Backend/)** - Backend robuste et scalable
3. **[Module DevOps](./03-Docker-GitHub/)** - Déploiement et maintenance

### Projets Pratiques
1. **Personnaliser l'interface** Unity avec votre design
2. **Ajouter de nouvelles mécaniques** de combat
3. **Intégrer l'IA** pour la génération de personnages
4. **Déployer en production** sur AWS/GCP

### Communauté
- **Discord** : [discord.gg/brawlanything](https://discord.gg/brawlanything)
- **GitHub** : [github.com/brawl-anything](https://github.com/brawl-anything)
- **Documentation** : [docs.brawlanything.com](https://docs.brawlanything.com)

## 🆘 Dépannage Rapide

### Problèmes Courants

**Unity ne démarre pas :**
```bash
# Vérifier la licence Unity
Unity -batchmode -quit -logFile -

# Réinstaller Unity Hub
```

**API ne répond pas :**
```bash
# Vérifier les services
docker-compose ps

# Redémarrer les services
docker-compose restart
```

**Firebase erreur de configuration :**
```bash
# Vérifier le fichier de configuration
ls -la unity/Assets/StreamingAssets/google-services.json

# Reconfigurer Firebase
firebase init
```

### Support

- **Documentation complète** : [README.md](./README.md)
- **Issues GitHub** : Créer une issue pour les bugs
- **Discord Support** : Canal #support pour l'aide communautaire

---

**🎉 Félicitations !** Vous avez maintenant un environnement Brawl Anything complet et fonctionnel. Prêt à créer des expériences gaming extraordinaires !

**[📚 Documentation Complète](./README.md) | [🎮 Module Unity](./01-Unity-CSharp/) | [🐍 Module Python](./02-Python-Backend/) | [🐳 Module DevOps](./03-Docker-GitHub/)**

