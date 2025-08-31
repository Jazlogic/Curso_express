# 🚀 Proyecto Integrador - Módulo 2

## 🎯 Objetivo

Implementar una **API de Gestión de E-commerce** completa que integre todos los conceptos aprendidos en el Módulo 2: Middleware y Rutas.

---

## 📋 Descripción del Proyecto

### **API de E-commerce con Middleware Avanzado**

Crear una API robusta para un sistema de e-commerce que incluya:
- **Gestión de usuarios** con autenticación JWT y autorización por roles
- **Catálogo de productos** con validación y sanitización
- **Sistema de pedidos** con middleware de seguridad
- **Gestión de archivos** para imágenes de productos
- **Monitoreo y logging** en tiempo real
- **Rate limiting** y medidas de seguridad

---

## 🏗️ Estructura del Proyecto

```
ecommerce-api/
├── src/
│   ├── app.js                 # Aplicación principal
│   ├── config/
│   │   ├── database.js        # Configuración de base de datos
│   │   ├── redis.js          # Configuración de Redis
│   │   └── server.js         # Configuración del servidor
│   ├── middleware/
│   │   ├── auth.js           # Autenticación JWT
│   │   ├── authorization.js  # Autorización por roles
│   │   ├── validation.js     # Validación de datos
│   │   ├── fileUpload.js     # Manejo de archivos
│   │   ├── security.js       # Seguridad y rate limiting
│   │   ├── logging.js        # Sistema de logging
│   │   └── monitoring.js     # Monitoreo y métricas
│   ├── routes/
│   │   ├── index.js          # Rutas principales
│   │   ├── authRoutes.js     # Rutas de autenticación
│   │   ├── userRoutes.js     # Rutas de usuarios
│   │   ├── productRoutes.js  # Rutas de productos
│   │   ├── orderRoutes.js    # Rutas de pedidos
│   │   └── adminRoutes.js    # Rutas administrativas
│   ├── controllers/
│   │   ├── authController.js # Controlador de autenticación
│   │   ├── userController.js # Controlador de usuarios
│   │   ├── productController.js # Controlador de productos
│   │   └── orderController.js # Controlador de pedidos
│   ├── models/
│   │   ├── User.js           # Modelo de usuario
│   │   ├── Product.js        # Modelo de producto
│   │   └── Order.js          # Modelo de pedido
│   ├── validation/
│   │   ├── schemas.js        # Esquemas de validación
│   │   └── middleware.js     # Middleware de validación
│   └── utils/
│       ├── database.js       # Utilidades de base de datos
│       └── helpers.js        # Funciones auxiliares
├── uploads/                  # Archivos subidos
├── logs/                     # Archivos de log
├── tests/                    # Tests del proyecto
├── .env                      # Variables de entorno
├── package.json              # Dependencias del proyecto
└── README.md                 # Documentación
```

---

## 🔧 Implementación del Proyecto

### **1. Configuración Principal (app.js)**

```javascript
// src/app.js
const express = require('express');
const cors = require('cors');
const helmet = require('helmet');
const morgan = require('morgan');
const path = require('path');
require('dotenv').config();

// Importar middleware personalizado
const { advancedLogger } = require('./middleware/logging');
const { globalLimiter, securityHeaders } = require('./middleware/security');
const { metricsCollector } = require('./middleware/monitoring');

// Importar rutas
const routes = require('./routes');

const app = express();

// Middleware de seguridad global
app.use(helmet());
app.use(cors({
  origin: process.env.ALLOWED_ORIGINS?.split(',') || ['http://localhost:3000'],
  credentials: true
}));

// Middleware de logging y monitoreo
app.use(advancedLogger);
app.use(metricsCollector.recordRequest.bind(metricsCollector));

// Rate limiting global
app.use(globalLimiter);

// Headers de seguridad personalizados
app.use(securityHeaders);

// Middleware de parsing
app.use(express.json({ limit: '10mb' }));
app.use(express.urlencoded({ extended: true, limit: '10mb' }));

// Servir archivos estáticos
app.use('/uploads', express.static(path.join(__dirname, '../uploads')));

// Rutas de la API
app.use('/api/v1', routes);

// Health check
app.get('/health', (req, res) => {
  res.json({
    success: true,
    message: 'E-commerce API funcionando correctamente',
    timestamp: new Date().toISOString(),
    uptime: process.uptime(),
    version: '1.0.0'
  });
});

// Métricas en tiempo real
app.get('/metrics', (req, res) => {
  res.json({
    success: true,
    data: metricsCollector.getMetrics()
  });
});

// Middleware de manejo de errores global
app.use((err, req, res, next) => {
  console.error('Error:', err);
  
  let statusCode = err.status || 500;
  let message = err.message || 'Error interno del servidor';
  
  // Determinar tipo de error
  if (err.name === 'ValidationError') {
    statusCode = 400;
    message = 'Datos de entrada inválidos';
  } else if (err.name === 'UnauthorizedError') {
    statusCode = 401;
    message = 'No autorizado';
  } else if (err.name === 'ForbiddenError') {
    statusCode = 403;
    message = 'Acceso prohibido';
  } else if (err.name === 'NotFoundError') {
    statusCode = 404;
    message = 'Recurso no encontrado';
  }
  
  const errorResponse = {
    success: false,
    error: message,
    code: err.code || 'INTERNAL_ERROR',
    timestamp: new Date().toISOString(),
    path: req.path,
    method: req.method
  };
  
  // Agregar detalles en desarrollo
  if (process.env.NODE_ENV === 'development') {
    errorResponse.stack = err.stack;
    errorResponse.details = err;
  }
  
  res.status(statusCode).json(errorResponse);
});

// Middleware 404
app.use('*', (req, res) => {
  res.status(404).json({
    success: false,
    error: 'Ruta no encontrada',
    code: 'ROUTE_NOT_FOUND',
    path: req.originalUrl,
    method: req.method
  });
});

module.exports = app;
```

### **2. Sistema de Autenticación (auth.js)**

```javascript
// src/middleware/auth.js
const jwt = require('jsonwebtoken');
const { isTokenBlacklisted } = require('../utils/jwtUtils');

// Middleware de autenticación JWT
const authenticateToken = async (req, res, next) => {
  try {
    const authHeader = req.headers.authorization;
    const token = authHeader && authHeader.split(' ')[1];
    
    if (!token) {
      return res.status(401).json({
        success: false,
        error: 'Token de acceso requerido',
        code: 'MISSING_TOKEN'
      });
    }
    
    // Verificar si el token está en blacklist
    const isBlacklisted = await isTokenBlacklisted(token);
    if (isBlacklisted) {
      return res.status(401).json({
        success: false,
        error: 'Token revocado',
        code: 'TOKEN_REVOKED'
      });
    }
    
    // Verificar token
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    
    if (decoded.type !== 'access') {
      return res.status(401).json({
        success: false,
        error: 'Tipo de token inválido',
        code: 'INVALID_TOKEN_TYPE'
      });
    }
    
    // Agregar información del usuario al request
    req.user = decoded;
    req.userId = decoded.userId;
    req.userRole = decoded.role;
    
    next();
  } catch (error) {
    if (error.name === 'TokenExpiredError') {
      return res.status(401).json({
        success: false,
        error: 'Token expirado',
        code: 'TOKEN_EXPIRED'
      });
    }
    
    return res.status(401).json({
      success: false,
      error: 'Token inválido',
      code: 'INVALID_TOKEN'
    });
  }
};

// Middleware de autenticación opcional
const optionalAuth = async (req, res, next) => {
  try {
    const authHeader = req.headers.authorization;
    const token = authHeader && authHeader.split(' ')[1];
    
    if (token) {
      const decoded = jwt.verify(token, process.env.JWT_SECRET);
      req.user = decoded;
      req.userId = decoded.userId;
      req.userRole = decoded.role;
    }
    
    next();
  } catch (error) {
    // Si hay error, continuar sin autenticación
    next();
  }
};

module.exports = { authenticateToken, optionalAuth };
```

### **3. Sistema de Autorización (authorization.js)**

```javascript
// src/middleware/authorization.js
const permissions = {
  users: {
    read: ['user', 'admin', 'moderator'],
    create: ['admin'],
    update: ['admin', 'moderator'],
    delete: ['admin']
  },
  
  products: {
    read: ['user', 'admin', 'moderator'],
    create: ['admin', 'moderator'],
    update: ['admin', 'moderator'],
    delete: ['admin']
  },
  
  orders: {
    read: ['user', 'admin', 'moderator'],
    create: ['user', 'admin', 'moderator'],
    update: ['admin', 'moderator'],
    delete: ['admin']
  }
};

// Verificar permisos
const hasPermission = (userRole, resource, action) => {
  const allowedRoles = permissions[resource]?.[action] || [];
  return allowedRoles.includes(userRole);
};

// Middleware de autorización por permisos
const requirePermission = (resource, action) => {
  return (req, res, next) => {
    const userRole = req.user?.role;
    
    if (!userRole) {
      return res.status(401).json({
        success: false,
        error: 'Usuario no autenticado',
        code: 'NOT_AUTHENTICATED'
      });
    }
    
    if (!hasPermission(userRole, resource, action)) {
      return res.status(403).json({
        success: false,
        error: 'Permisos insuficientes',
        code: 'INSUFFICIENT_PERMISSIONS',
        required: { resource, action },
        userRole
      });
    }
    
    next();
  };
};

// Middleware de autorización por rol
const requireRole = (...roles) => {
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
};

module.exports = { requirePermission, requireRole, hasPermission };
```

### **4. Sistema de Validación (validation.js)**

```javascript
// src/validation/middleware.js
const { validate } = require('./schemas');

// Middleware de validación para body
const validateBody = (schema) => validate(schema, 'body');

// Middleware de validación para query parameters
const validateQuery = (schema) => validate(schema, 'query');

// Middleware de validación para parámetros de ruta
const validateParams = (schema) => validate(schema, 'params');

// Middleware de sanitización automática
const sanitizeData = (req, res, next) => {
  if (req.body) {
    req.body = sanitizeObject(req.body);
  }
  
  if (req.query) {
    req.query = sanitizeObject(req.query);
  }
  
  next();
};

// Función de sanitización
const sanitizeObject = (obj) => {
  if (Array.isArray(obj)) {
    return obj.map(item => sanitizeObject(item));
  }
  
  if (obj !== null && typeof obj === 'object') {
    const sanitized = {};
    for (const [key, value] of Object.entries(obj)) {
      sanitized[key] = sanitizeObject(value);
    }
    return sanitized;
  }
  
  if (typeof obj === 'string') {
    return sanitizeString(obj);
  }
  
  return obj;
};

// Sanitización de strings
const sanitizeString = (str) => {
  if (typeof str !== 'string') return str;
  
  return str
    .replace(/[<>\"'&]/g, '')
    .replace(/\s+/g, ' ')
    .trim();
};

module.exports = {
  validateBody,
  validateQuery,
  validateParams,
  sanitizeData
};
```

### **5. Rutas Principales (routes/index.js)**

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

// Middleware de logging para todas las rutas
const { routeLogger } = require('../middleware/logging');
router.use(routeLogger);

// Rutas principales
router.use('/auth', authRoutes);
router.use('/users', userRoutes);
router.use('/products', productRoutes);
router.use('/orders', orderRoutes);
router.use('/admin', adminRoutes);

// Ruta de información de la API
router.get('/', (req, res) => {
  res.json({
    success: true,
    message: 'E-commerce API v1.0',
    endpoints: {
      auth: '/auth',
      users: '/users',
      products: '/products',
      orders: '/orders',
      admin: '/admin'
    },
    documentation: '/api-docs',
    health: '/health',
    metrics: '/metrics'
  });
});

module.exports = router;
```

### **6. Rutas de Productos (productRoutes.js)**

```javascript
// src/routes/productRoutes.js
const express = require('express');
const router = express.Router();

// Importar controladores y middleware
const productController = require('../controllers/productController');
const { authenticateToken, optionalAuth } = require('../middleware/auth');
const { requirePermission } = require('../middleware/authorization');
const { validateBody, validateQuery } = require('../validation/middleware');
const { productSchema, productQuerySchema } = require('../validation/schemas');
const { upload, processImage } = require('../middleware/fileUpload');

// Rutas públicas (solo lectura)
router.get('/', validateQuery(productQuerySchema), productController.getProducts);
router.get('/:id', productController.getProductById);
router.get('/category/:category', productController.getProductsByCategory);

// Rutas protegidas
router.use(authenticateToken);

// CRUD de productos (solo admin y moderador)
router.post('/',
  requirePermission('products', 'create'),
  upload.single('image'),
  processImage,
  validateBody(productSchema),
  productController.createProduct
);

router.put('/:id',
  requirePermission('products', 'update'),
  upload.single('image'),
  processImage,
  validateBody(productSchema),
  productController.updateProduct
);

router.delete('/:id',
  requirePermission('products', 'delete'),
  productController.deleteProduct
);

// Rutas de gestión de imágenes
router.post('/:id/images',
  requirePermission('products', 'update'),
  upload.array('images', 5),
  productController.addProductImages
);

router.delete('/:id/images/:imageId',
  requirePermission('products', 'update'),
  productController.removeProductImage
);

module.exports = router;
```

---

## 🧪 Testing del Proyecto

### **1. Tests de Integración**

```javascript
// tests/integration/product.test.js
const request = require('supertest');
const app = require('../../src/app');
const { connectTestDB, clearTestDB, closeTestDB } = require('../utils/testDB');

describe('Product API Integration Tests', () => {
  let authToken;
  
  beforeAll(async () => {
    await connectTestDB();
  });
  
  beforeEach(async () => {
    await clearTestDB();
    // Crear usuario de prueba y obtener token
    authToken = await createTestUserAndGetToken();
  });
  
  afterAll(async () => {
    await closeTestDB();
  });
  
  describe('GET /api/v1/products', () => {
    it('should return products with pagination', async () => {
      // Crear productos de prueba
      await createTestProducts(15);
      
      const response = await request(app)
        .get('/api/v1/products')
        .query({ page: 1, limit: 10 });
      
      expect(response.status).toBe(200);
      expect(response.body.success).toBe(true);
      expect(response.body.data.products).toHaveLength(10);
      expect(response.body.data.pagination.total).toBe(15);
    });
    
    it('should filter products by category', async () => {
      await createTestProducts(5, 'electronics');
      await createTestProducts(3, 'clothing');
      
      const response = await request(app)
        .get('/api/v1/products')
        .query({ category: 'electronics' });
      
      expect(response.status).toBe(200);
      expect(response.body.data.products).toHaveLength(5);
      expect(response.body.data.products.every(p => p.category === 'electronics')).toBe(true);
    });
  });
  
  describe('POST /api/v1/products', () => {
    it('should create product with valid data', async () => {
      const productData = {
        name: 'Test Product',
        description: 'A test product for testing purposes',
        price: 99.99,
        category: 'electronics',
        stock: 100
      };
      
      const response = await request(app)
        .post('/api/v1/products')
        .set('Authorization', `Bearer ${authToken}`)
        .send(productData);
      
      expect(response.status).toBe(201);
      expect(response.body.success).toBe(true);
      expect(response.body.data.product.name).toBe(productData.name);
    });
    
    it('should reject product with invalid data', async () => {
      const invalidProductData = {
        name: 'ab', // Muy corto
        price: -10, // Precio negativo
        category: 'invalid-category'
      };
      
      const response = await request(app)
        .post('/api/v1/products')
        .set('Authorization', `Bearer ${authToken}`)
        .send(invalidProductData);
      
      expect(response.status).toBe(400);
      expect(response.body.success).toBe(false);
      expect(response.body.code).toBe('VALIDATION_ERROR');
    });
  });
});
```

### **2. Tests de Middleware**

```javascript
// tests/middleware/auth.test.js
const request = require('supertest');
const express = require('express');
const { authenticateToken } = require('../../src/middleware/auth');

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
  
  it('should allow access with valid token', async () => {
    const token = generateValidToken();
    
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
});
```

---

## 🚀 Instrucciones de Uso

### **1. Configuración del Entorno**

```bash
# Instalar dependencias
npm install

# Configurar variables de entorno
cp .env.example .env

# Configurar base de datos
npm run db:setup

# Ejecutar migraciones
npm run db:migrate

# Ejecutar seeds
npm run db:seed
```

### **2. Ejecutar el Proyecto**

```bash
# Modo desarrollo
npm run dev

# Modo producción
npm start

# Modo testing
npm test

# Modo testing con coverage
npm run test:coverage
```

### **3. Testing de la API**

```bash
# Health check
curl http://localhost:3000/health

# Obtener productos
curl http://localhost:3000/api/v1/products

# Crear usuario (requiere autenticación)
curl -X POST http://localhost:3000/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"test@test.com","password":"Password123!","firstName":"John","lastName":"Doe"}'

# Login
curl -X POST http://localhost:3000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@test.com","password":"Password123!"}'
```

---

## 📊 Funcionalidades Implementadas

### **✅ Sistema de Autenticación**
- [x] Login/logout con JWT
- [x] Refresh tokens
- [x] Blacklist de tokens
- [x] Middleware de autenticación

### **✅ Sistema de Autorización**
- [x] Roles y permisos granulares
- [x] Middleware de autorización
- [x] Control de acceso por recurso

### **✅ Validación y Sanitización**
- [x] Esquemas Joi para todos los modelos
- [x] Sanitización automática XSS
- [x] Validación personalizada de negocio

### **✅ Manejo de Archivos**
- [x] Upload de imágenes con Multer
- [x] Procesamiento automático (compresión, thumbnails)
- [x] Organización por fecha
- [x] Validación de tipos MIME

### **✅ Seguridad y Rate Limiting**
- [x] Rate limiting por IP y usuario
- [x] Headers de seguridad
- [x] Validación de origen
- [x] Protección contra ataques comunes

### **✅ Logging y Monitoreo**
- [x] Sistema de logging estructurado
- [x] Rotación de archivos
- [x] Métricas en tiempo real
- [x] Dashboard de monitoreo

### **✅ Testing Completo**
- [x] Tests unitarios
- [x] Tests de integración
- [x] Tests de middleware
- [x] Cobertura de tests

---

## 🎯 Criterios de Evaluación

### **Nivel Básico (60-70%)**
- API funcional con autenticación básica
- CRUD de productos implementado
- Tests básicos funcionando
- Documentación básica

### **Nivel Intermedio (71-85%)**
- Todas las funcionalidades implementadas
- Sistema de roles y permisos funcionando
- Validación y sanitización implementada
- Tests de integración funcionando
- Manejo de archivos implementado

### **Nivel Avanzado (86-100%)**
- Implementación completa y robusta
- Sistema de monitoreo funcionando
- Rate limiting y seguridad implementada
- Tests exhaustivos con alta cobertura
- Optimizaciones de rendimiento
- Documentación completa

---

## 🚀 Próximos Pasos

### **Después de completar el proyecto integrador:**

1. ✅ **API de E-commerce** implementada completamente
2. ✅ **Sistema de autenticación** funcionando
3. ✅ **Autorización por roles** implementada
4. ✅ **Validación y sanitización** configurada
5. ✅ **Manejo de archivos** implementado
6. ✅ **Seguridad y rate limiting** configurado
7. ✅ **Logging y monitoreo** funcionando
8. ✅ **Testing completo** implementado

### **Próximo paso:**
- [Revisar métricas de aprendizaje](09-learning-metrics.md)

---

## 🔗 Recursos Adicionales

### **Documentación:**
- [Express.js Documentation](https://expressjs.com/)
- [JWT Documentation](https://jwt.io/)
- [Multer Documentation](https://github.com/expressjs/multer)

---

*Contenido del Módulo 2: Middleware y Rutas*
*Archivo: 08-project-integrator.md*
