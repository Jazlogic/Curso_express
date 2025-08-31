# 🔗 Service Mesh con Istio

## 🎯 Objetivo

Implementar y configurar Istio como service mesh para gestionar la comunicación, seguridad y observabilidad entre microservicios.

---

## 🔍 ¿Qué es Istio?

### **Definición**

Istio es una plataforma de service mesh open-source que proporciona control total sobre el tráfico de red entre microservicios, implementando políticas de seguridad y recopilando métricas detalladas.

### **Componentes Principales**

- **Data Plane**: Envoy proxies que interceptan el tráfico
- **Control Plane**: Istiod que gestiona la configuración
- **Pilot**: Descubre servicios y configura Envoy
- **Citadel**: Gestiona certificados y autenticación
- **Galley**: Valida y procesa configuraciones

---

## 🚀 Instalación de Istio

### **Instalación con Helm**

```bash
# Agregar repositorio de Istio
helm repo add istio https://istio-release.storage.googleapis.com/charts
helm repo update

# Instalar Istio base
helm install istio-base istio/base -n istio-system --create-namespace

# Instalar Istiod
helm install istiod istio/istiod -n istio-system

# Instalar Istio ingress gateway
helm install istio-ingress istio/gateway -n istio-system
```

### **Instalación con istioctl**

```bash
# Descargar Istio
curl -L https://istio.io/downloadIstio | sh -
cd istio-1.18.0

# Instalar Istio con perfil demo
./bin/istioctl install --set profile=demo -y

# Verificar instalación
./bin/istioctl verify-install
```

---

## ⚙️ Configuración Básica

### **Habilitar Istio en Namespace**

```yaml
# namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: microservices
  labels:
    istio-injection: enabled
```

### **Virtual Service y Destination Rule**

```yaml
# virtual-service.yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: user-service-vs
  namespace: microservices
spec:
  hosts:
  - user-service
  http:
  - route:
    - destination:
        host: user-service
        subset: v1
      weight: 80
    - destination:
        host: user-service
        subset: v2
      weight: 20
---
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: user-service-dr
  namespace: microservices
spec:
  host: user-service
  subsets:
  - name: v1
    labels:
      version: v1
  - name: v2
    labels:
      version: v2
```

---

## 🚦 Traffic Management

### **Load Balancing**

```yaml
# destination-rule-load-balancing.yaml
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: user-service-lb
spec:
  host: user-service
  trafficPolicy:
    loadBalancer:
      simple: LEAST_CONN
    connectionPool:
      tcp:
        maxConnections: 100
        connectTimeout: 30ms
      http:
        http1MaxPendingRequests: 1024
        maxRequestsPerConnection: 10
```

### **Circuit Breaker**

```yaml
# destination-rule-circuit-breaker.yaml
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: user-service-cb
spec:
  host: user-service
  trafficPolicy:
    outlierDetection:
      consecutive5xxErrors: 5
      interval: 10s
      baseEjectionTime: 30s
      maxEjectionPercent: 10
```

---

## 🔒 Security Policies

### **Authentication Policy**

```yaml
# authentication-policy.yaml
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: user-service-auth
  namespace: microservices
spec:
  selector:
    matchLabels:
      app: user-service
  rules:
  - from:
    - source:
        principals: ["cluster.local/ns/microservices/sa/default"]
    to:
    - operation:
        methods: ["GET", "POST"]
        paths: ["/api/users/*"]
```

### **Peer Authentication**

```yaml
# peer-authentication.yaml
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: microservices
spec:
  mtls:
    mode: STRICT
```

---

## 📊 Observabilidad

### **Kiali Dashboard**

```bash
# Instalar Kiali
helm install kiali-server kiali/kiali-server \
  --namespace istio-system \
  --set auth.strategy=anonymous
```

### **Grafana con Istio**

```bash
# Instalar Grafana con dashboards de Istio
helm install grafana grafana/grafana \
  --namespace istio-system \
  --set adminPassword=admin
```

---

## 🔄 Ejemplos de Implementación

### **Deployment con Sidecar**

```yaml
# user-service-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: user-service
  namespace: microservices
spec:
  replicas: 3
  selector:
    matchLabels:
      app: user-service
  template:
    metadata:
      labels:
        app: user-service
        version: v1
    spec:
      containers:
      - name: user-service
        image: user-service:latest
        ports:
        - containerPort: 8001
        env:
        - name: MONGODB_URI
          value: "mongodb://mongodb:27017/user-service"
      - name: istio-proxy
        image: auto
        ports:
        - containerPort: 15090
          name: http-envoy-prom
```

### **Service Entry para Servicios Externos**

```yaml
# service-entry.yaml
apiVersion: networking.istio.io/v1beta1
kind: ServiceEntry
metadata:
  name: external-api
spec:
  hosts:
  - api.external-service.com
  ports:
  - number: 443
    name: https
    protocol: HTTPS
  resolution: DNS
  location: MESH_EXTERNAL
```

---

## 🧪 Testing de Istio

### **Verificar Configuración**

```bash
# Verificar configuración de Istio
istioctl analyze -n microservices

# Verificar proxy status
istioctl proxy-status

# Verificar configuración de un pod
istioctl proxy-config all user-service-xxx-xxx -n microservices
```

### **Testing de Traffic Management**

```bash
# Generar tráfico de prueba
for i in {1..100}; do
  curl -H "Host: user-service" http://localhost:8001/api/users
  sleep 0.1
done
```

---

## 🔗 Próximos Pasos

### **Después de dominar Service Mesh con Istio:**
- [Event-Driven Architecture](03-event-driven-architecture.md)
- [API Gateway Patterns](04-api-gateway-patterns.md)

---

*Contenido del Módulo 9: Arquitectura de Microservicios Avanzada*  
*Archivo: 02-service-mesh-istio.md*
