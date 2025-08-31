# 🏗️ Clean Architecture y Principios SOLID

## 🎯 Objetivo

Implementar Clean Architecture en aplicaciones Express.js siguiendo los principios SOLID para crear código mantenible, escalable y testeable.

---

## 🚀 ¿Qué es Clean Architecture?

### **Definición**
Clean Architecture es un patrón arquitectónico que separa las preocupaciones del software en capas, donde las reglas de negocio son independientes de frameworks, bases de datos, interfaces de usuario y cualquier agente externo.

### **Beneficios**
✅ **Independencia de frameworks** - El código no depende de la existencia de librerías  
✅ **Testeable** - Las reglas de negocio pueden ser testeadas sin frameworks  
✅ **Independencia de UI** - La interfaz puede cambiar fácilmente  
✅ **Independencia de base de datos** - Las reglas de negocio no están atadas a la base de datos  
✅ **Independencia de agentes externos** - Las reglas de negocio no conocen nada del mundo exterior  

---

## 🏛️ Capas de Clean Architecture

### **1. Entities (Entidades)**
```typescript
// src/domain/entities/User.ts
export interface User {
  id: string;
  email: string;
  name: string;
  role: UserRole;
  isActive: boolean;
  createdAt: Date;
  updatedAt: Date;
}

export enum UserRole {
  USER = 'user',
  MODERATOR = 'moderator',
  ADMIN = 'admin'
}

// Implementación de la entidad
export class UserEntity implements User {
  constructor(
    public readonly id: string,
    public email: string,
    public name: string,
    public role: UserRole,
    public isActive: boolean,
    public readonly createdAt: Date,
    public updatedAt: Date
  ) {}

  // Métodos de negocio
  canAccessAdminPanel(): boolean {
    return this.role === UserRole.ADMIN && this.isActive;
  }

  canModerateContent(): boolean {
    return (this.role === UserRole.MODERATOR || this.role === UserRole.ADMIN) && this.isActive;
  }

  updateProfile(name: string, email: string): void {
    this.name = name;
    this.email = email;
    this.updatedAt = new Date();
  }

  deactivate(): void {
    this.isActive = false;
    this.updatedAt = new Date();
  }
}
```

### **2. Use Cases (Casos de Uso)**
```typescript
// src/application/use-cases/user/CreateUserUseCase.ts
import { UserEntity, UserRole } from '../../../domain/entities/User';
import { UserRepository } from '../../../domain/repositories/UserRepository';
import { CreateUserRequest } from './CreateUserRequest';
import { CreateUserResponse } from './CreateUserResponse';
import { UserValidator } from '../../../domain/validators/UserValidator';
import { EmailService } from '../../../domain/services/EmailService';

export class CreateUserUseCase {
  constructor(
    private readonly userRepository: UserRepository,
    private readonly userValidator: UserValidator,
    private readonly emailService: EmailService
  ) {}

  async execute(request: CreateUserRequest): Promise<CreateUserResponse> {
    // 1. Validar datos de entrada
    const validationResult = await this.userValidator.validateCreateUser(request);
    if (!validationResult.isValid) {
      throw new Error(`Validation failed: ${validationResult.errors.join(', ')}`);
    }

    // 2. Verificar si el usuario ya existe
    const existingUser = await this.userRepository.findByEmail(request.email);
    if (existingUser) {
      throw new Error('User with this email already exists');
    }

    // 3. Crear entidad de usuario
    const user = new UserEntity(
      this.generateUserId(),
      request.email,
      request.name,
      UserRole.USER,
      true,
      new Date(),
      new Date()
    );

    // 4. Persistir usuario
    const savedUser = await this.userRepository.save(user);

    // 5. Enviar email de bienvenida (side effect)
    await this.emailService.sendWelcomeEmail(user.email, user.name);

    // 6. Retornar respuesta
    return {
      id: savedUser.id,
      email: savedUser.email,
      name: savedUser.name,
      role: savedUser.role,
      message: 'User created successfully'
    };
  }

  private generateUserId(): string {
    return `user_${Date.now()}_${Math.random().toString(36).substr(2, 9)}`;
  }
}

// DTOs para request y response
export interface CreateUserRequest {
  email: string;
  name: string;
  password: string;
}

export interface CreateUserResponse {
  id: string;
  email: string;
  name: string;
  role: UserRole;
  message: string;
}
```

### **3. Interface Adapters (Adaptadores de Interfaz)**
```typescript
// src/infrastructure/controllers/UserController.ts
import { Request, Response, NextFunction } from 'express';
import { CreateUserUseCase } from '../../application/use-cases/user/CreateUserUseCase';
import { CreateUserRequest } from '../../application/use-cases/user/CreateUserRequest';
import { UserPresenter } from '../presenters/UserPresenter';

export class UserController {
  constructor(
    private readonly createUserUseCase: CreateUserUseCase,
    private readonly userPresenter: UserPresenter
  ) {}

  async createUser(req: Request, res: Response, next: NextFunction): Promise<void> {
    try {
      // 1. Transformar request HTTP a DTO de aplicación
      const createUserRequest: CreateUserRequest = {
        email: req.body.email,
        name: req.body.name,
        password: req.body.password
      };

      // 2. Ejecutar caso de uso
      const result = await this.createUserUseCase.execute(createUserRequest);

      // 3. Transformar respuesta a formato HTTP
      const response = this.userPresenter.presentUserCreated(result);

      res.status(201).json(response);
    } catch (error) {
      next(error);
    }
  }

  async getUsers(req: Request, res: Response, next: NextFunction): Promise<void> {
    try {
      const { page = 1, limit = 10, role } = req.query;
      
      // Implementar lógica de obtención de usuarios
      // ...
    } catch (error) {
      next(error);
    }
  }
}

// Presenter para transformar datos
export class UserPresenter {
  presentUserCreated(result: any): any {
    return {
      success: true,
      data: {
        user: {
          id: result.id,
          email: result.email,
          name: result.name,
          role: result.role
        },
        message: result.message
      },
      timestamp: new Date().toISOString()
    };
  }

  presentUsers(users: any[], pagination: any): any {
    return {
      success: true,
      data: users.map(user => ({
        id: user.id,
        email: user.email,
        name: user.name,
        role: user.role,
        isActive: user.isActive
      })),
      pagination,
      timestamp: new Date().toISOString()
    };
  }
}
```

### **4. Frameworks & Drivers (Frameworks y Controladores)**
```typescript
// src/infrastructure/express/ExpressApp.ts
import express, { Application } from 'express';
import cors from 'cors';
import helmet from 'helmet';
import { UserRoutes } from './routes/UserRoutes';
import { ErrorHandler } from './middleware/ErrorHandler';
import { RequestLogger } from './middleware/RequestLogger';

export class ExpressApp {
  private app: Application;

  constructor(
    private readonly userRoutes: UserRoutes,
    private readonly errorHandler: ErrorHandler,
    private readonly requestLogger: RequestLogger
  ) {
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
    this.app.use(this.requestLogger.log.bind(this.requestLogger));
  }

  private setupRoutes(): void {
    this.app.use('/api/v1/users', this.userRoutes.getRouter());
    
    // Health check
    this.app.get('/health', (req, res) => {
      res.json({ status: 'OK', timestamp: new Date().toISOString() });
    });
  }

  private setupErrorHandling(): void {
    this.app.use(this.errorHandler.handle.bind(this.errorHandler));
  }

  public getApp(): Application {
    return this.app;
  }

  public start(port: number): void {
    this.app.listen(port, () => {
      console.log(`🚀 Server running on port ${port}`);
    });
  }
}
```

---

## 🔧 Principios SOLID

### **1. Single Responsibility Principle (SRP)**
```typescript
// ❌ Violación del SRP
class UserManager {
  async createUser(userData: any): Promise<any> {
    // Validar datos
    // Crear usuario
    // Enviar email
    // Registrar logs
    // Actualizar estadísticas
  }
}

// ✅ Aplicando SRP
class UserValidator {
  validate(userData: any): ValidationResult { /* ... */ }
}

class UserCreator {
  create(userData: any): Promise<User> { /* ... */ }
}

class EmailService {
  sendWelcomeEmail(email: string): Promise<void> { /* ... */ }
}

class UserLogger {
  logUserCreation(userId: string): void { /* ... */ }
}

class UserStatistics {
  updateUserCount(): void { /* ... */ }
}
```

### **2. Open/Closed Principle (OCP)**
```typescript
// ✅ Aplicando OCP
interface PaymentProcessor {
  processPayment(amount: number): Promise<PaymentResult>;
}

class CreditCardProcessor implements PaymentProcessor {
  async processPayment(amount: number): Promise<PaymentResult> {
    // Implementación para tarjeta de crédito
  }
}

class PayPalProcessor implements PaymentProcessor {
  async processPayment(amount: number): Promise<PaymentResult> {
    // Implementación para PayPal
  }
}

class CryptoProcessor implements PaymentProcessor {
  async processPayment(amount: number): Promise<PaymentResult> {
    // Implementación para criptomonedas
  }
}

// Fácil agregar nuevos métodos de pago sin modificar código existente
class PaymentService {
  constructor(private processors: PaymentProcessor[]) {}

  async processPayment(method: string, amount: number): Promise<PaymentResult> {
    const processor = this.processors.find(p => p.constructor.name.toLowerCase().includes(method));
    if (!processor) {
      throw new Error(`Payment method ${method} not supported`);
    }
    return processor.processPayment(amount);
  }
}
```

### **3. Liskov Substitution Principle (LSP)**
```typescript
// ✅ Aplicando LSP
interface UserRepository {
  findById(id: string): Promise<User | null>;
  save(user: User): Promise<User>;
  delete(id: string): Promise<void>;
}

class MongoUserRepository implements UserRepository {
  async findById(id: string): Promise<User | null> {
    // Implementación con MongoDB
  }

  async save(user: User): Promise<User> {
    // Implementación con MongoDB
  }

  async delete(id: string): Promise<void> {
    // Implementación con MongoDB
  }
}

class PostgresUserRepository implements UserRepository {
  async findById(id: string): Promise<User | null> {
    // Implementación con PostgreSQL
  }

  async save(user: User): Promise<User> {
    // Implementación con PostgreSQL
  }

  async delete(id: string): Promise<void> {
    // Implementación con PostgreSQL
  }
}

// Se pueden intercambiar sin problemas
class UserService {
  constructor(private userRepository: UserRepository) {}

  async getUser(id: string): Promise<User> {
    const user = await this.userRepository.findById(id);
    if (!user) {
      throw new Error('User not found');
    }
    return user;
  }
}
```

### **4. Interface Segregation Principle (ISP)**
```typescript
// ❌ Violación del ISP
interface UserOperations {
  create(user: User): Promise<User>;
  read(id: string): Promise<User>;
  update(id: string, user: User): Promise<User>;
  delete(id: string): Promise<void>;
  sendEmail(email: string): Promise<void>;
  generateReport(): Promise<Report>;
}

// ✅ Aplicando ISP
interface UserRepository {
  create(user: User): Promise<User>;
  read(id: string): Promise<User>;
  update(id: string, user: User): Promise<User>;
  delete(id: string): Promise<void>;
}

interface EmailService {
  sendEmail(email: string): Promise<void>;
}

interface ReportGenerator {
  generateReport(): Promise<Report>;
}

// Las clases solo implementan lo que necesitan
class MongoUserRepository implements UserRepository {
  // Solo implementa métodos de repositorio
}

class EmailServiceImpl implements EmailService {
  // Solo implementa métodos de email
}

class ReportGeneratorImpl implements ReportGenerator {
  // Solo implementa métodos de reportes
}
```

### **5. Dependency Inversion Principle (DIP)**
```typescript
// ✅ Aplicando DIP
interface UserRepository {
  findById(id: string): Promise<User | null>;
  save(user: User): Promise<User>;
}

interface EmailService {
  sendEmail(to: string, subject: string, body: string): Promise<void>;
}

interface Logger {
  log(level: string, message: string): void;
}

// Caso de uso depende de abstracciones, no de implementaciones concretas
class CreateUserUseCase {
  constructor(
    private readonly userRepository: UserRepository,
    private readonly emailService: EmailService,
    private readonly logger: Logger
  ) {}

  async execute(userData: CreateUserRequest): Promise<CreateUserResponse> {
    try {
      // Lógica de negocio
      const user = new UserEntity(/* ... */);
      const savedUser = await this.userRepository.save(user);
      
      await this.emailService.sendEmail(
        user.email,
        'Welcome!',
        'Your account has been created successfully.'
      );

      this.logger.log('info', `User created: ${user.id}`);
      
      return { /* ... */ };
    } catch (error) {
      this.logger.log('error', `Failed to create user: ${error.message}`);
      throw error;
    }
  }
}

// Inyección de dependencias
class Container {
  static createUserUseCase(): CreateUserUseCase {
    return new CreateUserUseCase(
      new MongoUserRepository(),
      new EmailServiceImpl(),
      new WinstonLogger()
    );
  }
}
```

---

## 🏗️ Estructura de Directorios

```
src/
├── domain/                    # Capa de dominio
│   ├── entities/             # Entidades de negocio
│   ├── value-objects/        # Objetos de valor
│   ├── repositories/         # Interfaces de repositorio
│   ├── services/             # Servicios de dominio
│   └── events/               # Eventos de dominio
├── application/               # Capa de aplicación
│   ├── use-cases/            # Casos de uso
│   ├── dto/                  # Data Transfer Objects
│   └── interfaces/            # Interfaces de aplicación
├── infrastructure/            # Capa de infraestructura
│   ├── express/               # Configuración de Express
│   ├── database/              # Implementaciones de base de datos
│   ├── external-services/     # Servicios externos
│   └── logging/               # Implementación de logging
└── shared/                    # Código compartido
    ├── errors/                # Clases de error
    ├── utils/                 # Utilidades
    └── types/                 # Tipos compartidos
```

---

## 🧪 Testing de Arquitectura

### **Testing de Principios SOLID**
```typescript
// tests/architecture/solid-principles.test.ts
import { UserService } from '../../src/application/services/UserService';
import { MockUserRepository } from '../mocks/MockUserRepository';
import { MockEmailService } from '../mocks/MockEmailService';

describe('SOLID Principles Testing', () => {
  describe('Single Responsibility Principle', () => {
    test('UserService should only handle user business logic', () => {
      const userService = new UserService(
        new MockUserRepository(),
        new MockEmailService()
      );

      // Verificar que UserService no maneja logging, email, etc.
      expect(userService.constructor.name).toBe('UserService');
    });
  });

  describe('Open/Closed Principle', () => {
    test('should support new payment methods without modification', () => {
      // Test que verifica que se pueden agregar nuevos métodos de pago
      // sin modificar el código existente
    });
  });

  describe('Liskov Substitution Principle', () => {
    test('should work with different repository implementations', () => {
      const mongoRepo = new MockUserRepository();
      const postgresRepo = new MockUserRepository();
      
      const service1 = new UserService(mongoRepo, new MockEmailService());
      const service2 = new UserService(postgresRepo, new MockEmailService());

      // Ambos servicios deberían funcionar igual
      expect(service1).toBeDefined();
      expect(service2).toBeDefined();
    });
  });
});
```

---

## 📚 Próximos Pasos

### **Después de implementar Clean Architecture:**

1. ✅ **Principios SOLID** implementados
2. ✅ **Separación de capas** implementada
3. ✅ **Inversión de dependencias** implementada
4. ✅ **Testing de arquitectura** implementado

### **Próximo paso:**
- [Implementar Domain-Driven Design](02-domain-driven-design.md)

---

## 🔗 Recursos Adicionales

### **Documentación:**
- [Clean Architecture by Uncle Bob](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [SOLID Principles](https://en.wikipedia.org/wiki/SOLID)
- [Dependency Injection](https://en.wikipedia.org/wiki/Dependency_injection)
- [Express.js Best Practices](https://expressjs.com/en/advanced/best-practices-performance.html)

---

*Contenido del Módulo 7: Arquitectura Empresarial*
*Archivo: 01-clean-architecture.md*
