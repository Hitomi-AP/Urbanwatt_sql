
# URBANWATT SQL

**Projet de conception, administration et exploitation d'une base de données PostgreSQL** dédiée à la gestion d'un réseau de bornes de recharge pour véhicules électriques.

## Technologies

- **PostgreSQL 15** – Gestion de la base de données.
- **Python 3.12+** – Développement backend.
- **FastAPI** – API REST.
- **Psycopg 3** – Connexion PostgreSQL.
- **Docker Compose** – Conteneurisation.
- **pgAdmin 4** – Administration de la base.
- **uv** – Gestion des dépendances Python.

## Fonctionnalités

- Modélisation et création d'une base de données relationnelle.
- Gestion des stations et des bornes de recharge.
- Gestion des clients, véhicules et sessions de recharge.
- Suivi des paiements, incidents et interventions.
- Exploitation des données avec SQL.
- API REST pour consulter les stations et leurs bornes.
- Administration et sauvegarde de PostgreSQL.

## Architecture

```text
Urbanwatt_sql/
├── app/
│   ├── main.py
│   ├── database.py
│   └── static/
├── docs/
├── infra/
│   ├── compose.yaml
│   ├── .env
│   └── .env.example
├── sql/
│   └── 01_schema.sql
├── Sauvegardes/
├── pyproject.toml
├── uv.lock
└── README.md
```

## Installation

### 1. Cloner le dépôt

```bash
git clone https://github.com/Hitomi-AP/Urbanwatt_sql.git
cd Urbanwatt_sql
```

### 2. Installer les dépendances

```bash
uv sync
```

### 3. Configurer l'environnement

Créer `infra/.env` à partir de `infra/.env.example` et renseigner les identifiants PostgreSQL.

### 4. Démarrer PostgreSQL et pgAdmin

```bash
docker compose -f infra/compose.yaml up -d
```

### 5. Initialiser la base de données

```bash
psql -U postgres -d urbanwatt -f sql/01_schema.sql
```

### 6. Lancer l'API

```bash
uv run uvicorn app.main:app
```

## API

| Méthode | Endpoint                      | Description            |
| -------- | ----------------------------- | ---------------------- |
| GET      | `/health`                   | Vérification de l'API |
| GET      | `/api/stations`             | Liste des stations     |
| GET      | `/api/stations/{id}/bornes` | Bornes d'une station   |

Documentation interactive : [http://localhost:8000/docs](http://localhost:8000/docs)


## Équipe

### **Alexis Pires** – [@Hitomi-AP](https://github.com/Hitomi-AP)

- Installation d'environnement
- Importation des données
- Importation et gestion Docker
- Création D'API
- Création D'application web

### **Ezechiel** – [@kotokou-eze](https://github.com/kotokou-eze)

- Analyser & Modéliser
- Documentation
- Gestion des sauvegardes
- Vérification des données
-
