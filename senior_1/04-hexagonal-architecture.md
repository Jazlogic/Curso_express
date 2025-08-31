# 🔷 Arquitectura Hexagonal (Ports & Adapters)

## 🎯 Objetivo

Implementar Arquitectura Hexagonal en aplicaciones Express.js para crear un núcleo de aplicación independiente de frameworks y tecnologías externas, facilitando el testing y la mantenibilidad.

---

## 🚀 ¿Qué es Arquitectura Hexagonal?

### **Definición**
La Arquitectura Hexagonal (también conocida como Ports & Adapters) es un patrón arquitectónico que aísla la lógica de negocio de la aplicación de las tecnologías externas, permitiendo que el núcleo de la aplicación sea independiente de frameworks, bases de datos, interfaces de usuario y otros agentes externos.

### **Beneficios**
✅ **Independencia de frameworks** - El núcleo no depende de tecnologías específicas  
✅ **Testeable** - Fácil testing sin dependencias externas  
✅ **Mantenible** - Cambios en tecnologías no afectan la lógica de negocio  
✅ **Flexible** - Fácil intercambio de implementaciones  
✅ **Escalable** - Arquitectura que crece con el negocio  

---

## 🏗️ Componentes de Arquitectura Hexagonal

### **1. Application Core (Núcleo de la Aplicación)**

```typescript
// src/application/core/UserService.ts
export class UserService {
  constructor(
    private readonly userRepository: UserRepository,
    private readonly emailService: EmailService,
    private readonly passwordHasher: PasswordHasher,
    private readonly eventBus: EventBus
  ) {}

  async createUser(userData: CreateUserData): Promise<User> {
    // 1. Validar datos
    this.validateUserData(userData);

    // 2. Verificar si el usuario ya existe
    const existingUser = await this.userRepository.findByEmail(userData.email);
    if (existingUser) {
      throw new BusinessRuleError('User with this email already exists');
    }

    // 3. Crear usuario
    const hashedPassword = await this.passwordHasher.hash(userData.password);
    const user = User.create(
      userData.email,
      userData.name,
      hashedPassword,
      userData.role
    );

    // 4. Persistir usuario
    const savedUser = await this.userRepository.save(user);

    // 5. Enviar email de bienvenida
    await this.emailService.sendWelcomeEmail(user.email, user.name);

    // 6. Publicar evento
    await this.eventBus.publish(new UserCreatedEvent(savedUser.id, savedUser.email, savedUser.name));

    return savedUser;
  }

  async updateUser(userId: string, updateData: UpdateUserData): Promise<User> {
    // 1. Obtener usuario existente
    const user = await this.userRepository.findById(userId);
    if (!user) {
      throw new NotFoundError('User not found');
    }

    // 2. Aplicar cambios
    if (updateData.name) {
      user.updateName(updateData.name);
    }

    if (updateData.email) {
      user.updateEmail(updateData.email);
    }

    if (updateData.role) {
      user.changeRole(updateData.role);
    }

    // 3. Persistir cambios
    const updatedUser = await this.userRepository.save(user);

    // 4. Publicar evento
    await this.eventBus.publish(new UserUpdatedEvent(updatedUser.id));

    return updatedUser;
  }

  async deleteUser(userId: string): Promise<void> {
    // 1. Obtener usuario
    const user = await this.userRepository.findById(userId);
    if (!user) {
      throw new NotFoundError('User not found');
    }

    // 2. Marcar como inactivo
    user.deactivate();

    // 3. Persistir cambios
    await this.userRepository.save(user);

    // 4. Publicar evento
    await this.eventBus.publish(new UserDeletedEvent(user.id));
  }

  private validateUserData(userData: CreateUserData): void {
    if (!userData.email || !userData.name || !userData.password) {
      throw new ValidationError('Email, name and password are required');
    }

    if (userData.password.length < 8) {
      throw new ValidationError('Password must be at least 8 characters long');
    }
  }
}

// DTOs para datos de entrada
export interface CreateUserData {
  email: string;
  name: string;
  password: string;
  role?: string;
}

export interface UpdateUserData {
  name?: string;
  email?: string;
  role?: string;
}
```

### **2. Ports (Puertos - Interfaces)**

```typescript
// src/application/ports/UserRepository.ts
export interface UserRepository {
  findById(id: string): Promise<User | null>;
  findByEmail(email: string): Promise<User | null>;
  save(user: User): Promise<User>;
  delete(id: string): Promise<void>;
  findActiveUsers(): Promise<User[]>;
  findUsersByRole(role: string): Promise<User[]>;
  countUsers(): Promise<number>;
}

// src/application/ports/EmailService.ts
export interface EmailService {
  sendWelcomeEmail(email: string, name: string): Promise<void>;
  sendPasswordResetEmail(email: string, resetToken: string): Promise<void>;
  sendAccountVerificationEmail(email: string, verificationToken: string): Promise<void>;
}

// src/application/ports/PasswordHasher.ts
export interface PasswordHasher {
  hash(password: string): Promise<string>;
  verify(password: string, hash: string): Promise<boolean>;
}

// src/application/ports/EventBus.ts
export interface EventBus {
  publish(event: DomainEvent): Promise<void>;
  subscribe(eventType: string, handler: EventHandler): void;
  unsubscribe(eventType: string, handler: EventHandler): void;
}

// src/application/ports/Logger.ts
export interface Logger {
  info(message: string, context?: any): void;
  warn(message: string, context?: any): void;
  error(message: string, context?: any): void;
  debug(message: string, context?: any): void;
}
```

### **3. Adapters (Adaptadores - Implementaciones)**

#### **Primary Adapters (Driving Adapters)**

```typescript
// src/infrastructure/adapters/primary/UserController.ts
export class UserController {
  constructor(
    private readonly userService: UserService,
    private readonly userPresenter: UserPresenter,
    private readonly logger: Logger
  ) {}

  async createUser(req: Request, res: Response, next: NextFunction): Promise<void> {
    try {
      this.logger.info('Creating user', { email: req.body.email });

      const userData: CreateUserData = {
        email: req.body.email,
        name: req.body.name,
        password: req.body.password,
        role: req.body.role
      };

      const user = await this.userService.createUser(userData);
      const response = this.userPresenter.presentUserCreated(user);

      res.status(201).json(response);
      this.logger.info('User created successfully', { userId: user.id });
    } catch (error) {
      this.logger.error('Failed to create user', { error: error.message });
      next(error);
    }
  }

  async updateUser(req: Request, res: Response, next: NextFunction): Promise<void> {
    try {
      const userId = req.params.id;
      this.logger.info('Updating user', { userId });

      const updateData: UpdateUserData = {
        name: req.body.name,
        email: req.body.email,
        role: req.body.role
      };

      const user = await this.userService.updateUser(userId, updateData);
      const response = this.userPresenter.presentUserUpdated(user);

      res.json(response);
      this.logger.info('User updated successfully', { userId });
    } catch (error) {
      this.logger.error('Failed to update user', { error: error.message });
      next(error);
    }
  }

  async deleteUser(req: Request, res: Response, next: NextFunction): Promise<void> {
    try {
      const userId = req.params.id;
      this.logger.info('Deleting user', { userId });

      await this.userService.deleteUser(userId);

      res.status(204).send();
      this.logger.info('User deleted successfully', { userId });
    } catch (error) {
      this.logger.error('Failed to delete user', { error: error.message });
      next(error);
    }
  }

  async getUser(req: Request, res: Response, next: NextFunction): Promise<void> {
    try {
      const userId = req.params.id;
      const user = await this.userService.getUser(userId);
      
      if (!user) {
        res.status(404).json({ error: 'User not found' });
        return;
      }

      const response = this.userPresenter.presentUser(user);
      res.json(response);
    } catch (error) {
      next(error);
    }
  }
}

// src/infrastructure/adapters/primary/UserPresenter.ts
export class UserPresenter {
  presentUserCreated(user: User): any {
    return {
      success: true,
      data: {
        id: user.id,
        email: user.email,
        name: user.name,
        role: user.role,
        isActive: user.isActive,
        createdAt: user.createdAt
      },
      message: 'User created successfully',
      timestamp: new Date().toISOString()
    };
  }

  presentUserUpdated(user: User): any {
    return {
      success: true,
      data: {
        id: user.id,
        email: user.email,
        name: user.name,
        role: user.role,
        isActive: user.isActive,
        updatedAt: user.updatedAt
      },
      message: 'User updated successfully',
      timestamp: new Date().toISOString()
    };
  }

  presentUser(user: User): any {
    return {
      success: true,
      data: {
        id: user.id,
        email: user.email,
        name: user.name,
        role: user.role,
        isActive: user.isActive,
        createdAt: user.createdAt,
        updatedAt: user.updatedAt
      },
      timestamp: new Date().toISOString()
    };
  }

  presentUsers(users: User[], pagination: any): any {
    return {
      success: true,
      data: users.map(user => ({
        id: user.id,
        email: user.email,
        name: user.name,
        role: user.role,
        isActive: user.isActive,
        createdAt: user.createdAt
      })),
      pagination,
      timestamp: new Date().toISOString()
    };
  }
}
```

#### **Secondary Adapters (Driven Adapters)**

```typescript
// src/infrastructure/adapters/secondary/MongoUserRepository.ts
export class MongoUserRepository implements UserRepository {
  constructor(
    private readonly userModel: Model<IUserDocument>,
    private readonly logger: Logger
  ) {}

  async findById(id: string): Promise<User | null> {
    try {
      const document = await this.userModel.findById(id);
      return document ? this.mapToDomain(document) : null;
    } catch (error) {
      this.logger.error('Failed to find user by id', { id, error: error.message });
      throw new DatabaseError('Failed to find user');
    }
  }

  async findByEmail(email: string): Promise<User | null> {
    try {
      const document = await this.userModel.findOne({ email });
      return document ? this.mapToDomain(document) : null;
    } catch (error) {
      this.logger.error('Failed to find user by email', { email, error: error.message });
      throw new DatabaseError('Failed to find user');
    }
  }

  async save(user: User): Promise<User> {
    try {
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
    } catch (error) {
      this.logger.error('Failed to save user', { userId: user.id, error: error.message });
      throw new DatabaseError('Failed to save user');
    }
  }

  async delete(id: string): Promise<void> {
    try {
      await this.userModel.findByIdAndDelete(id);
    } catch (error) {
      this.logger.error('Failed to delete user', { id, error: error.message });
      throw new DatabaseError('Failed to delete user');
    }
  }

  async findActiveUsers(): Promise<User[]> {
    try {
      const documents = await this.userModel.find({ isActive: true });
      return documents.map(doc => this.mapToDomain(doc));
    } catch (error) {
      this.logger.error('Failed to find active users', { error: error.message });
      throw new DatabaseError('Failed to find active users');
    }
  }

  async findUsersByRole(role: string): Promise<User[]> {
    try {
      const documents = await this.userModel.find({ role });
      return documents.map(doc => this.mapToDomain(doc));
    } catch (error) {
      this.logger.error('Failed to find users by role', { role, error: error.message });
      throw new DatabaseError('Failed to find users by role');
    }
  }

  async countUsers(): Promise<number> {
    try {
      return await this.userModel.countDocuments();
    } catch (error) {
      this.logger.error('Failed to count users', { error: error.message });
      throw new DatabaseError('Failed to count users');
    }
  }

  private mapToDomain(document: IUserDocument): User {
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

  private mapToPersistence(user: User): any {
    return {
      email: user.email.value,
      name: user.name.value,
      role: user.role.value,
      passwordHash: user.passwordHash,
      isActive: user.isActive,
      createdAt: user.createdAt,
      updatedAt: user.updatedAt
    };
  }
}

// src/infrastructure/adapters/secondary/SendGridEmailService.ts
export class SendGridEmailService implements EmailService {
  constructor(
    private readonly sendGridClient: SendGridClient,
    private readonly logger: Logger,
    private readonly config: EmailConfig
  ) {}

  async sendWelcomeEmail(email: string, name: string): Promise<void> {
    try {
      const message = {
        to: email,
        from: this.config.fromEmail,
        subject: 'Welcome to Our Platform!',
        templateId: this.config.welcomeTemplateId,
        dynamicTemplateData: {
          name,
          loginUrl: this.config.loginUrl
        }
      };

      await this.sendGridClient.send(message);
      this.logger.info('Welcome email sent successfully', { email, name });
    } catch (error) {
      this.logger.error('Failed to send welcome email', { email, error: error.message });
      throw new EmailServiceError('Failed to send welcome email');
    }
  }

  async sendPasswordResetEmail(email: string, resetToken: string): Promise<void> {
    try {
      const message = {
        to: email,
        from: this.config.fromEmail,
        subject: 'Password Reset Request',
        templateId: this.config.passwordResetTemplateId,
        dynamicTemplateData: {
          resetUrl: `${this.config.resetPasswordUrl}?token=${resetToken}`
        }
      };

      await this.sendGridClient.send(message);
      this.logger.info('Password reset email sent successfully', { email });
    } catch (error) {
      this.logger.error('Failed to send password reset email', { email, error: error.message });
      throw new EmailServiceError('Failed to send password reset email');
    }
  }

  async sendAccountVerificationEmail(email: string, verificationToken: string): Promise<void> {
    try {
      const message = {
        to: email,
        from: this.config.fromEmail,
        subject: 'Verify Your Account',
        templateId: this.config.verificationTemplateId,
        dynamicTemplateData: {
          verificationUrl: `${this.config.verificationUrl}?token=${verificationToken}`
        }
      };

      await this.sendGridClient.send(message);
      this.logger.info('Account verification email sent successfully', { email });
    } catch (error) {
      this.logger.error('Failed to send account verification email', { email, error: error.message });
      throw new EmailServiceError('Failed to send account verification email');
    }
  }
}

// src/infrastructure/adapters/secondary/BcryptPasswordHasher.ts
export class BcryptPasswordHasher implements PasswordHasher {
  constructor(
    private readonly saltRounds: number = 12,
    private readonly logger: Logger
  ) {}

  async hash(password: string): Promise<string> {
    try {
      const hash = await bcrypt.hash(password, this.saltRounds);
      this.logger.debug('Password hashed successfully');
      return hash;
    } catch (error) {
      this.logger.error('Failed to hash password', { error: error.message });
      throw new PasswordHashingError('Failed to hash password');
    }
  }

  async verify(password: string, hash: string): Promise<boolean> {
    try {
      const isValid = await bcrypt.compare(password, hash);
      this.logger.debug('Password verification completed', { isValid });
      return isValid;
    } catch (error) {
      this.logger.error('Failed to verify password', { error: error.message });
      throw new PasswordHashingError('Failed to verify password');
    }
  }
}
```

---

## 🔧 Configuración de la Aplicación

### **1. Dependency Injection Container**

```typescript
// src/infrastructure/container/Container.ts
export class Container {
  private services = new Map<string, any>();
  private factories = new Map<string, () => any>();

  // Registrar servicios
  register<T>(token: string, implementation: T): void {
    this.services.set(token, implementation);
  }

  // Registrar factories
  registerFactory<T>(token: string, factory: () => T): void {
    this.factories.set(token, factory);
  }

  // Resolver dependencias
  resolve<T>(token: string): T {
    if (this.services.has(token)) {
      return this.services.get(token);
    }

    if (this.factories.has(token)) {
      const factory = this.factories.get(token);
      const instance = factory();
      this.services.set(token, instance);
      return instance;
    }

    throw new Error(`Service not registered: ${token}`);
  }

  // Configurar la aplicación
  static configure(): Container {
    const container = new Container();

    // Configurar adaptadores secundarios
    container.register('Logger', new WinstonLogger());
    container.register('EmailService', new SendGridEmailService(
      new SendGridClient(process.env.SENDGRID_API_KEY),
      container.resolve('Logger'),
      {
        fromEmail: process.env.FROM_EMAIL,
        welcomeTemplateId: process.env.WELCOME_TEMPLATE_ID,
        passwordResetTemplateId: process.env.PASSWORD_RESET_TEMPLATE_ID,
        verificationTemplateId: process.env.VERIFICATION_TEMPLATE_ID,
        loginUrl: process.env.LOGIN_URL,
        resetPasswordUrl: process.env.RESET_PASSWORD_URL,
        verificationUrl: process.env.VERIFICATION_URL
      }
    ));
    container.register('PasswordHasher', new BcryptPasswordHasher(12, container.resolve('Logger')));

    // Configurar repositorios
    container.register('UserRepository', new MongoUserRepository(
      UserModel,
      container.resolve('Logger')
    ));

    // Configurar servicios de aplicación
    container.register('UserService', new UserService(
      container.resolve('UserRepository'),
      container.resolve('EmailService'),
      container.resolve('PasswordHasher'),
      container.resolve('EventBus')
    ));

    // Configurar adaptadores primarios
    container.register('UserPresenter', new UserPresenter());
    container.register('UserController', new UserController(
      container.resolve('UserService'),
      container.resolve('UserPresenter'),
      container.resolve('Logger')
    ));

    return container;
  }
}
```

### **2. Configuración de Express**

```typescript
// src/infrastructure/express/ExpressApp.ts
export class ExpressApp {
  private app: Application;
  private container: Container;

  constructor(container: Container) {
    this.container = container;
    this.app = express();
    this.setupMiddleware();
    this.setupRoutes();
    this.setupErrorHandling();
  }

  private setupMiddleware(): void {
    this.app.use(helmet());
    this.app.use(cors());
    this.app.use(express.json({ limit: '10mb' }));
    this.app.use(express.urlencoded({ extended: true }));
    this.app.use(morgan('combined'));
  }

  private setupRoutes(): void {
    const userController = this.container.resolve('UserController');
    
    this.app.use('/api/v1/users', this.createUserRoutes(userController));
    
    // Health check
    this.app.get('/health', (req, res) => {
      res.json({ 
        status: 'OK', 
        timestamp: new Date().toISOString(),
        uptime: process.uptime()
      });
    });
  }

  private createUserRoutes(userController: UserController): Router {
    const router = Router();
    
    router.post('/', userController.createUser.bind(userController));
    router.get('/:id', userController.getUser.bind(userController));
    router.put('/:id', userController.updateUser.bind(userController));
    router.delete('/:id', userController.deleteUser.bind(userController));
    
    return router;
  }

  private setupErrorHandling(): void {
    this.app.use((error: Error, req: Request, res: Response, next: NextFunction) => {
      const logger = this.container.resolve('Logger');
      logger.error('Unhandled error', { 
        error: error.message, 
        stack: error.stack,
        url: req.url,
        method: req.method
      });

      if (error instanceof ValidationError) {
        return res.status(400).json({
          error: 'Validation Error',
          message: error.message
        });
      }

      if (error instanceof NotFoundError) {
        return res.status(404).json({
          error: 'Not Found',
          message: error.message
        });
      }

      if (error instanceof BusinessRuleError) {
        return res.status(422).json({
          error: 'Business Rule Violation',
          message: error.message
        });
      }

      res.status(500).json({
        error: 'Internal Server Error',
        message: 'Something went wrong'
      });
    });
  }

  public getApp(): Application {
    return this.app;
  }

  public start(port: number): void {
    this.app.listen(port, () => {
      const logger = this.container.resolve('Logger');
      logger.info(`🚀 Server running on port ${port}`);
    });
  }
}
```

---

## 🧪 Testing de Arquitectura Hexagonal

### **Testing del Núcleo de Aplicación**

```typescript
// tests/application/core/UserService.test.ts
import { UserService } from '../../../src/application/core/UserService';
import { MockUserRepository } from '../../mocks/MockUserRepository';
import { MockEmailService } from '../../mocks/MockEmailService';
import { MockPasswordHasher } from '../../mocks/MockPasswordHasher';
import { MockEventBus } from '../../mocks/MockEventBus';
import { User } from '../../../src/domain/entities/User';
import { Email } from '../../../src/domain/value-objects/Email';
import { UserName } from '../../../src/domain/value-objects/UserName';
import { UserRole } from '../../../src/domain/value-objects/UserRole';

describe('UserService', () => {
  let userService: UserService;
  let mockUserRepository: MockUserRepository;
  let mockEmailService: MockEmailService;
  let mockPasswordHasher: MockPasswordHasher;
  let mockEventBus: MockEventBus;

  beforeEach(() => {
    mockUserRepository = new MockUserRepository();
    mockEmailService = new MockEmailService();
    mockPasswordHasher = new MockPasswordHasher();
    mockEventBus = new MockEventBus();

    userService = new UserService(
      mockUserRepository,
      mockEmailService,
      mockPasswordHasher,
      mockEventBus
    );
  });

  describe('createUser', () => {
    test('should create user successfully', async () => {
      // Arrange
      const userData = {
        email: 'test@example.com',
        name: 'Test User',
        password: 'password123',
        role: 'user'
      };

      mockUserRepository.findByEmail.mockResolvedValue(null);
      mockPasswordHasher.hash.mockResolvedValue('hashedPassword');
      mockUserRepository.save.mockResolvedValue(/* mock user */);
      mockEmailService.sendWelcomeEmail.mockResolvedValue();
      mockEventBus.publish.mockResolvedValue();

      // Act
      const result = await userService.createUser(userData);

      // Assert
      expect(result).toBeDefined();
      expect(mockUserRepository.save).toHaveBeenCalled();
      expect(mockEmailService.sendWelcomeEmail).toHaveBeenCalled();
      expect(mockEventBus.publish).toHaveBeenCalled();
    });

    test('should fail when user already exists', async () => {
      // Arrange
      const userData = {
        email: 'existing@example.com',
        name: 'Existing User',
        password: 'password123'
      };

      mockUserRepository.findByEmail.mockResolvedValue(/* existing user */);

      // Act & Assert
      await expect(userService.createUser(userData)).rejects.toThrow('User with this email already exists');
      expect(mockUserRepository.save).not.toHaveBeenCalled();
    });

    test('should fail with invalid data', async () => {
      // Arrange
      const userData = {
        email: 'test@example.com',
        name: '',
        password: '123'
      };

      // Act & Assert
      await expect(userService.createUser(userData)).rejects.toThrow('Name is required');
    });
  });
});
```

---

## 📚 Próximos Pasos

### **Después de implementar Arquitectura Hexagonal:**

1. ✅ **Núcleo de aplicación** implementado
2. ✅ **Ports (interfaces)** definidos
3. ✅ **Primary adapters** implementados
4. ✅ **Secondary adapters** implementados
5. ✅ **Dependency injection** configurado

### **Próximo paso:**
- [Implementar Event Sourcing](05-event-sourcing.md)

---

## 🔗 Recursos Adicionales

### **Documentación:**
- [Hexagonal Architecture](https://alistair.cockburn.us/hexagonal-architecture/)
- [Ports and Adapters](https://martinfowler.com/articles/practical-test-pyramid.html#HexagonalArchitecture)
- [Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [Dependency Injection](https://en.wikipedia.org/wiki/Dependency_injection)

---

*Contenido del Módulo 7: Arquitectura Empresarial*
*Archivo: 04-hexagonal-architecture.md*
