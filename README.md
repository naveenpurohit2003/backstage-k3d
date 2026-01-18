# backstage-k3d

Setup Backstage on K3D using configs

## Prerequisites

- k3d installed and running
- kubectl configured to access your k3d cluster
- Helm 3.x installed
- Docker (for running k3d)

## Installation Steps

### 1. Create k3d Cluster

```bash
k3d cluster create backstage --ports "3000:3000@loadbalancer" --ports "7007:7007@loadbalancer"
```

### 2. Create Backstage Namespace

```bash
kubectl create namespace backstage
```

### 3. Add Backstage Helm Repository

```bash
helm repo add backstage https://backstage.io/charts
helm repo update
```

### 4. Create PostgreSQL Secret

Before installing Backstage, create the PostgreSQL secret:

```bash
kubectl apply -f backstage-postgresql-secret.yaml
```

The secret file contains credentials for PostgreSQL authentication. Update the passwords in `backstage-postgresql-secret.yaml` before applying:
- `admin-password`: PostgreSQL admin password
- `password`: Application user password
- `postgres-password`: Root postgres user password
- `user-password`: Additional user password (if needed)

### 5. Install Backstage with Helm

Install Backstage using the provided values file:

```bash
helm install backstage backstage/backstage -f values-backstage.yaml -n backstage
```

Or for upgrades:

```bash
helm upgrade --install backstage backstage/backstage -f values-backstage.yaml -n backstage
```

### 6. Verify the Installation

```bash
# Check if pods are running
kubectl get pods -n backstage

# Wait for all pods to be ready
kubectl wait --for=condition=ready pod -l app.kubernetes.io/name=backstage -n backstage --timeout=300s

# Check the service
kubectl get svc -n backstage
```

### 7. Access Backstage

Port forwarding to access locally:

```bash
kubectl port-forward -n backstage svc/backstage 3000:80 7007:7007
```

Then open your browser and navigate to:
- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:7007

## Configuration

### values-backstage.yaml

The `values-backstage.yaml` file contains:
- **App Configuration**: Frontend base URL and title
- **Backend Configuration**: API endpoint, PostgreSQL connection, authentication keys
- **CORS Settings**: Cross-origin request settings
- **Auth Providers**: Guest auth enabled for development
- **Catalog**: Entity locations and rules
- **PostgreSQL**: Database service configuration with persistent storage

### Update Passwords

1. Generate base64 encoded passwords:

```bash
echo -n "your-secure-password" | base64
```

2. Update the secret file:

```yaml
data:
  admin-password: "base64-encoded-password"
  password: "base64-encoded-password"
  postgres-password: "base64-encoded-password"
  user-password: "base64-encoded-password"
```

## Cleanup

To remove Backstage from your cluster:

```bash
helm uninstall backstage -n backstage
kubectl delete namespace backstage
k3d cluster delete backstage
```

## Troubleshooting

### Pods not starting

```bash
kubectl describe pod -n backstage
kubectl logs -n backstage -f deployment/backstage
```

### Database connection issues

Verify the PostgreSQL pod is running:

```bash
kubectl get pods -n backstage | grep postgresql
```

Check database credentials:

```bash
kubectl get secret backstage-postgresql -n backstage -o yaml
```

### Port forwarding issues

Ensure ports 3000 and 7007 are not already in use on your host machine.

## Notes

- This setup uses development authentication (guest provider) - not suitable for production
- Permission system is disabled for lab environments
- PostgreSQL data persists in a 2Gi volume
- Update authentication keys and CORS origin in `values-backstage.yaml` for your environment

