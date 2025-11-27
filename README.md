Lab 7: Deploying a Two-Tier Web Application with Persistent Storage on K3s
 Overview
This lab extends Lab 6 by adding Persistent Volumes (PV) and Persistent Volume Claims (PVC) to ensure data persistence for the PostgreSQL database.
We deploy a two-tier application on a K3s cluster:

Frontend: Flask web app (form to insert and display data)
Backend: PostgreSQL database with persistent storage
Architecture
[ Browser ] ---> [ NodePort Service: web-service ] ---> [ Flask App Pod ]
                                               |
                                               v
                                   [ ClusterIP Service: db-service ]
                                               |
                                               v
                                      [ PostgreSQL Pod ]
                                               |
                                               v
                                   [ PVC -> PV -> local-path storage ]
Project Structure
two-tier-app/
├── app/                # Flask app + Dockerfile
├── k8s/
│   ├── namespace.yaml
│   ├── configmap.yaml
│   ├── secret.yaml
│   ├── db-pvc.yaml
│   ├── db-deployment.yaml
│   ├── db-service.yaml
│   ├── web-deployment.yaml
│   └── web-service.yaml
├── scripts/
│   ├── install_lab7.sh (optional automation)
└── README.md

Deployment Steps
1. Create Namespace:

kubectl create namespace lab7


2. Apply ConfigMap and Secret


kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/secret.yaml


3. Create PVC: 


kubectl apply -f k8s/db-pvc.yaml
kubectl -n lab7 get pvc
4. Deploy Database with PVC 

kubectl apply -f k8s/db-deployment.yaml
kubectl apply -f k8s/db-service.yaml
5. Deploy Web App


kubectl apply -f k8s/web-deployment.yaml
kubectl apply -f k8s/web-service.yaml

 6. Verify: 

kubectl -n lab7 get all
kubectl -n lab7 get pvc


Access the App

Find Node IP:
kubectl get nodes -o wide


Open in browser:

http://<node-ip>:30082

Test Persistence

Insert data via the web app.
Delete DB pod:
kubectl -n lab7 delete pod -l app=lab7-db

kubectl -n lab7 exec -it $(kubectl -n lab7 get pod -l app=lab7-db -o jsonpath='{.items[0].metadata.name}') -- \
psql -U lab7user -d lab7db -c "SELECT * FROM entries;"
