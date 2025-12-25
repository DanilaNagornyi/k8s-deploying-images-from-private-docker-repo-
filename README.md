# Deploying Images from Private Docker Registry in Kubernetes

![Kubernetes](https://img.shields.io/badge/kubernetes-%23326ce5.svg?style=for-the-badge&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Minikube](https://img.shields.io/badge/minikube-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)

A practical guide to deploying container images from private Docker registries (Docker Hub, AWS ECR, etc.) in Kubernetes using `imagePullSecrets`.

## 📋 Overview

This project demonstrates how to:
- Authenticate Kubernetes with private Docker registries
- Create Docker registry secrets from credentials or config files
- Use `imagePullSecrets` in deployments to pull private images
- Work with AWS ECR and other private registries

## 🏗️ Architecture

```
Private Docker Registry (AWS ECR / Docker Hub / etc.)
    ↓
Docker Registry Secret (imagePullSecret)
    ↓
Kubernetes Deployment
    ↓
Pull Private Image → Create Pod
```

## 📁 Project Structure

```
.
├── docker-secret.yaml         # Kubernetes Secret for Docker registry
├── my-app-deployment.yaml     # Deployment using imagePullSecrets
└── cli-commands.md            # Reference commands
```

## 🚀 Quick Start

### Prerequisites

- Kubernetes cluster (Minikube, EKS, GKE, etc.)
- `kubectl` configured
- Docker installed locally
- Access to a private Docker registry

## 🔐 Method 1: Create Secret from Docker Config File

### Step 1: Login to Private Registry

**For Docker Hub:**
```bash
docker login -u <username> -p <password>
```

**For AWS ECR:**
```bash
aws ecr get-login-password --region <region> | docker login --username AWS --password-stdin <aws_account_id>.dkr.ecr.<region>.amazonaws.com
```

**For other registries:**
```bash
docker login <registry-url> -u <username> -p <password>
```

### Step 2: Locate Docker Config File

After login, Docker creates a config file:
- **Linux/Mac:** `~/.docker/config.json`
- **Windows:** `%USERPROFILE%\.docker\config.json`

**If using Minikube**, copy config from Minikube VM:
```bash
minikube cp minikube:/home/docker/.docker/config.json ~/.docker/config.json
```

### Step 3: Create Kubernetes Secret

```bash
kubectl create secret generic my-registry-key \
  --from-file=.dockerconfigjson=~/.docker/config.json \
  --type=kubernetes.io/dockerconfigjson
```

### Step 4: Verify Secret

```bash
kubectl get secret my-registry-key
kubectl describe secret my-registry-key
```

## 🔑 Method 2: Create Secret from Credentials Directly

Create secret without config file:

```bash
kubectl create secret docker-registry my-registry-key \
  --docker-server=<registry-url> \
  --docker-username=<username> \
  --docker-password=<password> \
  --docker-email=<email>
```

**Examples:**

**Docker Hub:**
```bash
kubectl create secret docker-registry my-registry-key \
  --docker-server=https://index.docker.io/v1/ \
  --docker-username=myuser \
  --docker-password=mypassword \
  --docker-email=myemail@example.com
```

**AWS ECR:**
```bash
kubectl create secret docker-registry my-registry-key \
  --docker-server=123456789.dkr.ecr.us-east-1.amazonaws.com \
  --docker-username=AWS \
  --docker-password=$(aws ecr get-login-password --region us-east-1)
```

## 📦 Method 3: Create Secret from YAML

Manually create secret using base64-encoded config:

### Step 1: Encode Docker Config

```bash
cat ~/.docker/config.json | base64
```

### Step 2: Create Secret YAML

Update `docker-secret.yaml`:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: my-registry-key
type: kubernetes.io/dockerconfigjson
data:
  .dockerconfigjson: <base64-encoded-config>
```

### Step 3: Apply Secret

```bash
kubectl apply -f docker-secret.yaml
```

## 🚢 Deploy Application with Private Image

### Update Deployment Configuration

Edit `my-app-deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
  labels:
    app: my-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      imagePullSecrets:
      - name: my-registry-key
      containers:
      - name: my-app
        image: <your-private-registry>/my-app:1.0
        imagePullPolicy: Always
        ports:
        - containerPort: 3000
```

**Key configuration:**
- `imagePullSecrets` - references the Docker registry secret
- `image` - private image URL
- `imagePullPolicy: Always` - always pull latest image

### Deploy Application

```bash
kubectl apply -f my-app-deployment.yaml
```

## 🔍 Verification & Troubleshooting

### Check Deployment Status

```bash
# Check deployments
kubectl get deployments

# Check pods
kubectl get pods

# Watch pod creation
kubectl get pods -w
```

### View Pod Details

```bash
# Describe pod to see image pull status
kubectl describe pod <pod-name>

# Check pod logs
kubectl logs <pod-name>
```

### Common Issues

#### ImagePullBackOff Error

```bash
kubectl describe pod <pod-name>
```

**Possible causes:**
- Invalid credentials in secret
- Secret name mismatch in deployment
- Registry URL incorrect
- Image doesn't exist
- Network connectivity issues

#### Invalid Secret Format

```bash
# Check secret contents
kubectl get secret my-registry-key -o yaml

# Check base64 encoding
kubectl get secret my-registry-key -o jsonpath='{.data.\.dockerconfigjson}' | base64 -d
```

#### AWS ECR Token Expiration

AWS ECR tokens expire after 12 hours. Options:
1. Recreate secret regularly
2. Use AWS IAM roles for service accounts (IRSA)
3. Use external secrets manager

### Debug Commands

```bash
# Access Minikube SSH (if using Minikube)
minikube ssh

# Check if image can be pulled manually
docker pull <your-private-image>

# Test registry credentials
docker login <registry-url> -u <username> -p <password>
```

## 📊 Secret Management Best Practices

1. **Use RBAC** - Restrict secret access
   ```bash
   kubectl create rolebinding dev-view-secrets \
     --clusterrole=view \
     --user=developer \
     --namespace=default
   ```

2. **Use Namespaces** - Isolate secrets per environment
   ```bash
   kubectl create secret docker-registry my-registry-key \
     --docker-server=... \
     --namespace=production
   ```

3. **External Secrets** - Use external secret managers
   - AWS Secrets Manager
   - HashiCorp Vault
   - Azure Key Vault
   - External Secrets Operator

4. **Rotate Credentials** - Regularly update registry credentials
   ```bash
   kubectl delete secret my-registry-key
   kubectl create secret docker-registry my-registry-key ...
   ```

5. **Encrypt at Rest** - Enable encryption for Kubernetes secrets

## 🔄 AWS ECR Integration

### Create ECR Repository

```bash
aws ecr create-repository --repository-name my-app --region us-east-1
```

### Tag and Push Image

```bash
# Tag image
docker tag my-app:1.0 123456789.dkr.ecr.us-east-1.amazonaws.com/my-app:1.0

# Login to ECR
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin \
  123456789.dkr.ecr.us-east-1.amazonaws.com

# Push image
docker push 123456789.dkr.ecr.us-east-1.amazonaws.com/my-app:1.0
```

### Update Deployment

```yaml
spec:
  containers:
  - name: my-app
    image: 123456789.dkr.ecr.us-east-1.amazonaws.com/my-app:1.0
```

## 🧹 Cleanup

```bash
# Delete deployment
kubectl delete -f my-app-deployment.yaml

# Delete secret
kubectl delete secret my-registry-key

# Or delete everything
kubectl delete deployment my-app
kubectl delete secret my-registry-key
```

## 📚 Additional Resources

- [Kubernetes Pull Image from Private Registry](https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/)
- [Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
- [AWS ECR Documentation](https://docs.aws.amazon.com/ecr/)
- [Docker Hub Private Repositories](https://docs.docker.com/docker-hub/repos/)

## 💡 Tips

- Always use `imagePullPolicy: Always` for development to get latest images
- Use specific image tags (not `latest`) in production
- Consider using admission controllers to enforce imagePullSecrets
- Monitor ECR/registry costs for private repositories
- Use image scanning for security vulnerabilities

## 🔒 Security Notes

⚠️ **Important:**
- Never commit secrets to version control
- Use `.gitignore` for config files containing credentials
- Rotate credentials regularly
- Use least-privilege access for registry credentials
- Enable image scanning in registries
- Use signed images in production

## 📄 License

This project is for educational purposes.
