# 🔗 Testing de Integración

## 🎯 Objetivo

Implementar testing de integración completo para APIs, incluyendo testing de rutas, middleware, autenticación y base de datos con bases de datos en memoria.

---

## 🚀 Configuración de Testing de Integración

### **¿Por qué testing de integración?**

✅ **Validación completa** - Testing de flujos completos de la aplicación  
✅ **Detección de bugs** - Problemas de integración entre componentes  
✅ **Confianza en el código** - Verificación de que todo funciona junto  
✅ **Documentación viva** - Los tests documentan el comportamiento real  
✅ **Refactoring seguro** - Cambios sin romper funcionalidad existente  

---

## 🔧 Setup de Testing de Integración

### **1. Configuración de Base de Datos en Memoria**

```javascript
// tests/setup/integrationSetup.js
const mongoose = require('mongoose');
const { MongoMemoryServer } = require('mongodb-memory-server');
const Redis = require('redis-mock');

let mongoServer;
let redisClient;

class IntegrationTestSetup {
  constructor() {
    this.mongoServer = null;
    this.redisClient = null;
    this.app = null;
    this.server = null;
  }

  async setupDatabase() {
    // Crear servidor MongoDB en memoria
    this.mongoServer = await MongoMemoryServer.create();
    const mongoUri = this.mongoServer.getUri();
    
    // Configurar Mongoose
    await mongoose.connect(mongoUri, {
      useNewUrlParser: true,
      useUnifiedTopology: true,
      maxPoolSize: 10,
      serverSelectionTimeoutMS: 5000,
      socketTimeoutMS: 45000,
      bufferCommands: false,
      bufferMaxEntries: 0
    });
    
    // Configurar Redis mock
    this.redisClient = Redis.createClient();
    
    console.log('✅ Base de datos de integración configurada');
  }

  async setupApp() {
    // Importar la aplicación Express
    const { default: app } = await import('../../src/app.js');
    this.app = app;
    
    // Crear servidor HTTP para testing
    this.server = app.listen(0); // Puerto 0 = puerto aleatorio
    
    console.log('✅ Aplicación de integración configurada');
  }

  async setup() {
    await this.setupDatabase();
    await this.setupApp();
    
    // Configurar variables de entorno para testing
    process.env.NODE_ENV = 'test';
    process.env.JWT_SECRET = 'test-secret-key-super-long-for-testing';
    process.env.JWT_EXPIRES_IN = '1h';
    process.env.BCRYPT_ROUNDS = '1';
    process.env.LOG_LEVEL = 'error';
    
    return {
      app: this.app,
      server: this.server,
      mongoose: mongoose,
      redis: this.redisClient
    };
  }

  async teardown() {
    // Cerrar servidor HTTP
    if (this.server) {
      await new Promise((resolve) => this.server.close(resolve));
    }
    
    // Cerrar conexión MongoDB
    if (mongoose.connection.readyState !== 0) {
      await mongoose.disconnect();
    }
    
    // Cerrar servidor MongoDB
    if (this.mongoServer) {
      await this.mongoServer.stop();
    }
    
    // Cerrar Redis
    if (this.redisClient) {
      this.redisClient.end();
    }
    
    console.log('✅ Limpieza de integración completada');
  }

  async clearDatabase() {
    const collections = mongoose.connection.collections;
    
    for (const key in collections) {
      const collection = collections[key];
      await collection.deleteMany();
    }
    
    // Limpiar Redis
    if (this.redisClient) {
      await this.redisClient.flushall();
    }
  }
}

module.exports = IntegrationTestSetup;
```

### **2. Configuración de Supertest**

```javascript
// tests/utils/testClient.js
const request = require('supertest');
const jwt = require('jsonwebtoken');

class TestClient {
  constructor(app) {
    this.app = app;
    this.authToken = null;
    this.adminToken = null;
  }

  // Cliente sin autenticación
  get() {
    return request(this.app);
  }

  // Cliente con autenticación de usuario
  authenticated() {
    if (!this.authToken) {
      throw new Error('Token de autenticación no configurado. Llama a login() primero.');
    }
    
    return request(this.app)
      .set('Authorization', `Bearer ${this.authToken}`);
  }

  // Cliente con autenticación de administrador
  admin() {
    if (!this.adminToken) {
      throw new Error('Token de administrador no configurado. Llama a loginAdmin() primero.');
    }
    
    return request(this.app)
      .set('Authorization', `Bearer ${this.adminToken}`);
  }

  // Login como usuario normal
  async login(userData = {}) {
    const defaultUser = {
      email: 'testuser@example.com',
      password: 'password123'
    };
    
    const user = { ...defaultUser, ...userData };
    
    const response = await request(this.app)
      .post('/api/v1/auth/login')
      .send(user);
    
    if (response.status === 200) {
      this.authToken = response.body.data.token;
    }
    
    return response;
  }

  // Login como administrador
  async loginAdmin(adminData = {}) {
    const defaultAdmin = {
      email: 'admin@example.com',
      password: 'admin123'
    };
    
    const admin = { ...defaultAdmin, ...adminData };
    
    const response = await request(this.app)
      .post('/api/v1/auth/login')
      .send(admin);
    
    if (response.status === 200) {
      this.adminToken = response.body.data.token;
    }
    
    return response;
  }

  // Crear usuario de prueba
  async createTestUser(userData = {}) {
    const defaultUser = {
      name: 'Test User',
      email: 'testuser@example.com',
      password: 'password123',
      role: 'user'
    };
    
    const user = { ...defaultUser, ...userData };
    
    return await request(this.app)
      .post('/api/v1/users')
      .set('Authorization', `Bearer ${this.adminToken || this.authToken}`)
      .send(user);
  }

  // Crear producto de prueba
  async createTestProduct(productData = {}) {
    const defaultProduct = {
      name: 'Test Product',
      description: 'Test Description',
      price: 99.99,
      category: 'test',
      stock: 100
    };
    
    const product = { ...defaultProduct, ...productData };
    
    return await request(this.app)
      .post('/api/v1/products')
      .set('Authorization', `Bearer ${this.adminToken || this.authToken}`)
      .send(product);
  }

  // Limpiar tokens
  clearTokens() {
    this.authToken = null;
    this.adminToken = null;
  }

  // Generar token JWT para testing
  generateTestToken(payload = {}) {
    const defaultPayload = {
      id: 'test-user-id',
      email: 'test@example.com',
      role: 'user'
    };
    
    const tokenPayload = { ...defaultPayload, ...payload };
    
    return jwt.sign(
      tokenPayload,
      process.env.JWT_SECRET,
      { expiresIn: process.env.JWT_EXPIRES_IN }
    );
  }
}

module.exports = TestClient;
```

---

## 🧪 Testing de Rutas de Autenticación

### **1. Testing de Login y Registro**

```javascript
// tests/integration/auth.test.js
const IntegrationTestSetup = require('../setup/integrationSetup');
const TestClient = require('../utils/testClient');

describe('Auth Integration Tests', () => {
  let setup;
  let testClient;
  let app;

  beforeAll(async () => {
    setup = new IntegrationTestSetup();
    const { app: testApp } = await setup.setup();
    app = testApp;
    testClient = new TestClient(app);
  });

  afterAll(async () => {
    await setup.teardown();
  });

  beforeEach(async () => {
    await setup.clearDatabase();
    testClient.clearTokens();
  });

  describe('POST /api/v1/auth/register', () => {
    test('should register new user successfully', async () => {
      const userData = {
        name: 'New User',
        email: 'newuser@example.com',
        password: 'password123'
      };

      const response = await testClient.get()
        .post('/api/v1/auth/register')
        .send(userData);

      expect(response.status).toBe(201);
      expect(response.body.success).toBe(true);
      expect(response.body.data.user).toMatchObject({
        name: userData.name,
        email: userData.email
      });
      expect(response.body.data.user.password).toBeUndefined();
      expect(response.body.data.token).toBeDefined();
    });

    test('should fail with invalid email format', async () => {
      const userData = {
        name: 'Invalid User',
        email: 'invalid-email',
        password: 'password123'
      };

      const response = await testClient.get()
        .post('/api/v1/auth/register')
        .send(userData);

      expect(response.status).toBe(400);
      expect(response.body.success).toBe(false);
      expect(response.body.error).toContain('email');
    });

    test('should fail with weak password', async () => {
      const userData = {
        name: 'Weak User',
        email: 'weak@example.com',
        password: '123'
      };

      const response = await testClient.get()
        .post('/api/v1/auth/register')
        .send(userData);

      expect(response.status).toBe(400);
      expect(response.body.success).toBe(false);
      expect(response.body.error).toContain('password');
    });

    test('should fail with duplicate email', async () => {
      // Crear primer usuario
      const userData = {
        name: 'First User',
        email: 'duplicate@example.com',
        password: 'password123'
      };

      await testClient.get()
        .post('/api/v1/auth/register')
        .send(userData);

      // Intentar crear segundo usuario con mismo email
      const duplicateUser = {
        name: 'Second User',
        email: 'duplicate@example.com',
        password: 'password456'
      };

      const response = await testClient.get()
        .post('/api/v1/auth/register')
        .send(duplicateUser);

      expect(response.status).toBe(409);
      expect(response.body.success).toBe(false);
      expect(response.body.error).toContain('email');
    });
  });

  describe('POST /api/v1/auth/login', () => {
    beforeEach(async () => {
      // Crear usuario para testing
      await testClient.get()
        .post('/api/v1/auth/register')
        .send({
          name: 'Test User',
          email: 'testuser@example.com',
          password: 'password123'
        });
    });

    test('should login successfully with valid credentials', async () => {
      const loginData = {
        email: 'testuser@example.com',
        password: 'password123'
      };

      const response = await testClient.get()
        .post('/api/v1/auth/login')
        .send(loginData);

      expect(response.status).toBe(200);
      expect(response.body.success).toBe(true);
      expect(response.body.data.user.email).toBe(loginData.email);
      expect(response.body.data.token).toBeDefined();
      expect(response.body.data.refreshToken).toBeDefined();
    });

    test('should fail with invalid email', async () => {
      const loginData = {
        email: 'nonexistent@example.com',
        password: 'password123'
      };

      const response = await testClient.get()
        .post('/api/v1/auth/login')
        .send(loginData);

      expect(response.status).toBe(401);
      expect(response.body.success).toBe(false);
      expect(response.body.error).toContain('credenciales');
    });

    test('should fail with invalid password', async () => {
      const loginData = {
        email: 'testuser@example.com',
        password: 'wrongpassword'
      };

      const response = await testClient.get()
        .post('/api/v1/auth/login')
        .send(loginData);

      expect(response.status).toBe(401);
      expect(response.body.success).toBe(false);
      expect(response.body.error).toContain('credenciales');
    });

    test('should fail with missing fields', async () => {
      const response = await testClient.get()
        .post('/api/v1/auth/login')
        .send({});

      expect(response.status).toBe(400);
      expect(response.body.success).toBe(false);
      expect(response.body.error).toContain('requeridos');
    });
  });

  describe('POST /api/v1/auth/refresh', () => {
    let refreshToken;

    beforeEach(async () => {
      // Login para obtener refresh token
      const response = await testClient.get()
        .post('/api/v1/auth/login')
        .send({
          email: 'testuser@example.com',
          password: 'password123'
        });
      
      refreshToken = response.body.data.refreshToken;
    });

    test('should refresh token successfully', async () => {
      const response = await testClient.get()
        .post('/api/v1/auth/refresh')
        .send({ refreshToken });

      expect(response.status).toBe(200);
      expect(response.body.success).toBe(true);
      expect(response.body.data.token).toBeDefined();
      expect(response.body.data.refreshToken).toBeDefined();
      expect(response.body.data.token).not.toBe(refreshToken);
    });

    test('should fail with invalid refresh token', async () => {
      const response = await testClient.get()
        .post('/api/v1/auth/refresh')
        .send({ refreshToken: 'invalid-token' });

      expect(response.status).toBe(401);
      expect(response.body.success).toBe(false);
      expect(response.body.error).toContain('token');
    });

    test('should fail with expired refresh token', async () => {
      // Simular token expirado (esto requeriría manipular el tiempo en tests)
      const response = await testClient.get()
        .post('/api/v1/auth/refresh')
        .send({ refreshToken: 'expired-token' });

      expect(response.status).toBe(401);
    });
  });

  describe('POST /api/v1/auth/logout', () => {
    beforeEach(async () => {
      await testClient.login();
    });

    test('should logout successfully', async () => {
      const response = await testClient.authenticated()
        .post('/api/v1/auth/logout');

      expect(response.status).toBe(200);
      expect(response.body.success).toBe(true);
      expect(response.body.message).toContain('logout');
    });

    test('should fail without authentication', async () => {
      const response = await testClient.get()
        .post('/api/v1/auth/logout');

      expect(response.status).toBe(401);
      expect(response.body.success).toBe(false);
    });
  });
});
```

---

## 🔒 Testing de Middleware de Autenticación

### **1. Testing de Protección de Rutas**

```javascript
// tests/integration/middleware.test.js
const IntegrationTestSetup = require('../setup/integrationSetup');
const TestClient = require('../utils/testClient');

describe('Middleware Integration Tests', () => {
  let setup;
  let testClient;
  let app;

  beforeAll(async () => {
    setup = new IntegrationTestSetup();
    const { app: testApp } = await setup.setup();
    app = testApp;
    testClient = new TestClient(app);
  });

  afterAll(async () => {
    await setup.teardown();
  });

  beforeEach(async () => {
    await setup.clearDatabase();
    testClient.clearTokens();
  });

  describe('Authentication Middleware', () => {
    test('should allow access to protected route with valid token', async () => {
      // Login para obtener token
      await testClient.login();
      
      const response = await testClient.authenticated()
        .get('/api/v1/users/profile');

      expect(response.status).toBe(200);
    });

    test('should deny access to protected route without token', async () => {
      const response = await testClient.get()
        .get('/api/v1/users/profile');

      expect(response.status).toBe(401);
      expect(response.body.success).toBe(false);
      expect(response.body.error).toContain('token');
    });

    test('should deny access with invalid token', async () => {
      const response = await testClient.get()
        .set('Authorization', 'Bearer invalid-token')
        .get('/api/v1/users/profile');

      expect(response.status).toBe(401);
      expect(response.body.success).toBe(false);
    });

    test('should deny access with expired token', async () => {
      // Crear token expirado
      const expiredToken = testClient.generateTestToken({
        exp: Math.floor(Date.now() / 1000) - 3600 // 1 hora en el pasado
      });

      const response = await testClient.get()
        .set('Authorization', `Bearer ${expiredToken}`)
        .get('/api/v1/users/profile');

      expect(response.status).toBe(401);
      expect(response.body.success).toBe(false);
    });
  });

  describe('Authorization Middleware', () => {
    beforeEach(async () => {
      // Crear usuario admin
      await testClient.get()
        .post('/api/v1/auth/register')
        .send({
          name: 'Admin User',
          email: 'admin@example.com',
          password: 'admin123',
          role: 'admin'
        });
      
      await testClient.loginAdmin();
    });

    test('should allow admin access to admin-only route', async () => {
      const response = await testClient.admin()
        .get('/api/v1/admin/users');

      expect(response.status).toBe(200);
    });

    test('should deny user access to admin-only route', async () => {
      // Login como usuario normal
      await testClient.login();
      
      const response = await testClient.authenticated()
        .get('/api/v1/admin/users');

      expect(response.status).toBe(403);
      expect(response.body.success).toBe(false);
      expect(response.body.error).toContain('autorizado');
    });

    test('should allow user access to user route', async () => {
      await testClient.login();
      
      const response = await testClient.authenticated()
        .get('/api/v1/users/profile');

      expect(response.status).toBe(200);
    });
  });

  describe('Validation Middleware', () => {
    test('should validate required fields', async () => {
      const response = await testClient.get()
        .post('/api/v1/users')
        .send({});

      expect(response.status).toBe(400);
      expect(response.body.success).toBe(false);
      expect(response.body.error).toContain('validación');
    });

    test('should validate email format', async () => {
      const userData = {
        name: 'Test User',
        email: 'invalid-email',
        password: 'password123'
      };

      const response = await testClient.get()
        .post('/api/v1/users')
        .send(userData);

      expect(response.status).toBe(400);
      expect(response.body.success).toBe(false);
    });

    test('should validate password strength', async () => {
      const userData = {
        name: 'Test User',
        email: 'test@example.com',
        password: '123'
      };

      const response = await testClient.get()
        .post('/api/v1/users')
        .send(userData);

      expect(response.status).toBe(400);
      expect(response.body.success).toBe(false);
    });
  });

  describe('Rate Limiting Middleware', () => {
    test('should limit requests per minute', async () => {
      const requests = [];
      
      // Hacer múltiples requests rápidamente
      for (let i = 0; i < 100; i++) {
        requests.push(
          testClient.get()
            .post('/api/v1/auth/login')
            .send({
              email: 'test@example.com',
              password: 'password123'
            })
        );
      }

      const responses = await Promise.all(requests);
      
      // Verificar que algunos requests fueron limitados
      const limitedResponses = responses.filter(r => r.status === 429);
      expect(limitedResponses.length).toBeGreaterThan(0);
    });
  });
});
```

---

## 🗄️ Testing de Operaciones de Base de Datos

### **1. Testing de CRUD Completo**

```javascript
// tests/integration/crud.test.js
const IntegrationTestSetup = require('../setup/integrationSetup');
const TestClient = require('../utils/testClient');

describe('CRUD Integration Tests', () => {
  let setup;
  let testClient;
  let app;

  beforeAll(async () => {
    setup = new IntegrationTestSetup();
    const { app: testApp } = await setup.setup();
    app = testApp;
    testClient = new TestClient(app);
  });

  afterAll(async () => {
    await setup.teardown();
  });

  beforeEach(async () => {
    await setup.clearDatabase();
    testClient.clearTokens();
    
    // Crear usuario admin para testing
    await testClient.get()
      .post('/api/v1/auth/register')
      .send({
        name: 'Admin User',
        email: 'admin@example.com',
        password: 'admin123',
        role: 'admin'
      });
    
    await testClient.loginAdmin();
  });

  describe('User CRUD Operations', () => {
    test('should create user successfully', async () => {
      const userData = {
        name: 'New User',
        email: 'newuser@example.com',
        password: 'password123',
        role: 'user'
      };

      const response = await testClient.admin()
        .post('/api/v1/users')
        .send(userData);

      expect(response.status).toBe(201);
      expect(response.body.success).toBe(true);
      expect(response.body.data.user).toMatchObject({
        name: userData.name,
        email: userData.email,
        role: userData.role
      });
      expect(response.body.data.user.password).toBeUndefined();
    });

    test('should read user by ID', async () => {
      // Crear usuario primero
      const createResponse = await testClient.admin()
        .post('/api/v1/users')
        .send({
          name: 'Test User',
          email: 'testuser@example.com',
          password: 'password123',
          role: 'user'
        });

      const userId = createResponse.body.data.user.id;

      // Leer usuario
      const response = await testClient.admin()
        .get(`/api/v1/users/${userId}`);

      expect(response.status).toBe(200);
      expect(response.body.success).toBe(true);
      expect(response.body.data.user.id).toBe(userId);
    });

    test('should update user successfully', async () => {
      // Crear usuario primero
      const createResponse = await testClient.admin()
        .post('/api/v1/users')
        .send({
          name: 'Original Name',
          email: 'original@example.com',
          password: 'password123',
          role: 'user'
        });

      const userId = createResponse.body.data.user.id;

      // Actualizar usuario
      const updateData = {
        name: 'Updated Name',
        email: 'updated@example.com'
      };

      const response = await testClient.admin()
        .put(`/api/v1/users/${userId}`)
        .send(updateData);

      expect(response.status).toBe(200);
      expect(response.body.success).toBe(true);
      expect(response.body.data.user.name).toBe(updateData.name);
      expect(response.body.data.user.email).toBe(updateData.email);
    });

    test('should delete user successfully', async () => {
      // Crear usuario primero
      const createResponse = await testClient.admin()
        .post('/api/v1/users')
        .send({
          name: 'Delete User',
          email: 'delete@example.com',
          password: 'password123',
          role: 'user'
        });

      const userId = createResponse.body.data.user.id;

      // Eliminar usuario
      const response = await testClient.admin()
        .delete(`/api/v1/users/${userId}`);

      expect(response.status).toBe(200);
      expect(response.body.success).toBe(true);
      expect(response.body.message).toContain('eliminado');

      // Verificar que el usuario fue eliminado
      const getResponse = await testClient.admin()
        .get(`/api/v1/users/${userId}`);

      expect(getResponse.status).toBe(404);
    });

    test('should list users with pagination', async () => {
      // Crear múltiples usuarios
      const users = [
        { name: 'User 1', email: 'user1@example.com', password: 'password123' },
        { name: 'User 2', email: 'user2@example.com', password: 'password123' },
        { name: 'User 3', email: 'user3@example.com', password: 'password123' }
      ];

      for (const user of users) {
        await testClient.admin()
          .post('/api/v1/users')
          .send(user);
      }

      // Listar usuarios con paginación
      const response = await testClient.admin()
        .get('/api/v1/users?page=1&limit=2');

      expect(response.status).toBe(200);
      expect(response.body.success).toBe(true);
      expect(response.body.data.users).toHaveLength(2);
      expect(response.body.data.pagination.total).toBe(3);
      expect(response.body.data.pagination.page).toBe(1);
      expect(response.body.data.pagination.totalPages).toBe(2);
    });
  });

  describe('Product CRUD Operations', () => {
    test('should create product successfully', async () => {
      const productData = {
        name: 'Test Product',
        description: 'Test Description',
        price: 99.99,
        category: 'electronics',
        stock: 100
      };

      const response = await testClient.admin()
        .post('/api/v1/products')
        .send(productData);

      expect(response.status).toBe(201);
      expect(response.body.success).toBe(true);
      expect(response.body.data.product).toMatchObject({
        name: productData.name,
        description: productData.description,
        price: productData.price,
        category: productData.category,
        stock: productData.stock
      });
    });

    test('should search products by name', async () => {
      // Crear productos
      const products = [
        { name: 'iPhone 13', description: 'Smartphone', price: 999, category: 'electronics', stock: 50 },
        { name: 'Samsung Galaxy', description: 'Smartphone', price: 899, category: 'electronics', stock: 30 },
        { name: 'MacBook Pro', description: 'Laptop', price: 1999, category: 'computers', stock: 20 }
      ];

      for (const product of products) {
        await testClient.admin()
          .post('/api/v1/products')
          .send(product);
      }

      // Buscar productos
      const response = await testClient.get()
        .get('/api/v1/products/search?q=iPhone');

      expect(response.status).toBe(200);
      expect(response.body.success).toBe(true);
      expect(response.body.data.products).toHaveLength(1);
      expect(response.body.data.products[0].name).toContain('iPhone');
    });

    test('should filter products by category', async () => {
      // Crear productos
      const products = [
        { name: 'Product 1', description: 'Desc 1', price: 100, category: 'electronics', stock: 10 },
        { name: 'Product 2', description: 'Desc 2', price: 200, category: 'clothing', stock: 20 },
        { name: 'Product 3', description: 'Desc 3', price: 300, category: 'electronics', stock: 30 }
      ];

      for (const product of products) {
        await testClient.admin()
          .post('/api/v1/products')
          .send(product);
      }

      // Filtrar por categoría
      const response = await testClient.get()
        .get('/api/v1/products?category=electronics');

      expect(response.status).toBe(200);
      expect(response.body.success).toBe(true);
      expect(response.body.data.products).toHaveLength(2);
      expect(response.body.data.products.every(p => p.category === 'electronics')).toBe(true);
    });
  });
});
```

---

## 📚 Próximos Pasos

### **Después de completar el testing de integración:**

1. ✅ **Setup de testing de integración** implementado
2. ✅ **Testing de rutas de autenticación** implementado
3. ✅ **Testing de middleware** implementado
4. ✅ **Testing de operaciones CRUD** implementado

### **Próximo paso:**
- [Implementar testing de performance](03-performance-testing.md)

---

## 🔗 Recursos Adicionales

### **Documentación:**
- [Supertest Documentation](https://github.com/visionmedia/supertest)
- [MongoDB Memory Server](https://github.com/nodkz/mongodb-memory-server)
- [Jest Integration Testing](https://jestjs.io/docs/testing-frameworks)
- [Express Testing Best Practices](https://expressjs.com/en/advanced/best-practices-performance.html)

---

*Contenido del Módulo 5: Testing y Validación Avanzada*
*Archivo: 02-integration-testing.md*
