# 🚀 Proyecto Integrador: Sistema E-commerce Distribuido

## 🎯 Objetivo

Integrar todos los conceptos aprendidos en el módulo para crear un sistema e-commerce completo y distribuido que demuestre arquitectura de microservicios avanzada.

---

## 🏗️ Arquitectura del Sistema

### **Componentes Principales**

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend      │    │   Mobile App    │    │   Admin Panel   │
│   (React)       │    │   (React Native)│    │   (Vue.js)      │
└─────────┬───────┘    └─────────┬───────┘    └─────────┬───────┘
          │                      │                      │
          └──────────────────────┼──────────────────────┘
                                 │
                    ┌─────────────▼─────────────┐
                    │      API Gateway          │
                    │      (Kong)               │
                    └─────────────┬─────────────┘
                                  │
          ┌───────────────────────┼───────────────────────┐
          │                       │                       │
┌─────────▼─────────┐  ┌─────────▼─────────┐  ┌─────────▼─────────┐
│   Service Mesh    │  │   Load Balancer   │  │   Rate Limiter    │
│   (Istio)         │  │   (Nginx)         │  │   (Redis)         │
└─────────┬─────────┘  └─────────┬─────────┘  └─────────┬─────────┘
          │                      │                      │
          └──────────────────────┼──────────────────────┘
                                 │
          ┌──────────────────────┼──────────────────────┐
          │                      │                      │
┌─────────▼─────────┐  ┌─────────▼─────────┐  ┌─────────▼─────────┐
│   User Service    │  │  Product Service  │  │  Order Service    │
│   (Node.js)       │  │   (Node.js)       │  │   (Node.js)       │
└─────────┬─────────┘  └─────────┬─────────┘  └─────────┬─────────┘
          │                      │                      │
┌─────────▼─────────┐  ┌─────────▼─────────┐  ┌─────────▼─────────┐
│   Auth Service    │  │ Inventory Service │  │ Payment Service   │
│   (Node.js)       │  │   (Node.js)       │  │   (Node.js)       │
└─────────┬─────────┘  └─────────┬─────────┘  └─────────┬─────────┘
          │                      │                      │
          └──────────────────────┼──────────────────────┘
                                 │
                    ┌─────────────▼─────────────┐
                    │      Event Bus            │
                    │      (RabbitMQ)           │
                    └─────────────┬─────────────┘
                                  │
          ┌───────────────────────┼───────────────────────┐
          │                       │                       │
┌─────────▼─────────┐  ┌─────────▼─────────┐  ┌─────────▼─────────┐
│   MongoDB         │  │     Redis         │  │   Event Store    │
│   (Primary)       │  │   (Cache/Session) │  │   (MongoDB)      │
└───────────────────┘  └───────────────────┘  └───────────────────┘
```

---

## 🔧 Implementación de Servicios

### **1. API Gateway (Kong)**

```yaml
# docker-compose.yml
version: '3.8'
services:
  kong:
    image: kong:3.4
    environment:
      KONG_DATABASE: postgres
      KONG_PG_HOST: postgres
      KONG_PG_USER: kong
      KONG_PG_PASSWORD: kong
      KONG_PROXY_ACCESS_LOG: /dev/stdout
      KONG_ADMIN_ACCESS_LOG: /dev/stdout
      KONG_PROXY_ERROR_LOG: /dev/stderr
      KONG_ADMIN_ERROR_LOG: /dev/stderr
      KONG_ADMIN_LISTEN: 0.0.0.0:8001
      KONG_ADMIN_GUI_URL: http://localhost:8002
    ports:
      - "8000:8000"
      - "8001:8001"
      - "8002:8002"
    depends_on:
      - postgres
    networks:
      - ecommerce-network

  postgres:
    image: postgres:13
    environment:
      POSTGRES_DB: kong
      POSTGRES_USER: kong
      POSTGRES_PASSWORD: kong
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - ecommerce-network

volumes:
  postgres_data:

networks:
  ecommerce-network:
    driver: bridge
```

```yaml
# kong.yml
_format_version: "2.1"
_transform: true

services:
  - name: user-service
    url: http://user-service:3001
    routes:
      - name: user-routes
        paths:
          - /users
          - /auth
        methods:
          - GET
          - POST
          - PUT
          - DELETE
        plugins:
          - name: rate-limiting
            config:
              minute: 100
              hour: 1000
          - name: jwt
            config:
              secret: your-secret-key
              key_claim_name: sub

  - name: product-service
    url: http://product-service:3002
    routes:
      - name: product-routes
        paths:
          - /products
          - /categories
        methods:
          - GET
          - POST
          - PUT
          - DELETE
        plugins:
          - name: rate-limiting
            config:
              minute: 200
              hour: 2000

  - name: order-service
    url: http://order-service:3003
    routes:
      - name: order-routes
        paths:
          - /orders
          - /cart
        methods:
          - GET
          - POST
          - PUT
          - DELETE
        plugins:
          - name: rate-limiting
            config:
              minute: 50
              hour: 500
          - name: jwt
            config:
              secret: your-secret-key
              key_claim_name: sub
```

### **2. Service Mesh (Istio)**

```yaml
# istio-config.yaml
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: ecommerce-vs
spec:
  hosts:
  - "*"
  gateways:
  - ecommerce-gateway
  http:
  - match:
    - uri:
        prefix: /users
    route:
    - destination:
        host: user-service
        subset: v1
      weight: 80
    - destination:
        host: user-service
        subset: v2
      weight: 20
    retries:
      attempts: 3
      perTryTimeout: 2s
    timeout: 10s
    cors:
      allowOrigin:
      - "*"
      allowMethods:
      - GET
      - POST
      - PUT
      - DELETE
      allowHeaders:
      - authorization
      - content-type
---
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: ecommerce-circuit-breaker
spec:
  host: "*"
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        http1MaxPendingRequests: 1000
        maxRequestsPerConnection: 10
    outlierDetection:
      consecutiveErrors: 5
      interval: 10s
      baseEjectionTime: 30s
      maxEjectionPercent: 10
```

### **3. Microservicios Core**

#### **User Service**

```typescript
// user-service/src/app.ts
import express from 'express';
import cors from 'cors';
import helmet from 'helmet';
import { userRoutes } from './routes/user.routes';
import { authRoutes } from './routes/auth.routes';
import { errorHandler } from './middleware/error.handler';
import { logger } from './utils/logger';
import { metricsCollector } from './utils/metrics';

const app = express();

// Middleware
app.use(helmet());
app.use(cors());
app.use(express.json());

// Request logging
app.use((req, res, next) => {
  logger.info(`${req.method} ${req.path}`, {
    method: req.method,
    path: req.path,
    userAgent: req.get('User-Agent'),
    ip: req.ip
  });
  next();
});

// Metrics collection
app.use((req, res, next) => {
  const start = Date.now();
  res.on('finish', () => {
    const duration = Date.now() - start;
    metricsCollector.recordResponseTime(req.path, req.method, duration, res.statusCode);
    metricsCollector.incrementRequestCount(req.path, req.method, res.statusCode);
  });
  next();
});

// Routes
app.use('/users', userRoutes);
app.use('/auth', authRoutes);

// Health check
app.get('/health', (req, res) => {
  res.json({ status: 'healthy', timestamp: new Date().toISOString() });
});

// Error handling
app.use(errorHandler);

export default app;
```

```typescript
// user-service/src/services/user.service.ts
import { User } from '../models/user.model';
import { EventBus } from '../utils/event-bus';
import { CacheService } from '../utils/cache';
import { logger } from '../utils/logger';

export class UserService {
  private eventBus: EventBus;
  private cache: CacheService;

  constructor() {
    this.eventBus = new EventBus();
    this.cache = new CacheService();
  }

  async createUser(userData: Partial<User>): Promise<User> {
    try {
      // Validate user data
      const user = new User(userData);
      await user.save();

      // Publish event
      await this.eventBus.publish('UserCreated', {
        userId: user.id,
        email: user.email,
        timestamp: new Date()
      });

      // Cache user data
      await this.cache.set(`user:${user.id}`, user, 3600);

      logger.info(`User created: ${user.id}`);
      return user;
    } catch (error) {
      logger.error('Error creating user:', error);
      throw error;
    }
  }

  async getUserById(userId: string): Promise<User | null> {
    try {
      // Try cache first
      const cachedUser = await this.cache.get(`user:${userId}`);
      if (cachedUser) {
        return cachedUser as User;
      }

      // Get from database
      const user = await User.findById(userId);
      if (user) {
        // Cache for future requests
        await this.cache.set(`user:${userId}`, user, 3600);
      }

      return user;
    } catch (error) {
      logger.error(`Error getting user ${userId}:`, error);
      throw error;
    }
  }

  async updateUser(userId: string, updateData: Partial<User>): Promise<User | null> {
    try {
      const user = await User.findByIdAndUpdate(userId, updateData, { new: true });
      
      if (user) {
        // Publish event
        await this.eventBus.publish('UserUpdated', {
          userId: user.id,
          changes: updateData,
          timestamp: new Date()
        });

        // Update cache
        await this.cache.set(`user:${userId}`, user, 3600);
      }

      return user;
    } catch (error) {
      logger.error(`Error updating user ${userId}:`, error);
      throw error;
    }
  }
}
```

#### **Product Service**

```typescript
// product-service/src/services/product.service.ts
import { Product } from '../models/product.model';
import { EventBus } from '../utils/event-bus';
import { CacheService } from '../utils/cache';
import { SearchService } from '../utils/search';
import { logger } from '../utils/logger';

export class ProductService {
  private eventBus: EventBus;
  private cache: CacheService;
  private search: SearchService;

  constructor() {
    this.eventBus = new EventBus();
    this.cache = new CacheService();
    this.search = new SearchService();
  }

  async createProduct(productData: Partial<Product>): Promise<Product> {
    try {
      const product = new Product(productData);
      await product.save();

      // Index for search
      await this.search.indexProduct(product);

      // Publish event
      await this.eventBus.publish('ProductCreated', {
        productId: product.id,
        name: product.name,
        category: product.category,
        timestamp: new Date()
      });

      // Cache product
      await this.cache.set(`product:${product.id}`, product, 7200);

      logger.info(`Product created: ${product.id}`);
      return product;
    } catch (error) {
      logger.error('Error creating product:', error);
      throw error;
    }
  }

  async searchProducts(query: string, filters: any): Promise<Product[]> {
    try {
      // Try cache first
      const cacheKey = `search:${query}:${JSON.stringify(filters)}`;
      const cachedResults = await this.cache.get(cacheKey);
      
      if (cachedResults) {
        return cachedResults as Product[];
      }

      // Search in database
      const products = await this.search.searchProducts(query, filters);
      
      // Cache results
      await this.cache.set(cacheKey, products, 1800);

      return products;
    } catch (error) {
      logger.error('Error searching products:', error);
      throw error;
    }
  }

  async updateInventory(productId: string, quantity: number): Promise<void> {
    try {
      const product = await Product.findById(productId);
      if (!product) {
        throw new Error('Product not found');
      }

      product.inventory -= quantity;
      if (product.inventory < 0) {
        throw new Error('Insufficient inventory');
      }

      await product.save();

      // Publish inventory update event
      await this.eventBus.publish('InventoryUpdated', {
        productId: product.id,
        quantity: quantity,
        newInventory: product.inventory,
        timestamp: new Date()
      });

      // Update cache
      await this.cache.set(`product:${productId}`, product, 7200);

      logger.info(`Inventory updated for product ${productId}: ${quantity} units`);
    } catch (error) {
      logger.error(`Error updating inventory for product ${productId}:`, error);
      throw error;
    }
  }
}
```

### **4. Event-Driven Architecture**

```typescript
// shared/event-bus.ts
import { EventEmitter } from 'events';
import { RabbitMQService } from './rabbitmq.service';
import { logger } from './utils/logger';

export class EventBus extends EventEmitter {
  private rabbitMQ: RabbitMQService;

  constructor() {
    super();
    this.rabbitMQ = new RabbitMQService();
    this.setupEventHandlers();
  }

  private setupEventHandlers(): void {
    // Handle local events
    this.on('UserCreated', async (data) => {
      await this.publishToQueue('UserCreated', data);
    });

    this.on('ProductCreated', async (data) => {
      await this.publishToQueue('ProductCreated', data);
    });

    this.on('OrderCreated', async (data) => {
      await this.publishToQueue('OrderCreated', data);
    });
  }

  async publishToQueue(eventType: string, data: any): Promise<void> {
    try {
      await this.rabbitMQ.publish(eventType, data);
      logger.info(`Event published to queue: ${eventType}`);
    } catch (error) {
      logger.error(`Error publishing event ${eventType}:`, error);
      throw error;
    }
  }

  async subscribeToQueue(eventType: string, handler: (data: any) => Promise<void>): Promise<void> {
    try {
      await this.rabbitMQ.subscribe(eventType, handler);
      logger.info(`Subscribed to queue: ${eventType}`);
    } catch (error) {
      logger.error(`Error subscribing to queue ${eventType}:`, error);
      throw error;
    }
  }
}
```

### **5. Saga Pattern Implementation**

```typescript
// order-service/src/sagas/order-saga.ts
import { SagaCoordinator } from './saga-coordinator';
import { OrderStep } from './order-step';
import { logger } from '../utils/logger';

export class OrderSaga {
  private coordinator: SagaCoordinator;
  private orderId: string;

  constructor(orderId: string) {
    this.orderId = orderId;
    this.coordinator = new SagaCoordinator(`order-${orderId}`);
    this.setupSteps();
  }

  private setupSteps(): void {
    // Step 1: Validate order
    this.coordinator.addStep(new OrderStep({
      name: 'Validate Order',
      execute: async () => {
        await this.validateOrder();
      },
      compensate: async () => {
        // No compensation needed for validation
      }
    }));

    // Step 2: Reserve inventory
    this.coordinator.addStep(new OrderStep({
      name: 'Reserve Inventory',
      execute: async () => {
        await this.reserveInventory();
      },
      compensate: async () => {
        await this.releaseInventory();
      }
    }));

    // Step 3: Process payment
    this.coordinator.addStep(new OrderStep({
      name: 'Process Payment',
      execute: async () => {
        await this.processPayment();
      },
      compensate: async () => {
        await this.refundPayment();
      }
    }));

    // Step 4: Create order
    this.coordinator.addStep(new OrderStep({
      name: 'Create Order',
      execute: async () => {
        await this.createOrder();
      },
      compensate: async () => {
        await this.cancelOrder();
      }
    }));

    // Step 5: Send confirmation
    this.coordinator.addStep(new OrderStep({
      name: 'Send Confirmation',
      execute: async () => {
        await this.sendConfirmation();
      }
      // No compensation needed for notifications
    }));
  }

  async execute(): Promise<void> {
    try {
      logger.info(`Starting order saga for order: ${this.orderId}`);
      await this.coordinator.execute();
      logger.info(`Order saga completed successfully for order: ${this.orderId}`);
    } catch (error) {
      logger.error(`Order saga failed for order ${this.orderId}:`, error);
      throw error;
    }
  }

  private async validateOrder(): Promise<void> {
    // Validate order data, user, products, etc.
    logger.info(`Validating order: ${this.orderId}`);
  }

  private async reserveInventory(): Promise<void> {
    // Reserve inventory for all products in order
    logger.info(`Reserving inventory for order: ${this.orderId}`);
  }

  private async processPayment(): Promise<void> {
    // Process payment for the order
    logger.info(`Processing payment for order: ${this.orderId}`);
  }

  private async createOrder(): Promise<void> {
    // Create the order in the database
    logger.info(`Creating order: ${this.orderId}`);
  }

  private async sendConfirmation(): Promise<void> {
    // Send confirmation email/SMS to user
    logger.info(`Sending confirmation for order: ${this.orderId}`);
  }

  // Compensation methods
  private async releaseInventory(): Promise<void> {
    logger.info(`Releasing inventory for order: ${this.orderId}`);
  }

  private async refundPayment(): Promise<void> {
    logger.info(`Refunding payment for order: ${this.orderId}`);
  }

  private async cancelOrder(): Promise<void> {
    logger.info(`Canceling order: ${this.orderId}`);
  }
}
```

---

## 🚀 Despliegue y Escalabilidad

### **Docker Compose para Desarrollo**

```yaml
# docker-compose.dev.yml
version: '3.8'
services:
  # API Gateway
  kong:
    image: kong:3.4
    environment:
      KONG_DATABASE: postgres
      KONG_PG_HOST: postgres
      KONG_PG_USER: kong
      KONG_PG_PASSWORD: kong
      KONG_PROXY_ACCESS_LOG: /dev/stdout
      KONG_ADMIN_ACCESS_LOG: /dev/stdout
    ports:
      - "8000:8000"
      - "8001:8001"
    depends_on:
      - postgres
    networks:
      - ecommerce-network

  # Microservices
  user-service:
    build: ./user-service
    ports:
      - "3001:3001"
    environment:
      NODE_ENV: development
      MONGODB_URI: mongodb://mongodb:27017/ecommerce
      REDIS_URL: redis://redis:6379
      RABBITMQ_URL: amqp://rabbitmq:5672
    depends_on:
      - mongodb
      - redis
      - rabbitmq
    networks:
      - ecommerce-network

  product-service:
    build: ./product-service
    ports:
      - "3002:3002"
    environment:
      NODE_ENV: development
      MONGODB_URI: mongodb://mongodb:27017/ecommerce
      REDIS_URL: redis://redis:6379
      RABBITMQ_URL: amqp://rabbitmq:5672
    depends_on:
      - mongodb
      - redis
      - rabbitmq
    networks:
      - ecommerce-network

  order-service:
    build: ./order-service
    ports:
      - "3003:3003"
    environment:
      NODE_ENV: development
      MONGODB_URI: mongodb://mongodb:27017/ecommerce
      REDIS_URL: redis://redis:6379
      RABBITMQ_URL: amqp://rabbitmq:5672
    depends_on:
      - mongodb
      - redis
      - rabbitmq
    networks:
      - ecommerce-network

  # Infrastructure
  mongodb:
    image: mongo:6.0
    ports:
      - "27017:27017"
    volumes:
      - mongodb_data:/data/db
    networks:
      - ecommerce-network

  redis:
    image: redis:7.0-alpine
    ports:
      - "6379:6379"
    networks:
      - ecommerce-network

  rabbitmq:
    image: rabbitmq:3.11-management
    ports:
      - "5672:5672"
      - "15672:15672"
    environment:
      RABBITMQ_DEFAULT_USER: admin
      RABBITMQ_DEFAULT_PASS: admin
    networks:
      - ecommerce-network

  # Monitoring
  prometheus:
    image: prom/prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml
    networks:
      - ecommerce-network

  grafana:
    image: grafana/grafana
    ports:
      - "3000:3000"
    environment:
      GF_SECURITY_ADMIN_PASSWORD: admin
    volumes:
      - grafana_data:/var/lib/grafana
    networks:
      - ecommerce-network

volumes:
  mongodb_data:
  grafana_data:

networks:
  ecommerce-network:
    driver: bridge
```

### **Kubernetes para Producción**

```yaml
# k8s/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: user-service
  labels:
    app: user-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: user-service
  template:
    metadata:
      labels:
        app: user-service
    spec:
      containers:
      - name: user-service
        image: ecommerce/user-service:latest
        ports:
        - containerPort: 3001
        env:
        - name: NODE_ENV
          value: "production"
        - name: MONGODB_URI
          valueFrom:
            secretKeyRef:
              name: mongodb-secret
              key: uri
        - name: REDIS_URL
          valueFrom:
            secretKeyRef:
              name: redis-secret
              key: url
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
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
---
apiVersion: v1
kind: Service
metadata:
  name: user-service
spec:
  selector:
    app: user-service
  ports:
  - protocol: TCP
    port: 80
    targetPort: 3001
  type: ClusterIP
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: user-service-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: user-service
  minReplicas: 3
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
```

---

## 📊 Monitoreo y Observabilidad

### **Prometheus Configuration**

```yaml
# monitoring/prometheus.yml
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

  - job_name: 'user-service'
    static_configs:
      - targets: ['user-service:3001']
    metrics_path: '/metrics'
    scrape_interval: 10s

  - job_name: 'product-service'
    static_configs:
      - targets: ['product-service:3002']
    metrics_path: '/metrics'
    scrape_interval: 10s

  - job_name: 'order-service'
    static_configs:
      - targets: ['order-service:3003']
    metrics_path: '/metrics'
    scrape_interval: 10s

  - job_name: 'kong'
    static_configs:
      - targets: ['kong:8001']
    metrics_path: '/metrics'
    scrape_interval: 10s
```

### **Grafana Dashboard**

```json
{
  "dashboard": {
    "title": "E-commerce Microservices Dashboard",
    "panels": [
      {
        "title": "Request Rate",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(http_requests_total[5m])",
            "legendFormat": "{{service}}"
          }
        ]
      },
      {
        "title": "Response Time",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))",
            "legendFormat": "{{service}} - 95th percentile"
          }
        ]
      },
      {
        "title": "Error Rate",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(http_requests_total{status=~\"5..\"}[5m])",
            "legendFormat": "{{service}} - 5xx errors"
          }
        ]
      },
      {
        "title": "Active Orders",
        "type": "stat",
        "targets": [
          {
            "expr": "orders_total",
            "legendFormat": "Total Orders"
          }
        ]
      }
    ]
  }
}
```

---

## 🔗 Próximos Pasos

### **Después de completar el proyecto integrador:**
- [Learning Metrics](10-learning-metrics.md)

---

*Contenido del Módulo 9: Arquitectura de Microservicios Avanzada*  
*Archivo: 09-project-integrator.md*
