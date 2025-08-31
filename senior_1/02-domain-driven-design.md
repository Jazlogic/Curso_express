# 🎯 Domain-Driven Design (DDD)

## 🎯 Objetivo

Implementar Domain-Driven Design en aplicaciones Express.js para modelar dominios complejos de negocio de manera efectiva y mantenible.

---

## 🚀 ¿Qué es Domain-Driven Design?

### **Definición**
Domain-Driven Design es un enfoque de desarrollo de software que prioriza el dominio del negocio y la lógica sobre la infraestructura técnica. Se centra en crear un modelo del dominio que refleje la comprensión compartida entre expertos del negocio y desarrolladores.

### **Beneficios**
✅ **Modelo de dominio rico** - Entidades con comportamiento y reglas de negocio  
✅ **Lenguaje ubicuo** - Terminología consistente entre negocio y código  
✅ **Bounded Contexts** - Separación clara de responsabilidades  
✅ **Código mantenible** - Estructura que refleja el dominio  
✅ **Colaboración efectiva** - Comunicación clara entre equipos  

---

## 🏗️ Componentes Principales de DDD

### **1. Strategic Design (Diseño Estratégico)**

#### **Bounded Contexts**
```typescript
// src/domain/contexts/UserManagement/User.ts
export namespace UserManagement {
  export interface User {
    id: UserId;
    email: Email;
    name: UserName;
    role: UserRole;
    profile: UserProfile;
    isActive: boolean;
    createdAt: Date;
    updatedAt: Date;
  }

  export class UserEntity implements User {
    constructor(
      public readonly id: UserId,
      public email: Email,
      public name: UserName,
      public role: UserRole,
      public profile: UserProfile,
      public isActive: boolean,
      public readonly createdAt: Date,
      public updatedAt: Date
    ) {}

    // Métodos de negocio del contexto
    canAccessAdminPanel(): boolean {
      return this.role.canAccessAdminPanel() && this.isActive;
    }

    canModerateContent(): boolean {
      return this.role.canModerateContent() && this.isActive;
    }

    updateProfile(profile: UserProfile): void {
      this.profile = profile;
      this.updatedAt = new Date();
    }

    deactivate(): void {
      this.isActive = false;
      this.updatedAt = new Date();
    }
  }
}

// src/domain/contexts/OrderManagement/Order.ts
export namespace OrderManagement {
  export interface Order {
    id: OrderId;
    customerId: CustomerId;
    items: OrderItem[];
    total: Money;
    status: OrderStatus;
    createdAt: Date;
  }

  export class OrderEntity implements Order {
    constructor(
      public readonly id: OrderId,
      public customerId: CustomerId,
      public items: OrderItem[],
      public total: Money,
      public status: OrderStatus,
      public readonly createdAt: Date
    ) {}

    // Métodos de negocio del contexto de órdenes
    addItem(item: OrderItem): void {
      this.items.push(item);
      this.recalculateTotal();
    }

    removeItem(itemId: string): void {
      this.items = this.items.filter(item => item.id.value !== itemId);
      this.recalculateTotal();
    }

    private recalculateTotal(): void {
      this.total = this.items.reduce(
        (sum, item) => sum.add(item.subtotal),
        Money.zero()
      );
    }

    canBeCancelled(): boolean {
      return this.status.canBeCancelled();
    }

    cancel(): void {
      if (!this.canBeCancelled()) {
        throw new Error('Order cannot be cancelled');
      }
      this.status = OrderStatus.CANCELLED;
    }
  }
}
```

#### **Context Mapping**
```typescript
// src/domain/contexts/ContextMapping.ts
export interface ContextMapping {
  sourceContext: string;
  targetContext: string;
  relationship: ContextRelationship;
  translation: TranslationStrategy;
}

export enum ContextRelationship {
  CONFORMIST = 'conformist',
  ANTICORRUPTION_LAYER = 'anticorruption_layer',
  OPEN_HOST_SERVICE = 'open_host_service',
  PUBLISHED_LANGUAGE = 'published_language',
  SHARED_KERNEL = 'shared_kernel',
  CUSTOMER_SUPPLIER = 'customer_supplier'
}

export enum TranslationStrategy {
  DIRECT = 'direct',
  TRANSFORMATION = 'transformation',
  ADAPTER = 'adapter'
}

// Mapeo entre contextos
export class UserOrderContextMapping implements ContextMapping {
  sourceContext = 'UserManagement';
  targetContext = 'OrderManagement';
  relationship = ContextRelationship.CUSTOMER_SUPPLIER;
  translation = TranslationStrategy.DIRECT;

  // Traducción de CustomerId a UserId
  translateCustomerIdToUserId(customerId: CustomerId): UserId {
    return new UserId(customerId.value);
  }

  // Traducción de UserId a CustomerId
  translateUserIdToCustomerId(userId: UserId): CustomerId {
    return new CustomerId(userId.value);
  }
}
```

### **2. Tactical Design (Diseño Táctico)**

#### **Entities (Entidades)**
```typescript
// src/domain/entities/User.ts
export class User extends AggregateRoot<UserId> {
  private constructor(
    id: UserId,
    private email: Email,
    private name: UserName,
    private role: UserRole,
    private profile: UserProfile,
    private isActive: boolean,
    private createdAt: Date,
    private updatedAt: Date
  ) {
    super(id);
  }

  // Factory method
  static create(
    email: Email,
    name: UserName,
    role: UserRole = UserRole.USER
  ): User {
    const user = new User(
      UserId.generate(),
      email,
      name,
      role,
      UserProfile.default(),
      true,
      new Date(),
      new Date()
    );

    // Publicar evento de dominio
    user.addDomainEvent(new UserCreatedEvent(user.id, user.email, user.name));
    
    return user;
  }

  // Métodos de negocio
  updateProfile(profile: UserProfile): void {
    this.profile = profile;
    this.updatedAt = new Date();
    
    this.addDomainEvent(new UserProfileUpdatedEvent(this.id, this.profile));
  }

  changeRole(newRole: UserRole): void {
    if (this.role === newRole) {
      return;
    }

    this.role = newRole;
    this.updatedAt = new Date();
    
    this.addDomainEvent(new UserRoleChangedEvent(this.id, this.role, newRole));
  }

  deactivate(): void {
    if (!this.isActive) {
      return;
    }

    this.isActive = false;
    this.updatedAt = new Date();
    
    this.addDomainEvent(new UserDeactivatedEvent(this.id));
  }

  // Getters
  getEmail(): Email { return this.email; }
  getName(): UserName { return this.name; }
  getRole(): UserRole { return this.role; }
  getProfile(): UserProfile { return this.profile; }
  isUserActive(): boolean { return this.isActive; }
  getCreatedAt(): Date { return this.createdAt; }
  getUpdatedAt(): Date { return this.updatedAt; }
}
```

#### **Value Objects (Objetos de Valor)**
```typescript
// src/domain/value-objects/Email.ts
export class Email extends ValueObject<string> {
  constructor(value: string) {
    super(value);
    this.validate(value);
  }

  private validate(value: string): void {
    if (!value || !this.isValidEmail(value)) {
      throw new Error('Invalid email format');
    }
  }

  private isValidEmail(email: string): boolean {
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    return emailRegex.test(email);
  }

  getDomain(): string {
    return this.value.split('@')[1];
  }

  isCorporateEmail(): boolean {
    const corporateDomains = ['company.com', 'enterprise.org', 'business.net'];
    return corporateDomains.includes(this.getDomain());
  }
}

// src/domain/value-objects/Money.ts
export class Money extends ValueObject<number> {
  constructor(amount: number, private currency: string = 'USD') {
    super(amount);
    this.validate(amount);
  }

  private validate(amount: number): void {
    if (amount < 0) {
      throw new Error('Amount cannot be negative');
    }
    if (!Number.isFinite(amount)) {
      throw new Error('Amount must be a finite number');
    }
  }

  add(other: Money): Money {
    if (this.currency !== other.currency) {
      throw new Error('Cannot add money with different currencies');
    }
    return new Money(this.value + other.value, this.currency);
  }

  subtract(other: Money): Money {
    if (this.currency !== other.currency) {
      throw new Error('Cannot subtract money with different currencies');
    }
    const result = this.value - other.value;
    if (result < 0) {
      throw new Error('Result cannot be negative');
    }
    return new Money(result, this.currency);
  }

  multiply(factor: number): Money {
    return new Money(this.value * factor, this.currency);
  }

  static zero(currency: string = 'USD'): Money {
    return new Money(0, currency);
  }

  getFormatted(): string {
    return new Intl.NumberFormat('en-US', {
      style: 'currency',
      currency: this.currency
    }).format(this.value);
  }
}
```

#### **Aggregates (Agregados)**
```typescript
// src/domain/aggregates/Order.ts
export class Order extends AggregateRoot<OrderId> {
  private items: OrderItem[] = [];
  private status: OrderStatus;
  private total: Money;

  private constructor(
    id: OrderId,
    private customerId: CustomerId,
    private createdAt: Date
  ) {
    super(id);
    this.status = OrderStatus.PENDING;
    this.total = Money.zero();
  }

  // Factory method
  static create(customerId: CustomerId): Order {
    const order = new Order(
      OrderId.generate(),
      customerId,
      new Date()
    );

    order.addDomainEvent(new OrderCreatedEvent(order.id, order.customerId));
    
    return order;
  }

  // Métodos de negocio
  addItem(productId: ProductId, quantity: number, unitPrice: Money): void {
    const item = OrderItem.create(productId, quantity, unitPrice);
    this.items.push(item);
    
    this.recalculateTotal();
    this.addDomainEvent(new OrderItemAddedEvent(this.id, item));
  }

  removeItem(itemId: string): void {
    const itemIndex = this.items.findIndex(item => item.id.value === itemId);
    if (itemIndex === -1) {
      throw new Error('Item not found in order');
    }

    const removedItem = this.items[itemIndex];
    this.items.splice(itemIndex, 1);
    
    this.recalculateTotal();
    this.addDomainEvent(new OrderItemRemovedEvent(this.id, removedItem));
  }

  private recalculateTotal(): void {
    this.total = this.items.reduce(
      (sum, item) => sum.add(item.subtotal),
      Money.zero()
    );
  }

  confirm(): void {
    if (this.items.length === 0) {
      throw new Error('Cannot confirm empty order');
    }

    if (this.status !== OrderStatus.PENDING) {
      throw new Error('Order is not in pending status');
    }

    this.status = OrderStatus.CONFIRMED;
    this.addDomainEvent(new OrderConfirmedEvent(this.id, this.total));
  }

  cancel(): void {
    if (!this.status.canBeCancelled()) {
      throw new Error('Order cannot be cancelled');
    }

    this.status = OrderStatus.CANCELLED;
    this.addDomainEvent(new OrderCancelledEvent(this.id));
  }

  // Getters
  getItems(): OrderItem[] { return [...this.items]; }
  getStatus(): OrderStatus { return this.status; }
  getTotal(): Money { return this.total; }
  getCustomerId(): CustomerId { return this.customerId; }
  getCreatedAt(): Date { return this.createdAt; }
  getItemCount(): number { return this.items.length; }
}
```

#### **Domain Services (Servicios de Dominio)**
```typescript
// src/domain/services/OrderPricingService.ts
export class OrderPricingService {
  constructor(
    private readonly discountService: DiscountService,
    private readonly taxService: TaxService
  ) {}

  calculateOrderTotal(order: Order): OrderPricing {
    const subtotal = this.calculateSubtotal(order);
    const discount = this.discountService.calculateDiscount(order);
    const tax = this.taxService.calculateTax(subtotal.subtract(discount));
    const total = subtotal.subtract(discount).add(tax);

    return new OrderPricing(subtotal, discount, tax, total);
  }

  private calculateSubtotal(order: Order): Money {
    return order.getItems().reduce(
      (sum, item) => sum.add(item.subtotal),
      Money.zero()
    );
  }
}

// src/domain/services/UserRegistrationService.ts
export class UserRegistrationService {
  constructor(
    private readonly userRepository: UserRepository,
    private readonly emailService: EmailService,
    private readonly passwordHasher: PasswordHasher
  ) {}

  async registerUser(
    email: Email,
    name: UserName,
    password: string
  ): Promise<User> {
    // Verificar si el usuario ya existe
    const existingUser = await this.userRepository.findByEmail(email);
    if (existingUser) {
      throw new Error('User with this email already exists');
    }

    // Crear usuario
    const hashedPassword = await this.passwordHasher.hash(password);
    const user = User.create(email, name);
    
    // Persistir usuario
    await this.userRepository.save(user);

    // Enviar email de bienvenida
    await this.emailService.sendWelcomeEmail(email, name);

    return user;
  }
}
```

#### **Repositories (Repositorios)**
```typescript
// src/domain/repositories/UserRepository.ts
export interface UserRepository {
  findById(id: UserId): Promise<User | null>;
  findByEmail(email: Email): Promise<User | null>;
  save(user: User): Promise<User>;
  delete(id: UserId): Promise<void>;
  findActiveUsers(): Promise<User[]>;
  findUsersByRole(role: UserRole): Promise<User[]>;
  countUsers(): Promise<number>;
}

// src/infrastructure/repositories/MongoUserRepository.ts
export class MongoUserRepository implements UserRepository {
  constructor(private readonly userModel: Model<IUserDocument>) {}

  async findById(id: UserId): Promise<User | null> {
    const document = await this.userModel.findById(id.value);
    return document ? this.mapToDomain(document) : null;
  }

  async findByEmail(email: Email): Promise<User | null> {
    const document = await this.userModel.findOne({ email: email.value });
    return document ? this.mapToDomain(document) : null;
  }

  async save(user: User): Promise<User> {
    const userData = this.mapToPersistence(user);
    
    if (user.id.isNew()) {
      const document = new this.userModel(userData);
      const savedDocument = await document.save();
      return this.mapToDomain(savedDocument);
    } else {
      const updatedDocument = await this.userModel.findByIdAndUpdate(
        user.id.value,
        userData,
        { new: true, runValidators: true }
      );
      return this.mapToDomain(updatedDocument);
    }
  }

  async delete(id: UserId): Promise<void> {
    await this.userModel.findByIdAndDelete(id.value);
  }

  async findActiveUsers(): Promise<User[]> {
    const documents = await this.userModel.find({ isActive: true });
    return documents.map(doc => this.mapToDomain(doc));
  }

  async findUsersByRole(role: UserRole): Promise<User[]> {
    const documents = await this.userModel.find({ role: role.value });
    return documents.map(doc => this.mapToDomain(doc));
  }

  async countUsers(): Promise<number> {
    return this.userModel.countDocuments();
  }

  private mapToDomain(document: IUserDocument): User {
    // Mapeo de documento de MongoDB a entidad de dominio
    return User.reconstruct(
      new UserId(document._id.toString()),
      new Email(document.email),
      new UserName(document.name),
      UserRole.fromValue(document.role),
      UserProfile.fromPersistence(document.profile),
      document.isActive,
      document.createdAt,
      document.updatedAt
    );
  }

  private mapToPersistence(user: User): any {
    // Mapeo de entidad de dominio a documento de MongoDB
    return {
      email: user.getEmail().value,
      name: user.getName().value,
      role: user.getRole().value,
      profile: user.getProfile().toPersistence(),
      isActive: user.isUserActive(),
      createdAt: user.getCreatedAt(),
      updatedAt: user.getUpdatedAt()
    };
  }
}
```

---

## 🌐 Ubiquitous Language (Lenguaje Ubicuo)

### **Glosario del Dominio**
```typescript
// src/domain/ubiquitous-language/Glossary.ts
export const DomainGlossary = {
  // Usuarios
  USER: 'Persona que utiliza el sistema',
  ADMIN: 'Usuario con privilegios administrativos',
  MODERATOR: 'Usuario que puede moderar contenido',
  
  // Órdenes
  ORDER: 'Solicitud de compra de productos',
  ORDER_ITEM: 'Producto individual en una orden',
  ORDER_STATUS: 'Estado actual de una orden',
  
  // Productos
  PRODUCT: 'Artículo disponible para compra',
  INVENTORY: 'Cantidad disponible de un producto',
  CATEGORY: 'Clasificación de productos',
  
  // Pagos
  PAYMENT: 'Transacción monetaria',
  PAYMENT_METHOD: 'Forma de realizar un pago',
  TRANSACTION: 'Operación financiera',
  
  // Eventos
  DOMAIN_EVENT: 'Suceso importante en el dominio',
  INTEGRATION_EVENT: 'Evento que cruza límites de contexto',
  SAGA: 'Secuencia de transacciones distribuidas'
} as const;
```

---

## 🧪 Testing de DDD

### **Testing de Entidades**
```typescript
// tests/domain/entities/User.test.ts
import { User } from '../../../src/domain/entities/User';
import { Email } from '../../../src/domain/value-objects/Email';
import { UserName } from '../../../src/domain/value-objects/UserName';
import { UserRole } from '../../../src/domain/value-objects/UserRole';
import { UserProfile } from '../../../src/domain/value-objects/UserProfile';

describe('User Entity', () => {
  let email: Email;
  let name: UserName;
  let role: UserRole;

  beforeEach(() => {
    email = new Email('test@example.com');
    name = new UserName('Test User');
    role = UserRole.USER;
  });

  describe('Creation', () => {
    test('should create user with valid data', () => {
      const user = User.create(email, name, role);

      expect(user.getEmail()).toBe(email);
      expect(user.getName()).toBe(name);
      expect(user.getRole()).toBe(role);
      expect(user.isUserActive()).toBe(true);
      expect(user.getCreatedAt()).toBeInstanceOf(Date);
      expect(user.getUpdatedAt()).toBeInstanceOf(Date);
    });

    test('should publish UserCreatedEvent when created', () => {
      const user = User.create(email, name, role);
      const events = user.getDomainEvents();

      expect(events).toHaveLength(1);
      expect(events[0]).toBeInstanceOf(UserCreatedEvent);
    });
  });

  describe('Business Rules', () => {
    test('should allow admin access for admin users', () => {
      const adminUser = User.create(email, name, UserRole.ADMIN);
      expect(adminUser.canAccessAdminPanel()).toBe(true);
    });

    test('should not allow admin access for regular users', () => {
      const regularUser = User.create(email, name, UserRole.USER);
      expect(regularUser.canAccessAdminPanel()).toBe(false);
    });

    test('should allow content moderation for moderators and admins', () => {
      const moderatorUser = User.create(email, name, UserRole.MODERATOR);
      const adminUser = User.create(email, name, UserRole.ADMIN);

      expect(moderatorUser.canModerateContent()).toBe(true);
      expect(adminUser.canModerateContent()).toBe(true);
    });
  });

  describe('State Changes', () => {
    test('should update profile correctly', () => {
      const user = User.create(email, name, role);
      const newProfile = new UserProfile('New Bio', 'avatar.jpg');

      user.updateProfile(newProfile);

      expect(user.getProfile()).toBe(newProfile);
      expect(user.getUpdatedAt()).not.toBe(user.getCreatedAt());
    });

    test('should deactivate user correctly', () => {
      const user = User.create(email, name, role);
      const originalUpdatedAt = user.getUpdatedAt();

      user.deactivate();

      expect(user.isUserActive()).toBe(false);
      expect(user.getUpdatedAt()).not.toBe(originalUpdatedAt);
    });
  });
});
```

---

## 📚 Próximos Pasos

### **Después de implementar DDD:**

1. ✅ **Strategic Design** implementado
2. ✅ **Tactical Design** implementado
3. ✅ **Ubiquitous Language** implementado
4. ✅ **Testing de dominio** implementado

### **Próximo paso:**
- [Implementar CQRS Pattern](03-cqrs-pattern.md)

---

## 🔗 Recursos Adicionales

### **Documentación:**
- [Domain-Driven Design by Eric Evans](https://domainlanguage.com/ddd/)
- [DDD Reference](https://domainlanguage.com/wp-content/uploads/2016/05/DDD_Reference_2015-03.pdf)
- [Strategic Design](https://martinfowler.com/bliki/DomainDrivenDesign.html)
- [Tactical Design](https://martinfowler.com/bliki/DomainDrivenDesign.html)

---

*Contenido del Módulo 7: Arquitectura Empresarial*
*Archivo: 02-domain-driven-design.md*
