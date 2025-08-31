# 🧪 Ejercicios Prácticos - Módulo 2

## 🎯 Objetivo

Aplicar todos los conceptos aprendidos en el Módulo 2: Middleware y Rutas, implementando soluciones reales y robustas.

---

## 🚀 Ejercicio 1: Sistema de Middleware de Logging Avanzado

### **Descripción**
Implementar un sistema completo de logging que registre todas las operaciones de la API con diferentes niveles y rotación de archivos.

### **Objetivos**
- Crear middleware de logging con niveles (error, warn, info, debug)
- Implementar rotación de archivos por fecha y tamaño
- Agregar contexto de usuario y operación
- Crear dashboard de logs en tiempo real

### **Implementación**

```javascript
// src/middleware/advancedLogger.js
const winston = require('winston');
const DailyRotateFile = require('winston-daily-rotate-file');

// Configurar logger
const logger = winston.createLogger({
  level: process.env.LOG_LEVEL || 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.errors({ stack: true }),
    winston.format.json()
  ),
  transports: [
    // Logs de error
    new DailyRotateFile({
      filename: 'logs/error-%DATE%.log',
      datePattern: 'YYYY-MM-DD',
      level: 'error',
      maxSize: '20m',
      maxFiles: '14d'
    }),
    
    // Logs generales
    new DailyRotateFile({
      filename: 'logs/combined-%DATE%.log',
      datePattern: 'YYYY-MM-DD',
      maxSize: '20m',
      maxFiles: '14d'
    })
  ]
});

// Middleware de logging avanzado
const advancedLogger = (req, res, next) => {
  const start = Date.now();
  const requestId = req.headers['x-request-id'] || generateRequestId();
  
  // Agregar request ID al objeto de respuesta
  res.setHeader('X-Request-ID', requestId);
  
  // Log de inicio de request
  logger.info('Request iniciado', {
    requestId,
    method: req.method,
    url: req.url,
    ip: req.ip,
    userAgent: req.get('User-Agent'),
    userId: req.user?.id || 'anonymous'
  });
  
  // Interceptar respuesta
  res.on('finish', () => {
    const duration = Date.now() - start;
    
    logger.info('Request completado', {
      requestId,
      method: req.method,
      url: req.url,
      statusCode: res.statusCode,
      duration: `${duration}ms`,
      userId: req.user?.id || 'anonymous'
    });
  });
  
  next();
};

module.exports = { logger, advancedLogger };
```

### **Tareas del Ejercicio**
1. ✅ Implementar el middleware de logging
2. ✅ Configurar rotación de archivos
3. ✅ Agregar contexto de usuario
4. ✅ Crear endpoint para consultar logs
5. ✅ Implementar filtros por fecha, nivel y usuario

---

## 🚀 Ejercicio 2: Sistema de Autenticación JWT con Refresh Tokens

### **Descripción**
Crear un sistema completo de autenticación JWT con refresh tokens, blacklist y manejo de sesiones múltiples.

### **Objetivos**
- Implementar login/logout con JWT
- Crear sistema de refresh tokens
- Implementar blacklist de tokens revocados
- Manejar múltiples sesiones por usuario

### **Implementación**

```javascript
// src/auth/jwtAuth.js
const jwt = require('jsonwebtoken');
const bcrypt = require('bcrypt');
const Redis = require('ioredis');

const redis = new Redis(process.env.REDIS_URL);

class JWTAuth {
  static generateTokens(userId, options = {}) {
    const {
      accessTokenExpiry = '15m',
      refreshTokenExpiry = '7d',
      additionalPayload = {}
    } = options;
    
    const accessToken = jwt.sign(
      { userId, type: 'access', ...additionalPayload },
      process.env.JWT_SECRET,
      { expiresIn: accessTokenExpiry }
    );
    
    const refreshToken = jwt.sign(
      { userId, type: 'refresh', ...additionalPayload },
      process.env.JWT_REFRESH_SECRET,
      { expiresIn: refreshTokenExpiry }
    );
    
    return { accessToken, refreshToken };
  }
  
  static async verifyToken(token, secret) {
    try {
      const decoded = jwt.verify(token, secret);
      return { valid: true, decoded };
    } catch (error) {
      return { valid: false, error: error.message };
    }
  }
  
  static async blacklistToken(token) {
    try {
      const decoded = jwt.decode(token);
      const expiresAt = decoded.exp * 1000;
      const ttl = Math.ceil((expiresAt - Date.now()) / 1000);
      
      if (ttl > 0) {
        await redis.setex(`blacklist:${token}`, ttl, '1');
      }
      
      return true;
    } catch (error) {
      return false;
    }
  }
  
  static async isTokenBlacklisted(token) {
    try {
      const result = await redis.get(`blacklist:${token}`);
      return result === '1';
    } catch (error) {
      return false;
    }
  }
}

module.exports = JWTAuth;
```

### **Tareas del Ejercicio**
1. ✅ Implementar generación de tokens JWT
2. ✅ Crear sistema de refresh tokens
3. ✅ Implementar blacklist con Redis
4. ✅ Crear middleware de autenticación
5. ✅ Implementar logout y revocación de tokens

---

## 🚀 Ejercicio 3: Sistema de Autorización por Roles y Permisos

### **Descripción**
Implementar un sistema granular de autorización que permita controlar acceso basado en roles y permisos específicos.

### **Objetivos**
- Crear sistema de roles (user, admin, moderator, superadmin)
- Implementar permisos granulares por recurso
- Crear middleware de autorización flexible
- Implementar auditoría de accesos

### **Implementación**

```javascript
// src/auth/authorization.js
const permissions = {
  users: {
    read: ['user', 'admin', 'moderator', 'superadmin'],
    create: ['admin', 'superadmin'],
    update: ['admin', 'moderator', 'superadmin'],
    delete: ['superadmin']
  },
  
  products: {
    read: ['user', 'admin', 'moderator', 'superadmin'],
    create: ['admin', 'moderator', 'superadmin'],
    update: ['admin', 'moderator', 'superadmin'],
    delete: ['admin', 'superadmin']
  },
  
  orders: {
    read: ['user', 'admin', 'moderator', 'superadmin'],
    create: ['user', 'admin', 'moderator', 'superadmin'],
    update: ['admin', 'moderator', 'superadmin'],
    delete: ['superadmin']
  }
};

class Authorization {
  static hasPermission(userRole, resource, action) {
    const allowedRoles = permissions[resource]?.[action] || [];
    return allowedRoles.includes(userRole);
  }
  
  static requirePermission(resource, action) {
    return (req, res, next) => {
      const userRole = req.user?.role;
      
      if (!userRole) {
        return res.status(401).json({
          success: false,
          error: 'Usuario no autenticado',
          code: 'NOT_AUTHENTICATED'
        });
      }
      
      if (!this.hasPermission(userRole, resource, action)) {
        return res.status(403).json({
          success: false,
          error: 'Permisos insuficientes',
          code: 'INSUFFICIENT_PERMISSIONS',
          required: { resource, action },
          userRole
        });
      }
      
      // Log de acceso autorizado
      req.logger?.info('Acceso autorizado', {
        userId: req.user.id,
        userRole,
        resource,
        action,
        ip: req.ip
      });
      
      next();
    };
  }
  
  static requireRole(...roles) {
    return (req, res, next) => {
      const userRole = req.user?.role;
      
      if (!userRole || !roles.includes(userRole)) {
        return res.status(403).json({
          success: false,
          error: 'Rol requerido',
          code: 'ROLE_REQUIRED',
          requiredRoles: roles,
          userRole
        });
      }
      
      next();
    };
  }
}

module.exports = Authorization;
```

### **Tareas del Ejercicio**
1. ✅ Definir estructura de roles y permisos
2. ✅ Implementar middleware de autorización
3. ✅ Crear sistema de auditoría
4. ✅ Implementar permisos granulares
5. ✅ Crear endpoint de gestión de permisos

---

## 🚀 Ejercicio 4: Sistema de Validación y Sanitización Avanzada

### **Descripción**
Crear un sistema robusto de validación de datos con sanitización automática y validación personalizada de negocio.

### **Objetivos**
- Implementar validación con Joi para todos los modelos
- Crear sanitización automática contra XSS
- Implementar validación personalizada de negocio
- Crear sistema de mensajes de error personalizados

### **Implementación**

```javascript
// src/validation/schemas.js
const Joi = require('joi');

const userSchema = Joi.object({
  email: Joi.string()
    .email({ tlds: { allow: false } })
    .required()
    .messages({
      'string.email': 'El email debe tener un formato válido',
      'any.required': 'El email es requerido'
    }),
  
  password: Joi.string()
    .min(8)
    .max(128)
    .pattern(/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]/)
    .required()
    .messages({
      'string.min': 'La contraseña debe tener al menos 8 caracteres',
      'string.pattern.base': 'La contraseña debe contener al menos una minúscula, una mayúscula, un número y un carácter especial'
    }),
  
  firstName: Joi.string()
    .min(2)
    .max(50)
    .pattern(/^[a-zA-ZáéíóúÁÉÍÓÚñÑ\s]+$/)
    .required(),
  
  lastName: Joi.string()
    .min(2)
    .max(50)
    .pattern(/^[a-zA-ZáéíóúÁÉÍÓÚñÑ\s]+$/)
    .required(),
  
  age: Joi.number()
    .integer()
    .min(13)
    .max(120)
    .optional(),
  
  role: Joi.string()
    .valid('user', 'admin', 'moderator')
    .default('user')
});

// src/validation/middleware.js
const validate = (schema, property = 'body') => {
  return (req, res, next) => {
    const { error, value } = schema.validate(req[property], {
      abortEarly: false,
      allowUnknown: false,
      stripUnknown: true
    });
    
    if (error) {
      const errorDetails = error.details.map(detail => ({
        field: detail.path.join('.'),
        message: detail.message,
        type: detail.type
      }));
      
      return res.status(400).json({
        success: false,
        error: 'Datos de entrada inválidos',
        code: 'VALIDATION_ERROR',
        details: errorDetails
      });
    }
    
    req[property] = value;
    next();
  };
};

module.exports = { validate, userSchema };
```

### **Tareas del Ejercicio**
1. ✅ Crear esquemas de validación para todos los modelos
2. ✅ Implementar middleware de validación genérico
3. ✅ Agregar sanitización automática
4. ✅ Crear validadores personalizados de negocio
5. ✅ Implementar mensajes de error personalizados

---

## 🚀 Ejercicio 5: Sistema de Manejo de Archivos y Uploads

### **Descripción**
Implementar un sistema completo de manejo de archivos con validación, procesamiento y almacenamiento organizado.

### **Objetivos**
- Configurar Multer para uploads de archivos
- Implementar validación de tipos MIME y tamaño
- Crear procesamiento de imágenes (compresión, thumbnails)
- Implementar organización automática de archivos

### **Implementación**

```javascript
// src/middleware/fileUpload.js
const multer = require('multer');
const path = require('path');
const sharp = require('sharp');
const fs = require('fs').promises;

// Configuración de almacenamiento
const storage = multer.diskStorage({
  destination: async (req, file, cb) => {
    const date = new Date();
    const year = date.getFullYear();
    const month = String(date.getMonth() + 1).padStart(2, '0');
    const uploadPath = `uploads/${year}/${month}`;
    
    try {
      await fs.mkdir(uploadPath, { recursive: true });
      cb(null, uploadPath);
    } catch (error) {
      cb(error);
    }
  },
  
  filename: (req, file, cb) => {
    const uniqueSuffix = Date.now() + '-' + Math.round(Math.random() * 1E9);
    const extension = path.extname(file.originalname);
    cb(null, `${file.fieldname}-${uniqueSuffix}${extension}`);
  }
});

// Filtro de archivos
const fileFilter = (req, file, cb) => {
  const allowedMimeTypes = [
    'image/jpeg',
    'image/png',
    'image/gif',
    'image/webp',
    'application/pdf',
    'application/msword'
  ];
  
  if (allowedMimeTypes.includes(file.mimetype)) {
    cb(null, true);
  } else {
    cb(new Error('Tipo de archivo no permitido'), false);
  }
};

// Configuración de Multer
const upload = multer({
  storage,
  fileFilter,
  limits: {
    fileSize: 10 * 1024 * 1024, // 10MB
    files: 5
  }
});

// Middleware de procesamiento de imágenes
const processImage = async (req, res, next) => {
  if (!req.file || !req.file.mimetype.startsWith('image/')) {
    return next();
  }
  
  try {
    const imagePath = req.file.path;
    const thumbnailPath = imagePath.replace(/(\.[^.]+)$/, '-thumb$1');
    
    // Crear thumbnail
    await sharp(imagePath)
      .resize(200, 200, { fit: 'cover' })
      .jpeg({ quality: 80 })
      .toFile(thumbnailPath);
    
    // Comprimir imagen original
    await sharp(imagePath)
      .jpeg({ quality: 85 })
      .toFile(imagePath + '.tmp');
    
    await fs.rename(imagePath + '.tmp', imagePath);
    
    req.file.thumbnailPath = thumbnailPath;
    next();
  } catch (error) {
    next(error);
  }
};

module.exports = { upload, processImage };
```

### **Tareas del Ejercicio**
1. ✅ Configurar Multer con almacenamiento organizado
2. ✅ Implementar validación de archivos
3. ✅ Crear procesamiento de imágenes
4. ✅ Implementar organización por fecha
5. ✅ Crear sistema de limpieza automática

---

## 🚀 Ejercicio 6: Sistema de Rate Limiting y Seguridad

### **Descripción**
Implementar un sistema completo de rate limiting y medidas de seguridad para proteger la API contra ataques.

### **Objetivos**
- Crear rate limiting por IP y usuario
- Implementar headers de seguridad
- Crear middleware de protección contra ataques comunes
- Implementar monitoreo de seguridad

### **Implementación**

```javascript
// src/middleware/security.js
const rateLimit = require('express-rate-limit');
const helmet = require('helmet');
const cors = require('cors');

// Rate limiting por IP
const globalLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutos
  max: 100, // máximo 100 requests por IP
  message: {
    success: false,
    error: 'Demasiadas solicitudes, intenta más tarde',
    code: 'RATE_LIMIT_EXCEEDED'
  },
  standardHeaders: true,
  legacyHeaders: false
});

// Rate limiting para autenticación
const authLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 5, // máximo 5 intentos de login
  message: {
    success: false,
    error: 'Demasiados intentos de autenticación',
    code: 'AUTH_RATE_LIMIT_EXCEEDED'
  },
  skipSuccessfulRequests: true,
  keyGenerator: (req) => req.ip
});

// Rate limiting por usuario autenticado
const userLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 200, // máximo 200 requests por usuario
  message: {
    success: false,
    error: 'Límite de requests excedido para tu cuenta',
    code: 'USER_RATE_LIMIT_EXCEEDED'
  },
  keyGenerator: (req) => req.user?.id || req.ip,
  skip: (req) => !req.user
});

// Headers de seguridad personalizados
const securityHeaders = (req, res, next) => {
  res.setHeader('X-Content-Type-Options', 'nosniff');
  res.setHeader('X-Frame-Options', 'DENY');
  res.setHeader('X-XSS-Protection', '1; mode=block');
  res.setHeader('Referrer-Policy', 'strict-origin-when-cross-origin');
  res.setHeader('Permissions-Policy', 'geolocation=(), microphone=()');
  res.setHeader('Cross-Origin-Embedder-Policy', 'require-corp');
  
  next();
};

// Middleware de validación de origen
const validateOrigin = (allowedOrigins = []) => {
  return (req, res, next) => {
    const origin = req.headers.origin;
    
    if (origin && !allowedOrigins.includes(origin)) {
      return res.status(403).json({
        success: false,
        error: 'Origen no permitido',
        code: 'ORIGIN_NOT_ALLOWED'
      });
    }
    
    next();
  };
};

module.exports = {
  globalLimiter,
  authLimiter,
  userLimiter,
  securityHeaders,
  validateOrigin
};
```

### **Tareas del Ejercicio**
1. ✅ Implementar rate limiting global y por usuario
2. ✅ Configurar headers de seguridad
3. ✅ Crear validación de origen
4. ✅ Implementar monitoreo de ataques
5. ✅ Crear dashboard de seguridad

---

## 🚀 Ejercicio 7: Sistema de Rutas Modulares y Anidadas

### **Descripción**
Crear una estructura de rutas modular y escalable que permita organizar la API de manera clara y mantenible.

### **Objetivos**
- Implementar estructura de rutas modular
- Crear rutas anidadas para recursos complejos
- Implementar middleware específico por ruta
- Crear sistema de versionado de API

### **Implementación**

```javascript
// src/routes/index.js
const express = require('express');
const router = express.Router();

// Importar rutas
const authRoutes = require('./authRoutes');
const userRoutes = require('./userRoutes');
const productRoutes = require('./productRoutes');
const orderRoutes = require('./orderRoutes');
const adminRoutes = require('./adminRoutes');

// Rutas principales
router.use('/auth', authRoutes);
router.use('/users', userRoutes);
router.use('/products', productRoutes);
router.use('/orders', orderRoutes);
router.use('/admin', adminRoutes);

// Health check
router.get('/health', (req, res) => {
  res.json({
    success: true,
    message: 'API funcionando correctamente',
    timestamp: new Date().toISOString(),
    uptime: process.uptime()
  });
});

module.exports = router;

// src/routes/userRoutes.js
const express = require('express');
const router = express.Router();
const { authenticateToken } = require('../middleware/auth');
const { requirePermission } = require('../middleware/authorization');
const userController = require('../controllers/userController');

// Rutas públicas
router.get('/profile/:username', userController.getPublicProfile);

// Rutas protegidas
router.use(authenticateToken);

router.get('/profile', userController.getProfile);
router.put('/profile', requirePermission('users', 'update'), userController.updateProfile);
router.delete('/profile', requirePermission('users', 'delete'), userController.deleteProfile);

// Rutas anidadas para preferencias
router.use('/profile/preferences', require('./preferenceRoutes'));

// Rutas anidadas para historial
router.use('/profile/history', require('./historyRoutes'));

module.exports = router;

// src/routes/preferenceRoutes.js
const express = require('express');
const router = express.Router();
const preferenceController = require('../controllers/preferenceController');

router.get('/', preferenceController.getPreferences);
router.put('/', preferenceController.updatePreferences);
router.delete('/:preferenceId', preferenceController.deletePreference);

module.exports = router;
```

### **Tareas del Ejercicio**
1. ✅ Crear estructura de rutas modular
2. ✅ Implementar rutas anidadas
3. ✅ Crear middleware específico por ruta
4. ✅ Implementar versionado de API
5. ✅ Crear documentación de rutas

---

## 🚀 Ejercicio 8: Sistema de Middleware Condicional y Dinámico

### **Descripción**
Implementar un sistema de middleware que se pueda activar/desactivar dinámicamente según condiciones específicas.

### **Objetivos**
- Crear middleware condicional por entorno
- Implementar middleware dinámico configurable
- Crear sistema de feature flags
- Implementar middleware de A/B testing

### **Implementación**

```javascript
// src/middleware/conditional.js
const conditionalMiddleware = (condition, middleware) => {
  return (req, res, next) => {
    if (typeof condition === 'function') {
      if (condition(req, res)) {
        return middleware(req, res, next);
      }
    } else if (condition) {
      return middleware(req, res, next);
    }
    
    next();
  };
};

// Middleware condicional por entorno
const environmentMiddleware = (middleware) => {
  return conditionalMiddleware(
    process.env.NODE_ENV === 'development',
    middleware
  );
};

// Middleware condicional por feature flag
const featureFlagMiddleware = (featureName, middleware) => {
  return conditionalMiddleware(
    (req) => req.app.locals.featureFlags?.[featureName] === true,
    middleware
  );
};

// Middleware condicional por usuario
const userConditionMiddleware = (condition, middleware) => {
  return conditionalMiddleware(
    (req) => req.user && condition(req.user),
    middleware
  );
};

// Middleware dinámico configurable
const configurableMiddleware = (config) => {
  return (req, res, next) => {
    // Aplicar configuración dinámicamente
    if (config.headers) {
      Object.entries(config.headers).forEach(([key, value]) => {
        res.setHeader(key, value);
      });
    }
    
    if (config.logging && config.logging.enabled) {
      console.log(`[${config.logging.prefix}] ${req.method} ${req.url}`);
    }
    
    next();
  };
};

module.exports = {
  conditionalMiddleware,
  environmentMiddleware,
  featureFlagMiddleware,
  userConditionMiddleware,
  configurableMiddleware
};
```

### **Tareas del Ejercicio**
1. ✅ Implementar middleware condicional
2. ✅ Crear middleware por feature flags
3. ✅ Implementar middleware configurable
4. ✅ Crear sistema de A/B testing
5. ✅ Implementar middleware por entorno

---

## 🚀 Ejercicio 9: Sistema de Monitoreo y Métricas

### **Descripción**
Crear un sistema completo de monitoreo que capture métricas de rendimiento, errores y uso de la API.

### **Objetivos**
- Implementar captura de métricas de rendimiento
- Crear sistema de alertas automáticas
- Implementar dashboard de métricas en tiempo real
- Crear sistema de logging estructurado

### **Implementación**

```javascript
// src/monitoring/metrics.js
const { performance } = require('perf_hooks');

class MetricsCollector {
  constructor() {
    this.metrics = {
      requests: 0,
      errors: 0,
      responseTimes: [],
      statusCodes: {},
      endpoints: {}
    };
    
    this.startTime = Date.now();
  }
  
  recordRequest(req, res, next) {
    const start = performance.now();
    this.metrics.requests++;
    
    // Registrar endpoint
    const endpoint = `${req.method} ${req.route?.path || req.path}`;
    this.metrics.endpoints[endpoint] = this.metrics.endpoints[endpoint] || 0;
    this.metrics.endpoints[endpoint]++;
    
    // Interceptar respuesta
    res.on('finish', () => {
      const duration = performance.now() - start;
      
      // Registrar tiempo de respuesta
      this.metrics.responseTimes.push(duration);
      if (this.metrics.responseTimes.length > 1000) {
        this.metrics.responseTimes.shift();
      }
      
      // Registrar código de estado
      const statusCode = res.statusCode;
      this.metrics.statusCodes[statusCode] = this.metrics.statusCodes[statusCode] || 0;
      this.metrics.statusCodes[statusCode]++;
      
      // Registrar errores
      if (statusCode >= 400) {
        this.metrics.errors++;
      }
    });
    
    next();
  }
  
  getMetrics() {
    const uptime = Date.now() - this.startTime;
    const avgResponseTime = this.metrics.responseTimes.length > 0
      ? this.metrics.responseTimes.reduce((a, b) => a + b, 0) / this.metrics.responseTimes.length
      : 0;
    
    return {
      uptime: Math.floor(uptime / 1000),
      requests: this.metrics.requests,
      errors: this.metrics.errors,
      errorRate: this.metrics.requests > 0 ? (this.metrics.errors / this.metrics.requests * 100).toFixed(2) : 0,
      avgResponseTime: avgResponseTime.toFixed(2),
      statusCodes: this.metrics.statusCodes,
      topEndpoints: Object.entries(this.metrics.endpoints)
        .sort(([,a], [,b]) => b - a)
        .slice(0, 10)
    };
  }
  
  reset() {
    this.metrics = {
      requests: 0,
      errors: 0,
      responseTimes: [],
      statusCodes: {},
      endpoints: {}
    };
    this.startTime = Date.now();
  }
}

const metricsCollector = new MetricsCollector();

module.exports = { metricsCollector };
```

### **Tareas del Ejercicio**
1. ✅ Implementar captura de métricas básicas
2. ✅ Crear sistema de alertas
3. ✅ Implementar dashboard en tiempo real
4. ✅ Crear sistema de logging estructurado
5. ✅ Implementar métricas personalizadas

---

## 🚀 Ejercicio 10: Sistema de Testing y Validación de Middleware

### **Descripción**
Crear un sistema completo de testing para todos los middleware implementados, incluyendo tests unitarios e integración.

### **Objetivos**
- Crear tests unitarios para cada middleware
- Implementar tests de integración
- Crear mocks y stubs para testing
- Implementar tests de rendimiento

### **Implementación**

```javascript
// tests/middleware/auth.test.js
const request = require('supertest');
const express = require('express');
const { authenticateToken } = require('../../src/middleware/auth');
const jwt = require('jsonwebtoken');

describe('Auth Middleware', () => {
  let app;
  
  beforeEach(() => {
    app = express();
    app.use(express.json());
    app.use('/protected', authenticateToken);
    
    app.get('/protected', (req, res) => {
      res.json({ user: req.user });
    });
  });
  
  describe('authenticateToken', () => {
    it('should allow access with valid token', async () => {
      const token = jwt.sign({ userId: '123', role: 'user' }, process.env.JWT_SECRET);
      
      const response = await request(app)
        .get('/protected')
        .set('Authorization', `Bearer ${token}`);
      
      expect(response.status).toBe(200);
      expect(response.body.user).toBeDefined();
    });
    
    it('should reject request without token', async () => {
      const response = await request(app)
        .get('/protected');
      
      expect(response.status).toBe(401);
      expect(response.body.error).toBe('Token de acceso requerido');
    });
    
    it('should reject request with invalid token', async () => {
      const response = await request(app)
        .get('/protected')
        .set('Authorization', 'Bearer invalid-token');
      
      expect(response.status).toBe(401);
      expect(response.body.error).toBe('Token inválido o expirado');
    });
  });
});

// tests/middleware/validation.test.js
const { validate } = require('../../src/validation/middleware');
const { userSchema } = require('../../src/validation/schemas');

describe('Validation Middleware', () => {
  let mockReq, mockRes, mockNext;
  
  beforeEach(() => {
    mockReq = {
      body: {}
    };
    mockRes = {
      status: jest.fn().mockReturnThis(),
      json: jest.fn()
    };
    mockNext = jest.fn();
  });
  
  describe('validate', () => {
    it('should call next() with valid data', () => {
      mockReq.body = {
        email: 'test@test.com',
        password: 'Password123!',
        firstName: 'John',
        lastName: 'Doe'
      };
      
      const middleware = validate(userSchema);
      middleware(mockReq, mockRes, mockNext);
      
      expect(mockNext).toHaveBeenCalled();
      expect(mockRes.status).not.toHaveBeenCalled();
    });
    
    it('should return error with invalid data', () => {
      mockReq.body = {
        email: 'invalid-email',
        password: '123'
      };
      
      const middleware = validate(userSchema);
      middleware(mockReq, mockRes, mockNext);
      
      expect(mockRes.status).toHaveBeenCalledWith(400);
      expect(mockRes.json).toHaveBeenCalledWith(
        expect.objectContaining({
          success: false,
          error: 'Datos de entrada inválidos',
          code: 'VALIDATION_ERROR'
        })
      );
    });
  });
});
```

### **Tareas del Ejercicio**
1. ✅ Crear tests unitarios para middleware de autenticación
2. ✅ Implementar tests para middleware de validación
3. ✅ Crear tests para middleware de autorización
4. ✅ Implementar tests de integración
5. ✅ Crear tests de rendimiento

---

## 📋 Checklist de Completado

### **Ejercicio 1: Sistema de Logging Avanzado**
- [ ] Middleware de logging implementado
- [ ] Rotación de archivos configurada
- [ ] Contexto de usuario agregado
- [ ] Endpoint de logs creado
- [ ] Filtros implementados

### **Ejercicio 2: Autenticación JWT**
- [ ] Login/logout implementado
- [ ] Refresh tokens configurados
- [ ] Blacklist implementada
- [ ] Middleware de autenticación creado
- [ ] Tests implementados

### **Ejercicio 3: Autorización por Roles**
- [ ] Sistema de roles implementado
- [ ] Permisos granulares creados
- [ ] Middleware de autorización implementado
- [ ] Auditoría configurada
- [ ] Tests implementados

### **Ejercicio 4: Validación y Sanitización**
- [ ] Esquemas Joi creados
- [ ] Middleware de validación implementado
- [ ] Sanitización automática configurada
- [ ] Validadores personalizados creados
- [ ] Tests implementados

### **Ejercicio 5: Manejo de Archivos**
- [ ] Multer configurado
- [ ] Validación de archivos implementada
- [ ] Procesamiento de imágenes creado
- [ ] Organización automática implementada
- [ ] Tests implementados

### **Ejercicio 6: Rate Limiting y Seguridad**
- [ ] Rate limiting implementado
- [ ] Headers de seguridad configurados
- [ ] Validación de origen implementada
- [ ] Monitoreo de seguridad creado
- [ ] Tests implementados

### **Ejercicio 7: Rutas Modulares**
- [ ] Estructura modular creada
- [ ] Rutas anidadas implementadas
- [ ] Middleware específico por ruta
- [ ] Versionado de API implementado
- [ ] Tests implementados

### **Ejercicio 8: Middleware Condicional**
- [ ] Middleware condicional implementado
- [ ] Feature flags configurados
- [ ] Middleware configurable creado
- [ ] A/B testing implementado
- [ ] Tests implementados

### **Ejercicio 9: Monitoreo y Métricas**
- [ ] Captura de métricas implementada
- [ ] Sistema de alertas creado
- [ ] Dashboard en tiempo real
- [ ] Logging estructurado implementado
- [ ] Tests implementados

### **Ejercicio 10: Testing de Middleware**
- [ ] Tests unitarios creados
- [ ] Tests de integración implementados
- [ ] Mocks y stubs creados
- [ ] Tests de rendimiento implementados
- [ ] Cobertura de tests verificada

---

## 🎯 Criterios de Evaluación

### **Nivel Básico (60-70%)**
- Implementación funcional de al menos 5 ejercicios
- Tests básicos implementados
- Documentación básica

### **Nivel Intermedio (71-85%)**
- Implementación completa de al menos 7 ejercicios
- Tests unitarios y de integración
- Manejo de errores robusto
- Documentación detallada

### **Nivel Avanzado (86-100%)**
- Implementación completa de todos los ejercicios
- Tests exhaustivos con alta cobertura
- Manejo de errores avanzado
- Documentación completa con ejemplos
- Optimizaciones de rendimiento

---

## 🚀 Próximos Pasos

### **Después de completar los ejercicios:**

1. ✅ **Sistema de logging** implementado
2. ✅ **Autenticación JWT** configurada
3. ✅ **Autorización por roles** implementada
4. ✅ **Validación y sanitización** configurada
5. ✅ **Manejo de archivos** implementado
6. ✅ **Rate limiting y seguridad** configurada
7. ✅ **Rutas modulares** implementadas
8. ✅ **Middleware condicional** creado
9. ✅ **Monitoreo y métricas** implementado
10. ✅ **Testing completo** implementado

### **Próximo paso:**
- [Implementar proyecto integrador](08-project-integrator.md)

---

*Contenido del Módulo 2: Middleware y Rutas*
*Archivo: 07-exercises.md*
