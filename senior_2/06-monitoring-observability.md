# 📊 Monitoreo y Observabilidad

## 🎯 Objetivo

Implementar sistemas completos de monitoreo y observabilidad para aplicaciones en producción, incluyendo métricas, logs, tracing y alertas.

---

## 📈 Prometheus

### **¿Qué es Prometheus?**

Prometheus es un sistema de monitoreo y alerta open-source diseñado para sistemas distribuidos y microservicios.

### **Arquitectura de Prometheus**

```
┌─────────────────────────────────────────────────────────────────┐
│                        Prometheus                              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐            │
│  │   Storage   │  │   Query     │  │   Alert     │            │
│  │             │  │   Engine    │  │   Manager   │            │
│  └─────────────┘  └─────────────┘  └─────────────┘            │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
                    ┌─────────────────┐
                    │   Targets       │
                    │   (Scraping)    │
                    └─────────────────┘
```

### **Instalación de Prometheus**

#### **Con Helm**

```bash
# Agregar repositorio de Prometheus
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# Instalar Prometheus
helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  --set prometheus.prometheusSpec.serviceMonitorSelectorNilUsesHelmValues=false
```

#### **Con Docker Compose**

```yaml
version: '3.8'

services:
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--web.console.libraries=/etc/prometheus/console_libraries'
      - '--web.console.templates=/etc/prometheus/consoles'
      - '--storage.tsdb.retention.time=200h'
      - '--web.enable-lifecycle'

volumes:
  prometheus_data:
```

### **Configuración de Prometheus**

#### **prometheus.yml**

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - "alert_rules.yml"

alerting:
  alertmanagers:
    - static_configs:
        - targets:
          - alertmanager:9093

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'kubernetes-pods'
    kubernetes_sd_configs:
      - role: pod
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
        action: keep
        regex: true
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_path]
        action: replace
        target_label: __metrics_path__
        regex: (.+)
      - source_labels: [__address__, __meta_kubernetes_pod_annotation_prometheus_io_port]
        action: replace
        regex: ([^:]+)(?::\d+)?;(\d+)
        replacement: $1:$2
        target_label: __address__
      - action: labelmap
        regex: __meta_kubernetes_pod_label_(.+)
      - source_labels: [__meta_kubernetes_namespace]
        action: replace
        target_label: kubernetes_namespace
      - source_labels: [__meta_kubernetes_pod_name]
        action: replace
        target_label: kubernetes_pod_name

  - job_name: 'kubernetes-service-endpoints'
    kubernetes_sd_configs:
      - role: endpoints
    relabel_configs:
      - source_labels: [__meta_kubernetes_service_annotation_prometheus_io_scrape]
        action: keep
        regex: true
      - source_labels: [__meta_kubernetes_service_annotation_prometheus_io_scheme]
        action: replace
        target_label: __scheme__
        regex: (https?)
      - source_labels: [__meta_kubernetes_service_annotation_prometheus_io_path]
        action: replace
        target_label: __metrics_path__
        regex: (.+)
      - source_labels: [__address__, __meta_kubernetes_service_annotation_prometheus_io_port]
        action: replace
        regex: ([^:]+)(?::\d+)?;(\d+)
        replacement: $1:$2
        target_label: __address__
      - action: labelmap
        regex: __meta_kubernetes_service_label_(.+)
      - source_labels: [__meta_kubernetes_namespace]
        action: replace
        target_label: kubernetes_namespace
      - source_labels: [__meta_kubernetes_service_name]
        action: replace
        target_label: kubernetes_name
```

### **Métricas Personalizadas**

#### **Node.js Application**

```javascript
const prometheus = require('prom-client');

// Contador de requests HTTP
const httpRequestsTotal = new prometheus.Counter({
  name: 'http_requests_total',
  help: 'Total number of HTTP requests',
  labelNames: ['method', 'route', 'status_code']
});

// Histograma de duración de requests
const httpRequestDuration = new prometheus.Histogram({
  name: 'http_request_duration_seconds',
  help: 'Duration of HTTP requests in seconds',
  labelNames: ['method', 'route'],
  buckets: [0.1, 0.5, 1, 2, 5]
});

// Gauge de conexiones activas
const activeConnections = new prometheus.Gauge({
  name: 'active_connections',
  help: 'Number of active connections'
});

// Middleware para Express
app.use((req, res, next) => {
  const start = Date.now();
  
  res.on('finish', () => {
    const duration = (Date.now() - start) / 1000;
    
    httpRequestsTotal.inc({
      method: req.method,
      route: req.route?.path || req.path,
      status_code: res.statusCode
    });
    
    httpRequestDuration.observe({
      method: req.method,
      route: req.route?.path || req.path
    }, duration);
  });
  
  next();
});

// Endpoint de métricas
app.get('/metrics', async (req, res) => {
  res.set('Content-Type', prometheus.register.contentType);
  res.end(await prometheus.register.metrics());
});
```

#### **Python Application**

```python
from prometheus_client import Counter, Histogram, Gauge, generate_latest
from flask import Flask, request, Response
import time

app = Flask(__name__)

# Métricas
http_requests_total = Counter('http_requests_total', 'Total HTTP requests', ['method', 'endpoint', 'status'])
http_request_duration = Histogram('http_request_duration_seconds', 'HTTP request duration', ['method', 'endpoint'])
active_connections = Gauge('active_connections', 'Number of active connections')

@app.before_request
def before_request():
    request.start_time = time.time()

@app.after_request
def after_request(response):
    duration = time.time() - request.start_time
    
    http_requests_total.labels(
        method=request.method,
        endpoint=request.endpoint,
        status=response.status_code
    ).inc()
    
    http_request_duration.labels(
        method=request.method,
        endpoint=request.endpoint
    ).observe(duration)
    
    return response

@app.route('/metrics')
def metrics():
    return Response(generate_latest(), mimetype='text/plain')
```

### **Alertas de Prometheus**

#### **alert_rules.yml**

```yaml
groups:
  - name: node_alerts
    rules:
      - alert: HighCPUUsage
        expr: 100 - (avg by(instance) (irate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 80
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High CPU usage on {{ $labels.instance }}"
          description: "CPU usage is above 80% for 5 minutes"

      - alert: HighMemoryUsage
        expr: (node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes) / node_memory_MemTotal_bytes * 100 > 85
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High memory usage on {{ $labels.instance }}"
          description: "Memory usage is above 85% for 5 minutes"

      - alert: DiskSpaceLow
        expr: (node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}) * 100 < 10
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "Low disk space on {{ $labels.instance }}"
          description: "Disk space is below 10%"

  - name: application_alerts
    rules:
      - alert: HighErrorRate
        expr: rate(http_requests_total{status=~"5.."}[5m]) / rate(http_requests_total[5m]) * 100 > 5
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "High error rate detected"
          description: "Error rate is above 5% for 2 minutes"

      - alert: HighResponseTime
        expr: histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m])) > 2
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High response time detected"
          description: "95th percentile response time is above 2 seconds"
```

---

## 📊 Grafana

### **¿Qué es Grafana?**

Grafana es una plataforma de visualización y análisis de datos que permite crear dashboards interactivos para métricas, logs y traces.

### **Instalación de Grafana**

#### **Con Docker**

```bash
docker run -d \
  --name grafana \
  -p 3000:3000 \
  -e GF_SECURITY_ADMIN_PASSWORD=admin \
  grafana/grafana:latest
```

#### **Con Helm**

```bash
helm install grafana grafana/grafana \
  --namespace monitoring \
  --set adminPassword=admin \
  --set service.type=LoadBalancer
```

### **Configuración de Data Sources**

#### **Prometheus Data Source**

```json
{
  "name": "Prometheus",
  "type": "prometheus",
  "url": "http://prometheus:9090",
  "access": "proxy",
  "isDefault": true
}
```

#### **InfluxDB Data Source**

```json
{
  "name": "InfluxDB",
  "type": "influxdb",
  "url": "http://influxdb:8086",
  "database": "metrics",
  "user": "admin",
  "secureJsonData": {
    "password": "password"
  }
}
```

### **Dashboards de Grafana**

#### **Dashboard de Sistema**

```json
{
  "dashboard": {
    "id": null,
    "title": "System Overview",
    "tags": ["system", "overview"],
    "timezone": "browser",
    "panels": [
      {
        "id": 1,
        "title": "CPU Usage",
        "type": "graph",
        "targets": [
          {
            "expr": "100 - (avg by(instance) (irate(node_cpu_seconds_total{mode=\"idle\"}[5m])) * 100)",
            "legendFormat": "{{instance}}"
          }
        ],
        "yAxes": [
          {
            "min": 0,
            "max": 100,
            "label": "CPU Usage (%)"
          }
        ]
      },
      {
        "id": 2,
        "title": "Memory Usage",
        "type": "graph",
        "targets": [
          {
            "expr": "(node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes) / node_memory_MemTotal_bytes * 100",
            "legendFormat": "{{instance}}"
          }
        ],
        "yAxes": [
          {
            "min": 0,
            "max": 100,
            "label": "Memory Usage (%)"
          }
        ]
      },
      {
        "id": 3,
        "title": "Disk Usage",
        "type": "graph",
        "targets": [
          {
            "expr": "(node_filesystem_size_bytes{mountpoint=\"/\"} - node_filesystem_avail_bytes{mountpoint=\"/\"}) / node_filesystem_size_bytes{mountpoint=\"/\"} * 100",
            "legendFormat": "{{instance}}"
          }
        ],
        "yAxes": [
          {
            "min": 0,
            "max": 100,
            "label": "Disk Usage (%)"
          }
        ]
      }
    ],
    "time": {
      "from": "now-1h",
      "to": "now"
    },
    "refresh": "10s"
  }
}
```

#### **Dashboard de Aplicación**

```json
{
  "dashboard": {
    "id": null,
    "title": "Application Metrics",
    "tags": ["application", "metrics"],
    "timezone": "browser",
    "panels": [
      {
        "id": 1,
        "title": "HTTP Requests per Second",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(http_requests_total[5m])",
            "legendFormat": "{{method}} {{route}}"
          }
        ],
        "yAxes": [
          {
            "label": "Requests/sec"
          }
        ]
      },
      {
        "id": 2,
        "title": "Response Time",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))",
            "legendFormat": "95th percentile - {{method}} {{route}}"
          }
        ],
        "yAxes": [
          {
            "label": "Response Time (seconds)"
          }
        ]
      },
      {
        "id": 3,
        "title": "Error Rate",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(http_requests_total{status=~\"5..\"}[5m]) / rate(http_requests_total[5m]) * 100",
            "legendFormat": "Error Rate %"
          }
        ],
        "yAxes": [
          {
            "min": 0,
            "max": 100,
            "label": "Error Rate (%)"
          }
        ]
      }
    ],
    "time": {
      "from": "now-1h",
      "to": "now"
    },
    "refresh": "10s"
  }
}
```

---

## 🔍 Jaeger (Distributed Tracing)

### **¿Qué es Jaeger?**

Jaeger es un sistema de distributed tracing open-source que permite monitorear y diagnosticar transacciones en arquitecturas de microservicios.

### **Instalación de Jaeger**

#### **Con Docker Compose**

```yaml
version: '3.8'

services:
  jaeger:
    image: jaegertracing/all-in-one:latest
    container_name: jaeger
    ports:
      - "16686:16686"
      - "14268:14268"
      - "14250:14250"
    environment:
      - COLLECTOR_OTLP_ENABLED=true
    networks:
      - jaeger

networks:
  jaeger:
    driver: bridge
```

#### **Con Helm**

```bash
helm repo add jaegertracing https://jaegertracing.github.io/helm-charts
helm repo update

helm install jaeger jaegertracing/jaeger \
  --namespace monitoring \
  --set query.service.type=LoadBalancer
```

### **Integración con Node.js**

```javascript
const { initTracer } = require('jaeger-client');
const { Tags, FORMAT_HTTP_HEADERS } = require('opentracing');

// Configuración del tracer
const config = {
  serviceName: 'my-app',
  sampler: {
    type: 'const',
    param: 1,
  },
  reporter: {
    logSpans: true,
    agentHost: 'jaeger',
    agentPort: 6832,
  },
};

const options = {
  logger: console,
};

const tracer = initTracer(config, options);

// Middleware para Express
app.use((req, res, next) => {
  const span = tracer.startSpan('http_request');
  
  // Inyectar contexto en headers
  const headers = {};
  tracer.inject(span, FORMAT_HTTP_HEADERS, headers);
  
  span.setTag(Tags.HTTP_METHOD, req.method);
  span.setTag(Tags.HTTP_URL, req.url);
  
  res.on('finish', () => {
    span.setTag(Tags.HTTP_STATUS_CODE, res.statusCode);
    span.finish();
  });
  
  next();
});

// Ejemplo de operación con tracing
async function processOrder(orderId) {
  const span = tracer.startSpan('process_order');
  span.setTag('order_id', orderId);
  
  try {
    // Procesar orden
    const result = await orderService.process(orderId);
    
    span.setTag('result', 'success');
    span.log({ event: 'order_processed', orderId });
    
    return result;
  } catch (error) {
    span.setTag('error', true);
    span.setTag('error.message', error.message);
    span.log({ event: 'error', error: error.stack });
    
    throw error;
  } finally {
    span.finish();
  }
}
```

### **Integración con Python**

```python
from jaeger_client import Config
from flask import Flask, request
import opentracing
from opentracing.ext import tags

app = Flask(__name__)

# Configuración del tracer
def init_tracer(service):
    config = Config(
        config={
            'sampler': {'type': 'const', 'param': 1},
            'logging': True,
            'local_agent': {'reporting_host': 'jaeger', 'reporting_port': 6832}
        },
        service_name=service
    )
    return config.initialize_tracer()

tracer = init_tracer('my-app')

# Middleware para Flask
@app.before_request
def before_request():
    span = tracer.start_span('http_request')
    span.set_tag(tags.HTTP_METHOD, request.method)
    span.set_tag(tags.HTTP_URL, request.url)
    
    # Guardar span en request
    request.span = span

@app.after_request
def after_request(response):
    if hasattr(request, 'span'):
        request.span.set_tag(tags.HTTP_STATUS_CODE, response.status_code)
        request.span.finish()
    
    return response

# Ejemplo de operación con tracing
def process_order(order_id):
    with tracer.start_span('process_order') as span:
        span.set_tag('order_id', order_id)
        
        try:
            # Procesar orden
            result = order_service.process(order_id)
            
            span.set_tag('result', 'success')
            span.log_kv({'event': 'order_processed', 'order_id': order_id})
            
            return result
        except Exception as e:
            span.set_tag('error', True)
            span.set_tag('error.message', str(e))
            span.log_kv({'event': 'error', 'error': str(e)})
            
            raise
```

---

## 📝 ELK Stack (Elasticsearch, Logstash, Kibana)

### **¿Qué es ELK Stack?**

ELK Stack es una combinación de tres herramientas open-source:
- **Elasticsearch**: Motor de búsqueda y análisis
- **Logstash**: Procesamiento de logs
- **Kibana**: Visualización y exploración de datos

### **Instalación con Docker Compose**

```yaml
version: '3.8'

services:
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.11.0
    container_name: elasticsearch
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
      - "ES_JAVA_OPTS=-Xms512m -Xmx512m"
    ports:
      - "9200:9200"
    volumes:
      - elasticsearch_data:/usr/share/elasticsearch/data
    networks:
      - elk

  logstash:
    image: docker.elastic.co/logstash/logstash:8.11.0
    container_name: logstash
    ports:
      - "5044:5044"
      - "5000:5000/tcp"
      - "5000:5000/udp"
      - "9600:9600"
    environment:
      LS_JAVA_OPTS: "-Xmx256m -Xms256m"
    volumes:
      - ./logstash/pipeline:/usr/share/logstash/pipeline
      - ./logstash/config/logstash.yml:/usr/share/logstash/config/logstash.yml
    networks:
      - elk
    depends_on:
      - elasticsearch

  kibana:
    image: docker.elastic.co/kibana/kibana:8.11.0
    container_name: kibana
    ports:
      - "5601:5601"
    environment:
      ELASTICSEARCH_HOSTS: http://elasticsearch:9200
    networks:
      - elk
    depends_on:
      - elasticsearch

volumes:
  elasticsearch_data:

networks:
  elk:
    driver: bridge
```

### **Configuración de Logstash**

#### **pipeline/logstash.conf**

```ruby
input {
  beats {
    port => 5044
  }
  tcp {
    port => 5000
    codec => json
  }
}

filter {
  if [type] == "application" {
    grok {
      match => { "message" => "%{TIMESTAMP_ISO8601:timestamp} %{LOGLEVEL:level} %{GREEDYDATA:message}" }
    }
    
    date {
      match => [ "timestamp", "ISO8601" ]
    }
    
    mutate {
      remove_field => [ "timestamp" ]
    }
  }
  
  if [type] == "access" {
    grok {
      match => { "message" => "%{IPORHOST:clientip} %{USER:ident} %{USER:auth} \[%{HTTPDATE:timestamp}\] \"%{WORD:verb} %{DATA:request} HTTP/%{NUMBER:httpversion}\" %{NUMBER:response} %{NUMBER:bytes}" }
    }
    
    date {
      match => [ "timestamp", "dd/MMM/yyyy:HH:mm:ss Z" ]
    }
    
    geoip {
      source => "clientip"
    }
  }
}

output {
  elasticsearch {
    hosts => ["elasticsearch:9200"]
    index => "%{[@metadata][beat]}-%{[@metadata][version]}-%{+YYYY.MM.dd}"
  }
  stdout { codec => rubydebug }
}
```

### **Filebeat para Kubernetes**

#### **filebeat.yml**

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: filebeat-config
  namespace: monitoring
data:
  filebeat.yml: |
    filebeat.inputs:
    - type: container
      paths:
        - /var/log/containers/*.log
      processors:
        - add_kubernetes_metadata:
            host: ${NODE_NAME}
            matchers:
            - logs_path:
                logs_path: "/var/log/containers/"

    - type: log
      paths:
        - /var/log/syslog
        - /var/log/auth.log
      fields:
        type: system

    processors:
      - add_host_metadata: ~
      - add_cloud_metadata: ~

    output.elasticsearch:
      hosts: ["elasticsearch:9200"]
      indices:
        - index: "filebeat-%{[agent.version]}-%{+yyyy.MM.dd}"

    setup.kibana:
      host: "kibana:5601"
---
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: filebeat
  namespace: monitoring
spec:
  selector:
    matchLabels:
      app: filebeat
  template:
    metadata:
      labels:
        app: filebeat
    spec:
      serviceAccountName: filebeat
      containers:
      - name: filebeat
        image: docker.elastic.co/beats/filebeat:8.11.0
        args:
          - "-c"
          - "/etc/filebeat.yml"
          - "-e"
        env:
        - name: NODE_NAME
          valueFrom:
            fieldRef:
              fieldPath: spec.nodeName
        securityContext:
          runAsUser: 0
        volumeMounts:
        - name: filebeat-config
          mountPath: /etc/filebeat.yml
          subPath: filebeat.yml
        - name: varlog
          mountPath: /var/log
        - name: varlibdockercontainers
          mountPath: /var/lib/docker/containers
          readOnly: true
      volumes:
      - name: filebeat-config
        configMap:
          name: filebeat-config
      - name: varlog
        hostPath:
          path: /var/log
      - name: varlibdockercontainers
        hostPath:
          path: /var/lib/docker/containers
```

---

## 🚨 Sistema de Alertas

### **Alertmanager**

#### **Configuración de Alertmanager**

```yaml
global:
  resolve_timeout: 5m
  slack_api_url: 'https://hooks.slack.com/services/YOUR/SLACK/WEBHOOK'

route:
  group_by: ['alertname']
  group_wait: 10s
  group_interval: 10s
  repeat_interval: 1h
  receiver: 'web.hook'
  routes:
  - match:
      severity: critical
    receiver: 'slack.critical'
    continue: true
  - match:
      severity: warning
    receiver: 'slack.warning'

receivers:
- name: 'web.hook'
  webhook_configs:
  - url: 'http://127.0.0.1:5001/'

- name: 'slack.critical'
  slack_configs:
  - channel: '#alerts-critical'
    title: '{{ range .Alerts }}{{ .Annotations.summary }}{{ end }}'
    text: '{{ range .Alerts }}{{ .Annotations.description }}{{ end }}'
    color: 'danger'

- name: 'slack.warning'
  slack_configs:
  - channel: '#alerts-warning'
    title: '{{ range .Alerts }}{{ .Annotations.summary }}{{ end }}'
    text: '{{ range .Alerts }}{{ .Annotations.description }}{{ end }}'
    color: 'warning'
```

### **Integración con Slack**

#### **Webhook de Slack**

```python
from flask import Flask, request, jsonify
import requests
import json

app = Flask(__name__)

SLACK_WEBHOOK_URL = "https://hooks.slack.com/services/YOUR/SLACK/WEBHOOK"

@app.route('/webhook', methods=['POST'])
def webhook():
    data = request.json
    
    # Procesar alertas de Prometheus
    for alert in data.get('alerts', []):
        send_slack_alert(alert)
    
    return jsonify({'status': 'success'})

def send_slack_alert(alert):
    # Preparar mensaje para Slack
    message = {
        "text": f"🚨 *{alert['labels']['alertname']}*",
        "attachments": [
            {
                "color": get_color(alert['labels']['severity']),
                "fields": [
                    {
                        "title": "Status",
                        "value": alert['status'],
                        "short": True
                    },
                    {
                        "title": "Severity",
                        "value": alert['labels']['severity'],
                        "short": True
                    },
                    {
                        "title": "Description",
                        "value": alert['annotations']['description'],
                        "short": False
                    }
                ],
                "footer": "Prometheus Alertmanager"
            }
        ]
    }
    
    # Enviar a Slack
    requests.post(SLACK_WEBHOOK_URL, json=message)

def get_color(severity):
    colors = {
        'critical': 'danger',
        'warning': 'warning',
        'info': 'good'
    }
    return colors.get(severity, 'good')

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5001)
```

---

## 🧪 Ejercicios Prácticos

### **Ejercicio 1: Configurar Prometheus**
Instalar y configurar Prometheus para monitorear una aplicación.

### **Ejercicio 2: Crear Dashboards en Grafana**
Crear dashboards personalizados para métricas de sistema y aplicación.

### **Ejercicio 3: Implementar Distributed Tracing**
Configurar Jaeger para tracing en una aplicación Node.js o Python.

### **Ejercicio 4: Configurar ELK Stack**
Implementar logging centralizado con Elasticsearch, Logstash y Kibana.

### **Ejercicio 5: Sistema de Alertas**
Configurar alertas automáticas con notificaciones en Slack.

---

## 🔗 Próximos Pasos

### **Después de dominar Monitoreo y Observabilidad:**
- [Security in DevOps](07-security-devops.md)
- [Exercises](08-exercises.md)

### **Recursos Adicionales:**
- [Prometheus Documentation](https://prometheus.io/docs/)
- [Grafana Documentation](https://grafana.com/docs/)
- [Jaeger Documentation](https://www.jaegertracing.io/docs/)
- [ELK Stack Documentation](https://www.elastic.co/guide/)

---

*Contenido del Módulo 8: DevOps y CI/CD*  
*Archivo: 06-monitoring-observability.md*
