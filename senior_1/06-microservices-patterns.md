# 🏗️ Patrones de Microservicios

## 🎯 Objetivo

Implementar patrones de microservicios en aplicaciones Express.js para crear sistemas distribuidos escalables, resilientes y mantenibles.

---

## 🚀 ¿Qué son los Microservicios?

### **Definición**
Los microservicios son un estilo arquitectónico donde una aplicación se estructura como una colección de servicios pequeños, autónomos y débilmente acoplados, cada uno implementando una funcionalidad de negocio específica.

### **Beneficios**
✅ **Escalabilidad independiente** - Cada servicio puede escalar por separado  
✅ **Desarrollo paralelo** - Equipos pueden trabajar en servicios diferentes  
✅ **Tecnologías flexibles** - Cada servicio puede usar tecnologías diferentes  
✅ **Resiliencia** - Fallos en un servicio no afectan a otros  
✅ **Despliegue independiente** - Cada servicio se puede desplegar por separado  

---

## 🏗️ Patrones Fundamentales de Microservicios

### **1. Service Discovery (Descubrimiento de Servicios)**

```typescript
// src/infrastructure/service-discovery/ServiceDiscovery.ts
export interface ServiceDiscovery {
  register(service: ServiceInfo): Promise<void>;
  deregister(serviceId: string): Promise<void>;
  discover(serviceName: string): Promise<ServiceInfo[]>;
  getService(serviceName: string): Promise<ServiceInfo | null>;
  getAllServices(): Promise<ServiceInfo[]>;
  healthCheck(): Promise<boolean>;
}

export interface ServiceInfo {
  id: string;
  name: string;
  version: string;
  host: string;
  port: number;
  health: ServiceHealth;
  metadata: Record<string, any>;
  lastHeartbeat: Date;
}

export enum ServiceHealth {
  HEALTHY = 'healthy',
  UNHEALTHY = 'unhealthy',
  UNKNOWN = 'unknown'
}

// src/infrastructure/service-discovery/ConsulServiceDiscovery.ts
export class ConsulServiceDiscovery implements ServiceDiscovery {
  constructor(
    private readonly consulClient: Consul,
    private readonly logger: Logger,
    private readonly config: ConsulConfig
  ) {}

  async register(service: ServiceInfo): Promise<void> {
    try {
      const consulService = {
        id: service.id,
        name: service.name,
        address: service.host,
        port: service.port,
        tags: [
          `version:${service.version}`,
          `environment:${this.config.environment}`,
          `health:${service.health}`
        ],
        meta: service.metadata,
        check: {
          http: `http://${service.host}:${service.port}/health`,
          interval: '10s',
          timeout: '5s',
          deregistercriticalserviceafter: '1m'
        }
      };

      await this.consulClient.agent.service.register(consulService);
      
      this.logger.info('Service registered successfully', {
        serviceId: service.id,
        serviceName: service.name
      });
    } catch (error) {
      this.logger.error('Failed to register service', {
        serviceId: service.id,
        error: error.message
      });
      throw new ServiceDiscoveryError('Failed to register service');
    }
  }

  async deregister(serviceId: string): Promise<void> {
    try {
      await this.consulClient.agent.service.deregister(serviceId);
      
      this.logger.info('Service deregistered successfully', {
        serviceId
      });
    } catch (error) {
      this.logger.error('Failed to deregister service', {
        serviceId,
        error: error.message
      });
      throw new ServiceDiscoveryError('Failed to deregister service');
    }
  }

  async discover(serviceName: string): Promise<ServiceInfo[]> {
    try {
      const services = await this.consulClient.catalog.service.nodes(serviceName);
      
      return services.map(service => ({
        id: service.ServiceID,
        name: service.ServiceName,
        version: this.extractVersion(service.ServiceTags),
        host: service.ServiceAddress,
        port: service.ServicePort,
        health: this.determineHealth(service),
        metadata: service.ServiceMeta || {},
        lastHeartbeat: new Date()
      }));
    } catch (error) {
      this.logger.error('Failed to discover services', {
        serviceName,
        error: error.message
      });
      throw new ServiceDiscoveryError('Failed to discover services');
    }
  }

  async getService(serviceName: string): Promise<ServiceInfo | null> {
    const services = await this.discover(serviceName);
    
    if (services.length === 0) {
      return null;
    }

    // Seleccionar el servicio más saludable
    const healthyServices = services.filter(s => s.health === ServiceHealth.HEALTHY);
    
    if (healthyServices.length === 0) {
      return null;
    }

    // Round-robin simple para balanceo de carga
    const index = Math.floor(Math.random() * healthyServices.length);
    return healthyServices[index];
  }

  async getAllServices(): Promise<ServiceInfo[]> {
    try {
      const services = await this.consulClient.catalog.services();
      const allServices: ServiceInfo[] = [];

      for (const [serviceName] of Object.entries(services)) {
        const serviceInstances = await this.discover(serviceName);
        allServices.push(...serviceInstances);
      }

      return allServices;
    } catch (error) {
      this.logger.error('Failed to get all services', { error: error.message });
      throw new ServiceDiscoveryError('Failed to get all services');
    }
  }

  async healthCheck(): Promise<boolean> {
    try {
      const leader = await this.consulClient.status.leader();
      return !!leader;
    } catch (error) {
      this.logger.error('Service discovery health check failed', { error: error.message });
      return false;
    }
  }

  private extractVersion(tags: string[]): string {
    const versionTag = tags.find(tag => tag.startsWith('version:'));
    return versionTag ? versionTag.split(':')[1] : 'unknown';
  }

  private determineHealth(service: any): ServiceHealth {
    // Implementar lógica de determinación de salud basada en checks de Consul
    return ServiceHealth.HEALTHY;
  }
}
```

### **2. API Gateway (Puerta de Enlace de API)**

```typescript
// src/infrastructure/api-gateway/APIGateway.ts
export class APIGateway {
  private app: Application;
  private serviceDiscovery: ServiceDiscovery;
  private rateLimiter: RateLimiter;
  private circuitBreaker: CircuitBreaker;
  private logger: Logger;

  constructor(
    serviceDiscovery: ServiceDiscovery,
    rateLimiter: RateLimiter,
    circuitBreaker: CircuitBreaker,
    logger: Logger
  ) {
    this.serviceDiscovery = serviceDiscovery;
    this.rateLimiter = rateLimiter;
    this.circuitBreaker = circuitBreaker;
    this.logger = logger;
    this.app = express();
    this.setupMiddleware();
    this.setupRoutes();
  }

  private setupMiddleware(): void {
    this.app.use(helmet());
    this.app.use(cors());
    this.app.use(express.json({ limit: '10mb' }));
    this.app.use(express.urlencoded({ extended: true }));
    this.app.use(morgan('combined'));
    
    // Rate limiting global
    this.app.use(this.rateLimiter.middleware());
    
    // Request logging
    this.app.use(this.requestLogger.bind(this));
    
    // Correlation ID
    this.app.use(this.correlationIdMiddleware.bind(this));
  }

  private setupRoutes(): void {
    // Health check
    this.app.get('/health', this.healthCheck.bind(this));
    
    // API routes
    this.app.use('/api/v1/users', this.createUserServiceProxy());
    this.app.use('/api/v1/orders', this.createOrderServiceProxy());
    this.app.use('/api/v1/products', this.createProductServiceProxy());
    this.app.use('/api/v1/payments', this.createPaymentServiceProxy());
    
    // Fallback
    this.app.use('*', this.notFound.bind(this));
  }

  private createUserServiceProxy(): Router {
    const router = Router();
    
    router.all('*', this.createServiceProxy('user-service').bind(this));
    
    return router;
  }

  private createOrderServiceProxy(): Router {
    const router = Router();
    
    router.all('*', this.createServiceProxy('order-service').bind(this));
    
    return router;
  }

  private createProductServiceProxy(): Router {
    const router = Router();
    
    router.all('*', this.createServiceProxy('product-service').bind(this));
    
    return router;
  }

  private createPaymentServiceProxy(): Router {
    const router = Router();
    
    router.all('*', this.createServiceProxy('payment-service').bind(this));
    
    return router;
  }

  private createServiceProxy(serviceName: string) {
    return async (req: Request, res: Response, next: NextFunction) => {
      try {
        // 1. Descubrir servicio
        const service = await this.serviceDiscovery.getService(serviceName);
        if (!service) {
          return res.status(503).json({
            error: 'Service Unavailable',
            message: `Service ${serviceName} is not available`
          });
        }

        // 2. Verificar circuit breaker
        if (this.circuitBreaker.isOpen(serviceName)) {
          return res.status(503).json({
            error: 'Service Unavailable',
            message: 'Service is temporarily unavailable'
          });
        }

        // 3. Preparar request
        const targetUrl = `http://${service.host}:${service.port}${req.path}`;
        const proxyReq = {
          method: req.method,
          url: targetUrl,
          headers: {
            ...req.headers,
            'x-correlation-id': req.headers['x-correlation-id'] || this.generateCorrelationId(),
            'x-forwarded-for': req.ip,
            'x-forwarded-proto': req.protocol
          },
          body: req.body,
          query: req.query
        };

        // 4. Ejecutar request con circuit breaker
        const response = await this.circuitBreaker.execute(serviceName, async () => {
          return this.forwardRequest(proxyReq);
        });

        // 5. Enviar respuesta
        res.status(response.status).json(response.data);
        
        this.logger.info('Request proxied successfully', {
          serviceName,
          method: req.method,
          path: req.path,
          status: response.status
        });

      } catch (error) {
        this.logger.error('Failed to proxy request', {
          serviceName,
          method: req.method,
          path: req.path,
          error: error.message
        });

        // Marcar fallo en circuit breaker
        this.circuitBreaker.recordFailure(serviceName);

        if (error instanceof CircuitBreakerOpenError) {
          return res.status(503).json({
            error: 'Service Unavailable',
            message: 'Service is temporarily unavailable due to high error rate'
          });
        }

        res.status(500).json({
          error: 'Internal Server Error',
          message: 'Failed to process request'
        });
      }
    };
  }

  private async forwardRequest(proxyReq: any): Promise<any> {
    const { method, url, headers, body, query } = proxyReq;
    
    const options = {
      method,
      headers,
      body: body ? JSON.stringify(body) : undefined
    };

    if (query && Object.keys(query).length > 0) {
      const queryString = new URLSearchParams(query).toString();
      url += `?${queryString}`;
    }

    const response = await fetch(url, options);
    const data = await response.json();

    return {
      status: response.status,
      data
    };
  }

  private async healthCheck(req: Request, res: Response): Promise<void> {
    const serviceDiscoveryHealth = await this.serviceDiscovery.healthCheck();
    const rateLimiterHealth = this.rateLimiter.isHealthy();
    const circuitBreakerHealth = this.circuitBreaker.isHealthy();

    const overallHealth = serviceDiscoveryHealth && rateLimiterHealth && circuitBreakerHealth;

    res.status(overallHealth ? 200 : 503).json({
      status: overallHealth ? 'healthy' : 'unhealthy',
      timestamp: new Date().toISOString(),
      services: {
        serviceDiscovery: serviceDiscoveryHealth ? 'healthy' : 'unhealthy',
        rateLimiter: rateLimiterHealth ? 'healthy' : 'unhealthy',
        circuitBreaker: circuitBreakerHealth ? 'healthy' : 'unhealthy'
      }
    });
  }

  private requestLogger(req: Request, res: Response, next: NextFunction): void {
    const startTime = Date.now();
    
    res.on('finish', () => {
      const duration = Date.now() - startTime;
      this.logger.info('API Gateway Request', {
        method: req.method,
        path: req.path,
        status: res.statusCode,
        duration: `${duration}ms`,
        userAgent: req.get('User-Agent'),
        ip: req.ip
      });
    });

    next();
  }

  private correlationIdMiddleware(req: Request, res: Response, next: NextFunction): void {
    const correlationId = req.headers['x-correlation-id'] || this.generateCorrelationId();
    req.headers['x-correlation-id'] = correlationId;
    res.setHeader('x-correlation-id', correlationId);
    next();
  }

  private generateCorrelationId(): string {
    return `corr_${Date.now()}_${Math.random().toString(36).substr(2, 9)}`;
  }

  private notFound(req: Request, res: Response): void {
    res.status(404).json({
      error: 'Not Found',
      message: 'The requested resource was not found',
      path: req.path
    });
  }

  public getApp(): Application {
    return this.app;
  }

  public start(port: number): void {
    this.app.listen(port, () => {
      this.logger.info(`🚀 API Gateway running on port ${port}`);
    });
  }
}
```

### **3. Circuit Breaker (Cortacircuitos)**

```typescript
// src/infrastructure/resilience/CircuitBreaker.ts
export interface CircuitBreaker {
  execute<T>(serviceName: string, operation: () => Promise<T>): Promise<T>;
  isOpen(serviceName: string): boolean;
  isHealthy(): boolean;
  recordSuccess(serviceName: string): void;
  recordFailure(serviceName: string): void;
  getStatus(serviceName: string): CircuitBreakerStatus;
}

export enum CircuitBreakerState {
  CLOSED = 'closed',
  OPEN = 'open',
  HALF_OPEN = 'half_open'
}

export interface CircuitBreakerStatus {
  state: CircuitBreakerState;
  failureCount: number;
  successCount: number;
  lastFailureTime: Date | null;
  lastSuccessTime: Date | null;
  nextAttemptTime: Date | null;
}

// src/infrastructure/resilience/ResilientCircuitBreaker.ts
export class ResilientCircuitBreaker implements CircuitBreaker {
  private breakers = new Map<string, CircuitBreakerInstance>();
  private config: CircuitBreakerConfig;

  constructor(config: CircuitBreakerConfig) {
    this.config = config;
  }

  async execute<T>(serviceName: string, operation: () => Promise<T>): Promise<T> {
    const breaker = this.getOrCreateBreaker(serviceName);
    
    if (breaker.isOpen()) {
      throw new CircuitBreakerOpenError(`Circuit breaker for ${serviceName} is open`);
    }

    try {
      const result = await operation();
      breaker.recordSuccess();
      return result;
    } catch (error) {
      breaker.recordFailure();
      throw error;
    }
  }

  isOpen(serviceName: string): boolean {
    const breaker = this.breakers.get(serviceName);
    return breaker ? breaker.isOpen() : false;
  }

  isHealthy(): boolean {
    // Verificar que al menos el 80% de los circuit breakers estén cerrados
    const totalBreakers = this.breakers.size;
    if (totalBreakers === 0) return true;

    const closedBreakers = Array.from(this.breakers.values())
      .filter(breaker => breaker.getState() === CircuitBreakerState.CLOSED).length;

    return (closedBreakers / totalBreakers) >= 0.8;
  }

  recordSuccess(serviceName: string): void {
    const breaker = this.breakers.get(serviceName);
    if (breaker) {
      breaker.recordSuccess();
    }
  }

  recordFailure(serviceName: string): void {
    const breaker = this.breakers.get(serviceName);
    if (breaker) {
      breaker.recordFailure();
    }
  }

  getStatus(serviceName: string): CircuitBreakerStatus {
    const breaker = this.breakers.get(serviceName);
    return breaker ? breaker.getStatus() : {
      state: CircuitBreakerState.CLOSED,
      failureCount: 0,
      successCount: 0,
      lastFailureTime: null,
      lastSuccessTime: null,
      nextAttemptTime: null
    };
  }

  private getOrCreateBreaker(serviceName: string): CircuitBreakerInstance {
    if (!this.breakers.has(serviceName)) {
      this.breakers.set(serviceName, new CircuitBreakerInstance(this.config));
    }
    return this.breakers.get(serviceName)!;
  }
}

// src/infrastructure/resilience/CircuitBreakerInstance.ts
export class CircuitBreakerInstance {
  private state: CircuitBreakerState = CircuitBreakerState.CLOSED;
  private failureCount: number = 0;
  private successCount: number = 0;
  private lastFailureTime: Date | null = null;
  private lastSuccessTime: Date | null = null;
  private nextAttemptTime: Date | null = null;

  constructor(private config: CircuitBreakerConfig) {}

  isOpen(): boolean {
    if (this.state === CircuitBreakerState.OPEN) {
      if (this.nextAttemptTime && Date.now() >= this.nextAttemptTime.getTime()) {
        this.transitionToHalfOpen();
        return false;
      }
      return true;
    }
    return false;
  }

  recordSuccess(): void {
    this.successCount++;
    this.lastSuccessTime = new Date();
    
    if (this.state === CircuitBreakerState.HALF_OPEN) {
      this.transitionToClosed();
    }
  }

  recordFailure(): void {
    this.failureCount++;
    this.lastFailureTime = new Date();
    
    if (this.state === CircuitBreakerState.CLOSED) {
      if (this.failureCount >= this.config.failureThreshold) {
        this.transitionToOpen();
      }
    } else if (this.state === CircuitBreakerState.HALF_OPEN) {
      this.transitionToOpen();
    }
  }

  getState(): CircuitBreakerState {
    return this.state;
  }

  getStatus(): CircuitBreakerStatus {
    return {
      state: this.state,
      failureCount: this.failureCount,
      successCount: this.successCount,
      lastFailureTime: this.lastFailureTime,
      lastSuccessTime: this.lastSuccessTime,
      nextAttemptTime: this.nextAttemptTime
    };
  }

  private transitionToOpen(): void {
    this.state = CircuitBreakerState.OPEN;
    this.nextAttemptTime = new Date(Date.now() + this.config.timeout);
  }

  private transitionToHalfOpen(): void {
    this.state = CircuitBreakerState.HALF_OPEN;
    this.failureCount = 0;
    this.successCount = 0;
  }

  private transitionToClosed(): void {
    this.state = CircuitBreakerState.CLOSED;
    this.failureCount = 0;
    this.successCount = 0;
    this.nextAttemptTime = null;
  }
}

export interface CircuitBreakerConfig {
  failureThreshold: number;
  timeout: number;
}
```

### **4. Saga Pattern (Patrón Saga)**

```typescript
// src/domain/sagas/Saga.ts
export abstract class Saga {
  protected steps: SagaStep[] = [];
  protected currentStepIndex: number = 0;
  protected compensationSteps: CompensationStep[] = [];
  protected status: SagaStatus = SagaStatus.PENDING;
  protected sagaId: string;

  constructor() {
    this.sagaId = this.generateSagaId();
  }

  abstract defineSteps(): void;
  abstract defineCompensations(): void;

  async execute(): Promise<SagaResult> {
    try {
      this.status = SagaStatus.RUNNING;
      this.defineSteps();
      this.defineCompensations();

      for (let i = 0; i < this.steps.length; i++) {
        this.currentStepIndex = i;
        const step = this.steps[i];
        
        try {
          await step.execute();
          this.logger.info(`Saga step ${i + 1} completed successfully`, {
            sagaId: this.sagaId,
            stepName: step.name
          });
        } catch (error) {
          this.logger.error(`Saga step ${i + 1} failed`, {
            sagaId: this.sagaId,
            stepName: step.name,
            error: error.message
          });
          
          await this.compensate(i);
          this.status = SagaStatus.FAILED;
          
          return {
            success: false,
            sagaId: this.sagaId,
            error: error.message,
            failedStep: i
          };
        }
      }

      this.status = SagaStatus.COMPLETED;
      return {
        success: true,
        sagaId: this.sagaId
      };
    } catch (error) {
      this.status = SagaStatus.FAILED;
      throw error;
    }
  }

  private async compensate(failedStepIndex: number): Promise<void> {
    this.logger.info('Starting saga compensation', {
      sagaId: this.sagaId,
      failedStepIndex
    });

    // Ejecutar compensaciones en orden inverso
    for (let i = failedStepIndex - 1; i >= 0; i--) {
      try {
        const compensation = this.compensationSteps[i];
        if (compensation) {
          await compensation.execute();
          this.logger.info(`Compensation ${i + 1} completed successfully`, {
            sagaId: this.sagaId,
            compensationName: compensation.name
          });
        }
      } catch (error) {
        this.logger.error(`Compensation ${i + 1} failed`, {
          sagaId: this.sagaId,
          compensationName: this.compensationSteps[i]?.name,
          error: error.message
        });
        // Continuar con las compensaciones aunque fallen
      }
    }
  }

  private generateSagaId(): string {
    return `saga_${Date.now()}_${Math.random().toString(36).substr(2, 9)}`;
  }

  getStatus(): SagaStatus {
    return this.status;
  }

  getSagaId(): string {
    return this.sagaId;
  }
}

// src/domain/sagas/OrderProcessingSaga.ts
export class OrderProcessingSaga extends Saga {
  constructor(
    private readonly orderData: CreateOrderData,
    private readonly userService: UserService,
    private readonly productService: ProductService,
    private readonly paymentService: PaymentService,
    private readonly inventoryService: InventoryService,
    private readonly notificationService: NotificationService,
    private readonly logger: Logger
  ) {
    super();
  }

  defineSteps(): void {
    this.steps = [
      new ValidateOrderStep(this.orderData, this.userService, this.productService),
      new ReserveInventoryStep(this.orderData, this.inventoryService),
      new ProcessPaymentStep(this.orderData, this.paymentService),
      new ConfirmOrderStep(this.orderData, this.notificationService)
    ];
  }

  defineCompensations(): void {
    this.compensations = [
      new ReleaseInventoryCompensation(this.orderData, this.inventoryService),
      new RefundPaymentCompensation(this.orderData, this.paymentService),
      new CancelOrderCompensation(this.orderData, this.notificationService)
    ];
  }
}

// src/domain/sagas/steps/SagaStep.ts
export abstract class SagaStep {
  constructor(public readonly name: string) {}

  abstract execute(): Promise<void>;
}

export class ValidateOrderStep extends SagaStep {
  constructor(
    private readonly orderData: CreateOrderData,
    private readonly userService: UserService,
    private readonly productService: ProductService
  ) {
    super('ValidateOrder');
  }

  async execute(): Promise<void> {
    // Validar usuario
    const user = await this.userService.getUser(this.orderData.userId);
    if (!user || !user.isActive()) {
      throw new ValidationError('Invalid or inactive user');
    }

    // Validar productos
    for (const item of this.orderData.items) {
      const product = await this.productService.getProduct(item.productId);
      if (!product || !product.isAvailable()) {
        throw new ValidationError(`Product ${item.productId} is not available`);
      }
    }
  }
}

export class ReserveInventoryStep extends SagaStep {
  constructor(
    private readonly orderData: CreateOrderData,
    private readonly inventoryService: InventoryService
  ) {
    super('ReserveInventory');
  }

  async execute(): Promise<void> {
    for (const item of this.orderData.items) {
      await this.inventoryService.reserveInventory(item.productId, item.quantity);
    }
  }
}

export class ProcessPaymentStep extends SagaStep {
  constructor(
    private readonly orderData: CreateOrderData,
    private readonly paymentService: PaymentService
  ) {
    super('ProcessPayment');
  }

  async execute(): Promise<void> {
    const paymentResult = await this.paymentService.processPayment({
      amount: this.orderData.total,
      currency: this.orderData.currency,
      paymentMethod: this.orderData.paymentMethod,
      userId: this.orderData.userId
    });

    if (!paymentResult.success) {
      throw new PaymentError('Payment processing failed');
    }
  }
}

export class ConfirmOrderStep extends SagaStep {
  constructor(
    private readonly orderData: CreateOrderData,
    private readonly notificationService: NotificationService
  ) {
    super('ConfirmOrder');
  }

  async execute(): Promise<void> {
    await this.notificationService.sendOrderConfirmation(
      this.orderData.userId,
      this.orderData.orderId
    );
  }
}
```

---

## 🧪 Testing de Microservicios

### **Testing de Service Discovery**

```typescript
// tests/infrastructure/service-discovery/ConsulServiceDiscovery.test.ts
import { ConsulServiceDiscovery } from '../../../src/infrastructure/service-discovery/ConsulServiceDiscovery';
import { MockConsulClient } from '../../mocks/MockConsulClient';
import { MockLogger } from '../../mocks/MockLogger';

describe('ConsulServiceDiscovery', () => {
  let serviceDiscovery: ConsulServiceDiscovery;
  let mockConsulClient: MockConsulClient;
  let mockLogger: MockLogger;

  beforeEach(() => {
    mockConsulClient = new MockConsulClient();
    mockLogger = new MockLogger();
    
    const config = {
      environment: 'test',
      datacenter: 'dc1'
    };

    serviceDiscovery = new ConsulServiceDiscovery(
      mockConsulClient as any,
      mockLogger,
      config
    );
  });

  describe('register', () => {
    test('should register service successfully', async () => {
      // Arrange
      const serviceInfo = {
        id: 'user-service-1',
        name: 'user-service',
        version: '1.0.0',
        host: 'localhost',
        port: 3001,
        health: ServiceHealth.HEALTHY,
        metadata: { environment: 'test' },
        lastHeartbeat: new Date()
      };

      mockConsulClient.agent.service.register.mockResolvedValue(undefined);

      // Act
      await serviceDiscovery.register(serviceInfo);

      // Assert
      expect(mockConsulClient.agent.service.register).toHaveBeenCalledWith(
        expect.objectContaining({
          id: serviceInfo.id,
          name: serviceInfo.name,
          address: serviceInfo.host,
          port: serviceInfo.port
        })
      );
    });

    test('should handle registration failure', async () => {
      // Arrange
      const serviceInfo = {
        id: 'user-service-1',
        name: 'user-service',
        version: '1.0.0',
        host: 'localhost',
        port: 3001,
        health: ServiceHealth.HEALTHY,
        metadata: {},
        lastHeartbeat: new Date()
      };

      mockConsulClient.agent.service.register.mockRejectedValue(
        new Error('Consul connection failed')
      );

      // Act & Assert
      await expect(serviceDiscovery.register(serviceInfo))
        .rejects.toThrow('Failed to register service');
    });
  });

  describe('discover', () => {
    test('should discover services successfully', async () => {
      // Arrange
      const serviceName = 'user-service';
      const mockServices = [
        {
          ServiceID: 'user-service-1',
          ServiceName: 'user-service',
          ServiceAddress: 'localhost',
          ServicePort: 3001,
          ServiceTags: ['version:1.0.0', 'environment:test'],
          ServiceMeta: { environment: 'test' }
        }
      ];

      mockConsulClient.catalog.service.nodes.mockResolvedValue(mockServices);

      // Act
      const result = await serviceDiscovery.discover(serviceName);

      // Assert
      expect(result).toHaveLength(1);
      expect(result[0].id).toBe('user-service-1');
      expect(result[0].name).toBe('user-service');
      expect(result[0].version).toBe('1.0.0');
    });
  });
});
```

---

## 📚 Próximos Pasos

### **Después de implementar Patrones de Microservicios:**

1. ✅ **Service Discovery** implementado
2. ✅ **API Gateway** implementado
3. ✅ **Circuit Breaker** implementado
4. ✅ **Saga Pattern** implementado

### **Próximo paso:**
- [Implementar Patrones Empresariales Avanzados](07-enterprise-patterns.md)

---

## 🔗 Recursos Adicionales

### **Documentación:**
- [Microservices Patterns](https://microservices.io/patterns/)
- [Service Discovery](https://microservices.io/patterns/service-registry.html)
- [API Gateway](https://microservices.io/patterns/apigateway.html)
- [Circuit Breaker](https://microservices.io/patterns/reliability/circuit-breaker.html)
- [Saga Pattern](https://microservices.io/patterns/data/saga.html)

---

*Contenido del Módulo 7: Arquitectura Empresarial*
*Archivo: 06-microservices-patterns.md*
