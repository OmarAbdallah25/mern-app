# TP2 : Docker et Docker Compose — Application MERN

Application MERN (MongoDB, Express, React, Node.js) conteneurisée avec Docker puis orchestrée avec Docker Compose.

| Service   | Image         | Port  | Rôle                       |
|-----------|---------------|-------|----------------------------|
| `mongodb` | `mongo`       | 27017 (interne) | Base de données   |
| `server`  | `mern-server` | 9000  | API Express                |
| `client`  | `mern-client` | 3000  | Interface React (`serve`)  |

## Structure

```
mern-app/
├── client/              # React
│   ├── Dockerfile
│   └── .dockerignore
├── server/              # API Express
│   ├── Dockerfile
│   └── .dockerignore
├── docker-compose.yml
├── .env.example
└── README.md
```

## 1. Fork et clone

```bash
git clone git@github.com:OmarAbdallah25/mern-app.git
cd mern-app
```

## 2. Dockerfiles

- `server/Dockerfile` : `node:lts-alpine`, `npm ci`, port 9000, `npm start`.
  Le script `start` a été ajouté dans `server/package.json` (`node server.js`).
- `client/Dockerfile` : `node:lts-alpine`, `npm install`, `npm run build`, `serve`, port 3000.
  `REACT_APP_API_URL` est passée en `ARG` car React l'intègre **au moment du build**.

```bash
cd server
docker build -t mern-server .
cd ../client
docker build -t mern-client .
cd ..
```

## 3. Réseau Docker

```bash
docker network create mern-network
```

## 4. MongoDB avec volume

```bash
docker volume create mern-data
docker run -d --name mongodb --network mern-network -v mern-data:/data/db mongo
```

## 5. Serveur et client

```bash
docker run -d --name server --network mern-network -p 9000:9000 -e MONGO_URI=mongodb://mongodb:27017/mern mern-server
docker run -d --name client --network mern-network -p 3000:3000 mern-client
```

Vérification :

```bash
docker ps
docker logs server            # "Successfully connected to MongoDB."
curl http://localhost:9000/   # "App is running"
```

Puis ouvrir http://localhost:3000.

> **localhost vs nom de service** : le serveur joint MongoDB via `mongodb` (nom du conteneur dans le réseau Docker).
> Le client React s'exécute dans le **navigateur** de la machine hôte, il joint donc l'API via `http://localhost:9000`
> et non `http://server:9000`.

Nettoyage avant Compose :

```bash
docker rm -f client server mongodb
```

## 6. Docker Compose

Le fichier `docker-compose.yml` définit :
- `mongodb` : volume nommé `mern-data`, `restart: unless-stopped`, `healthcheck` (`mongosh ping`).
- `server` : build `./server`, port 9000, `MONGO_URI`, `depends_on: mongodb (condition: service_healthy)`.
- `client` : build `./client`, port 3000, `depends_on: server`.
- Réseau `mern-network` (driver `bridge`).

```bash
docker compose up --build
```

## 7. Tests et diagnostic

```bash
docker compose ps
docker compose logs --tail=50 server
```

**Test de bout en bout** : créer un enregistrement dans l'interface (Create Record) → il s'affiche dans la liste →
il est présent dans MongoDB :

```bash
docker exec -it mongodb mongosh employees --eval "db.records.find()"
```

**Test de persistance** :

```bash
docker compose down        # sans -v : le volume est conservé
docker compose up -d
```

Les enregistrements sont toujours présents.

**Diagnostiquer un service qui échoue au démarrage** :
1. `docker compose ps` : état du service (`Exited`, `Restarting`, `unhealthy`).
2. `docker compose logs <service>` : lire le message d'erreur.
3. `docker inspect --format "{{json .State.Health}}" mongodb` : résultat du healthcheck.
4. `docker compose exec server sh` puis `env` : vérifier les variables d'environnement.
5. `docker compose config` : valider le fichier YAML.
6. `netstat -ano | findstr :9000` : vérifier qu'un port n'est pas déjà utilisé.
7. `docker compose build --no-cache` : reconstruire les images.

**Arrêt** :

```bash
docker compose down        # arrête et supprime les conteneurs
docker compose down -v     # supprime aussi le volume (perte des données)
```

## Difficultés résolues

- `server/package.json` n'avait pas de script `start` → ajout de `"start": "node server.js"`.
- Le serveur démarrait l'API sans attendre MongoDB → `server.js` se connecte d'abord à MongoDB puis lance `app.listen`,
  et quitte en cas d'échec (le conteneur est relancé grâce à la politique de redémarrage).
- Ordre de démarrage : `depends_on` avec `condition: service_healthy` pour attendre que MongoDB soit prêt.
- `REACT_APP_API_URL` doit valoir `http://localhost:9000` (URL vue par le navigateur) et être fournie au build.

## Variables d'environnement

Voir `.env.example`. Aucun secret n'est publié dans le dépôt.

## Captures d'écran (TP2)

> **Note sur le port** : sur la machine de test, le port 9000 était déjà utilisé par un autre projet.
> L'API a donc été publiée sur le port **9002** (`-p 9002:9000`), et le client a été construit avec
> `REACT_APP_API_URL=http://localhost:9002`. Avec Docker Compose, le fichier `docker-compose.port9002.yml`
> applique ce changement sans modifier `docker-compose.yml`. Dans le conteneur, le serveur écoute toujours sur 9000.

### 1. Construction des images

![Build serveur](screenshots/tp2/01-build-server.png)

![Build client](screenshots/tp2/02-build-client.png)

### 2. Réseau, volume et MongoDB

![Réseau et volume](screenshots/tp2/03-reseau-volume-mongodb.png)

### 3. Lancement du serveur et du client

![Run](screenshots/tp2/04-run-server-client.png)

### 4. Vérification : conteneurs, connexion à MongoDB, API

![Vérification](screenshots/tp2/05-verification.png)

### 5. Application React

![Liste](screenshots/tp2/06-app-liste.png)

### 6. Test de bout en bout : ajout d'un enregistrement depuis l'interface

![Formulaire](screenshots/tp2/07-app-create.png)

L'enregistrement `Ali` apparaît dans la liste :

![Liste après ajout](screenshots/tp2/08-app-liste-apres-ajout.png)

Et il est bien présent dans MongoDB :

![MongoDB](screenshots/tp2/09-mongodb-find.png)

### 7. Docker Compose

![Compose up](screenshots/tp2/10-compose-up.png)

![Compose ps et logs](screenshots/tp2/11-compose-ps-logs.png)

### 8. Test de persistance (`down` puis `up`)

![Persistance](screenshots/tp2/12-persistance.png)

Les données sont toujours affichées après le redémarrage :

![Après redémarrage](screenshots/tp2/13-app-apres-redemarrage.png)

---

# TP3 : CI Docker — Partie 1 : Jenkins

Pipeline `Jenkinsfile` : build des images, scan Trivy, push sur Docker Hub
(`omarabdallah25/mern-server`, `omarabdallah25/mern-client`).

| Stage | Rôle |
|-------|------|
| `Checkout` | Récupère le code depuis GitHub (credential `github_ssh`) |
| `SERVER : build, scan, push` | Exécuté seulement si `server/**` ou `Jenkinsfile` change |
| `CLIENT : build, scan, push` | Exécuté seulement si `client/**` ou `Jenkinsfile` change |
| `post always` | Archive `trivy_*.txt`, `docker logout`, supprime les images locales |

- Déclenchement : `pollSCM('H/5 * * * *')`.
- Tag des images : `BUILD_NUMBER`.
- Secrets : credentials Jenkins `dockerhub` (token Docker Hub) et `github_ssh`, jamais dans le dépôt.

### 1. Credentials Jenkins

![Credentials](screenshots/tp3-jenkins/1-credentials.png)

### 2. Build #3 : premier build complet et rapports Trivy archivés

![Build 3](screenshots/tp3-jenkins/2-build3-artefacts-trivy.png)

### 3. Build #4 : exécution sélective (seul `server/` a changé, CLIENT ignoré)

Correctif : `RUN apk upgrade --no-cache` dans `server/Dockerfile`.

![Build 4](screenshots/tp3-jenkins/3-build4-selectif-server.png)

### 4. Build #5 : push bloqué par Trivy

Ajout de `--severity HIGH,CRITICAL --exit-code 1`. Des vulnérabilités HIGH/CRITICAL
restent : le script s'arrête (`set -eu`) et l'image **n'est pas poussée**.

![Build 5](screenshots/tp3-jenkins/4-build5-push-bloque.png)

### 5. Build #6 : vulnérabilités corrigées, push autorisé

Correctifs : `npm audit fix` (express, body-parser, proxy-addr, qs, ip-address…)
et suppression de npm dans l'image finale (`CMD ["node", "server.js"]`).

![Build 6](screenshots/tp3-jenkins/5-build6-corrige.png)

### Évolution des vulnérabilités (image serveur)

| Build | Action | Vulnérabilités | Résultat |
|-------|--------|----------------|----------|
| #3 | Image initiale | 67 (dont 1 CRITICAL) | push |
| #4 | `apk upgrade` | 39 | push |
| #5 | Blocage HIGH/CRITICAL | 39 | **bloqué** |
| #6 | `npm audit fix` + suppression de npm | **0** | push |

---

# TP4 : Déploiement avec Kubernetes

Déploiement de l'application MERN sur le cluster Kubernetes local de Docker Desktop (1 nœud).
Tous les manifestes sont dans le dossier `k8s/`.

```
Navigateur ──► localhost:30002 ──► client-service ──► 3 Pods client
Navigateur ──► localhost:30001 ──► server-service ──► 3 Pods server ──► mongodb-service ──► 1 Pod mongodb
```

| Fichier | Objet | Rôle |
|---------|-------|------|
| `app-configmap.yaml` | ConfigMap | `MONGO_URI`, `REACT_APP_SERVER_URL`, `PORT` |
| `mongodb-deployment.yaml` | Deployment, 1 réplique | Base de données |
| `mongodb-service.yaml` | Service `ClusterIP`, 27017 | Accès interne à MongoDB |
| `server-deployment.yaml` | Deployment, 3 répliques | API Express, port 5000 |
| `server-service.yaml` | Service `NodePort`, 30001 | Accès à l'API depuis le navigateur |
| `client-deployment.yaml` | Deployment, 3 répliques | Interface React, port 3000 |
| `client-service.yaml` | Service `NodePort`, 30002 | Accès à l'interface |

### 1. Construction et publication des images

```bash
docker build -t omarabdallah25/mern-server:latest ./server
docker build --build-arg REACT_APP_SERVER_URL=http://localhost:30001 -t omarabdallah25/mern-client:latest ./client
docker push omarabdallah25/mern-server:latest
docker push omarabdallah25/mern-client:latest
```

![Build serveur](screenshots/tp4-k8s/01-build-server.png)

![Build client](screenshots/tp4-k8s/02-build-client.png)

![Push](screenshots/tp4-k8s/03-push-images.png)

**Observation** : le code React lit `REACT_APP_API_URL`, alors que l'énoncé utilise `REACT_APP_SERVER_URL`.
Le `client/Dockerfile` accepte maintenant les deux ; sans argument, l'API reste `http://localhost:9000` (TP2).

### 2. ConfigMap

```bash
kubectl apply -f k8s/app-configmap.yaml
kubectl describe configmap app-configmap
```

![ConfigMap](screenshots/tp4-k8s/04-configmap.png)

**Observation** : React intègre ses variables **au moment du build**. Modifier `REACT_APP_SERVER_URL`
dans la ConfigMap ne change donc pas l'interface : il faut reconstruire l'image du client.

### 3. MongoDB

```bash
kubectl apply -f k8s/mongodb-deployment.yaml
kubectl apply -f k8s/mongodb-service.yaml
kubectl get pods -w
```

![MongoDB apply](screenshots/tp4-k8s/05-mongodb-apply.png)

![MongoDB running](screenshots/tp4-k8s/06-mongodb-running.png)

**Observation** : le Pod reste en `ContainerCreating` pendant le téléchargement de l'image, puis passe à `Running`.
Le Service donne un nom stable (`mongodb-service`), même si le Pod est remplacé.
Aucun volume n'est défini : les données sont perdues si le Pod est supprimé.

### 4. Serveur

```bash
kubectl apply -f k8s/server-deployment.yaml
kubectl apply -f k8s/server-service.yaml
kubectl logs -l app=mern-server
curl http://localhost:30001/record/
```

![Serveur](screenshots/tp4-k8s/07-server.png)

**Observation** : les 3 Pods sont connectés à MongoDB. L'API répond `[]` car la base est vide.

### 5. Client

```bash
kubectl apply -f k8s/client-deployment.yaml
kubectl apply -f k8s/client-service.yaml
kubectl rollout status deployment/client-deployment
```

![Client](screenshots/tp4-k8s/08-client-apply.png)

### 6. Vérification

```bash
kubectl get pods
kubectl get services
```

![Pods et services](screenshots/tp4-k8s/09-pods-services.png)

Ajout d'un enregistrement depuis http://localhost:30002 :

![Application](screenshots/tp4-k8s/10-app.png)

L'API retourne le même enregistrement :

![API](screenshots/tp4-k8s/11-api-record.png)

### 7. Mise à l'échelle

```bash
kubectl scale deployment server-deployment --replicas=5
kubectl get pods -l app=mern-server
```

![5 répliques](screenshots/tp4-k8s/12-scaling-5.png)

Test complémentaire : après la suppression d'un Pod, Kubernetes en recrée un pour garder 5 répliques.

![Auto-réparation](screenshots/tp4-k8s/13-auto-reparation.png)

**Observation** : `kubectl scale` ne modifie pas le fichier YAML. Réappliquer `server-deployment.yaml` ramène à 3 répliques.

### 8. Mise à jour progressive (rolling update)

Le titre de la page devient « Record List - Version 2 », puis l'image `v2` est construite et publiée :

```bash
docker build --build-arg REACT_APP_SERVER_URL=http://localhost:30001 -t omarabdallah25/mern-client:v2 ./client
docker push omarabdallah25/mern-client:v2
# k8s/client-deployment.yaml : image: omarabdallah25/mern-client:v2
kubectl apply -f k8s/client-deployment.yaml
kubectl rollout status deployment/client-deployment
```

![Build v2](screenshots/tp4-k8s/14-build-v2.png)

![Push v2](screenshots/tp4-k8s/15-push-v2.png)

![Rolling update](screenshots/tp4-k8s/16-rolling-update.png)

![Application v2](screenshots/tp4-k8s/17-app-v2.png)

**Observation** : les Pods sont remplacés un par un. L'enregistrement est conservé, car le Pod MongoDB n'a pas été touché.

### 9. Nettoyage

```bash
kubectl delete -f k8s/
```

![Nettoyage](screenshots/tp4-k8s/18-nettoyage.png)

**Observation** : les Pods passent par l'état `Terminating` avant de disparaître.

### 10. Extension : déploiement sur Amazon EKS

Le même TP est refait sur un vrai cluster dans le cloud : Amazon EKS (AWS Academy Learner Lab, région `us-east-1`).
Les fichiers sont dans le dossier `k8s-eks/`.

| Élément | En local (`k8s/`) | Sur AWS (`k8s-eks/`) |
|---------|-------------------|----------------------|
| Cluster | Docker Desktop, 1 nœud | EKS `devops-eks`, 2 nœuds `t3.large` |
| Images | Docker Hub | Amazon ECR |
| Accès | Service `NodePort` | Service `LoadBalancer` (adresse publique) |

**Cluster et nœuds**

```bash
aws eks create-cluster --name devops-eks ...
aws eks create-nodegroup --cluster-name devops-eks --nodegroup-name noeuds --scaling-config minSize=1,maxSize=3,desiredSize=2 ...
aws eks update-kubeconfig --name devops-eks
kubectl get nodes
```

![Cluster et nœuds](screenshots/tp4-eks/01-cluster-noeuds.jpg)

**Déploiement**

React intègre l'adresse de l'API au moment du build. Le Service du serveur est donc créé en premier,
puis l'image du client est construite avec son adresse publique et publiée sur ECR.

```bash
kubectl apply -f k8s-eks/
kubectl get pods,svc
```

![Ressources](screenshots/tp4-eks/02-ressources.jpg)

![Application](screenshots/tp4-eks/03-application.jpg)

**Mise à l'échelle des Pods** : de 3 à 5 répliques, réparties sur les deux nœuds.

```bash
kubectl scale deployment server-deployment --replicas=5
```

![5 répliques](screenshots/tp4-eks/04-scaling-5.jpg)

**Mise à l'échelle des nœuds** : une troisième machine EC2 rejoint le cluster.

```bash
aws eks update-nodegroup-config --cluster-name devops-eks --nodegroup-name noeuds --scaling-config desiredSize=3
```

![Trois nœuds](screenshots/tp4-eks/06-trois-noeuds.jpg)

**Rolling update** : l'image du client passe de `v1` à `v2`. L'enregistrement est conservé.

![Application v2](screenshots/tp4-eks/05-application-v2.jpg)

**Observation** : les fichiers changent peu. Sur AWS, `LoadBalancer` crée une adresse publique, et on peut
augmenter le nombre de Pods mais aussi le nombre de machines.
