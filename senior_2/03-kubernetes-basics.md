# ☸️ Fundamentos de Kubernetes

## 🎯 Objetivo

Dominar los conceptos fundamentales de Kubernetes, entender su arquitectura, y aprender a desplegar y gestionar aplicaciones en clusters de Kubernetes.

---

## 📚 ¿Qué es Kubernetes?

### **Definición**

Kubernetes (K8s) es una plataforma de orquestación de contenedores open-source que automatiza el despliegue, escalado y gestión de aplicaciones en contenedores.

### **Por qué Kubernetes?**

- **Portabilidad**: Funciona en cualquier nube o infraestructura
- **Escalabilidad**: Escala automáticamente según la demanda
- **Alta Disponibilidad**: Mantiene aplicaciones funcionando
- **Gestión de Recursos**: Optimiza el uso de recursos
- **Rollouts**: Despliegues sin tiempo de inactividad

---

## 🏗️ Arquitectura de Kubernetes

### **Componentes del Cluster**

```
┌─────────────────────────────────────────────────────────────────┐
│                        Kubernetes Cluster                       │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────┐ │
│  │   Master Node   │    │   Worker Node   │    │ Worker Node │ │
│  │                 │    │                 │    │             │ │
│  │ ┌─────────────┐ │    │ ┌─────────────┐ │    │ ┌─────────┐ │ │
│  │ │   API       │ │    │ │   Kubelet   │ │    │ │ Kubelet │ │ │
│  │ │   Server    │ │    │ │             │ │    │ │         │ │ │
│  │ └─────────────┘ │    │ └─────────────┘ │    │ └─────────┘ │ │
│  │ ┌─────────────┐ │    │ ┌─────────────┐ │    │ ┌─────────┐ │ │
│  │ │   etcd      │ │    │ │   Kube      │ │    │ │ Kube    │ │ │
│  │ │             │ │    │ │   Proxy     │ │    │ │ Proxy   │ │ │
│  │ └─────────────┘ │    │ └─────────────┘ │    │ └─────────┘ │ │
│  │ ┌─────────────┐ │    │ ┌─────────────┐ │    │ ┌─────────┐ │ │
│  │ │ Controller  │ │    │ │ Container   │ │    │ │Container│ │ │
│  │ │ Manager     │ │    │ │ Runtime     │ │    │ │Runtime  │ │ │
│  │ └─────────────┘ │    │ └─────────────┘ │    │ └─────────┘ │ │
│  │ ┌─────────────┐ │    │ ┌─────────────┐ │    │ ┌─────────┐ │ │
│  │ │   Scheduler │ │    │ │   Pods      │ │    │ │  Pods   │ │ │
│  │ └─────────────┘ │    │ └─────────────┘ │    │ └─────────┘ │ │
│  └─────────────────┘    └─────────────────┘    └─────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

### **Master Node Components**

#### **API Server**
- Punto de entrada para todas las operaciones
- Valida y procesa requests
- Autentica y autoriza usuarios
- Expone la API REST de Kubernetes

#### **etcd**
- Base de datos distribuida y consistente
- Almacena toda la configuración del cluster
- Fuente única de verdad para el estado del cluster

#### **Controller Manager**
- Ejecuta controladores del sistema
- Mantiene el estado deseado del cluster
- Gestiona replicas, endpoints, namespaces, etc.

#### **Scheduler**
- Asigna Pods a Nodes
- Considera recursos disponibles
- Aplica políticas de scheduling

### **Worker Node Components**

#### **Kubelet**
- Agente principal en cada Node
- Gestiona el ciclo de vida de los Pods
- Comunica con la API Server

#### **Kube Proxy**
- Gestiona networking del cluster
- Implementa reglas de firewall
- Balancea carga entre Pods

#### **Container Runtime**
- Ejecuta contenedores (Docker, containerd, CRI-O)
- Gestiona imágenes y contenedores
- Implementa la interfaz CRI

---

## 📦 Conceptos Básicos

### **Pods**

#### **¿Qué es un Pod?**

Un Pod es la unidad más pequeña y básica de Kubernetes. Contiene uno o más contenedores que comparten recursos y red.

#### **Ejemplo de Pod**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
    environment: production
spec:
  containers:
  - name: nginx
    image: nginx:1.25
    ports:
    - containerPort: 80
    resources:
      requests:
        memory: "64Mi"
        cpu: "250m"
      limits:
        memory: "128Mi"
        cpu: "500m"
    env:
    - name: NGINX_HOST
      value: "localhost"
    - name: NGINX_PORT
      value: "80"
```

#### **Comandos de Pods**

```bash
# Crear Pod
kubectl apply -f pod.yaml

# Listar Pods
kubectl get pods
kubectl get pods -o wide

# Ver detalles del Pod
kubectl describe pod nginx-pod

# Ver logs del Pod
kubectl logs nginx-pod

# Ejecutar comando en el Pod
kubectl exec -it nginx-pod -- /bin/bash

# Eliminar Pod
kubectl delete pod nginx-pod
```

### **Services**

#### **¿Qué es un Service?**

Un Service expone un conjunto de Pods como un servicio de red, proporcionando balanceo de carga y discovery.

#### **Tipos de Services**

```yaml
# ClusterIP (default) - Solo accesible dentro del cluster
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  ports:
  - port: 80
    targetPort: 80
  type: ClusterIP

# NodePort - Accesible desde fuera del cluster
apiVersion: v1
kind: Service
metadata:
  name: nginx-nodeport
spec:
  selector:
    app: nginx
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30080
  type: NodePort

# LoadBalancer - Proporciona IP externa
apiVersion: v1
kind: Service
metadata:
  name: nginx-loadbalancer
spec:
  selector:
    app: nginx
  ports:
  - port: 80
    targetPort: 80
  type: LoadBalancer
```

#### **Comandos de Services**

```bash
# Crear Service
kubectl apply -f service.yaml

# Listar Services
kubectl get services
kubectl get svc

# Ver detalles del Service
kubectl describe service nginx-service

# Eliminar Service
kubectl delete service nginx-service
```

### **Deployments**

#### **¿Qué es un Deployment?**

Un Deployment proporciona declarativamente actualizaciones para Pods y ReplicaSets, permitiendo rollouts y rollbacks.

#### **Ejemplo de Deployment**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.25
        ports:
        - containerPort: 80
        resources:
          requests:
            memory: "64Mi"
            cpu: "250m"
          limits:
            memory: "128Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 5
      restartPolicy: Always
```

#### **Comandos de Deployments**

```bash
# Crear Deployment
kubectl apply -f deployment.yaml

# Listar Deployments
kubectl get deployments
kubectl get deploy

# Ver detalles del Deployment
kubectl describe deployment nginx-deployment

# Escalar Deployment
kubectl scale deployment nginx-deployment --replicas=5

# Actualizar imagen
kubectl set image deployment/nginx-deployment nginx=nginx:1.26

# Ver historial de rollouts
kubectl rollout history deployment/nginx-deployment

# Rollback a versión anterior
kubectl rollout undo deployment/nginx-deployment

# Rollback a versión específica
kubectl rollout undo deployment/nginx-deployment --to-revision=2

# Ver estado del rollout
kubectl rollout status deployment/nginx-deployment

# Pausar rollout
kubectl rollout pause deployment/nginx-deployment

# Reanudar rollout
kubectl rollout resume deployment/nginx-deployment
```

### **ConfigMaps y Secrets**

#### **ConfigMaps**

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  database_url: "postgresql://localhost:5432/myapp"
  api_key: "your-api-key"
  environment: "production"
  log_level: "info"
```

#### **Secrets**

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secrets
type: Opaque
data:
  username: dXNlcm5hbWU=  # base64 encoded
  password: cGFzc3dvcmQ=  # base64 encoded
  api_token: YXBpLXRva2Vu  # base64 encoded
```

#### **Usar ConfigMaps y Secrets en Pods**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-pod
spec:
  containers:
  - name: app
    image: myapp:latest
    env:
    - name: DATABASE_URL
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: database_url
    - name: API_KEY
      valueFrom:
        secretKeyRef:
          name: app-secrets
          key: api_token
    envFrom:
    - configMapRef:
        name: app-config
    volumeMounts:
    - name: config-volume
      mountPath: /etc/config
  volumes:
  - name: config-volume
    configMap:
      name: app-config
```

---

## 🏷️ Namespaces y Labels

### **Namespaces**

Los Namespaces proporcionan un mecanismo para aislar grupos de recursos dentro de un cluster.

#### **Crear Namespace**

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production
  labels:
    name: production
    environment: prod
```

#### **Comandos de Namespaces**

```bash
# Crear Namespace
kubectl create namespace production

# Listar Namespaces
kubectl get namespaces
kubectl get ns

# Cambiar contexto a Namespace
kubectl config set-context --current --namespace=production

# Ver recursos en Namespace específico
kubectl get pods -n production
```

### **Labels y Selectors**

#### **Labels**

```yaml
metadata:
  labels:
    app: nginx
    environment: production
    version: "1.0.0"
    team: frontend
```

#### **Selectors**

```yaml
selector:
  matchLabels:
    app: nginx
    environment: production
  matchExpressions:
  - key: version
    operator: In
    values:
    - "1.0.0"
    - "1.1.0"
```

---

## 🌐 Networking

### **Conceptos de Red**

#### **Pod Network**
- Cada Pod tiene una IP única
- Los Pods pueden comunicarse directamente
- La red es plana dentro del cluster

#### **Service Network**
- Los Services tienen IPs virtuales
- Proporcionan balanceo de carga
- DNS interno para discovery

### **DNS Interno**

```
<service-name>.<namespace>.svc.cluster.local
```

#### **Ejemplos**
- `nginx-service.default.svc.cluster.local`
- `mysql-service.database.svc.cluster.local`

---

## 📊 Gestión de Recursos

### **Requests y Limits**

```yaml
resources:
  requests:
    memory: "64Mi"
    cpu: "250m"
  limits:
    memory: "128Mi"
    cpu: "500m"
```

### **Comandos de Recursos**

```bash
# Ver uso de recursos
kubectl top nodes
kubectl top pods

# Ver métricas del cluster
kubectl get --raw /metrics

# Ver eventos del cluster
kubectl get events
kubectl get events --sort-by='.lastTimestamp'
```

---

## 🔍 Debugging y Troubleshooting

### **Comandos Útiles**

```bash
# Ver logs de múltiples Pods
kubectl logs -l app=nginx

# Ver logs con timestamps
kubectl logs nginx-pod --timestamps

# Seguir logs en tiempo real
kubectl logs -f nginx-pod

# Ver logs de contenedor específico
kubectl logs nginx-pod -c nginx

# Ejecutar comando en Pod
kubectl exec -it nginx-pod -- /bin/bash

# Copiar archivos desde/hacia Pod
kubectl cp nginx-pod:/etc/nginx/nginx.conf ./nginx.conf

# Ver descripción detallada
kubectl describe pod nginx-pod

# Ver YAML del recurso
kubectl get pod nginx-pod -o yaml

# Ver logs de eventos
kubectl get events --sort-by='.lastTimestamp'
```

### **Port Forwarding**

```bash
# Forward puerto local al Pod
kubectl port-forward nginx-pod 8080:80

# Forward puerto local al Service
kubectl port-forward service/nginx-service 8080:80
```

---

## 🧪 Ejercicios Prácticos

### **Ejercicio 1: Crear Pod Básico**
Crear un Pod simple con nginx y acceder a él.

### **Ejercicio 2: Deployment con Service**
Crear un Deployment de 3 réplicas con un Service.

### **Ejercicio 3: ConfigMaps y Secrets**
Configurar una aplicación usando ConfigMaps y Secrets.

### **Ejercicio 4: Networking**
Configurar comunicación entre diferentes Services.

### **Ejercicio 5: Troubleshooting**
Resolver problemas comunes en un cluster de Kubernetes.

---

## 🔗 Próximos Pasos

### **Después de dominar Kubernetes Básico:**
- [Kubernetes Avanzado](04-kubernetes-advanced.md)
- [Cloud Deployment](05-cloud-deployment.md)

### **Recursos Adicionales:**
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Kubernetes Tutorials](https://kubernetes.io/docs/tutorials/)
- [kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)

---

*Contenido del Módulo 8: DevOps y CI/CD*  
*Archivo: 03-kubernetes-basics.md*
