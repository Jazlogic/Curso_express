# 🏗️ Arquitectura de Microservicios y Principios

## 🎯 Objetivo

Comprender los fundamentos de la arquitectura de microservicios, sus principios, patrones de diseño y estrategias de implementación para sistemas empresariales escalables.

---

## 🔍 ¿Qué son los Microservicios?

### **Definición**

Los microservicios son un estilo de arquitectura que estructura una aplicación como una colección de servicios pequeños, autónomos y altamente cohesivos que se comunican a través de APIs bien definidas.

### **Características Principales**

- **Independencia**: Cada servicio puede desarrollarse, desplegarse y escalar independientemente
- **Autonomía**: Los servicios tienen sus propias bases de datos y lógica de negocio
- **Especialización**: Cada servicio se enfoca en una funcionalidad específica
- **Resiliencia**: Los fallos en un servicio no afectan a todo el sistema
- **Escalabilidad**: Los servicios pueden escalar independientemente según la demanda

---

## 🏛️ Principios de Microservicios

### **1. Single Responsibility Principle (SRP)**

Cada microservicio debe tener una sola razón para cambiar y una sola responsabilidad de negocio.

```typescript
// ❌ Mal: Servicio con múltiples responsabilidades
class UserOrderService {
  createUser() { /* ... */ }
  createOrder() { /* ... */ }
  processPayment() { /* ... */ }
  sendNotification() { /* ... */ }
}

// ✅ Bien: Servicios especializados
class UserService {
  createUser() { /* ... */ }
  updateUser() { /* ... */ }
  deleteUser() { /* ... */ }
}

class OrderService {
  createOrder() { /* ... */ }
  updateOrder() { /* ... */ }
  cancelOrder() { /* ... */ }
}
```

### **2. Bounded Context**

Cada microservicio debe tener un contexto de dominio claramente definido y acotado.

```typescript
// User Bounded Context
interface User {
  id: string;
  email: string;
  password: string;
  profile: UserProfile;
}

interface UserProfile {
  firstName: string;
  lastName: string;
  dateOfBirth: Date;
}

// Order Bounded Context
interface Order {
  id: string;
  userId: string; // Reference to User
  items: OrderItem[];
  total: number;
  status: OrderStatus;
}

interface OrderItem {
  productId: string; // Reference to Product
  quantity: number;
  price: number;
}
```

### **3. Database per Service**

Cada microservicio debe tener su propia base de datos para mantener la independencia.

```typescript
// User Service Database Schema
interface UserDatabase {
  users: User[];
  userProfiles: UserProfile[];
  userSessions: UserSession[];
}

// Order Service Database Schema
interface OrderDatabase {
  orders: Order[];
  orderItems: OrderItem[];
  orderHistory: OrderHistory[];
}
```

---

## 🏗️ Patrones de Arquitectura

### **1. API Gateway Pattern**

El API Gateway actúa como punto de entrada único para todas las solicitudes del cliente.

```typescript
// API Gateway Implementation
import express from 'express';
import { createProxyMiddleware } from 'http-proxy-middleware';

const app = express();

// Route to User Service
app.use('/api/users', createProxyMiddleware({
  target: 'http://user-service:8001',
  changeOrigin: true,
  pathRewrite: {
    '^/api/users': '/api'
  }
}));

// Route to Order Service
app.use('/api/orders', createProxyMiddleware({
  target: 'http://order-service:8002',
  changeOrigin: true,
  pathRewrite: {
    '^/api/orders': '/api'
  }
}));

// Route to Product Service
app.use('/api/products', createProxyMiddleware({
  target: 'http://product-service:8003',
  changeOrigin: true,
  pathRewrite: {
    '^/api/products': '/api'
  }
}));

app.listen(8000, () => {
  console.log('API Gateway running on port 8000');
});
```

### **2. Service Discovery Pattern**

Los servicios se registran y descubren dinámicamente en el sistema.

```typescript
// Service Registry Implementation
import express from 'express';
import { ServiceRegistry } from './service-registry';

const app = express();
const serviceRegistry = new ServiceRegistry();

// Register service
app.post('/register', (req, res) => {
  const { serviceName, serviceUrl, healthCheckUrl } = req.body;
  
  serviceRegistry.register(serviceName, serviceUrl, healthCheckUrl);
  
  res.status(200).json({
    message: 'Service registered successfully',
    service: { serviceName, serviceUrl, healthCheckUrl }
  });
});

// Discover service
app.get('/discover/:serviceName', (req, res) => {
  const { serviceName } = req.params;
  const service = serviceRegistry.discover(serviceName);
  
  if (service) {
    res.json(service);
  } else {
    res.status(404).json({ error: 'Service not found' });
  }
});

// Health check
app.get('/health', (req, res) => {
  const services = serviceRegistry.getAllServices();
  const healthyServices = services.filter(service => service.isHealthy());
  
  res.json({
    totalServices: services.length,
    healthyServices: healthyServices.length,
    services: services
  });
});

app.listen(3000, () => {
  console.log('Service Registry running on port 3000');
});
```

### **3. Circuit Breaker Pattern**

Protege el sistema de fallos en cascada cuando un servicio no responde.

```typescript
// Circuit Breaker Implementation
class CircuitBreaker {
  private state: 'CLOSED' | 'OPEN' | 'HALF_OPEN' = 'CLOSED';
  private failureCount: number = 0;
  private lastFailureTime: number = 0;
  private readonly failureThreshold: number;
  private readonly resetTimeout: number;

  constructor(failureThreshold: number = 5, resetTimeout: number = 60000) {
    this.failureThreshold = failureThreshold;
    this.resetTimeout = resetTimeout;
  }

  async execute<T>(fn: () => Promise<T>): Promise<T> {
    if (this.state === 'OPEN') {
      if (Date.now() - this.lastFailureTime > this.resetTimeout) {
        this.state = 'HALF_OPEN';
      } else {
        throw new Error('Circuit breaker is OPEN');
      }
    }

    try {
      const result = await fn();
      this.onSuccess();
      return result;
    } catch (error) {
      this.onFailure();
      throw error;
    }
  }

  private onSuccess(): void {
    this.failureCount = 0;
    this.state = 'CLOSED';
  }

  private onFailure(): void {
    this.failureCount++;
    this.lastFailureTime = Date.now();

    if (this.failureCount >= this.failureThreshold) {
      this.state = 'OPEN';
    }
  }

  getState(): string {
    return this.state;
  }
}

// Usage Example
const circuitBreaker = new CircuitBreaker(3, 30000);

try {
  const result = await circuitBreaker.execute(async () => {
    // Call external service
    return await externalService.call();
  });
  console.log('Success:', result);
} catch (error) {
  console.error('Error:', error.message);
}
```

---

## 🔄 Estrategias de Comunicación

### **1. Synchronous Communication (HTTP/REST)**

Comunicación síncrona entre servicios usando HTTP.

```typescript
// User Service calling Order Service
class UserService {
  async getUserOrders(userId: string): Promise<Order[]> {
    try {
      const response = await axios.get(`http://order-service:8002/api/users/${userId}/orders`);
      return response.data;
    } catch (error) {
      console.error('Error fetching user orders:', error);
      throw new Error('Failed to fetch user orders');
    }
  }
}

// Order Service endpoint
app.get('/api/users/:userId/orders', async (req, res) => {
  try {
    const { userId } = req.params;
    const orders = await Order.find({ userId });
    res.json(orders);
  } catch (error) {
    res.status(500).json({ error: 'Failed to fetch orders' });
  }
});
```

### **2. Asynchronous Communication (Message Queue)**

Comunicación asíncrona usando colas de mensajes.

```typescript
// Message Queue Implementation with Redis
import Redis from 'ioredis';
import { EventEmitter } from 'events';

class MessageQueue {
  private redis: Redis;
  private eventEmitter: EventEmitter;

  constructor() {
    this.redis = new Redis({
      host: process.env.REDIS_HOST || 'localhost',
      port: parseInt(process.env.REDIS_PORT || '6379')
    });
    this.eventEmitter = new EventEmitter();
  }

  async publish(channel: string, message: any): Promise<void> {
    await this.redis.publish(channel, JSON.stringify(message));
  }

  async subscribe(channel: string, callback: (message: any) => void): Promise<void> {
    const subscriber = new Redis({
      host: process.env.REDIS_HOST || 'localhost',
      port: parseInt(process.env.REDIS_PORT || '6379')
    });

    subscriber.subscribe(channel, (err) => {
      if (err) {
        console.error('Failed to subscribe:', err);
        return;
      }
    });

    subscriber.on('message', (chan, message) => {
      try {
        const parsedMessage = JSON.parse(message);
        callback(parsedMessage);
      } catch (error) {
        console.error('Failed to parse message:', error);
      }
    });
  }
}

// Usage Example
const messageQueue = new MessageQueue();

// Publisher (Order Service)
app.post('/api/orders', async (req, res) => {
  try {
    const order = await Order.create(req.body);
    
    // Publish order created event
    await messageQueue.publish('order.created', {
      orderId: order.id,
      userId: order.userId,
      total: order.total,
      timestamp: new Date()
    });

    res.status(201).json(order);
  } catch (error) {
    res.status(500).json({ error: 'Failed to create order' });
  }
});

// Subscriber (Notification Service)
messageQueue.subscribe('order.created', async (message) => {
  try {
    console.log('Order created event received:', message);
    
    // Send notification to user
    await sendOrderConfirmationEmail(message.userId, message.orderId);
    
    console.log('Order confirmation email sent');
  } catch (error) {
    console.error('Failed to process order created event:', error);
  }
});
```

---

## 🗄️ Estrategias de Base de Datos

### **1. Database per Service**

Cada servicio tiene su propia base de datos independiente.

```typescript
// User Service Database Configuration
import mongoose from 'mongoose';

const userDbConnection = mongoose.createConnection(
  process.env.USER_SERVICE_DB_URI || 'mongodb://localhost:27017/user-service',
  {
    useNewUrlParser: true,
    useUnifiedTopology: true
  }
);

const UserSchema = new mongoose.Schema({
  email: { type: String, required: true, unique: true },
  password: { type: String, required: true },
  profile: {
    firstName: String,
    lastName: String,
    dateOfBirth: Date
  }
}, { timestamps: true });

export const User = userDbConnection.model('User', UserSchema);

// Order Service Database Configuration
const orderDbConnection = mongoose.createConnection(
  process.env.ORDER_SERVICE_DB_URI || 'mongodb://localhost:27017/order-service',
  {
    useNewUrlParser: true,
    useUnifiedTopology: true
  }
);

const OrderSchema = new mongoose.Schema({
  userId: { type: String, required: true },
  items: [{
    productId: String,
    quantity: Number,
    price: Number
  }],
  total: { type: Number, required: true },
  status: { type: String, enum: ['pending', 'confirmed', 'shipped', 'delivered'], default: 'pending' }
}, { timestamps: true });

export const Order = orderDbConnection.model('Order', OrderSchema);
```

### **2. Shared Database (Anti-pattern)**

Evitar compartir bases de datos entre servicios.

```typescript
// ❌ Anti-pattern: Shared Database
// This creates tight coupling between services
const sharedDbConnection = mongoose.createConnection(
  'mongodb://localhost:27017/shared-database'
);

// User and Order models in the same database
const User = sharedDbConnection.model('User', UserSchema);
const Order = sharedDbConnection.model('Order', OrderSchema);
```

---

## 🧪 Testing de Microservicios

### **1. Unit Testing**

Cada servicio debe tener sus propios tests unitarios.

```typescript
// User Service Unit Tests
import { UserService } from '../src/services/user-service';
import { User } from '../src/models/user';

// Mock the User model
jest.mock('../src/models/user');

describe('UserService', () => {
  let userService: UserService;

  beforeEach(() => {
    userService = new UserService();
  });

  describe('createUser', () => {
    it('should create a new user successfully', async () => {
      const userData = {
        email: 'test@example.com',
        password: 'password123',
        profile: {
          firstName: 'John',
          lastName: 'Doe'
        }
      };

      const mockUser = { ...userData, id: 'user123' };
      (User.create as jest.Mock).mockResolvedValue(mockUser);

      const result = await userService.createUser(userData);

      expect(result).toEqual(mockUser);
      expect(User.create).toHaveBeenCalledWith(userData);
    });

    it('should throw error if email already exists', async () => {
      const userData = {
        email: 'existing@example.com',
        password: 'password123'
      };

      (User.create as jest.Mock).mockRejectedValue(new Error('Email already exists'));

      await expect(userService.createUser(userData)).rejects.toThrow('Email already exists');
    });
  });
});
```

### **2. Integration Testing**

Testing de la comunicación entre servicios.

```typescript
// Integration Test: User Service with Order Service
import request from 'supertest';
import { app } from '../src/app';
import { OrderService } from '../src/services/order-service';

// Mock external service calls
jest.mock('../src/services/order-service');

describe('User Service Integration Tests', () => {
  beforeEach(() => {
    jest.clearAllMocks();
  });

  describe('GET /api/users/:userId/orders', () => {
    it('should fetch user orders successfully', async () => {
      const mockOrders = [
        { id: 'order1', userId: 'user123', total: 100 },
        { id: 'order2', userId: 'user123', total: 200 }
      ];

      (OrderService.prototype.getUserOrders as jest.Mock).mockResolvedValue(mockOrders);

      const response = await request(app)
        .get('/api/users/user123/orders')
        .expect(200);

      expect(response.body).toEqual(mockOrders);
      expect(OrderService.prototype.getUserOrders).toHaveBeenCalledWith('user123');
    });

    it('should handle service failure gracefully', async () => {
      (OrderService.prototype.getUserOrders as jest.Mock).mockRejectedValue(
        new Error('Order service unavailable')
      );

      const response = await request(app)
        .get('/api/users/user123/orders')
        .expect(500);

      expect(response.body.error).toBe('Failed to fetch user orders');
    });
  });
});
```

---

## 🚀 Deployment y Escalabilidad

### **1. Docker Compose para Desarrollo**

```yaml
version: '3.8'

services:
  user-service:
    build: ./user-service
    ports:
      - "8001:8001"
    environment:
      - NODE_ENV=development
      - MONGODB_URI=mongodb://mongodb:27017/user-service
      - REDIS_URI=redis://redis:6379
    depends_on:
      - mongodb
      - redis

  order-service:
    build: ./order-service
    ports:
      - "8002:8002"
    environment:
      - NODE_ENV=development
      - MONGODB_URI=mongodb://mongodb:27017/order-service
      - REDIS_URI=redis://redis:6379
    depends_on:
      - mongodb
      - redis

  product-service:
    build: ./product-service
    ports:
      - "8003:8003"
    environment:
      - NODE_ENV=development
      - MONGODB_URI=mongodb://mongodb:27017/product-service
      - REDIS_URI=redis://redis:6379
    depends_on:
      - mongodb
      - redis

  api-gateway:
    build: ./api-gateway
    ports:
      - "8000:8000"
    depends_on:
      - user-service
      - order-service
      - product-service

  mongodb:
    image: mongo:6.0
    ports:
      - "27017:27017"
    volumes:
      - mongodb_data:/data/db

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

volumes:
  mongodb_data:
  redis_data:
```

### **2. Kubernetes Deployment**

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
    spec:
      containers:
      - name: user-service
        image: user-service:latest
        ports:
        - containerPort: 8001
        env:
        - name: MONGODB_URI
          value: "mongodb://mongodb-service:27017/user-service"
        - name: REDIS_URI
          value: "redis://redis-service:6379"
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
            port: 8001
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 8001
          initialDelaySeconds: 5
          periodSeconds: 5

---
apiVersion: v1
kind: Service
metadata:
  name: user-service
  namespace: microservices
spec:
  selector:
    app: user-service
  ports:
  - protocol: TCP
    port: 80
    targetPort: 8001
  type: ClusterIP
```

---

## 🔗 Próximos Pasos

### **Después de dominar Arquitectura de Microservicios:**
- [Service Mesh con Istio](02-service-mesh-istio.md)
- [Event-Driven Architecture](03-event-driven-architecture.md)

### **Recursos Adicionales:**
- [Microservices.io](https://microservices.io/)
- [Martin Fowler's Blog](https://martinfowler.com/articles/microservices.html)
- [12 Factor App](https://12factor.net/)

---

*Contenido del Módulo 9: Arquitectura de Microservicios Avanzada*  
*Archivo: 01-microservices-architecture.md*
