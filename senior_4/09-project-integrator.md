# 🚀 Proyecto Integrador: Sistema de Trading de Alta Frecuencia

## 🎯 Objetivo del Proyecto

Implementar un **Sistema de Trading de Alta Frecuencia** que integre todos los conceptos de arquitectura de sistemas críticos, alcanzando el nivel de **Experto Senior** en Express.js.

---

## 🏗️ Arquitectura del Sistema

### **Diagrama de Arquitectura**

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           HIGH-FREQUENCY TRADING SYSTEM                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐  │
│  │   Client    │    │   Client    │    │   Client    │    │   Client    │  │
│  │  Interface  │    │  Interface  │    │  Interface  │    │  Interface  │  │
│  └─────┬───────┘    └─────┬───────┘    └─────┬───────┘    └─────┬───────┘  │
│        │                  │                  │                  │          │
│        └──────────────────┼──────────────────┼──────────────────┘          │
│                           │                  │                             │
│                    ┌──────▼───────┐    ┌─────▼──────┐                      │
│                    │ Load Balancer │    │ API Gateway│                      │
│                    │   (HAProxy)  │    │   (Kong)  │                      │
│                    └──────┬───────┘    └─────┬──────┘                      │
│                           │                  │                             │
│        ┌──────────────────┼──────────────────┼──────────────────┐          │
│        │                  │                  │                  │          │
│  ┌─────▼─────┐    ┌──────▼──────┐    ┌─────▼──────┐    ┌─────▼─────┐      │
│  │ Trading   │    │  Market     │    │   Risk     │    │  Order    │      │
│  │ Engine    │    │   Data      │    │  Engine    │    │ Processor │      │
│  │ (Primary) │    │   Feed      │    │ (Primary)  │    │ (Primary) │      │
│  └─────┬─────┘    └──────┬──────┘    └─────┬──────┘    └─────┬─────┘      │
│        │                  │                  │                  │          │
│  ┌─────▼─────┐    ┌──────▼──────┐    ┌─────▼──────┐    ┌─────▼─────┐      │
│  │ Trading   │    │  Market     │    │   Risk     │    │  Order    │      │
│  │ Engine    │    │   Data      │    │  Engine    │    │ Processor │      │
│  │(Secondary)│    │   Feed      │    │(Secondary) │    │(Secondary)│      │
│  └─────┬─────┘    └──────┬──────┘    └─────┬──────┘    └─────┬─────┘      │
│        │                  │                  │                  │          │
│        └──────────────────┼──────────────────┼──────────────────┘          │
│                           │                  │                             │
│                    ┌──────▼───────┐    ┌─────▼──────┐                      │
│                    │   Redis      │    │  MongoDB   │                      │
│                    │  (Cache)     │    │ (Primary)  │                      │
│                    └──────┬───────┘    └─────┬──────┘                      │
│                           │                  │                             │
│                    ┌──────▼───────┐    ┌─────▼──────┐                      │
│                    │   Redis      │    │  MongoDB   │                      │
│                    │(Secondary)   │    │(Secondary) │                      │
│                    └──────────────┘    └────────────┘                      │
│                                                                             │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐  │
│  │ Monitoring  │    │   Alerting  │    │   Logging   │    │   Tracing   │  │
│  │ (Prometheus)│    │ (AlertMgr)  │    │  (ELK)      │    │  (Jaeger)   │  │
│  └─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘  │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 🐳 Docker Compose para Desarrollo

### **docker-compose.yml**

```yaml
version: '3.8'

services:
  # API Gateway
  kong:
    image: kong:3.4
    environment:
      KONG_DATABASE: "off"
      KONG_PROXY_ACCESS_LOG: /dev/stdout
      KONG_ADMIN_ACCESS_LOG: /dev/stdout
      KONG_PROXY_ERROR_LOG: /dev/stderr
      KONG_ADMIN_ERROR_LOG: /dev/stderr
      KONG_ADMIN_LISTEN: 0.0.0.0:8001
      KONG_DECLARATIVE_CONFIG: /var/lib/kong/kong.yml
    ports:
      - "8000:8000"
      - "8001:8001"
    volumes:
      - ./kong.yml:/var/lib/kong/kong.yml
    networks:
      - trading-network

  # Trading Engine Primary
  trading-engine-primary:
    build: ./trading-engine
    environment:
      NODE_ENV: development
      PORT: 3001
      REDIS_URL: redis://redis-primary:6379
      MONGODB_URI: mongodb://mongodb-primary:27017/trading
      INSTANCE_TYPE: primary
    ports:
      - "3001:3001"
    depends_on:
      - redis-primary
      - mongodb-primary
    networks:
      - trading-network

  # Trading Engine Secondary
  trading-engine-secondary:
    build: ./trading-engine
    environment:
      NODE_ENV: development
      PORT: 3002
      REDIS_URL: redis://redis-secondary:6379
      MONGODB_URI: mongodb://mongodb-secondary:27017/trading
      INSTANCE_TYPE: secondary
    ports:
      - "3002:3002"
    depends_on:
      - redis-secondary
      - mongodb-secondary
    networks:
      - trading-network

  # Market Data Feed
  market-data-feed:
    build: ./market-data-feed
    environment:
      NODE_ENV: development
      PORT: 3003
      REDIS_URL: redis://redis-primary:6379
    ports:
      - "3003:3003"
    depends_on:
      - redis-primary
    networks:
      - trading-network

  # Risk Engine
  risk-engine:
    build: ./risk-engine
    environment:
      NODE_ENV: development
      PORT: 3004
      REDIS_URL: redis://redis-primary:6379
      MONGODB_URI: mongodb://mongodb-primary:27017/trading
    ports:
      - "3004:3004"
    depends_on:
      - redis-primary
      - mongodb-primary
    networks:
      - trading-network

  # Order Processor
  order-processor:
    build: ./order-processor
    environment:
      NODE_ENV: development
      PORT: 3005
      REDIS_URL: redis://redis-primary:6379
      MONGODB_URI: mongodb://mongodb-primary:27017/trading
    ports:
      - "3005:3005"
    depends_on:
      - redis-primary
      - mongodb-primary
    networks:
      - trading-network

  # Redis Primary
  redis-primary:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis-primary-data:/data
    networks:
      - trading-network

  # Redis Secondary
  redis-secondary:
    image: redis:7-alpine
    ports:
      - "6380:6379"
    volumes:
      - redis-secondary-data:/data
    networks:
      - trading-network

  # MongoDB Primary
  mongodb-primary:
    image: mongo:6
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: password
    ports:
      - "27017:27017"
    volumes:
      - mongodb-primary-data:/data/db
    networks:
      - trading-network

  # MongoDB Secondary
  mongodb-secondary:
    image: mongo:6
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: password
    ports:
      - "27018:27017"
    volumes:
      - mongodb-secondary-data:/data/db
    networks:
      - trading-network

  # Prometheus
  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus-data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--web.console.libraries=/etc/prometheus/console_libraries'
      - '--web.console.templates=/etc/prometheus/consoles'
      - '--storage.tsdb.retention.time=200h'
      - '--web.enable-lifecycle'
    networks:
      - trading-network

  # Grafana
  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    environment:
      GF_SECURITY_ADMIN_PASSWORD: admin
    volumes:
      - grafana-data:/var/lib/grafana
    networks:
      - trading-network

volumes:
  redis-primary-data:
  redis-secondary-data:
  mongodb-primary-data:
  mongodb-secondary-data:
  prometheus-data:
  grafana-data:

networks:
  trading-network:
    driver: bridge
```

---

## ☸️ Kubernetes para Producción

### **Deployment del Trading Engine**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: trading-engine
  labels:
    app: trading-engine
spec:
  replicas: 3
  selector:
    matchLabels:
      app: trading-engine
  template:
    metadata:
      labels:
        app: trading-engine
    spec:
      containers:
      - name: trading-engine
        image: trading-engine:latest
        ports:
        - containerPort: 3001
        env:
        - name: NODE_ENV
          value: "production"
        - name: REDIS_URL
          valueFrom:
            secretKeyRef:
              name: redis-secret
              key: url
        - name: MONGODB_URI
          valueFrom:
            secretKeyRef:
              name: mongodb-secret
              key: uri
        resources:
          requests:
            memory: "512Mi"
            cpu: "500m"
          limits:
            memory: "1Gi"
            cpu: "1000m"
        livenessProbe:
          httpGet:
            path: /health
            port: 3001
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /health
            port: 3001
          initialDelaySeconds: 5
          periodSeconds: 5
        securityContext:
          runAsNonRoot: true
          runAsUser: 1000
          capabilities:
            drop:
            - ALL
```

### **Service del Trading Engine**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: trading-engine-service
  labels:
    app: trading-engine
spec:
  selector:
    app: trading-engine
  ports:
  - protocol: TCP
    port: 80
    targetPort: 3001
  type: ClusterIP
```

### **Horizontal Pod Autoscaler**

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: trading-engine-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: trading-engine
  minReplicas: 3
  maxReplicas: 100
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
    scaleUp:
      stabilizationWindowSeconds: 60
      policies:
      - type: Percent
        value: 100
        periodSeconds: 15
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
      - type: Percent
        value: 10
        periodSeconds: 60
```

---

## 🔧 Implementación del Trading Engine

### **Trading Engine Principal**

```typescript
// trading-engine/src/app.ts
import express from 'express';
import { createServer } from 'http';
import { Server } from 'socket.io';
import { TradingEngine } from './services/TradingEngine';
import { MarketDataService } from './services/MarketDataService';
import { RiskManagementService } from './services/RiskManagementService';
import { OrderExecutionService } from './services/OrderExecutionService';
import { PerformanceMonitor } from './monitoring/PerformanceMonitor';
import { SecurityManager } from './security/SecurityManager';
import { CircuitBreaker } from './resilience/CircuitBreaker';
import { RateLimiter } from './security/RateLimiter';
import { MetricsCollector } from './monitoring/MetricsCollector';

class TradingEngineApp {
  private app: express.Application;
  private server: any;
  private io: Server;
  private tradingEngine: TradingEngine;
  private marketDataService: MarketDataService;
  private riskManagementService: RiskManagementService;
  private orderExecutionService: OrderExecutionService;
  private performanceMonitor: PerformanceMonitor;
  private securityManager: SecurityManager;
  private circuitBreaker: CircuitBreaker;
  private rateLimiter: RateLimiter;
  private metricsCollector: MetricsCollector;

  constructor() {
    this.app = express();
    this.server = createServer(this.app);
    this.io = new Server(this.server, {
      cors: {
        origin: process.env.ALLOWED_ORIGINS?.split(',') || ['http://localhost:3000'],
        methods: ['GET', 'POST']
      }
    });

    this.initializeServices();
    this.setupMiddleware();
    this.setupRoutes();
    this.setupWebSocketHandlers();
    this.setupMonitoring();
  }

  private initializeServices(): void {
    this.tradingEngine = new TradingEngine();
    this.marketDataService = new MarketDataService();
    this.riskManagementService = new RiskManagementService();
    this.orderExecutionService = new OrderExecutionService();
    this.performanceMonitor = new PerformanceMonitor();
    this.securityManager = new SecurityManager();
    this.circuitBreaker = new CircuitBreaker({
      failureThreshold: 0.1,
      timeout: 60000,
      minimumRequestCount: 10
    });
    this.rateLimiter = new RateLimiter({
      windowMs: 15 * 60 * 1000, // 15 minutes
      max: 1000 // limit each IP to 1000 requests per windowMs
    });
    this.metricsCollector = new MetricsCollector();
  }

  private setupMiddleware(): void {
    // Security middleware
    this.app.use(this.securityManager.authenticate.bind(this.securityManager));
    this.app.use(this.rateLimiter.limit.bind(this.rateLimiter));
    
    // Performance monitoring
    this.app.use(this.performanceMonitor.middleware.bind(this.performanceMonitor));
    
    // Metrics collection
    this.app.use(this.metricsCollector.middleware.bind(this.metricsCollector));
    
    // Body parsing
    this.app.use(express.json({ limit: '10mb' }));
    this.app.use(express.urlencoded({ extended: true, limit: '10mb' }));
  }

  private setupRoutes(): void {
    // Health check
    this.app.get('/health', (req, res) => {
      res.status(200).json({
        status: 'healthy',
        timestamp: new Date().toISOString(),
        uptime: process.uptime(),
        memory: process.memoryUsage(),
        version: process.env.npm_package_version || '1.0.0'
      });
    });

    // Trading routes
    this.app.post('/api/v1/trade', 
      this.circuitBreaker.middleware.bind(this.circuitBreaker),
      async (req, res) => {
        try {
          const startTime = process.hrtime.bigint();
          
          const result = await this.tradingEngine.processTrade(req.body);
          
          const endTime = process.hrtime.bigint();
          const latency = Number(endTime - startTime) / 1000000; // Convert to ms
          
          // Record metrics
          this.metricsCollector.recordTradeLatency(latency);
          this.metricsCollector.recordTradeSuccess();
          
          res.status(200).json({
            success: true,
            tradeId: result.id,
            latency,
            timestamp: new Date().toISOString()
          });
          
        } catch (error) {
          this.metricsCollector.recordTradeFailure();
          res.status(500).json({
            success: false,
            error: error.message,
            timestamp: new Date().toISOString()
          });
        }
      }
    );

    // Market data routes
    this.app.get('/api/v1/market-data/:symbol', async (req, res) => {
      try {
        const marketData = await this.marketDataService.getMarketData(req.params.symbol);
        res.status(200).json(marketData);
      } catch (error) {
        res.status(500).json({
          success: false,
          error: error.message
        });
      }
    });

    // Risk management routes
    this.app.post('/api/v1/risk-assessment', async (req, res) => {
      try {
        const riskAssessment = await this.riskManagementService.assessRisk(req.body);
        res.status(200).json(riskAssessment);
      } catch (error) {
        res.status(500).json({
          success: false,
          error: error.message
        });
      }
    });
  }

  private setupWebSocketHandlers(): void {
    this.io.on('connection', (socket) => {
      console.log('Client connected:', socket.id);
      
      // Subscribe to market data updates
      socket.on('subscribe-market-data', (symbol) => {
        socket.join(`market-data-${symbol}`);
        console.log(`Client ${socket.id} subscribed to ${symbol}`);
      });
      
      // Subscribe to trade updates
      socket.on('subscribe-trades', (userId) => {
        socket.join(`trades-${userId}`);
        console.log(`Client ${socket.id} subscribed to trades for user ${userId}`);
      });
      
      socket.on('disconnect', () => {
        console.log('Client disconnected:', socket.id);
      });
    });
  }

  private setupMonitoring(): void {
    // Start performance monitoring
    this.performanceMonitor.start();
    
    // Start metrics collection
    this.metricsCollector.start();
    
    // Setup periodic health checks
    setInterval(async () => {
      await this.performHealthCheck();
    }, 30000); // Every 30 seconds
  }

  private async performHealthCheck(): Promise<void> {
    try {
      // Check Redis connection
      const redisHealth = await this.tradingEngine.checkRedisHealth();
      
      // Check MongoDB connection
      const mongoHealth = await this.tradingEngine.checkMongoHealth();
      
      // Check external services
      const externalHealth = await this.tradingEngine.checkExternalServices();
      
      if (!redisHealth || !mongoHealth || !externalHealth) {
        console.warn('Health check failed:', { redisHealth, mongoHealth, externalHealth });
        // Trigger alerting
        this.performanceMonitor.triggerAlert('health-check-failed', {
          redisHealth,
          mongoHealth,
          externalHealth
        });
      }
    } catch (error) {
      console.error('Health check error:', error);
    }
  }

  public start(port: number = 3001): void {
    this.server.listen(port, () => {
      console.log(`🚀 Trading Engine started on port ${port}`);
      console.log(`📊 Health check available at http://localhost:${port}/health`);
      console.log(`📈 Metrics available at http://localhost:${port}/metrics`);
    });
  }
}

// Start the application
const app = new TradingEngineApp();
app.start(parseInt(process.env.PORT || '3001'));
```

---

## 📊 Monitoreo y Métricas

### **Configuración de Prometheus**

```yaml
# prometheus.yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - "trading_rules.yml"

scrape_configs:
  - job_name: 'trading-engine'
    static_configs:
      - targets: ['trading-engine-primary:3001', 'trading-engine-secondary:3002']
    metrics_path: '/metrics'
    scrape_interval: 5s

  - job_name: 'market-data-feed'
    static_configs:
      - targets: ['market-data-feed:3003']
    metrics_path: '/metrics'
    scrape_interval: 5s

  - job_name: 'risk-engine'
    static_configs:
      - targets: ['risk-engine:3004']
    metrics_path: '/metrics'
    scrape_interval: 5s

  - job_name: 'order-processor'
    static_configs:
      - targets: ['order-processor:3005']
    metrics_path: '/metrics'
    scrape_interval: 5s
```

### **Reglas de Alertas**

```yaml
# trading_rules.yml
groups:
  - name: trading_alerts
    rules:
      - alert: HighTradeLatency
        expr: trading_latency_seconds > 0.001
        for: 1m
        labels:
          severity: warning
        annotations:
          summary: "High trade latency detected"
          description: "Trade latency is {{ $value }}s, exceeding 1ms threshold"

      - alert: HighErrorRate
        expr: rate(trading_errors_total[5m]) > 0.01
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "High error rate detected"
          description: "Error rate is {{ $value }} errors per second"

      - alert: LowThroughput
        expr: rate(trading_volume_total[5m]) < 1000
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Low trading throughput detected"
          description: "Throughput is {{ $value }} trades per second"
```

---

## 🔒 Configuración de Seguridad

### **Kong API Gateway Configuration**

```yaml
# kong.yml
_format_version: "2.1"
_transform: true

services:
  - name: trading-engine
    url: http://trading-engine-service
    routes:
      - name: trading-routes
        paths:
          - /api/v1/trade
          - /api/v1/market-data
          - /api/v1/risk-assessment
        strip_path: false
    plugins:
      - name: rate-limiting
        config:
          minute: 1000
          hour: 10000
          policy: local
      - name: key-auth
        config:
          key_names: ["apikey"]
          hide_credentials: true
      - name: cors
        config:
          origins: ["*"]
          methods: ["GET", "POST", "PUT", "DELETE"]
          headers: ["Content-Type", "Authorization"]
          exposed_headers: ["X-Request-Id"]
          credentials: true
          max_age: 3600

  - name: market-data-feed
    url: http://market-data-feed:3003
    routes:
      - name: market-data-routes
        paths:
          - /api/v1/market-data
        strip_path: false
    plugins:
      - name: rate-limiting
        config:
          minute: 5000
          hour: 50000
```

---

## 🚀 Despliegue y Escalabilidad

### **Script de Despliegue**

```bash
#!/bin/bash
# deploy.sh

echo "🚀 Deploying High-Frequency Trading System..."

# Build Docker images
echo "📦 Building Docker images..."
docker-compose build

# Start services
echo "🔧 Starting services..."
docker-compose up -d

# Wait for services to be ready
echo "⏳ Waiting for services to be ready..."
sleep 30

# Health checks
echo "🏥 Performing health checks..."
./health-check.sh

# Load testing
echo "📊 Running load tests..."
./load-test.sh

# Performance validation
echo "⚡ Validating performance..."
./performance-validation.sh

echo "✅ Deployment completed successfully!"
echo "📊 Monitor at: http://localhost:3000 (Grafana)"
echo "📈 Metrics at: http://localhost:9090 (Prometheus)"
echo "🔌 API Gateway at: http://localhost:8000 (Kong)"
```

---

## 🔗 Próximos Pasos

### **Después de completar el proyecto integrador:**
- [Final Learning Metrics](10-learning-metrics.md)

---

*Contenido del Módulo 10: Arquitectura de Sistemas Críticos*  
*Archivo: 09-project-integrator.md*
