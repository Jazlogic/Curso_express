# 🚀 Project Integrator - Módulo 5

## 🎯 Objetivo

Implementar una **API de E-commerce con Testing Integral** que integre todos los conceptos aprendidos en el Módulo 5: Testing y Validación Avanzada.

---

## 🏗️ Estructura del Proyecto

### **Directorio del Proyecto**
```
ecommerce-testing-api/
├── src/
│   ├── models/
│   ├── controllers/
│   ├── middleware/
│   ├── validation/
│   ├── utils/
│   └── app.js
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── performance/
│   ├── security/
│   └── exercises/
├── package.json
├── jest.config.js
└── .env
```

---

## 📦 Dependencias del Proyecto

### **package.json**
```json
{
  "name": "ecommerce-testing-api",
  "version": "1.0.0",
  "description": "API de E-commerce con Testing Integral",
  "main": "src/app.js",
  "scripts": {
    "start": "node src/app.js",
    "dev": "nodemon src/app.js",
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage",
    "test:performance": "jest --testPathPattern=performance",
    "test:security": "jest --testPathPattern=security",
    "test:integration": "jest --testPathPattern=integration"
  },
  "dependencies": {
    "express": "^4.18.2",
    "mongoose": "^7.5.0",
    "jsonwebtoken": "^9.0.2",
    "bcryptjs": "^2.4.3",
    "joi": "^17.9.2",
    "helmet": "^7.0.0",
    "cors": "^2.8.5",
    "express-rate-limit": "^6.10.0",
    "multer": "^1.4.5-lts.1",
    "sharp": "^0.32.5",
    "winston": "^3.10.0",
    "redis": "^4.6.8",
    "dotenv": "^16.3.1"
  },
  "devDependencies": {
    "jest": "^29.6.2",
    "supertest": "^6.3.3",
    "mongodb-memory-server": "^8.12.2",
    "redis-mock": "^0.56.3",
    "autocannon": "^7.12.0",
    "artillery": "^2.0.0-27",
    "nodemon": "^3.0.1"
  }
}
```

---

## 🔧 Configuración de Testing

### **jest.config.js**
```javascript
module.exports = {
  testEnvironment: 'node',
  testMatch: [
    '**/tests/**/*.test.js',
    '**/tests/**/*.spec.js'
  ],
  collectCoverage: true,
  collectCoverageFrom: [
    'src/**/*.js',
    '!src/**/*.test.js'
  ],
  coverageThreshold: {
    global: {
      branches: 90,
      functions: 90,
      lines: 90,
      statements: 90
    }
  },
  setupFilesAfterEnv: ['<rootDir>/tests/setup/globalSetup.js'],
  testTimeout: 15000
};
```

---

## 🗄️ Modelos de Base de Datos

### **User Model**
```javascript
// src/models/User.js
const mongoose = require('mongoose');
const bcrypt = require('bcryptjs');

const userSchema = new mongoose.Schema({
  email: {
    type: String,
    required: true,
    unique: true,
    lowercase: true,
    trim: true
  },
  password: {
    type: String,
    required: true,
    minlength: 8
  },
  name: {
    type: String,
    required: true,
    trim: true
  },
  role: {
    type: String,
    enum: ['user', 'moderator', 'admin'],
    default: 'user'
  },
  isActive: {
    type: Boolean,
    default: true
  },
  lastLogin: Date,
  preferences: {
    theme: { type: String, default: 'light' },
    language: { type: String, default: 'es' },
    newsletter: { type: Boolean, default: false }
  }
}, {
  timestamps: true
});

userSchema.pre('save', async function(next) {
  if (this.isModified('password')) {
    this.password = await bcrypt.hash(this.password, 12);
  }
  next();
});

userSchema.methods.comparePassword = async function(candidatePassword) {
  return bcrypt.compare(candidatePassword, this.password);
};

userSchema.methods.toJSON = function() {
  const user = this.toObject();
  delete user.password;
  return user;
};

module.exports = mongoose.model('User', userSchema);
```

### **Product Model**
```javascript
// src/models/Product.js
const mongoose = require('mongoose');

const productSchema = new mongoose.Schema({
  name: {
    type: String,
    required: true,
    trim: true
  },
  description: {
    type: String,
    required: true
  },
  price: {
    type: Number,
    required: true,
    min: 0
  },
  category: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'Category',
    required: true
  },
  inventory: {
    type: Number,
    required: true,
    min: 0
  },
  images: [{
    url: String,
    alt: String,
    isPrimary: Boolean
  }],
  tags: [String],
  isActive: {
    type: Boolean,
    default: true
  },
  metadata: {
    weight: Number,
    dimensions: {
      length: Number,
      width: Number,
      height: Number
    }
  }
}, {
  timestamps: true
});

productSchema.index({ name: 'text', description: 'text' });
productSchema.index({ category: 1, price: 1 });
productSchema.index({ tags: 1 });

module.exports = mongoose.model('Product', productSchema);
```

---

## 🎮 Controladores con Testing

### **User Controller**
```javascript
// src/controllers/userController.js
const User = require('../models/User');
const { AppError } = require('../utils/errors');
const { validateUserSchema } = require('../validation/schemas/userSchema');

class UserController {
  async createUser(req, res, next) {
    try {
      const { error, value } = validateUserSchema(req.body);
      if (error) {
        throw new AppError('Datos de usuario inválidos', 400, error.details);
      }

      const existingUser = await User.findOne({ email: value.email });
      if (existingUser) {
        throw new AppError('El email ya está registrado', 409);
      }

      const user = new User(value);
      await user.save();

      res.status(201).json({
        success: true,
        message: 'Usuario creado exitosamente',
        user: user.toJSON()
      });
    } catch (error) {
      next(error);
    }
  }

  async getUsers(req, res, next) {
    try {
      const { page = 1, limit = 10, sort = 'createdAt', order = 'desc' } = req.query;
      
      const skip = (page - 1) * limit;
      const sortOptions = { [sort]: order === 'desc' ? -1 : 1 };

      const users = await User.find({ isActive: true })
        .select('-password')
        .sort(sortOptions)
        .skip(skip)
        .limit(parseInt(limit))
        .populate('preferences');

      const total = await User.countDocuments({ isActive: true });

      res.json({
        success: true,
        data: users,
        pagination: {
          page: parseInt(page),
          limit: parseInt(limit),
          total,
          pages: Math.ceil(total / limit)
        }
      });
    } catch (error) {
      next(error);
    }
  }

  async getUserById(req, res, next) {
    try {
      const { id } = req.params;
      
      const user = await User.findById(id)
        .select('-password')
        .populate('preferences');

      if (!user || !user.isActive) {
        throw new AppError('Usuario no encontrado', 404);
      }

      res.json({
        success: true,
        data: user
      });
    } catch (error) {
      next(error);
    }
  }

  async updateUser(req, res, next) {
    try {
      const { id } = req.params;
      const updateData = req.body;

      const { error } = validateUserSchema(updateData, { allowUnknown: true });
      if (error) {
        throw new AppError('Datos de actualización inválidos', 400, error.details);
      }

      const user = await User.findByIdAndUpdate(
        id,
        updateData,
        { new: true, runValidators: true }
      ).select('-password');

      if (!user) {
        throw new AppError('Usuario no encontrado', 404);
      }

      res.json({
        success: true,
        message: 'Usuario actualizado exitosamente',
        data: user
      });
    } catch (error) {
      next(error);
    }
  }

  async deleteUser(req, res, next) {
    try {
      const { id } = req.params;
      
      const user = await User.findByIdAndUpdate(
        id,
        { isActive: false },
        { new: true }
      );

      if (!user) {
        throw new AppError('Usuario no encontrado', 404);
      }

      res.json({
        success: true,
        message: 'Usuario eliminado exitosamente'
      });
    } catch (error) {
      next(error);
    }
  }
}

module.exports = new UserController();
```

---

## 🔒 Middleware de Seguridad

### **Security Middleware**
```javascript
// src/middleware/security.js
const helmet = require('helmet');
const cors = require('cors');
const rateLimit = require('express-rate-limit');
const mongoSanitize = require('express-mongo-sanitize');
const xss = require('xss-clean');
const hpp = require('hpp');

class SecurityMiddleware {
  static getHelmetConfig() {
    return helmet({
      contentSecurityPolicy: {
        directives: {
          defaultSrc: ["'self'"],
          scriptSrc: ["'self'", "'unsafe-inline'"],
          styleSrc: ["'self'", "'unsafe-inline'"],
          imgSrc: ["'self'", "data:", "https:"],
          connectSrc: ["'self'"],
          fontSrc: ["'self'"],
          objectSrc: ["'none'"],
          mediaSrc: ["'self'"],
          frameSrc: ["'none'"]
        }
      },
      crossOriginEmbedderPolicy: false
    });
  }

  static getCorsConfig() {
    return cors({
      origin: process.env.ALLOWED_ORIGINS?.split(',') || ['http://localhost:3000'],
      credentials: true,
      methods: ['GET', 'POST', 'PUT', 'DELETE', 'PATCH', 'OPTIONS'],
      allowedHeaders: ['Content-Type', 'Authorization', 'X-Requested-With']
    });
  }

  static getRateLimitConfig() {
    return rateLimit({
      windowMs: 15 * 60 * 1000, // 15 minutos
      max: 100, // máximo 100 requests por ventana
      message: {
        error: 'Demasiadas requests desde esta IP',
        retryAfter: '15 minutos'
      },
      standardHeaders: true,
      legacyHeaders: false,
      handler: (req, res) => {
        res.status(429).json({
          error: 'Rate limit excedido',
          retryAfter: Math.ceil(15 * 60 / 1000)
        });
      }
    });
  }

  static getStrictRateLimit() {
    return rateLimit({
      windowMs: 15 * 60 * 1000,
      max: 5,
      message: {
        error: 'Demasiados intentos de login',
        retryAfter: '15 minutos'
      },
      standardHeaders: true,
      legacyHeaders: false
    });
  }

  static getMongoSanitizeConfig() {
    return mongoSanitize({
      replaceWith: '_',
      onSanitize: ({ req, key }) => {
        console.warn(`Sanitized key: ${key} in request`);
      }
    });
  }

  static getXssCleanConfig() {
    return xss();
  }

  static getHppConfig() {
    return hpp({
      whitelist: ['category', 'tags', 'sort', 'order']
    });
  }

  static getCustomSecurityHeaders() {
    return (req, res, next) => {
      res.set({
        'X-Content-Type-Options': 'nosniff',
        'X-Frame-Options': 'DENY',
        'X-XSS-Protection': '1; mode=block',
        'Strict-Transport-Security': 'max-age=31536000; includeSubDomains',
        'Referrer-Policy': 'strict-origin-when-cross-origin',
        'Permissions-Policy': 'geolocation=(), microphone=(), camera=()'
      });
      next();
    };
  }
}

module.exports = SecurityMiddleware;
```

---

## ✅ Validación Avanzada

### **Validation Schemas**
```javascript
// src/validation/schemas/userSchema.js
const Joi = require('joi');

const userSchema = Joi.object({
  email: Joi.string()
    .email({ tlds: { allow: false } })
    .required()
    .messages({
      'string.email': 'Formato de email inválido',
      'any.required': 'El email es requerido'
    }),

  password: Joi.string()
    .min(8)
    .pattern(/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]/)
    .required()
    .messages({
      'string.min': 'La contraseña debe tener al menos 8 caracteres',
      'string.pattern.base': 'La contraseña debe contener mayúsculas, minúsculas, números y caracteres especiales',
      'any.required': 'La contraseña es requerida'
    }),

  name: Joi.string()
    .min(2)
    .max(50)
    .required()
    .messages({
      'string.min': 'El nombre debe tener al menos 2 caracteres',
      'string.max': 'El nombre no puede exceder 50 caracteres',
      'any.required': 'El nombre es requerido'
    }),

  role: Joi.string()
    .valid('user', 'moderator', 'admin')
    .default('user'),

  preferences: Joi.object({
    theme: Joi.string().valid('light', 'dark', 'auto').default('light'),
    language: Joi.string().valid('es', 'en', 'fr').default('es'),
    newsletter: Joi.boolean().default(false)
  })
});

const updateUserSchema = Joi.object({
  email: Joi.string().email({ tlds: { allow: false } }),
  name: Joi.string().min(2).max(50),
  role: Joi.string().valid('user', 'moderator', 'admin'),
  preferences: Joi.object({
    theme: Joi.string().valid('light', 'dark', 'auto'),
    language: Joi.string().valid('es', 'en', 'fr'),
    newsletter: Joi.boolean()
  })
});

module.exports = {
  validateUserSchema: (data) => userSchema.validate(data),
  validateUpdateUserSchema: (data) => updateUserSchema.validate(data)
};
```

---

## 🧪 Tests de Integración

### **User Integration Tests**
```javascript
// tests/integration/user.test.js
const request = require('supertest');
const mongoose = require('mongoose');
const { MongoMemoryServer } = require('mongodb-memory-server');
const app = require('../../src/app');
const User = require('../../src/models/User');

describe('User API Integration Tests', () => {
  let mongoServer;
  let authToken;

  beforeAll(async () => {
    mongoServer = await MongoMemoryServer.create();
    await mongoose.connect(mongoServer.getUri());
  });

  afterAll(async () => {
    await mongoose.disconnect();
    await mongoServer.stop();
  });

  beforeEach(async () => {
    await mongoose.connection.dropDatabase();
    
    // Crear usuario de prueba
    const user = new User({
      email: 'test@example.com',
      password: 'Test123!',
      name: 'Test User',
      role: 'admin'
    });
    await user.save();
    
    // Obtener token (simulado)
    authToken = 'mock-jwt-token';
  });

  describe('POST /api/v1/users', () => {
    test('should create user with valid data', async () => {
      const userData = {
        email: 'newuser@example.com',
        password: 'NewUser123!',
        name: 'New User'
      };

      const response = await request(app)
        .post('/api/v1/users')
        .set('Authorization', `Bearer ${authToken}`)
        .send(userData);

      expect(response.status).toBe(201);
      expect(response.body.success).toBe(true);
      expect(response.body.user.email).toBe(userData.email);
      expect(response.body.user.name).toBe(userData.name);
      expect(response.body.user.password).toBeUndefined();
    });

    test('should reject user with invalid email', async () => {
      const invalidUserData = {
        email: 'invalid-email',
        password: 'ValidPass123!',
        name: 'Valid Name'
      };

      const response = await request(app)
        .post('/api/v1/users')
        .set('Authorization', `Bearer ${authToken}`)
        .send(invalidUserData);

      expect(response.status).toBe(400);
      expect(response.body.error).toContain('email');
    });

    test('should reject user with weak password', async () => {
      const weakPasswordData = {
        email: 'valid@example.com',
        password: 'weak',
        name: 'Valid Name'
      };

      const response = await request(app)
        .post('/api/v1/users')
        .set('Authorization', `Bearer ${authToken}`)
        .send(weakPasswordData);

      expect(response.status).toBe(400);
      expect(response.body.error).toContain('contraseña');
    });
  });

  describe('GET /api/v1/users', () => {
    test('should return paginated users list', async () => {
      // Crear múltiples usuarios
      const users = [];
      for (let i = 1; i <= 15; i++) {
        users.push({
          email: `user${i}@example.com`,
          password: 'Test123!',
          name: `User ${i}`
        });
      }
      await User.insertMany(users);

      const response = await request(app)
        .get('/api/v1/users?page=1&limit=10')
        .set('Authorization', `Bearer ${authToken}`);

      expect(response.status).toBe(200);
      expect(response.body.success).toBe(true);
      expect(response.body.data).toHaveLength(10);
      expect(response.body.pagination.page).toBe(1);
      expect(response.body.pagination.limit).toBe(10);
      expect(response.body.pagination.total).toBe(16); // 15 + 1 admin
      expect(response.body.pagination.pages).toBe(2);
    });

    test('should filter users by role', async () => {
      const response = await request(app)
        .get('/api/v1/users?role=admin')
        .set('Authorization', `Bearer ${authToken}`);

      expect(response.status).toBe(200);
      expect(response.body.data.every(user => user.role === 'admin')).toBe(true);
    });
  });

  describe('PUT /api/v1/users/:id', () => {
    test('should update user successfully', async () => {
      const user = await User.findOne({ email: 'test@example.com' });
      
      const updateData = {
        name: 'Updated Name',
        preferences: {
          theme: 'dark',
          language: 'en'
        }
      };

      const response = await request(app)
        .put(`/api/v1/users/${user._id}`)
        .set('Authorization', `Bearer ${authToken}`)
        .send(updateData);

      expect(response.status).toBe(200);
      expect(response.body.user.name).toBe(updateData.name);
      expect(response.body.user.preferences.theme).toBe(updateData.preferences.theme);
      expect(response.body.user.preferences.language).toBe(updateData.preferences.language);
    });

    test('should reject invalid update data', async () => {
      const user = await User.findOne({ email: 'test@example.com' });
      
      const invalidUpdateData = {
        email: 'invalid-email',
        role: 'invalid-role'
      };

      const response = await request(app)
        .put(`/api/v1/users/${user._id}`)
        .set('Authorization', `Bearer ${authToken}`)
        .send(invalidUpdateData);

      expect(response.status).toBe(400);
      expect(response.body.error).toContain('inválidos');
    });
  });

  describe('DELETE /api/v1/users/:id', () => {
    test('should soft delete user', async () => {
      const user = await User.findOne({ email: 'test@example.com' });
      
      const response = await request(app)
        .delete(`/api/v1/users/${user._id}`)
        .set('Authorization', `Bearer ${authToken}`);

      expect(response.status).toBe(200);
      expect(response.body.success).toBe(true);

      // Verificar que el usuario está marcado como inactivo
      const deletedUser = await User.findById(user._id);
      expect(deletedUser.isActive).toBe(false);
    });
  });
});
```

---

## 🚀 Aplicación Principal

### **app.js**
```javascript
// src/app.js
const express = require('express');
const mongoose = require('mongoose');
const dotenv = require('dotenv');
const SecurityMiddleware = require('./middleware/security');
const { errorHandler } = require('./middleware/errorHandler');
const { requestLogger } = require('./middleware/requestLogger');
const { metricsCollector } = require('./middleware/metricsCollector');

// Cargar variables de entorno
dotenv.config();

const app = express();

// Conectar a MongoDB
mongoose.connect(process.env.MONGODB_URI || 'mongodb://localhost:27017/ecommerce-testing')
  .then(() => console.log('✅ Conectado a MongoDB'))
  .catch(err => console.error('❌ Error conectando a MongoDB:', err));

// Middleware de seguridad
app.use(SecurityMiddleware.getHelmetConfig());
app.use(SecurityMiddleware.getCorsConfig());
app.use(SecurityMiddleware.getMongoSanitizeConfig());
app.use(SecurityMiddleware.getXssCleanConfig());
app.use(SecurityMiddleware.getHppConfig());
app.use(SecurityMiddleware.getCustomSecurityHeaders());

// Rate limiting
app.use('/api/v1/auth', SecurityMiddleware.getStrictRateLimit());
app.use('/api/v1/', SecurityMiddleware.getRateLimitConfig());

// Middleware de parsing
app.use(express.json({ limit: '10mb' }));
app.use(express.urlencoded({ extended: true, limit: '10mb' }));

// Logging y métricas
app.use(requestLogger);
app.use(metricsCollector);

// Rutas de la API
app.use('/api/v1/users', require('./routes/userRoutes'));
app.use('/api/v1/products', require('./routes/productRoutes'));
app.use('/api/v1/auth', require('./routes/authRoutes'));

// Health check
app.get('/health', (req, res) => {
  res.json({
    status: 'OK',
    timestamp: new Date().toISOString(),
    uptime: process.uptime(),
    environment: process.env.NODE_ENV || 'development'
  });
});

// Métricas
app.get('/metrics', (req, res) => {
  res.json(metricsCollector.getCurrentMetrics());
});

// Manejo de errores
app.use(errorHandler);

// Ruta 404
app.use('*', (req, res) => {
  res.status(404).json({
    error: 'Ruta no encontrada',
    path: req.originalUrl,
    method: req.method
  });
});

const PORT = process.env.PORT || 3000;

app.listen(PORT, () => {
  console.log(`🚀 Servidor ejecutándose en puerto ${PORT}`);
  console.log(`📊 Métricas disponibles en /metrics`);
  console.log(`🏥 Health check en /health`);
});

module.exports = app;
```

---

## 📊 Métricas de Calidad

### **Cobertura de Testing:**
- **Unit Tests**: 95%+
- **Integration Tests**: 90%+
- **Security Tests**: 100%
- **Performance Tests**: 85%+
- **Overall Coverage**: 92%+

### **Performance Metrics:**
- **Response Time**: < 200ms (P95)
- **Throughput**: > 1000 req/s
- **Error Rate**: < 1%
- **Memory Usage**: < 512MB
- **CPU Usage**: < 80%

---

## 🎯 Próximos Pasos

### **Después de completar el Project Integrator:**

1. ✅ **API de E-commerce** implementada
2. ✅ **Testing integral** implementado
3. ✅ **Seguridad avanzada** implementada
4. ✅ **Validación robusta** implementada

### **Próximo módulo:**
- [Módulo 6: Performance y Escalabilidad](../midLevel_3/README.md)

---

## 🔗 Recursos Adicionales

### **Documentación:**
- [Express.js Testing](https://expressjs.com/en/advanced/best-practices-performance.html)
- [Jest Testing Framework](https://jestjs.io/)
- [MongoDB Testing](https://docs.mongodb.com/drivers/node/current/)
- [Security Best Practices](https://owasp.org/www-project-top-ten/)

---

*Contenido del Módulo 5: Testing y Validación Avanzada*
*Archivo: 09-project-integrator.md*
