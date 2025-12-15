🌸 Iris MLOps Project — Docker, FastAPI, Monitoring

Ce projet est un mini pipeline MLOps pédagogique basé sur le dataset Iris. Il met en œuvre Docker, Docker Compose, une API FastAPI, un processus d'entraînement, une évaluation, et un monitoring simple des performances.

L'objectif est de comprendre comment structurer un projet ML conteneurisé, reproductible et prêt à évoluer vers MLflow et Kubernetes.

🎯 Objectifs pédagogiques

Structurer un projet ML clair (train / evaluate / serve / monitor)

Comprendre la différence image Docker vs container

Partager des artefacts (modèle, logs) via volumes Docker

Exposer un modèle ML via une API FastAPI

Mettre en place un monitoring basique

Préparer le terrain pour MLflow et Kubernetes

🗂 Organisation du projet
Docker-Iris/
│
├── model/
│   ├── model-train.py        # Entraînement du modèle Iris
│   ├── model-evaluate.py     # Évaluation et écriture des métriques
│   └── model.pkl             # Modèle entraîné (créé automatiquement)
│
├── api/
│   └── app.py                # API FastAPI pour la prédiction
│
├── monitor/
│   └── monitor.py            # Monitoring des métriques (logs)
│
├── logs/
│   └── metrics.log           # Fichier de métriques (créé automatiquement)
│
├── Dockerfile.train          # Image d'entraînement / évaluation
├── Dockerfile.api            # Image API FastAPI
├── Dockerfile.monitor        # Image monitoring
│
├── docker-compose.yml        # Orchestration locale
├── requirements.txt          # Dépendances Python
└── README.md                 # Documentation
🐳 Images Docker
1️⃣ Image train

Entraîne le modèle Iris

Sauvegarde model.pkl dans un volume partagé

Peut être relancée autant de fois que nécessaire

2️⃣ Image api

Charge le modèle depuis le volume

Expose une API REST via FastAPI

Endpoint /predict

3️⃣ Image monitor

Observe le fichier metrics.log

Affiche les nouvelles métriques en temps réel

📦 Volumes Docker
Volume	Contenu
model	Modèle entraîné (model.pkl)
logs	Logs et métriques (metrics.log)

Ces volumes permettent le partage d'état entre containers.

▶️ Lancer le projet
1️⃣ Build des images
docker-compose build
2️⃣ Lancer tous les services
docker-compose up

Le modèle est entraîné automatiquement

L'API est exposée sur http://localhost:8000

Le monitoring écoute les métriques

🔁 Réentraîner et évaluer le modèle
Réentraîner le modèle
docker-compose run --rm train
Évaluer le modèle (ajoute une ligne dans metrics.log)
docker-compose run --rm train python model/model-evaluate.py

Chaque exécution ajoute une métrique dans logs/metrics.log.

🌐 Interroger l'API
Endpoint
POST /predict
Exemple avec curl
curl -X POST http://127.0.0.1:8000/predict \
  -H "Content-Type: application/json" \
  -d '{
    "sepal_length": 5.1,
    "sepal_width": 3.5,
    "petal_length": 1.4,
    "petal_width": 0.2
  }'
Réponse
{"class": 0}
📈 Monitoring

Le service monitor :

lit le fichier metrics.log

affiche chaque nouvelle métrique ajoutée

Commandes utiles :

docker-compose logs -f monitor
🧠 Bonnes pratiques illustrées

❌ Pas de chemins relatifs fragiles

✅ Chemins dynamiques via __file__

✅ Images spécialisées (train / api / monitor)

✅ Volumes pour persister les artefacts

✅ Reproductibilité totale

🚀 Évolutions prévues

Ce projet est une base MLOps prête à évoluer vers :

🔜 MLflow (tracking des runs, modèles, métriques)

🔜 Model Registry (staging / production)

🔜 Kubernetes (orchestration, scaling)

🔜 CI/CD (GitHub Actions)

👨‍💻 Auteur

Projet réalisé à des fins pédagogiques pour monter en compétence sur :

Docker · MLOps · Data Science · Déploiement ML
