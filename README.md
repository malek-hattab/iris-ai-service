#  TP — Docker & Docker Compose : Iris AI Service

##  Objectif du TP
L’objectif de ce TP est de conteneuriser une application complète composée de :
- une **API FastAPI** (backend Python) permettant de prédire la classe d’une fleur d’iris ;
- une **interface web React/Vite** (frontend) servie via **Nginx** ;
- un **fichier `docker-compose.yml`** permettant d’orchestrer les deux conteneurs.

---

##  Structure du projet
```
iris-ai-service/
│
├── api/
│   ├── app/
│   │   └── main.py
│   ├── requirements.txt
│   └── Dockerfile
│
├── frontend/
│   ├── src/
│   │   └── main.jsx
│   ├── package.json
│   ├── vite.config.js
│   ├── nginx.conf
│   └── Dockerfile
│
└── docker-compose.yml
```

---

##  Étapes d’installation et d’exécution

###  Cloner le projet
```bash
git clone git@github.com:malek-hattab/iris-ai-service.git
cd iris-ai-service
```

---

###  Construire les images séparément

####  API (FastAPI)
```bash
cd api
docker build -t iris-api:dev .
```

####  Frontend (React + Nginx)
```bash
cd ../frontend
docker build -t iris-frontend:dev .
```

---

###  Lancer l’ensemble avec Docker Compose
Depuis la racine du projet :
```bash
docker compose up --build
```

Cette commande :
- construit les images `iris-api` et `iris-frontend`,
- crée un réseau interne Docker (`iris-net`),
- et lance les deux conteneurs automatiquement.

---

##  Accès aux services

| Service | URL | Description |
|----------|-----|-------------|
| **API (FastAPI)** | [http://localhost:8000/docs](http://localhost:8000/docs) | Interface Swagger pour tester les endpoints `/predict`, `/health`, `/metrics` |
| **Frontend (React + Nginx)** | [http://localhost:5174](http://localhost:5174) | Interface utilisateur connectée à l’API |

---

##  Étapes de test

###  Vérifier le backend (API)
Ouvrir [http://localhost:8000/docs](http://localhost:8000/docs)

Tester l’endpoint :
```bash
GET /health
```
Réponse attendue :
```json
{"status": "ok"}
```

---

###  Vérifier le frontend
Ouvrir [http://localhost:5174](http://localhost:5174)

Remplir les champs :
```
sepal length : 5.1
sepal width  : 3.5
petal length : 1.4
petal width  : 0.2
```

Cliquer sur **Predict**

Résultat attendu :
```json
{
  "predicted_names": ["setosa"]
}
```

---

###  Vérifier les conteneurs actifs
```bash
docker ps
```

Résultat attendu :
```
CONTAINER ID   IMAGE               PORTS
xxxxx          iris-api:dev        0.0.0.0:8000->8000/tcp
yyyyy          iris-frontend:dev   0.0.0.0:5174->80/tcp
```

---

##  Nettoyage

Pour arrêter et supprimer les conteneurs :
```bash
docker compose down
```

Pour supprimer les images Docker :
```bash
docker rmi iris-api:dev iris-frontend:dev
```

---

##  Technologies utilisées
- **Python 3.11** / **FastAPI**
- **React + Vite**
- **Nginx**
- **Docker** & **Docker Compose**

---

##  Auteur
**Nom :** Malek Hattab  
**Matière :** MLOps — TP Docker & Docker Compose  
**Année :** 2025
