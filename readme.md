# Mini-Projet Kubernetes — Déploiement WordPress + MySQL

## Environnement utilisé

- Windows 11 + WSL2 (Ubuntu 24.04)
- Docker Desktop (driver pour Minikube)
- Minikube v1.38.1
- Kubernetes v1.32.0
- kubectl v1.34.1

---

## Structure du projet

```
projet-kubernetes/
└── k8s-manifest/
    ├── mysql/
    │   ├── mysql-secret.yml    ← mots de passe encodés en base64
    │   ├── mysql-pv.yml        ← stockage physique réservé (5Gi)
    │   ├── mysql-pvc.yml       ← demande d'utilisation du stockage
    │   ├── mysql-svc.yml       ← service ClusterIP (interne)
    │   └── mysql-deploy.yml    ← déploiement du pod MySQL
    └── wordpress/
        ├── wp-secret.yml       ← mot de passe WordPress en base64
        ├── wp-svc.yml          ← service NodePort (accessible navigateur)
        └── wp-deploy.yml       ← déploiement du pod WordPress
```

---

## Prérequis

### Installer Minikube

```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
rm minikube-linux-amd64
minikube version
```

### Démarrer le cluster

```bash
minikube start --driver=docker --kubernetes-version=v1.32.0
```

### Vérifier le cluster

```bash
kubectl get nodes
kubectl get pods -A
```

---

## Contenu des manifests

### mysql-secret.yml

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: mysql-secret
type: Opaque
data:
  root_password: <base64_rootpassword>
  wordpress_password: <base64_wordpress>
```

Générer les valeurs base64 :

```bash
echo -n 'rootpassword' | base64
echo -n 'wordpress' | base64
```

### mysql-pv.yml

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: mysql-pv
spec:
  capacity:
    storage: 5Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: /data/mysql
```

### mysql-pvc.yml

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
```

### mysql-svc.yml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mysql-svc
spec:
  selector:
    app: mysql
  ports:
    - port: 3306
      targetPort: 3306
  type: ClusterIP
```

### mysql-deploy.yml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mysql-deploy
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
        - name: mysql
          image: mysql:5.7
          env:
            - name: MYSQL_ROOT_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: mysql-secret
                  key: root_password
            - name: MYSQL_DATABASE
              value: wordpress
            - name: MYSQL_USER
              value: wordpress
            - name: MYSQL_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: mysql-secret
                  key: wordpress_password
          ports:
            - containerPort: 3306
          volumeMounts:
            - name: mysql-storage
              mountPath: /var/lib/mysql
      volumes:
        - name: mysql-storage
          persistentVolumeClaim:
            claimName: mysql-pvc
```

### wp-secret.yml

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: wp-secret
type: Opaque
data:
  wordpress_password: <base64_wordpress>
```

### wp-svc.yml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: wp-svc
spec:
  selector:
    app: wordpress
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30008
  type: NodePort
```

### wp-deploy.yml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: wp-deploy
spec:
  replicas: 1
  selector:
    matchLabels:
      app: wordpress
  template:
    metadata:
      labels:
        app: wordpress
    spec:
      containers:
        - name: wordpress
          image: wordpress:latest
          env:
            - name: WORDPRESS_DB_HOST
              value: mysql-svc:3306
            - name: WORDPRESS_DB_NAME
              value: wordpress
            - name: WORDPRESS_DB_USER
              value: wordpress
            - name: WORDPRESS_DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: wp-secret
                  key: wordpress_password
          ports:
            - containerPort: 80
          volumeMounts:
            - name: wp-storage
              mountPath: /var/www/html
      volumes:
        - name: wp-storage
          hostPath:
            path: /data/wordpress
```

---

## Déploiement

### Appliquer tous les manifests MySQL

```bash
kubectl apply -f k8s-manifest/mysql/
```

### Appliquer tous les manifests WordPress

```bash
kubectl apply -f k8s-manifest/wordpress/
```

### Ou tout d'un coup (récursif)

```bash
kubectl apply -R -f k8s-manifest/
```

---

## Vérifications

```bash
# Voir tous les pods
kubectl get pods

# Voir tous les objets du cluster
kubectl get all

# Voir les volumes
kubectl get pv
kubectl get pvc

# Voir les secrets
kubectl get secrets

# Récupérer l'URL WordPress
minikube service wp-svc --url
```

---

## Architecture

```
Navigateur Windows
       ↓
minikube:30008 (NodePort)
       ↓
wp-svc (Service)
       ↓
wp-deploy (Pod WordPress)
       ↓
mysql-svc:3306 (ClusterIP)
       ↓
mysql-deploy (Pod MySQL)
       ↓
mysql-pvc → mysql-pv (/data/mysql)
```

---

## Commandes utiles

```bash
# Démarrer/arrêter Minikube
minikube start --driver=docker --kubernetes-version=v1.32.0
minikube stop
minikube delete

# Supprimer tous les objets
kubectl delete -R -f k8s-manifest/

# Logs d'un pod
kubectl logs <nom-du-pod>

# Décrire un pod (debug)
kubectl describe pod <nom-du-pod>

# Entrer dans un pod
kubectl exec -it <nom-du-pod> -- bash
```

---

## Concepts clés

| Objet                       | Rôle                                            |
| --------------------------- | ----------------------------------------------- |
| Secret                      | Stocke des données sensibles encodées en base64 |
| PersistentVolume (PV)       | Espace disque réservé sur le nœud               |
| PersistentVolumeClaim (PVC) | Demande d'utilisation du PV                     |
| Deployment                  | Décrit et gère les pods                         |
| Service ClusterIP           | Expose un pod uniquement en interne             |
| Service NodePort            | Expose un pod vers l'extérieur                  |
