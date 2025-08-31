# 🔄 CI/CD Pipelines

## 🎯 Objetivo

Implementar pipelines de Integración y Despliegue Continuo robustos, automatizar el proceso de desarrollo desde el commit hasta la producción, y establecer flujos de trabajo eficientes para equipos de desarrollo.

---

## 📚 Conceptos Fundamentales

### **¿Qué es CI/CD?**

- **CI (Continuous Integration)**: Integración continua del código en un repositorio compartido
- **CD (Continuous Delivery/Deployment)**: Entrega y despliegue continuo de software

### **Beneficios del CI/CD**

- **Automatización**: Reduce errores humanos y acelera el proceso
- **Calidad**: Testing automático en cada cambio
- **Rapidez**: Despliegues más frecuentes y confiables
- **Colaboración**: Mejor integración entre equipos
- **Seguridad**: Validaciones automáticas de seguridad

---

## 🏗️ Arquitectura de CI/CD

### **Flujo Básico**

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   Developer │    │   Git Push  │    │   CI/CD     │    │  Production │
│   Code      │───▶│   to Repo   │───▶│   Pipeline  │───▶│  Deployment │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
                           │                   │
                           ▼                   ▼
                    ┌─────────────┐    ┌─────────────┐
                    │   Testing   │    │   Security  │
                    │   (Unit,    │    │   Scanning  │
                    │   Integration)│   │   & Audit   │
                    └─────────────┘    └─────────────┘
```

### **Componentes del Pipeline**

1. **Source Control**: Git, GitHub, GitLab, Bitbucket
2. **Build System**: Docker, npm, Maven, Gradle
3. **Testing**: Jest, Supertest, Cypress, Selenium
4. **Security**: Snyk, OWASP ZAP, Trivy
5. **Deployment**: Kubernetes, Docker Swarm, Cloud Platforms

---

## 🚀 GitHub Actions

### **¿Qué es GitHub Actions?**

GitHub Actions es una plataforma de CI/CD integrada en GitHub que permite automatizar workflows directamente desde el repositorio.

### **Estructura de Workflow**

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

env:
  NODE_VERSION: '18'
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run tests
        run: npm test
      
      - name: Run security scan
        run: npm run security:scan

  build:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v4
      
      - name: Build Docker image
        run: docker build -t ${{ env.IMAGE_NAME }}:${{ github.sha }} .
      
      - name: Push to registry
        run: docker push ${{ env.IMAGE_NAME }}:${{ github.sha }}

  deploy:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - name: Deploy to production
        run: echo "Deploying to production..."
```

### **Workflows Avanzados**

#### **Matrix Builds**
```yaml
jobs:
  test:
    strategy:
      matrix:
        node-version: [16, 18, 20]
        os: [ubuntu-latest, windows-latest]
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
```

#### **Dependencias entre Jobs**
```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Run tests
        run: npm test

  build:
    needs: test  # Solo se ejecuta si test pasa
    runs-on: ubuntu-latest
    steps:
      - name: Build application
        run: npm run build

  deploy:
    needs: [test, build]  # Necesita que ambos pasen
    runs-on: ubuntu-latest
    steps:
      - name: Deploy
        run: npm run deploy
```

---

## 🔧 Jenkins

### **¿Qué es Jenkins?**

Jenkins es un servidor de automatización open-source que soporta la construcción, despliegue y automatización de cualquier proyecto.

### **Jenkinsfile Declarativo**

```groovy
pipeline {
    agent any
    
    environment {
        NODE_VERSION = '18'
        DOCKER_IMAGE = 'my-app'
        DOCKER_TAG = 'latest'
    }
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        
        stage('Install Dependencies') {
            steps {
                sh 'npm ci'
            }
        }
        
        stage('Run Tests') {
            steps {
                sh 'npm test'
            }
            post {
                always {
                    publishTestResults testResultsPattern: 'test-results.xml'
                }
            }
        }
        
        stage('Security Scan') {
            steps {
                sh 'npm run security:scan'
            }
        }
        
        stage('Build Docker Image') {
            when {
                branch 'main'
            }
            steps {
                sh 'docker build -t ${DOCKER_IMAGE}:${DOCKER_TAG} .'
            }
        }
        
        stage('Deploy to Production') {
            when {
                branch 'main'
            }
            steps {
                sh 'kubectl apply -f k8s/'
            }
        }
    }
    
    post {
        always {
            cleanWs()
        }
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}
```

### **Jenkins Scripted Pipeline**

```groovy
node {
    def dockerImage
    
    stage('Checkout') {
        checkout scm
    }
    
    stage('Setup Environment') {
        sh 'node --version'
        sh 'npm --version'
    }
    
    stage('Install Dependencies') {
        sh 'npm ci'
    }
    
    stage('Run Tests') {
        try {
            sh 'npm test'
        } catch (Exception e) {
            echo "Tests failed: ${e.getMessage()}"
            currentBuild.result = 'FAILURE'
            throw e
        }
    }
    
    stage('Build Docker Image') {
        if (env.BRANCH_NAME == 'main') {
            dockerImage = docker.build("my-app:${env.BUILD_NUMBER}")
        }
    }
    
    stage('Deploy') {
        if (env.BRANCH_NAME == 'main') {
            sh "kubectl set image deployment/my-app my-app=my-app:${env.BUILD_NUMBER}"
        }
    }
}
```

---

## 🔄 GitLab CI

### **¿Qué es GitLab CI?**

GitLab CI es un sistema de integración continua integrado en GitLab que permite automatizar el testing y despliegue de código.

### **.gitlab-ci.yml**

```yaml
stages:
  - test
  - build
  - deploy

variables:
  NODE_VERSION: "18"
  DOCKER_DRIVER: overlay2
  DOCKER_TLS_CERTDIR: "/certs"

cache:
  paths:
    - node_modules/

test:
  stage: test
  image: node:18-alpine
  script:
    - npm ci
    - npm run lint
    - npm test
    - npm run test:coverage
  coverage: '/All files[^|]*\|[^|]*\s+([\d\.]+)/'
  artifacts:
    reports:
      coverage_report:
        coverage_format: cobertura
        path: coverage/cobertura-coverage.xml
      junit: test-results.xml
    paths:
      - coverage/
      - test-results.xml
    expire_in: 1 week

build:
  stage: build
  image: docker:20.10.16
  services:
    - docker:20.10.16-dind
  variables:
    DOCKER_HOST: tcp://docker:2376
    DOCKER_TLS_CERTDIR: "/certs"
  script:
    - docker build -t $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA .
    - docker push $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
  only:
    - main
    - develop

deploy:staging:
  stage: deploy
  image: alpine/helm:3.12.0
  script:
    - helm upgrade --install my-app-staging ./helm-chart
      --set image.tag=$CI_COMMIT_SHA
      --set environment=staging
  environment:
    name: staging
    url: https://staging.myapp.com
  only:
    - develop

deploy:production:
  stage: deploy
  image: alpine/helm:3.12.0
  script:
    - helm upgrade --install my-app ./helm-chart
      --set image.tag=$CI_COMMIT_SHA
      --set environment=production
  environment:
    name: production
    url: https://myapp.com
  when: manual
  only:
    - main
```

---

## 🧪 Testing en Pipelines

### **Tipos de Testing**

#### **Unit Testing**
```yaml
- name: Run unit tests
  run: npm run test:unit

- name: Generate coverage report
  run: npm run test:coverage

- name: Upload coverage to Codecov
  uses: codecov/codecov-action@v3
  with:
    file: ./coverage/lcov.info
```

#### **Integration Testing**
```yaml
- name: Start test database
  run: docker-compose -f docker-compose.test.yml up -d db

- name: Run integration tests
  run: npm run test:integration

- name: Stop test database
  run: docker-compose -f docker-compose.test.yml down
```

#### **E2E Testing**
```yaml
- name: Run E2E tests
  run: |
    npm run build
    npm run start:test &
    npm run test:e2e
  env:
    CI: true
```

### **Testing de Seguridad**

```yaml
- name: Run security audit
  run: npm audit --audit-level moderate

- name: Run Snyk security scan
  uses: snyk/actions/node@master
  env:
    SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}

- name: Run OWASP ZAP scan
  uses: zaproxy/action-full-scan@v0.8.0
  with:
    target: 'https://myapp-staging.herokuapp.com'
```

---

## 🚀 Deployment Strategies

### **Blue-Green Deployment**

```yaml
deploy:blue-green:
  stage: deploy
  script:
    - |
      # Deploy new version (Green)
      kubectl apply -f k8s/green/
      
      # Wait for green to be ready
      kubectl rollout status deployment/my-app-green
      
      # Switch traffic to green
      kubectl patch service my-app -p '{"spec":{"selector":{"version":"green"}}}'
      
      # Scale down blue
      kubectl scale deployment my-app-blue --replicas=0
  environment:
    name: production
    url: https://myapp.com
```

### **Rolling Update**

```yaml
deploy:rolling:
  stage: deploy
  script:
    - kubectl set image deployment/my-app my-app=my-app:$CI_COMMIT_SHA
    - kubectl rollout status deployment/my-app
  environment:
    name: production
    url: https://myapp.com
```

### **Canary Deployment**

```yaml
deploy:canary:
  stage: deploy
  script:
    - |
      # Deploy canary with 10% traffic
      kubectl apply -f k8s/canary/
      
      # Wait for canary to be ready
      kubectl rollout status deployment/my-app-canary
      
      # Gradually increase traffic
      for i in 10 25 50 75 100; do
        kubectl patch service my-app -p "{\"spec\":{\"selector\":{\"version\":\"canary\",\"weight\":\"$i\"}}}"
        sleep 300  # Wait 5 minutes
      done
  environment:
    name: production
    url: https://myapp.com
```

---

## 🔒 Seguridad en Pipelines

### **Secret Management**

```yaml
- name: Deploy with secrets
  run: |
    echo ${{ secrets.DATABASE_URL }} > .env
    kubectl create secret generic app-secrets \
      --from-file=.env \
      --dry-run=client -o yaml | kubectl apply -f -
  env:
    DATABASE_URL: ${{ secrets.DATABASE_URL }}
```

### **Vulnerability Scanning**

```yaml
- name: Container vulnerability scan
  uses: aquasecurity/trivy-action@master
  with:
    image-ref: 'my-app:${{ github.sha }}'
    format: 'sarif'
    output: 'trivy-results.sarif'

- name: Upload Trivy scan results
  uses: github/codeql-action/upload-sarif@v2
  with:
    sarif_file: 'trivy-results.sarif'
```

---

## 📊 Monitoreo y Métricas

### **Pipeline Metrics**

```yaml
- name: Record pipeline metrics
  run: |
    echo "Pipeline duration: ${{ github.event.head_commit.timestamp }}"
    echo "Build number: ${{ github.run_number }}"
    echo "Commit SHA: ${{ github.sha }}"
```

### **Deployment Notifications**

```yaml
- name: Notify Slack on success
  uses: 8398a7/action-slack@v3
  with:
    status: success
    text: 'Deployment successful! 🚀'
  if: success()

- name: Notify Slack on failure
  uses: 8398a7/action-slack@v3
  with:
    status: failure
    text: 'Deployment failed! ❌'
  if: failure()
```

---

## 🎯 Ejercicios Prácticos

### **Ejercicio 1: GitHub Actions Básico**
Crear un workflow de GitHub Actions para testing automático.

### **Ejercicio 2: Jenkins Pipeline**
Implementar un Jenkinsfile para CI/CD completo.

### **Ejercicio 3: GitLab CI**
Crear un pipeline de GitLab CI con múltiples stages.

### **Ejercicio 4: Deployment Strategies**
Implementar blue-green y canary deployments.

### **Ejercicio 5: Security Integration**
Integrar escaneo de seguridad en el pipeline.

---

## 🔗 Próximos Pasos

### **Después de dominar CI/CD:**
- [Kubernetes Basics](03-kubernetes-basics.md)
- [Cloud Deployment](05-cloud-deployment.md)

### **Recursos Adicionales:**
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Jenkins Documentation](https://www.jenkins.io/doc/)
- [GitLab CI Documentation](https://docs.gitlab.com/ee/ci/)

---

*Contenido del Módulo 8: DevOps y CI/CD*  
*Archivo: 02-ci-cd-pipelines.md*
