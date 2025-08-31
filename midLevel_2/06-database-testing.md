# 🗄️ Testing de Base de Datos

## 🎯 Objetivo

Implementar testing completo de base de datos para APIs, incluyendo testing de modelos, queries, transacciones, fixtures y seeds con bases de datos en memoria.

---

## 🚀 Configuración de Testing de Base de Datos

### **¿Por qué testing de base de datos?**

✅ **Validación de modelos** - Verificar que los esquemas funcionan correctamente  
✅ **Testing de queries** - Asegurar que las consultas retornan resultados esperados  
✅ **Testing de transacciones** - Verificar integridad de datos complejos  
✅ **Testing de relaciones** - Validar que las referencias entre entidades funcionan  
✅ **Testing de performance** - Identificar queries lentos o ineficientes  

---

## 🔧 Setup de Base de Datos en Memoria

### **1. Configuración de MongoDB en Memoria**

```javascript
// tests/database/mongoMemorySetup.js
const mongoose = require('mongoose');
const { MongoMemoryServer } = require('mongodb-memory-server');
const path = require('path');

class MongoMemorySetup {
  constructor() {
    this.mongoServer = null;
    this.mongoUri = null;
    this.connection = null;
    this.models = new Map();
  }

  // Inicializar servidor MongoDB en memoria
  async initialize() {
    try {
      console.log('🚀 Inicializando MongoDB en memoria...');
      
      // Crear servidor MongoDB en memoria
      this.mongoServer = await MongoMemoryServer.create({
        instance: {
          dbName: 'test-db',
          port: 27017,
          ip: '127.0.0.1'
        },
        binary: {
          version: '6.0.4',
          downloadDir: path.join(process.cwd(), '.mongodb-binaries')
        },
        autoStart: true
      });

      // Obtener URI de conexión
      this.mongoUri = this.mongoServer.getUri();
      
      console.log(`✅ MongoDB en memoria iniciado en: ${this.mongoUri}`);
      
      return this.mongoUri;
    } catch (error) {
      console.error('❌ Error al inicializar MongoDB en memoria:', error);
      throw error;
    }
  }

  // Conectar a la base de datos
  async connect() {
    try {
      if (!this.mongoUri) {
        await this.initialize();
      }

      // Configurar opciones de conexión
      const options = {
        useNewUrlParser: true,
        useUnifiedTopology: true,
        maxPoolSize: 10,
        serverSelectionTimeoutMS: 5000,
        socketTimeoutMS: 45000,
        bufferCommands: false,
        bufferMaxEntries: 0,
        autoIndex: false, // Deshabilitar índices automáticos en testing
        maxIdleTimeMS: 30000
      };

      // Conectar Mongoose
      this.connection = await mongoose.connect(this.mongoUri, options);
      
      // Configurar eventos de conexión
      mongoose.connection.on('connected', () => {
        console.log('✅ Conectado a MongoDB en memoria');
      });

      mongoose.connection.on('error', (error) => {
        console.error('❌ Error de conexión MongoDB:', error);
      });

      mongoose.connection.on('disconnected', () => {
        console.log('⚠️ Desconectado de MongoDB en memoria');
      });

      console.log('✅ Conexión a MongoDB establecida');
      return this.connection;
    } catch (error) {
      console.error('❌ Error al conectar a MongoDB:', error);
      throw error;
    }
  }

  // Desconectar de la base de datos
  async disconnect() {
    try {
      if (this.connection) {
        await mongoose.disconnect();
        console.log('✅ Desconectado de MongoDB');
      }
      
      if (this.mongoServer) {
        await this.mongoServer.stop();
        console.log('✅ Servidor MongoDB en memoria detenido');
      }
    } catch (error) {
      console.error('❌ Error al desconectar:', error);
      throw error;
    }
  }

  // Limpiar todas las colecciones
  async clearDatabase() {
    try {
      if (!this.connection) {
        throw new Error('No hay conexión activa a la base de datos');
      }

      const collections = mongoose.connection.collections;
      
      for (const key in collections) {
        const collection = collections[key];
        await collection.deleteMany({});
        console.log(`🧹 Colección ${key} limpiada`);
      }
      
      console.log('✅ Base de datos limpiada completamente');
    } catch (error) {
      console.error('❌ Error al limpiar base de datos:', error);
      throw error;
    }
  }

  // Obtener estadísticas de la base de datos
  async getDatabaseStats() {
    try {
      if (!this.connection) {
        throw new Error('No hay conexión activa a la base de datos');
      }

      const stats = await mongoose.connection.db.stats();
      
      return {
        collections: stats.collections,
        dataSize: stats.dataSize,
        storageSize: stats.storageSize,
        indexes: stats.indexes,
        indexSize: stats.indexSize
      };
    } catch (error) {
      console.error('❌ Error al obtener estadísticas:', error);
      throw error;
    }
  }

  // Crear índices para testing
  async createIndexes() {
    try {
      if (!this.connection) {
        throw new Error('No hay conexión activa a la base de datos');
      }

      // Crear índices para usuarios
      await mongoose.connection.db.collection('users').createIndex(
        { email: 1 },
        { unique: true, background: true }
      );

      // Crear índices para productos
      await mongoose.connection.db.collection('products').createIndex(
        { sku: 1 },
        { unique: true, background: true }
      );

      await mongoose.connection.db.collection('products').createIndex(
        { category: 1, subcategory: 1 },
        { background: true }
      );

      // Crear índices para órdenes
      await mongoose.connection.db.collection('orders').createIndex(
        { customerId: 1, createdAt: -1 },
        { background: true }
      );

      console.log('✅ Índices creados para testing');
    } catch (error) {
      console.error('❌ Error al crear índices:', error);
      throw error;
    }
  }

  // Verificar integridad de la base de datos
  async checkDatabaseIntegrity() {
    try {
      if (!this.connection) {
        throw new Error('No hay conexión activa a la base de datos');
      }

      const integrityChecks = [];

      // Verificar que las colecciones existen
      const collections = await mongoose.connection.db.listCollections().toArray();
      integrityChecks.push({
        check: 'Collections exist',
        status: collections.length > 0,
        details: `Found ${collections.length} collections`
      });

      // Verificar que los índices están creados
      const userIndexes = await mongoose.connection.db.collection('users').indexes();
      const hasEmailIndex = userIndexes.some(index => 
        index.key && index.key.email === 1
      );
      
      integrityChecks.push({
        check: 'User email index',
        status: hasEmailIndex,
        details: hasEmailIndex ? 'Email index exists' : 'Email index missing'
      });

      // Verificar que no hay documentos duplicados
      const duplicateEmails = await mongoose.connection.db.collection('users')
        .aggregate([
          { $group: { _id: '$email', count: { $sum: 1 } } },
          { $match: { count: { $gt: 1 } } }
        ]).toArray();

      integrityChecks.push({
        check: 'No duplicate emails',
        status: duplicateEmails.length === 0,
        details: `Found ${duplicateEmails.length} duplicate emails`
      });

      return integrityChecks;
    } catch (error) {
      console.error('❌ Error al verificar integridad:', error);
      throw error;
    }
  }
}

module.exports = MongoMemorySetup;
```

### **2. Configuración de Fixtures y Seeds**

```javascript
// tests/database/fixtures/testData.js
const { ObjectId } = require('mongodb');

class TestDataFixtures {
  constructor() {
    this.users = this.generateUsers();
    this.products = this.generateProducts();
    this.orders = this.generateOrders();
    this.categories = this.generateCategories();
  }

  // Generar usuarios de prueba
  generateUsers() {
    return [
      {
        _id: new ObjectId(),
        name: 'Admin User',
        email: 'admin@test.com',
        password: '$2b$10$hashedpassword123',
        role: 'admin',
        isActive: true,
        createdAt: new Date('2024-01-01'),
        updatedAt: new Date('2024-01-01'),
        profile: {
          firstName: 'Admin',
          lastName: 'User',
          phone: '+1234567890',
          address: {
            street: '123 Admin St',
            city: 'Admin City',
            state: 'AS',
            postalCode: '12345',
            country: 'US'
          }
        },
        preferences: {
          newsletter: true,
          marketing: false,
          language: 'en',
          timezone: 'UTC'
        }
      },
      {
        _id: new ObjectId(),
        name: 'Regular User',
        email: 'user@test.com',
        password: '$2b$10$hashedpassword123',
        role: 'user',
        isActive: true,
        createdAt: new Date('2024-01-01'),
        updatedAt: new Date('2024-01-01'),
        profile: {
          firstName: 'Regular',
          lastName: 'User',
          phone: '+1234567891',
          address: {
            street: '456 User Ave',
            city: 'User City',
            state: 'US',
            postalCode: '54321',
            country: 'US'
          }
        },
        preferences: {
          newsletter: false,
          marketing: true,
          language: 'en',
          timezone: 'EST'
        }
      },
      {
        _id: new ObjectId(),
        name: 'Premium User',
        email: 'premium@test.com',
        password: '$2b$10$hashedpassword123',
        role: 'premium',
        isActive: true,
        createdAt: new Date('2024-01-01'),
        updatedAt: new Date('2024-01-01'),
        profile: {
          firstName: 'Premium',
          lastName: 'User',
          phone: '+1234567892',
          address: {
            street: '789 Premium Blvd',
            city: 'Premium City',
            state: 'PS',
            postalCode: '98765',
            country: 'US'
          }
        },
        preferences: {
          newsletter: true,
          marketing: true,
          language: 'en',
          timezone: 'PST'
        }
      }
    ];
  }

  // Generar productos de prueba
  generateProducts() {
    return [
      {
        _id: new ObjectId(),
        name: 'Test Smartphone',
        description: 'A high-quality smartphone for testing purposes',
        sku: 'PH-001',
        price: 599.99,
        salePrice: 549.99,
        category: 'electronics',
        subcategory: 'phones',
        brand: 'TestBrand',
        model: 'TestPhone X',
        stock: 50,
        lowStockThreshold: 10,
        reorderPoint: 5,
        weight: 0.2,
        dimensions: {
          length: 15,
          width: 7.5,
          height: 0.8
        },
        features: ['5G', '128GB Storage', 'Triple Camera'],
        tags: ['smartphone', '5G', 'camera', 'test'],
        images: [
          'https://example.com/phone1.jpg',
          'https://example.com/phone2.jpg'
        ],
        isActive: true,
        isFeatured: true,
        rating: 4.5,
        reviewCount: 25,
        createdAt: new Date('2024-01-01'),
        updatedAt: new Date('2024-01-01')
      },
      {
        _id: new ObjectId(),
        name: 'Test Laptop',
        description: 'A powerful laptop for testing purposes',
        sku: 'LP-001',
        price: 1299.99,
        salePrice: null,
        category: 'electronics',
        subcategory: 'laptops',
        brand: 'TestBrand',
        model: 'TestBook Pro',
        stock: 25,
        lowStockThreshold: 5,
        reorderPoint: 3,
        weight: 2.1,
        dimensions: {
          length: 35,
          width: 24,
          height: 1.8
        },
        features: ['Intel i7', '16GB RAM', '512GB SSD', '15.6" Display'],
        tags: ['laptop', 'intel', 'ram', 'ssd', 'test'],
        images: [
          'https://example.com/laptop1.jpg'
        ],
        isActive: true,
        isFeatured: false,
        rating: 4.8,
        reviewCount: 15,
        createdAt: new Date('2024-01-01'),
        updatedAt: new Date('2024-01-01')
      },
      {
        _id: new ObjectId(),
        name: 'Test Headphones',
        description: 'High-quality wireless headphones for testing',
        sku: 'HP-001',
        price: 199.99,
        salePrice: 179.99,
        category: 'electronics',
        subcategory: 'accessories',
        brand: 'TestBrand',
        model: 'TestSound Pro',
        stock: 100,
        lowStockThreshold: 20,
        reorderPoint: 10,
        weight: 0.3,
        dimensions: {
          length: 18,
          width: 16,
          height: 8
        },
        features: ['Bluetooth 5.0', 'Noise Cancelling', '30h Battery'],
        tags: ['headphones', 'bluetooth', 'wireless', 'test'],
        images: [
          'https://example.com/headphones1.jpg',
          'https://example.com/headphones2.jpg'
        ],
        isActive: true,
        isFeatured: true,
        rating: 4.3,
        reviewCount: 42,
        createdAt: new Date('2024-01-01'),
        updatedAt: new Date('2024-01-01')
      }
    ];
  }

  // Generar categorías de prueba
  generateCategories() {
    return [
      {
        _id: new ObjectId(),
        name: 'Electronics',
        slug: 'electronics',
        description: 'Electronic devices and accessories',
        parentId: null,
        level: 1,
        path: ['electronics'],
        isActive: true,
        sortOrder: 1,
        image: 'https://example.com/electronics.jpg',
        createdAt: new Date('2024-01-01'),
        updatedAt: new Date('2024-01-01')
      },
      {
        _id: new ObjectId(),
        name: 'Phones',
        slug: 'phones',
        description: 'Smartphones and mobile devices',
        parentId: 'electronics', // Referencia a la categoría padre
        level: 2,
        path: ['electronics', 'phones'],
        isActive: true,
        sortOrder: 1,
        image: 'https://example.com/phones.jpg',
        createdAt: new Date('2024-01-01'),
        updatedAt: new Date('2024-01-01')
      },
      {
        _id: new ObjectId(),
        name: 'Laptops',
        slug: 'laptops',
        description: 'Portable computers and notebooks',
        parentId: 'electronics',
        level: 2,
        path: ['electronics', 'laptops'],
        isActive: true,
        sortOrder: 2,
        image: 'https://example.com/laptops.jpg',
        createdAt: new Date('2024-01-01'),
        updatedAt: new Date('2024-01-01')
      }
    ];
  }

  // Generar órdenes de prueba
  generateOrders() {
    return [
      {
        _id: new ObjectId(),
        orderNumber: 'ORD-001',
        customerId: this.users[1]._id, // Referencia al usuario regular
        status: 'completed',
        items: [
          {
            productId: this.products[0]._id, // Referencia al smartphone
            quantity: 1,
            unitPrice: 549.99,
            totalPrice: 549.99,
            discount: 0.08,
            finalPrice: 505.99
          }
        ],
        subtotal: 549.99,
        tax: 44.00,
        shipping: 15.99,
        total: 609.98,
        payment: {
          method: 'credit_card',
          status: 'completed',
          transactionId: 'txn_123456789',
          last4: '1234'
        },
        shipping: {
          address: {
            street: '456 User Ave',
            city: 'User City',
            state: 'US',
            postalCode: '54321',
            country: 'US'
          },
          method: 'standard',
          trackingNumber: 'TRK123456789',
          estimatedDelivery: new Date('2024-01-05')
        },
        notes: 'Please deliver during business hours',
        createdAt: new Date('2024-01-01'),
        updatedAt: new Date('2024-01-01')
      },
      {
        _id: new ObjectId(),
        orderNumber: 'ORD-002',
        customerId: this.users[2]._id, // Referencia al usuario premium
        status: 'processing',
        items: [
          {
            productId: this.products[1]._id, // Referencia al laptop
            quantity: 1,
            unitPrice: 1299.99,
            totalPrice: 1299.99,
            discount: 0,
            finalPrice: 1299.99
          },
          {
            productId: this.products[2]._id, // Referencia a los headphones
            quantity: 2,
            unitPrice: 179.99,
            totalPrice: 359.98,
            discount: 0.1,
            finalPrice: 323.98
          }
        ],
        subtotal: 1659.97,
        tax: 132.80,
        shipping: 25.99,
        total: 1818.76,
        payment: {
          method: 'paypal',
          status: 'pending',
          transactionId: null,
          last4: null
        },
        shipping: {
          address: {
            street: '789 Premium Blvd',
            city: 'Premium City',
            state: 'PS',
            postalCode: '98765',
            country: 'US'
          },
          method: 'express',
          trackingNumber: null,
          estimatedDelivery: new Date('2024-01-03')
        },
        notes: 'Premium customer - priority shipping',
        createdAt: new Date('2024-01-02'),
        updatedAt: new Date('2024-01-02')
      }
    ];
  }

  // Obtener todos los datos de prueba
  getAllTestData() {
    return {
      users: this.users,
      products: this.products,
      categories: this.categories,
      orders: this.orders
    };
  }

  // Obtener datos específicos por tipo
  getTestDataByType(type) {
    switch (type) {
      case 'users':
        return this.users;
      case 'products':
        return this.products;
      case 'categories':
        return this.categories;
      case 'orders':
        return this.orders;
      default:
        return this.getAllTestData();
    }
  }

  // Obtener datos relacionados
  getRelatedData(entityId, entityType) {
    switch (entityType) {
      case 'user':
        return {
          orders: this.orders.filter(order => 
            order.customerId.toString() === entityId.toString()
          )
        };
      case 'product':
        return {
          orders: this.orders.filter(order =>
            order.items.some(item => 
              item.productId.toString() === entityId.toString()
            )
          )
        };
      case 'category':
        return {
          products: this.products.filter(product =>
            product.category === entityId
          )
        };
      default:
        return {};
    }
  }
}

module.exports = TestDataFixtures;
```

---

## 🧪 Testing de Modelos de Base de Datos

### **1. Testing de Esquemas y Validaciones**

```javascript
// tests/database/models/userModel.test.js
const mongoose = require('mongoose');
const User = require('../../../src/models/User');
const TestDataFixtures = require('../fixtures/testData');

describe('User Model Testing', () => {
  let testData;

  beforeAll(() => {
    testData = new TestDataFixtures();
  });

  describe('Schema Validation', () => {
    test('should create user with valid data', async () => {
      const validUserData = testData.users[0];
      
      const user = new User(validUserData);
      const savedUser = await user.save();
      
      expect(savedUser._id).toBeDefined();
      expect(savedUser.name).toBe(validUserData.name);
      expect(savedUser.email).toBe(validUserData.email);
      expect(savedUser.role).toBe(validUserData.role);
      expect(savedUser.isActive).toBe(validUserData.isActive);
      expect(savedUser.createdAt).toBeDefined();
      expect(savedUser.updatedAt).toBeDefined();
    });

    test('should fail with missing required fields', async () => {
      const invalidUserData = {
        name: 'Test User'
        // email y password faltan
      };
      
      const user = new User(invalidUserData);
      
      try {
        await user.save();
        fail('Should have failed validation');
      } catch (error) {
        expect(error.name).toBe('ValidationError');
        expect(error.errors.email).toBeDefined();
        expect(error.errors.password).toBeDefined();
      }
    });

    test('should fail with invalid email format', async () => {
      const invalidUserData = {
        name: 'Test User',
        email: 'invalid-email',
        password: 'password123'
      };
      
      const user = new User(invalidUserData);
      
      try {
        await user.save();
        fail('Should have failed validation');
      } catch (error) {
        expect(error.name).toBe('ValidationError');
        expect(error.errors.email).toBeDefined();
      }
    });

    test('should fail with weak password', async () => {
      const invalidUserData = {
        name: 'Test User',
        email: 'test@example.com',
        password: '123' // Contraseña muy débil
      };
      
      const user = new User(invalidUserData);
      
      try {
        await user.save();
        fail('Should have failed validation');
      } catch (error) {
        expect(error.name).toBe('ValidationError');
        expect(error.errors.password).toBeDefined();
      }
    });

    test('should fail with invalid role', async () => {
      const invalidUserData = {
        name: 'Test User',
        email: 'test@example.com',
        password: 'password123',
        role: 'invalid_role'
      };
      
      const user = new User(invalidUserData);
      
      try {
        await user.save();
        fail('Should have failed validation');
      } catch (error) {
        expect(error.name).toBe('ValidationError');
        expect(error.errors.role).toBeDefined();
      }
    });
  });

  describe('Schema Methods', () => {
    test('should hash password before saving', async () => {
      const userData = {
        name: 'Test User',
        email: 'test@example.com',
        password: 'password123',
        role: 'user'
      };
      
      const user = new User(userData);
      const savedUser = await user.save();
      
      expect(savedUser.password).not.toBe(userData.password);
      expect(savedUser.password).toMatch(/^\$2[aby]\$\d{1,2}\$[./A-Za-z0-9]{53}$/);
    });

    test('should compare password correctly', async () => {
      const userData = {
        name: 'Test User',
        email: 'test@example.com',
        password: 'password123',
        role: 'user'
      };
      
      const user = new User(userData);
      const savedUser = await user.save();
      
      const isMatch = await savedUser.comparePassword('password123');
      expect(isMatch).toBe(true);
      
      const isNotMatch = await savedUser.comparePassword('wrongpassword');
      expect(isNotMatch).toBe(false);
    });

    test('should generate full name correctly', async () => {
      const userData = {
        name: 'Test User',
        email: 'test@example.com',
        password: 'password123',
        role: 'user',
        profile: {
          firstName: 'John',
          lastName: 'Doe'
        }
      };
      
      const user = new User(userData);
      const fullName = user.getFullName();
      
      expect(fullName).toBe('John Doe');
    });

    test('should check if user is admin', async () => {
      const adminUser = new User(testData.users[0]); // admin user
      const regularUser = new User(testData.users[1]); // regular user
      
      expect(adminUser.isAdmin()).toBe(true);
      expect(regularUser.isAdmin()).toBe(false);
    });
  });

  describe('Schema Indexes', () => {
    test('should have unique email index', async () => {
      const user1 = new User(testData.users[0]);
      await user1.save();
      
      const user2 = new User({
        ...testData.users[1],
        email: testData.users[0].email // Email duplicado
      });
      
      try {
        await user2.save();
        fail('Should have failed unique constraint');
      } catch (error) {
        expect(error.code).toBe(11000); // MongoDB duplicate key error
      }
    });

    test('should have index on role field', async () => {
      const indexes = await User.collection.indexes();
      const roleIndex = indexes.find(index => 
        index.key && index.key.role === 1
      );
      
      expect(roleIndex).toBeDefined();
    });
  });

  describe('Schema Hooks', () => {
    test('should update updatedAt on save', async () => {
      const user = new User(testData.users[0]);
      const savedUser = await user.save();
      
      const originalUpdatedAt = savedUser.updatedAt;
      
      // Esperar un poco para asegurar diferencia de tiempo
      await new Promise(resolve => setTimeout(resolve, 100));
      
      savedUser.name = 'Updated Name';
      const updatedUser = await savedUser.save();
      
      expect(updatedUser.updatedAt.getTime()).toBeGreaterThan(originalUpdatedAt.getTime());
    });

    test('should hash password on update', async () => {
      const user = new User(testData.users[0]);
      const savedUser = await user.save();
      
      const originalPassword = savedUser.password;
      
      savedUser.password = 'newpassword123';
      const updatedUser = await savedUser.save();
      
      expect(updatedUser.password).not.toBe(originalPassword);
      expect(updatedUser.password).not.toBe('newpassword123');
    });
  });
});
```

---

## 🔍 Testing de Queries y Operaciones

### **1. Testing de Consultas Complejas**

```javascript
// tests/database/queries/userQueries.test.js
const mongoose = require('mongoose');
const User = require('../../../src/models/User');
const TestDataFixtures = require('../fixtures/testData');
const MongoMemorySetup = require('../mongoMemorySetup');

describe('User Queries Testing', () => {
  let mongoSetup;
  let testData;

  beforeAll(async () => {
    mongoSetup = new MongoMemorySetup();
    await mongoSetup.connect();
    
    testData = new TestDataFixtures();
  });

  afterAll(async () => {
    await mongoSetup.disconnect();
  });

  beforeEach(async () => {
    await mongoSetup.clearDatabase();
  });

  describe('Basic CRUD Operations', () => {
    beforeEach(async () => {
      // Insertar datos de prueba
      await User.insertMany(testData.users);
    });

    test('should find all users', async () => {
      const users = await User.find({});
      
      expect(users).toHaveLength(3);
      expect(users[0].name).toBeDefined();
      expect(users[0].email).toBeDefined();
    });

    test('should find user by email', async () => {
      const user = await User.findOne({ email: 'admin@test.com' });
      
      expect(user).toBeDefined();
      expect(user.name).toBe('Admin User');
      expect(user.role).toBe('admin');
    });

    test('should find users by role', async () => {
      const adminUsers = await User.find({ role: 'admin' });
      const regularUsers = await User.find({ role: 'user' });
      
      expect(adminUsers).toHaveLength(1);
      expect(regularUsers).toHaveLength(1);
      expect(adminUsers[0].role).toBe('admin');
      expect(regularUsers[0].role).toBe('user');
    });

    test('should update user', async () => {
      const user = await User.findOne({ email: 'user@test.com' });
      user.name = 'Updated User Name';
      
      const updatedUser = await user.save();
      
      expect(updatedUser.name).toBe('Updated User Name');
      expect(updatedUser.updatedAt.getTime()).toBeGreaterThan(user.createdAt.getTime());
    });

    test('should delete user', async () => {
      const user = await User.findOne({ email: 'user@test.com' });
      await User.findByIdAndDelete(user._id);
      
      const deletedUser = await User.findById(user._id);
      expect(deletedUser).toBeNull();
    });
  });

  describe('Advanced Queries', () => {
    beforeEach(async () => {
      await User.insertMany(testData.users);
    });

    test('should find users with pagination', async () => {
      const page = 1;
      const limit = 2;
      const skip = (page - 1) * limit;
      
      const users = await User.find({})
        .skip(skip)
        .limit(limit)
        .sort({ createdAt: 1 });
      
      expect(users).toHaveLength(2);
      expect(users[0]._id).toBeDefined();
      expect(users[1]._id).toBeDefined();
    });

    test('should find users with complex filtering', async () => {
      const users = await User.find({
        role: { $in: ['user', 'premium'] },
        'profile.address.country': 'US',
        isActive: true,
        createdAt: { $gte: new Date('2024-01-01') }
      });
      
      expect(users).toHaveLength(2);
      expect(users.every(user => 
        ['user', 'premium'].includes(user.role)
      )).toBe(true);
      expect(users.every(user => 
        user.profile.address.country === 'US'
      )).toBe(true);
    });

    test('should find users with text search', async () => {
      const searchTerm = 'User';
      
      const users = await User.find({
        $or: [
          { name: { $regex: searchTerm, $options: 'i' } },
          { 'profile.firstName': { $regex: searchTerm, $options: 'i' } },
          { 'profile.lastName': { $regex: searchTerm, $options: 'i' } }
        ]
      });
      
      expect(users.length).toBeGreaterThan(0);
      expect(users.every(user => 
        user.name.includes('User') || 
        user.profile.firstName.includes('User') || 
        user.profile.lastName.includes('User')
      )).toBe(true);
    });

    test('should find users with aggregation', async () => {
      const userStats = await User.aggregate([
        {
          $group: {
            _id: '$role',
            count: { $sum: 1 },
            avgRating: { $avg: '$rating' },
            totalUsers: { $sum: 1 }
          }
        },
        {
          $sort: { count: -1 }
        }
      ]);
      
      expect(userStats).toBeDefined();
      expect(userStats.length).toBeGreaterThan(0);
      
      const adminStats = userStats.find(stat => stat._id === 'admin');
      expect(adminStats.count).toBe(1);
    });

    test('should find users with population', async () => {
      // Asumiendo que hay referencias a órdenes
      const usersWithOrders = await User.find({})
        .populate('orders')
        .exec();
      
      expect(usersWithOrders).toBeDefined();
      expect(usersWithOrders[0].orders).toBeDefined();
    });
  });

  describe('Performance Queries', () => {
    beforeEach(async () => {
      // Crear muchos usuarios para testing de performance
      const manyUsers = [];
      for (let i = 0; i < 100; i++) {
        manyUsers.push({
          name: `User ${i}`,
          email: `user${i}@test.com`,
          password: 'password123',
          role: i % 3 === 0 ? 'admin' : i % 3 === 1 ? 'user' : 'premium',
          isActive: true,
          profile: {
            firstName: `First${i}`,
            lastName: `Last${i}`,
            phone: `+1234567${i.toString().padStart(3, '0')}`,
            address: {
              street: `${i} Test St`,
              city: 'Test City',
              state: 'TS',
              postalCode: '12345',
              country: 'US'
            }
          }
        });
      }
      
      await User.insertMany(manyUsers);
    });

    test('should handle large result sets efficiently', async () => {
      const startTime = Date.now();
      
      const users = await User.find({})
        .select('name email role')
        .lean()
        .exec();
      
      const endTime = Date.now();
      const queryTime = endTime - startTime;
      
      expect(users).toHaveLength(100);
      expect(queryTime).toBeLessThan(1000); // Debería completarse en menos de 1 segundo
    });

    test('should use indexes efficiently', async () => {
      const startTime = Date.now();
      
      const adminUsers = await User.find({ role: 'admin' })
        .select('name email')
        .lean()
        .exec();
      
      const endTime = Date.now();
      const queryTime = endTime - startTime;
      
      expect(adminUsers.length).toBeGreaterThan(0);
      expect(queryTime).toBeLessThan(100); // Con índice debería ser muy rápido
    });

    test('should handle complex aggregations efficiently', async () => {
      const startTime = Date.now();
      
      const roleStats = await User.aggregate([
        { $match: { isActive: true } },
        {
          $group: {
            _id: '$role',
            count: { $sum: 1 },
            uniqueCities: { $addToSet: '$profile.address.city' }
          }
        },
        {
          $project: {
            role: '$_id',
            count: 1,
            cityCount: { $size: '$uniqueCities' }
          }
        }
      ]);
      
      const endTime = Date.now();
      const queryTime = endTime - startTime;
      
      expect(roleStats).toBeDefined();
      expect(queryTime).toBeLessThan(500); // Debería ser eficiente
    });
  });
});
```

---

## 📚 Próximos Pasos

### **Después de completar el testing de base de datos:**

1. ✅ **Configuración de MongoDB en memoria** implementada
2. ✅ **Fixtures y seeds de prueba** implementados
3. ✅ **Testing de modelos** implementado
4. ✅ **Testing de queries** implementado

### **Próximo paso:**
- [Implementar testing de middleware](07-middleware-testing.md)

---

## 🔗 Recursos Adicionales

### **Documentación:**
- [MongoDB Memory Server](https://github.com/nodkz/mongodb-memory-server)
- [Mongoose Testing](https://mongoosejs.com/docs/jest.html)
- [Jest MongoDB](https://github.com/shelfio/jest-mongodb)
- [MongoDB Testing Best Practices](https://docs.mongodb.com/manual/core/testing/)

---

*Contenido del Módulo 5: Testing y Validación Avanzada*
*Archivo: 06-database-testing.md*
