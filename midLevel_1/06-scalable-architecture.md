# 🏗️ Arquitectura Escalable

## 🎯 Objetivo

Implementar una arquitectura modular y escalable que permita el crecimiento horizontal y vertical de las APIs, siguiendo principios de Clean Architecture y patrones de diseño escalables.

---

## 🔧 Principios de Arquitectura

### **¿Por qué arquitectura escalable?**

✅ **Modularidad** - Componentes independientes y reutilizables  
✅ **Escalabilidad** - Crecimiento horizontal y vertical  
✅ **Mantenibilidad** - Código organizado y fácil de mantener  
✅ **Testabilidad** - Componentes aislados y testeables  
✅ **Flexibilidad** - Fácil adaptación a nuevos requerimientos  

---

## 🚀 Implementación de la Arquitectura

### **1. Estructura de Directorios**

```javascript
// src/
// ├── config/           # Configuraciones
// ├── controllers/      # Controladores de la API
// ├── services/         # Lógica de negocio
// ├── repositories/     # Acceso a datos
// ├── models/           # Modelos de datos
// ├── middleware/       # Middleware personalizado
// ├── routes/           # Definición de rutas
// ├── utils/            # Utilidades y helpers
// ├── validators/       # Validaciones
// ├── errors/           # Manejo de errores
// ├── types/            # Tipos y interfaces (TypeScript)
// └── tests/            # Tests unitarios e integración

// Estructura recomendada para escalabilidad
const projectStructure = {
  src: {
    config: {
      database: 'Configuración de bases de datos',
      redis: 'Configuración de Redis',
      email: 'Configuración de email',
      aws: 'Configuración de AWS',
      stripe: 'Configuración de Stripe'
    },
    controllers: {
      v1: 'Controladores versión 1',
      v2: 'Controladores versión 2',
      base: 'Controladores base reutilizables'
    },
    services: {
      auth: 'Servicios de autenticación',
      user: 'Servicios de usuario',
      product: 'Servicios de producto',
      order: 'Servicios de orden',
      payment: 'Servicios de pago',
      notification: 'Servicios de notificación'
    },
    repositories: {
      user: 'Repositorio de usuarios',
      product: 'Repositorio de productos',
      order: 'Repositorio de órdenes',
      base: 'Repositorio base'
    },
    models: {
      user: 'Modelo de usuario',
      product: 'Modelo de producto',
      order: 'Modelo de orden',
      audit: 'Modelo de auditoría'
    },
    middleware: {
      auth: 'Middleware de autenticación',
      validation: 'Middleware de validación',
      rateLimit: 'Middleware de rate limiting',
      cors: 'Middleware de CORS',
      compression: 'Middleware de compresión'
    },
    routes: {
      v1: 'Rutas versión 1',
      v2: 'Rutas versión 2',
      health: 'Rutas de health check',
      metrics: 'Rutas de métricas'
    },
    utils: {
      logger: 'Utilidades de logging',
      crypto: 'Utilidades de criptografía',
      email: 'Utilidades de email',
      file: 'Utilidades de archivos',
      date: 'Utilidades de fechas'
    },
    validators: {
      user: 'Validadores de usuario',
      product: 'Validadores de producto',
      order: 'Validadores de orden',
      common: 'Validadores comunes'
    },
    errors: {
      AppError: 'Clase base de errores',
      DomainErrors: 'Errores específicos del dominio',
      ValidationErrors: 'Errores de validación'
    },
    types: {
      user: 'Tipos de usuario',
      product: 'Tipos de producto',
      order: 'Tipos de orden',
      common: 'Tipos comunes'
    },
    tests: {
      unit: 'Tests unitarios',
      integration: 'Tests de integración',
      e2e: 'Tests end-to-end',
      fixtures: 'Datos de prueba'
    }
  }
};
```

---

## 🏛️ Clean Architecture

### **1. Capa de Entidades (Entities)**

```javascript
// src/entities/User.js
class User {
  constructor(data) {
    this.id = data.id || null;
    this.email = data.email;
    this.firstName = data.firstName;
    this.lastName = data.lastName;
    this.password = data.password;
    this.role = data.role || 'user';
    this.isActive = data.isActive !== undefined ? data.isActive : true;
    this.isVerified = data.isVerified !== undefined ? data.isVerified : false;
    this.createdAt = data.createdAt || new Date();
    this.updatedAt = data.updatedAt || new Date();
  }
  
  // Métodos de negocio
  getFullName() {
    return `${this.firstName} ${this.lastName}`;
  }
  
  isAdmin() {
    return this.role === 'admin';
  }
  
  canAccess(resource) {
    if (this.isAdmin()) return true;
    
    const permissions = {
      'user:read': ['user', 'admin', 'moderator'],
      'user:write': ['admin'],
      'product:read': ['user', 'admin', 'moderator'],
      'product:write': ['admin', 'moderator'],
      'order:read': ['user', 'admin', 'moderator'],
      'order:write': ['admin']
    };
    
    return permissions[resource]?.includes(this.role) || false;
  }
  
  // Validaciones de negocio
  validate() {
    const errors = [];
    
    if (!this.email || !this.email.includes('@')) {
      errors.push('Email inválido');
    }
    
    if (!this.firstName || this.firstName.length < 2) {
      errors.push('Nombre debe tener al menos 2 caracteres');
    }
    
    if (!this.lastName || this.lastName.length < 2) {
      errors.push('Apellido debe tener al menos 2 caracteres');
    }
    
    if (!this.password || this.password.length < 8) {
      errors.push('Contraseña debe tener al menos 8 caracteres');
    }
    
    return errors;
  }
  
  // Métodos de transformación
  toJSON() {
    const { password, ...userData } = this;
    return userData;
  }
  
  toPublicJSON() {
    const { password, email, ...publicData } = this;
    return publicData;
  }
  
  // Métodos de actualización
  update(data) {
    Object.keys(data).forEach(key => {
      if (key !== 'id' && key !== 'createdAt' && this.hasOwnProperty(key)) {
        this[key] = data[key];
      }
    });
    this.updatedAt = new Date();
  }
}

module.exports = User;
```

### **2. Capa de Casos de Uso (Use Cases)**

```javascript
// src/useCases/user/CreateUserUseCase.js
const User = require('../../entities/User');
const UserRepository = require('../../repositories/UserRepository');
const PasswordService = require('../../services/PasswordService');
const EmailService = require('../../services/EmailService');
const { logger } = require('../../utils/logger');

class CreateUserUseCase {
  constructor(userRepository, passwordService, emailService) {
    this.userRepository = userRepository;
    this.passwordService = passwordService;
    this.emailService = emailService;
  }
  
  async execute(userData) {
    try {
      // 1. Validar datos de entrada
      const validationErrors = this.validateInput(userData);
      if (validationErrors.length > 0) {
        throw new Error(`Validation failed: ${validationErrors.join(', ')}`);
      }
      
      // 2. Verificar si el usuario ya existe
      const existingUser = await this.userRepository.findByEmail(userData.email);
      if (existingUser) {
        throw new Error('User already exists');
      }
      
      // 3. Crear entidad de usuario
      const user = new User(userData);
      
      // 4. Hashear contraseña
      const hashedPassword = await this.passwordService.hash(userData.password);
      user.password = hashedPassword;
      
      // 5. Guardar usuario en base de datos
      const savedUser = await this.userRepository.create(user);
      
      // 6. Enviar email de bienvenida (asíncrono)
      this.sendWelcomeEmail(savedUser).catch(error => {
        logger.warn('Failed to send welcome email', { userId: savedUser.id, error: error.message });
      });
      
      // 7. Log de auditoría
      logger.info('User created successfully', {
        userId: savedUser.id,
        email: savedUser.email,
        role: savedUser.role
      });
      
      return savedUser.toJSON();
      
    } catch (error) {
      logger.error('Failed to create user', {
        email: userData.email,
        error: error.message
      });
      throw error;
    }
  }
  
  validateInput(userData) {
    const errors = [];
    
    if (!userData.email) errors.push('Email is required');
    if (!userData.firstName) errors.push('First name is required');
    if (!userData.lastName) errors.push('Last name is required');
    if (!userData.password) errors.push('Password is required');
    
    if (userData.email && !userData.email.includes('@')) {
      errors.push('Invalid email format');
    }
    
    if (userData.password && userData.password.length < 8) {
      errors.push('Password must be at least 8 characters');
    }
    
    return errors;
  }
  
  async sendWelcomeEmail(user) {
    const emailData = {
      to: user.email,
      subject: 'Welcome to Our Platform',
      template: 'welcome',
      data: {
        firstName: user.firstName,
        fullName: user.getFullName()
      }
    };
    
    await this.emailService.sendEmail(emailData);
  }
}

module.exports = CreateUserUseCase;
```

---

## 🔄 Patrones de Diseño

### **1. Patrón Repository**

```javascript
// src/repositories/BaseRepository.js
class BaseRepository {
  constructor(model) {
    this.model = model;
    this.modelName = model.modelName;
  }
  
  // Operaciones CRUD básicas
  async create(data) {
    try {
      const entity = new this.model(data);
      const savedEntity = await entity.save();
      
      logger.info(`${this.modelName} created`, {
        id: savedEntity._id,
        operation: 'create'
      });
      
      return savedEntity;
    } catch (error) {
      logger.error(`Failed to create ${this.modelName}`, {
        error: error.message,
        data
      });
      throw error;
    }
  }
  
  async findById(id, populate = '') {
    try {
      let query = this.model.findById(id);
      
      if (populate) {
        const populateFields = populate.split(',').map(field => field.trim());
        query = query.populate(populateFields);
      }
      
      const entity = await query.exec();
      
      if (!entity) {
        throw new Error(`${this.modelName} not found`);
      }
      
      return entity;
    } catch (error) {
      logger.error(`Failed to find ${this.modelName} by ID`, {
        id,
        error: error.message
      });
      throw error;
    }
  }
  
  async findOne(filter, populate = '') {
    try {
      let query = this.model.findOne(filter);
      
      if (populate) {
        const populateFields = populate.split(',').map(field => field.trim());
        query = query.populate(populateFields);
      }
      
      return await query.exec();
    } catch (error) {
      logger.error(`Failed to find ${this.modelName}`, {
        filter,
        error: error.message
      });
      throw error;
    }
  }
  
  async find(filter = {}, options = {}) {
    try {
      const {
        sort = '-createdAt',
        limit = 10,
        skip = 0,
        populate = '',
        select = ''
      } = options;
      
      let query = this.model.find(filter);
      
      if (select) {
        query = query.select(select);
      }
      
      if (populate) {
        const populateFields = populate.split(',').map(field => field.trim());
        query = query.populate(populateFields);
      }
      
      query = query.sort(sort).skip(skip).limit(limit);
      
      const [entities, total] = await Promise.all([
        query.exec(),
        this.model.countDocuments(filter)
      ]);
      
      return {
        entities,
        total,
        page: Math.floor(skip / limit) + 1,
        totalPages: Math.ceil(total / limit),
        hasNextPage: skip + limit < total,
        hasPrevPage: skip > 0
      };
    } catch (error) {
      logger.error(`Failed to find ${this.modelName}s`, {
        filter,
        options,
        error: error.message
      });
      throw error;
    }
  }
  
  async update(id, data) {
    try {
      const updatedEntity = await this.model.findByIdAndUpdate(
        id,
        { ...data, updatedAt: new Date() },
        { new: true, runValidators: true }
      );
      
      if (!updatedEntity) {
        throw new Error(`${this.modelName} not found`);
      }
      
      logger.info(`${this.modelName} updated`, {
        id,
        operation: 'update'
      });
      
      return updatedEntity;
    } catch (error) {
      logger.error(`Failed to update ${this.modelName}`, {
        id,
        error: error.message
      });
      throw error;
    }
  }
  
  async delete(id) {
    try {
      const deletedEntity = await this.model.findByIdAndDelete(id);
      
      if (!deletedEntity) {
        throw new Error(`${this.modelName} not found`);
      }
      
      logger.info(`${this.modelName} deleted`, {
        id,
        operation: 'delete'
      });
      
      return deletedEntity;
    } catch (error) {
      logger.error(`Failed to delete ${this.modelName}`, {
        id,
        error: error.message
      });
      throw error;
    }
  }
  
  async softDelete(id) {
    try {
      const deletedEntity = await this.model.findByIdAndUpdate(
        id,
        { 
          isDeleted: true, 
          deletedAt: new Date(),
          updatedAt: new Date()
        },
        { new: true }
      );
      
      if (!deletedEntity) {
        throw new Error(`${this.modelName} not found`);
      }
      
      logger.info(`${this.modelName} soft deleted`, {
        id,
        operation: 'softDelete'
      });
      
      return deletedEntity;
    } catch (error) {
      logger.error(`Failed to soft delete ${this.modelName}`, {
        id,
        error: error.message
      });
      throw error;
    }
  }
  
  // Operaciones en lote
  async createMany(entities) {
    try {
      const createdEntities = await this.model.insertMany(entities);
      
      logger.info(`Multiple ${this.modelName}s created`, {
        count: createdEntities.length,
        operation: 'createMany'
      });
      
      return createdEntities;
    } catch (error) {
      logger.error(`Failed to create multiple ${this.modelName}s`, {
        count: entities.length,
        error: error.message
      });
      throw error;
    }
  }
  
  async updateMany(filter, update) {
    try {
      const result = await this.model.updateMany(
        filter,
        { ...update, updatedAt: new Date() }
      );
      
      logger.info(`Multiple ${this.modelName}s updated`, {
        matched: result.matchedCount,
        modified: result.modifiedCount,
        operation: 'updateMany'
      });
      
      return result;
    } catch (error) {
      logger.error(`Failed to update multiple ${this.modelName}s`, {
        filter,
        error: error.message
      });
      throw error;
    }
  }
  
  // Operaciones de agregación
  async aggregate(pipeline) {
    try {
      return await this.model.aggregate(pipeline);
    } catch (error) {
      logger.error(`Failed to aggregate ${this.modelName}s`, {
        pipeline,
        error: error.message
      });
      throw error;
    }
  }
  
  // Operaciones de búsqueda de texto
  async searchText(query, options = {}) {
    try {
      const {
        sort = { score: { $meta: 'textScore' } },
        limit = 10,
        skip = 0
      } = options;
      
      const results = await this.model.find(
        { $text: { $search: query } },
        { score: { $meta: 'textScore' } }
      )
      .sort(sort)
      .skip(skip)
      .limit(limit);
      
      return results;
    } catch (error) {
      logger.error(`Failed to search ${this.modelName}s`, {
        query,
        error: error.message
      });
      throw error;
    }
  }
}

module.exports = BaseRepository;
```

---

## 🔌 Inyección de Dependencias

### **1. Container de Dependencias**

```javascript
// src/container/DependencyContainer.js
class DependencyContainer {
  constructor() {
    this.services = new Map();
    this.singletons = new Map();
  }
  
  // Registrar servicio
  register(name, factory, options = {}) {
    const { singleton = false } = options;
    
    if (singleton) {
      this.singletons.set(name, factory);
    } else {
      this.services.set(name, factory);
    }
  }
  
  // Resolver dependencia
  resolve(name) {
    // Verificar si es singleton
    if (this.singletons.has(name)) {
      const factory = this.singletons.get(name);
      return factory(this);
    }
    
    // Verificar si es servicio regular
    if (this.services.has(name)) {
      const factory = this.services.get(name);
      return factory(this);
    }
    
    throw new Error(`Service '${name}' not registered`);
  }
  
  // Verificar si existe
  has(name) {
    return this.services.has(name) || this.singletons.has(name);
  }
  
  // Limpiar contenedor
  clear() {
    this.services.clear();
    this.singletons.clear();
  }
}

// Instancia global del contenedor
const container = new DependencyContainer();

// Registrar servicios
container.register('UserRepository', (container) => {
  const User = require('../models/User');
  const BaseRepository = require('../repositories/BaseRepository');
  return new BaseRepository(User);
}, { singleton: true });

container.register('PasswordService', (container) => {
  const bcrypt = require('bcrypt');
  return {
    hash: async (password) => await bcrypt.hash(password, 12),
    compare: async (password, hash) => await bcrypt.compare(password, hash)
  };
}, { singleton: true });

container.register('EmailService', (container) => {
  const nodemailer = require('nodemailer');
  return {
    sendEmail: async (emailData) => {
      // Implementación del servicio de email
      console.log('Sending email:', emailData);
    }
  };
}, { singleton: true });

container.register('CreateUserUseCase', (container) => {
  const CreateUserUseCase = require('../useCases/user/CreateUserUseCase');
  return new CreateUserUseCase(
    container.resolve('UserRepository'),
    container.resolve('PasswordService'),
    container.resolve('EmailService')
  );
});

module.exports = container;
```

---

## 📚 Próximos Pasos

### **Después de completar la arquitectura escalable:**

1. ✅ **Estructura de directorios** implementada
2. ✅ **Clean Architecture** implementada
3. ✅ **Patrones de diseño** implementados
4. ✅ **Inyección de dependencias** configurada

### **Próximo paso:**
- [Implementar ejercicios prácticos](07-exercises.md)

---

## 🔗 Recursos Adicionales

### **Documentación:**
- [Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [Repository Pattern](https://martinfowler.com/eaaCatalog/repository.html)
- [Dependency Injection](https://martinfowler.com/articles/injection.html)

---

*Contenido del Módulo 4: APIs RESTful Avanzadas*
*Archivo: 06-scalable-architecture.md*
