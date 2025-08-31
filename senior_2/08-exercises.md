# 🧪 Ejercicios Prácticos - DevOps y CI/CD

## 🎯 Objetivo

Aplicar todos los conceptos aprendidos en el módulo a través de ejercicios prácticos y proyectos reales.

---

## 🚀 Ejercicio 1: Pipeline de CI/CD Completo

### **Descripción**
Crear un pipeline completo de CI/CD que incluya build, test, security scan, y deployment.

### **Requisitos**
- Repositorio con aplicación Node.js/Express
- GitHub Actions o GitLab CI
- Docker y Docker Hub
- Kubernetes cluster (minikube/local)

### **Pasos**
1. **Configurar GitHub Actions**
```yaml
name: CI/CD Pipeline
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
      - run: npm ci && npm test
  
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: aquasecurity/trivy-action@master
        with:
          image-ref: 'app:latest'
          format: 'sarif'
  
  build:
    needs: [test, security]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Build Docker image
        run: docker build -t app:${{ github.sha }} .
      - name: Push to registry
        run: docker push app:${{ github.sha }}
  
  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Deploy to Kubernetes
        run: |
          kubectl set image deployment/app app=app:${{ github.sha }}
```

2. **Dockerfile optimizado**
```dockerfile
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

FROM node:18-alpine AS runtime
WORKDIR /app
COPY --from=builder /app/node_modules ./node_modules
COPY src ./src
USER node
EXPOSE 3000
CMD ["node", "src/app.js"]
```

3. **Kubernetes manifests**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: app
  template:
    metadata:
      labels:
        app: app
    spec:
      containers:
      - name: app
        image: app:latest
        ports:
        - containerPort: 3000
        resources:
          requests:
            memory: "128Mi"
            cpu: "100m"
          limits:
            memory: "256Mi"
            cpu: "200m"
        livenessProbe:
          httpGet:
            path: /health
            port: 3000
        readinessProbe:
          httpGet:
            path: /ready
            port: 3000
```

---

## 🔒 Ejercicio 2: Implementación de Seguridad

### **Descripción**
Implementar un pipeline de seguridad completo con escaneo de vulnerabilidades y gestión de secretos.

### **Requisitos**
- HashiCorp Vault
- Trivy
- SonarQube
- Falco

### **Pasos**
1. **Configurar Vault**
```bash
# Inicializar Vault
vault operator init
vault operator unseal

# Crear políticas
vault policy write app-policy -<<EOF
path "secret/data/app/*" {
  capabilities = ["read"]
}
EOF

# Crear secretos
vault kv put secret/app/database \
  username=admin \
  password=secure123 \
  host=db.example.com
```

2. **Integrar Trivy en CI/CD**
```yaml
- name: Security Scan
  uses: aquasecurity/trivy-action@master
  with:
    image-ref: 'app:latest'
    format: 'sarif'
    output: 'trivy-results.sarif'
    severity: 'CRITICAL,HIGH'
```

3. **Configurar SonarQube**
```yaml
- name: SonarQube Analysis
  uses: sonarqube-quality-gate-action@master
  env:
    SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
  with:
    args: >
      -Dsonar.projectKey=app
      -Dsonar.sources=src
      -Dsonar.tests=tests
```

---

## 📊 Ejercicio 3: Monitoreo y Observabilidad

### **Descripción**
Implementar un stack completo de monitoreo con Prometheus, Grafana y Jaeger.

### **Requisitos**
- Prometheus
- Grafana
- Jaeger
- Aplicación instrumentada

### **Pasos**
1. **Instrumentar aplicación**
```javascript
const prometheus = require('prom-client');
const { initTracer } = require('jaeger-client');

// Métricas Prometheus
const httpRequestsTotal = new prometheus.Counter({
  name: 'http_requests_total',
  help: 'Total HTTP requests',
  labelNames: ['method', 'route', 'status']
});

// Tracing Jaeger
const tracer = initTracer({
  serviceName: 'app',
  sampler: { type: 'const', param: 1 },
  reporter: { logSpans: true }
});

app.use((req, res, next) => {
  const span = tracer.startSpan('http_request');
  const start = Date.now();
  
  res.on('finish', () => {
    const duration = (Date.now() - start) / 1000;
    httpRequestsTotal.inc({
      method: req.method,
      route: req.route?.path || req.path,
      status: res.statusCode
    });
    span.setTag('http.status_code', res.statusCode);
    span.finish();
  });
  
  next();
});
```

2. **Configurar Prometheus**
```yaml
scrape_configs:
  - job_name: 'app'
    static_configs:
      - targets: ['app:3000']
    metrics_path: '/metrics'
    scrape_interval: 15s
```

3. **Dashboard Grafana**
```json
{
  "dashboard": {
    "title": "Application Metrics",
    "panels": [
      {
        "title": "HTTP Requests/sec",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(http_requests_total[5m])",
            "legendFormat": "{{method}} {{route}}"
          }
        ]
      }
    ]
  }
}
```

---

## 🐳 Ejercicio 4: Kubernetes Avanzado

### **Descripción**
Implementar una aplicación compleja en Kubernetes con múltiples servicios y configuraciones avanzadas.

### **Requisitos**
- Kubernetes cluster
- Helm
- Ingress controller
- Persistent storage

### **Pasos**
1. **Helm Chart**
```yaml
# Chart.yaml
apiVersion: v2
name: app
version: 1.0.0
description: A Helm chart for the application

# values.yaml
replicaCount: 3
image:
  repository: app
  tag: latest
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 3000

ingress:
  enabled: true
  className: nginx
  hosts:
    - host: app.local
      paths:
        - path: /
          pathType: Prefix

resources:
  requests:
    memory: 128Mi
    cpu: 100m
  limits:
    memory: 256Mi
    cpu: 200m

autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 10
  targetCPUUtilizationPercentage: 80
```

2. **StatefulSet con Persistent Storage**
```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: app-db
spec:
  serviceName: app-db
  replicas: 3
  selector:
    matchLabels:
      app: app-db
  template:
    metadata:
      labels:
        app: app-db
    spec:
      containers:
      - name: db
        image: postgres:13
        ports:
        - containerPort: 5432
        volumeMounts:
        - name: db-data
          mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:
  - metadata:
      name: db-data
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 10Gi
```

---

## 🔄 Ejercicio 5: GitOps con ArgoCD

### **Descripción**
Implementar un pipeline GitOps usando ArgoCD para gestión declarativa de aplicaciones.

### **Requisitos**
- ArgoCD
- Repositorio Git
- Kubernetes manifests

### **Pasos**
1. **Instalar ArgoCD**
```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

2. **Configurar Application**
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: app
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/user/repo
    targetRevision: HEAD
    path: k8s
  destination:
    server: https://kubernetes.default.svc
    namespace: app
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
    - CreateNamespace=true
```

3. **GitHub Actions para GitOps**
```yaml
- name: Update Kustomize
  run: |
    cd k8s
    kustomize edit set image app=app:${{ github.sha }}
    git config user.name "GitHub Actions"
    git config user.email "actions@github.com"
    git add .
    git commit -m "Update image to ${{ github.sha }}"
    git push
```

---

## 🧪 Ejercicio 6: Testing de Infraestructura

### **Descripción**
Implementar testing completo de infraestructura usando herramientas como Terratest y Inspec.

### **Requisitos**
- Terraform
- Terratest
- Inspec
- Test environment

### **Pasos**
1. **Terratest para Terraform**
```go
package test

import (
    "testing"
    "github.com/gruntwork-io/terratest/modules/terraform"
    "github.com/stretchr/testify/assert"
)

func TestTerraformBasicExample(t *testing.T) {
    terraformOptions := terraform.WithDefaultRetryableErrors(t, &terraform.Options{
        TerraformDir: "../",
        Vars: map[string]interface{}{
            "environment": "test",
        },
    })

    defer terraform.Destroy(t, terraformOptions)
    terraform.InitAndApply(t, terraformOptions)

    // Verificar recursos creados
    output := terraform.Output(t, terraformOptions, "instance_id")
    assert.NotEmpty(t, output)
}
```

2. **Inspec para Compliance**
```ruby
control 'kubernetes-001' do
  title 'Kubernetes API Security'
  desc 'Ensure Kubernetes API is secure'
  
  describe k8s_config_map(name: 'kube-proxy', namespace: 'kube-system') do
    its('data.mode') { should eq 'ipvs' }
  end
end
```

---

## 🔗 Próximos Pasos

### **Después de completar los ejercicios:**
- [Project Integrator](09-project-integrator.md)
- [Learning Metrics](10-learning-metrics.md)

---

*Contenido del Módulo 8: DevOps y CI/CD*  
*Archivo: 08-exercises.md*
