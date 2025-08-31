# 🔒 Seguridad en DevOps

## 🎯 Objetivo

Implementar prácticas de seguridad integrales en el pipeline de DevOps, incluyendo escaneo de vulnerabilidades, análisis de código, gestión de secretos y compliance.

---

## 🚨 DevSecOps

### **¿Qué es DevSecOps?**

DevSecOps es la integración de prácticas de seguridad en el pipeline de DevOps, asegurando que la seguridad sea una responsabilidad compartida y se implemente desde el inicio del desarrollo.

### **Principios de DevSecOps**

1. **Shift Left**: Integrar seguridad desde el inicio del desarrollo
2. **Automation First**: Automatizar todas las verificaciones de seguridad
3. **Continuous Security**: Verificaciones continuas en cada etapa
4. **Shared Responsibility**: Seguridad como responsabilidad de todo el equipo
5. **Risk-Based Approach**: Enfoque basado en riesgos

---

## 🔍 Escaneo de Vulnerabilidades

### **Trivy - Escáner de Contenedores**

#### **¿Qué es Trivy?**

Trivy es un escáner de seguridad completo que detecta vulnerabilidades en imágenes de contenedores, dependencias y configuraciones de infraestructura.

#### **Instalación de Trivy**

```bash
# Instalación en Linux
curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sh -s -- -b /usr/local/bin

# Instalación en macOS
brew install trivy

# Instalación en Windows
scoop install trivy
```

#### **Uso Básico de Trivy**

```bash
# Escanear imagen de Docker
trivy image nginx:latest

# Escanear directorio local
trivy fs .

# Escanear archivo específico
trivy config .

# Escanear con formato JSON
trivy image --format json nginx:latest

# Escanear con severidad específica
trivy image --severity HIGH,CRITICAL nginx:latest

# Escanear con timeout
trivy image --timeout 5m nginx:latest
```

#### **Integración con CI/CD**

```yaml
# GitHub Actions
name: Security Scan
on: [push, pull_request]

jobs:
  security-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Run Trivy vulnerability scanner
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: 'your-app:latest'
          format: 'sarif'
          output: 'trivy-results.sarif'
          
      - name: Upload Trivy scan results to GitHub Security tab
        uses: github/codeql-action/upload-sarif@v2
        if: always()
        with:
          sarif_file: 'trivy-results.sarif'
```

```yaml
# GitLab CI
security-scan:
  stage: test
  image: aquasec/trivy:latest
  script:
    - trivy image --exit-code 1 --severity HIGH,CRITICAL your-app:latest
  allow_failure: false
```

### **Snyk - Análisis de Dependencias**

#### **¿Qué es Snyk?**

Snyk es una plataforma de seguridad que identifica y repara vulnerabilidades en dependencias, contenedores y código.

#### **Instalación de Snyk CLI**

```bash
# Instalación global
npm install -g snyk

# Autenticación
snyk auth

# Verificar proyecto
snyk test

# Monitorear dependencias
snyk monitor
```

#### **Integración con Proyectos**

```bash
# Proyecto Node.js
snyk test --file=package.json

# Proyecto Python
snyk test --file=requirements.txt

# Proyecto Java
snyk test --file=pom.xml

# Proyecto .NET
snyk test --file=*.csproj
```

#### **Configuración de Snyk**

```yaml
# .snyk
version: v1.25.0
ignore:
  'npm:some-vulnerability':
    - path/to/file.js:
        reason: 'Temporary ignore for development'
        expires: 2024-12-31T00:00:00.000Z
  'npm:another-vulnerability':
    - '*':
        reason: 'False positive'
        expires: 2024-12-31T00:00:00.000Z
```

---

## 🔐 Gestión de Secretos

### **HashiCorp Vault**

#### **¿Qué es Vault?**

Vault es una herramienta para gestionar secretos y proteger información sensible como credenciales, claves API y certificados.

#### **Instalación de Vault**

```bash
# Instalación en Linux
curl -fsSL https://apt.releases.hashicorp.com/gpg | sudo apt-key add -
sudo apt-add-repository "deb [arch=amd64] https://apt.releases.hashicorp.com $(lsb_release -cs) main"
sudo apt-get update && sudo apt-get install vault

# Instalación en macOS
brew install vault

# Instalación en Windows
choco install vault
```

#### **Configuración Básica de Vault**

```hcl
# config.hcl
storage "file" {
  path = "/vault/data"
}

listener "tcp" {
  address     = "0.0.0.0:8200"
  tls_disable = 1
}

api_addr = "http://0.0.0.0:8200"
cluster_addr = "https://0.0.0.0:8201"

ui = true
```

#### **Inicialización de Vault**

```bash
# Inicializar Vault
vault operator init

# Desbloquear Vault
vault operator unseal

# Login
vault login

# Habilitar secrets engine
vault secrets enable -path=secret kv-v2

# Crear secreto
vault kv put secret/myapp/database \
  username=admin \
  password=secret123

# Leer secreto
vault kv get secret/myapp/database
```

#### **Integración con Kubernetes**

```yaml
# Configuración de Vault en Kubernetes
apiVersion: v1
kind: ServiceAccount
metadata:
  name: vault-auth
  namespace: default
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: role-tokenreview-binding
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: system:auth-delegator
subjects:
- kind: ServiceAccount
  name: vault-auth
  namespace: default
---
apiVersion: v1
kind: Secret
metadata:
  name: vault-token
  namespace: default
  annotations:
    kubernetes.io/service-account.name: vault-auth
type: kubernetes.io/service-account-token
```

### **AWS Secrets Manager**

#### **Gestión de Secretos en AWS**

```python
import boto3
import json

# Cliente de Secrets Manager
secrets_client = boto3.client('secrets-manager')

def get_secret(secret_name):
    """Obtener secreto de AWS Secrets Manager"""
    try:
        response = secrets_client.get_secret_value(SecretId=secret_name)
        if 'SecretString' in response:
            return json.loads(response['SecretString'])
    except Exception as e:
        print(f"Error obteniendo secreto: {e}")
        return None

def create_secret(secret_name, secret_value):
    """Crear nuevo secreto"""
    try:
        response = secrets_client.create_secret(
            Name=secret_name,
            SecretString=json.dumps(secret_value)
        )
        return response
    except Exception as e:
        print(f"Error creando secreto: {e}")
        return None

def update_secret(secret_name, secret_value):
    """Actualizar secreto existente"""
    try:
        response = secrets_client.update_secret(
            SecretId=secret_name,
            SecretString=json.dumps(secret_value)
        )
        return response
    except Exception as e:
        print(f"Error actualizando secreto: {e}")
        return None

# Ejemplo de uso
database_secret = get_secret('myapp/database')
if database_secret:
    print(f"Username: {database_secret['username']}")
    print(f"Password: {database_secret['password']}")
```

### **Azure Key Vault**

#### **Gestión de Secretos en Azure**

```python
from azure.identity import DefaultAzureCredential
from azure.keyvault.secrets import SecretClient

# Configuración de Azure Key Vault
vault_url = "https://your-keyvault.vault.azure.net/"
credential = DefaultAzureCredential()
client = SecretClient(vault_url=vault_url, credential=credential)

def get_secret(secret_name):
    """Obtener secreto de Azure Key Vault"""
    try:
        secret = client.get_secret(secret_name)
        return secret.value
    except Exception as e:
        print(f"Error obteniendo secreto: {e}")
        return None

def set_secret(secret_name, secret_value):
    """Crear o actualizar secreto"""
    try:
        secret = client.set_secret(secret_name, secret_value)
        return secret
    except Exception as e:
        print(f"Error configurando secreto: {e}")
        return None

def delete_secret(secret_name):
    """Eliminar secreto"""
    try:
        poller = client.begin_delete_secret(secret_name)
        poller.result()
        return True
    except Exception as e:
        print(f"Error eliminando secreto: {e}")
        return False

# Ejemplo de uso
database_password = get_secret('database-password')
if database_password:
    print(f"Database password: {database_password}")
```

---

## 🛡️ Análisis de Código Estático (SAST)

### **SonarQube**

#### **¿Qué es SonarQube?**

SonarQube es una plataforma de análisis de código estático que detecta bugs, vulnerabilidades, code smells y duplicaciones.

#### **Instalación con Docker**

```yaml
version: '3.8'

services:
  sonarqube:
    image: sonarqube:latest
    container_name: sonarqube
    ports:
      - "9000:9000"
    environment:
      - SONAR_ES_BOOTSTRAP_CHECKS_DISABLE=true
    volumes:
      - sonarqube_data:/opt/sonarqube/data
      - sonarqube_extensions:/opt/sonarqube/extensions
      - sonarqube_logs:/opt/sonarqube/logs

volumes:
  sonarqube_data:
  sonarqube_extensions:
  sonarqube_logs:
```

#### **Configuración de SonarQube**

```yaml
# sonar-project.properties
sonar.projectKey=my-express-app
sonar.projectName=My Express App
sonar.projectVersion=1.0

sonar.sources=src
sonar.tests=tests
sonar.exclusions=**/node_modules/**,**/coverage/**

sonar.javascript.lcov.reportPaths=coverage/lcov.info
sonar.testExecutionReportPaths=coverage/test-report.xml

sonar.sourceEncoding=UTF-8
```

#### **Integración con CI/CD**

```yaml
# GitHub Actions
name: SonarQube Analysis
on: [push, pull_request]

jobs:
  sonarqube:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
        with:
          fetch-depth: 0
          
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
          
      - name: Install dependencies
        run: npm ci
        
      - name: Run tests
        run: npm test
        
      - name: Generate coverage
        run: npm run coverage
        
      - name: SonarQube Scan
        uses: sonarqube-quality-gate-action@master
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
          SONAR_HOST_URL: ${{ secrets.SONAR_HOST_URL }}
        with:
          args: >
            -Dsonar.projectKey=my-express-app
            -Dsonar.sources=src
            -Dsonar.tests=tests
            -Dsonar.javascript.lcov.reportPaths=coverage/lcov.info
```

### **ESLint Security**

#### **Configuración de ESLint para Seguridad**

```bash
# Instalación de dependencias
npm install --save-dev eslint-plugin-security eslint-plugin-node
```

```json
// .eslintrc.json
{
  "extends": [
    "eslint:recommended",
    "plugin:security/recommended",
    "plugin:node/recommended"
  ],
  "plugins": ["security", "node"],
  "rules": {
    "security/detect-object-injection": "error",
    "security/detect-non-literal-regexp": "error",
    "security/detect-unsafe-regex": "error",
    "security/detect-buffer-noassert": "error",
    "security/detect-child-process": "error",
    "security/detect-disable-mustache-escape": "error",
    "security/detect-eval-with-expression": "error",
    "security/detect-no-csrf-before-method-override": "error",
    "security/detect-non-literal-fs-filename": "error",
    "security/detect-non-literal-require": "error",
    "security/detect-possible-timing-attacks": "error",
    "security/detect-pseudoRandomBytes": "error"
  }
}
```

---

## 🔒 Escaneo de Contenedores

### **Clair - Análisis de Vulnerabilidades**

#### **¿Qué es Clair?**

Clair es un proyecto open-source para el análisis estático de vulnerabilidades en contenedores Docker y App Container (rkt).

#### **Instalación de Clair**

```yaml
version: '3.8'

services:
  postgres:
    image: postgres:13
    container_name: clair_postgres
    environment:
      POSTGRES_PASSWORD: password
      POSTGRES_DB: clair
    volumes:
      - postgres_data:/var/lib/postgresql/data

  clair:
    image: quay.io/projectquay/clair:latest
    container_name: clair
    depends_on:
      - postgres
    ports:
      - "6060:6060"
      - "6061:6061"
    volumes:
      - ./clair-config:/clair/config
    environment:
      CLAIR_CONF: /clair/config/config.yaml
      CLAIR_MODE: combo

volumes:
  postgres_data:
```

#### **Configuración de Clair**

```yaml
# clair-config/config.yaml
http_listen_addr: 0.0.0.0:6060
introspection_addr: 0.0.0.0:6061
log_level: info

indexer:
  connstring: host=postgres port=5432 dbname=clair user=postgres password=password sslmode=disable
  scanlock_retry: 10
  layer_scan_concurrency: 5

matcher:
  connstring: host=postgres port=5432 dbname=clair user=postgres password=password sslmode=disable
  max_goroutine: 1000

notifier:
  connstring: host=postgres port=5432 dbname=clair user=postgres password=password sslmode=disable
  delivery_interval: 1m
  poll_interval: 5m
```

### **Falco - Runtime Security**

#### **¿Qué es Falco?**

Falco es una herramienta de runtime security que detecta comportamientos anómalos en contenedores y hosts.

#### **Instalación de Falco**

```bash
# Instalación en Ubuntu/Debian
curl -s https://falco.org/repo/falcosecurity-3672BA8F.asc | apt-key add -
echo "deb https://download.falco.org/packages/deb stable main" | tee -a /etc/apt/sources.list.d/falcosecurity.list
apt-get update
apt-get install -y falco

# Instalación en CentOS/RHEL
rpm --import https://falco.org/repo/falcosecurity-3672BA8F.asc
curl -s -o /etc/yum.repos.d/falcosecurity.repo https://falco.org/repo/falcosecurity.repo
yum -y install falco
```

#### **Configuración de Falco**

```yaml
# falco.yaml
rules:
  - rule: Unauthorized Process
    desc: Detect unauthorized processes
    condition: spawned_process and not proc.name in (authorized_processes)
    output: Unauthorized process started (user=%user.name command=%proc.cmdline)
    priority: WARNING

  - rule: Container Drift
    desc: Detect new files created in running containers
    condition: container and evt.type=open and proc.name=sh
    output: File created in running container (user=%user.name command=%proc.cmdline file=%fd.name)
    priority: WARNING

  - rule: Suspicious Network Activity
    desc: Detect suspicious network connections
    condition: outbound and not fd.sip in (trusted_ips)
    output: Suspicious outbound connection (user=%user.name command=%proc.cmdline connection=%fd.name)
    priority: WARNING

  - rule: Privilege Escalation
    desc: Detect privilege escalation attempts
    condition: proc.uid=0 and not proc.name in (authorized_root_processes)
    output: Privilege escalation detected (user=%user.name command=%proc.cmdline)
    priority: CRITICAL
```

---

## 📋 Compliance y Auditoría

### **OpenSCAP**

#### **¿Qué es OpenSCAP?**

OpenSCAP es un conjunto de herramientas para implementar y mantener políticas de seguridad basadas en estándares como NIST, DISA STIG, y otros.

#### **Instalación de OpenSCAP**

```bash
# Ubuntu/Debian
apt-get install -y openscap-utils scap-security-guide

# CentOS/RHEL
yum install -y openscap-utils scap-security-guide

# Fedora
dnf install -y openscap-utils scap-security-guide
```

#### **Uso de OpenSCAP**

```bash
# Escaneo de compliance
oscap xccdf eval --profile xccdf_org.ssgproject.content_profile_standard \
  --results results.xml \
  --report report.html \
  /usr/share/xml/scap/ssg/content/ssg-ubuntu2004-ds.xml

# Generar reporte HTML
oscap xccdf generate report results.xml > report.html

# Validar contenido SCAP
oscap validate /usr/share/xml/scap/ssg/content/ssg-ubuntu2004-ds.xml
```

### **Inspec - Testing de Compliance**

#### **¿Qué es Inspec?**

Inspec es una herramienta de testing de compliance que permite definir y verificar políticas de seguridad como código.

#### **Instalación de Inspec**

```bash
# Instalación con Chef Workstation
chef install inspec

# Instalación directa
curl https://omnitruck.chef.io/install.sh | sudo bash -s -- -P inspec
```

#### **Perfiles de Compliance**

```ruby
# profiles/security-baseline/controls/01_security_controls.rb
title 'Security Baseline Controls'

control 'SSH-001' do
  title 'SSH Protocol Version'
  desc 'Ensure SSH protocol version 2 is used'
  
  describe sshd_config do
    its('Protocol') { should cmp 2 }
  end
end

control 'PAM-001' do
  title 'Password Complexity'
  desc 'Ensure password complexity requirements are enforced'
  
  describe file('/etc/pam.d/common-password') do
    its('content') { should match(/minlen=12/) }
    its('content') { should match(/ucredit=-1/) }
    its('content') { should match(/lcredit=-1/) }
    its('content') { should match(/dcredit=-1/) }
  end
end

control 'FILE-001' do
  title 'File Permissions'
  desc 'Ensure critical files have appropriate permissions'
  
  describe file('/etc/passwd') do
    it { should exist }
    its('mode') { should cmp '0644' }
    its('owner') { should eq 'root' }
    its('group') { should eq 'root' }
  end
  
  describe file('/etc/shadow') do
    it { should exist }
    its('mode') { should cmp '0640' }
    its('owner') { should eq 'root' }
    its('group') { should eq 'shadow' }
  end
end
```

#### **Ejecución de Inspec**

```bash
# Ejecutar perfil local
inspec exec profiles/security-baseline

# Ejecutar contra host remoto
inspec exec profiles/security-baseline -t ssh://user@hostname

# Ejecutar contra contenedor
inspec exec profiles/security-baseline -t docker://container_id

# Ejecutar contra Kubernetes
inspec exec profiles/security-baseline -t k8s://context_name
```

---

## 🧪 Ejercicios Prácticos

### **Ejercicio 1: Configurar Trivy**
Instalar y configurar Trivy para escanear imágenes de contenedores.

### **Ejercicio 2: Implementar Vault**
Configurar HashiCorp Vault para gestión de secretos.

### **Ejercicio 3: Análisis con SonarQube**
Configurar SonarQube para análisis de código estático.

### **Ejercicio 4: Escaneo de Contenedores**
Implementar Clair para análisis de vulnerabilidades en contenedores.

### **Ejercicio 5: Compliance con Inspec**
Crear perfiles de compliance y ejecutar auditorías de seguridad.

---

## 🔗 Próximos Pasos

### **Después de dominar Security in DevOps:**
- [Exercises](08-exercises.md)
- [Project Integrator](09-project-integrator.md)

### **Recursos Adicionales:**
- [Trivy Documentation](https://aquasecurity.github.io/trivy/)
- [Vault Documentation](https://www.vaultproject.io/docs/)
- [SonarQube Documentation](https://docs.sonarqube.org/)
- [Falco Documentation](https://falco.org/docs/)
- [Inspec Documentation](https://docs.chef.io/inspec/)

---

*Contenido del Módulo 8: DevOps y CI/CD*  
*Archivo: 07-security-devops.md*
