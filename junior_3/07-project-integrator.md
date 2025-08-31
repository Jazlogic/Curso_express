# 🚀 Proyecto Integrador: API de E-commerce Segura

## 🎯 Objetivo

Crear una API completa de e-commerce que integre todos los conceptos aprendidos: autenticación JWT, OAuth, CRUD avanzado, seguridad, validación y base de datos.

---

## 📁 Estructura del Proyecto

```
ecommerce-api/
├── src/
│   ├── config/
│   │   ├── database.js
│   │   ├── redis.js
│   │   └── passport.js
│   ├── models/
│   │   ├── User.js
│   │   ├── Product.js
│   │   ├── Category.js
│   │   └── Order.js
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── userController.js
│   │   ├── productController.js
│   │   └── orderController.js
│   ├── middleware/
│   │   ├── auth.js
│   │   ├── security.js
│   │   ├── validation.js
│   │   └── audit.js
│   ├── routes/
│   │   ├── auth.js
│   │   ├── users.js
│   │   ├── products.js
│   │   └── orders.js
│   ├── validation/
│   │   └── schemas.js
│   └── utils/
│       ├── logger.js
│       └── helpers.js
├── tests/
├── uploads/
├── .env
├── package.json
└── server.js
```

---

## 🔧 Configuración Inicial

### **1. Dependencias del Proyecto**

```json
{
  "dependencies": {
    "express": "^4.18.2",
    "mongoose": "^7.5.0",
    "redis": "^4.6.8",
    "jsonwebtoken": "^9.0.2",
    "bcryptjs": "^2.4.3",
    "passport": "^0.6.0",
    "passport-google-oauth20": "^2.0.0",
    "passport-facebook": "^3.0.0",
    "passport-github2": "^0.1.12",
    "joi": "^17.9.2",
    "helmet": "^7.0.0",
    "cors": "^2.8.5",
    "express-rate-limit": "^6.10.0",
    "express-mongo-sanitize": "^2.2.0",
    "xss-clean": "^0.1.1",
    "hpp": "^0.2.3",
    "multer": "^1.4.5-lts.1",
    "sharp": "^0.32.5",
    "winston": "^3.10.0",
    "winston-daily-rotate-file": "^4.7.1"
  },
  "devDependencies": {
    "nodemon": "^3.0.1",
    "jest": "^29.6.2",
    "supertest": "^6.3.3"
  }
}
```

### **2. Variables de Entorno**

```env
# Servidor
NODE_ENV=development
PORT=3000

# Base de Datos
MONGODB_URI=mongodb://localhost:27017/ecommerce
REDIS_URL=redis://localhost:6379

# JWT
JWT_ACCESS_SECRET=your-super-secret-access-key
JWT_REFRESH_SECRET=your-super-secret-refresh-key
JWT_ISSUER=ecommerce-api

# OAuth
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
FACEBOOK_APP_ID=your-facebook-app-id
FACEBOOK_APP_SECRET=your-facebook-app-secret
GITHUB_CLIENT_ID=your-github-client-id
GITHUB_CLIENT_SECRET=your-github-client-secret

# Seguridad
SESSION_SECRET=your-session-secret
ALLOWED_ORIGINS=http://localhost:3000,http://localhost:3001
```

---

## 🗄️ Modelos de Base de Datos

### **1. Modelo de Usuario**

```javascript
// src/models/User.js
const mongoose = require('mongoose');
const bcrypt = require('bcryptjs');

const userSchema = new mongoose.Schema({
  firstName: {
    type: String,
    required: true,
    minlength: 2,
    maxlength: 50,
    trim: true
  },
  lastName: {
    type: String,
    required: true,
    minlength: 2,
    maxlength: 50,
    trim: true
  },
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
  role: {
    type: String,
    enum: ['user', 'admin', 'moderator'],
    default: 'user'
  },
  isActive: {
    type: Boolean,
    default: true
  },
  isVerified: {
    type: Boolean,
    default: false
  },
  oauth: {
    google: {
      id: String,
      accessToken: String,
      refreshToken: String
    },
    facebook: {
      id: String,
      accessToken: String,
      refreshToken: String
    },
    github: {
      id: String,
      accessToken: String,
      refreshToken: String
    }
  },
  preferences: {
    language: {
      type: String,
      enum: ['es', 'en', 'fr'],
      default: 'es'
    },
    notifications: {
      email: { type: Boolean, default: true },
      push: { type: Boolean, default: false }
    }
  }
}, {
  timestamps: true
});

// Hooks y métodos
userSchema.pre('save', async function(next) {
  if (!this.isModified('password')) return next();
  this.password = await bcrypt.hash(this.password, 12);
  next();
});

userSchema.methods.comparePassword = async function(candidatePassword) {
  return await bcrypt.compare(candidatePassword, this.password);
};

module.exports = mongoose.model('User', userSchema);
```

### **2. Modelo de Producto**

```javascript
// src/models/Product.js
const mongoose = require('mongoose');

const productSchema = new mongoose.Schema({
  name: {
    type: String,
    required: true,
    minlength: 3,
    maxlength: 200,
    trim: true
  },
  description: {
    type: String,
    required: true,
    minlength: 10,
    maxlength: 2000
  },
  price: {
    type: Number,
    required: true,
    min: 0,
    precision: 2
  },
  comparePrice: {
    type: Number,
    min: 0,
    precision: 2
  },
  sku: {
    type: String,
    unique: true,
    sparse: true,
    uppercase: true
  },
  categoryId: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'Category',
    required: true
  },
  brandId: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'Brand'
  },
  images: [{
    url: String,
    alt: String,
    isPrimary: Boolean
  }],
  variants: [{
    name: String,
    value: String,
    price: Number,
    sku: String,
    stock: Number
  }],
  stock: {
    type: Number,
    default: 0,
    min: 0
  },
  isActive: {
    type: Boolean,
    default: true
  },
  isFeatured: {
    type: Boolean,
    default: false
  },
  tags: [String],
  viewCount: {
    type: Number,
    default: 0
  },
  rating: {
    type: Number,
    default: 0,
    min: 0,
    max: 5
  }
}, {
  timestamps: true
});

// Índices
productSchema.index({ name: 'text', description: 'text' });
productSchema.index({ categoryId: 1, isActive: 1 });
productSchema.index({ price: 1 });
productSchema.index({ isFeatured: 1, isActive: 1 });

module.exports = mongoose.model('Product', productSchema);
```

---

## 🔐 Controlador de Autenticación

### **1. Controlador Principal**

```javascript
// src/controllers/authController.js
const User = require('../models/User');
const TokenGenerator = require('../utils/tokenGenerator');
const RefreshTokenManager = require('../utils/refreshTokenManager');
const { logger } = require('../utils/logger');

class AuthController {
  /**
   * Registro de usuario
   */
  static async register(req, res) {
    try {
      const { email, password, firstName, lastName } = req.body;
      
      // Verificar si el usuario ya existe
      const existingUser = await User.findOne({ email });
      if (existingUser) {
        return res.status(409).json({
          success: false,
          error: 'El email ya está registrado',
          code: 'EMAIL_EXISTS'
        });
      }
      
      // Crear usuario
      const user = new User({
        email,
        password,
        firstName,
        lastName
      });
      
      await user.save();
      
      // Generar tokens
      const tokens = TokenGenerator.generateTokenPair({
        userId: user._id,
        role: user.role
      });
      
      // Almacenar refresh token
      const refreshTokenManager = new RefreshTokenManager();
      await refreshTokenManager.storeRefreshToken(user._id, tokens.refreshToken);
      
      // Log de auditoría
      logger.info('Usuario registrado', {
        userId: user._id,
        email: user.email,
        ip: req.ip
      });
      
      res.status(201).json({
        success: true,
        message: 'Usuario registrado exitosamente',
        data: {
          user: {
            id: user._id,
            email: user.email,
            firstName: user.firstName,
            lastName: user.lastName,
            role: user.role
          },
          tokens
        }
      });
    } catch (error) {
      logger.error('Error en registro', { error: error.message, ip: req.ip });
      
      res.status(500).json({
        success: false,
        error: 'Error interno del servidor',
        code: 'INTERNAL_ERROR'
      });
    }
  }
  
  /**
   * Login de usuario
   */
  static async login(req, res) {
    try {
      const { email, password } = req.body;
      
      // Buscar usuario
      const user = await User.findOne({ email, isActive: true });
      if (!user) {
        return res.status(401).json({
          success: false,
          error: 'Credenciales inválidas',
          code: 'INVALID_CREDENTIALS'
        });
      }
      
      // Verificar contraseña
      const isValidPassword = await user.comparePassword(password);
      if (!isValidPassword) {
        return res.status(401).json({
          success: false,
          error: 'Credenciales inválidas',
          code: 'INVALID_CREDENTIALS'
        });
      }
      
      // Generar tokens
      const tokens = TokenGenerator.generateTokenPair({
        userId: user._id,
        role: user.role
      });
      
      // Almacenar refresh token
      const refreshTokenManager = new RefreshTokenManager();
      await refreshTokenManager.storeRefreshToken(user._id, tokens.refreshToken);
      
      // Log de auditoría
      logger.info('Usuario logueado', {
        userId: user._id,
        email: user.email,
        ip: req.ip
      });
      
      res.json({
        success: true,
        message: 'Login exitoso',
        data: {
          user: {
            id: user._id,
            email: user.email,
            firstName: user.firstName,
            lastName: user.lastName,
            role: user.role
          },
          tokens
        }
      });
    } catch (error) {
      logger.error('Error en login', { error: error.message, ip: req.ip });
      
      res.status(500).json({
        success: false,
        error: 'Error interno del servidor',
        code: 'INTERNAL_ERROR'
      });
    }
  }
  
  /**
   * Refresh token
   */
  static async refreshToken(req, res) {
    try {
      const { refreshToken } = req.body;
      
      if (!refreshToken) {
        return res.status(400).json({
          success: false,
          error: 'Refresh token requerido',
          code: 'MISSING_REFRESH_TOKEN'
        });
      }
      
      // Renovar tokens
      const refreshTokenManager = new RefreshTokenManager();
      const newTokens = await refreshTokenManager.refreshTokens(refreshToken);
      
      res.json({
        success: true,
        message: 'Tokens renovados exitosamente',
        data: newTokens
      });
    } catch (error) {
      logger.error('Error renovando tokens', { error: error.message });
      
      res.status(401).json({
        success: false,
        error: 'Refresh token inválido',
        code: 'INVALID_REFRESH_TOKEN'
      });
    }
  }
  
  /**
   * Logout
   */
  static async logout(req, res) {
    try {
      const { refreshToken } = req.body;
      const userId = req.user?.userId;
      
      if (refreshToken && userId) {
        // Revocar refresh token
        const refreshTokenManager = new RefreshTokenManager();
        await refreshTokenManager.revokeRefreshToken(userId);
        
        // Agregar access token a blacklist
        const authHeader = req.headers.authorization;
        const accessToken = authHeader && authHeader.split(' ')[1];
        if (accessToken) {
          await refreshTokenManager.blacklistToken(accessToken, 15 * 60); // 15 minutos
        }
      }
      
      // Log de auditoría
      logger.info('Usuario deslogueado', {
        userId,
        ip: req.ip
      });
      
      res.json({
        success: true,
        message: 'Logout exitoso'
      });
    } catch (error) {
      logger.error('Error en logout', { error: error.message });
      
      res.status(500).json({
        success: false,
        error: 'Error interno del servidor',
        code: 'INTERNAL_ERROR'
      });
    }
  }
}

module.exports = AuthController;
```

---

## 🛡️ Middleware de Seguridad

### **1. Configuración Principal**

```javascript
// src/middleware/security.js
const SecurityMiddleware = require('./securityMiddleware');
const SanitizationMiddleware = require('./sanitizationMiddleware');

// Aplicar middleware de seguridad básica
const basicSecurity = SecurityMiddleware.getBasicSecurity();

// Aplicar middleware de seguridad avanzada
const advancedSecurity = SecurityMiddleware.getAdvancedSecurity();

// Aplicar sanitización
const sanitization = SanitizationMiddleware.sanitizeInput({
  removeScripts: true,
  removeStyles: true,
  removeEvents: true
});

// Aplicar sanitización específica para emails
const emailSanitization = SanitizationMiddleware.sanitizeEmails();

module.exports = {
  basicSecurity,
  advancedSecurity,
  sanitization,
  emailSanitization
};
```

---

## 🚀 Servidor Principal

### **1. Configuración del Servidor**

```javascript
// server.js
const express = require('express');
const mongoose = require('mongoose');
const Redis = require('ioredis');
require('dotenv').config();

const { basicSecurity, advancedSecurity, sanitization } = require('./src/middleware/security');
const { logger } = require('./src/utils/logger');

const app = express();

// Conectar a MongoDB
mongoose.connect(process.env.MONGODB_URI)
  .then(() => logger.info('✅ Conectado a MongoDB'))
  .catch(err => logger.error('❌ Error conectando a MongoDB:', err));

// Conectar a Redis
const redis = new Redis(process.env.REDIS_URL);
redis.on('connect', () => logger.info('✅ Conectado a Redis'));
redis.on('error', (err) => logger.error('❌ Error conectando a Redis:', err));

// Middleware de seguridad
app.use(basicSecurity);
app.use(advancedSecurity);
app.use(sanitization);

// Middleware de parsing
app.use(express.json({ limit: '10mb' }));
app.use(express.urlencoded({ extended: true, limit: '10mb' }));

// Rutas
app.use('/api/auth', require('./src/routes/auth'));
app.use('/api/users', require('./src/routes/users'));
app.use('/api/products', require('./src/routes/products'));
app.use('/api/orders', require('./src/routes/orders'));

// Health check
app.get('/health', (req, res) => {
  res.json({
    status: 'OK',
    timestamp: new Date().toISOString(),
    uptime: process.uptime(),
    environment: process.env.NODE_ENV
  });
});

// Manejo de errores global
app.use((err, req, res, next) => {
  logger.error('Error no manejado:', err);
  
  res.status(500).json({
    success: false,
    error: 'Error interno del servidor',
    code: 'INTERNAL_ERROR'
  });
});

// 404 handler
app.use('*', (req, res) => {
  res.status(404).json({
    success: false,
    error: 'Ruta no encontrada',
    code: 'NOT_FOUND'
  });
});

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
  logger.info(`🚀 Servidor corriendo en puerto ${PORT}`);
});
```

---

## 📊 Funcionalidades Implementadas

### **✅ Autenticación y Autorización:**
- JWT con refresh tokens
- OAuth con Google, Facebook y GitHub
- Sistema de roles y permisos
- Rate limiting específico para auth

### **✅ Base de Datos:**
- Modelos User, Product, Category, Order
- Conexiones MongoDB y Redis
- Índices optimizados
- Relaciones entre modelos

### **✅ CRUD Avanzado:**
- Operaciones básicas CRUD
- Filtros dinámicos
- Búsqueda de texto completo
- Paginación y ordenamiento

### **✅ Seguridad:**
- Headers de seguridad con Helmet
- CORS configurado
- Rate limiting
- Sanitización XSS
- Validación de entrada

### **✅ Validación:**
- Esquemas Joi para todas las entidades
- Sanitización de datos
- Validación de archivos
- Middleware de validación

---

## 🧪 Testing

### **1. Comandos de Testing**

```bash
# Tests unitarios
npm run test:unit

# Tests de integración
npm run test:integration

# Tests de seguridad
npm run test:security

# Cobertura de código
npm run test:coverage

# Tests en modo watch
npm run test:watch
```

### **2. Scripts de Package.json**

```json
{
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js",
    "test": "jest",
    "test:unit": "jest --testPathPattern=tests/unit",
    "test:integration": "jest --testPathPattern=tests/integration",
    "test:security": "jest --testPathPattern=tests/security",
    "test:coverage": "jest --coverage",
    "test:watch": "jest --watch"
  }
}
```

---

## 📚 Próximos Pasos

### **Después de completar el proyecto integrador:**

1. ✅ **API completa** de e-commerce implementada
2. ✅ **Sistema de autenticación** robusto
3. ✅ **CRUD avanzado** con filtros
4. ✅ **Seguridad y validación** implementados

### **Próximo paso:**
- [Revisar métricas de aprendizaje](08-learning-metrics.md)

---

## 🔗 Recursos Adicionales

### **Documentación:**
- [Express.js](https://expressjs.com/)
- [Mongoose](https://mongoosejs.com/)
- [JWT](https://jwt.io/)
- [Passport.js](http://www.passportjs.org/)

---

*Contenido del Módulo 3: Bases de Datos y Autenticación*
*Archivo: 07-project-integrator.md*
