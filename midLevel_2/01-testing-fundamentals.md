# 🧪 Fundamentos de Testing Avanzado

## 🎯 Objetivo

Implementar técnicas avanzadas de testing unitario con Jest, incluyendo mocking, stubbing, testing de código asíncrono y estrategias para testing de código complejo.

---

## 🔧 Configuración Avanzada de Jest

### **¿Por qué testing avanzado?**

✅ **Cobertura completa** - Testing de todos los caminos de código  
✅ **Mocks inteligentes** - Simulación de dependencias externas  
✅ **Testing async** - Manejo correcto de promesas y callbacks  
✅ **Performance** - Tests rápidos y eficientes  
✅ **Mantenibilidad** - Tests fáciles de entender y modificar  

---

## 🚀 Configuración Avanzada

### **1. Jest Configuration Avanzada**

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
    '/coverage/',
    '/logs/'
  ],
  
  // Cobertura de código
  collectCoverage: true,
  collectCoverageFrom: [
    'src/**/*.js',
    '!src/**/*.test.js',
    '!src/**/*.spec.js',
    '!src/config/**',
    '!src/migrations/**',
    '!src/scripts/**'
  ],
  
  // Umbrales de cobertura más estrictos
  coverageThreshold: {
    global: {
      branches: 90,
      functions: 90,
      lines: 90,
      statements: 90
    },
    './src/controllers/': {
      branches: 95,
      functions: 95,
      lines: 95,
      statements: 95
    },
    './src/services/': {
      branches: 90,
      functions: 90,
      lines: 90,
      statements: 90
    }
  },
  
  // Reportes de cobertura
  coverageReporters: [
    'text',
    'lcov',
    'html',
    'json',
    'cobertura'
  ],
  
  // Setup y teardown
  setupFilesAfterEnv: [
    '<rootDir>/tests/setup/globalSetup.js',
    '<rootDir>/tests/setup/jestSetup.js'
  ],
  
  // Timeout para tests
  testTimeout: 15000,
  
  // Verbosidad
  verbose: true,
  
  // Limpiar mocks entre tests
  clearMocks: true,
  
  // Restaurar mocks entre tests
  restoreMocks: true,
  
  // Resetear mocks entre tests
  resetMocks: true,
  
  // Configuración de transformaciones
  transform: {
    '^.+\\.js$': 'babel-jest'
  },
  
  // Configuración de módulos
  moduleNameMapping: {
    '^@/(.*)$': '<rootDir>/src/$1',
    '^@tests/(.*)$': '<rootDir>/tests/$1',
    '^@config/(.*)$': '<rootDir>/src/config/$1'
  },
  
  // Configuración de test runner
  testRunner: 'jest-circus/runner',
  
  // Configuración de reporters
  reporters: [
    'default',
    [
      'jest-junit',
      {
        outputDirectory: 'reports/junit',
        outputName: 'js-test-results.xml',
        classNameTemplate: '{classname}-{title}',
        titleTemplate: '{classname}-{title}',
        ancestorSeparator: ' › ',
        usePathForSuiteName: true
      }
    ]
  ],
  
  // Configuración de watchman
  watchPlugins: [
    'jest-watch-typeahead/filename',
    'jest-watch-typeahead/testname'
  ]
};
```

### **2. Setup Global de Testing**

```javascript
// tests/setup/globalSetup.js
const mongoose = require('mongoose');
const { MongoMemoryServer } = require('mongodb-memory-server');

let mongoServer;

// Configuración global para todos los tests
beforeAll(async () => {
  // Configurar base de datos en memoria
  mongoServer = await MongoMemoryServer.create();
  const mongoUri = mongoServer.getUri();
  
  await mongoose.connect(mongoUri, {
    useNewUrlParser: true,
    useUnifiedTopology: true
  });
  
  // Configurar variables de entorno para testing
  process.env.NODE_ENV = 'test';
  process.env.JWT_SECRET = 'test-secret-key-super-long-for-testing';
  process.env.JWT_EXPIRES_IN = '1h';
  process.env.BCRYPT_ROUNDS = '1';
  process.env.LOG_LEVEL = 'error'; // Solo errores en tests
  
  // Configurar timeouts globales
  jest.setTimeout(15000);
});

// Limpiar base de datos después de cada test
afterEach(async () => {
  const collections = mongoose.connection.collections;
  
  for (const key in collections) {
    const collection = collections[key];
    await collection.deleteMany();
  }
  
  // Limpiar todos los mocks
  jest.clearAllMocks();
});

// Cerrar conexión después de todos los tests
afterAll(async () => {
  await mongoose.disconnect();
  await mongoServer.stop();
});

// Configuración global de console para tests más limpios
global.console = {
  ...console,
  log: jest.fn(),
  debug: jest.fn(),
  info: jest.fn(),
  warn: jest.fn(),
  error: jest.fn()
};

// Configuración global de process
process.on('unhandledRejection', (reason, promise) => {
  console.error('Unhandled Rejection at:', promise, 'reason:', reason);
});

// Configuración global de Date para tests consistentes
const mockDate = new Date('2024-01-01T00:00:00.000Z');
global.Date = jest.fn(() => mockDate);
global.Date.now = jest.fn(() => mockDate.getTime());
global.Date.UTC = jest.fn(() => mockDate.getTime());
global.Date.parse = jest.fn(() => mockDate.getTime());
```

---

## 🎭 Mocking y Stubbing Avanzado

### **1. Mocking de Módulos Completos**

```javascript
// tests/mocks/moduleMocks.js
const mockModules = {
  // Mock de servicios externos
  '../services/emailService': {
    sendEmail: jest.fn().mockResolvedValue({ success: true, messageId: 'mock-123' }),
    sendBulkEmail: jest.fn().mockResolvedValue({ success: true, sent: 100 }),
    validateEmail: jest.fn().mockReturnValue(true)
  },
  
  // Mock de servicios de base de datos
  '../services/databaseService': {
    connect: jest.fn().mockResolvedValue({ status: 'connected' }),
    disconnect: jest.fn().mockResolvedValue({ status: 'disconnected' }),
    healthCheck: jest.fn().mockResolvedValue({ status: 'healthy' })
  },
  
  // Mock de servicios de cache
  '../services/cacheService': {
    get: jest.fn().mockImplementation((key) => {
      const mockData = {
        'user:123': { id: '123', name: 'Test User' },
        'product:456': { id: '456', name: 'Test Product' }
      };
      return Promise.resolve(mockData[key] || null);
    }),
    set: jest.fn().mockResolvedValue(true),
    delete: jest.fn().mockResolvedValue(true),
    clear: jest.fn().mockResolvedValue(true)
  },
  
  // Mock de servicios de logging
  '../services/loggerService': {
    info: jest.fn(),
    warn: jest.fn(),
    error: jest.fn(),
    debug: jest.fn()
  }
};

// Función para aplicar mocks
const applyMocks = () => {
  Object.keys(mockModules).forEach(modulePath => {
    jest.doMock(modulePath, () => mockModules[modulePath]);
  });
};

// Función para limpiar mocks
const clearMocks = () => {
  Object.values(mockModules).forEach(mockModule => {
    Object.values(mockModule).forEach(mockFn => {
      if (jest.isMockFunction(mockFn)) {
        mockFn.mockClear();
      }
    });
  });
};

// Función para resetear mocks
const resetMocks = () => {
  Object.values(mockModules).forEach(mockModule => {
    Object.values(mockModule).forEach(mockFn => {
      if (jest.isMockFunction(mockFn)) {
        mockFn.mockReset();
      }
    });
  });
};

module.exports = {
  mockModules,
  applyMocks,
  clearMocks,
  resetMocks
};
```

### **2. Mocking de Funciones Específicas**

```javascript
// tests/mocks/functionMocks.js
const functionMocks = {
  // Mock de funciones de utilidad
  generateId: jest.fn().mockReturnValue('mock-id-123'),
  hashPassword: jest.fn().mockResolvedValue('hashed-password-123'),
  comparePassword: jest.fn().mockResolvedValue(true),
  generateToken: jest.fn().mockReturnValue('mock-jwt-token'),
  
  // Mock de funciones de validación
  validateEmail: jest.fn().mockReturnValue(true),
  validatePhone: jest.fn().mockReturnValue(true),
  validatePassword: jest.fn().mockReturnValue(true),
  
  // Mock de funciones de fecha
  getCurrentDate: jest.fn().mockReturnValue(new Date('2024-01-01')),
  formatDate: jest.fn().mockReturnValue('2024-01-01'),
  isExpired: jest.fn().mockReturnValue(false),
  
  // Mock de funciones de encriptación
  encrypt: jest.fn().mockReturnValue('encrypted-data'),
  decrypt: jest.fn().mockReturnValue('decrypted-data'),
  
  // Mock de funciones de validación de archivos
  validateFileType: jest.fn().mockReturnValue(true),
  validateFileSize: jest.fn().mockReturnValue(true),
  generateFileName: jest.fn().mockReturnValue('mock-file-name')
};

// Función para configurar mocks específicos
const configureMock = (functionName, mockImplementation) => {
  if (functionMocks[functionName]) {
    functionMocks[functionName].mockImplementation(mockImplementation);
  }
};

// Función para configurar mocks con valores específicos
const configureMockReturnValue = (functionName, returnValue) => {
  if (functionMocks[functionName]) {
    functionMocks[functionName].mockReturnValue(returnValue);
  }
};

// Función para configurar mocks con promesas
const configureMockResolvedValue = (functionName, resolvedValue) => {
  if (functionMocks[functionName]) {
    functionMocks[functionName].mockResolvedValue(resolvedValue);
  }
};

// Función para configurar mocks con errores
const configureMockRejectedValue = (functionName, error) => {
  if (functionMocks[functionName]) {
    functionMocks[functionName].mockRejectedValue(error);
  }
};

module.exports = {
  functionMocks,
  configureMock,
  configureMockReturnValue,
  configureMockResolvedValue,
  configureMockRejectedValue
};
```

---

## 🔄 Testing de Código Asíncrono

### **1. Testing de Promesas**

```javascript
// tests/examples/asyncTesting.test.js
const { functionMocks } = require('../mocks/functionMocks');

describe('Testing de Código Asíncrono', () => {
  beforeEach(() => {
    jest.clearAllMocks();
  });
  
  describe('Testing de Promesas', () => {
    // Testing de promesas resueltas
    test('should resolve promise successfully', async () => {
      const mockData = { id: '123', name: 'Test User' };
      functionMocks.generateToken.mockResolvedValue('mock-token');
      
      const result = await functionMocks.generateToken();
      
      expect(result).toBe('mock-token');
      expect(functionMocks.generateToken).toHaveBeenCalledTimes(1);
    });
    
    // Testing de promesas rechazadas
    test('should reject promise with error', async () => {
      const error = new Error('Token generation failed');
      functionMocks.generateToken.mockRejectedValue(error);
      
      await expect(functionMocks.generateToken()).rejects.toThrow('Token generation failed');
      expect(functionMocks.generateToken).toHaveBeenCalledTimes(1);
    });
    
    // Testing de promesas con timeout
    test('should handle promise timeout', async () => {
      const slowPromise = new Promise((resolve) => {
        setTimeout(() => resolve('delayed result'), 1000);
      });
      
      const result = await slowPromise;
      expect(result).toBe('delayed result');
    }, 2000);
    
    // Testing de múltiples promesas
    test('should handle multiple promises', async () => {
      const promises = [
        Promise.resolve('result1'),
        Promise.resolve('result2'),
        Promise.resolve('result3')
      ];
      
      const results = await Promise.all(promises);
      
      expect(results).toEqual(['result1', 'result2', 'result3']);
      expect(results).toHaveLength(3);
    });
    
    // Testing de promesas con Promise.race
    test('should handle Promise.race', async () => {
      const fastPromise = new Promise((resolve) => {
        setTimeout(() => resolve('fast'), 100);
      });
      
      const slowPromise = new Promise((resolve) => {
        setTimeout(() => resolve('slow'), 500);
      });
      
      const result = await Promise.race([fastPromise, slowPromise]);
      
      expect(result).toBe('fast');
    });
  });
  
  describe('Testing de Async/Await', () => {
    // Testing de funciones async
    test('should handle async function correctly', async () => {
      const asyncFunction = async () => {
        const result = await functionMocks.generateToken();
        return `Token: ${result}`;
      };
      
      const result = await asyncFunction();
      
      expect(result).toBe('Token: mock-jwt-token');
      expect(functionMocks.generateToken).toHaveBeenCalledTimes(1);
    });
    
    // Testing de async con try-catch
    test('should handle async errors with try-catch', async () => {
      const error = new Error('Async operation failed');
      functionMocks.generateToken.mockRejectedValue(error);
      
      const asyncFunction = async () => {
        try {
          await functionMocks.generateToken();
          return 'success';
        } catch (err) {
          return `error: ${err.message}`;
        }
      };
      
      const result = await asyncFunction();
      
      expect(result).toBe('error: Async operation failed');
    });
    
    // Testing de async con Promise.allSettled
    test('should handle Promise.allSettled', async () => {
      const promises = [
        Promise.resolve('success'),
        Promise.reject(new Error('failure')),
        Promise.resolve('another success')
      ];
      
      const results = await Promise.allSettled(promises);
      
      expect(results).toHaveLength(3);
      expect(results[0].status).toBe('fulfilled');
      expect(results[0].value).toBe('success');
      expect(results[1].status).toBe('rejected');
      expect(results[1].reason.message).toBe('failure');
      expect(results[2].status).toBe('fulfilled');
      expect(results[2].value).toBe('another success');
    });
  });
  
  describe('Testing de Callbacks', () => {
    // Testing de callbacks con done
    test('should handle callback with done', (done) => {
      const callbackFunction = (callback) => {
        setTimeout(() => {
          callback(null, 'callback result');
        }, 100);
      };
      
      callbackFunction((error, result) => {
        expect(error).toBeNull();
        expect(result).toBe('callback result');
        done();
      });
    });
    
    // Testing de callbacks con error
    test('should handle callback error with done', (done) => {
      const callbackFunction = (callback) => {
        setTimeout(() => {
          callback(new Error('callback error'));
        }, 100);
      };
      
      callbackFunction((error, result) => {
        expect(error).toBeInstanceOf(Error);
        expect(error.message).toBe('callback error');
        expect(result).toBeUndefined();
        done();
      });
    });
    
    // Testing de callbacks con promesas
    test('should convert callback to promise', async () => {
      const callbackFunction = (callback) => {
        setTimeout(() => {
          callback(null, 'callback result');
        }, 100);
      };
      
      const promisifiedFunction = () => {
        return new Promise((resolve, reject) => {
          callbackFunction((error, result) => {
            if (error) reject(error);
            else resolve(result);
          });
        });
      };
      
      const result = await promisifiedFunction();
      expect(result).toBe('callback result');
    });
  });
});
```

---

## 🎯 Testing de Funciones Complejas

### **1. Testing de Controladores con Mocks**

```javascript
// tests/examples/controllerTesting.test.js
const UserController = require('../../src/controllers/UserController');
const UserService = require('../../src/services/UserService');
const { mockModules } = require('../mocks/moduleMocks');

// Mock del servicio de usuario
jest.mock('../../src/services/UserService');

describe('UserController Testing', () => {
  let userController;
  let mockUserService;
  
  beforeEach(() => {
    // Limpiar todos los mocks
    jest.clearAllMocks();
    
    // Crear instancia del controlador
    userController = new UserController();
    
    // Obtener referencia al servicio mockeado
    mockUserService = UserService;
  });
  
  describe('getAllUsers', () => {
    test('should return all users successfully', async () => {
      // Arrange
      const mockUsers = [
        { id: '1', name: 'User 1', email: 'user1@test.com' },
        { id: '2', name: 'User 2', email: 'user2@test.com' }
      ];
      
      const mockReq = {
        query: { page: 1, limit: 10 },
        user: { id: 'admin', role: 'admin' }
      };
      
      const mockRes = {
        status: jest.fn().mockReturnThis(),
        json: jest.fn()
      };
      
      mockUserService.getAllUsers.mockResolvedValue({
        users: mockUsers,
        total: 2,
        page: 1,
        totalPages: 1
      });
      
      // Act
      await userController.getAllUsers(mockReq, mockRes);
      
      // Assert
      expect(mockUserService.getAllUsers).toHaveBeenCalledWith({
        page: 1,
        limit: 10
      });
      
      expect(mockRes.status).toHaveBeenCalledWith(200);
      expect(mockRes.json).toHaveBeenCalledWith({
        success: true,
        data: mockUsers,
        pagination: {
          total: 2,
          page: 1,
          totalPages: 1
        }
      });
    });
    
    test('should handle service error', async () => {
      // Arrange
      const mockReq = {
        query: { page: 1, limit: 10 },
        user: { id: 'admin', role: 'admin' }
      };
      
      const mockRes = {
        status: jest.fn().mockReturnThis(),
        json: jest.fn()
      };
      
      const error = new Error('Database connection failed');
      mockUserService.getAllUsers.mockRejectedValue(error);
      
      // Act
      await userController.getAllUsers(mockReq, mockRes);
      
      // Assert
      expect(mockRes.status).toHaveBeenCalledWith(500);
      expect(mockRes.json).toHaveBeenCalledWith({
        success: false,
        error: 'Error interno del servidor',
        code: 'INTERNAL_ERROR'
      });
    });
    
    test('should validate pagination parameters', async () => {
      // Arrange
      const mockReq = {
        query: { page: 'invalid', limit: 'invalid' },
        user: { id: 'admin', role: 'admin' }
      };
      
      const mockRes = {
        status: jest.fn().mockReturnThis(),
        json: jest.fn()
      };
      
      // Act
      await userController.getAllUsers(mockReq, mockRes);
      
      // Assert
      expect(mockRes.status).toHaveBeenCalledWith(400);
      expect(mockRes.json).toHaveBeenCalledWith({
        success: false,
        error: 'Parámetros de paginación inválidos',
        code: 'INVALID_PAGINATION'
      });
      
      // Verificar que el servicio no fue llamado
      expect(mockUserService.getAllUsers).not.toHaveBeenCalled();
    });
  });
  
  describe('createUser', () => {
    test('should create user successfully', async () => {
      // Arrange
      const mockUserData = {
        name: 'New User',
        email: 'newuser@test.com',
        password: 'password123'
      };
      
      const mockCreatedUser = {
        id: '123',
        ...mockUserData,
        createdAt: new Date(),
        updatedAt: new Date()
      };
      
      const mockReq = {
        body: mockUserData,
        user: { id: 'admin', role: 'admin' }
      };
      
      const mockRes = {
        status: jest.fn().mockReturnThis(),
        json: jest.fn()
      };
      
      mockUserService.createUser.mockResolvedValue(mockCreatedUser);
      
      // Act
      await userController.createUser(mockReq, mockRes);
      
      // Assert
      expect(mockUserService.createUser).toHaveBeenCalledWith(mockUserData);
      expect(mockRes.status).toHaveBeenCalledWith(201);
      expect(mockRes.json).toHaveBeenCalledWith({
        success: true,
        message: 'Usuario creado exitosamente',
        data: mockCreatedUser
      });
    });
    
    test('should handle validation errors', async () => {
      // Arrange
      const mockReq = {
        body: { name: '', email: 'invalid-email' },
        user: { id: 'admin', role: 'admin' }
      };
      
      const mockRes = {
        status: jest.fn().mockReturnThis(),
        json: jest.fn()
      };
      
      // Act
      await userController.createUser(mockReq, mockRes);
      
      // Assert
      expect(mockRes.status).toHaveBeenCalledWith(400);
      expect(mockRes.json).toHaveBeenCalledWith({
        success: false,
        error: 'Datos de usuario inválidos',
        code: 'VALIDATION_ERROR',
        details: expect.arrayContaining([
          expect.objectContaining({ field: 'name' }),
          expect.objectContaining({ field: 'email' })
        ])
      });
      
      // Verificar que el servicio no fue llamado
      expect(mockUserService.createUser).not.toHaveBeenCalled();
    });
  });
});
```

---

## 📚 Próximos Pasos

### **Después de completar los fundamentos de testing avanzado:**

1. ✅ **Configuración avanzada de Jest** implementada
2. ✅ **Mocking y stubbing avanzado** configurado
3. ✅ **Testing de código asíncrono** implementado
4. ✅ **Testing de controladores** con mocks

### **Próximo paso:**
- [Implementar testing de integración](02-integration-testing.md)

---

## 🔗 Recursos Adicionales

### **Documentación:**
- [Jest Advanced Configuration](https://jestjs.io/docs/configuration)
- [Jest Mocking](https://jestjs.io/docs/mock-functions)
- [Jest Async Testing](https://jestjs.io/docs/asynchronous)
- [Jest Best Practices](https://jestjs.io/docs/best-practices)

---

*Contenido del Módulo 5: Testing y Validación Avanzada*
*Archivo: 01-testing-fundamentals.md*
