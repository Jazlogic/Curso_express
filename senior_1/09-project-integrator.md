# 🏢 Proyecto Integrador Empresarial

## 🎯 Objetivo

Crear una aplicación completa que integre todos los patrones empresariales aprendidos en el Módulo 7: Clean Architecture, DDD, CQRS, Arquitectura Hexagonal, Event Sourcing, Microservicios y Patrones Empresariales.

---

## 📋 Descripción del Proyecto

### **Sistema de Gestión Empresarial (Enterprise Management System)**

Un sistema completo que demuestre la implementación de arquitecturas empresariales avanzadas para la gestión de una empresa de e-commerce.

---

## 🏗️ Arquitectura del Sistema

### **Estructura de Capas (Clean Architecture)**

```
src/
├── domain/           # Entidades, Value Objects, Reglas de Negocio
├── application/      # Use Cases, DTOs, Interfaces
├── infrastructure/   # Implementaciones, Frameworks, Bases de Datos
└── shared/          # Utilidades, Excepciones, Tipos Comunes
```

### **Bounded Contexts (DDD)**

1. **User Management**: Usuarios, roles, autenticación
2. **Product Catalog**: Productos, categorías, inventario
3. **Order Management**: Pedidos, facturación, estados
4. **Payment Processing**: Pagos, transacciones
5. **Notification System**: Notificaciones multicanal

---

## 🚀 Implementación

### **1. Domain Layer**

```typescript
// src/domain/entities/User.ts
export class User extends AggregateRoot<UserId> {
  private constructor(
    id: UserId,
    private email: Email,
    private name: UserName,
    private role: UserRole,
    private isActive: boolean
  ) {
    super(id);
  }

  static create(email: Email, name: UserName): User {
    const user = new User(UserId.generate(), email, name, UserRole.USER, true);
    user.addDomainEvent(new UserCreatedEvent(user.id.value, email.value, name.value));
    return user;
  }

  updateProfile(name: UserName, email: Email): void {
    this.raiseEvent(new UserProfileUpdatedEvent(this.id.value, { name: name.value, email: email.value }));
  }
}

// src/domain/entities/Product.ts
export class Product extends AggregateRoot<ProductId> {
  private constructor(
    id: ProductId,
    private name: ProductName,
    private price: Money,
    private stock: Stock,
    private category: Category
  ) {
    super(id);
  }

  static create(name: ProductName, price: Money, category: Category): Product {
    const product = new Product(ProductId.generate(), name, price, Stock.zero(), category);
    product.addDomainEvent(new ProductCreatedEvent(product.id.value, name.value, price.value));
    return product;
  }

  reserveStock(quantity: number): void {
    if (!this.stock.canReserve(quantity)) {
      throw new BusinessRuleError('Insufficient stock');
    }
    this.stock.reserve(quantity);
    this.addDomainEvent(new StockReservedEvent(this.id.value, quantity));
  }
}
```

### **2. Application Layer**

```typescript
// src/application/use-cases/user/CreateUserUseCase.ts
export class CreateUserUseCase {
  constructor(
    private readonly userRepository: UserRepository,
    private readonly passwordHasher: PasswordHasher,
    private readonly eventBus: EventBus
  ) {}

  async execute(command: CreateUserCommand): Promise<CreateUserResult> {
    // Validar email único
    const existingUser = await this.userRepository.findByEmail(command.email);
    if (existingUser) {
      throw new ValidationError('Email already exists');
    }

    // Crear usuario
    const user = User.create(
      new Email(command.email),
      new UserName(command.name)
    );

    // Hashear contraseña
    const hashedPassword = await this.passwordHasher.hash(command.password);
    user.setPassword(hashedPassword);

    // Persistir
    await this.userRepository.save(user);

    // Publicar eventos
    await this.eventBus.publish(user.getUncommittedEvents());

    return {
      success: true,
      userId: user.getId().value,
      message: 'User created successfully'
    };
  }
}

// src/application/use-cases/product/CreateProductUseCase.ts
export class CreateProductUseCase {
  constructor(
    private readonly productRepository: ProductRepository,
    private readonly eventBus: EventBus
  ) {}

  async execute(command: CreateProductCommand): Promise<CreateProductResult> {
    const product = Product.create(
      new ProductName(command.name),
      new Money(command.price, command.currency),
      Category.fromValue(command.category)
    );

    await this.productRepository.save(product);
    await this.eventBus.publish(product.getUncommittedEvents());

    return {
      success: true,
      productId: product.getId().value,
      message: 'Product created successfully'
    };
  }
}
```

### **3. Infrastructure Layer**

```typescript
// src/infrastructure/repositories/MongoUserRepository.ts
export class MongoUserRepository implements UserRepository {
  constructor(private readonly userModel: Model<IUserDocument>) {}

  async save(user: User): Promise<User> {
    const userData = this.mapToPersistence(user);
    const savedUser = await this.userModel.create(userData);
    return this.mapToDomain(savedUser);
  }

  async findById(id: UserId): Promise<User | null> {
    const userDoc = await this.userModel.findById(id.value);
    return userDoc ? this.mapToDomain(userDoc) : null;
  }

  async findByEmail(email: Email): Promise<User | null> {
    const userDoc = await this.userModel.findOne({ email: email.value });
    return userDoc ? this.mapToDomain(userDoc) : null;
  }

  private mapToPersistence(user: User): IUserDocument {
    return {
      _id: user.getId().value,
      email: user.getEmail().value,
      name: user.getName().value,
      role: user.getRole().value,
      isActive: user.isActive(),
      password: user.getPassword(),
      createdAt: user.getCreatedAt(),
      updatedAt: user.getUpdatedAt()
    };
  }

  private mapToDomain(userDoc: IUserDocument): User {
    return User.reconstruct(
      new UserId(userDoc._id),
      new Email(userDoc.email),
      new UserName(userDoc.name),
      UserRole.fromValue(userDoc.role),
      userDoc.isActive,
      userDoc.password,
      userDoc.createdAt,
      userDoc.updatedAt
    );
  }
}

// src/infrastructure/express/UserController.ts
export class UserController {
  constructor(
    private readonly createUserUseCase: CreateUserUseCase,
    private readonly getUserUseCase: GetUserUseCase,
    private readonly updateUserUseCase: UpdateUserUseCase
  ) {}

  async createUser(req: Request, res: Response): Promise<void> {
    try {
      const command = new CreateUserCommand(
        req.body.email,
        req.body.name,
        req.body.password
      );

      const result = await this.createUserUseCase.execute(command);

      res.status(201).json({
        success: true,
        data: { user: { id: result.userId } },
        message: result.message
      });
    } catch (error) {
      this.handleError(error, res);
    }
  }

  async getUser(req: Request, res: Response): Promise<void> {
    try {
      const query = new GetUserQuery(req.params.id);
      const result = await this.getUserUseCase.execute(query);

      res.status(200).json({
        success: true,
        data: { user: result.user }
      });
    } catch (error) {
      this.handleError(error, res);
    }
  }

  private handleError(error: Error, res: Response): void {
    if (error instanceof ValidationError) {
      res.status(400).json({
        success: false,
        error: 'Validation Error',
        message: error.message
      });
    } else if (error instanceof BusinessRuleError) {
      res.status(422).json({
        success: false,
        error: 'Business Rule Error',
        message: error.message
      });
    } else {
      res.status(500).json({
        success: false,
        error: 'Internal Server Error',
        message: 'An unexpected error occurred'
      });
    }
  }
}
```

### **4. CQRS Implementation**

```typescript
// src/application/cqrs/CommandBus.ts
export interface CommandBus {
  execute<T extends Command>(command: T): Promise<CommandResult>;
}

export class InMemoryCommandBus implements CommandBus {
  constructor(private readonly handlers: Map<string, CommandHandler<any, any>>) {}

  async execute<T extends Command>(command: T): Promise<CommandResult> {
    const handler = this.handlers.get(command.constructor.name);
    if (!handler) {
      throw new Error(`No handler found for command: ${command.constructor.name}`);
    }

    return handler.execute(command);
  }
}

// src/application/cqrs/QueryBus.ts
export interface QueryBus {
  execute<T extends Query>(query: T): Promise<QueryResult>;
}

export class InMemoryQueryBus implements QueryBus {
  constructor(private readonly handlers: Map<string, QueryHandler<any, any>>) {}

  async execute<T extends Query>(query: T): Promise<QueryResult> {
    const handler = this.handlers.get(query.constructor.name);
    if (!handler) {
      throw new Error(`No handler found for query: ${query.constructor.name}`);
    }

    return handler.execute(query);
  }
}
```

### **5. Event Sourcing**

```typescript
// src/infrastructure/events/MongoEventStore.ts
export class MongoEventStore implements EventStore {
  async appendEvents(streamId: string, events: DomainEvent[], expectedVersion: number): Promise<void> {
    const session = this.eventCollection.conn.startSession();
    
    try {
      await session.withTransaction(async () => {
        // Verificar versión
        const lastEvent = await this.eventCollection
          .findOne({ streamId }, { sort: { version: -1 } });
        
        if (lastEvent && lastEvent.version !== expectedVersion) {
          throw new ConcurrencyError(`Expected version ${expectedVersion}, got ${lastEvent.version}`);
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

  async getEvents(streamId: string, fromVersion?: number): Promise<DomainEvent[]> {
    const query: any = { streamId };
    if (fromVersion !== undefined) {
      query.version = { $gt: fromVersion };
    }

    const events = await this.eventCollection
      .find(query)
      .sort({ version: 1 })
      .toArray();

    return events.map(event => this.deserializeEvent(event.eventType, event.eventData));
  }
}
```

---

## 🧪 Testing

### **Unit Tests**

```typescript
// tests/domain/entities/User.test.ts
describe('User Entity', () => {
  test('should create user successfully', () => {
    const email = new Email('test@example.com');
    const name = new UserName('Test User');
    
    const user = User.create(email, name);
    
    expect(user.getId()).toBeDefined();
    expect(user.getEmail().value).toBe('test@example.com');
    expect(user.getName().value).toBe('Test User');
    expect(user.isActive()).toBe(true);
    expect(user.getRole().value).toBe('user');
  });

  test('should raise UserCreatedEvent when created', () => {
    const email = new Email('test@example.com');
    const name = new UserName('Test User');
    
    const user = User.create(email, name);
    const events = user.getUncommittedEvents();
    
    expect(events).toHaveLength(1);
    expect(events[0]).toBeInstanceOf(UserCreatedEvent);
  });
});

// tests/application/use-cases/CreateUserUseCase.test.ts
describe('CreateUserUseCase', () => {
  let useCase: CreateUserUseCase;
  let mockUserRepository: jest.Mocked<UserRepository>;
  let mockPasswordHasher: jest.Mocked<PasswordHasher>;
  let mockEventBus: jest.Mocked<EventBus>;

  beforeEach(() => {
    mockUserRepository = {
      save: jest.fn(),
      findByEmail: jest.fn()
    } as any;
    
    mockPasswordHasher = {
      hash: jest.fn()
    } as any;
    
    mockEventBus = {
      publish: jest.fn()
    } as any;

    useCase = new CreateUserUseCase(
      mockUserRepository,
      mockPasswordHasher,
      mockEventBus
    );
  });

  test('should create user successfully', async () => {
    const command = new CreateUserCommand('test@example.com', 'Test User', 'password123');
    
    mockUserRepository.findByEmail.mockResolvedValue(null);
    mockPasswordHasher.hash.mockResolvedValue('hashedPassword');
    mockUserRepository.save.mockResolvedValue({} as User);
    mockEventBus.publish.mockResolvedValue();

    const result = await useCase.execute(command);

    expect(result.success).toBe(true);
    expect(mockUserRepository.save).toHaveBeenCalled();
    expect(mockEventBus.publish).toHaveBeenCalled();
  });

  test('should throw error if email already exists', async () => {
    const command = new CreateUserCommand('test@example.com', 'Test User', 'password123');
    
    mockUserRepository.findByEmail.mockResolvedValue({} as User);

    await expect(useCase.execute(command)).rejects.toThrow('Email already exists');
  });
});
```

### **Integration Tests**

```typescript
// tests/integration/UserAPI.test.ts
describe('User API Integration', () => {
  let app: Application;
  let testDb: MongoMemoryServer;

  beforeAll(async () => {
    testDb = await MongoMemoryServer.create();
    const mongoUri = testDb.getUri();
    
    app = createTestApp(mongoUri);
  });

  afterAll(async () => {
    await testDb.stop();
  });

  test('POST /api/v1/users should create user', async () => {
    const userData = {
      email: 'test@example.com',
      name: 'Test User',
      password: 'password123'
    };

    const response = await request(app)
      .post('/api/v1/users')
      .send(userData);

    expect(response.status).toBe(201);
    expect(response.body.success).toBe(true);
    expect(response.body.data.user.id).toBeDefined();
  });

  test('GET /api/v1/users/:id should return user', async () => {
    // Primero crear usuario
    const createResponse = await request(app)
      .post('/api/v1/users')
      .send({
        email: 'get@example.com',
        name: 'Get User',
        password: 'password123'
      });

    const userId = createResponse.body.data.user.id;

    // Luego obtener usuario
    const getResponse = await request(app)
      .get(`/api/v1/users/${userId}`);

    expect(getResponse.status).toBe(200);
    expect(getResponse.body.data.user.email).toBe('get@example.com');
  });
});
```

---

## 📦 Package.json

```json
{
  "name": "enterprise-management-system",
  "version": "1.0.0",
  "description": "Sistema de gestión empresarial con arquitectura avanzada",
  "main": "dist/index.js",
  "scripts": {
    "build": "tsc",
    "start": "node dist/index.js",
    "dev": "nodemon src/index.ts",
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage",
    "test:integration": "jest --config jest.integration.config.js",
    "lint": "eslint src/**/*.ts",
    "lint:fix": "eslint src/**/*.ts --fix",
    "format": "prettier --write src/**/*.ts"
  },
  "dependencies": {
    "express": "^4.18.2",
    "mongoose": "^7.5.0",
    "bcrypt": "^5.1.0",
    "jsonwebtoken": "^9.0.2",
    "joi": "^17.9.2",
    "winston": "^3.10.0",
    "helmet": "^7.0.0",
    "cors": "^2.8.5",
    "express-rate-limit": "^6.10.0",
    "dotenv": "^16.3.1"
  },
  "devDependencies": {
    "@types/express": "^4.17.17",
    "@types/node": "^20.5.0",
    "@types/bcrypt": "^5.0.0",
    "@types/jsonwebtoken": "^9.0.2",
    "@types/jest": "^29.5.4",
    "@types/supertest": "^2.0.12",
    "typescript": "^5.1.6",
    "jest": "^29.6.2",
    "ts-jest": "^29.1.1",
    "supertest": "^6.3.3",
    "mongodb-memory-server": "^8.12.2",
    "nodemon": "^3.0.1",
    "eslint": "^8.47.0",
    "prettier": "^3.0.2"
  }
}
```

---

## 🐳 Docker

### **Dockerfile**

```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY dist ./dist
COPY .env ./

EXPOSE 3000

CMD ["npm", "start"]
```

### **docker-compose.yml**

```yaml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - MONGODB_URI=mongodb://mongo:27017/enterprise
      - REDIS_URI=redis://redis:6379
    depends_on:
      - mongo
      - redis

  mongo:
    image: mongo:6.0
    ports:
      - "27017:27017"
    volumes:
      - mongo_data:/data/db

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

volumes:
  mongo_data:
  redis_data:
```

---

## 🚀 Despliegue

### **Scripts de Despliegue**

```bash
#!/bin/bash
# deploy.sh

echo "🚀 Desplegando Enterprise Management System..."

# Construir aplicación
echo "📦 Construyendo aplicación..."
npm run build

# Construir imagen Docker
echo "🐳 Construyendo imagen Docker..."
docker build -t enterprise-management-system .

# Detener contenedores existentes
echo "🛑 Deteniendo contenedores existentes..."
docker-compose down

# Iniciar nuevos contenedores
echo "▶️ Iniciando contenedores..."
docker-compose up -d

# Verificar salud
echo "🏥 Verificando salud de la aplicación..."
sleep 10
curl -f http://localhost:3000/health || echo "❌ Aplicación no responde"

echo "✅ Despliegue completado!"
```

---

## 📊 Métricas y Monitoreo

### **Health Check Endpoint**

```typescript
// src/infrastructure/express/HealthController.ts
export class HealthController {
  constructor(
    private readonly healthCheckService: HealthCheckService
  ) {}

  async getHealth(req: Request, res: Response): Promise<void> {
    try {
      const health = await this.healthCheckService.checkHealth();
      
      res.status(200).json({
        success: true,
        data: health,
        timestamp: new Date().toISOString()
      });
    } catch (error) {
      res.status(503).json({
        success: false,
        error: 'Health Check Failed',
        message: error.message
      });
    }
  }
}
```

---

## 🎯 Evaluación del Proyecto

### **Criterios de Evaluación**

- ✅ **Clean Architecture**: Separación clara de capas
- ✅ **DDD**: Bounded contexts bien definidos
- ✅ **CQRS**: Separación de comandos y consultas
- ✅ **Event Sourcing**: Auditoría completa de cambios
- ✅ **Testing**: Cobertura > 90%
- ✅ **Documentación**: Código bien documentado
- ✅ **Performance**: Respuesta < 100ms
- ✅ **Seguridad**: Autenticación y autorización
- ✅ **Despliegue**: Contenedores funcionando

### **Puntuación Final**

- **Implementación**: 40/40 puntos
- **Testing**: 25/25 puntos  
- **Documentación**: 15/15 puntos
- **Performance**: 10/10 puntos
- **Despliegue**: 10/10 puntos

**Total: 100/100 puntos** 🏆

---

## 🚀 Próximos Pasos

### **Después de completar el proyecto:**

1. ✅ **Arquitectura Empresarial** dominada
2. ✅ **Patrones Avanzados** implementados
3. ✅ **Testing Integral** completado
4. ✅ **Despliegue** exitoso

### **Próximo módulo:**
- [Módulo 8: DevOps y CI/CD](../senior_2/README.md)

---

*Contenido del Módulo 7: Arquitectura Empresarial*
*Archivo: 09-project-integrator.md*
