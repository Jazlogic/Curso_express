# 🔧 Testing de Middleware

## 🎯 Objetivo

Implementar testing completo de middleware para APIs, incluyendo testing de autenticación, autorización, validación, logging y middleware personalizados.

---

## 🚀 Configuración de Testing de Middleware

### **¿Por qué testing de middleware?**

✅ **Validación de flujo** - Verificar que el middleware se ejecuta en el orden correcto  
✅ **Testing de lógica** - Asegurar que la lógica de negocio funciona correctamente  
✅ **Testing de errores** - Validar el manejo de errores y excepciones  
✅ **Testing de performance** - Identificar cuellos de botella en el middleware  
✅ **Testing de seguridad** - Verificar que las protecciones funcionan correctamente  

---

## 🔧 Setup de Testing de Middleware

### **1. Configuración de Testing de Middleware**

```javascript
// tests/middleware/middlewareTestUtils.js
const request = require('supertest');
const express = require('express');

class MiddlewareTestUtils {
  constructor() {
    this.app = null;
    this.testRoutes = new Map();
  }

  // Crear aplicación Express de prueba
  createTestApp() {
    this.app = express();
    
    // Middleware básico
    this.app.use(express.json());
    this.app.use(express.urlencoded({ extended: true }));
    
    return this.app;
  }

  // Agregar middleware a la aplicación de prueba
  addMiddleware(middleware, position = 'before') {
    if (position === 'before') {
      this.app.use(middleware);
    } else {
      // Agregar después de las rutas existentes
      const router = express.Router();
      router.use(middleware);
      this.app.use(router);
    }
    
    return this.app;
  }

  // Agregar ruta de prueba
  addTestRoute(method, path, handler, middleware = []) {
    const routeKey = `${method.toUpperCase()}:${path}`;
    
    if (middleware.length > 0) {
      this.app[method](path, ...middleware, handler);
    } else {
      this.app[method](path, handler);
    }
    
    this.testRoutes.set(routeKey, { method, path, handler, middleware });
    
    return this.app;
  }

  // Crear request de prueba
  createTestRequest() {
    return request(this.app);
  }

  // Simular request con diferentes headers
  createRequestWithHeaders(headers = {}) {
    const req = request(this.app);
    
    Object.entries(headers).forEach(([key, value]) => {
      req.set(key, value);
    });
    
    return req;
  }

  // Simular request con diferentes cookies
  createRequestWithCookies(cookies = {}) {
    const req = request(this.app);
    
    Object.entries(cookies).forEach(([key, value]) => {
      req.set('Cookie', `${key}=${value}`);
    });
    
    return req;
  }

  // Simular request con diferentes parámetros
  createRequestWithParams(params = {}) {
    const req = request(this.app);
    
    Object.entries(params).forEach(([key, value]) => {
      if (typeof value === 'object') {
        req.send(value);
      } else {
        req.query(key, value);
      }
    });
    
    return req;
  }

  // Crear middleware mock
  createMockMiddleware(options = {}) {
    const {
      name = 'MockMiddleware',
      shouldCallNext = true,
      shouldThrowError = false,
      errorMessage = 'Mock middleware error',
      executionTime = 0,
      modifyRequest = null,
      modifyResponse = null,
      logExecution = true
    } = options;

    return (req, res, next) => {
      if (logExecution) {
        console.log(`🔄 ${name} ejecutándose...`);
      }

      // Simular tiempo de ejecución
      if (executionTime > 0) {
        setTimeout(() => {
          this.executeMockMiddleware(req, res, next, {
            shouldCallNext,
            shouldThrowError,
            errorMessage,
            modifyRequest,
            modifyResponse,
            name
          });
        }, executionTime);
      } else {
        this.executeMockMiddleware(req, res, next, {
          shouldCallNext,
          shouldThrowError,
          errorMessage,
          modifyRequest,
          modifyResponse,
          name
        });
      }
    };
  }

  // Ejecutar middleware mock
  executeMockMiddleware(req, res, next, options) {
    const {
      shouldCallNext,
      shouldThrowError,
      errorMessage,
      modifyRequest,
      modifyResponse,
      name
    } = options;

    try {
      // Modificar request si se especifica
      if (modifyRequest && typeof modifyRequest === 'function') {
        modifyRequest(req);
      }

      // Modificar response si se especifica
      if (modifyResponse && typeof modifyResponse === 'function') {
        modifyResponse(res);
      }

      // Simular error si se especifica
      if (shouldThrowError) {
        throw new Error(errorMessage);
      }

      // Llamar next o terminar
      if (shouldCallNext) {
        next();
      } else {
        res.status(200).json({ message: `${name} completed` });
      }

      if (options.logExecution) {
        console.log(`✅ ${name} completado`);
      }
    } catch (error) {
      if (options.logExecution) {
        console.log(`❌ ${name} error: ${error.message}`);
      }
      next(error);
    }
  }

  // Crear middleware de autenticación mock
  createMockAuthMiddleware(options = {}) {
    const {
      shouldAuthenticate = true,
      userRole = 'user',
      userId = 'mock-user-id',
      shouldExpire = false,
      expirationTime = 5000
    } = options;

    return (req, res, next) => {
      if (shouldExpire) {
        setTimeout(() => {
          req.user = null;
          next();
        }, expirationTime);
        return;
      }

      if (shouldAuthenticate) {
        req.user = {
          id: userId,
          email: 'mock@example.com',
          role: userRole,
          isAuthenticated: true
        };
        next();
      } else {
        req.user = null;
        next();
      }
    };
  }

  // Crear middleware de autorización mock
  createMockAuthzMiddleware(allowedRoles = ['admin']) {
    return (req, res, next) => {
      if (!req.user) {
        return res.status(401).json({ error: 'Usuario no autenticado' });
      }

      if (!allowedRoles.includes(req.user.role)) {
        return res.status(403).json({ error: 'Acceso denegado' });
      }

      next();
    };
  }

  // Crear middleware de validación mock
  createMockValidationMiddleware(shouldValidate = true, validationErrors = []) {
    return (req, res, next) => {
      if (!shouldValidate) {
        return res.status(400).json({ 
          error: 'Validación fallida',
          details: validationErrors
        });
      }

      next();
    };
  }

  // Crear middleware de rate limiting mock
  createMockRateLimitMiddleware(options = {}) {
    const {
      shouldLimit = false,
      limitMessage = 'Rate limit exceeded',
      remainingRequests = 10,
      resetTime = Date.now() + 60000
    } = options;

    return (req, res, next) => {
      if (shouldLimit) {
        res.set({
          'X-RateLimit-Limit': '100',
          'X-RateLimit-Remaining': '0',
          'X-RateLimit-Reset': resetTime
        });
        
        return res.status(429).json({ error: limitMessage });
      }

      res.set({
        'X-RateLimit-Limit': '100',
        'X-RateLimit-Remaining': remainingRequests,
        'X-RateLimit-Reset': resetTime
      });

      next();
    };
  }

  // Crear middleware de logging mock
  createMockLoggingMiddleware(options = {}) {
    const {
      shouldLog = true,
      logLevel = 'info',
      logMessage = 'Request logged',
      shouldFail = false
    } = options;

    return (req, res, next) => {
      if (shouldFail) {
        return next(new Error('Logging failed'));
      }

      if (shouldLog) {
        console.log(`📝 [${logLevel.toUpperCase()}] ${logMessage}: ${req.method} ${req.path}`);
      }

      next();
    };
  }

  // Crear middleware de compresión mock
  createMockCompressionMiddleware(options = {}) {
    const {
      shouldCompress = true,
      compressionRatio = 0.7,
      shouldFail = false
    } = options;

    return (req, res, next) => {
      if (shouldFail) {
        return next(new Error('Compression failed'));
      }

      if (shouldCompress) {
        res.set('Content-Encoding', 'gzip');
        res.set('Content-Length', Math.floor(req.headers['content-length'] * compressionRatio));
      }

      next();
    };
  }

  // Crear middleware de CORS mock
  createMockCorsMiddleware(options = {}) {
    const {
      allowedOrigins = ['http://localhost:3000'],
      allowedMethods = ['GET', 'POST', 'PUT', 'DELETE'],
      allowedHeaders = ['Content-Type', 'Authorization'],
      shouldFail = false
    } = options;

    return (req, res, next) => {
      if (shouldFail) {
        return next(new Error('CORS failed'));
      }

      const origin = req.headers.origin;
      
      if (allowedOrigins.includes(origin)) {
        res.set('Access-Control-Allow-Origin', origin);
      }

      res.set('Access-Control-Allow-Methods', allowedMethods.join(', '));
      res.set('Access-Control-Allow-Headers', allowedHeaders.join(', '));

      if (req.method === 'OPTIONS') {
        res.status(200).end();
        return;
      }

      next();
    };
  }

  // Limpiar aplicación de prueba
  cleanup() {
    this.app = null;
    this.testRoutes.clear();
  }
}

module.exports = MiddlewareTestUtils;
```

---

## 🧪 Testing de Middleware de Autenticación

### **1. Testing de JWT Middleware**

```javascript
// tests/middleware/authMiddleware.test.js
const request = require('supertest');
const express = require('express');
const jwt = require('jsonwebtoken');
const MiddlewareTestUtils = require('./middlewareTestUtils');

describe('Authentication Middleware Testing', () => {
  let middlewareUtils;
  let app;
  let authMiddleware;

  beforeAll(() => {
    middlewareUtils = new MiddlewareTestUtils();
    
    // Importar el middleware de autenticación real
    authMiddleware = require('../../../src/middleware/authMiddleware');
  });

  beforeEach(() => {
    app = middlewareUtils.createTestApp();
  });

  afterEach(() => {
    middlewareUtils.cleanup();
  });

  describe('JWT Authentication Middleware', () => {
    test('should authenticate valid JWT token', async () => {
      // Crear token JWT válido
      const validToken = jwt.sign(
        { userId: '123', email: 'test@example.com', role: 'user' },
        process.env.JWT_SECRET || 'test-secret',
        { expiresIn: '1h' }
      );

      // Agregar middleware de autenticación
      app.use(authMiddleware.authenticateJWT);

      // Agregar ruta protegida
      app.get('/protected', (req, res) => {
        res.json({ 
          message: 'Access granted',
          user: req.user
        });
      });

      // Hacer request con token válido
      const response = await request(app)
        .get('/protected')
        .set('Authorization', `Bearer ${validToken}`);

      expect(response.status).toBe(200);
      expect(response.body.message).toBe('Access granted');
      expect(response.body.user).toBeDefined();
      expect(response.body.user.userId).toBe('123');
    });

    test('should reject request without token', async () => {
      app.use(authMiddleware.authenticateJWT);
      
      app.get('/protected', (req, res) => {
        res.json({ message: 'Access granted' });
      });

      const response = await request(app)
        .get('/protected');

      expect(response.status).toBe(401);
      expect(response.body.error).toContain('token');
    });

    test('should reject request with invalid token', async () => {
      app.use(authMiddleware.authenticateJWT);
      
      app.get('/protected', (req, res) => {
        res.json({ message: 'Access granted' });
      });

      const response = await request(app)
        .get('/protected')
        .set('Authorization', 'Bearer invalid-token');

      expect(response.status).toBe(401);
      expect(response.body.error).toContain('token');
    });

    test('should reject expired token', async () => {
      // Crear token expirado
      const expiredToken = jwt.sign(
        { userId: '123', email: 'test@example.com' },
        process.env.JWT_SECRET || 'test-secret',
        { expiresIn: '1s' }
      );

      // Esperar a que expire
      await new Promise(resolve => setTimeout(resolve, 1100));

      app.use(authMiddleware.authenticateJWT);
      
      app.get('/protected', (req, res) => {
        res.json({ message: 'Access granted' });
      });

      const response = await request(app)
        .get('/protected')
        .set('Authorization', `Bearer ${expiredToken}`);

      expect(response.status).toBe(401);
      expect(response.body.error).toContain('expirado');
    });

    test('should handle malformed authorization header', async () => {
      app.use(authMiddleware.authenticateJWT);
      
      app.get('/protected', (req, res) => {
        res.json({ message: 'Access granted' });
      });

      const response = await request(app)
        .get('/protected')
        .set('Authorization', 'InvalidFormat');

      expect(response.status).toBe(401);
      expect(response.body.error).toContain('formato');
    });
  });

  describe('Role-Based Authorization Middleware', () => {
    test('should allow access for authorized role', async () => {
      const validToken = jwt.sign(
        { userId: '123', email: 'admin@example.com', role: 'admin' },
        process.env.JWT_SECRET || 'test-secret',
        { expiresIn: '1h' }
      );

      app.use(authMiddleware.authenticateJWT);
      app.use(authMiddleware.requireRole('admin'));

      app.get('/admin', (req, res) => {
        res.json({ message: 'Admin access granted' });
      });

      const response = await request(app)
        .get('/admin')
        .set('Authorization', `Bearer ${validToken}`);

      expect(response.status).toBe(200);
      expect(response.body.message).toBe('Admin access granted');
    });

    test('should deny access for unauthorized role', async () => {
      const validToken = jwt.sign(
        { userId: '123', email: 'user@example.com', role: 'user' },
        process.env.JWT_SECRET || 'test-secret',
        { expiresIn: '1h' }
      );

      app.use(authMiddleware.authenticateJWT);
      app.use(authMiddleware.requireRole('admin'));

      app.get('/admin', (req, res) => {
        res.json({ message: 'Admin access granted' });
      });

      const response = await request(app)
        .get('/admin')
        .set('Authorization', `Bearer ${validToken}`);

      expect(response.status).toBe(403);
      expect(response.body.error).toContain('autorizado');
    });

    test('should handle multiple required roles', async () => {
      const validToken = jwt.sign(
        { userId: '123', email: 'moderator@example.com', role: 'moderator' },
        process.env.JWT_SECRET || 'test-secret',
        { expiresIn: '1h' }
      );

      app.use(authMiddleware.authenticateJWT);
      app.use(authMiddleware.requireAnyRole(['admin', 'moderator']));

      app.get('/moderate', (req, res) => {
        res.json({ message: 'Moderation access granted' });
      });

      const response = await request(app)
        .get('/moderate')
        .set('Authorization', `Bearer ${validToken}`);

      expect(response.status).toBe(200);
      expect(response.body.message).toBe('Moderation access granted');
    });
  });

  describe('Optional Authentication Middleware', () => {
    test('should set user when token is provided', async () => {
      const validToken = jwt.sign(
        { userId: '123', email: 'test@example.com', role: 'user' },
        process.env.JWT_SECRET || 'test-secret',
        { expiresIn: '1h' }
      );

      app.use(authMiddleware.optionalAuth);

      app.get('/optional', (req, res) => {
        res.json({ 
          message: 'Optional auth',
          user: req.user,
          isAuthenticated: !!req.user
        });
      });

      const response = await request(app)
        .get('/optional')
        .set('Authorization', `Bearer ${validToken}`);

      expect(response.status).toBe(200);
      expect(response.body.isAuthenticated).toBe(true);
      expect(response.body.user).toBeDefined();
    });

    test('should not set user when no token is provided', async () => {
      app.use(authMiddleware.optionalAuth);

      app.get('/optional', (req, res) => {
        res.json({ 
          message: 'Optional auth',
          user: req.user,
          isAuthenticated: !!req.user
        });
      });

      const response = await request(app)
        .get('/optional');

      expect(response.status).toBe(200);
      expect(response.body.isAuthenticated).toBe(false);
      expect(response.body.user).toBeUndefined();
    });
  });
});
```

---

## 🔒 Testing de Middleware de Seguridad

### **1. Testing de Rate Limiting**

```javascript
// tests/middleware/securityMiddleware.test.js
const request = require('supertest');
const express = require('express');
const MiddlewareTestUtils = require('./middlewareTestUtils');

describe('Security Middleware Testing', () => {
  let middlewareUtils;
  let app;

  beforeAll(() => {
    middlewareUtils = new MiddlewareTestUtils();
  });

  beforeEach(() => {
    app = middlewareUtils.createTestApp();
  });

  afterEach(() => {
    middlewareUtils.cleanup();
  });

  describe('Rate Limiting Middleware', () => {
    test('should allow requests within rate limit', async () => {
      const rateLimitMiddleware = require('../../../src/middleware/rateLimit');
      
      app.use(rateLimitMiddleware.createRateLimit({
        windowMs: 15 * 60 * 1000, // 15 minutos
        max: 5, // máximo 5 requests por ventana
        message: 'Too many requests'
      }));

      app.get('/test', (req, res) => {
        res.json({ message: 'Success' });
      });

      // Hacer 5 requests (dentro del límite)
      for (let i = 0; i < 5; i++) {
        const response = await request(app).get('/test');
        expect(response.status).toBe(200);
        expect(response.body.message).toBe('Success');
      }
    });

    test('should block requests exceeding rate limit', async () => {
      const rateLimitMiddleware = require('../../../src/middleware/rateLimit');
      
      app.use(rateLimitMiddleware.createRateLimit({
        windowMs: 15 * 60 * 1000,
        max: 3,
        message: 'Too many requests'
      }));

      app.get('/test', (req, res) => {
        res.json({ message: 'Success' });
      });

      // Hacer 3 requests (dentro del límite)
      for (let i = 0; i < 3; i++) {
        const response = await request(app).get('/test');
        expect(response.status).toBe(200);
      }

      // El 4to request debería ser bloqueado
      const blockedResponse = await request(app).get('/test');
      expect(blockedResponse.status).toBe(429);
      expect(blockedResponse.body.error).toContain('Too many requests');
    });

    test('should handle different rate limits for different routes', async () => {
      const rateLimitMiddleware = require('../../../src/middleware/rateLimit');
      
      // Rate limit estricto para login
      app.use('/auth', rateLimitMiddleware.createRateLimit({
        windowMs: 15 * 60 * 1000,
        max: 3,
        message: 'Too many login attempts'
      }));

      // Rate limit normal para otras rutas
      app.use(rateLimitMiddleware.createRateLimit({
        windowMs: 15 * 60 * 1000,
        max: 10,
        message: 'Too many requests'
      }));

      app.post('/auth/login', (req, res) => {
        res.json({ message: 'Login endpoint' });
      });

      app.get('/api/data', (req, res) => {
        res.json({ message: 'Data endpoint' });
      });

      // Probar límite estricto en login
      for (let i = 0; i < 3; i++) {
        const response = await request(app).post('/auth/login');
        expect(response.status).toBe(200);
      }

      const blockedLogin = await request(app).post('/auth/login');
      expect(blockedLogin.status).toBe(429);

      // Probar límite normal en otras rutas
      for (let i = 0; i < 10; i++) {
        const response = await request(app).get('/api/data');
        expect(response.status).toBe(200);
      }
    });
  });

  describe('CORS Middleware', () => {
    test('should allow requests from allowed origins', async () => {
      const corsMiddleware = require('../../../src/middleware/cors');
      
      app.use(corsMiddleware.createCors({
        origin: ['http://localhost:3000', 'https://example.com'],
        credentials: true
      }));

      app.get('/test', (req, res) => {
        res.json({ message: 'CORS test' });
      });

      const response = await request(app)
        .get('/test')
        .set('Origin', 'http://localhost:3000');

      expect(response.status).toBe(200);
      expect(response.headers['access-control-allow-origin']).toBe('http://localhost:3000');
      expect(response.headers['access-control-allow-credentials']).toBe('true');
    });

    test('should handle preflight requests', async () => {
      const corsMiddleware = require('../../../src/middleware/cors');
      
      app.use(corsMiddleware.createCors({
        origin: true,
        methods: ['GET', 'POST', 'PUT', 'DELETE'],
        allowedHeaders: ['Content-Type', 'Authorization']
      }));

      app.post('/test', (req, res) => {
        res.json({ message: 'POST test' });
      });

      const preflightResponse = await request(app)
        .options('/test')
        .set('Origin', 'http://localhost:3000')
        .set('Access-Control-Request-Method', 'POST')
        .set('Access-Control-Request-Headers', 'Content-Type');

      expect(preflightResponse.status).toBe(200);
      expect(preflightResponse.headers['access-control-allow-methods']).toContain('POST');
      expect(preflightResponse.headers['access-control-allow-headers']).toContain('Content-Type');
    });
  });

  describe('Helmet Security Middleware', () => {
    test('should set security headers', async () => {
      const helmet = require('helmet');
      
      app.use(helmet());

      app.get('/test', (req, res) => {
        res.json({ message: 'Security test' });
      });

      const response = await request(app).get('/test');

      expect(response.status).toBe(200);
      expect(response.headers['x-content-type-options']).toBe('nosniff');
      expect(response.headers['x-frame-options']).toBe('SAMEORIGIN');
      expect(response.headers['x-xss-protection']).toBe('1; mode=block');
    });

    test('should configure CSP headers', async () => {
      const helmet = require('helmet');
      
      app.use(helmet({
        contentSecurityPolicy: {
          directives: {
            defaultSrc: ["'self'"],
            scriptSrc: ["'self'", "'unsafe-inline'"],
            styleSrc: ["'self'", "'unsafe-inline'"]
          }
        }
      }));

      app.get('/test', (req, res) => {
        res.json({ message: 'CSP test' });
      });

      const response = await request(app).get('/test');

      expect(response.status).toBe(200);
      expect(response.headers['content-security-policy']).toBeDefined();
      expect(response.headers['content-security-policy']).toContain("default-src 'self'");
    });
  });
});
```

---

## 📝 Testing de Middleware de Logging

### **1. Testing de Request Logging**

```javascript
// tests/middleware/loggingMiddleware.test.js
const request = require('supertest');
const express = require('express');
const MiddlewareTestUtils = require('./middlewareTestUtils');

describe('Logging Middleware Testing', () => {
  let middlewareUtils;
  let app;
  let logSpy;

  beforeAll(() => {
    middlewareUtils = new MiddlewareTestUtils();
  });

  beforeEach(() => {
    app = middlewareUtils.createTestApp();
    
    // Mock console.log para capturar logs
    logSpy = jest.spyOn(console, 'log').mockImplementation();
  });

  afterEach(() => {
    middlewareUtils.cleanup();
    logSpy.mockRestore();
  });

  describe('Request Logging Middleware', () => {
    test('should log incoming requests', async () => {
      const requestLogger = require('../../../src/middleware/requestLogger');
      
      app.use(requestLogger.logRequest);

      app.get('/test', (req, res) => {
        res.json({ message: 'Logged request' });
      });

      const response = await request(app).get('/test');

      expect(response.status).toBe(200);
      expect(logSpy).toHaveBeenCalled();
      
      const logCall = logSpy.mock.calls.find(call => 
        call[0].includes('GET /test')
      );
      
      expect(logCall).toBeDefined();
    });

    test('should log request with custom format', async () => {
      const requestLogger = require('../../../src/middleware/requestLogger');
      
      app.use(requestLogger.logRequestWithFormat({
        format: 'custom',
        includeHeaders: true,
        includeBody: true
      }));

      app.post('/test', (req, res) => {
        res.json({ message: 'Custom format' });
      });

      const response = await request(app)
        .post('/test')
        .send({ data: 'test' })
        .set('Content-Type', 'application/json');

      expect(response.status).toBe(200);
      expect(logSpy).toHaveBeenCalled();
      
      const logCall = logSpy.mock.calls.find(call => 
        call[0].includes('POST /test')
      );
      
      expect(logCall).toBeDefined();
    });

    test('should log response time', async () => {
      const requestLogger = require('../../../src/middleware/requestLogger');
      
      app.use(requestLogger.logRequestWithTiming);

      app.get('/slow', (req, res) => {
        setTimeout(() => {
          res.json({ message: 'Slow response' });
        }, 100);
      });

      const startTime = Date.now();
      const response = await request(app).get('/slow');
      const endTime = Date.now();

      expect(response.status).toBe(200);
      expect(logSpy).toHaveBeenCalled();
      
      const logCall = logSpy.mock.calls.find(call => 
        call[0].includes('Response time')
      );
      
      expect(logCall).toBeDefined();
      expect(endTime - startTime).toBeGreaterThan(100);
    });

    test('should log errors', async () => {
      const requestLogger = require('../../../src/middleware/requestLogger');
      
      app.use(requestLogger.logRequest);

      app.get('/error', (req, res, next) => {
        next(new Error('Test error'));
      });

      app.use((error, req, res, next) => {
        res.status(500).json({ error: error.message });
      });

      const response = await request(app).get('/error');

      expect(response.status).toBe(500);
      expect(logSpy).toHaveBeenCalled();
      
      const errorLogCall = logSpy.mock.calls.find(call => 
        call[0].includes('Error')
      );
      
      expect(errorLogCall).toBeDefined();
    });
  });

  describe('Performance Logging Middleware', () => {
    test('should log slow requests', async () => {
      const performanceLogger = require('../../../src/middleware/performanceLogger');
      
      app.use(performanceLogger.logSlowRequests({
        threshold: 50 // 50ms
      }));

      app.get('/slow', (req, res) => {
        setTimeout(() => {
          res.json({ message: 'Slow endpoint' });
        }, 100);
      });

      const response = await request(app).get('/slow');

      expect(response.status).toBe(200);
      expect(logSpy).toHaveBeenCalled();
      
      const slowLogCall = logSpy.mock.calls.find(call => 
        call[0].includes('Slow request')
      );
      
      expect(slowLogCall).toBeDefined();
    });

    test('should log memory usage', async () => {
      const performanceLogger = require('../../../src/middleware/performanceLogger');
      
      app.use(performanceLogger.logMemoryUsage);

      app.get('/test', (req, res) => {
        res.json({ message: 'Memory test' });
      });

      const response = await request(app).get('/test');

      expect(response.status).toBe(200);
      expect(logSpy).toHaveBeenCalled();
      
      const memoryLogCall = logSpy.mock.calls.find(call => 
        call[0].includes('Memory usage')
      );
      
      expect(memoryLogCall).toBeDefined();
    });
  });
});
```

---

## 📚 Próximos Pasos

### **Después de completar el testing de middleware:**

1. ✅ **Utilidades de testing de middleware** implementadas
2. ✅ **Testing de middleware de autenticación** implementado
3. ✅ **Testing de middleware de seguridad** implementado
4. ✅ **Testing de middleware de logging** implementado

### **Próximo paso:**
- [Implementar ejercicios prácticos](08-exercises.md)

---

## 🔗 Recursos Adicionales

### **Documentación:**
- [Express Middleware](https://expressjs.com/en/guide/using-middleware.html)
- [Jest Mocking](https://jestjs.io/docs/mock-functions)
- [Supertest](https://github.com/visionmedia/supertest)
- [Express Testing](https://expressjs.com/en/advanced/best-practices-performance.html)

---

*Contenido del Módulo 5: Testing y Validación Avanzada*
*Archivo: 07-middleware-testing.md*
