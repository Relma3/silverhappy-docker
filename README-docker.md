# Silver Happy — Documentation Docker

## Présentation du projet

Silver Happy est une application web de mise en relation entre seniors et prestataires de services à domicile.
Elle est composée de plusieurs services conteneurisés orchestrés avec Docker Compose.

---

## Architecture des services

```
┌─────────────────────────────────────────────────────────┐
│                   Réseau : silverhappy_net              │
│                                                         │
│  ┌──────────────┐    ┌──────────────┐                  │
│  │  web         │    │  go-api      │                  │
│  │  PHP/Apache  │───▶│  Go 1.22     │                  │
│  │  Port 80     │    │  Port 8080   │                  │
│  └──────┬───────┘    └──────┬───────┘                  │
│         │                  │                           │
│         └──────────┬───────┘                           │
│                    ▼                                    │
│           ┌────────────────┐                           │
│           │  db            │                           │
│           │  MariaDB 10.11 │                           │
│           │  Port 3306     │                           │
│           └────────────────┘                           │
│                                                         │
│  ┌──────────────┐  ┌──────────────┐                    │
│  │  phpmyadmin  │  │  dockge      │  (dev uniquement)  │
│  │  Port 8081   │  │  Port 5001   │                    │
│  └──────────────┘  └──────────────┘                    │
└─────────────────────────────────────────────────────────┘
```

### Description des services

| Service      | Image de base          | Rôle                                          |
|--------------|------------------------|-----------------------------------------------|
| `web`        | `php:8.2-apache`       | Application PHP : front-end + API REST PHP    |
| `go-api`     | `golang:1.22-alpine`   | Microservice Go : stats, notifications, RDV   |
| `db`         | `mariadb:10.11`        | Base de données relationnelle                 |
| `phpmyadmin` | `phpmyadmin:latest`    | Interface web de gestion BDD (dev seulement)  |
| `dockge`     | `louislam/dockge:1`    | Gestion visuelle des stacks Compose (bonus)   |

### Justification des choix

- **PHP 8.2 + Apache** : le projet est déjà développé en PHP, Apache gère les règles `.htaccess` via le module `rewrite`.
- **MariaDB 10.11** : compatible MySQL, performant, bien supporté dans l'écosystème Docker.
- **Go 1.22 Alpine** : image légère pour le microservice de stats/notifications.
- **Séparation dev/prod** : deux fichiers Compose distincts pour éviter d'exposer des outils de debug en production.
- **GHCR** : registry gratuit, intégré nativement à GitHub (que nous utilisons déjà), 2 Go pour les images privées avec le GitHub Student Pack.

---

## Prérequis

- Docker Desktop (Windows/macOS) ou Docker Engine (Linux) ≥ 24
- Docker Compose plugin (inclus dans Docker Desktop)
- Git

---

## Configuration initiale

**1. Cloner le dépôt**
```bash
git clone https://github.com/VOTRE_USERNAME/silverhappy.git
cd silverhappy
```

**2. Créer le fichier `.env`**
```bash
cp .env.example .env
# Ouvrir .env et remplir les valeurs (DB_PASS, JWT_SECRET, etc.)
```

**3. Ajouter `.env` au `.gitignore`** *(déjà fait, vérification)*
```bash
grep ".env" .gitignore   # doit afficher .env
```

---

## Lancer l'application en développement

```bash
docker compose -f docker-compose.dev.yml up --build
```

| URL                      | Service            |
|--------------------------|--------------------|
| http://localhost         | Application web    |
| http://localhost:8080    | Go API             |
| http://localhost:8081    | phpMyAdmin         |
| http://localhost:5001    | Dockge (monitoring)|

**Importer le schéma de BDD**
```bash
# Le schéma est importé automatiquement au premier démarrage (via initdb.d)
# Pour forcer une réimportation :
docker compose -f docker-compose.dev.yml exec db \
  mysql -u sh_user -p silver_happy < database/schema.sql
```

**Lancer le seeder (données de test)**
```bash
docker compose -f docker-compose.dev.yml exec web php database/seeder.php
```

**Arrêter les services**
```bash
docker compose -f docker-compose.dev.yml down
# Avec suppression des volumes (reset complet) :
docker compose -f docker-compose.dev.yml down -v
```

---

## Accéder aux logs

```bash
# Logs de tous les services
docker compose -f docker-compose.dev.yml logs -f

# Logs d'un service spécifique
docker compose -f docker-compose.dev.yml logs -f web
docker compose -f docker-compose.dev.yml logs -f go-api
docker compose -f docker-compose.dev.yml logs -f db
```

---

## Construire et publier les images (registre GHCR)

### 1. Se connecter à GHCR

```bash
# Générer un token sur https://github.com/settings/tokens
# Permissions requises : write:packages, read:packages
echo $GITHUB_TOKEN | docker login ghcr.io -u VOTRE_USERNAME --password-stdin
```

### 2. Construire les images de production

```bash
# Image du service web PHP
docker build \
  --target prod \
  -t ghcr.io/VOTRE_USERNAME/silverhappy-web:1.0.0 \
  -t ghcr.io/VOTRE_USERNAME/silverhappy-web:latest \
  .

# Image du microservice Go
docker build \
  --target prod \
  -t ghcr.io/VOTRE_USERNAME/silverhappy-goapi:1.0.0 \
  -t ghcr.io/VOTRE_USERNAME/silverhappy-goapi:latest \
  ./go-api
```

### 3. Pousser les images

```bash
docker push ghcr.io/VOTRE_USERNAME/silverhappy-web:1.0.0
docker push ghcr.io/VOTRE_USERNAME/silverhappy-web:latest

docker push ghcr.io/VOTRE_USERNAME/silverhappy-goapi:1.0.0
docker push ghcr.io/VOTRE_USERNAME/silverhappy-goapi:latest
```

### 4. Vérifier les images sur GHCR

Aller sur : `https://github.com/VOTRE_USERNAME?tab=packages`

---

## Déployer en production

**Sur le serveur de production :**

```bash
# 1. Copier le fichier .env et docker-compose.prod.yml sur le serveur
scp .env docker-compose.prod.yml user@51.210.12.40:/opt/silverhappy/

# 2. Se connecter au serveur
ssh user@51.210.12.40
cd /opt/silverhappy

# 3. Se connecter au registre
echo $GITHUB_TOKEN | docker login ghcr.io -u VOTRE_USERNAME --password-stdin

# 4. Lancer en production
docker compose -f docker-compose.prod.yml pull
docker compose -f docker-compose.prod.yml up -d

# 5. Vérifier que tout tourne
docker compose -f docker-compose.prod.yml ps
```

---

## Vérifier l'état des services (healthchecks)

```bash
docker compose -f docker-compose.dev.yml ps
# La colonne STATUS doit afficher "healthy" pour chaque service avec healthcheck
```

Les healthchecks configurés :
- **db** : `healthcheck.sh --connect --innodb_initialized` toutes les 10s
- **go-api** : `GET /health` toutes les 30s

---

## Gestion avec Dockge (Bonus)

Dockge est une interface web légère pour gérer les stacks Docker Compose.

**Accès** : http://localhost:5001

Depuis l'interface Dockge vous pouvez :
- Voir l'état de chaque conteneur en temps réel
- Démarrer / arrêter / redémarrer des services
- Consulter les logs directement dans le navigateur
- Visualiser les réseaux et volumes

---

## Structure des fichiers Docker

```
silverhappy/
├── Dockerfile                  ← Image PHP/Apache (multi-stage dev+prod)
├── docker-compose.dev.yml      ← Orchestration développement
├── docker-compose.prod.yml     ← Orchestration production
├── .env.example                ← Template des variables d'environnement
├── .gitignore                  ← .env exclu du versioning
├── go-api/
│   └── Dockerfile              ← Image Go API (multi-stage builder+prod)
└── database/
    └── schema.sql              ← Importé automatiquement au premier démarrage
```

---

## Dépannage courant

**La base de données ne démarre pas :**
```bash
docker compose -f docker-compose.dev.yml logs db
# Vérifier que DB_PASS et MYSQL_ROOT_PASSWORD sont remplis dans .env
```

**Le service web ne trouve pas la BDD :**
```bash
# Vérifier que DB_HOST=db dans .env (= nom du service dans le compose)
docker compose -f docker-compose.dev.yml exec web php -r "new PDO('mysql:host=db;dbname=silver_happy', 'sh_user', 'PASS');"
```

**Reconstruire une image après modification du code :**
```bash
docker compose -f docker-compose.dev.yml up --build web
```
