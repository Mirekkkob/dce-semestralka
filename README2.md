# DCE – Semestrální projekt (2. etapa: Kubernetes / Minikube)

Tento projekt představuje migraci třívrstvé webové aplikace z Docker Compose (1. etapa) do prostředí **Kubernetes** s lokálním nasazením v **Minikube**.

## Architektura aplikace

Aplikace se skládá ze tří hlavních komponent:

1. **`postgresqldb` (Databáze)**
   - Image: `postgres:18`
   - Typ: Stavová služba (`replicas: 1`)
   - Úložiště: `PersistentVolumeClaim` (`1Gi`, režim `ReadWriteOnce`) připojené na `/var/lib/postgresql`
   - Síť: Vnitřní `ClusterIP` na portu `5432`
   - Konfigurace: Proměnné prostředí načítané z `ConfigMap` (`postgres-config`)

2. **`backend` (PHP API / server)**
   - Image: `ghcr.io/mirekkkob/dce-backend:1.0`
   - Typ: Bezstavová služba (`replicas: 2`)
   - Kontrola zdraví: `readinessProbe` a `livenessProbe` na endpointu `/healthcheck` (port `5000`)
   - Síť: Vnitřní `ClusterIP` na portu `5000`

3. **`frontend` (Apache webový server)**
   - Image: `ghcr.io/mirekkkob/dce-frontend:1.0`
   - Typ: Bezstavová služba (`replicas: 2`)
   - Síť: `LoadBalancer` vystavující port `8080` (směrováno na `targetPort: 80` uvnitř kontejneru)

> **Poznámka ke škálování:**
> U bezstavových služeb (`backend` a `frontend`) je nastaven počet **`replicas: 2`**, aby bylo možné ověřit rozkládání zátěže (load balancing) a odolnost proti výpadku jednotlivého podu. Tento počet byl **limitován na 2 repliky z výkonnostních důvodů mého PC**.
>
> Databáze `postgresqldb` je ponechána na **`replicas: 1`**, protože využívá `PersistentVolumeClaim` v režimu `ReadWriteOnce`.

---

## Struktura Kubernetes manifestů (`k8s/`)

Manifesty jsou rozděleny a očíslovány podle pořadí nasazení:

```text
k8s/
├── 01-configmap.yml      # Konfigurační proměnné pro databázi (uživatel, heslo, název DB)
├── 02-postgres-pvc.yml   # Žádost o trvalé úložiště (PersistentVolumeClaim, 1Gi)
├── 03-postgres.yml       # Deployment + ClusterIP Service pro PostgreSQL
├── 04-backend.yml        # Deployment (2 repliky, probes) + ClusterIP Service pro backend
└── 05-frontend.yml       # Deployment (2 repliky) + LoadBalancer Service pro frontend
```

---

## Návod ke spuštění v Minikube

### 1. Předpoklady
- Nainstalovaný **Docker Desktop** (spuštěný)
- Nainstalovaný **Minikube** a **`kubectl`**

### 2. Spuštění clusteru
```powershell
minikube start
```

### 3. Nasazení aplikace
Ze složky projektu spusťte:
```powershell
kubectl apply -f k8s/
```

### 4. Ověření stavu podů, služeb a úložiště
Počkejte několik sekund, než se stáhnou obrazy a projdou `readinessProbe` kontroly, poté stav zkontrolujte:
```powershell
kubectl get pods,svc,pvc
```
Očekávaný stav:
- `postgresqldb` – 1 pod (`Running`, každý `1/1`)
- `backend` – 2 pody (`Running`, každý `1/1`)
- `frontend` – 2 pody (`Running`, každý `1/1`)
- `persistentvolumeclaim/postgres-pvc` – stav `Bound`

### 5. Otevření aplikace v prohlížeči
Protože `frontend` je typu `LoadBalancer`, v prostředí Minikube ho zpřístupníte příkazem:
```powershell
minikube service frontend
```
Příkaz vypíše lokální URL adresu (např. `http://127.0.0.1:XXXXX`) a otevře ji v prohlížeči. Okno terminálu nechte po dobu testování otevřené.

---

## Užitečné příkazy a úklid

- **Živé sledování stavu podů:**
  ```powershell
  kubectl get pods -w
  ```
- **Změna počtu replik za běhu (např. ruční škálování):**
  ```powershell
  kubectl scale deployment backend --replicas=5
  kubectl scale deployment frontend --replicas=5
  ```
- **Odstranění aplikace z clusteru:**
  ```powershell
  kubectl delete -f k8s/
  ```