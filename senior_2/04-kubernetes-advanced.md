# 🚀 Kubernetes Avanzado

## 🎯 Objetivo

Dominar conceptos avanzados de Kubernetes, incluyendo StatefulSets, DaemonSets, Helm, Operators, y técnicas de producción para entornos empresariales.

---

## 📦 StatefulSets

### **¿Qué es un StatefulSet?**

Un StatefulSet gestiona el despliegue y escalado de un conjunto de Pods, y proporciona garantías sobre el orden y unicidad de estos Pods.

### **Características de StatefulSets**

- **Identidad estable**: Cada Pod tiene un nombre único y persistente
- **Orden de despliegue**: Los Pods se crean y eliminan en orden
- **Storage persistente**: Cada Pod puede tener su propio volumen persistente
- **Networking estable**: Cada Pod tiene su propio DNS estable

### **Ejemplo de StatefulSet para Base de Datos**

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres-statefulset
spec:
  serviceName: postgres-service
  replicas: 3
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
      - name: postgres
        image: postgres:15
        ports:
        - containerPort: 5432
        env:
        - name: POSTGRES_DB
          value: myapp
        - name: POSTGRES_USER
          value: postgres
        - name: POSTGRES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: postgres-secrets
              key: password
        volumeMounts:
        - name: postgres-storage
          mountPath: /var/lib/postgresql/data
        - name: postgres-config
          mountPath: /etc/postgresql/postgresql.conf
          subPath: postgresql.conf
  volumeClaimTemplates:
  - metadata:
      name: postgres-storage
    spec:
      accessModes: ["ReadWriteOnce"]
      storageClassName: fast-ssd
      resources:
        requests:
          storage: 10Gi
```

### **Service Headless para StatefulSets**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres-service
spec:
  clusterIP: None  # Headless service
  selector:
    app: postgres
  ports:
  - port: 5432
    targetPort: 5432
```

### **Comandos de StatefulSets**

```bash
# Crear StatefulSet
kubectl apply -f statefulset.yaml

# Listar StatefulSets
kubectl get statefulsets
kubectl get sts

# Escalar StatefulSet
kubectl scale statefulset postgres-statefulset --replicas=5

# Ver detalles del StatefulSet
kubectl describe statefulset postgres-statefulset

# Ver Pods del StatefulSet
kubectl get pods -l app=postgres

# Eliminar StatefulSet
kubectl delete statefulset postgres-statefulset
```

---

## 🔧 DaemonSets

### **¿Qué es un DaemonSet?**

Un DaemonSet asegura que todos (o algunos) Nodes ejecuten una copia de un Pod. Los DaemonSets se usan típicamente para agentes de monitoreo, logging, o networking.

### **Casos de Uso Comunes**

- **Agentes de monitoreo**: Prometheus Node Exporter, Datadog Agent
- **Logging**: Fluentd, Logstash
- **Networking**: Calico, Cilium
- **Storage**: GlusterFS, Ceph

### **Ejemplo de DaemonSet para Monitoreo**

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-exporter
  namespace: monitoring
  labels:
    app: node-exporter
spec:
  selector:
    matchLabels:
      app: node-exporter
  template:
    metadata:
      labels:
        app: node-exporter
    spec:
      containers:
      - name: node-exporter
        image: prom/node-exporter:v1.6.1
        ports:
        - containerPort: 9100
        resources:
          requests:
            memory: "32Mi"
            cpu: "100m"
          limits:
            memory: "64Mi"
            cpu: "200m"
        volumeMounts:
        - name: proc
          mountPath: /host/proc
          readOnly: true
        - name: sys
          mountPath: /host/sys
          readOnly: true
        - name: root
          mountPath: /host/root
          readOnly: true
        args:
        - --path.procfs=/host/proc
        - --path.sysfs=/host/sys
        - --path.rootfs=/host/root
        - --web.listen-address=:9100
      volumes:
      - name: proc
        hostPath:
          path: /proc
      - name: sys
        hostPath:
          path: /sys
      - name: root
        hostPath:
          path: /
      tolerations:
      - key: node-role.kubernetes.io/master
        effect: NoSchedule
```

### **Comandos de DaemonSets**

```bash
# Crear DaemonSet
kubectl apply -f daemonset.yaml

# Listar DaemonSets
kubectl get daemonsets
kubectl get ds

# Ver detalles del DaemonSet
kubectl describe daemonset node-exporter

# Ver Pods del DaemonSet
kubectl get pods -l app=node-exporter

# Eliminar DaemonSet
kubectl delete daemonset node-exporter
```

---

## 🎯 Helm

### **¿Qué es Helm?**

Helm es el gestor de paquetes para Kubernetes. Permite instalar, actualizar y gestionar aplicaciones complejas en Kubernetes usando Charts.

### **Conceptos de Helm**

- **Chart**: Un paquete de Helm que contiene la información necesaria para instalar una aplicación
- **Release**: Una instancia de un Chart ejecutándose en un cluster
- **Repository**: Un lugar donde se almacenan y comparten Charts

### **Instalación de Helm**

```bash
# Instalar Helm
curl https://get.helm.sh/helm-v3.12.0-linux-amd64.tar.gz | tar xz
sudo mv linux-amd64/helm /usr/local/bin/helm

# Verificar instalación
helm version
```

### **Comandos Básicos de Helm**

```bash
# Buscar Charts
helm search repo nginx
helm search repo stable/nginx-ingress

# Agregar repositorio
helm repo add stable https://charts.helm.sh/stable
helm repo add bitnami https://charts.bitnami.com/bitnami

# Actualizar repositorios
helm repo update

# Instalar Chart
helm install my-nginx stable/nginx

# Listar releases
helm list
helm ls

# Ver detalles del release
helm status my-nginx

# Desinstalar release
helm uninstall my-nginx

# Ver historial del release
helm history my-nginx

# Rollback a versión anterior
helm rollback my-nginx 1
```

### **Crear Chart Personalizado**

```bash
# Crear nuevo Chart
helm create my-app

# Estructura del Chart
my-app/
├── Chart.yaml
├── values.yaml
├── charts/
├── templates/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── configmap.yaml
│   └── _helpers.tpl
└── .helmignore
```

### **Chart.yaml**

```yaml
apiVersion: v2
name: my-app
description: A Helm chart for My Application
type: application
version: 0.1.0
appVersion: "1.0.0"
keywords:
  - web
  - api
  - nodejs
home: https://github.com/myorg/my-app
sources:
  - https://github.com/myorg/my-app
maintainers:
  - name: My Name
    email: my@email.com
```

### **values.yaml**

```yaml
# Default values for my-app
replicaCount: 1

image:
  repository: myapp
  tag: "1.0.0"
  pullPolicy: IfNotPresent

imagePullSecrets: []
nameOverride: ""
fullnameOverride: ""

serviceAccount:
  create: true
  annotations: {}
  name: ""

service:
  type: ClusterIP
  port: 80

ingress:
  enabled: false
  className: ""
  annotations: {}
  hosts:
    - host: chart-example.local
      paths:
        - path: /
          pathType: ImplementationSpecific
  tls: []

resources:
  limits:
    cpu: 100m
    memory: 128Mi
  requests:
    cpu: 100m
    memory: 64Mi

nodeSelector: {}

tolerations: []

affinity: {}
```

### **Templates**

#### **deployment.yaml**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "my-app.fullname" . }}
  labels:
    {{- include "my-app.labels" . | nindent 4 }}
spec:
  {{- if not .Values.autoscaling.enabled }}
  replicas: {{ .Values.replicaCount }}
  {{- end }}
  selector:
    matchLabels:
      {{- include "my-app.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      labels:
        {{- include "my-app.selectorLabels" . | nindent 8 }}
    spec:
      containers:
        - name: {{ .Chart.Name }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          imagePullPolicy: {{ .Values.image.pullPolicy }}
          ports:
            - name: http
              containerPort: 80
              protocol: TCP
          livenessProbe:
            httpGet:
              path: /
              port: http
          readinessProbe:
            httpGet:
              path: /
              port: http
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
```

### **Instalar Chart Personalizado**

```bash
# Instalar desde directorio local
helm install my-app ./my-app

# Instalar con valores personalizados
helm install my-app ./my-app --values custom-values.yaml

# Instalar con valores específicos
helm install my-app ./my-app --set replicaCount=3 --set image.tag=2.0.0

# Actualizar release
helm upgrade my-app ./my-app --set replicaCount=5
```

---

## 🤖 Operators

### **¿Qué es un Operator?**

Un Operator es un patrón de extensión de Kubernetes que utiliza Custom Resources (CRDs) para gestionar aplicaciones y sus componentes.

### **Tipos de Operators**

- **Helm-based**: Usa Helm para gestionar releases
- **Go-based**: Escrito en Go usando client-go
- **Ansible-based**: Usa Ansible playbooks
- **Python-based**: Escrito en Python usando kopf

### **Ejemplo de CRD**

```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: databases.example.com
spec:
  group: example.com
  names:
    kind: Database
    listKind: DatabaseList
    plural: databases
    singular: database
  scope: Namespaced
  versions:
  - name: v1
    served: true
    storage: true
    schema:
      openAPIV3Schema:
        type: object
        properties:
          spec:
            type: object
            properties:
              name:
                type: string
              version:
                type: string
              size:
                type: string
            required:
            - name
            - version
            - size
    additionalPrinterColumns:
    - name: Name
      type: string
      jsonPath: .spec.name
    - name: Version
      type: string
      jsonPath: .spec.version
    - name: Size
      type: string
      jsonPath: .spec.size
    - name: Age
      type: date
      jsonPath: .metadata.creationTimestamp
```

### **Ejemplo de Custom Resource**

```yaml
apiVersion: example.com/v1
kind: Database
metadata:
  name: my-database
spec:
  name: myapp
  version: "15"
  size: "10Gi"
```

---

## 📊 HPA (Horizontal Pod Autoscaler)

### **¿Qué es HPA?**

HPA ajusta automáticamente el número de réplicas de un Deployment basándose en métricas observadas como CPU, memoria, o métricas personalizadas.

### **Ejemplo de HPA**

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: my-app-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app
  minReplicas: 1
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
      - type: Percent
        value: 10
        periodSeconds: 60
    scaleUp:
      stabilizationWindowSeconds: 60
      policies:
      - type: Percent
        value: 100
        periodSeconds: 15
```

### **Comandos de HPA**

```bash
# Crear HPA
kubectl apply -f hpa.yaml

# Listar HPAs
kubectl get hpa

# Ver detalles del HPA
kubectl describe hpa my-app-hpa

# Ver métricas del HPA
kubectl get hpa my-app-hpa -o yaml

# Eliminar HPA
kubectl delete hpa my-app-hpa
```

---

## 🔒 RBAC (Role-Based Access Control)

### **¿Qué es RBAC?**

RBAC es un método de regulación del acceso a recursos basado en los roles de los usuarios individuales dentro de una organización.

### **Componentes de RBAC**

- **Role**: Define permisos para recursos en un namespace
- **ClusterRole**: Define permisos para recursos en todo el cluster
- **RoleBinding**: Asigna un Role a usuarios/grupos en un namespace
- **ClusterRoleBinding**: Asigna un ClusterRole a usuarios/grupos en todo el cluster

### **Ejemplo de Role**

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: default
  name: pod-reader
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "watch", "list"]
```

### **Ejemplo de ClusterRole**

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: secret-reader
rules:
- apiGroups: [""]
  resources: ["secrets"]
  verbs: ["get", "watch", "list"]
```

### **Ejemplo de RoleBinding**

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: default
subjects:
- kind: User
  name: jane
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

### **ServiceAccount**

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-app-sa
  namespace: default
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: default
  name: my-app-role
rules:
- apiGroups: [""]
  resources: ["pods", "services"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: my-app-rolebinding
  namespace: default
subjects:
- kind: ServiceAccount
  name: my-app-sa
  namespace: default
roleRef:
  kind: Role
  name: my-app-role
  apiGroup: rbac.authorization.k8s.io
```

---

## 🌐 Ingress y Networking Avanzado

### **Ingress Controller**

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-app-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - myapp.example.com
    secretName: myapp-tls
  rules:
  - host: myapp.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: my-app-service
            port:
              number: 80
```

### **Network Policies**

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
  namespace: default
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-app-traffic
  namespace: default
spec:
  podSelector:
    matchLabels:
      app: my-app
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          name: frontend
    ports:
    - protocol: TCP
      port: 80
  egress:
  - to:
    - namespaceSelector:
        matchLabels:
          name: database
    ports:
    - protocol: TCP
      port: 5432
```

---

## 📈 Métricas y Monitoreo

### **Metrics Server**

```bash
# Instalar Metrics Server
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# Ver métricas de Nodes
kubectl top nodes

# Ver métricas de Pods
kubectl top pods

# Ver métricas con labels
kubectl top pods -l app=my-app
```

### **Prometheus y Grafana**

```yaml
# Prometheus ConfigMap
apiVersion: v1
kind: ConfigMap
metadata:
  name: prometheus-config
data:
  prometheus.yml: |
    global:
      scrape_interval: 15s
    scrape_configs:
    - job_name: 'kubernetes-pods'
      kubernetes_sd_configs:
      - role: pod
      relabel_configs:
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
        action: keep
        regex: true
```

---

## 🧪 Ejercicios Prácticos

### **Ejercicio 1: StatefulSet de Base de Datos**
Crear un StatefulSet para PostgreSQL con storage persistente.

### **Ejercicio 2: DaemonSet de Monitoreo**
Implementar un DaemonSet para recolectar métricas del sistema.

### **Ejercicio 3: Chart de Helm**
Crear un Chart de Helm completo para una aplicación.

### **Ejercicio 4: HPA y Métricas**
Configurar autoscaling basado en métricas de CPU y memoria.

### **Ejercicio 5: RBAC y Seguridad**
Implementar roles y permisos para diferentes usuarios.

---

## 🔗 Próximos Pasos

### **Después de dominar Kubernetes Avanzado:**
- [Cloud Deployment](05-cloud-deployment.md)
- [Monitoring & Observability](06-monitoring-observability.md)

### **Recursos Adicionales:**
- [Helm Documentation](https://helm.sh/docs/)
- [Kubernetes Operators](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/)
- [RBAC Documentation](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)

---

*Contenido del Módulo 8: DevOps y CI/CD*  
*Archivo: 04-kubernetes-advanced.md*
