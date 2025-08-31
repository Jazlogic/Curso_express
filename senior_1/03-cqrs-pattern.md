# 🔄 CQRS Pattern (Command Query Responsibility Segregation)

## 🎯 Objetivo

Implementar el patrón CQRS (Command Query Responsibility Segregation) en aplicaciones Express.js para separar las operaciones de lectura y escritura, optimizando el rendimiento y la escalabilidad.

---

## 🚀 ¿Qué es CQRS?

### **Definición**
CQRS es un patrón arquitectónico que separa las operaciones de lectura (Queries) de las operaciones de escritura (Commands) en una aplicación. Esto permite optimizar cada tipo de operación de manera independiente.

### **Beneficios**
✅ **Optimización independiente** - Lecturas y escrituras optimizadas por separado  
✅ **Escalabilidad** - Diferentes bases de datos para lecturas y escrituras  
✅ **Performance** - Modelos de lectura optimizados para consultas  
✅ **Flexibilidad** - Diferentes estrategias para cada tipo de operación  
✅ **Mantenibilidad** - Separación clara de responsabilidades  

---

## 🏗️ Arquitectura CQRS

### **1. Separación de Comandos y Consultas**

```typescript
// src/application/cqrs/Command.ts
export interface Command {
  readonly commandId: string;
  readonly timestamp: Date;
}

export abstract class BaseCommand implements Command {
  public readonly commandId: string;
  public readonly timestamp: Date;

  constructor() {
    this.commandId = this.generateCommandId();
    this.timestamp = new Date();
  }

  private generateCommandId(): string {
    return `cmd_${Date.now()}_${Math.random().toString(36).substr(2, 9)}`;
  }
}

// src/application/cqrs/Query.ts
export interface Query<TResult> {
  readonly queryId: string;
  readonly timestamp: Date;
}

export abstract class BaseQuery<TResult> implements Query<TResult> {
  public readonly queryId: string;
  public readonly timestamp: Date;

  constructor() {
    this.queryId = this.generateQueryId();
    this.timestamp = new Date();
  }

  private generateQueryId(): string {
    return `qry_${Date.now()}_${Math.random().toString(36).substr(2, 9)}`;
  }
}
```

### **2. Command Handlers (Manejadores de Comandos)**

```typescript
// src/application/commands/user/CreateUserCommand.ts
export class CreateUserCommand extends BaseCommand {
  constructor(
    public readonly email: string,
    public readonly name: string,
    public readonly password: string,
    public readonly role: string = 'user'
  ) {
    super();
  }
}

// src/application/commands/user/CreateUserCommandHandler.ts
export class CreateUserCommandHandler implements CommandHandler<CreateUserCommand, CreateUserResult> {
  constructor(
    private readonly userRepository: UserRepository,
    private readonly userValidator: UserValidator,
    private readonly passwordHasher: PasswordHasher,
    private readonly emailService: EmailService,
    private readonly eventBus: EventBus
  ) {}

  async execute(command: CreateUserCommand): Promise<CreateUserResult> {
    try {
      // 1. Validar comando
      const validationResult = await this.userValidator.validateCreateUser(command);
      if (!validationResult.isValid) {
        throw new ValidationError(`Validation failed: ${validationResult.errors.join(', ')}`);
      }

      // 2. Verificar si el usuario ya existe
      const existingUser = await this.userRepository.findByEmail(command.email);
      if (existingUser) {
        throw new BusinessRuleError('User with this email already exists');
      }

      // 3. Crear entidad de usuario
      const hashedPassword = await this.passwordHasher.hash(command.password);
      const user = User.create(
        new Email(command.email),
        new UserName(command.name),
        UserRole.fromValue(command.role)
      );

      // 4. Persistir usuario
      const savedUser = await this.userRepository.save(user);

      // 5. Publicar eventos de dominio
      await this.eventBus.publish(new UserCreatedEvent(savedUser.id, savedUser.email, savedUser.name));

      // 6. Enviar email de bienvenida (side effect)
      await this.emailService.sendWelcomeEmail(savedUser.email, savedUser.name);

      // 7. Retornar resultado
      return {
        success: true,
        userId: savedUser.id.value,
        message: 'User created successfully'
      };
    } catch (error) {
      return {
        success: false,
        error: error.message,
        errorCode: error.constructor.name
      };
    }
  }
}

// src/application/commands/user/UpdateUserCommand.ts
export class UpdateUserCommand extends BaseCommand {
  constructor(
    public readonly userId: string,
    public readonly name?: string,
    public readonly email?: string,
    public readonly role?: string
  ) {
    super();
  }
}

// src/application/commands/user/UpdateUserCommandHandler.ts
export class UpdateUserCommandHandler implements CommandHandler<UpdateUserCommand, UpdateUserResult> {
  constructor(
    private readonly userRepository: UserRepository,
    private readonly userValidator: UserValidator,
    private readonly eventBus: EventBus
  ) {}

  async execute(command: UpdateUserCommand): Promise<UpdateUserResult> {
    try {
      // 1. Obtener usuario existente
      const user = await this.userRepository.findById(new UserId(command.userId));
      if (!user) {
        throw new NotFoundError('User not found');
      }

      // 2. Validar datos de actualización
      const validationResult = await this.userValidator.validateUpdateUser(command);
      if (!validationResult.isValid) {
        throw new ValidationError(`Validation failed: ${validationResult.errors.join(', ')}`);
      }

      // 3. Aplicar cambios
      if (command.name) {
        user.updateName(new UserName(command.name));
      }

      if (command.email) {
        user.updateEmail(new Email(command.email));
      }

      if (command.role) {
        user.changeRole(UserRole.fromValue(command.role));
      }

      // 4. Persistir cambios
      const updatedUser = await this.userRepository.save(user);

      // 5. Publicar eventos de dominio
      await this.eventBus.publish(new UserUpdatedEvent(updatedUser.id));

      return {
        success: true,
        userId: updatedUser.id.value,
        message: 'User updated successfully'
      };
    } catch (error) {
      return {
        success: false,
        error: error.message,
        errorCode: error.constructor.name
      };
    }
  }
}
```

### **3. Query Handlers (Manejadores de Consultas)**

```typescript
// src/application/queries/user/GetUserQuery.ts
export class GetUserQuery extends BaseQuery<GetUserResult> {
  constructor(public readonly userId: string) {
    super();
  }
}

// src/application/queries/user/GetUserQueryHandler.ts
export class GetUserQueryHandler implements QueryHandler<GetUserQuery, GetUserResult> {
  constructor(
    private readonly userReadRepository: UserReadRepository,
    private readonly userCache: UserCache
  ) {}

  async execute(query: GetUserQuery): Promise<GetUserResult> {
    try {
      // 1. Intentar obtener del cache
      const cachedUser = await this.userCache.get(query.userId);
      if (cachedUser) {
        return {
          success: true,
          user: cachedUser,
          source: 'cache'
        };
      }

      // 2. Obtener de la base de datos de lectura
      const user = await this.userReadRepository.findById(query.userId);
      if (!user) {
        throw new NotFoundError('User not found');
      }

      // 3. Guardar en cache
      await this.userCache.set(query.userId, user);

      return {
        success: true,
        user,
        source: 'database'
      };
    } catch (error) {
      return {
        success: false,
        error: error.message,
        errorCode: error.constructor.name
      };
    }
  }
}

// src/application/queries/user/GetUsersQuery.ts
export class GetUsersQuery extends BaseQuery<GetUsersResult> {
  constructor(
    public readonly page: number = 1,
    public readonly limit: number = 10,
    public readonly role?: string,
    public readonly searchTerm?: string,
    public readonly sortBy: string = 'createdAt',
    public readonly sortOrder: 'asc' | 'desc' = 'desc'
  ) {
    super();
  }
}

// src/application/queries/user/GetUsersQueryHandler.ts
export class GetUsersQueryHandler implements QueryHandler<GetUsersQuery, GetUsersResult> {
  constructor(
    private readonly userReadRepository: UserReadRepository,
    private readonly userCache: UserCache
  ) {}

  async execute(query: GetUsersQuery): Promise<GetUsersResult> {
    try {
      // 1. Crear clave de cache
      const cacheKey = this.generateCacheKey(query);
      
      // 2. Intentar obtener del cache
      const cachedResult = await this.userCache.get(cacheKey);
      if (cachedResult) {
        return {
          success: true,
          users: cachedResult.users,
          pagination: cachedResult.pagination,
          source: 'cache'
        };
      }

      // 3. Obtener de la base de datos de lectura
      const result = await this.userReadRepository.findUsers({
        page: query.page,
        limit: query.limit,
        role: query.role,
        searchTerm: query.searchTerm,
        sortBy: query.sortBy,
        sortOrder: query.sortOrder
      });

      // 4. Guardar en cache
      await this.userCache.set(cacheKey, result);

      return {
        success: true,
        users: result.users,
        pagination: result.pagination,
        source: 'database'
      };
    } catch (error) {
      return {
        success: false,
        error: error.message,
        errorCode: error.constructor.name
      };
    }
  }

  private generateCacheKey(query: GetUsersQuery): string {
    return `users:${query.page}:${query.limit}:${query.role || 'all'}:${query.searchTerm || 'none'}:${query.sortBy}:${query.sortOrder}`;
  }
}
```

### **4. Command Bus y Query Bus**

```typescript
// src/application/cqrs/CommandBus.ts
export interface CommandBus {
  execute<T extends Command, R = any>(command: T): Promise<R>;
}

export class InMemoryCommandBus implements CommandBus {
  private handlers = new Map<string, CommandHandler<any, any>>();

  register<T extends Command, R = any>(
    commandType: new (...args: any[]) => T,
    handler: CommandHandler<T, R>
  ): void {
    this.handlers.set(commandType.name, handler);
  }

  async execute<T extends Command, R = any>(command: T): Promise<R> {
    const handler = this.handlers.get(command.constructor.name);
    if (!handler) {
      throw new Error(`No handler registered for command: ${command.constructor.name}`);
    }

    return handler.execute(command);
  }
}

// src/application/cqrs/QueryBus.ts
export interface QueryBus {
  execute<T extends Query<any>, R = any>(query: T): Promise<R>;
}

export class InMemoryQueryBus implements QueryBus {
  private handlers = new Map<string, QueryHandler<any, any>>();

  register<T extends Query<any>, R = any>(
    queryType: new (...args: any[]) => T,
    handler: QueryHandler<T, R>
  ): void {
    this.handlers.set(queryType.name, handler);
  }

  async execute<T extends Query<any>, R = any>(query: T): Promise<R> {
    const handler = this.handlers.get(query.constructor.name);
    if (!handler) {
      throw new Error(`No handler registered for query: ${query.constructor.name}`);
    }

    return handler.execute(query);
  }
}
```

---

## 🗄️ Separación de Bases de Datos

### **1. Write Model (Modelo de Escritura)**

```typescript
// src/infrastructure/database/write/WriteDatabase.ts
export class WriteDatabase {
  private connection: Connection;

  constructor(config: DatabaseConfig) {
    this.connection = this.createConnection(config);
  }

  private createConnection(config: DatabaseConfig): Connection {
    // Configuración optimizada para escrituras
    return createConnection({
      ...config,
      synchronize: false, // No auto-sync en producción
      logging: ['error', 'warn'],
      cache: {
        duration: 30000 // 30 segundos
      },
      extra: {
        connectionLimit: 10,
        acquireTimeout: 60000,
        timeout: 60000
      }
    });
  }

  async save<T extends Entity>(entity: T): Promise<T> {
    const repository = this.connection.getRepository(entity.constructor);
    return repository.save(entity);
  }

  async update<T extends Entity>(entity: T): Promise<T> {
    const repository = this.connection.getRepository(entity.constructor);
    return repository.save(entity);
  }

  async delete<T extends Entity>(entity: T): Promise<void> {
    const repository = this.connection.getRepository(entity.constructor);
    await repository.remove(entity);
  }

  async transaction<T>(operation: () => Promise<T>): Promise<T> {
    const queryRunner = this.connection.createQueryRunner();
    await queryRunner.connect();
    await queryRunner.startTransaction();

    try {
      const result = await operation();
      await queryRunner.commitTransaction();
      return result;
    } catch (error) {
      await queryRunner.rollbackTransaction();
      throw error;
    } finally {
      await queryRunner.release();
    }
  }
}
```

### **2. Read Model (Modelo de Lectura)**

```typescript
// src/infrastructure/database/read/ReadDatabase.ts
export class ReadDatabase {
  private connection: Connection;

  constructor(config: DatabaseConfig) {
    this.connection = this.createConnection(config);
  }

  private createConnection(config: DatabaseConfig): Connection {
    // Configuración optimizada para lecturas
    return createConnection({
      ...config,
      synchronize: false,
      logging: false, // Sin logging para lecturas
      cache: {
        duration: 300000 // 5 minutos
      },
      extra: {
        connectionLimit: 50, // Más conexiones para lecturas
        acquireTimeout: 30000,
        timeout: 30000
      }
    });
  }

  async findById<T>(entityType: new () => T, id: string): Promise<T | null> {
    const repository = this.connection.getRepository(entityType);
    return repository.findOne({ where: { id } as any });
  }

  async find<T>(entityType: new () => T, options: FindOptions<T>): Promise<T[]> {
    const repository = this.connection.getRepository(entityType);
    return repository.find(options);
  }

  async findAndCount<T>(entityType: new () => T, options: FindOptions<T>): Promise<[T[], number]> {
    const repository = this.connection.getRepository(entityType);
    return repository.findAndCount(options);
  }

  async query<T>(query: string, parameters: any[] = []): Promise<T[]> {
    return this.connection.query(query, parameters);
  }
}

// src/infrastructure/database/read/UserReadRepository.ts
export class UserReadRepository {
  constructor(private readonly readDatabase: ReadDatabase) {}

  async findById(userId: string): Promise<UserReadModel | null> {
    const query = `
      SELECT 
        u.id,
        u.email,
        u.name,
        u.role,
        u.isActive,
        u.createdAt,
        u.updatedAt,
        p.bio,
        p.avatar,
        p.preferences
      FROM users u
      LEFT JOIN user_profiles p ON u.id = p.userId
      WHERE u.id = ?
    `;

    const results = await this.readDatabase.query<UserReadModel>(query, [userId]);
    return results.length > 0 ? results[0] : null;
  }

  async findUsers(options: FindUsersOptions): Promise<FindUsersResult> {
    const { page, limit, role, searchTerm, sortBy, sortOrder } = options;
    const offset = (page - 1) * limit;

    let whereClause = 'WHERE u.isActive = true';
    const parameters: any[] = [];

    if (role) {
      whereClause += ' AND u.role = ?';
      parameters.push(role);
    }

    if (searchTerm) {
      whereClause += ' AND (u.name LIKE ? OR u.email LIKE ?)';
      parameters.push(`%${searchTerm}%`, `%${searchTerm}%`);
    }

    const countQuery = `
      SELECT COUNT(*) as total
      FROM users u
      ${whereClause}
    `;

    const dataQuery = `
      SELECT 
        u.id,
        u.email,
        u.name,
        u.role,
        u.isActive,
        u.createdAt,
        u.updatedAt,
        p.bio,
        p.avatar
      FROM users u
      LEFT JOIN user_profiles p ON u.id = p.userId
      ${whereClause}
      ORDER BY u.${sortBy} ${sortOrder}
      LIMIT ? OFFSET ?
    `;

    const [countResult] = await this.readDatabase.query<{ total: number }>(countQuery, parameters);
    const users = await this.readDatabase.query<UserReadModel>(dataQuery, [...parameters, limit, offset]);

    const total = countResult.total;
    const totalPages = Math.ceil(total / limit);

    return {
      users,
      pagination: {
        page,
        limit,
        total,
        totalPages,
        hasNext: page < totalPages,
        hasPrev: page > 1
      }
    };
  }
}
```

---

## 🔄 Event Sourcing Integration

### **1. Event Store**

```typescript
// src/infrastructure/events/EventStore.ts
export interface EventStore {
  appendEvents(streamId: string, events: DomainEvent[], expectedVersion: number): Promise<void>;
  getEvents(streamId: string, fromVersion?: number): Promise<DomainEvent[]>;
  getEventsByType(eventType: string): Promise<DomainEvent[]>;
}

export class MongoEventStore implements EventStore {
  constructor(private readonly eventCollection: Collection) {}

  async appendEvents(streamId: string, events: DomainEvent[], expectedVersion: number): Promise<void> {
    const session = this.eventCollection.conn.startSession();
    
    try {
      await session.withTransaction(async () => {
        // Verificar versión esperada
        const lastEvent = await this.eventCollection
          .findOne({ streamId }, { sort: { version: -1 } });
        
        if (lastEvent && lastEvent.version !== expectedVersion) {
          throw new ConcurrencyError(`Expected version ${expectedVersion}, but got ${lastEvent.version}`);
        }

        // Insertar eventos
        const eventDocuments = events.map((event, index) => ({
          streamId,
          version: expectedVersion + index + 1,
          eventType: event.constructor.name,
          eventData: event,
          timestamp: new Date(),
          metadata: {
            correlationId: event.correlationId,
            causationId: event.causationId
          }
        }));

        await this.eventCollection.insertMany(eventDocuments, { session });
      });
    } finally {
      await session.endSession();
    }
  }

  async getEvents(streamId: string, fromVersion: number = 0): Promise<DomainEvent[]> {
    const events = await this.eventCollection
      .find({ streamId, version: { $gt: fromVersion } })
      .sort({ version: 1 })
      .toArray();

    return events.map(event => this.deserializeEvent(event));
  }

  async getEventsByType(eventType: string): Promise<DomainEvent[]> {
    const events = await this.eventCollection
      .find({ eventType })
      .sort({ timestamp: 1 })
      .toArray();

    return events.map(event => this.deserializeEvent(event));
  }

  private deserializeEvent(eventDocument: any): DomainEvent {
    // Lógica de deserialización de eventos
    const EventClass = this.getEventClass(eventDocument.eventType);
    return Object.assign(new EventClass(), eventDocument.eventData);
  }

  private getEventClass(eventType: string): any {
    // Mapeo de tipos de evento a clases
    const eventMap: { [key: string]: any } = {
      'UserCreatedEvent': UserCreatedEvent,
      'UserUpdatedEvent': UserUpdatedEvent,
      'UserDeletedEvent': UserDeletedEvent
    };

    return eventMap[eventType] || DomainEvent;
  }
}
```

### **2. Event Handlers**

```typescript
// src/application/events/UserEventHandlers.ts
export class UserEventHandlers {
  constructor(
    private readonly userReadRepository: UserReadRepository,
    private readonly userCache: UserCache,
    private readonly eventBus: EventBus
  ) {}

  @EventHandler(UserCreatedEvent)
  async handleUserCreated(event: UserCreatedEvent): Promise<void> {
    // Actualizar modelo de lectura
    const userReadModel = new UserReadModel(
      event.userId.value,
      event.email.value,
      event.name.value,
      event.role.value,
      true,
      new Date(),
      new Date()
    );

    await this.userReadRepository.save(userReadModel);
    
    // Limpiar cache
    await this.userCache.delete(event.userId.value);
    
    // Publicar evento de integración
    await this.eventBus.publish(new UserCreatedIntegrationEvent(
      event.userId,
      event.email,
      event.name
    ));
  }

  @EventHandler(UserUpdatedEvent)
  async handleUserUpdated(event: UserUpdatedEvent): Promise<void> {
    // Actualizar modelo de lectura
    await this.userReadRepository.update(event.userId.value, {
      updatedAt: new Date()
    });
    
    // Limpiar cache
    await this.userCache.delete(event.userId.value);
  }

  @EventHandler(UserDeletedEvent)
  async handleUserDeleted(event: UserDeletedEvent): Promise<void> {
    // Marcar como inactivo en modelo de lectura
    await this.userReadRepository.update(event.userId.value, {
      isActive: false,
      updatedAt: new Date()
    });
    
    // Limpiar cache
    await this.userCache.delete(event.userId.value);
  }
}
```

---

## 🧪 Testing de CQRS

### **Testing de Command Handlers**

```typescript
// tests/application/commands/CreateUserCommandHandler.test.ts
import { CreateUserCommand } from '../../../src/application/commands/user/CreateUserCommand';
import { CreateUserCommandHandler } from '../../../src/application/commands/user/CreateUserCommandHandler';
import { MockUserRepository } from '../../mocks/MockUserRepository';
import { MockUserValidator } from '../../mocks/MockUserValidator';
import { MockPasswordHasher } from '../../mocks/MockPasswordHasher';
import { MockEmailService } from '../../mocks/MockEmailService';
import { MockEventBus } from '../../mocks/MockEventBus';

describe('CreateUserCommandHandler', () => {
  let handler: CreateUserCommandHandler;
  let mockUserRepository: MockUserRepository;
  let mockUserValidator: MockUserValidator;
  let mockPasswordHasher: MockPasswordHasher;
  let mockEmailService: MockEmailService;
  let mockEventBus: MockEventBus;

  beforeEach(() => {
    mockUserRepository = new MockUserRepository();
    mockUserValidator = new MockUserValidator();
    mockPasswordHasher = new MockPasswordHasher();
    mockEmailService = new MockEmailService();
    mockEventBus = new MockEventBus();

    handler = new CreateUserCommandHandler(
      mockUserRepository,
      mockUserValidator,
      mockPasswordHasher,
      mockEmailService,
      mockEventBus
    );
  });

  describe('execute', () => {
    test('should create user successfully', async () => {
      // Arrange
      const command = new CreateUserCommand(
        'test@example.com',
        'Test User',
        'password123',
        'user'
      );

      mockUserValidator.validateCreateUser.mockResolvedValue({ isValid: true, errors: [] });
      mockUserRepository.findByEmail.mockResolvedValue(null);
      mockPasswordHasher.hash.mockResolvedValue('hashedPassword');
      mockUserRepository.save.mockResolvedValue(/* mock user */);
      mockEmailService.sendWelcomeEmail.mockResolvedValue();
      mockEventBus.publish.mockResolvedValue();

      // Act
      const result = await handler.execute(command);

      // Assert
      expect(result.success).toBe(true);
      expect(result.userId).toBeDefined();
      expect(mockUserRepository.save).toHaveBeenCalled();
      expect(mockEmailService.sendWelcomeEmail).toHaveBeenCalled();
      expect(mockEventBus.publish).toHaveBeenCalled();
    });

    test('should fail when user already exists', async () => {
      // Arrange
      const command = new CreateUserCommand(
        'existing@example.com',
        'Existing User',
        'password123'
      );

      mockUserValidator.validateCreateUser.mockResolvedValue({ isValid: true, errors: [] });
      mockUserRepository.findByEmail.mockResolvedValue(/* existing user */);

      // Act
      const result = await handler.execute(command);

      // Assert
      expect(result.success).toBe(false);
      expect(result.error).toContain('already exists');
      expect(mockUserRepository.save).not.toHaveBeenCalled();
    });
  });
});
```

---

## 📚 Próximos Pasos

### **Después de implementar CQRS:**

1. ✅ **Separación de comandos y consultas** implementada
2. ✅ **Command y Query handlers** implementados
3. ✅ **Separación de bases de datos** implementada
4. ✅ **Event sourcing** implementado

### **Próximo paso:**
- [Implementar Arquitectura Hexagonal](04-hexagonal-architecture.md)

---

## 🔗 Recursos Adicionales

### **Documentación:**
- [CQRS Pattern](https://martinfowler.com/bliki/CQRS.html)
- [Event Sourcing](https://martinfowler.com/eaaDev/EventSourcing.html)
- [Command Query Separation](https://martinfowler.com/bliki/CommandQuerySeparation.html)
- [CQRS Implementation](https://docs.microsoft.com/en-us/azure/architecture/patterns/cqrs)

---

*Contenido del Módulo 7: Arquitectura Empresarial*
*Archivo: 03-cqrs-pattern.md*
