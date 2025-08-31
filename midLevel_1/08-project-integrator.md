# 🚀 Proyecto Integrador: API RESTful Avanzada

## 🎯 Objetivo

Crear una API completa que integre todos los conceptos aprendidos en el Módulo 4: APIs RESTful Avanzadas, implementando versionado, documentación automática, testing integral, manejo de errores avanzado, logging, monitoreo y arquitectura escalable.

---

## 🏗️ Estructura del Proyecto

### **Descripción del Proyecto**

**API de E-commerce Avanzada** - Una plataforma completa de comercio electrónico que demuestra todas las técnicas avanzadas de desarrollo de APIs RESTful.

### **Características Principales**

✅ **Versionado de APIs** - Soporte para múltiples versiones  
✅ **Documentación Automática** - Swagger/OpenAPI 3.0 completo  
✅ **Testing Integral** - Cobertura completa de tests  
✅ **Manejo de Errores** - Sistema robusto y centralizado  
✅ **Logging Estructurado** - Winston con rotación de archivos  
✅ **Monitoreo en Tiempo Real** - Métricas de performance  
✅ **Arquitectura Escalable** - Clean Architecture implementada  
✅ **Validación Avanzada** - Joi con sanitización  
✅ **Seguridad Robusta** - JWT, roles, rate limiting  
✅ **Performance Optimizada** - Cache, compresión, optimizaciones  

---

## 📁 Estructura de Directorios

```bash
api-restful-avanzada/
├── src/
│   ├── config/
│   │   ├── database.js          # Configuración de MongoDB
│   │   ├── redis.js             # Configuración de Redis
│   │   ├── swagger.js           # Configuración de Swagger
│   │   ├── logger.js            # Configuración de Winston
│   │   └── environment.js       # Variables de entorno
│   ├── entities/
│   │   ├── User.js              # Entidad de usuario
│   │   ├── Product.js           # Entidad de producto
│   │   ├── Order.js             # Entidad de orden
│   │   ├── Category.js          # Entidad de categoría
│   │   └── Review.js            # Entidad de review
│   ├── useCases/
│   │   ├── user/
│   │   │   ├── CreateUserUseCase.js
│   │   │   ├── UpdateUserUseCase.js
│   │   │   └── DeleteUserUseCase.js
│   │   ├── product/
│   │   │   ├── CreateProductUseCase.js
│   │   │   ├── UpdateProductUseCase.js
│   │   │   └── SearchProductsUseCase.js
│   │   └── order/
│   │       ├── CreateOrderUseCase.js
│   │       ├── ProcessPaymentUseCase.js
│   │       └── UpdateOrderStatusUseCase.js
│   ├── repositories/
│   │   ├── BaseRepository.js    # Repositorio base
│   │   ├── UserRepository.js    # Repositorio de usuarios
│   │   ├── ProductRepository.js # Repositorio de productos
│   │   └── OrderRepository.js   # Repositorio de órdenes
│   ├── controllers/
│   │   ├── v1/
│   │   │   ├── UserController.js
│   │   │   ├── ProductController.js
│   │   │   └── OrderController.js
│   │   └── v2/
│   │       ├── UserController.js
│   │       ├── ProductController.js
│   │       └── OrderController.js
│   ├── middleware/
│   │   ├── auth.js              # Autenticación JWT
│   │   ├── validation.js        # Validación Joi
│   │   ├── rateLimit.js         # Rate limiting
│   │   ├── errorHandler.js      # Manejo de errores
│   │   ├── requestLogger.js     # Logging de requests
│   │   ├── versioning.js        # Versionado de APIs
│   │   └── compression.js       # Compresión de respuestas
│   ├── routes/
│   │   ├── v1/
│   │   │   ├── users.js
│   │   │   ├── products.js
│   │   │   └── orders.js
│   │   ├── v2/
│   │   │   ├── users.js
│   │   │   ├── products.js
│   │   │   └── orders.js
│   │   ├── health.js            # Health checks
│   │   ├── metrics.js           # Métricas de performance
│   │   └── versions.js          # Información de versiones
│   ├── services/
│   │   ├── AuthService.js       # Servicio de autenticación
│   │   ├── EmailService.js      # Servicio de email
│   │   ├── PaymentService.js    # Servicio de pagos
│   │   ├── CacheService.js      # Servicio de cache
│   │   └── NotificationService.js # Servicio de notificaciones
│   ├── utils/
│   │   ├── logger.js            # Logger principal
│   │   ├── metrics.js           # Colector de métricas
│   │   ├── crypto.js            # Utilidades de criptografía
│   │   └── validators.js        # Validadores personalizados
│   ├── errors/
│   │   ├── AppError.js          # Clase base de errores
│   │   ├── DomainErrors.js      # Errores específicos del dominio
│   │   └── ValidationErrors.js  # Errores de validación
│   └── app.js                   # Aplicación principal
├── tests/
│   ├── unit/                    # Tests unitarios
│   ├── integration/             # Tests de integración
│   ├── e2e/                     # Tests end-to-end
│   └── fixtures/                # Datos de prueba
├── logs/                        # Archivos de log
├── docs/                        # Documentación adicional
├── scripts/                     # Scripts de utilidad
├── .env.example                 # Variables de entorno de ejemplo
├── .gitignore                   # Archivos a ignorar
├── package.json                 # Dependencias del proyecto
├── jest.config.js               # Configuración de Jest
├── swagger.json                 # Especificación OpenAPI
└── README.md                    # Documentación del proyecto
```

---

## 📦 Dependencias del Proyecto

### **package.json**

```json
{
  "name": "api-restful-avanzada",
  "version": "1.0.0",
  "description": "API RESTful Avanzada con todas las mejores prácticas",
  "main": "src/app.js",
  "scripts": {
    "start": "node src/app.js",
    "dev": "nodemon src/app.js",
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage",
    "test:e2e": "jest --config jest.e2e.config.js",
    "lint": "eslint src/",
    "lint:fix": "eslint src/ --fix",
    "format": "prettier --write src/",
    "docs:generate": "swagger-jsdoc -d swaggerDef.js -o swagger.json",
    "docs:serve": "swagger-ui-serve swagger.json",
    "seed": "node scripts/seed.js",
    "migrate": "node scripts/migrate.js",
    "health": "curl http://localhost:3000/health",
    "metrics": "curl http://localhost:3000/metrics"
  },
  "dependencies": {
    "express": "^4.18.2",
    "mongoose": "^7.5.0",
    "redis": "^4.6.8",
    "bcryptjs": "^2.4.3",
    "jsonwebtoken": "^9.0.2",
    "joi": "^17.9.2",
    "helmet": "^7.0.0",
    "cors": "^2.8.5",
    "express-rate-limit": "^6.10.0",
    "express-mongo-sanitize": "^2.2.0",
    "xss-clean": "^0.1.1",
    "hpp": "^0.2.3",
    "compression": "^1.7.4",
    "multer": "^1.4.5-lts.1",
    "sharp": "^0.32.5",
    "nodemailer": "^6.9.4",
    "stripe": "^12.18.0",
    "winston": "^3.10.0",
    "winston-daily-rotate-file": "^4.7.1",
    "swagger-jsdoc": "^6.2.8",
    "swagger-ui-express": "^5.0.0",
    "dotenv": "^16.3.1",
    "uuid": "^9.0.0",
    "moment": "^2.29.4",
    "lodash": "^4.17.21"
  },
  "devDependencies": {
    "nodemon": "^3.0.1",
    "jest": "^29.6.2",
    "supertest": "^6.3.3",
    "mongodb-memory-server": "^8.12.2",
    "eslint": "^8.47.0",
    "prettier": "^3.0.2",
    "autocannon": "^7.10.0",
    "artillery": "^2.0.0-27"
  },
  "engines": {
    "node": ">=16.0.0",
    "npm": ">=8.0.0"
  },
  "keywords": [
    "express",
    "api",
    "rest",
    "nodejs",
    "mongodb",
    "swagger",
    "testing",
    "architecture"
  ],
  "author": "Tu Nombre",
  "license": "MIT"
}
```

---

## 🔧 Configuración del Entorno

### **Variables de Entorno (.env)**

```bash
# Configuración del servidor
NODE_ENV=development
PORT=3000
HOST=localhost

# Base de datos
MONGODB_URI=mongodb://localhost:27017/api_avanzada
MONGODB_TEST_URI=mongodb://localhost:27017/api_avanzada_test

# Redis
REDIS_URL=redis://localhost:6379
REDIS_PASSWORD=
REDIS_DB=0

# JWT
JWT_SECRET=tu_jwt_secret_super_seguro_aqui
JWT_EXPIRES_IN=1h
JWT_REFRESH_SECRET=tu_refresh_secret_super_seguro_aqui
JWT_REFRESH_EXPIRES_IN=7d

# Bcrypt
BCRYPT_ROUNDS=12

# Rate Limiting
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100

# Logging
LOG_LEVEL=info
LOG_DIR=logs
LOG_MAX_SIZE=20m
LOG_MAX_FILES=14d

# Swagger
SWAGGER_TITLE=API RESTful Avanzada
SWAGGER_VERSION=1.0.0
SWAGGER_DESCRIPTION=API completa con todas las mejores prácticas

# Email
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=tu_email@gmail.com
SMTP_PASS=tu_password_de_aplicacion

# Stripe
STRIPE_SECRET_KEY=sk_test_tu_stripe_secret_key
STRIPE_WEBHOOK_SECRET=whsec_tu_webhook_secret

# AWS S3 (opcional)
AWS_ACCESS_KEY_ID=tu_aws_access_key
AWS_SECRET_ACCESS_KEY=tu_aws_secret_key
AWS_REGION=us-east-1
AWS_S3_BUCKET=tu_bucket_name

# Monitoreo
PROMETHEUS_PORT=9090
HEALTH_CHECK_INTERVAL=30000
METRICS_COLLECTION_INTERVAL=5000

# Seguridad
CORS_ORIGIN=http://localhost:3000
HELMET_CONTENT_SECURITY_POLICY=true
XSS_PROTECTION=true
HPP_PROTECTION=true
```

---

## 🚀 Implementación Principal

### **1. Aplicación Principal (app.js)**

```javascript
// src/app.js
const express = require('express');
const mongoose = require('mongoose');
const Redis = require('redis');
const helmet = require('helmet');
const cors = require('cors');
const compression = require('compression');
require('dotenv').config();

// Importar configuraciones
const databaseConfig = require('./config/database');
const redisConfig = require('./config/redis');
const swaggerConfig = require('./config/swagger');
const loggerConfig = require('./config/logger');

// Importar middleware
const errorHandler = require('./middleware/errorHandler');
const requestLogger = require('./middleware/requestLogger');
const versioning = require('./middleware/versioning');
const rateLimit = require('./middleware/rateLimit');

// Importar rutas
const v1Routes = require('./routes/v1');
const v2Routes = require('./routes/v2');
const healthRoutes = require('./routes/health');
const metricsRoutes = require('./routes/metrics');
const versionsRoutes = require('./routes/versions');

// Importar servicios
const { logger } = require('./utils/logger');
const MetricsCollector = require('./utils/metrics');

class App {
  constructor() {
    this.app = express();
    this.port = process.env.PORT || 3000;
    this.metrics = new MetricsCollector();
    
    this.initializeDatabase();
    this.initializeRedis();
    this.initializeMiddleware();
    this.initializeRoutes();
    this.initializeSwagger();
    this.initializeErrorHandling();
    this.initializeMetrics();
  }
  
  async initializeDatabase() {
    try {
      await mongoose.connect(process.env.MONGODB_URI, {
        useNewUrlParser: true,
        useUnifiedTopology: true,
        maxPoolSize: 10,
        serverSelectionTimeoutMS: 5000,
        socketTimeoutMS: 45000,
      });
      
      logger.info('✅ Conectado a MongoDB');
      
      // Eventos de conexión
      mongoose.connection.on('error', (err) => {
        logger.error('❌ Error de MongoDB:', err);
      });
      
      mongoose.connection.on('disconnected', () => {
        logger.warn('⚠️ Desconectado de MongoDB');
      });
      
    } catch (error) {
      logger.error('❌ Error conectando a MongoDB:', error);
      process.exit(1);
    }
  }
  
  async initializeRedis() {
    try {
      this.redis = Redis.createClient({
        url: process.env.REDIS_URL,
        password: process.env.REDIS_PASSWORD,
        db: process.env.REDIS_DB || 0
      });
      
      await this.redis.connect();
      logger.info('✅ Conectado a Redis');
      
      this.redis.on('error', (err) => {
        logger.error('❌ Error de Redis:', err);
      });
      
      this.redis.on('disconnect', () => {
        logger.warn('⚠️ Desconectado de Redis');
      });
      
    } catch (error) {
      logger.error('❌ Error conectando a Redis:', error);
      // No salir del proceso, Redis es opcional
    }
  }
  
  initializeMiddleware() {
    // Middleware de seguridad
    this.app.use(helmet({
      contentSecurityPolicy: {
        directives: {
          defaultSrc: ["'self'"],
          styleSrc: ["'self'", "'unsafe-inline'"],
          scriptSrc: ["'self'"],
          imgSrc: ["'self'", "data:", "https:"],
        },
      },
      crossOriginEmbedderPolicy: false,
    }));
    
    // CORS
    this.app.use(cors({
      origin: process.env.CORS_ORIGIN || '*',
      credentials: true,
      methods: ['GET', 'POST', 'PUT', 'DELETE', 'PATCH'],
      allowedHeaders: ['Content-Type', 'Authorization', 'X-Requested-With']
    }));
    
    // Compresión
    this.app.use(compression({
      level: 6,
      threshold: 1024,
      filter: (req, res) => {
        if (req.headers['x-no-compression']) {
          return false;
        }
        return compression.filter(req, res);
      }
    }));
    
    // Parsing
    this.app.use(express.json({ limit: '10mb' }));
    this.app.use(express.urlencoded({ extended: true, limit: '10mb' }));
    
    // Rate limiting
    this.app.use(rateLimit());
    
    // Request logging
    this.app.use(requestLogger(this.metrics));
    
    // Versioning
    this.app.use('/api', versioning());
  }
  
  initializeRoutes() {
    // Health check
    this.app.use('/health', healthRoutes);
    
    // Métricas
    this.app.use('/metrics', metricsRoutes);
    
    // Información de versiones
    this.app.use('/api/versions', versionsRoutes);
    
    // Rutas versionadas
    this.app.use('/api/v1', v1Routes);
    this.app.use('/api/v2', v2Routes);
    
    // 404 handler
    this.app.use('*', (req, res) => {
      res.status(404).json({
        success: false,
        error: 'Ruta no encontrada',
        code: 'NOT_FOUND',
        timestamp: new Date().toISOString(),
        path: req.originalUrl
      });
    });
  }
  
  initializeSwagger() {
    try {
      swaggerConfig.setup(this.app, {
        path: '/api-docs',
        customSiteTitle: 'API RESTful Avanzada - Documentación',
        customCss: '.swagger-ui .topbar { display: none }',
        swaggerOptions: {
          persistAuthorization: true,
          displayRequestDuration: true,
          filter: true,
          tryItOutEnabled: true
        }
      });
      
      logger.info('✅ Swagger configurado en /api-docs');
      
    } catch (error) {
      logger.error('❌ Error configurando Swagger:', error);
    }
  }
  
  initializeErrorHandling() {
    // Middleware de manejo de errores
    this.app.use(errorHandler.handleError);
    
    // Manejo de errores no capturados
    process.on('uncaughtException', (error) => {
      logger.error('❌ Excepción no capturada:', error);
      process.exit(1);
    });
    
    process.on('unhandledRejection', (reason, promise) => {
      logger.error('❌ Promesa rechazada no manejada:', reason);
      process.exit(1);
    });
  }
  
  initializeMetrics() {
    // Endpoint de métricas
    this.app.get('/metrics', (req, res) => {
      res.set('Content-Type', 'text/plain');
      res.send(this.metrics.getPrometheusMetrics());
    });
    
    // Recolectar métricas del sistema
    setInterval(() => {
      this.metrics.recordMemoryUsage();
      this.metrics.recordCpuUsage();
    }, process.env.METRICS_COLLECTION_INTERVAL || 5000);
    
    logger.info('✅ Sistema de métricas inicializado');
  }
  
  async start() {
    try {
      this.server = this.app.listen(this.port, () => {
        logger.info(`🚀 Servidor corriendo en http://localhost:${this.port}`);
        logger.info(`📖 Documentación disponible en http://localhost:${this.port}/api-docs`);
        logger.info(`📊 Métricas disponibles en http://localhost:${this.port}/metrics`);
        logger.info(`🏥 Health check en http://localhost:${this.port}/health`);
      });
      
      // Graceful shutdown
      process.on('SIGTERM', () => this.gracefulShutdown());
      process.on('SIGINT', () => this.gracefulShutdown());
      
    } catch (error) {
      logger.error('❌ Error iniciando servidor:', error);
      process.exit(1);
    }
  }
  
  async gracefulShutdown() {
    logger.info('🔄 Iniciando shutdown graceful...');
    
    // Cerrar servidor HTTP
    if (this.server) {
      this.server.close(() => {
        logger.info('✅ Servidor HTTP cerrado');
      });
    }
    
    // Cerrar conexiones de base de datos
    if (mongoose.connection.readyState === 1) {
      await mongoose.connection.close();
      logger.info('✅ Conexión de MongoDB cerrada');
    }
    
    // Cerrar conexión de Redis
    if (this.redis && this.redis.isReady) {
      await this.redis.quit();
      logger.info('✅ Conexión de Redis cerrada');
    }
    
    logger.info('✅ Shutdown graceful completado');
    process.exit(0);
  }
}

// Crear y iniciar aplicación
const app = new App();
app.start();

module.exports = app;
```

---

## 📊 Funcionalidades Implementadas

### **✅ Sistema de Versionado**
- Versionado por URL (`/api/v1/`, `/api/v2/`)
- Versionado por headers (`Accept: application/vnd.api+json;version=2`)
- Versionado por query parameters (`?version=2`)
- Sistema de deprecación con warnings
- Logging de uso de versiones
- Endpoint `/api/versions` con información

### **✅ Documentación Automática**
- Swagger/OpenAPI 3.0 completo
- Documentación automática de todas las rutas
- Esquemas de request/response detallados
- Ejemplos de uso para cada endpoint
- Autenticación Bearer en la documentación
- Endpoints de especificación JSON/YAML
- UI personalizada de Swagger

### **✅ Testing Integral**
- Jest configurado con cobertura completa
- Tests unitarios para todos los controladores
- Tests de integración para todas las rutas
- Tests de middleware (auth, validation, etc.)
- Tests de base de datos con MongoMemoryServer
- Tests de manejo de errores
- Tests de validaciones Joi
- Tests de performance con autocannon

### **✅ Manejo de Errores Robusto**
- Clases de error personalizadas (AppError, DomainErrors)
- Middleware de manejo de errores centralizado
- Logging estructurado de todos los errores
- Métricas de errores en tiempo real
- Respuestas de error consistentes
- Manejo de errores de base de datos
- Manejo de errores de validación
- Sistema de alertas para errores críticos

### **✅ Logging y Monitoreo Avanzado**
- Winston configurado con rotación de archivos
- Middleware de logging de requests
- Sistema de métricas de performance
- Métricas de HTTP requests
- Métricas de operaciones de DB
- Monitoreo de recursos del sistema
- Endpoint de métricas Prometheus
- Dashboard de métricas en tiempo real

### **✅ Arquitectura Escalable**
- Estructura de directorios modular
- Capa de entidades (Entities)
- Capa de casos de uso (Use Cases)
- Capa de interfaces (Interfaces)
- Patrón Repository para acceso a datos
- Inyección de dependencias
- Separación de responsabilidades
- Tests unitarios por capa

---

## 🧪 Comandos de Testing

### **Ejecutar Tests**

```bash
# Tests unitarios
npm test

# Tests en modo watch
npm run test:watch

# Tests con cobertura
npm run test:coverage

# Tests end-to-end
npm run test:e2e

# Tests de performance
npm run test:perf
```

### **Verificar Funcionalidad**

```bash
# Health check
npm run health

# Métricas
npm run metrics

# Generar documentación
npm run docs:generate

# Servir documentación
npm run docs:serve
```

---

## 📚 Próximos Pasos

### **Después de completar el proyecto integrador:**

1. ✅ **API RESTful Avanzada** implementada
2. ✅ **Sistema de versionado** completo
3. ✅ **Documentación automática** configurada
4. ✅ **Testing integral** implementado
5. ✅ **Manejo de errores** robusto
6. ✅ **Logging y monitoreo** avanzado
7. ✅ **Arquitectura escalable** implementada
8. ✅ **Validación avanzada** configurada

### **Próximo paso:**
- [Implementar métricas de aprendizaje](09-learning-metrics.md)

---

## 🔗 Recursos Adicionales

### **Documentación del Proyecto**:
- [README del Proyecto](../README.md)
- [Guía de Instalación](./docs/installation.md)
- [Guía de Uso](./docs/usage.md)
- [API Reference](./docs/api-reference.md)

---

*Contenido del Módulo 4: APIs RESTful Avanzadas*
*Archivo: 08-project-integrator.md*
