# ☁️ Cloud Deployment

## 🎯 Objetivo

Dominar el despliegue de aplicaciones en plataformas cloud, implementar infraestructura como código (IaC), y optimizar costos en entornos de producción.

---

## 🚀 AWS (Amazon Web Services)

### **EKS (Elastic Kubernetes Service)**

#### **Crear Cluster EKS**

```bash
# Instalar eksctl
curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp
sudo mv /tmp/eksctl /usr/local/bin

# Crear cluster EKS
eksctl create cluster \
  --name my-cluster \
  --region us-west-2 \
  --nodegroup-name standard-workers \
  --node-type t3.medium \
  --nodes 3 \
  --nodes-min 1 \
  --nodes-max 4 \
  --managed

# Configurar kubectl
aws eks update-kubeconfig --region us-west-2 --name my-cluster
```

#### **EKS con Terraform**

```hcl
# main.tf
provider "aws" {
  region = "us-west-2"
}

module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "~> 19.0"

  cluster_name    = "my-cluster"
  cluster_version = "1.28"

  cluster_endpoint_public_access = true

  vpc_id     = module.vpc.vpc_id
  subnet_ids = module.vpc.private_subnets

  eks_managed_node_groups = {
    general = {
      desired_size = 3
      min_size     = 1
      max_size     = 5

      instance_types = ["t3.medium"]
      capacity_type  = "ON_DEMAND"
    }
  }
}

module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"

  name = "eks-vpc"
  cidr = "10.0.0.0/16"

  azs             = ["us-west-2a", "us-west-2b", "us-west-2c"]
  private_subnets = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24"]
  public_subnets  = ["10.0.101.0/24", "10.0.102.0/24", "10.0.103.0/24"]

  enable_nat_gateway = true
  single_nat_gateway = true

  enable_dns_hostnames = true
  enable_dns_support   = true
}
```

#### **ECR (Elastic Container Registry)**

```bash
# Crear repositorio ECR
aws ecr create-repository \
  --repository-name my-app \
  --region us-west-2

# Autenticarse con ECR
aws ecr get-login-password --region us-west-2 | docker login --username AWS --password-stdin $AWS_ACCOUNT_ID.dkr.ecr.us-west-2.amazonaws.com

# Construir y etiquetar imagen
docker build -t my-app .
docker tag my-app:latest $AWS_ACCOUNT_ID.dkr.ecr.us-west-2.amazonaws.com/my-app:latest

# Subir imagen
docker push $AWS_ACCOUNT_ID.dkr.ecr.us-west-2.amazonaws.com/my-app:latest
```

#### **Load Balancer Controller**

```yaml
# instalar AWS Load Balancer Controller
kubectl apply -k "github.com/aws/eks-charts/stable/aws-load-balancer-controller//crds?ref=master"

helm repo add eks https://aws.github.io/eks-charts
helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=my-cluster \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller

# Service con LoadBalancer
apiVersion: v1
kind: Service
metadata:
  name: my-app-service
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: nlb
    service.beta.kubernetes.io/aws-load-balancer-scheme: internet-facing
spec:
  type: LoadBalancer
  ports:
  - port: 80
    targetPort: 80
  selector:
    app: my-app
```

### **ECS (Elastic Container Service)**

#### **Task Definition**

```json
{
  "family": "my-app",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "256",
  "memory": "512",
  "executionRoleArn": "arn:aws:iam::123456789012:role/ecsTaskExecutionRole",
  "containerDefinitions": [
    {
      "name": "my-app",
      "image": "123456789012.dkr.ecr.us-west-2.amazonaws.com/my-app:latest",
      "portMappings": [
        {
          "containerPort": 80,
          "protocol": "tcp"
        }
      ],
      "environment": [
        {
          "name": "NODE_ENV",
          "value": "production"
        }
      ],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/my-app",
          "awslogs-region": "us-west-2",
          "awslogs-stream-prefix": "ecs"
        }
      }
    }
  ]
}
```

#### **Service ECS**

```bash
# Crear servicio ECS
aws ecs create-service \
  --cluster my-cluster \
  --service-name my-app-service \
  --task-definition my-app:1 \
  --desired-count 3 \
  --launch-type FARGATE \
  --network-configuration "awsvpcConfiguration={subnets=[subnet-12345,subnet-67890],securityGroups=[sg-12345],assignPublicIp=ENABLED}" \
  --load-balancers "targetGroupArn=arn:aws:elasticloadbalancing:us-west-2:123456789012:targetgroup/my-app-tg/1234567890123456,containerName=my-app,containerPort=80"
```

---

## ☁️ Google Cloud Platform

### **GKE (Google Kubernetes Engine)**

#### **Crear Cluster GKE**

```bash
# Crear cluster GKE
gcloud container clusters create my-cluster \
  --zone us-central1-a \
  --num-nodes 3 \
  --machine-type e2-medium \
  --enable-autoscaling \
  --min-nodes 1 \
  --max-nodes 5 \
  --enable-autorepair \
  --enable-autoupgrade

# Configurar kubectl
gcloud container clusters get-credentials my-cluster --zone us-central1-a
```

#### **GKE con Terraform**

```hcl
# main.tf
provider "google" {
  project = "my-project"
  region  = "us-central1"
}

resource "google_container_cluster" "primary" {
  name     = "my-cluster"
  location = "us-central1-a"

  remove_default_node_pool = true
  initial_node_count       = 1

  master_auth {
    username = ""
    password = ""

    client_certificate_config {
      issue_client_certificate = false
    }
  }
}

resource "google_container_node_pool" "primary_nodes" {
  name       = "my-node-pool"
  location   = "us-central1-a"
  cluster    = google_container_cluster.primary.name
  node_count = 3

  autoscaling {
    min_node_count = 1
    max_node_count = 5
  }

  node_config {
    machine_type = "e2-medium"

    metadata = {
      disable-legacy-endpoints = "true"
    }

    oauth_scopes = [
      "https://www.googleapis.com/auth/logging.write",
      "https://www.googleapis.com/auth/monitoring",
    ]
  }
}
```

#### **Cloud Run**

```bash
# Construir y subir imagen
gcloud builds submit --tag gcr.io/my-project/my-app

# Desplegar en Cloud Run
gcloud run deploy my-app \
  --image gcr.io/my-project/my-app \
  --platform managed \
  --region us-central1 \
  --allow-unauthenticated \
  --port 80 \
  --memory 512Mi \
  --cpu 1 \
  --max-instances 10
```

#### **Cloud Run con Terraform**

```hcl
resource "google_cloud_run_service" "my_app" {
  name     = "my-app"
  location = "us-central1"

  template {
    spec {
      containers {
        image = "gcr.io/my-project/my-app"
        
        resources {
          limits = {
            cpu    = "1000m"
            memory = "512Mi"
          }
        }
      }
    }
  }

  traffic {
    percent         = 100
    latest_revision = true
  }
}

resource "google_cloud_run_service_iam_member" "public" {
  location = google_cloud_run_service.my_app.location
  service  = google_cloud_run_service.my_app.name
  role     = "roles/run.invoker"
  member   = "allUsers"
}
```

---

## 🔷 Azure

### **AKS (Azure Kubernetes Service)**

#### **Crear Cluster AKS**

```bash
# Crear grupo de recursos
az group create --name my-resource-group --location eastus

# Crear cluster AKS
az aks create \
  --resource-group my-resource-group \
  --name my-cluster \
  --node-count 3 \
  --node-vm-size Standard_DS2_v2 \
  --enable-addons monitoring \
  --generate-ssh-keys

# Configurar kubectl
az aks get-credentials --resource-group my-resource-group --name my-cluster
```

#### **AKS con Terraform**

```hcl
# main.tf
provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "rg" {
  name     = "my-resource-group"
  location = "East US"
}

resource "azurerm_kubernetes_cluster" "aks" {
  name                = "my-cluster"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  dns_prefix          = "mycluster"

  default_node_pool {
    name       = "default"
    node_count = 3
    vm_size    = "Standard_DS2_v2"
  }

  identity {
    type = "SystemAssigned"
  }

  addon_profile {
    oms_agent {
      enabled                    = true
      log_analytics_workspace_id = azurerm_log_analytics_workspace.workspace.id
    }
  }
}

resource "azurerm_log_analytics_workspace" "workspace" {
  name                = "my-workspace"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  sku                 = "PerGB2018"
}
```

#### **Container Instances**

```bash
# Desplegar contenedor en ACI
az container create \
  --resource-group my-resource-group \
  --name my-app \
  --image my-app:latest \
  --dns-name-label my-app-dns \
  --ports 80 \
  --environment-variables NODE_ENV=production
```

---

## 🏗️ Infrastructure as Code (IaC)

### **Terraform**

#### **Estructura de Proyecto**

```
terraform/
├── main.tf
├── variables.tf
├── outputs.tf
├── providers.tf
├── modules/
│   ├── vpc/
│   ├── eks/
│   └── rds/
└── environments/
    ├── dev/
    ├── staging/
    └── production/
```

#### **Variables y Outputs**

```hcl
# variables.tf
variable "environment" {
  description = "Environment name"
  type        = string
  default     = "dev"
}

variable "project_name" {
  description = "Project name"
  type        = string
}

variable "region" {
  description = "AWS region"
  type        = string
  default     = "us-west-2"
}

# outputs.tf
output "cluster_endpoint" {
  description = "Endpoint for EKS control plane"
  value       = module.eks.cluster_endpoint
}

output "cluster_security_group_id" {
  description = "Security group ID attached to the EKS cluster"
  value       = module.eks.cluster_security_group_id
}

output "cluster_iam_role_name" {
  description = "IAM role name associated with EKS cluster"
  value       = module.eks.cluster_iam_role_name
}
```

#### **Módulos Reutilizables**

```hcl
# modules/vpc/main.tf
module "vpc" {
  source = "terraform-aws-modules/vpc/aws"

  name = "${var.project_name}-vpc"
  cidr = var.vpc_cidr

  azs             = var.availability_zones
  private_subnets = var.private_subnet_cidrs
  public_subnets  = var.public_subnet_cidrs

  enable_nat_gateway = true
  single_nat_gateway = true

  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = var.tags
}
```

### **CloudFormation (AWS)**

#### **Template YAML**

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: 'EKS Cluster with Node Groups'

Parameters:
  ClusterName:
    Type: String
    Default: my-cluster
    Description: Name of the EKS cluster

Resources:
  EKSCluster:
    Type: AWS::EKS::Cluster
    Properties:
      Name: !Ref ClusterName
      RoleArn: !GetAtt EKSClusterRole.Arn
      Version: '1.28'
      ResourcesVpcConfig:
        SecurityGroupIds:
          - !Ref EKSClusterSecurityGroup
        SubnetIds:
          - !Ref PrivateSubnet1
          - !Ref PrivateSubnet2

  EKSClusterRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal:
              Service: eks.amazonaws.com
            Action: sts:AssumeRole
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/AmazonEKSClusterPolicy

  EKSClusterSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: Security group for EKS cluster
      VpcId: !Ref VPC
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 443
          ToPort: 443
          CidrIp: 0.0.0.0/0
```

---

## 🔄 CI/CD en la Nube

### **GitHub Actions con AWS**

```yaml
name: Deploy to AWS

on:
  push:
    branches: [ main ]

env:
  AWS_REGION: us-west-2
  ECR_REPOSITORY: my-app
  EKS_CLUSTER: my-cluster

jobs:
  deploy:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v4
    
    - name: Configure AWS credentials
      uses: aws-actions/configure-aws-credentials@v4
      with:
        aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
        aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        aws-region: ${{ env.AWS_REGION }}
    
    - name: Login to Amazon ECR
      id: login-ecr
      uses: aws-actions/amazon-ecr-login@v2
    
    - name: Build, tag, and push image to Amazon ECR
      env:
        ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
        IMAGE_TAG: ${{ github.sha }}
      run: |
        docker build -t $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG .
        docker push $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG
    
    - name: Update kubeconfig
      run: aws eks update-kubeconfig --region ${{ env.AWS_REGION }} --name ${{ env.EKS_CLUSTER }}
    
    - name: Deploy to EKS
      run: |
        kubectl set image deployment/my-app my-app=$ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG
        kubectl rollout status deployment/my-app
```

### **GitLab CI con GCP**

```yaml
stages:
  - build
  - deploy

variables:
  GCP_PROJECT_ID: "my-project"
  GKE_CLUSTER_NAME: "my-cluster"
  GKE_CLUSTER_ZONE: "us-central1-a"

build:
  stage: build
  image: docker:20.10.16
  services:
    - docker:20.10.16-dind
  script:
    - docker build -t gcr.io/$GCP_PROJECT_ID/my-app:$CI_COMMIT_SHA .
    - echo $GCP_SERVICE_ACCOUNT_KEY | base64 -d > /tmp/gcp-key.json
    - gcloud auth activate-service-account --key-file=/tmp/gcp-key.json
    - gcloud config set project $GCP_PROJECT_ID
    - gcloud auth configure-docker
    - docker push gcr.io/$GCP_PROJECT_ID/my-app:$CI_COMMIT_SHA

deploy:
  stage: deploy
  image: google/cloud-sdk:latest
  script:
    - echo $GCP_SERVICE_ACCOUNT_KEY | base64 -d > /tmp/gcp-key.json
    - gcloud auth activate-service-account --key-file=/tmp/gcp-key.json
    - gcloud config set project $GCP_PROJECT_ID
    - gcloud container clusters get-credentials $GKE_CLUSTER_NAME --zone=$GKE_CLUSTER_ZONE
    - kubectl set image deployment/my-app my-app=gcr.io/$GCP_PROJECT_ID/my-app:$CI_COMMIT_SHA
    - kubectl rollout status deployment/my-app
  only:
    - main
```

---

## 💰 Optimización de Costos

### **Estrategias de Ahorro**

#### **AWS**
```bash
# Usar Spot Instances
eksctl create nodegroup \
  --cluster my-cluster \
  --region us-west-2 \
  --name spot-workers \
  --node-type t3.medium \
  --nodes 3 \
  --nodes-min 1 \
  --nodes-max 5 \
  --spot

# Configurar Auto Scaling
kubectl autoscale deployment my-app --cpu-percent=70 --min=1 --max=10
```

#### **GCP**
```bash
# Usar Preemptible VMs
gcloud container node-pools create preemptible-pool \
  --cluster my-cluster \
  --zone us-central1-a \
  --preemptible \
  --num-nodes 3 \
  --enable-autoscaling \
  --min-nodes 1 \
  --max-nodes 5
```

#### **Azure**
```bash
# Usar Spot Instances
az aks nodepool add \
  --resource-group my-resource-group \
  --cluster-name my-cluster \
  --name spotpool \
  --node-count 3 \
  --node-vm-size Standard_DS2_v2 \
  --priority Spot \
  --eviction-policy Delete \
  --spot-max-price -1
```

### **Monitoreo de Costos**

#### **AWS Cost Explorer**
```bash
# Instalar AWS Cost Explorer
aws ce get-cost-and-usage \
  --time-period Start=2024-01-01,End=2024-01-31 \
  --granularity MONTHLY \
  --metrics BlendedCost \
  --group-by Type=DIMENSION,Key=SERVICE
```

#### **GCP Billing**
```bash
# Ver costos por proyecto
gcloud billing projects describe my-project --billing-account=XXXXXX-XXXXXX-XXXXXX

# Exportar datos de billing
gcloud billing accounts list
```

---

## 🔒 Seguridad en la Nube

### **IAM y Políticas**

#### **AWS IAM**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "eks:DescribeCluster",
        "eks:ListClusters"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "ecr:GetAuthorizationToken",
        "ecr:BatchCheckLayerAvailability",
        "ecr:GetDownloadUrlForLayer",
        "ecr:BatchGetImage"
      ],
      "Resource": "*"
    }
  ]
}
```

#### **GCP IAM**
```bash
# Crear Service Account
gcloud iam service-accounts create my-app-sa \
  --display-name="My App Service Account"

# Asignar roles
gcloud projects add-iam-policy-binding my-project \
  --member="serviceAccount:my-app-sa@my-project.iam.gserviceaccount.com" \
  --role="roles/container.developer"
```

### **Network Security**

#### **Security Groups (AWS)**
```hcl
resource "aws_security_group" "eks_cluster" {
  name_prefix = "eks-cluster"
  vpc_id      = module.vpc.vpc_id

  ingress {
    from_port = 443
    to_port   = 443
    protocol  = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

---

## 🧪 Ejercicios Prácticos

### **Ejercicio 1: Despliegue en EKS**
Crear un cluster EKS y desplegar una aplicación.

### **Ejercicio 2: GKE con Terraform**
Implementar infraestructura como código para GKE.

### **Ejercicio 3: Multi-Cloud Deployment**
Desplegar la misma aplicación en AWS y GCP.

### **Ejercicio 4: Cost Optimization**
Implementar estrategias de ahorro de costos.

### **Ejercicio 5: Security Hardening**
Configurar seguridad avanzada en clusters cloud.

---

## 🔗 Próximos Pasos

### **Después de dominar Cloud Deployment:**
- [Monitoring & Observability](06-monitoring-observability.md)
- [Security in DevOps](07-security-devops.md)

### **Recursos Adicionales:**
- [AWS EKS Documentation](https://docs.aws.amazon.com/eks/)
- [Google GKE Documentation](https://cloud.google.com/kubernetes-engine/docs)
- [Azure AKS Documentation](https://docs.microsoft.com/en-us/azure/aks/)
- [Terraform Documentation](https://www.terraform.io/docs)

---

*Contenido del Módulo 8: DevOps y CI/CD*  
*Archivo: 05-cloud-deployment.md*
