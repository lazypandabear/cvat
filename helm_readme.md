
# CVAT Installation on Minikube with Helm and Ingress

This guide explains how to install **CVAT** on **Minikube** using **Helm** and expose it via **Ingress**.

---

## A) Linux Setup

### 1. Install prerequisites
```bash
# Docker
sudo apt update
sudo apt install -y docker.io
sudo usermod -aG docker $USER
newgrp docker

# Minikube
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube

# Helm
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh && ./get_helm.sh

# (Optional) kubectl – Minikube bundles it, but you can install:
sudo apt install -y kubectl || true
```

### 2. Start Minikube
```bash
minikube start --driver=docker --cpus=4 --memory=8g
minikube status
```

### 3. Enable required addons
```bash
minikube addons enable storage-provisioner
minikube addons enable ingress
kubectl -n ingress-nginx wait --for=condition=available deploy/ingress-nginx-controller --timeout=180s
```

### 4. Map hostname → Minikube IP
```bash
MINIKUBE_IP=$(minikube ip)
echo "$MINIKUBE_IP  cvat.local" | sudo tee -a /etc/hosts
```

### 5. Get the CVAT chart
```bash
git clone https://github.com/cvat-ai/cvat.git
cd cvat
helm dependency update ./helm-chart
```

### 6. Install CVAT with Helm
```bash
helm upgrade -n cvat cvat -i --create-namespace   ./helm-chart   -f ./helm-chart/values.yaml
```

### 7. Create the Ingress (split UI/API)
```bash
cat <<'YAML' | kubectl apply -n cvat -f -
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: cvat
  annotations:
    nginx.ingress.kubernetes.io/proxy-body-size: "200m"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "600"
    nginx.ingress.kubernetes.io/proxy-send-timeout: "600"
spec:
  ingressClassName: nginx
  rules:
  - host: cvat.local
    http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: cvat-backend-service
            port:
              number: 8080
      - path: /
        pathType: Prefix
        backend:
          service:
            name: cvat-frontend-service
            port:
              number: 8000
YAML
```

### 8. Create your admin account
```bash
BACKEND_POD=$(kubectl -n cvat get pod -l tier=backend,component=server -o jsonpath='{.items[0].metadata.name}')
kubectl -n cvat exec -it "$BACKEND_POD" -c cvat-backend -- python manage.py createsuperuser
```

### 9. Open CVAT
```
http://cvat.local/
```

---

## B) Windows Setup (PowerShell, Admin)

### 1. Stop and remove old Docker-based CVAT (if any)
```powershell
docker ps -a --format "table {{.Names}}	{{.Status}}" | findstr /i cvat
docker compose down 2>$null
docker stop (docker ps -q --filter "name=cvat") 2>$null
docker rm   (docker ps -aq --filter "name=cvat") 2>$null
```

### 2. Install tools
- Install **Docker Desktop** (with WSL2 backend).
- Install packages:
```powershell
choco install -y minikube kubernetes-cli helm git
```

### 3. Start Minikube
```powershell
minikube start --driver=docker --cpus=4 --memory=8g
minikube status
```

### 4. Enable addons
```powershell
minikube addons enable storage-provisioner
minikube addons enable ingress
kubectl -n ingress-nginx wait --for=condition=available deploy/ingress-nginx-controller --timeout=180s
```

### 5. Map hostname → Minikube IP
```powershell
$IP = (minikube ip)
"`r`n$IP`t cvat.local" | Out-File -FilePath "C:\Windows\System32\drivers\etc\hosts" -Append -Encoding ascii
```

### 6. Get the CVAT chart
```powershell
git clone https://github.com/cvat-ai/cvat.git
cd cvat
helm dependency update .\helm-chart
```

### 7. Install CVAT with Helm
```powershell
helm upgrade -n cvat cvat -i --create-namespace `
  .\helm-chart `
  -f .\helm-chartalues.yaml
```

### 8. Create the Ingress (split UI/API)
```powershell
@"
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: cvat
  annotations:
    nginx.ingress.kubernetes.io/proxy-body-size: "200m"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "600"
    nginx.ingress.kubernetes.io/proxy-send-timeout: "600"
spec:
  ingressClassName: nginx
  rules:
  - host: cvat.local
    http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: cvat-backend-service
            port:
              number: 8080
      - path: /
        pathType: Prefix
        backend:
          service:
            name: cvat-frontend-service
            port:
              number: 8000
"@ | kubectl apply -n cvat -f -
```

### 9. Create your admin account
```powershell
$BACKEND_POD = kubectl -n cvat get pod -l tier=backend,component=server -o jsonpath="{.items[0].metadata.name}"
kubectl -n cvat exec -it $BACKEND_POD -c cvat-backend -- python manage.py createsuperuser
```

### 10. Open CVAT
```
http://cvat.local/
```

---

## C) Useful Operations

### Verify routing
```bash
curl -i http://cvat.local/api/server/about   # Expect JSON, not HTML
kubectl -n cvat get pods,svc,ingress
```

### Quick access alternatives
```bash
# Port-forward (no Ingress):
kubectl -n cvat port-forward svc/cvat-frontend-service 8000:8000

# NodePort fallback:
kubectl -n cvat patch svc cvat-frontend-service --type='merge' -p '{"spec":{"type":"NodePort","ports":[{"port":8000,"targetPort":8000,"nodePort":30087}]}}'
```
Then open `http://<minikube-ip>:30087/`.

### Scale workers
```bash
kubectl -n cvat scale deployment cvat-backend-worker-annotation --replicas=4
```

### Upgrade CVAT
```bash
cd cvat
git pull
helm dependency update ./helm-chart
helm upgrade -n cvat cvat ./helm-chart -f ./helm-chart/values.yaml
```

### Uninstall
```bash
helm uninstall -n cvat cvat
kubectl delete ns cvat
```

---

## D) Optional Hardening

- Configure allowed hosts at install:
```bash
helm upgrade -n cvat cvat -i ./helm-chart   -f ./helm-chart/values.yaml   --set cvat.backend.allowedHosts="{cvat.local}"
```
- Increase upload limits (already in Ingress).
- Use TLS with nginx-ingress and mkcert if needed.
```
