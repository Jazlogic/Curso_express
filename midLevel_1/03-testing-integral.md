# 🧪 Testing Integral

## 🎯 Objetivo

Implementar un sistema completo de testing que cubra testing unitario, de integración, end-to-end y de performance para garantizar la calidad y robustez de las APIs.

---

## 🔧 Configuración del Sistema de Testing

### **¿Por qué testing integral?**

✅ **Calidad del código** - Detecta errores temprano  
✅ **Refactoring seguro** - Permite cambios sin romper funcionalidad  
✅ **Documentación viva** - Los tests documentan el comportamiento  
✅ **Confianza en deployment** - Garantiza que todo funciona  
✅ **Mantenimiento** - Facilita identificar problemas  

---

## 🚀 Implementación de Testing

### **1. Configuración de Jest**

```javascript
// jest.config.js
module.exports = {
  // Entorno de testing
  testEnvironment: 'node',
  
  // Directorios de testing
  testMatch: [
    '**/__tests__/**/*.js',
    '**/?(*.)+(spec|test).js'
  ],
  
  // Directorios a ignorar
  testPathIgnorePatterns: [
    '/node_modules/',
    '/dist/',
    '/coverage/'
  ],
  
  // Cobertura de código
  collectCoverage: true,
  collectCoverageFrom: [
    'src/**/*.js',
    '!src/**/*.test.js',
    '!src/**/*.spec.js',
    '!src/config/**',
    '!src/migrations/**'
  ],
  
  // Umbrales de cobertura
  coverageThreshold: {
    global: {
      branches: 80,
      functions: 80,
      lines: 80,
      statements: 80
    }
  },
  
  // Reportes de cobertura
  coverageReporters: [
    'text',
    'lcov',
    'html',
    'json'
  ],
  
  // Setup y teardown
  setupFilesAfterEnv: ['<rootDir>/tests/setup.js'],
  
  // Timeout para tests
  testTimeout: 10000,
  
  // Verbosidad
  verbose: true,
  
  // Limpiar mocks entre tests
  clearMocks: true,
  
  // Restaurar mocks entre tests
  restoreMocks: true
};
```

### **2. Configuración de Testing**

```javascript
// tests/setup.js
const mongoose = require('mongoose');
const { MongoMemoryServer } = require('mongodb-memory-server');

let mongoServer;

// Configurar base de datos en memoria para testing
beforeAll(async () => {
  mongoServer = await MongoMemoryServer.create();
  const mongoUri = mongoServer.getUri();
  
  await mongoose.connect(mongoUri, {
    useNewUrlParser: true,
    useUnifiedTopology: true
  });
});

// Limpiar base de datos después de cada test
afterEach(async () => {
  const collections = mongoose.connection.collections;
  
  for (const key in collections) {
    const collection = collections[key];
    await collection.deleteMany();
  }
});

// Cerrar conexión después de todos los tests
afterAll(async () => {
  await mongoose.disconnect();
  await mongoServer.stop();
});

// Configurar variables de entorno para testing
process.env.NODE_ENV = 'test';
process.env.JWT_SECRET = 'test-secret-key';
process.env.JWT_EXPIRES_IN = '1h';
process.env.BCRYPT_ROUNDS = '1';

// Mock de console.log para tests más limpios
global.console = {
  ...console,
  log: jest.fn(),
  debug: jest.fn(),
  info: jest.fn(),
  warn: jest.fn(),
  error: jest.fn()
};
```

---

## 🧪 Testing Unitario

### **1. Testing de Controladores**

```javascript
// tests/unit/controllers/userController.test.js
const request = require('supertest');
const mongoose = require('mongoose');
const app = require('../../src/app');
const User = require('../../src/models/User');
const { generateToken } = require('../../src/utils/auth');

describe('User Controller', () => {
  let testUser;
  let authToken;
  
  beforeEach(async () => {
    // Crear usuario de prueba
    testUser = new User({
      email: 'test@example.com',
      password: 'TestPassword123!',
      firstName: 'Test',
      lastName: 'User',
      role: 'user'
    });
    
    await testUser.save();
    
    // Generar token de autenticación
    authToken = generateToken({ userId: testUser._id, role: testUser.role });
  });
  
  describe('GET /api/users', () => {
    it('should return list of users with pagination', async () => {
      // Crear usuarios adicionales para testing
      const users = [];
      for (let i = 1; i <= 15; i++) {
        users.push(new User({
          email: `user${i}@example.com`,
          password: 'Password123!',
          firstName: `User${i}`,
          lastName: 'Test',
          role: 'user'
        }));
      }
      await User.insertMany(users);
      
      const response = await request(app)
        .get('/api/users')
        .set('Authorization', `Bearer ${authToken}`)
        .query({ page: 1, limit: 10 })
        .expect(200);
      
      expect(response.body.success).toBe(true);
      expect(response.body.data).toHaveLength(10);
      expect(response.body.pagination).toEqual({
        currentPage: 1,
        totalPages: 2,
        totalItems: 16, // 15 + 1 test user
        itemsPerPage: 10
      });
    });
    
    it('should filter users by role', async () => {
      // Crear usuario admin
      const adminUser = new User({
        email: 'admin@example.com',
        password: 'AdminPass123!',
        firstName: 'Admin',
        lastName: 'User',
        role: 'admin'
      });
      await adminUser.save();
      
      const response = await request(app)
        .get('/api/users')
        .set('Authorization', `Bearer ${authToken}`)
        .query({ role: 'admin' })
        .expect(200);
      
      expect(response.body.data).toHaveLength(1);
      expect(response.body.data[0].role).toBe('admin');
    });
    
    it('should search users by name or email', async () => {
      const response = await request(app)
        .get('/api/users')
        .set('Authorization', `Bearer ${authToken}`)
        .query({ search: 'test@example.com' })
        .expect(200);
      
      expect(response.body.data).toHaveLength(1);
      expect(response.body.data[0].email).toBe('test@example.com');
    });
    
    it('should return 401 without authentication', async () => {
      const response = await request(app)
        .get('/api/users')
        .expect(401);
      
      expect(response.body.success).toBe(false);
      expect(response.body.code).toBe('MISSING_TOKEN');
    });
  });
  
  describe('GET /api/users/:id', () => {
    it('should return user by ID', async () => {
      const response = await request(app)
        .get(`/api/users/${testUser._id}`)
        .set('Authorization', `Bearer ${authToken}`)
        .expect(200);
      
      expect(response.body.success).toBe(true);
      expect(response.body.data._id).toBe(testUser._id.toString());
      expect(response.body.data.email).toBe(testUser.email);
    });
    
    it('should return 400 for invalid ID format', async () => {
      const response = await request(app)
        .get('/api/users/invalid-id')
        .set('Authorization', `Bearer ${authToken}`)
        .expect(400);
      
      expect(response.body.success).toBe(false);
      expect(response.body.code).toBe('INVALID_ID');
    });
    
    it('should return 404 for non-existent user', async () => {
      const fakeId = new mongoose.Types.ObjectId();
      
      const response = await request(app)
        .get(`/api/users/${fakeId}`)
        .set('Authorization', `Bearer ${authToken}`)
        .expect(404);
      
      expect(response.body.success).toBe(false);
      expect(response.body.code).toBe('USER_NOT_FOUND');
    });
  });
  
  describe('POST /api/users', () => {
    it('should create new user successfully', async () => {
      const newUserData = {
        email: 'newuser@example.com',
        password: 'NewPass123!',
        firstName: 'New',
        lastName: 'User',
        role: 'user'
      };
      
      const response = await request(app)
        .post('/api/users')
        .set('Authorization', `Bearer ${authToken}`)
        .send(newUserData)
        .expect(201);
      
      expect(response.body.success).toBe(true);
      expect(response.body.message).toBe('Usuario creado exitosamente');
      expect(response.body.data.email).toBe(newUserData.email);
      expect(response.body.data.firstName).toBe(newUserData.firstName);
      expect(response.body.data.lastName).toBe(newUserData.lastName);
      
      // Verificar que el usuario se guardó en la base de datos
      const savedUser = await User.findOne({ email: newUserData.email });
      expect(savedUser).toBeTruthy();
      expect(savedUser.password).not.toBe(newUserData.password); // Debe estar hasheada
    });
    
    it('should return 400 for missing required fields', async () => {
      const incompleteUserData = {
        email: 'incomplete@example.com',
        firstName: 'Incomplete'
        // Falta password y lastName
      };
      
      const response = await request(app)
        .post('/api/users')
        .set('Authorization', `Bearer ${authToken}`)
        .send(incompleteUserData)
        .expect(400);
      
      expect(response.body.success).toBe(false);
      expect(response.body.code).toBe('MISSING_FIELDS');
    });
    
    it('should return 409 for duplicate email', async () => {
      const duplicateUserData = {
        email: 'test@example.com', // Email ya existe
        password: 'AnotherPass123!',
        firstName: 'Another',
        lastName: 'User'
      };
      
      const response = await request(app)
        .post('/api/users')
        .set('Authorization', `Bearer ${authToken}`)
        .send(duplicateUserData)
        .expect(409);
      
      expect(response.body.success).toBe(false);
      expect(response.body.code).toBe('EMAIL_EXISTS');
    });
    
    it('should validate password strength', async () => {
      const weakPasswordData = {
        email: 'weakpass@example.com',
        password: 'weak', // Contraseña débil
        firstName: 'Weak',
        lastName: 'Password'
      };
      
      const response = await request(app)
        .post('/api/users')
        .set('Authorization', `Bearer ${authToken}`)
        .send(weakPasswordData)
        .expect(400);
      
      expect(response.body.success).toBe(false);
      expect(response.body.code).toBe('VALIDATION_ERROR');
    });
  });
  
  describe('PUT /api/users/:id', () => {
    it('should update user successfully', async () => {
      const updateData = {
        firstName: 'Updated',
        lastName: 'Name'
      };
      
      const response = await request(app)
        .put(`/api/users/${testUser._id}`)
        .set('Authorization', `Bearer ${authToken}`)
        .send(updateData)
        .expect(200);
      
      expect(response.body.success).toBe(true);
      expect(response.body.message).toBe('Usuario actualizado exitosamente');
      expect(response.body.data.firstName).toBe(updateData.firstName);
      expect(response.body.data.lastName).toBe(updateData.lastName);
      
      // Verificar que se actualizó en la base de datos
      const updatedUser = await User.findById(testUser._id);
      expect(updatedUser.firstName).toBe(updateData.firstName);
      expect(updatedUser.lastName).toBe(updateData.lastName);
    });
    
    it('should not allow updating email to existing one', async () => {
      // Crear otro usuario
      const anotherUser = new User({
        email: 'another@example.com',
        password: 'AnotherPass123!',
        firstName: 'Another',
        lastName: 'User'
      });
      await anotherUser.save();
      
      const updateData = {
        email: 'another@example.com' // Email ya existe
      };
      
      const response = await request(app)
        .put(`/api/users/${testUser._id}`)
        .set('Authorization', `Bearer ${authToken}`)
        .send(updateData)
        .expect(409);
      
      expect(response.body.success).toBe(false);
      expect(response.body.code).toBe('EMAIL_EXISTS');
    });
  });
  
  describe('DELETE /api/users/:id', () => {
    it('should delete user successfully', async () => {
      const response = await request(app)
        .delete(`/api/users/${testUser._id}`)
        .set('Authorization', `Bearer ${authToken}`)
        .expect(200);
      
      expect(response.body.success).toBe(true);
      expect(response.body.message).toBe('Usuario eliminado exitosamente');
      
      // Verificar que se eliminó de la base de datos
      const deletedUser = await User.findById(testUser._id);
      expect(deletedUser).toBeNull();
    });
    
    it('should return 404 for non-existent user', async () => {
      const fakeId = new mongoose.Types.ObjectId();
      
      const response = await request(app)
        .delete(`/api/users/${fakeId}`)
        .set('Authorization', `Bearer ${authToken}`)
        .expect(404);
      
      expect(response.body.success).toBe(false);
      expect(response.body.code).toBe('USER_NOT_FOUND');
    });
  });
});
```

---

## 🔗 Testing de Integración

### **1. Testing de Rutas Completas**

```javascript
// tests/integration/routes/users.test.js
const request = require('supertest');
const mongoose = require('mongoose');
const app = require('../../src/app');
const User = require('../../src/models/User');
const { generateToken } = require('../../src/utils/auth');

describe('Users Routes Integration', () => {
  let adminUser;
  let regularUser;
  let adminToken;
  let userToken;
  
  beforeEach(async () => {
    // Crear usuario admin
    adminUser = new User({
      email: 'admin@example.com',
      password: 'AdminPass123!',
      firstName: 'Admin',
      lastName: 'User',
      role: 'admin'
    });
    await adminUser.save();
    
    // Crear usuario regular
    regularUser = new User({
      email: 'user@example.com',
      password: 'UserPass123!',
      firstName: 'Regular',
      lastName: 'User',
      role: 'user'
    });
    await regularUser.save();
    
    // Generar tokens
    adminToken = generateToken({ userId: adminUser._id, role: adminUser.role });
    userToken = generateToken({ userId: regularUser._id, role: regularUser.role });
  });
  
  describe('Authentication and Authorization', () => {
    it('should require authentication for protected routes', async () => {
      const routes = [
        { method: 'GET', path: '/api/users' },
        { method: 'POST', path: '/api/users' },
        { method: 'GET', path: '/api/users/123' },
        { method: 'PUT', path: '/api/users/123' },
        { method: 'DELETE', path: '/api/users/123' }
      ];
      
      for (const route of routes) {
        const response = await request(app)
          [route.method.toLowerCase()](route.path)
          .expect(401);
        
        expect(response.body.success).toBe(false);
        expect(response.body.code).toBe('MISSING_TOKEN');
      }
    });
    
    it('should allow admin to access all user operations', async () => {
      // GET users
      const getResponse = await request(app)
        .get('/api/users')
        .set('Authorization', `Bearer ${adminToken}`)
        .expect(200);
      
      expect(getResponse.body.success).toBe(true);
      
      // POST new user
      const newUserData = {
        email: 'newadmin@example.com',
        password: 'NewAdmin123!',
        firstName: 'New',
        lastName: 'Admin'
      };
      
      const postResponse = await request(app)
        .post('/api/users')
        .set('Authorization', `Bearer ${adminToken}`)
        .send(newUserData)
        .expect(201);
      
      expect(postResponse.body.success).toBe(true);
    });
    
    it('should restrict regular users from certain operations', async () => {
      // Regular users should not be able to create users
      const newUserData = {
        email: 'regular@example.com',
        password: 'Regular123!',
        firstName: 'Regular',
        lastName: 'User'
      };
      
      const response = await request(app)
        .post('/api/users')
        .set('Authorization', `Bearer ${userToken}`)
        .send(newUserData)
        .expect(403);
      
      expect(response.body.success).toBe(false);
      expect(response.body.code).toBe('INSUFFICIENT_PERMISSIONS');
    });
  });
  
  describe('Data Validation', () => {
    it('should validate email format', async () => {
      const invalidEmailData = {
        email: 'invalid-email',
        password: 'ValidPass123!',
        firstName: 'Valid',
        lastName: 'Name'
      };
      
      const response = await request(app)
        .post('/api/users')
        .set('Authorization', `Bearer ${adminToken}`)
        .send(invalidEmailData)
        .expect(400);
      
      expect(response.body.success).toBe(false);
      expect(response.body.code).toBe('VALIDATION_ERROR');
    });
    
    it('should validate password strength', async () => {
      const weakPasswordData = {
        email: 'weakpass@example.com',
        password: '123', // Contraseña muy débil
        firstName: 'Weak',
        lastName: 'Password'
      };
      
      const response = await request(app)
        .post('/api/users')
        .set('Authorization', `Bearer ${adminToken}`)
        .send(weakPasswordData)
        .expect(400);
      
      expect(response.body.success).toBe(false);
      expect(response.body.code).toBe('VALIDATION_ERROR');
    });
    
    it('should validate required fields', async () => {
      const missingFieldsData = {
        email: 'missing@example.com'
        // Falta password, firstName, lastName
      };
      
      const response = await request(app)
        .post('/api/users')
        .set('Authorization', `Bearer ${adminToken}`)
        .send(missingFieldsData)
        .expect(400);
      
      expect(response.body.success).toBe(false);
      expect(response.body.code).toBe('MISSING_FIELDS');
    });
  });
  
  describe('Error Handling', () => {
    it('should handle database connection errors gracefully', async () => {
      // Simular error de base de datos
      const originalFind = User.find;
      User.find = jest.fn().mockRejectedValue(new Error('Database connection failed'));
      
      const response = await request(app)
        .get('/api/users')
        .set('Authorization', `Bearer ${adminToken}`)
        .expect(500);
      
      expect(response.body.success).toBe(false);
      expect(response.body.code).toBe('INTERNAL_ERROR');
      
      // Restaurar método original
      User.find = originalFind;
    });
    
    it('should handle validation errors with detailed messages', async () => {
      const invalidData = {
        email: 'invalid-email',
        password: 'weak',
        firstName: 'A', // Muy corto
        lastName: 'B'   // Muy corto
      };
      
      const response = await request(app)
        .post('/api/users')
        .set('Authorization', `Bearer ${adminToken}`)
        .send(invalidData)
        .expect(400);
      
      expect(response.body.success).toBe(false);
      expect(response.body.code).toBe('VALIDATION_ERROR');
      expect(response.body.details).toBeDefined();
      expect(response.body.details.length).toBeGreaterThan(0);
    });
  });
  
  describe('Pagination and Filtering', () => {
    beforeEach(async () => {
      // Crear múltiples usuarios para testing de paginación
      const users = [];
      for (let i = 1; i <= 25; i++) {
        users.push(new User({
          email: `user${i}@example.com`,
          password: 'UserPass123!',
          firstName: `User${i}`,
          lastName: 'Test',
          role: i <= 5 ? 'admin' : 'user'
        }));
      }
      await User.insertMany(users);
    });
    
    it('should paginate results correctly', async () => {
      const response = await request(app)
        .get('/api/users')
        .set('Authorization', `Bearer ${adminToken}`)
        .query({ page: 2, limit: 10 })
        .expect(200);
      
      expect(response.body.pagination.currentPage).toBe(2);
      expect(response.body.pagination.itemsPerPage).toBe(10);
      expect(response.body.pagination.totalPages).toBe(3); // 27 usuarios / 10 por página
      expect(response.body.data).toHaveLength(10);
    });
    
    it('should filter by role correctly', async () => {
      const response = await request(app)
        .get('/api/users')
        .set('Authorization', `Bearer ${adminToken}`)
        .query({ role: 'admin' })
        .expect(200);
      
      expect(response.body.data.every(user => user.role === 'admin')).toBe(true);
      expect(response.body.pagination.totalItems).toBe(6); // 1 + 5 creados
    });
    
    it('should search across multiple fields', async () => {
      const response = await request(app)
        .get('/api/users')
        .set('Authorization', `Bearer ${adminToken}`)
        .query({ search: 'admin' })
        .expect(200);
      
      // Debería encontrar usuarios con 'admin' en email, firstName o role
      expect(response.body.data.length).toBeGreaterThan(0);
    });
  });
});
```

---

## 📚 Próximos Pasos

### **Después de completar el testing integral:**

1. ✅ **Configuración de Jest** implementada
2. ✅ **Testing unitario** de controladores
3. ✅ **Testing de integración** de rutas
4. ✅ **Cobertura de código** configurada

### **Próximo paso:**
- [Implementar manejo de errores avanzado](04-error-handling.md)

---

## 🔗 Recursos Adicionales

### **Documentación:**
- [Jest Documentation](https://jestjs.io/docs/getting-started)
- [Supertest](https://github.com/visionmedia/supertest)
- [MongoDB Memory Server](https://github.com/nodkz/mongodb-memory-server)

---

*Contenido del Módulo 4: APIs RESTful Avanzadas*
*Archivo: 03-testing-integral.md*
