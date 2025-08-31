# 🏢 Patrones Empresariales Avanzados

## 🎯 Objetivo

Implementar patrones empresariales avanzados en aplicaciones Express.js para crear sistemas robustos, mantenibles y escalables que cumplan con los estándares empresariales.

---

## 🚀 ¿Qué son los Patrones Empresariales?

### **Definición**
Los patrones empresariales son soluciones probadas y reutilizables para problemas comunes en el desarrollo de software empresarial. Estos patrones proporcionan una estructura organizada y mantenible para aplicaciones complejas.

### **Beneficios**
✅ **Mantenibilidad** - Código organizado y fácil de mantener  
✅ **Escalabilidad** - Arquitectura que crece con el negocio  
✅ **Testabilidad** - Fácil testing de componentes individuales  
✅ **Reutilización** - Patrones que se pueden aplicar en múltiples proyectos  
✅ **Estándares** - Cumplimiento de mejores prácticas empresariales  

---

## 🏗️ Patrones Empresariales Fundamentales

### **1. Repository Pattern (Patrón Repositorio)**

```typescript
// src/domain/repositories/Repository.ts
export interface Repository<T, TId> {
  findById(id: TId): Promise<T | null>;
  findAll(): Promise<T[]>;
  save(entity: T): Promise<T>;
  update(id: TId, entity: Partial<T>): Promise<T>;
  delete(id: TId): Promise<void>;
  exists(id: TId): Promise<boolean>;
  count(): Promise<number>;
}

export interface QueryRepository<T, TId> extends Repository<T, TId> {
  findByCriteria(criteria: QueryCriteria): Promise<T[]>;
  findBySpecification(specification: Specification<T>): Promise<T[]>;
  findPaged(page: number, limit: number, criteria?: QueryCriteria): Promise<PagedResult<T>>;
  findOneByCriteria(criteria: QueryCriteria): Promise<T | null>;
}

// src/infrastructure/repositories/BaseRepository.ts
export abstract class BaseRepository<T, TId> implements Repository<T, TId> {
  protected abstract model: any;
  protected abstract logger: Logger;

  async findById(id: TId): Promise<T | null> {
    try {
      const result = await this.model.findById(id);
      return result ? this.mapToDomain(result) : null;
    } catch (error) {
      this.logger.error('Failed to find entity by id', { id, error: error.message });
      throw new RepositoryError('Failed to find entity');
    }
  }

  async findAll(): Promise<T[]> {
    try {
      const results = await this.model.find();
      return results.map(result => this.mapToDomain(result));
    } catch (error) {
      this.logger.error('Failed to find all entities', { error: error.message });
      throw new RepositoryError('Failed to find entities');
    }
  }

  async save(entity: T): Promise<T> {
    try {
      const data = this.mapToPersistence(entity);
      const result = await this.model.create(data);
      return this.mapToDomain(result);
    } catch (error) {
      this.logger.error('Failed to save entity', { error: error.message });
      throw new RepositoryError('Failed to save entity');
    }
  }

  async update(id: TId, entity: Partial<T>): Promise<T> {
    try {
      const data = this.mapToPersistence(entity);
      const result = await this.model.findByIdAndUpdate(id, data, { new: true });
      if (!result) {
        throw new EntityNotFoundError('Entity not found');
      }
      return this.mapToDomain(result);
    } catch (error) {
      this.logger.error('Failed to update entity', { id, error: error.message });
      throw new RepositoryError('Failed to update entity');
    }
  }

  async delete(id: TId): Promise<void> {
    try {
      const result = await this.model.findByIdAndDelete(id);
      if (!result) {
        throw new EntityNotFoundError('Entity not found');
      }
    } catch (error) {
      this.logger.error('Failed to delete entity', { id, error: error.message });
      throw new RepositoryError('Failed to delete entity');
    }
  }

  async exists(id: TId): Promise<boolean> {
    try {
      const result = await this.model.exists({ _id: id });
      return !!result;
    } catch (error) {
      this.logger.error('Failed to check entity existence', { id, error: error.message });
      throw new RepositoryError('Failed to check entity existence');
    }
  }

  async count(): Promise<number> {
    try {
      return await this.model.countDocuments();
    } catch (error) {
      this.logger.error('Failed to count entities', { error: error.message });
      throw new RepositoryError('Failed to count entities');
    }
  }

  protected abstract mapToDomain(data: any): T;
  protected abstract mapToPersistence(entity: T | Partial<T>): any;
}

// src/infrastructure/repositories/UserRepository.ts
export class UserRepository extends BaseRepository<User, UserId> implements QueryRepository<User, UserId> {
  constructor(
    protected readonly userModel: Model<IUserDocument>,
    protected readonly logger: Logger
  ) {
    super();
  }

  async findByCriteria(criteria: QueryCriteria): Promise<User[]> {
    try {
      const query = this.buildQuery(criteria);
      const results = await this.userModel.find(query);
      return results.map(result => this.mapToDomain(result));
    } catch (error) {
      this.logger.error('Failed to find users by criteria', { criteria, error: error.message });
      throw new RepositoryError('Failed to find users by criteria');
    }
  }

  async findBySpecification(specification: Specification<User>): Promise<User[]> {
    try {
      const query = specification.toQuery();
      const results = await this.userModel.find(query);
      return results.map(result => this.mapToDomain(result));
    } catch (error) {
      this.logger.error('Failed to find users by specification', { error: error.message });
      throw new RepositoryError('Failed to find users by specification');
    }
  }

  async findPaged(page: number, limit: number, criteria?: QueryCriteria): Promise<PagedResult<User>> {
    try {
      const query = criteria ? this.buildQuery(criteria) : {};
      const skip = (page - 1) * limit;
      
      const [results, total] = await Promise.all([
        this.userModel.find(query).skip(skip).limit(limit),
        this.userModel.countDocuments(query)
      ]);

      const users = results.map(result => this.mapToDomain(result));
      const totalPages = Math.ceil(total / limit);

      return {
        data: users,
        pagination: {
          page,
          limit,
          total,
          totalPages,
          hasNext: page < totalPages,
          hasPrev: page > 1
        }
      };
    } catch (error) {
      this.logger.error('Failed to find paged users', { page, limit, criteria, error: error.message });
      throw new RepositoryError('Failed to find paged users');
    }
  }

  async findOneByCriteria(criteria: QueryCriteria): Promise<User | null> {
    try {
      const query = this.buildQuery(criteria);
      const result = await this.userModel.findOne(query);
      return result ? this.mapToDomain(result) : null;
    } catch (error) {
      this.logger.error('Failed to find user by criteria', { criteria, error: error.message });
      throw new RepositoryError('Failed to find user by criteria');
    }
  }

  protected mapToDomain(document: IUserDocument): User {
    return User.reconstruct(
      new UserId(document._id.toString()),
      new Email(document.email),
      new UserName(document.name),
      UserRole.fromValue(document.role),
      document.passwordHash,
      document.isActive,
      document.createdAt,
      document.updatedAt
    );
  }

  protected mapToPersistence(entity: User | Partial<User>): any {
    if (entity instanceof User) {
      return {
        email: entity.getEmail().value,
        name: entity.getName().value,
        role: entity.getRole().value,
        passwordHash: entity.passwordHash,
        isActive: entity.isUserActive(),
        createdAt: entity.getCreatedAt(),
        updatedAt: entity.getUpdatedAt()
      };
    }

    // Para actualizaciones parciales
    const data: any = {};
    if (entity.email) data.email = entity.email.value;
    if (entity.name) data.name = entity.name.value;
    if (entity.role) data.role = entity.role.value;
    if (entity.isActive !== undefined) data.isActive = entity.isActive;
    if (entity.updatedAt) data.updatedAt = entity.updatedAt;

    return data;
  }

  private buildQuery(criteria: QueryCriteria): any {
    const query: any = {};

    if (criteria.email) {
      query.email = { $regex: criteria.email, $options: 'i' };
    }

    if (criteria.name) {
      query.name = { $regex: criteria.name, $options: 'i' };
    }

    if (criteria.role) {
      query.role = criteria.role;
    }

    if (criteria.isActive !== undefined) {
      query.isActive = criteria.isActive;
    }

    if (criteria.createdAfter) {
      query.createdAt = { $gte: criteria.createdAfter };
    }

    if (criteria.createdBefore) {
      if (query.createdAt) {
        query.createdAt.$lte = criteria.createdBefore;
      } else {
        query.createdAt = { $lte: criteria.createdBefore };
      }
    }

    return query;
  }
}
```

### **2. Unit of Work Pattern (Patrón Unidad de Trabajo)**

```typescript
// src/infrastructure/unit-of-work/UnitOfWork.ts
export interface UnitOfWork {
  beginTransaction(): Promise<void>;
  commit(): Promise<void>;
  rollback(): Promise<void>;
  isActive(): boolean;
  getUserRepository(): UserRepository;
  getOrderRepository(): OrderRepository;
  getProductRepository(): ProductRepository;
}

// src/infrastructure/unit-of-work/MongoUnitOfWork.ts
export class MongoUnitOfWork implements UnitOfWork {
  private session: ClientSession | null = null;
  private repositories = new Map<string, any>();

  constructor(
    private readonly connection: Connection,
    private readonly logger: Logger
  ) {}

  async beginTransaction(): Promise<void> {
    try {
      this.session = await this.connection.startSession();
      await this.session.startTransaction();
      
      this.logger.info('Transaction started');
    } catch (error) {
      this.logger.error('Failed to start transaction', { error: error.message });
      throw new TransactionError('Failed to start transaction');
    }
  }

  async commit(): Promise<void> {
    if (!this.session) {
      throw new TransactionError('No active transaction');
    }

    try {
      await this.session.commitTransaction();
      this.logger.info('Transaction committed successfully');
    } catch (error) {
      this.logger.error('Failed to commit transaction', { error: error.message });
      throw new TransactionError('Failed to commit transaction');
    } finally {
      await this.session.endSession();
      this.session = null;
      this.repositories.clear();
    }
  }

  async rollback(): Promise<void> {
    if (!this.session) {
      throw new TransactionError('No active transaction');
    }

    try {
      await this.session.abortTransaction();
      this.logger.info('Transaction rolled back successfully');
    } catch (error) {
      this.logger.error('Failed to rollback transaction', { error: error.message });
      throw new TransactionError('Failed to rollback transaction');
    } finally {
      await this.session.endSession();
      this.session = null;
      this.repositories.clear();
    }
  }

  isActive(): boolean {
    return this.session !== null;
  }

  getUserRepository(): UserRepository {
    if (!this.repositories.has('user')) {
      const repository = new UserRepository(UserModel, this.logger);
      this.repositories.set('user', repository);
    }
    return this.repositories.get('user');
  }

  getOrderRepository(): OrderRepository {
    if (!this.repositories.has('order')) {
      const repository = new OrderRepository(OrderModel, this.logger);
      this.repositories.set('order', repository);
    }
    return this.repositories.get('order');
  }

  getProductRepository(): ProductRepository {
    if (!this.repositories.has('product')) {
      const repository = new ProductRepository(ProductModel, this.logger);
      this.repositories.set('product', repository);
    }
    return this.repositories.get('product');
  }

  getSession(): ClientSession | null {
    return this.session;
  }
}

// src/application/services/OrderService.ts
export class OrderService {
  constructor(
    private readonly unitOfWorkFactory: () => UnitOfWork,
    private readonly logger: Logger
  ) {}

  async createOrder(orderData: CreateOrderData): Promise<Order> {
    const unitOfWork = this.unitOfWorkFactory();
    
    try {
      await unitOfWork.beginTransaction();

      // 1. Validar usuario
      const userRepository = unitOfWork.getUserRepository();
      const user = await userRepository.findById(orderData.userId);
      if (!user || !user.isUserActive()) {
        throw new ValidationError('Invalid or inactive user');
      }

      // 2. Validar productos y verificar inventario
      const productRepository = unitOfWork.getProductRepository();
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

      const orderRepository = unitOfWork.getOrderRepository();
      const savedOrder = await orderRepository.save(order);

      // 4. Commit transacción
      await unitOfWork.commit();

      this.logger.info('Order created successfully', {
        orderId: savedOrder.getId().value,
        userId: orderData.userId,
        total: total
      });

      return savedOrder;

    } catch (error) {
      // Rollback en caso de error
      if (unitOfWork.isActive()) {
        await unitOfWork.rollback();
      }

      this.logger.error('Failed to create order', {
        userId: orderData.userId,
        error: error.message
      });

      throw error;
    }
  }
}
```

### **3. Specification Pattern (Patrón Especificación)**

```typescript
// src/domain/specifications/Specification.ts
export interface Specification<T> {
  isSatisfiedBy(entity: T): boolean;
  and(other: Specification<T>): Specification<T>;
  or(other: Specification<T>): Specification<T>;
  not(): Specification<T>;
  toQuery(): any;
}

export abstract class BaseSpecification<T> implements Specification<T> {
  abstract isSatisfiedBy(entity: T): boolean;
  abstract toQuery(): any;

  and(other: Specification<T>): Specification<T> {
    return new AndSpecification(this, other);
  }

  or(other: Specification<T>): Specification<T> {
    return new OrSpecification(this, other);
  }

  not(): Specification<T> {
    return new NotSpecification(this);
  }
}

// src/domain/specifications/UserSpecifications.ts
export class ActiveUserSpecification extends BaseSpecification<User> {
  isSatisfiedBy(user: User): boolean {
    return user.isUserActive();
  }

  toQuery(): any {
    return { isActive: true };
  }
}

export class UserRoleSpecification extends BaseSpecification<User> {
  constructor(private readonly role: UserRole) {
    super();
  }

  isSatisfiedBy(user: User): boolean {
    return user.getRole().equals(this.role);
  }

  toQuery(): any {
    return { role: this.role.value };
  }
}

export class UserEmailSpecification extends BaseSpecification<User> {
  constructor(private readonly emailPattern: string) {
    super();
  }

  isSatisfiedBy(user: User): boolean {
    return user.getEmail().value.toLowerCase().includes(this.emailPattern.toLowerCase());
  }

  toQuery(): any {
    return { email: { $regex: this.emailPattern, $options: 'i' } };
  }
}

export class UserCreatedAfterSpecification extends BaseSpecification<User> {
  constructor(private readonly date: Date) {
    super();
  }

  isSatisfiedBy(user: User): boolean {
    return user.getCreatedAt() >= this.date;
  }

  toQuery(): any {
    return { createdAt: { $gte: this.date } };
  }
}

// src/domain/specifications/CompositeSpecifications.ts
export class AndSpecification<T> extends BaseSpecification<T> {
  constructor(
    private readonly left: Specification<T>,
    private readonly right: Specification<T>
  ) {
    super();
  }

  isSatisfiedBy(entity: T): boolean {
    return this.left.isSatisfiedBy(entity) && this.right.isSatisfiedBy(entity);
  }

  toQuery(): any {
    return { $and: [this.left.toQuery(), this.right.toQuery()] };
  }
}

export class OrSpecification<T> extends BaseSpecification<T> {
  constructor(
    private readonly left: Specification<T>,
    private readonly right: Specification<T>
  ) {
    super();
  }

  isSatisfiedBy(entity: T): boolean {
    return this.left.isSatisfiedBy(entity) || this.right.isSatisfiedBy(entity);
  }

  toQuery(): any {
    return { $or: [this.left.toQuery(), this.right.toQuery()] };
  }
}

export class NotSpecification<T> extends BaseSpecification<T> {
  constructor(private readonly specification: Specification<T>) {
    super();
  }

  isSatisfiedBy(entity: T): boolean {
    return !this.specification.isSatisfiedBy(entity);
  }

  toQuery(): any {
    return { $not: this.specification.toQuery() };
  }
}

// src/application/services/UserQueryService.ts
export class UserQueryService {
  constructor(
    private readonly userRepository: UserRepository,
    private readonly logger: Logger
  ) {}

  async findActiveAdmins(): Promise<User[]> {
    const specification = new ActiveUserSpecification()
      .and(new UserRoleSpecification(UserRole.ADMIN));

    return this.userRepository.findBySpecification(specification);
  }

  async findUsersByEmailPattern(emailPattern: string): Promise<User[]> {
    const specification = new UserEmailSpecification(emailPattern);
    return this.userRepository.findBySpecification(specification);
  }

  async findRecentUsers(days: number): Promise<User[]> {
    const cutoffDate = new Date();
    cutoffDate.setDate(cutoffDate.getDate() - days);

    const specification = new UserCreatedAfterSpecification(cutoffDate);
    return this.userRepository.findBySpecification(specification);
  }

  async findUsersByComplexCriteria(criteria: ComplexUserCriteria): Promise<User[]> {
    let specification = new ActiveUserSpecification();

    if (criteria.role) {
      specification = specification.and(new UserRoleSpecification(criteria.role));
    }

    if (criteria.emailPattern) {
      specification = specification.and(new UserEmailSpecification(criteria.emailPattern));
    }

    if (criteria.createdAfter) {
      specification = specification.and(new UserCreatedAfterSpecification(criteria.createdAfter));
    }

    if (criteria.excludeInactive) {
      specification = specification.and(new ActiveUserSpecification());
    }

    return this.userRepository.findBySpecification(specification);
  }
}
```

### **4. Factory Pattern (Patrón Fábrica)**

```typescript
// src/domain/factories/Factory.ts
export interface Factory<T, TParams> {
  create(params: TParams): T;
}

// src/domain/factories/UserFactory.ts
export class UserFactory implements Factory<User, CreateUserParams> {
  create(params: CreateUserParams): User {
    // Validaciones de negocio
    if (!params.email || !params.name || !params.password) {
      throw new ValidationError('Email, name and password are required');
    }

    if (params.password.length < 8) {
      throw new ValidationError('Password must be at least 8 characters long');
    }

    // Crear value objects
    const email = new Email(params.email);
    const name = new UserName(params.name);
    const role = params.role ? UserRole.fromValue(params.role) : UserRole.USER;

    // Crear usuario
    return User.create(email, name, role);
  }

  createAdmin(params: CreateAdminUserParams): User {
    const user = this.create(params);
    user.changeRole(UserRole.ADMIN, 'system');
    return user;
  }

  createModerator(params: CreateModeratorUserParams): User {
    const user = this.create(params);
    user.changeRole(UserRole.MODERATOR, 'system');
    return user;
  }

  createFromExternalProvider(params: CreateExternalUserParams): User {
    const email = new Email(params.email);
    const name = new UserName(params.name);
    const role = UserRole.USER;

    const user = User.create(email, name, role);
    user.markAsExternalProvider(params.provider, params.externalId);
    
    return user;
  }
}

// src/domain/factories/OrderFactory.ts
export class OrderFactory implements Factory<Order, CreateOrderParams> {
  constructor(
    private readonly userRepository: UserRepository,
    private readonly productRepository: ProductRepository
  ) {}

  async create(params: CreateOrderParams): Promise<Order> {
    // Validar usuario
    const user = await this.userRepository.findById(params.userId);
    if (!user || !user.isUserActive()) {
      throw new ValidationError('Invalid or inactive user');
    }

    // Validar productos
    const orderItems: OrderItem[] = [];
    let total = 0;

    for (const itemData of params.items) {
      const product = await this.productRepository.findById(itemData.productId);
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
    }

    // Crear orden
    return Order.create(
      params.userId,
      orderItems,
      new Money(total, params.currency)
    );
  }

  createFromCart(cart: ShoppingCart, userId: string): Order {
    const orderItems = cart.items.map(item => 
      OrderItem.create(
        item.productId,
        item.quantity,
        item.price
      )
    );

    const total = orderItems.reduce(
      (sum, item) => sum.add(item.subtotal),
      Money.zero()
    );

    return Order.create(userId, orderItems, total);
  }
}

// src/domain/factories/NotificationFactory.ts
export class NotificationFactory implements Factory<Notification, CreateNotificationParams> {
  create(params: CreateNotificationParams): Notification {
    switch (params.type) {
      case NotificationType.EMAIL:
        return new EmailNotification(
          params.recipient,
          params.subject,
          params.content,
          params.template
        );

      case NotificationType.SMS:
        return new SMSNotification(
          params.recipient,
          params.content
        );

      case NotificationType.PUSH:
        return new PushNotification(
          params.recipient,
          params.title,
          params.content,
          params.data
        );

      case NotificationType.IN_APP:
        return new InAppNotification(
          params.recipient,
          params.title,
          params.content,
          params.actionUrl
        );

      default:
        throw new ValidationError(`Unknown notification type: ${params.type}`);
    }
  }

  createWelcomeNotification(user: User): Notification {
    return new EmailNotification(
      user.getEmail().value,
      'Welcome to Our Platform!',
      `Hello ${user.getName().value}, welcome to our platform!`,
      'welcome-template'
    );
  }

  createPasswordResetNotification(user: User, resetToken: string): Notification {
    return new EmailNotification(
      user.getEmail().value,
      'Password Reset Request',
      'Click the link below to reset your password',
      'password-reset-template',
      { resetToken }
    );
  }
}
```

---

## 🧪 Testing de Patrones Empresariales

### **Testing del Repository Pattern**

```typescript
// tests/infrastructure/repositories/UserRepository.test.ts
import { UserRepository } from '../../../src/infrastructure/repositories/UserRepository';
import { MockUserModel } from '../../mocks/MockUserModel';
import { MockLogger } from '../../mocks/MockLogger';
import { User } from '../../../src/domain/entities/User';
import { UserId } from '../../../src/domain/value-objects/UserId';
import { Email } from '../../../src/domain/value-objects/Email';
import { UserName } from '../../../src/domain/value-objects/UserName';
import { UserRole } from '../../../src/domain/value-objects/UserRole';

describe('UserRepository', () => {
  let userRepository: UserRepository;
  let mockUserModel: MockUserModel;
  let mockLogger: MockLogger;

  beforeEach(() => {
    mockUserModel = new MockUserModel();
    mockLogger = new MockLogger();
    userRepository = new UserRepository(mockUserModel as any, mockLogger);
  });

  describe('findById', () => {
    test('should find user by id successfully', async () => {
      // Arrange
      const userId = 'user123';
      const mockDocument = {
        _id: userId,
        email: 'test@example.com',
        name: 'Test User',
        role: 'user',
        passwordHash: 'hashedPassword',
        isActive: true,
        createdAt: new Date(),
        updatedAt: new Date()
      };

      mockUserModel.findById.mockResolvedValue(mockDocument);

      // Act
      const result = await userRepository.findById(userId);

      // Assert
      expect(result).toBeDefined();
      expect(result?.getId().value).toBe(userId);
      expect(result?.getEmail().value).toBe('test@example.com');
      expect(mockUserModel.findById).toHaveBeenCalledWith(userId);
    });

    test('should return null when user not found', async () => {
      // Arrange
      const userId = 'nonexistent';
      mockUserModel.findById.mockResolvedValue(null);

      // Act
      const result = await userRepository.findById(userId);

      // Assert
      expect(result).toBeNull();
    });

    test('should handle database errors', async () => {
      // Arrange
      const userId = 'user123';
      mockUserModel.findById.mockRejectedValue(new Error('Database connection failed'));

      // Act & Assert
      await expect(userRepository.findById(userId))
        .rejects.toThrow('Failed to find entity');
    });
  });

  describe('findByCriteria', () => {
    test('should find users by email pattern', async () => {
      // Arrange
      const criteria = { email: 'test' };
      const mockDocuments = [
        {
          _id: 'user1',
          email: 'test@example.com',
          name: 'Test User 1',
          role: 'user',
          passwordHash: 'hash1',
          isActive: true,
          createdAt: new Date(),
          updatedAt: new Date()
        }
      ];

      mockUserModel.find.mockResolvedValue(mockDocuments);

      // Act
      const result = await userRepository.findByCriteria(criteria);

      // Assert
      expect(result).toHaveLength(1);
      expect(result[0].getEmail().value).toBe('test@example.com');
      expect(mockUserModel.find).toHaveBeenCalledWith(
        expect.objectContaining({
          email: { $regex: 'test', $options: 'i' }
        })
      );
    });
  });
});
```

---

## 📚 Próximos Pasos

### **Después de implementar Patrones Empresariales Avanzados:**

1. ✅ **Repository Pattern** implementado
2. ✅ **Unit of Work Pattern** implementado
3. ✅ **Specification Pattern** implementado
4. ✅ **Factory Pattern** implementado

### **Próximo paso:**
- [Implementar Ejercicios Prácticos](08-exercises.md)

---

## 🔗 Recursos Adicionales

### **Documentación:**
- [Repository Pattern](https://martinfowler.com/eaaCatalog/repository.html)
- [Unit of Work Pattern](https://martinfowler.com/eaaCatalog/unitOfWork.html)
- [Specification Pattern](https://martinfowler.com/apsupp/spec.pdf)
- [Factory Pattern](https://refactoring.guru/design-patterns/factory-method)
- [Enterprise Patterns](https://martinfowler.com/eaaCatalog/)

---

*Contenido del Módulo 7: Arquitectura Empresarial*
*Archivo: 07-enterprise-patterns.md*
