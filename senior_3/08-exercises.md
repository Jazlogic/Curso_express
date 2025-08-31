# 🏋️ Ejercicios Prácticos - Microservicios Avanzados

## 🎯 Objetivo

Aplicar todos los conceptos aprendidos en el módulo a través de ejercicios prácticos reales que simulan escenarios empresariales complejos.

---

## 📋 Ejercicio 1: Sistema de Reservas de Hotel

### **Descripción**
Implementar un sistema de reservas de hotel usando microservicios con Saga Pattern para gestionar la reserva, pago y confirmación.

### **Requisitos**
- **Servicios**: Reservas, Habitaciones, Pagos, Notificaciones
- **Patrón**: Saga Orchestration
- **Compensación**: Cancelar reserva, liberar habitación, reembolsar pago

### **Implementación**

```typescript
// Hotel Reservation Saga
class HotelReservationSaga {
  private coordinator: SagaCoordinator;

  constructor(reservationId: string) {
    this.coordinator = new SagaCoordinator(`hotel-${reservationId}`);
    this.setupSteps();
  }

  private setupSteps(): void {
    // Step 1: Check room availability
    this.coordinator.addStep({
      name: 'Check Room Availability',
      execute: async () => {
        await this.roomService.checkAvailability(this.dates, this.roomType);
      },
      compensate: async () => {
        // No compensation needed for checking
      }
    });

    // Step 2: Reserve room
    this.coordinator.addStep({
      name: 'Reserve Room',
      execute: async () => {
        await this.roomService.reserveRoom(this.reservationId, this.roomId, this.dates);
      },
      compensate: async () => {
        await this.roomService.releaseRoom(this.reservationId, this.roomId);
      }
    });

    // Step 3: Process payment
    this.coordinator.addStep({
      name: 'Process Payment',
      execute: async () => {
        await this.paymentService.processPayment(this.reservationId, this.amount);
      },
      compensate: async () => {
        await this.paymentService.refundPayment(this.reservationId, this.amount);
      }
    });

    // Step 4: Send confirmation
    this.coordinator.addStep({
      name: 'Send Confirmation',
      execute: async () => {
        await this.notificationService.sendReservationConfirmation(this.userId, this.reservationId);
      }
    });
  }

  async execute(): Promise<void> {
    return this.coordinator.execute();
  }
}
```

---

## 📋 Ejercicio 2: Sistema de Pedidos de Restaurante

### **Descripción**
Crear un sistema de pedidos de restaurante con microservicios usando Event-Driven Architecture y CQRS.

### **Requisitos**
- **Servicios**: Pedidos, Cocina, Entrega, Facturación
- **Patrón**: Event Sourcing + CQRS
- **Eventos**: PedidoCreado, PedidoEnCocina, PedidoListo, PedidoEntregado

### **Implementación**

```typescript
// Restaurant Order Event Handlers
class OrderCreatedHandler implements EventHandler {
  async handle(event: OrderCreatedEvent, state: Map<string, any>): Promise<void> {
    const { orderId, items, tableNumber } = event.data;
    
    // Store order in event store
    await this.eventStore.append('Order', orderId, event);
    
    // Update read model
    await this.orderReadModel.create({
      orderId,
      items,
      tableNumber,
      status: 'created',
      createdAt: new Date()
    });
    
    // Publish event to kitchen
    await this.eventBus.publish('OrderSentToKitchen', {
      orderId,
      items,
      priority: this.calculatePriority(items),
      correlationId: event.correlationId
    });
  }

  private calculatePriority(items: OrderItem[]): 'HIGH' | 'MEDIUM' | 'LOW' {
    const hasUrgentItems = items.some(item => item.urgent);
    return hasUrgentItems ? 'HIGH' : 'MEDIUM';
  }
}

class OrderReadyHandler implements EventHandler {
  async handle(event: OrderReadyEvent, state: Map<string, any>): Promise<void> {
    const { orderId, readyTime } = event.data;
    
    // Update read model
    await this.orderReadModel.updateStatus(orderId, 'ready', readyTime);
    
    // Publish delivery event
    await this.eventBus.publish('OrderReadyForDelivery', {
      orderId,
      readyTime,
      correlationId: event.correlationId
    });
  }
}
```

---

## 📋 Ejercicio 3: Sistema de Gestión de Inventario

### **Descripción**
Implementar un sistema de gestión de inventario distribuido con múltiples almacenes usando Service Mesh.

### **Requisitos**
- **Servicios**: Inventario, Almacenes, Proveedores, Alertas
- **Patrón**: Service Mesh con Istio
- **Funcionalidades**: Load balancing, circuit breaker, retry policies

### **Implementación**

```yaml
# Istio Virtual Service
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: inventory-vs
spec:
  hosts:
  - inventory-service
  http:
  - route:
    - destination:
        host: inventory-service
        subset: v1
      weight: 80
    - destination:
        host: inventory-service
        subset: v2
      weight: 20
    retries:
      attempts: 3
      perTryTimeout: 2s
    timeout: 10s
---
# Circuit Breaker
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: inventory-circuit-breaker
spec:
  host: inventory-service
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

```typescript
// Inventory Service with Circuit Breaker
class InventoryService {
  private circuitBreaker: CircuitBreaker;

  constructor() {
    this.circuitBreaker = new CircuitBreaker({
      failureThreshold: 5,
      resetTimeout: 30000,
      monitorInterval: 10000
    });
  }

  async checkInventory(productId: string, warehouseId: string): Promise<InventoryItem> {
    return this.circuitBreaker.execute(async () => {
      const response = await this.warehouseService.getInventory(productId, warehouseId);
      
      if (!response) {
        throw new Error('Inventory not found');
      }
      
      return response;
    });
  }

  async updateInventory(productId: string, warehouseId: string, quantity: number): Promise<void> {
    return this.circuitBreaker.execute(async () => {
      await this.warehouseService.updateInventory(productId, warehouseId, quantity);
      
      // Publish inventory updated event
      await this.eventBus.publish('InventoryUpdated', {
        productId,
        warehouseId,
        quantity,
        timestamp: new Date()
      });
    });
  }
}
```

---

## 📋 Ejercicio 4: Sistema de Notificaciones Multicanal

### **Descripción**
Crear un sistema de notificaciones que soporte múltiples canales (email, SMS, push) usando API Gateway.

### **Requisitos**
- **Servicios**: Notificaciones, Usuarios, Plantillas, Canales
- **Patrón**: API Gateway con Kong
- **Funcionalidades**: Rate limiting, transformación, enrutamiento inteligente

### **Implementación**

```yaml
# Kong Gateway Configuration
_format_version: "2.1"
_transform: true

services:
  - name: notification-service
    url: http://notification-service:3000
    routes:
      - name: send-notification
        paths:
          - /notifications
        methods:
          - POST
        plugins:
          - name: rate-limiting
            config:
              minute: 100
              hour: 1000
              policy: local
          - name: jwt
            config:
              secret: your-secret-key
              key_claim_name: sub
              claims_to_verify:
                - exp
          - name: cors
            config:
              origins:
                - "*"
              methods:
                - GET
                - POST
                - PUT
                - DELETE
              headers:
                - Content-Type
                - Authorization
              exposed_headers:
                - X-Request-ID
```

```typescript
// Notification Service
class NotificationService {
  async sendNotification(request: NotificationRequest): Promise<NotificationResponse> {
    const { userId, type, channel, data } = request;
    
    // Get user preferences
    const userPreferences = await this.userService.getNotificationPreferences(userId);
    
    // Check if user wants this type of notification
    if (!userPreferences.enabledTypes.includes(type)) {
      throw new Error('Notification type not enabled for user');
    }
    
    // Get template
    const template = await this.templateService.getTemplate(type, channel);
    
    // Personalize content
    const personalizedContent = await this.personalizeContent(template, data, userId);
    
    // Send through appropriate channel
    const result = await this.channelService.send(channel, personalizedContent);
    
    // Store notification record
    await this.notificationRepository.create({
      userId,
      type,
      channel,
      content: personalizedContent,
      status: result.success ? 'sent' : 'failed',
      sentAt: new Date()
    });
    
    return {
      notificationId: result.id,
      status: result.success ? 'success' : 'failed',
      message: result.message
    };
  }

  private async personalizeContent(template: Template, data: any, userId: string): Promise<string> {
    const user = await this.userService.getUser(userId);
    
    return template.content
      .replace('{{userName}}', user.name)
      .replace('{{userEmail}}', user.email)
      .replace('{{data}}', JSON.stringify(data));
  }
}
```

---

## 📋 Ejercicio 5: Sistema de Monitoreo Distribuido

### **Descripción**
Implementar un sistema de monitoreo distribuido con métricas personalizadas y alertas inteligentes.

### **Requisitos**
- **Servicios**: Métricas, Alertas, Dashboard, Escalación
- **Patrón**: Custom Metrics Collector
- **Funcionalidades**: Métricas personalizadas, alertas dinámicas, escalación automática

### **Implementación**

```typescript
// Custom Metrics Collector
class CustomMetricsCollector {
  private metrics: Map<string, Metric> = new Map();
  private alertRules: AlertRule[] = [];
  private alertManager: AlertManager;

  constructor() {
    this.alertManager = new AlertManager();
    this.setupDefaultMetrics();
  }

  private setupDefaultMetrics(): void {
    // Business metrics
    this.registerMetric('orders_per_minute', 'counter', 'Number of orders per minute');
    this.registerMetric('average_order_value', 'gauge', 'Average order value in USD');
    this.registerMetric('payment_success_rate', 'gauge', 'Payment success rate percentage');
    
    // Performance metrics
    this.registerMetric('api_response_time', 'histogram', 'API response time in milliseconds');
    this.registerMetric('database_connections', 'gauge', 'Active database connections');
    this.registerMetric('memory_usage', 'gauge', 'Memory usage in MB');
  }

  registerMetric(name: string, type: MetricType, description: string): void {
    this.metrics.set(name, {
      name,
      type,
      description,
      value: 0,
      labels: new Map(),
      timestamp: Date.now()
    });
  }

  incrementMetric(name: string, value: number = 1, labels?: Map<string, string>): void {
    const metric = this.metrics.get(name);
    if (metric && metric.type === 'counter') {
      metric.value += value;
      metric.timestamp = Date.now();
      if (labels) {
        metric.labels = labels;
      }
      
      // Check alert rules
      this.checkAlertRules(name, metric.value);
    }
  }

  setMetricValue(name: string, value: number, labels?: Map<string, string>): void {
    const metric = this.metrics.get(name);
    if (metric && (metric.type === 'gauge' || metric.type === 'histogram')) {
      metric.value = value;
      metric.timestamp = Date.now();
      if (labels) {
        metric.labels = labels;
      }
      
      // Check alert rules
      this.checkAlertRules(name, metric.value);
    }
  }

  private checkAlertRules(metricName: string, value: number): void {
    const relevantRules = this.alertRules.filter(rule => rule.metricName === metricName);
    
    for (const rule of relevantRules) {
      if (this.evaluateCondition(value, rule.condition)) {
        this.alertManager.triggerAlert(rule, value);
      }
    }
  }

  private evaluateCondition(value: number, condition: AlertCondition): boolean {
    switch (condition.operator) {
      case '>':
        return value > condition.threshold;
      case '<':
        return value < condition.threshold;
      case '>=':
        return value >= condition.threshold;
      case '<=':
        return value <= condition.threshold;
      case '==':
        return value === condition.threshold;
      default:
        return false;
    }
  }

  getMetrics(): Metric[] {
    return Array.from(this.metrics.values());
  }

  getMetric(name: string): Metric | undefined {
    return this.metrics.get(name);
  }
}

interface Metric {
  name: string;
  type: MetricType;
  description: string;
  value: number;
  labels: Map<string, string>;
  timestamp: number;
}

type MetricType = 'counter' | 'gauge' | 'histogram';

interface AlertRule {
  id: string;
  name: string;
  metricName: string;
  condition: AlertCondition;
  severity: 'low' | 'medium' | 'high' | 'critical';
  message: string;
  enabled: boolean;
}

interface AlertCondition {
  operator: '>' | '<' | '>=' | '<=' | '==';
  threshold: number;
}
```

---

## 📋 Ejercicio 6: Sistema de Autenticación Distribuida

### **Descripción**
Implementar un sistema de autenticación distribuida con JWT, refresh tokens y blacklisting distribuido.

### **Requisitos**
- **Servicios**: Auth, Users, Sessions, Blacklist
- **Patrón**: Distributed Session Management
- **Funcionalidades**: JWT, refresh tokens, blacklisting, rate limiting

### **Implementación**

```typescript
// Distributed Authentication Service
class DistributedAuthService {
  private jwtSecret: string;
  private refreshSecret: string;
  private redisClient: Redis;
  private userService: UserService;
  private rateLimiter: RateLimiter;

  constructor() {
    this.jwtSecret = process.env.JWT_SECRET!;
    this.refreshSecret = process.env.REFRESH_SECRET!;
    this.redisClient = new Redis(process.env.REDIS_URL!);
    this.userService = new UserService();
    this.rateLimiter = new RateLimiter(this.redisClient);
  }

  async login(credentials: LoginCredentials): Promise<AuthResponse> {
    // Rate limiting
    const clientId = credentials.clientId || 'unknown';
    if (!await this.rateLimiter.allowRequest(clientId, 'login', 5, 300)) {
      throw new Error('Too many login attempts');
    }

    // Verify credentials
    const user = await this.userService.verifyCredentials(credentials.email, credentials.password);
    if (!user) {
      throw new Error('Invalid credentials');
    }

    // Generate tokens
    const accessToken = this.generateAccessToken(user);
    const refreshToken = this.generateRefreshToken(user);

    // Store refresh token in Redis
    await this.redisClient.setex(
      `refresh_token:${refreshToken}`,
      7 * 24 * 60 * 60, // 7 days
      JSON.stringify({ userId: user.id, tokenId: uuid() })
    );

    // Store user session
    await this.redisClient.setex(
      `user_session:${user.id}`,
      30 * 60, // 30 minutes
      JSON.stringify({ 
        accessToken, 
        refreshToken, 
        lastActivity: new Date().toISOString() 
      })
    );

    return {
      accessToken,
      refreshToken,
      user: {
        id: user.id,
        email: user.email,
        name: user.name,
        roles: user.roles
      }
    };
  }

  async refreshToken(refreshToken: string): Promise<AuthResponse> {
    try {
      // Verify refresh token
      const decoded = jwt.verify(refreshToken, this.refreshSecret) as any;
      
      // Check if token exists in Redis
      const storedToken = await this.redisClient.get(`refresh_token:${refreshToken}`);
      if (!storedToken) {
        throw new Error('Refresh token not found');
      }

      // Get user
      const user = await this.userService.getUser(decoded.userId);
      if (!user) {
        throw new Error('User not found');
      }

      // Generate new tokens
      const newAccessToken = this.generateAccessToken(user);
      const newRefreshToken = this.generateRefreshToken(user);

      // Update stored tokens
      await this.redisClient.setex(
        `refresh_token:${newRefreshToken}`,
        7 * 24 * 60 * 60,
        JSON.stringify({ userId: user.id, tokenId: uuid() })
      );

      // Remove old refresh token
      await this.redisClient.del(`refresh_token:${refreshToken}`);

      // Update user session
      await this.redisClient.setex(
        `user_session:${user.id}`,
        30 * 60,
        JSON.stringify({ 
          accessToken: newAccessToken, 
          refreshToken: newRefreshToken, 
          lastActivity: new Date().toISOString() 
        })
      );

      return {
        accessToken: newAccessToken,
        refreshToken: newRefreshToken,
        user: {
          id: user.id,
          email: user.email,
          name: user.name,
          roles: user.roles
        }
      };
    } catch (error) {
      throw new Error('Invalid refresh token');
    }
  }

  async logout(accessToken: string, refreshToken: string): Promise<void> {
    try {
      // Decode access token to get user ID
      const decoded = jwt.verify(accessToken, this.jwtSecret) as any;
      
      // Add access token to blacklist
      const tokenExp = decoded.exp - Math.floor(Date.now() / 1000);
      if (tokenExp > 0) {
        await this.redisClient.setex(
          `blacklist:${accessToken}`,
          tokenExp,
          'blacklisted'
        );
      }

      // Remove refresh token
      await this.redisClient.del(`refresh_token:${refreshToken}`);

      // Remove user session
      await this.redisClient.del(`user_session:${decoded.userId}`);

      console.log(`User ${decoded.userId} logged out successfully`);
    } catch (error) {
      console.error('Error during logout:', error);
    }
  }

  async validateToken(token: string): Promise<boolean> {
    try {
      // Check blacklist
      const isBlacklisted = await this.redisClient.exists(`blacklist:${token}`);
      if (isBlacklisted) {
        return false;
      }

      // Verify token
      jwt.verify(token, this.jwtSecret);
      return true;
    } catch (error) {
      return false;
    }
  }

  private generateAccessToken(user: User): string {
    return jwt.sign(
      { 
        userId: user.id, 
        email: user.email, 
        roles: user.roles 
      },
      this.jwtSecret,
      { expiresIn: '30m' }
    );
  }

  private generateRefreshToken(user: User): string {
    return jwt.sign(
      { 
        userId: user.id, 
        tokenId: uuid() 
      },
      this.refreshSecret,
      { expiresIn: '7d' }
    );
  }
}

interface LoginCredentials {
  email: string;
  password: string;
  clientId?: string;
}

interface AuthResponse {
  accessToken: string;
  refreshToken: string;
  user: {
    id: string;
    email: string;
    name: string;
    roles: string[];
  };
}
```

---

## 🔗 Próximos Pasos

### **Después de completar los ejercicios:**
- [Project Integrator](09-project-integrator.md)
- [Learning Metrics](10-learning-metrics.md)

---

*Contenido del Módulo 9: Arquitectura de Microservicios Avanzada*  
*Archivo: 08-exercises.md*
