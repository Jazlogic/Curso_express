# 🧪 Ejercicios Prácticos - Arquitectura Empresarial

## 🎯 Objetivo

Aplicar todos los conceptos aprendidos en el Módulo 7 mediante ejercicios prácticos que refuercen la comprensión de Clean Architecture, DDD, CQRS, Arquitectura Hexagonal, Event Sourcing, Microservicios y Patrones Empresariales.

---

## 📋 Lista de Ejercicios

### **Ejercicio 1: Implementación de Clean Architecture**
**Objetivo**: Crear una aplicación de gestión de tareas siguiendo los principios de Clean Architecture.

**Descripción**: Implementar un sistema de gestión de tareas con las siguientes características:
- Entidades: Task, User, Project
- Use Cases: CreateTask, UpdateTask, AssignTask, CompleteTask
- Interfaces: TaskRepository, UserRepository, ProjectRepository
- Implementaciones: MongoTaskRepository, MongoUserRepository, MongoProjectRepository

**Requisitos**:
- Implementar todas las capas de Clean Architecture
- Seguir principios SOLID
- Implementar testing unitario para cada capa
- Usar inyección de dependencias

**Código Base**:
```typescript
// Estructura sugerida
src/
├── domain/
│   ├── entities/
│   ├── value-objects/
│   ├── repositories/
│   └── services/
├── application/
│   ├── use-cases/
│   ├── dto/
│   └── interfaces/
├── infrastructure/
│   ├── repositories/
│   ├── database/
│   └── express/
└── tests/
```

**Evaluación**:
- ✅ Separación clara de capas
- ✅ Principios SOLID implementados
- ✅ Testing completo
- ✅ Inyección de dependencias

---

### **Ejercicio 2: Domain-Driven Design (DDD)**
**Objetivo**: Modelar un dominio de e-commerce usando DDD.

**Descripción**: Crear un sistema de e-commerce con los siguientes bounded contexts:
- **User Management**: Usuarios, roles, perfiles
- **Product Catalog**: Productos, categorías, inventario
- **Order Management**: Órdenes, items, estados
- **Payment Processing**: Pagos, transacciones, métodos

**Requisitos**:
- Definir bounded contexts claros
- Implementar entidades con comportamiento rico
- Usar value objects para conceptos inmutables
- Implementar agregados con reglas de negocio
- Crear servicios de dominio
- Implementar repositorios

**Código Base**:
```typescript
// Ejemplo de entidad con comportamiento rico
export class Product extends AggregateRoot<ProductId> {
  private constructor(
    id: ProductId,
    private name: ProductName,
    private price: Money,
    private stock: Stock,
    private category: Category,
    private isActive: boolean
  ) {
    super(id);
  }

  static create(name: ProductName, price: Money, category: Category): Product {
    const product = new Product(
      ProductId.generate(),
      name,
      price,
      Stock.zero(),
      category,
      true
    );

    product.addDomainEvent(new ProductCreatedEvent(product.id, product.name, product.price));
    return product;
  }

  updatePrice(newPrice: Money): void {
    if (newPrice.isLessThanOrEqualTo(Money.zero())) {
      throw new BusinessRuleError('Price must be greater than zero');
    }

    this.price = newPrice;
    this.addDomainEvent(new ProductPriceUpdatedEvent(this.id, this.price));
  }

  reserveStock(quantity: number): void {
    if (!this.stock.canReserve(quantity)) {
      throw new BusinessRuleError('Insufficient stock for reservation');
    }

    this.stock.reserve(quantity);
    this.addDomainEvent(new StockReservedEvent(this.id, quantity));
  }

  releaseStock(quantity: number): void {
    this.stock.release(quantity);
    this.addDomainEvent(new StockReleasedEvent(this.id, quantity));
  }
}
```

**Evaluación**:
- ✅ Bounded contexts bien definidos
- ✅ Entidades con comportamiento rico
- ✅ Value objects implementados
- ✅ Agregados con reglas de negocio
- ✅ Eventos de dominio

---

### **Ejercicio 3: CQRS Pattern**
**Objetivo**: Implementar CQRS para un sistema de gestión de inventario.

**Descripción**: Crear un sistema que separe las operaciones de lectura y escritura para el inventario:
- **Commands**: AddProduct, UpdateStock, ReserveStock, ReleaseStock
- **Queries**: GetProduct, GetStockLevel, GetLowStockProducts, GetStockHistory
- **Separación de bases de datos**: Write model y Read model
- **Event sourcing** para auditoría de cambios

**Requisitos**:
- Implementar command handlers
- Implementar query handlers
- Separar bases de datos de lectura y escritura
- Implementar event sourcing
- Crear proyecciones para el read model

**Código Base**:
```typescript
// Command Handler
export class AddProductCommandHandler implements CommandHandler<AddProductCommand, AddProductResult> {
  constructor(
    private readonly productRepository: ProductRepository,
    private readonly eventStore: EventStore,
    private readonly stockProjection: StockProjection
  ) {}

  async execute(command: AddProductCommand): Promise<AddProductResult> {
    // 1. Crear producto
    const product = Product.create(
      command.name,
      command.price,
      command.category,
      command.initialStock
    );

    // 2. Persistir en write model
    await this.productRepository.save(product);

    // 3. Publicar eventos
    await this.eventStore.appendEvents(
      product.getId().value,
      product.getUncommittedEvents(),
      product.getVersion()
    );

    // 4. Actualizar proyección
    await this.stockProjection.handleProductAdded(product);

    return {
      success: true,
      productId: product.getId().value,
      message: 'Product added successfully'
    };
  }
}

// Query Handler
export class GetStockLevelQueryHandler implements QueryHandler<GetStockLevelQuery, GetStockLevelResult> {
  constructor(
    private readonly stockReadRepository: StockReadRepository,
    private readonly cache: Cache
  ) {}

  async execute(query: GetStockLevelQuery): Promise<GetStockLevelResult> {
    const cacheKey = `stock:${query.productId}`;
    
    // 1. Intentar obtener del cache
    let stockLevel = await this.cache.get(cacheKey);
    
    if (!stockLevel) {
      // 2. Obtener de la base de datos de lectura
      stockLevel = await this.stockReadRepository.getStockLevel(query.productId);
      
      // 3. Guardar en cache
      await this.cache.set(cacheKey, stockLevel, 300); // 5 minutos
    }

    return {
      success: true,
      productId: query.productId,
      stockLevel,
      lastUpdated: new Date()
    };
  }
}
```

**Evaluación**:
- ✅ Separación clara de comandos y consultas
- ✅ Command y query handlers implementados
- ✅ Separación de bases de datos
- ✅ Event sourcing implementado
- ✅ Proyecciones funcionando

---

### **Ejercicio 4: Arquitectura Hexagonal**
**Objetivo**: Crear un sistema de notificaciones con arquitectura hexagonal.

**Descripción**: Implementar un sistema de notificaciones que sea independiente de:
- Proveedores de email (SendGrid, AWS SES, etc.)
- Proveedores de SMS (Twilio, AWS SNS, etc.)
- Proveedores de push notifications (Firebase, OneSignal, etc.)
- Bases de datos (MongoDB, PostgreSQL, etc.)

**Requisitos**:
- Definir ports claros para cada servicio externo
- Implementar adaptadores para diferentes proveedores
- Crear núcleo de aplicación independiente
- Implementar testing sin dependencias externas
- Usar dependency injection

**Código Base**:
```typescript
// Ports (interfaces)
export interface EmailService {
  sendEmail(to: string, subject: string, body: string, template?: string): Promise<void>;
}

export interface SMSService {
  sendSMS(to: string, message: string): Promise<void>;
}

export interface PushNotificationService {
  sendPushNotification(userId: string, title: string, body: string, data?: any): Promise<void>;
}

export interface NotificationRepository {
  save(notification: Notification): Promise<Notification>;
  findByUserId(userId: string): Promise<Notification[]>;
  markAsRead(notificationId: string): Promise<void>;
}

// Application Core
export class NotificationService {
  constructor(
    private readonly emailService: EmailService,
    private readonly smsService: SMSService,
    private readonly pushService: PushNotificationService,
    private readonly notificationRepository: NotificationRepository
  ) {}

  async sendMultiChannelNotification(
    userId: string,
    notification: Notification
  ): Promise<void> {
    // 1. Guardar notificación
    const savedNotification = await this.notificationRepository.save(notification);

    // 2. Enviar por diferentes canales según preferencias
    const userPreferences = await this.getUserPreferences(userId);

    if (userPreferences.emailEnabled) {
      await this.emailService.sendEmail(
        userPreferences.email,
        notification.title,
        notification.content,
        notification.template
      );
    }

    if (userPreferences.smsEnabled) {
      await this.smsService.sendSMS(
        userPreferences.phone,
        notification.content
      );
    }

    if (userPreferences.pushEnabled) {
      await this.pushService.sendPushNotification(
        userId,
        notification.title,
        notification.content,
        notification.data
      );
    }
  }
}

// Adapters
export class SendGridEmailService implements EmailService {
  constructor(
    private readonly sendGridClient: SendGridClient,
    private readonly config: EmailConfig
  ) {}

  async sendEmail(to: string, subject: string, body: string, template?: string): Promise<void> {
    const message = {
      to,
      from: this.config.fromEmail,
      subject,
      text: body,
      html: template ? this.renderTemplate(template, { body }) : body
    };

    await this.sendGridClient.send(message);
  }
}

export class TwilioSMSService implements SMSService {
  constructor(
    private readonly twilioClient: TwilioClient,
    private readonly config: SMSConfig
  ) {}

  async sendSMS(to: string, message: string): Promise<void> {
    await this.twilioClient.messages.create({
      body: message,
      from: this.config.fromNumber,
      to
    });
  }
}
```

**Evaluación**:
- ✅ Ports bien definidos
- ✅ Núcleo independiente
- ✅ Adaptadores implementados
- ✅ Testing sin dependencias externas
- ✅ Inyección de dependencias

---

### **Ejercicio 5: Event Sourcing**
**Objetivo**: Implementar event sourcing para un sistema de auditoría de cambios.

**Descripción**: Crear un sistema que registre todos los cambios en entidades como eventos:
- **Event Store**: Almacenamiento de eventos
- **Aggregates**: Entidades que publican eventos
- **Event Handlers**: Procesamiento de eventos
- **Snapshots**: Optimización de reconstrucción
- **Proyecciones**: Vistas materializadas

**Requisitos**:
- Implementar event store
- Crear agregados con event sourcing
- Implementar event handlers
- Crear sistema de snapshots
- Implementar proyecciones

**Código Base**:
```typescript
// Event Store
export class MongoEventStore implements EventStore {
  async appendEvents(streamId: string, events: DomainEvent[], expectedVersion: number): Promise<void> {
    const session = this.eventCollection.conn.startSession();
    
    try {
      await session.withTransaction(async () => {
        // Verificar versión esperada
        const lastEvent = await this.eventCollection
          .findOne({ streamId }, { sort: { version: -1 } });
        
        if (lastEvent && lastEvent.version !== expectedVersion) {
          throw new ConcurrencyError(
            `Expected version ${expectedVersion}, but got ${lastEvent.version}`
          );
        }

        // Insertar eventos
        const eventDocuments = events.map((event, index) => ({
          streamId,
          version: expectedVersion + index + 1,
          eventType: event.getEventType(),
          eventData: this.serializeEvent(event),
          aggregateId: event.aggregateId,
          timestamp: event.timestamp
        }));

        await this.eventCollection.insertMany(eventDocuments, { session });
      });
    } finally {
      await session.endSession();
    }
  }
}

// Aggregate con Event Sourcing
export class User extends EventSourcedAggregate<UserId> {
  private constructor(
    id: UserId,
    private email: Email,
    private name: UserName,
    private role: UserRole,
    private isActive: boolean
  ) {
    super(id);
  }

  static create(email: Email, name: UserName, role: UserRole = UserRole.USER): User {
    const user = new User(UserId.generate(), email, name, role, true);
    
    user.raiseEvent(new UserCreatedEvent(
      user.id.value,
      email.value,
      name.value,
      role.value,
      user.version + 1
    ));

    return user;
  }

  updateProfile(name: UserName, email: Email): void {
    this.raiseEvent(new UserProfileUpdatedEvent(
      this.id.value,
      { name: name.value, email: email.value },
      this.version + 1
    ));
  }

  protected handleEvent(event: DomainEvent): void {
    if (event instanceof UserCreatedEvent) {
      this.handleUserCreated(event);
    } else if (event instanceof UserProfileUpdatedEvent) {
      this.handleUserProfileUpdated(event);
    }
  }

  private handleUserCreated(event: UserCreatedEvent): void {
    this.email = new Email(event.email);
    this.name = new UserName(event.name);
    this.role = UserRole.fromValue(event.role);
    this.isActive = true;
  }

  private handleUserProfileUpdated(event: UserProfileUpdatedEvent): void {
    if (event.changes.name) {
      this.name = new UserName(event.changes.name);
    }
    if (event.changes.email) {
      this.email = new Email(event.changes.email);
    }
  }
}

// Event Handler
export class UserEventHandlers {
  @EventHandler(UserCreatedEvent)
  async handleUserCreated(event: UserCreatedEvent): Promise<void> {
    // Actualizar proyección
    const userProjection = new UserProjection(
      event.aggregateId,
      event.email,
      event.name,
      event.role,
      true,
      event.timestamp
    );

    await this.userProjectionRepository.save(userProjection);
  }

  @EventHandler(UserProfileUpdatedEvent)
  async handleUserProfileUpdated(event: UserProfileUpdatedEvent): Promise<void> {
    // Actualizar proyección
    await this.userProjectionRepository.update(event.aggregateId, {
      ...event.changes,
      updatedAt: event.timestamp
    });
  }
}
```

**Evaluación**:
- ✅ Event store implementado
- ✅ Agregados con event sourcing
- ✅ Event handlers funcionando
- ✅ Snapshots implementados
- ✅ Proyecciones actualizadas

---

### **Ejercicio 6: Microservicios**
**Objetivo**: Crear un sistema de microservicios para gestión de pedidos.

**Descripción**: Implementar un sistema distribuido con:
- **Service Discovery**: Registro y descubrimiento de servicios
- **API Gateway**: Punto de entrada unificado
- **Circuit Breaker**: Patrón de resiliencia
- **Saga Pattern**: Transacciones distribuidas
- **Event-driven communication**: Comunicación asíncrona

**Requisitos**:
- Implementar service discovery
- Crear API gateway
- Implementar circuit breaker
- Crear sagas para transacciones
- Implementar comunicación por eventos

**Código Base**:
```typescript
// Service Discovery
export class ConsulServiceDiscovery implements ServiceDiscovery {
  async register(service: ServiceInfo): Promise<void> {
    const consulService = {
      id: service.id,
      name: service.name,
      address: service.host,
      port: service.port,
      tags: [`version:${service.version}`, `environment:${this.config.environment}`],
      check: {
        http: `http://${service.host}:${service.port}/health`,
        interval: '10s',
        timeout: '5s'
      }
    };

    await this.consulClient.agent.service.register(consulService);
  }

  async discover(serviceName: string): Promise<ServiceInfo[]> {
    const services = await this.consulClient.catalog.service.nodes(serviceName);
    
    return services.map(service => ({
      id: service.ServiceID,
      name: service.ServiceName,
      host: service.ServiceAddress,
      port: service.ServicePort,
      version: this.extractVersion(service.ServiceTags),
      health: ServiceHealth.HEALTHY
    }));
  }
}

// API Gateway
export class APIGateway {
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

        // 3. Proxear request
        const targetUrl = `http://${service.host}:${service.port}${req.path}`;
        const response = await this.forwardRequest(req, targetUrl);

        res.status(response.status).json(response.data);

      } catch (error) {
        this.circuitBreaker.recordFailure(serviceName);
        next(error);
      }
    };
  }
}

// Saga Pattern
export class OrderProcessingSaga extends Saga {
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
```

**Evaluación**:
- ✅ Service discovery implementado
- ✅ API gateway funcionando
- ✅ Circuit breaker implementado
- ✅ Sagas funcionando
- ✅ Comunicación por eventos

---

### **Ejercicio 7: Patrones Empresariales**
**Objetivo**: Implementar patrones empresariales para un sistema de gestión de inventario.

**Descripción**: Crear un sistema que use:
- **Repository Pattern**: Abstracción de acceso a datos
- **Unit of Work Pattern**: Gestión de transacciones
- **Specification Pattern**: Consultas complejas
- **Factory Pattern**: Creación de objetos complejos

**Requisitos**:
- Implementar repository pattern
- Crear unit of work
- Implementar specifications
- Crear factories
- Implementar testing completo

**Código Base**:
```typescript
// Repository Pattern
export class ProductRepository extends BaseRepository<Product, ProductId> {
  async findBySpecification(specification: Specification<Product>): Promise<Product[]> {
    const query = specification.toQuery();
    const results = await this.productModel.find(query);
    return results.map(result => this.mapToDomain(result));
  }

  async findLowStockProducts(threshold: number): Promise<Product[]> {
    const specification = new LowStockSpecification(threshold);
    return this.findBySpecification(specification);
  }
}

// Unit of Work Pattern
export class MongoUnitOfWork implements UnitOfWork {
  async createOrder(orderData: CreateOrderData): Promise<Order> {
    try {
      await this.beginTransaction();

      // 1. Validar usuario
      const user = await this.getUserRepository().findById(orderData.userId);
      if (!user || !user.isUserActive()) {
        throw new ValidationError('Invalid or inactive user');
      }

      // 2. Validar productos y verificar inventario
      const productRepository = this.getProductRepository();
      const orderItems: OrderItem[] = [];
      let total = 0;

      for (const itemData of orderData.items) {
        const product = await productRepository.findById(itemData.productId);
        if (!product || !product.isAvailable()) {
          throw new ValidationError(`Product ${itemData.productId} is not available`);
        }

        if (product.getStock() < itemData.quantity) {
          throw new ValidationError(`Insufficient stock for product ${itemData.productId}`);
        }

        const orderItem = OrderItem.create(
          product.getId(),
          itemData.quantity,
          product.getPrice()
        );
        orderItems.push(orderItem);
        total += orderItem.subtotal.value;

        // Actualizar inventario
        product.reduceStock(itemData.quantity);
        await productRepository.save(product);
      }

      // 3. Crear orden
      const order = Order.create(
        orderData.userId,
        orderItems,
        new Money(total, orderData.currency)
      );

      const savedOrder = await this.getOrderRepository().save(order);

      // 4. Commit transacción
      await this.commit();

      return savedOrder;

    } catch (error) {
      // Rollback en caso de error
      if (this.isActive()) {
        await this.rollback();
      }
      throw error;
    }
  }
}

// Specification Pattern
export class LowStockSpecification extends BaseSpecification<Product> {
  constructor(private readonly threshold: number) {
    super();
  }

  isSatisfiedBy(product: Product): boolean {
    return product.getStock().getAvailable() <= this.threshold;
  }

  toQuery(): any {
    return { 'stock.available': { $lte: this.threshold } };
  }
}

export class ProductCategorySpecification extends BaseSpecification<Product> {
  constructor(private readonly category: Category) {
    super();
  }

  isSatisfiedBy(product: Product): boolean {
    return product.getCategory().equals(this.category);
  }

  toQuery(): any {
    return { category: this.category.value };
  }
}

// Factory Pattern
export class ProductFactory implements Factory<Product, CreateProductParams> {
  create(params: CreateProductParams): Product {
    // Validaciones de negocio
    if (!params.name || !params.price || !params.category) {
      throw new ValidationError('Name, price and category are required');
    }

    if (params.price.isLessThanOrEqualTo(Money.zero())) {
      throw new ValidationError('Price must be greater than zero');
    }

    // Crear value objects
    const name = new ProductName(params.name);
    const price = params.price;
    const category = params.category;
    const initialStock = params.initialStock || Stock.zero();

    // Crear producto
    return Product.create(name, price, category, initialStock);
  }

  createFromTemplate(template: ProductTemplate): Product {
    return this.create({
      name: template.name,
      price: template.basePrice,
      category: template.category,
      initialStock: template.defaultStock
    });
  }
}
```

**Evaluación**:
- ✅ Repository pattern implementado
- ✅ Unit of work funcionando
- ✅ Specifications implementadas
- ✅ Factories creadas
- ✅ Testing completo

---

### **Ejercicio 8: Testing Integral**
**Objetivo**: Implementar testing completo para todos los patrones empresariales.

**Descripción**: Crear tests para:
- **Unit Testing**: Entidades, servicios, repositorios
- **Integration Testing**: APIs, bases de datos
- **Architecture Testing**: Verificación de principios
- **Performance Testing**: Benchmarks y métricas

**Requisitos**:
- Testing unitario completo
- Testing de integración
- Testing de arquitectura
- Testing de performance
- Cobertura de código > 90%

**Código Base**:
```typescript
// Testing de Arquitectura
describe('Clean Architecture Principles', () => {
  test('Domain layer should not depend on infrastructure', () => {
    const domainFiles = glob.sync('src/domain/**/*.ts');
    
    domainFiles.forEach(file => {
      const content = fs.readFileSync(file, 'utf8');
      
      // Verificar que no hay imports de infraestructura
      expect(content).not.toMatch(/from ['"]\.\.\/infrastructure/);
      expect(content).not.toMatch(/from ['"]\.\.\/\.\.\/infrastructure/);
    });
  });

  test('Application layer should not depend on infrastructure', () => {
    const applicationFiles = glob.sync('src/application/**/*.ts');
    
    applicationFiles.forEach(file => {
      const content = fs.readFileSync(file, 'utf8');
      
      // Verificar que no hay imports de infraestructura
      expect(content).not.toMatch(/from ['"]\.\.\/infrastructure/);
      expect(content).not.toMatch(/from ['"]\.\.\/\.\.\/infrastructure/);
    });
  });
});

// Testing de Performance
describe('Performance Testing', () => {
  test('Repository operations should meet performance requirements', async () => {
    const startTime = process.hrtime.bigint();
    
    // Ejecutar operación
    const products = await productRepository.findBySpecification(
      new ActiveProductSpecification()
    );
    
    const endTime = process.hrtime.bigint();
    const duration = Number(endTime - startTime) / 1000000; // Convertir a milisegundos
    
    expect(duration).toBeLessThan(100); // Debe completarse en menos de 100ms
    expect(products).toHaveLength(100);
  });

  test('Event sourcing should handle high event volumes', async () => {
    const events = Array.from({ length: 1000 }, (_, i) => 
      new ProductCreatedEvent(
        `product-${i}`,
        `Product ${i}`,
        new Money(10 + i, 'USD'),
        Category.ELECTRONICS,
        i
      )
    );

    const startTime = process.hrtime.bigint();
    
    await eventStore.appendEvents('test-stream', events, 0);
    
    const endTime = process.hrtime.bigint();
    const duration = Number(endTime - startTime) / 1000000;
    
    expect(duration).toBeLessThan(5000); // Debe completarse en menos de 5 segundos
  });
});

// Testing de Integración
describe('Integration Testing', () => {
  let app: Application;
  let testDb: MongoMemoryServer;

  beforeAll(async () => {
    testDb = await MongoMemoryServer.create();
    const mongoUri = testDb.getUri();
    
    // Configurar aplicación de test
    app = createTestApp(mongoUri);
  });

  afterAll(async () => {
    await testDb.stop();
  });

  test('Complete order flow should work end-to-end', async () => {
    // 1. Crear usuario
    const userResponse = await request(app)
      .post('/api/v1/users')
      .send({
        email: 'test@example.com',
        name: 'Test User',
        password: 'password123'
      });

    expect(userResponse.status).toBe(201);
    const userId = userResponse.body.data.user.id;

    // 2. Crear producto
    const productResponse = await request(app)
      .post('/api/v1/products')
      .send({
        name: 'Test Product',
        price: 29.99,
        category: 'electronics',
        initialStock: 100
      });

    expect(productResponse.status).toBe(201);
    const productId = productResponse.body.data.product.id;

    // 3. Crear orden
    const orderResponse = await request(app)
      .post('/api/v1/orders')
      .send({
        userId,
        items: [{ productId, quantity: 2 }],
        currency: 'USD'
      });

    expect(orderResponse.status).toBe(201);
    const orderId = orderResponse.body.data.order.id;

    // 4. Verificar que el inventario se redujo
    const productResponse2 = await request(app)
      .get(`/api/v1/products/${productId}`);

    expect(productResponse2.status).toBe(200);
    expect(productResponse2.body.data.product.stock.available).toBe(98);
  });
});
```

**Evaluación**:
- ✅ Testing unitario completo
- ✅ Testing de integración
- ✅ Testing de arquitectura
- ✅ Testing de performance
- ✅ Cobertura > 90%

---

### **Ejercicio 9: Monitoreo y Observabilidad**
**Objetivo**: Implementar sistema de monitoreo para la aplicación empresarial.

**Descripción**: Crear sistema que incluya:
- **Logging**: Logs estructurados y centralizados
- **Metrics**: Métricas de aplicación y negocio
- **Tracing**: Trazabilidad de requests
- **Health Checks**: Verificación de salud de servicios
- **Alerting**: Sistema de alertas

**Requisitos**:
- Implementar logging estructurado
- Crear métricas personalizadas
- Implementar distributed tracing
- Crear health checks
- Configurar sistema de alertas

**Código Base**:
```typescript
// Logging Estructurado
export class StructuredLogger implements Logger {
  private logger: winston.Logger;

  constructor() {
    this.logger = winston.createLogger({
      level: 'info',
      format: winston.format.combine(
        winston.format.timestamp(),
        winston.format.errors({ stack: true }),
        winston.format.json()
      ),
      transports: [
        new winston.transports.Console(),
        new winston.transports.File({ filename: 'logs/error.log', level: 'error' }),
        new winston.transports.File({ filename: 'logs/combined.log' })
      ]
    });
  }

  info(message: string, context?: any): void {
    this.logger.info(message, {
      timestamp: new Date().toISOString(),
      level: 'info',
      context: this.sanitizeContext(context)
    });
  }

  error(message: string, context?: any): void {
    this.logger.error(message, {
      timestamp: new Date().toISOString(),
      level: 'error',
      context: this.sanitizeContext(context),
      stack: new Error().stack
    });
  }

  private sanitizeContext(context: any): any {
    if (!context) return {};
    
    // Remover información sensible
    const sanitized = { ...context };
    delete sanitized.password;
    delete sanitized.token;
    delete sanitized.secret;
    
    return sanitized;
  }
}

// Métricas Personalizadas
export class BusinessMetricsCollector {
  private metrics = new Map<string, number>();
  private eventEmitter = new EventEmitter();

  recordOrderCreated(orderValue: number): void {
    this.incrementMetric('orders.total');
    this.incrementMetric('orders.value', orderValue);
    
    this.eventEmitter.emit('order.created', {
      timestamp: new Date(),
      value: orderValue
    });
  }

  recordUserRegistration(): void {
    this.incrementMetric('users.registrations');
    
    this.eventEmitter.emit('user.registered', {
      timestamp: new Date()
    });
  }

  recordProductView(productId: string): void {
    this.incrementMetric('products.views');
    this.incrementMetric(`products.${productId}.views`);
  }

  getMetrics(): Record<string, number> {
    const result: Record<string, number> = {};
    this.metrics.forEach((value, key) => {
      result[key] = value;
    });
    return result;
  }

  private incrementMetric(key: string, value: number = 1): void {
    const current = this.metrics.get(key) || 0;
    this.metrics.set(key, current + value);
  }
}

// Distributed Tracing
export class TracingMiddleware {
  constructor(private readonly tracer: Tracer) {}

  middleware() {
    return (req: Request, res: Response, next: NextFunction) => {
      const span = this.tracer.startSpan(`${req.method} ${req.path}`);
      
      // Agregar contexto de tracing
      req.traceId = span.context().traceId;
      req.spanId = span.context().spanId;
      
      // Log del request
      span.log({
        event: 'request.start',
        'http.method': req.method,
        'http.url': req.url,
        'http.headers': req.headers
      });

      // Interceptar respuesta
      res.on('finish', () => {
        span.log({
          event: 'request.end',
          'http.status_code': res.statusCode,
          'http.response_size': res.get('content-length')
        });
        
        span.finish();
      });

      next();
    };
  }
}

// Health Checks
export class HealthCheckService {
  constructor(
    private readonly database: Database,
    private readonly redis: Redis,
    private readonly externalServices: ExternalService[]
  ) {}

  async checkHealth(): Promise<HealthStatus> {
    const checks = await Promise.all([
      this.checkDatabase(),
      this.checkRedis(),
      this.checkExternalServices()
    ]);

    const overallStatus = checks.every(check => check.status === 'healthy') 
      ? 'healthy' 
      : 'unhealthy';

    return {
      status: overallStatus,
      timestamp: new Date().toISOString(),
      checks
    };
  }

  private async checkDatabase(): Promise<HealthCheck> {
    try {
      await this.database.ping();
      return { name: 'database', status: 'healthy', responseTime: 0 };
    } catch (error) {
      return { 
        name: 'database', 
        status: 'unhealthy', 
        error: error.message,
        responseTime: 0
      };
    }
  }

  private async checkRedis(): Promise<HealthCheck> {
    try {
      await this.redis.ping();
      return { name: 'redis', status: 'healthy', responseTime: 0 };
    } catch (error) {
      return { 
        name: 'redis', 
        status: 'unhealthy', 
        error: error.message,
        responseTime: 0
      };
    }
  }

  private async checkExternalServices(): Promise<HealthCheck[]> {
    const checks = await Promise.all(
      this.externalServices.map(async service => {
        try {
          const startTime = Date.now();
          await service.healthCheck();
          const responseTime = Date.now() - startTime;
          
          return { 
            name: service.name, 
            status: 'healthy', 
            responseTime 
          };
        } catch (error) {
          return { 
            name: service.name, 
            status: 'unhealthy', 
            error: error.message,
            responseTime: 0
          };
        }
      })
    );

    return checks;
  }
}
```

**Evaluación**:
- ✅ Logging estructurado implementado
- ✅ Métricas personalizadas creadas
- ✅ Distributed tracing funcionando
- ✅ Health checks implementados
- ✅ Sistema de alertas configurado

---

### **Ejercicio 10: Proyecto Integrador**
**Objetivo**: Crear una aplicación completa que integre todos los patrones empresariales.

**Descripción**: Sistema de gestión empresarial que incluya:
- **Clean Architecture** completa
- **DDD** con bounded contexts
- **CQRS** para operaciones
- **Arquitectura Hexagonal**
- **Event Sourcing**
- **Microservicios**
- **Patrones empresariales**

**Requisitos**:
- Implementar todos los patrones aprendidos
- Crear API REST completa
- Implementar testing integral
- Crear documentación técnica
- Desplegar en contenedores

**Estructura del Proyecto**:
```
enterprise-management-system/
├── src/
│   ├── domain/
│   ├── application/
│   ├── infrastructure/
│   └── shared/
├── tests/
├── docs/
├── docker/
├── scripts/
└── README.md
```

**Funcionalidades**:
- Gestión de usuarios y autenticación
- Gestión de productos e inventario
- Gestión de pedidos y facturación
- Sistema de notificaciones
- Auditoría y reporting
- Dashboard administrativo

**Evaluación Final**:
- ✅ Todos los patrones implementados
- ✅ API REST funcional
- ✅ Testing completo
- ✅ Documentación técnica
- ✅ Despliegue en contenedores
- ✅ Performance optimizada
- ✅ Seguridad implementada

---

## 📊 Criterios de Evaluación

### **Puntuación por Ejercicio**
- **Ejercicio 1-7**: 10 puntos cada uno (70 puntos total)
- **Ejercicio 8**: 15 puntos
- **Ejercicio 9**: 10 puntos
- **Ejercicio 10**: 15 puntos

### **Criterios de Evaluación**
- **Implementación correcta**: 40%
- **Testing**: 25%
- **Documentación**: 15%
- **Performance**: 10%
- **Creatividad**: 10%

### **Niveles de Competencia**
- **90-100 puntos**: Experto 🏆
- **80-89 puntos**: Avanzado 🥇
- **70-79 puntos**: Intermedio 🥈
- **60-69 puntos**: Básico 🥉
- **< 60 puntos**: Necesita mejora 📚

---

## 🚀 Próximos Pasos

### **Después de completar los ejercicios:**

1. ✅ **Clean Architecture** dominada
2. ✅ **DDD** implementado
3. ✅ **CQRS** aplicado
4. ✅ **Arquitectura Hexagonal** implementada
5. ✅ **Event Sourcing** dominado
6. ✅ **Microservicios** implementados
7. ✅ **Patrones empresariales** aplicados

### **Próximo paso:**
- [Proyecto Integrador Empresarial](09-project-integrator.md)

---

## 🔗 Recursos Adicionales

### **Herramientas de Testing:**
- Jest, Supertest, MongoMemoryServer
- Artillery, Autocannon para performance
- SonarQube para calidad de código

### **Herramientas de Monitoreo:**
- Prometheus, Grafana
- Jaeger para tracing
- ELK Stack para logging

---

*Contenido del Módulo 7: Arquitectura Empresarial*
*Archivo: 08-exercises.md*
