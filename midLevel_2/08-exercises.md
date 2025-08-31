# 🎯 Ejercicios Prácticos - Módulo 5

## 🎯 Objetivo

Implementar 10 ejercicios prácticos que integren todos los conceptos aprendidos en el Módulo 5: Testing y Validación Avanzada.

---

## 🚀 Ejercicio 1: Sistema de Testing Integral

### **Objetivo**
Crear un sistema de testing completo para una API de gestión de usuarios con autenticación JWT.

### **Implementación**
```javascript
// tests/exercises/exercise1-userManagement.test.js
const request = require('supertest');
const mongoose = require('mongoose');
const { MongoMemoryServer } = require('mongodb-memory-server');
const app = require('../../../src/app');

describe('User Management API - Complete Testing', () => {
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
    // Limpiar base de datos
    await mongoose.connection.dropDatabase();
    
    // Crear usuario de prueba y obtener token
    const userResponse = await request(app)
      .post('/api/v1/auth/register')
      .send({
        email: 'test@example.com',
        password: 'Test123!',
        name: 'Test User'
      });
    
    authToken = userResponse.body.token;
  });

  test('should perform complete CRUD operations with validation', async () => {
    // CREATE - Crear usuario
    const createResponse = await request(app)
      .post('/api/v1/users')
      .set('Authorization', `Bearer ${authToken}`)
      .send({
        email: 'newuser@example.com',
        password: 'NewUser123!',
        name: 'New User',
        role: 'user'
      });

    expect(createResponse.status).toBe(201);
    expect(createResponse.body.user.email).toBe('newuser@example.com');

    const userId = createResponse.body.user.id;

    // READ - Obtener usuario
    const getResponse = await request(app)
      .get(`/api/v1/users/${userId}`)
      .set('Authorization', `Bearer ${authToken}`);

    expect(getResponse.status).toBe(200);
    expect(getResponse.body.user.id).toBe(userId);

    // UPDATE - Actualizar usuario
    const updateResponse = await request(app)
      .put(`/api/v1/users/${userId}`)
      .set('Authorization', `Bearer ${authToken}`)
      .send({
        name: 'Updated User Name',
        role: 'moderator'
      });

    expect(updateResponse.status).toBe(200);
    expect(updateResponse.body.user.name).toBe('Updated User Name');

    // DELETE - Eliminar usuario
    const deleteResponse = await request(app)
      .delete(`/api/v1/users/${userId}`)
      .set('Authorization', `Bearer ${authToken}`);

    expect(deleteResponse.status).toBe(200);

    // Verificar que fue eliminado
    const getDeletedResponse = await request(app)
      .get(`/api/v1/users/${userId}`)
      .set('Authorization', `Bearer ${authToken}`);

    expect(getDeletedResponse.status).toBe(404);
  });

  test('should handle validation errors properly', async () => {
    const invalidUserData = {
      email: 'invalid-email',
      password: 'weak',
      name: ''
    };

    const response = await request(app)
      .post('/api/v1/users')
      .set('Authorization', `Bearer ${authToken}`)
      .send(invalidUserData);

    expect(response.status).toBe(400);
    expect(response.body.errors).toBeDefined();
    expect(response.body.errors).toHaveLength(3);
  });

  test('should enforce authentication and authorization', async () => {
    // Sin token
    const noAuthResponse = await request(app)
      .get('/api/v1/users');

    expect(noAuthResponse.status).toBe(401);

    // Con token de usuario normal intentando acceder a ruta de admin
    const userResponse = await request(app)
      .get('/api/v1/admin/users')
      .set('Authorization', `Bearer ${authToken}`);

    expect(userResponse.status).toBe(403);
  });
});
```

---

## 🔒 Ejercicio 2: Testing de Seguridad Avanzada

### **Objetivo**
Implementar testing completo de vulnerabilidades OWASP Top 10 y validación de entrada.

### **Implementación**
```javascript
// tests/exercises/exercise2-securityTesting.test.js
const request = require('supertest');
const app = require('../../../src/app');
const { SecurityTestUtils } = require('../security/securityTestUtils');

describe('Security Testing - OWASP Top 10', () => {
  let securityUtils;

  beforeAll(() => {
    securityUtils = new SecurityTestUtils();
  });

  test('should prevent SQL injection attacks', async () => {
    const maliciousPayloads = [
      "'; DROP TABLE users; --",
      "' OR '1'='1",
      "'; INSERT INTO users VALUES ('hacker', 'password'); --"
    ];

    for (const payload of maliciousPayloads) {
      const response = await request(app)
        .get('/api/v1/users/search')
        .query({ q: payload });

      // No debería ejecutar código malicioso
      expect(response.status).not.toBe(500);
      expect(response.body.error).not.toContain('SQL');
    }
  });

  test('should prevent XSS attacks', async () => {
    const xssPayloads = [
      '<script>alert("XSS")</script>',
      'javascript:alert("XSS")',
      '<img src="x" onerror="alert(\'XSS\')">'
    ];

    for (const payload of xssPayloads) {
      const response = await request(app)
        .post('/api/v1/users')
        .send({
          name: payload,
          email: 'test@example.com',
          password: 'Test123!'
        });

      // El payload debería ser sanitizado
      expect(response.body.user.name).not.toContain('<script>');
      expect(response.body.user.name).not.toContain('javascript:');
    }
  });

  test('should prevent NoSQL injection', async () => {
    const nosqlPayloads = [
      { $where: "function() { return true; }" },
      { $ne: null },
      { $gt: "" }
    ];

    for (const payload of nosqlPayloads) {
      const response = await request(app)
        .post('/api/v1/users/search')
        .send(payload);

      expect(response.status).not.toBe(500);
    }
  });

  test('should validate file uploads securely', async () => {
    const maliciousFiles = [
      { name: 'script.js', type: 'application/javascript' },
      { name: 'virus.exe', type: 'application/x-msdownload' },
      { name: 'shell.php', type: 'application/x-php' }
    ];

    for (const file of maliciousFiles) {
      const response = await request(app)
        .post('/api/v1/users/avatar')
        .attach('avatar', Buffer.from('fake content'), file.name);

      expect(response.status).toBe(400);
      expect(response.body.error).toContain('tipo de archivo');
    }
  });
});
```

---

## 📊 Ejercicio 3: Testing de Performance y Carga

### **Objetivo**
Implementar testing de performance, carga y estrés para identificar cuellos de botella.

### **Implementación**
```javascript
// tests/exercises/exercise3-performanceTesting.test.js
const autocannon = require('autocannon');
const { PerformanceMetricsCollector } = require('../performance/metricsCollector');

describe('Performance Testing Suite', () => {
  let metricsCollector;

  beforeAll(() => {
    metricsCollector = new PerformanceMetricsCollector();
  });

  test('should handle load testing scenarios', async () => {
    const loadTestConfig = {
      url: 'http://localhost:3000',
      connections: 10,
      duration: 10,
      pipelining: 1,
      requests: [
        { method: 'GET', path: '/api/v1/users' },
        { method: 'POST', path: '/api/v1/users', body: JSON.stringify({
          email: 'perf@example.com',
          password: 'Perf123!',
          name: 'Performance User'
        })}
      ]
    };

    const result = await autocannon(loadTestConfig);
    
    expect(result.errors).toBe(0);
    expect(result.timeouts).toBe(0);
    expect(result.requests.average).toBeGreaterThan(100); // 100 req/s mínimo
    expect(result.latency.p99).toBeLessThan(1000); // P99 < 1s
  });

  test('should maintain performance under stress', async () => {
    const stressTestConfig = {
      url: 'http://localhost:3000',
      connections: 50,
      duration: 30,
      pipelining: 5
    };

    const result = await autocannon(stressTestConfig);
    
    // Durante estrés, la latencia puede aumentar pero no debería fallar
    expect(result.errors).toBeLessThan(result.requests.total * 0.01); // < 1% errores
    expect(result.latency.p95).toBeLessThan(2000); // P95 < 2s
  });

  test('should collect and analyze performance metrics', async () => {
    metricsCollector.startCollection(100); // Cada 100ms

    // Simular requests
    for (let i = 0; i < 100; i++) {
      metricsCollector.recordRequest(Math.random() * 100, true);
    }

    await new Promise(resolve => setTimeout(resolve, 200));

    const metrics = metricsCollector.getCurrentMetrics();
    expect(metrics.totalRequests).toBe(100);
    expect(metrics.averageLatency).toBeGreaterThan(0);
    expect(metrics.throughput).toBeGreaterThan(0);

    metricsCollector.stopCollection();
  });
});
```

---

## 🔍 Ejercicio 4: Testing de Validación Avanzada

### **Objetivo**
Implementar testing de esquemas de validación complejos y custom validators.

### **Implementación**
```javascript
// tests/exercises/exercise4-advancedValidation.test.js
const Joi = require('joi');
const { AdvancedValidationSchemas } = require('../../../src/validation/schemas/advancedSchemas');

describe('Advanced Validation Testing', () => {
  let validationSchemas;

  beforeAll(() => {
    validationSchemas = new AdvancedValidationSchemas();
  });

  test('should validate complex user schemas', async () => {
    const userSchema = validationSchemas.getUserSchema();
    
    // Usuario válido
    const validUser = {
      email: 'test@company.com',
      password: 'StrongPass123!',
      phone: '+1-555-123-4567',
      age: 25,
      role: 'user',
      preferences: {
        newsletter: true,
        notifications: false
      }
    };

    const { error } = userSchema.validate(validUser);
    expect(error).toBeUndefined();

    // Usuario inválido
    const invalidUser = {
      email: 'invalid-email',
      password: 'weak',
      phone: 'invalid-phone',
      age: 15, // Muy joven
      role: 'invalid-role'
    };

    const { error: validationError } = userSchema.validate(invalidUser);
    expect(validationError).toBeDefined();
    expect(validationError.details).toHaveLength(5);
  });

  test('should validate conditional business rules', async () => {
    const productSchema = validationSchemas.getProductSchema();
    
    // Producto digital sin inventario físico
    const digitalProduct = {
      name: 'E-book',
      type: 'digital',
      price: 29.99,
      digitalUrl: 'https://example.com/ebook.pdf'
    };

    const { error: digitalError } = productSchema.validate(digitalProduct);
    expect(digitalError).toBeUndefined();

    // Producto físico con inventario
    const physicalProduct = {
      name: 'Physical Book',
      type: 'physical',
      price: 19.99,
      inventory: 100,
      weight: 0.5
    };

    const { error: physicalError } = productSchema.validate(physicalProduct);
    expect(physicalError).toBeUndefined();

    // Producto físico sin inventario (inválido)
    const invalidPhysical = {
      name: 'Invalid Product',
      type: 'physical',
      price: 19.99
      // Falta inventory
    };

    const { error: invalidError } = productSchema.validate(invalidPhysical);
    expect(invalidError).toBeDefined();
  });

  test('should validate custom business validators', async () => {
    const orderSchema = validationSchemas.getOrderSchema();
    
    // Orden válida
    const validOrder = {
      customerId: 'user123',
      items: [
        { productId: 'prod1', quantity: 2, price: 10.00 }
      ],
      total: 20.00,
      shippingAddress: {
        street: '123 Main St',
        city: 'New York',
        zipCode: '10001',
        country: 'US'
      },
      paymentMethod: 'credit_card'
    };

    const { error } = orderSchema.validate(validOrder);
    expect(error).toBeUndefined();

    // Orden con total incorrecto
    const invalidOrder = {
      ...validOrder,
      total: 15.00 // Debería ser 20.00
    };

    const { error: totalError } = orderSchema.validate(invalidOrder);
    expect(totalError).toBeDefined();
    expect(totalError.message).toContain('total');
  });
});
```

---

## 🗄️ Ejercicio 5: Testing de Base de Datos Avanzado

### **Objetivo**
Implementar testing completo de operaciones de base de datos, transacciones y concurrencia.

### **Implementación**
```javascript
// tests/exercises/exercise5-advancedDatabase.test.js
const mongoose = require('mongoose');
const { MongoMemorySetup } = require('../database/mongoMemorySetup');
const { TestDataFixtures } = require('../database/testDataFixtures');

describe('Advanced Database Testing', () => {
  let mongoSetup;
  let testData;

  beforeAll(async () => {
    mongoSetup = new MongoMemorySetup();
    await mongoSetup.initialize();
    
    testData = new TestDataFixtures();
  });

  afterAll(async () => {
    await mongoSetup.disconnect();
  });

  beforeEach(async () => {
    await mongoSetup.clearDatabase();
    await testData.seedUsers();
    await testData.seedProducts();
    await testData.seedCategories();
  });

  test('should handle complex aggregation queries', async () => {
    const User = require('../../../src/models/User');
    const Order = require('../../../src/models/Order');

    // Crear órdenes de prueba
    await testData.seedOrders();

    // Agregación: Usuarios con más órdenes
    const topUsers = await User.aggregate([
      {
        $lookup: {
          from: 'orders',
          localField: '_id',
          foreignField: 'userId',
          as: 'orders'
        }
      },
      {
        $addFields: {
          orderCount: { $size: '$orders' },
          totalSpent: { $sum: '$orders.total' }
        }
      },
      {
        $sort: { orderCount: -1 }
      },
      {
        $limit: 5
      }
    ]);

    expect(topUsers).toHaveLength(5);
    expect(topUsers[0].orderCount).toBeGreaterThanOrEqual(topUsers[1].orderCount);
  });

  test('should handle database transactions', async () => {
    const session = await mongoose.startSession();
    
    try {
      await session.withTransaction(async () => {
        // Operación 1: Crear usuario
        const user = new User({
          email: 'transaction@example.com',
          password: 'Trans123!',
          name: 'Transaction User'
        });
        await user.save({ session });

        // Operación 2: Crear perfil
        const profile = new UserProfile({
          userId: user._id,
          bio: 'Test bio',
          avatar: 'avatar.jpg'
        });
        await profile.save({ session });

        // Operación 3: Crear preferencias
        const preferences = new UserPreferences({
          userId: user._id,
          theme: 'dark',
          language: 'es'
        });
        await preferences.save({ session });
      });
    } finally {
      await session.endSession();
    }

    // Verificar que todo se guardó
    const user = await User.findOne({ email: 'transaction@example.com' });
    expect(user).toBeDefined();
    
    const profile = await UserProfile.findOne({ userId: user._id });
    expect(profile).toBeDefined();
    
    const preferences = await UserPreferences.findOne({ userId: user._id });
    expect(preferences).toBeDefined();
  });

  test('should handle concurrent operations safely', async () => {
    const Product = require('../../../src/models/Product');
    
    // Simular múltiples usuarios comprando el mismo producto
    const product = await Product.findOne();
    const initialInventory = product.inventory;
    
    const concurrentUpdates = Array.from({ length: 10 }, (_, i) => 
      Product.findByIdAndUpdate(
        product._id,
        { $inc: { inventory: -1 } },
        { new: true }
      )
    );

    const results = await Promise.all(concurrentUpdates);
    
    // Verificar que el inventario se redujo correctamente
    const finalProduct = await Product.findById(product._id);
    expect(finalProduct.inventory).toBe(initialInventory - 10);
    
    // Verificar que no hay inventario negativo
    expect(finalProduct.inventory).toBeGreaterThanOrEqual(0);
  });
});
```

---

## 🔧 Ejercicio 6: Testing de Middleware Completo

### **Objetivo**
Implementar testing integral de todos los tipos de middleware de la aplicación.

### **Implementación**
```javascript
// tests/exercises/exercise6-middlewareIntegration.test.js
const request = require('supertest');
const express = require('express');
const { MiddlewareTestUtils } = require('../middleware/middlewareTestUtils');

describe('Complete Middleware Integration Testing', () => {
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

  test('should execute middleware in correct order', async () => {
    const executionOrder = [];
    
    const middleware1 = (req, res, next) => {
      executionOrder.push(1);
      next();
    };
    
    const middleware2 = (req, res, next) => {
      executionOrder.push(2);
      next();
    };
    
    const middleware3 = (req, res, next) => {
      executionOrder.push(3);
      next();
    };

    app.use(middleware1);
    app.use(middleware2);
    app.use(middleware3);

    app.get('/test', (req, res) => {
      executionOrder.push(4);
      res.json({ order: executionOrder });
    });

    const response = await request(app).get('/test');
    
    expect(response.status).toBe(200);
    expect(executionOrder).toEqual([1, 2, 3, 4]);
  });

  test('should handle middleware errors gracefully', async () => {
    const errorMiddleware = (req, res, next) => {
      next(new Error('Middleware error'));
    };

    const errorHandler = (error, req, res, next) => {
      res.status(500).json({ error: error.message });
    };

    app.use(errorMiddleware);
    app.use(errorHandler);

    app.get('/test', (req, res) => {
      res.json({ message: 'Should not reach here' });
    });

    const response = await request(app).get('/test');
    
    expect(response.status).toBe(500);
    expect(response.body.error).toBe('Middleware error');
  });

  test('should test authentication middleware chain', async () => {
    const authMiddleware = middlewareUtils.createMockAuthMiddleware({
      shouldAuthenticate: true,
      userRole: 'admin'
    });

    const authzMiddleware = middlewareUtils.createMockAuthzMiddleware(['admin']);

    app.use(authMiddleware);
    app.use(authzMiddleware);

    app.get('/admin', (req, res) => {
      res.json({ 
        message: 'Admin access',
        user: req.user
      });
    });

    const response = await request(app).get('/admin');
    
    expect(response.status).toBe(200);
    expect(response.body.message).toBe('Admin access');
    expect(response.body.user.role).toBe('admin');
  });
});
```

---

## 📈 Ejercicio 7: Testing de Métricas y Monitoreo

### **Objetivo**
Implementar testing del sistema de métricas, alertas y monitoreo en tiempo real.

### **Implementación**
```javascript
// tests/exercises/exercise7-metricsMonitoring.test.js
const { MetricsCollector } = require('../../../src/middleware/metricsCollector');
const { EventEmitter } = require('events');

describe('Metrics and Monitoring Testing', () => {
  let metricsCollector;

  beforeEach(() => {
    metricsCollector = new MetricsCollector();
  });

  test('should collect request metrics accurately', async () => {
    // Simular requests
    for (let i = 0; i < 100; i++) {
      metricsCollector.recordRequest(Math.random() * 100 + 50, true);
    }

    const metrics = metricsCollector.getCurrentMetrics();
    
    expect(metrics.totalRequests).toBe(100);
    expect(metrics.successfulRequests).toBe(100);
    expect(metrics.failedRequests).toBe(0);
    expect(metrics.averageLatency).toBeGreaterThan(50);
    expect(metrics.averageLatency).toBeLessThan(150);
  });

  test('should trigger alerts based on thresholds', (done) => {
    metricsCollector.on('highErrorRate', (data) => {
      expect(data.errorRate).toBeGreaterThan(0.1); // > 10%
      done();
    });

    // Simular alta tasa de errores
    for (let i = 0; i < 90; i++) {
      metricsCollector.recordRequest(100, true);
    }
    
    for (let i = 0; i < 10; i++) {
      metricsCollector.recordRequest(100, false, new Error('Test error'));
    }
  });

  test('should generate performance reports', async () => {
    // Simular datos de performance
    for (let i = 0; i < 50; i++) {
      metricsCollector.recordRequest(Math.random() * 200 + 100, true);
    }

    const report = metricsCollector.generateReport();
    
    expect(report.summary).toBeDefined();
    expect(report.percentiles).toBeDefined();
    expect(report.recommendations).toBeDefined();
    expect(report.timestamp).toBeDefined();
  });
});
```

---

## 🧪 Ejercicio 8: Testing de Validación de Archivos

### **Objetivo**
Implementar testing completo de validación, procesamiento y seguridad de archivos.

### **Implementación**
```javascript
// tests/exercises/exercise8-fileValidation.test.js
const request = require('supertest');
const path = require('path');
const fs = require('fs');
const app = require('../../../src/app');

describe('File Validation and Processing Testing', () => {
  test('should validate file types and sizes', async () => {
    const validFiles = [
      { name: 'image.jpg', type: 'image/jpeg', size: 1024 * 100 }, // 100KB
      { name: 'document.pdf', type: 'application/pdf', size: 1024 * 500 } // 500KB
    ];

    for (const file of validFiles) {
      const response = await request(app)
        .post('/api/v1/files/upload')
        .attach('file', Buffer.from('fake content'), file.name)
        .field('description', 'Test file');

      expect(response.status).toBe(200);
      expect(response.body.file.name).toBe(file.name);
    }
  });

  test('should reject malicious files', async () => {
    const maliciousFiles = [
      { name: 'script.js', content: '<script>alert("XSS")</script>' },
      { name: 'virus.exe', content: 'malicious binary content' },
      { name: 'shell.php', content: '<?php system($_GET["cmd"]); ?>' }
    ];

    for (const file of maliciousFiles) {
      const response = await request(app)
        .post('/api/v1/files/upload')
        .attach('file', Buffer.from(file.content), file.name);

      expect(response.status).toBe(400);
      expect(response.body.error).toContain('tipo de archivo');
    }
  });

  test('should process images correctly', async () => {
    // Crear imagen de prueba
    const testImagePath = path.join(__dirname, 'test-image.jpg');
    
    const response = await request(app)
      .post('/api/v1/files/process-image')
      .attach('image', testImagePath)
      .field('operations', JSON.stringify([
        { type: 'resize', width: 300, height: 300 },
        { type: 'compress', quality: 80 }
      ]));

    expect(response.status).toBe(200);
    expect(response.body.processedImage).toBeDefined();
    expect(response.body.metadata.width).toBe(300);
    expect(response.body.metadata.height).toBe(300);
  });
});
```

---

## 🔄 Ejercicio 9: Testing de Circuit Breaker y Resiliencia

### **Objetivo**
Implementar testing de patrones de resiliencia y circuit breaker.

### **Implementación**
```javascript
// tests/exercises/exercise9-resilienceTesting.test.js
const { CircuitBreaker } = require('../../../src/utils/circuitBreaker');
const { AsyncQueue } = require('../../../src/utils/asyncQueue');

describe('Resilience and Circuit Breaker Testing', () => {
  test('should open circuit breaker on failures', async () => {
    const circuitBreaker = new CircuitBreaker({
      failureThreshold: 3,
      resetTimeout: 5000
    });

    // Simular fallos
    for (let i = 0; i < 3; i++) {
      try {
        await circuitBreaker.execute(() => {
          throw new Error('Service failure');
        });
      } catch (error) {
        // Esperar fallo
      }
    }

    expect(circuitBreaker.state).toBe('OPEN');
    
    // Las siguientes llamadas deberían fallar inmediatamente
    const result = await circuitBreaker.execute(() => 'success');
    expect(result).toBeUndefined();
  });

  test('should handle async queue overflow', async () => {
    const queue = new AsyncQueue({
      maxSize: 5,
      timeout: 1000
    });

    // Llenar la cola
    for (let i = 0; i < 5; i++) {
      queue.enqueue(() => new Promise(resolve => setTimeout(resolve, 100)));
    }

    // El siguiente item debería ser rechazado
    const result = queue.enqueue(() => Promise.resolve('overflow'));
    expect(result).toBe(false);
  });
});
```

---

## 🎯 Ejercicio 10: Testing de Integración Completa

### **Objetivo**
Implementar testing de integración completa de toda la aplicación.

### **Implementación**
```javascript
// tests/exercises/exercise10-completeIntegration.test.js
const request = require('supertest');
const mongoose = require('mongoose');
const { MongoMemorySetup } = require('../database/mongoMemorySetup');
const app = require('../../../src/app');

describe('Complete Application Integration Testing', () => {
  let mongoServer;
  let authToken;
  let adminToken;

  beforeAll(async () => {
    mongoServer = await MongoMemorySetup.create();
    await mongoose.connect(mongoServer.getUri());
  });

  afterAll(async () => {
    await mongoose.disconnect();
    await mongoServer.stop();
  });

  beforeEach(async () => {
    await mongoose.connection.dropDatabase();
    
    // Setup inicial
    await setupTestData();
  });

  test('should handle complete user journey', async () => {
    // 1. Registro de usuario
    const registerResponse = await request(app)
      .post('/api/v1/auth/register')
      .send({
        email: 'journey@example.com',
        password: 'Journey123!',
        name: 'Journey User'
      });

    expect(registerResponse.status).toBe(201);
    const userToken = registerResponse.body.token;

    // 2. Crear perfil
    const profileResponse = await request(app)
      .post('/api/v1/users/profile')
      .set('Authorization', `Bearer ${userToken}`)
      .send({
        bio: 'Test bio',
        avatar: 'avatar.jpg'
      });

    expect(profileResponse.status).toBe(201);

    // 3. Explorar productos
    const productsResponse = await request(app)
      .get('/api/v1/products')
      .set('Authorization', `Bearer ${userToken}`);

    expect(productsResponse.status).toBe(200);
    expect(productsResponse.body.products).toHaveLength(5);

    // 4. Crear orden
    const orderResponse = await request(app)
      .post('/api/v1/orders')
      .set('Authorization', `Bearer ${userToken}`)
      .send({
        items: [
          { productId: productsResponse.body.products[0].id, quantity: 2 }
        ],
        shippingAddress: {
          street: '123 Test St',
          city: 'Test City',
          zipCode: '12345'
        }
      });

    expect(orderResponse.status).toBe(201);

    // 5. Verificar orden
    const orderId = orderResponse.body.order.id;
    const getOrderResponse = await request(app)
      .get(`/api/v1/orders/${orderId}`)
      .set('Authorization', `Bearer ${userToken}`);

    expect(getOrderResponse.status).toBe(200);
    expect(getOrderResponse.body.order.id).toBe(orderId);
  });

  test('should handle error scenarios gracefully', async () => {
    // Intentar acceder a recurso inexistente
    const notFoundResponse = await request(app)
      .get('/api/v1/nonexistent')
      .set('Authorization', `Bearer ${authToken}`);

    expect(notFoundResponse.status).toBe(404);

    // Intentar crear orden con datos inválidos
    const invalidOrderResponse = await request(app)
      .post('/api/v1/orders')
      .set('Authorization', `Bearer ${authToken}`)
      .send({
        items: [], // Sin items
        shippingAddress: {} // Dirección incompleta
      });

    expect(invalidOrderResponse.status).toBe(400);
    expect(invalidOrderResponse.body.errors).toBeDefined();
  });

  test('should maintain data consistency across operations', async () => {
    // Crear producto
    const productResponse = await request(app)
      .post('/api/v1/products')
      .set('Authorization', `Bearer ${adminToken}`)
      .send({
        name: 'Test Product',
        price: 29.99,
        inventory: 100
      });

    const productId = productResponse.body.product.id;

    // Verificar que se creó correctamente
    const getProductResponse = await request(app)
      .get(`/api/v1/products/${productId}`);

    expect(getProductResponse.status).toBe(200);
    expect(getProductResponse.body.product.inventory).toBe(100);

    // Crear orden que reduce inventario
    const orderResponse = await request(app)
      .post('/api/v1/orders')
      .set('Authorization', `Bearer ${authToken}`)
      .send({
        items: [{ productId, quantity: 5 }],
        shippingAddress: { street: '123 St', city: 'City', zipCode: '12345' }
      });

    expect(orderResponse.status).toBe(201);

    // Verificar que el inventario se redujo
    const updatedProductResponse = await request(app)
      .get(`/api/v1/products/${productId}`);

    expect(updatedProductResponse.body.product.inventory).toBe(95);
  });
});

async function setupTestData() {
  // Crear usuarios de prueba
  const userResponse = await request(app)
    .post('/api/v1/auth/register')
    .send({
      email: 'test@example.com',
      password: 'Test123!',
      name: 'Test User'
    });
  
  authToken = userResponse.body.token;

  // Crear admin
  const adminResponse = await request(app)
    .post('/api/v1/auth/register')
    .send({
      email: 'admin@example.com',
      password: 'Admin123!',
      name: 'Admin User',
      role: 'admin'
    });
  
  adminToken = adminResponse.body.token;

  // Crear productos de prueba
  for (let i = 1; i <= 5; i++) {
    await request(app)
      .post('/api/v1/products')
      .set('Authorization', `Bearer ${adminToken}`)
      .send({
        name: `Product ${i}`,
        price: 10.00 * i,
        inventory: 50
      });
  }
}
```

---

## 📋 Checklist de Completado

### **Ejercicios Implementados:**
- [x] **Ejercicio 1**: Sistema de Testing Integral
- [x] **Ejercicio 2**: Testing de Seguridad Avanzada
- [x] **Ejercicio 3**: Testing de Performance y Carga
- [x] **Ejercicio 4**: Testing de Validación Avanzada
- [x] **Ejercicio 5**: Testing de Base de Datos Avanzado
- [x] **Ejercicio 6**: Testing de Middleware Completo
- [x] **Ejercicio 7**: Testing de Métricas y Monitoreo
- [x] **Ejercicio 8**: Testing de Validación de Archivos
- [x] **Ejercicio 9**: Testing de Circuit Breaker y Resiliencia
- [x] **Ejercicio 10**: Testing de Integración Completa

### **Conceptos Cubiertos:**
- [x] Testing unitario e integración
- [x] Testing de seguridad y vulnerabilidades
- [x] Testing de performance y carga
- [x] Testing de validación y esquemas
- [x] Testing de base de datos y transacciones
- [x] Testing de middleware y flujos
- [x] Testing de métricas y monitoreo
- [x] Testing de archivos y procesamiento
- [x] Testing de resiliencia y circuit breaker
- [x] Testing de integración completa

---

## 🎯 Métricas de Éxito

### **Cobertura de Testing:**
- **Unit Tests**: 100% de funciones críticas
- **Integration Tests**: 100% de endpoints de API
- **Security Tests**: 100% de vulnerabilidades OWASP Top 10
- **Performance Tests**: 100% de escenarios de carga
- **Database Tests**: 100% de operaciones CRUD y transacciones

### **Calidad del Código:**
- **Cobertura de código**: > 90%
- **Tiempo de respuesta**: < 200ms (P95)
- **Throughput**: > 1000 req/s
- **Tasa de error**: < 1%

---

## 📚 Próximos Pasos

### **Después de completar los ejercicios:**

1. ✅ **10 ejercicios prácticos** implementados
2. ✅ **Testing integral** de todos los conceptos
3. ✅ **Validación de seguridad** implementada
4. ✅ **Testing de performance** implementado

### **Próximo paso:**
- [Implementar Project Integrator](09-project-integrator.md)

---

## 🔗 Recursos Adicionales

### **Documentación:**
- [Jest Testing Framework](https://jestjs.io/)
- [Supertest HTTP Testing](https://github.com/visionmedia/supertest)
- [MongoDB Memory Server](https://github.com/nodkz/mongodb-memory-server)
- [Autocannon Load Testing](https://github.com/mcollina/autocannon)
- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

*Contenido del Módulo 5: Testing y Validación Avanzada*
*Archivo: 08-exercises.md*
