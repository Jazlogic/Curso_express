# 🏗️ Modelos y ORMs

## 🎯 Objetivo

Aprender a crear modelos de datos robustos usando Mongoose (ODM para MongoDB) y Sequelize (ORM para PostgreSQL), incluyendo esquemas, validaciones, relaciones y operaciones CRUD.

---

## 🔍 ¿Qué son los ORMs y ODMs?

### **ORM (Object-Relational Mapping)**
Un ORM es una técnica de programación que permite convertir datos entre sistemas de tipos incompatibles en lenguajes de programación orientados a objetos.

**Ventajas:**
- ✅ **Abstracción de la base de datos** - No escribir SQL directamente
- ✅ **Manejo de tipos** - Conversión automática de tipos
- ✅ **Validaciones** - Reglas de negocio a nivel de modelo
- ✅ **Relaciones** - Manejo automático de joins y referencias
- ✅ **Migraciones** - Control de versiones de esquemas

### **ODM (Object-Document Mapping)**
Un ODM es similar a un ORM pero diseñado específicamente para bases de datos de documentos como MongoDB.

**Ventajas:**
- ✅ **Mapeo directo** - Objetos JavaScript a documentos JSON
- ✅ **Flexibilidad** - Esquemas dinámicos y flexibles
- ✅ **Performance** - Optimizado para operaciones de documentos
- ✅ **Validación** - Esquemas con reglas de validación
- ✅ **Middleware** - Hooks antes/después de operaciones

---

## 🗄️ Mongoose - ODM para MongoDB

### **¿Qué es Mongoose?**

Mongoose es una biblioteca de modelado de objetos para MongoDB y Node.js que proporciona:

- **Esquemas** - Definición de estructura de documentos
- **Modelos** - Constructores para crear documentos
- **Validaciones** - Reglas de validación incorporadas
- **Middleware** - Hooks para operaciones
- **Tipos** - Tipos de datos específicos de MongoDB

### **Instalación y Configuración**

```bash
npm install mongoose
```

```javascript
// src/config/mongoose.js
const mongoose = require('mongoose');

// Configurar Mongoose
mongoose.set('debug', process.env.NODE_ENV === 'development');
mongoose.set('strictQuery', false);

// Configurar plugins globales
mongoose.plugin(require('./plugins/timestamp'));
mongoose.plugin(require('./plugins/softDelete'));

module.exports = mongoose;
```

---

## 📋 Esquemas de Mongoose

### **1. Esquema Básico de Usuario**

```javascript
// src/models/schemas/userSchema.js
const mongoose = require('mongoose');
const bcrypt = require('bcrypt');

const userSchema = new mongoose.Schema({
  // Información básica
  firstName: {
    type: String,
    required: [true, 'El nombre es requerido'],
    trim: true,
    minlength: [2, 'El nombre debe tener al menos 2 caracteres'],
    maxlength: [50, 'El nombre no puede exceder 50 caracteres'],
    match: [/^[a-zA-ZáéíóúÁÉÍÓÚñÑ\s]+$/, 'El nombre solo puede contener letras y espacios']
  },
  
  lastName: {
    type: String,
    required: [true, 'El apellido es requerido'],
    trim: true,
    minlength: [2, 'El apellido debe tener al menos 2 caracteres'],
    maxlength: [50, 'El apellido no puede exceder 50 caracteres'],
    match: [/^[a-zA-ZáéíóúÁÉÍÓÚñÑ\s]+$/, 'El apellido solo puede contener letras y espacios']
  },
  
  email: {
    type: String,
    required: [true, 'El email es requerido'],
    unique: true,
    lowercase: true,
    trim: true,
    match: [/^\w+([.-]?\w+)*@\w+([.-]?\w+)*(\.\w{2,3})+$/, 'Formato de email inválido'],
    index: true // Crear índice para búsquedas rápidas
  },
  
  password: {
    type: String,
    required: [true, 'La contraseña es requerida'],
    minlength: [8, 'La contraseña debe tener al menos 8 caracteres'],
    maxlength: [128, 'La contraseña no puede exceder 128 caracteres'],
    select: false // No incluir en consultas por defecto
  },
  
  // Información de perfil
  avatar: {
    type: String,
    default: 'default-avatar.jpg'
  },
  
  bio: {
    type: String,
    maxlength: [500, 'La biografía no puede exceder 500 caracteres']
  },
  
  // Información de contacto
  phone: {
    type: String,
    match: [/^(\+?1)?[-.\s]?\(?([0-9]{3})\)?[-.\s]?([0-9]{3})[-.\s]?([0-9]{4})$/, 'Formato de teléfono inválido']
  },
  
  // Información de ubicación
  address: {
    street: String,
    city: String,
    state: String,
    zipCode: String,
    country: {
      type: String,
      default: 'Estados Unidos'
    }
  },
  
  // Configuración de cuenta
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
  
  // Preferencias
  preferences: {
    language: {
      type: String,
      enum: ['es', 'en', 'fr'],
      default: 'es'
    },
    timezone: {
      type: String,
      default: 'America/New_York'
    },
    notifications: {
      email: { type: Boolean, default: true },
      sms: { type: Boolean, default: false },
      push: { type: Boolean, default: true }
    }
  },
  
  // Métricas
  loginCount: {
    type: Number,
    default: 0
  },
  
  lastLogin: {
    type: Date
  }
}, {
  // Opciones del esquema
  timestamps: true, // Agregar createdAt y updatedAt automáticamente
  toJSON: { virtuals: true }, // Incluir campos virtuales en JSON
  toObject: { virtuals: true }
});

// Índices compuestos para consultas eficientes
userSchema.index({ email: 1, role: 1 });
userSchema.index({ 'address.city': 1, 'address.state': 1 });
userSchema.index({ createdAt: -1 }); // Índice descendente para ordenamiento

// Campos virtuales
userSchema.virtual('fullName').get(function() {
  return `${this.firstName} ${this.lastName}`;
});

userSchema.virtual('age').get(function() {
  if (!this.birthDate) return null;
  const today = new Date();
  const birthDate = new Date(this.birthDate);
  let age = today.getFullYear() - birthDate.getFullYear();
  const monthDiff = today.getMonth() - birthDate.getMonth();
  
  if (monthDiff < 0 || (monthDiff === 0 && today.getDate() < birthDate.getDate())) {
    age--;
  }
  
  return age;
});

// Métodos de instancia
userSchema.methods.comparePassword = async function(candidatePassword) {
  return await bcrypt.compare(candidatePassword, this.password);
};

userSchema.methods.incrementLoginCount = function() {
  this.loginCount += 1;
  this.lastLogin = new Date();
  return this.save();
};

userSchema.methods.getPublicProfile = function() {
  const userObject = this.toObject();
  delete userObject.password;
  delete userObject.__v;
  return userObject;
};

// Métodos estáticos
userSchema.statics.findByEmail = function(email) {
  return this.findOne({ email: email.toLowerCase() });
};

userSchema.statics.findActiveUsers = function() {
  return this.find({ isActive: true });
};

userSchema.statics.findByRole = function(role) {
  return this.find({ role, isActive: true });
};

// Middleware (hooks)
userSchema.pre('save', async function(next) {
  // Solo hashear la contraseña si ha sido modificada
  if (!this.isModified('password')) return next();
  
  try {
    // Generar salt y hashear contraseña
    const salt = await bcrypt.genSalt(12);
    this.password = await bcrypt.hash(this.password, salt);
    next();
  } catch (error) {
    next(error);
  }
});

userSchema.pre('save', function(next) {
  // Normalizar email antes de guardar
  if (this.isModified('email')) {
    this.email = this.email.toLowerCase().trim();
  }
  next();
});

userSchema.post('save', function(doc) {
  console.log(`Usuario guardado: ${doc.email}`);
});

// Validaciones personalizadas
userSchema.path('email').validate(async function(value) {
  if (!value) return false;
  
  // Verificar que el email sea único
  const User = this.constructor;
  const existingUser = await User.findOne({ email: value, _id: { $ne: this._id } });
  
  if (existingUser) {
    throw new Error('El email ya está registrado');
  }
  
  return true;
}, 'El email ya está registrado');

module.exports = userSchema;
```

### **2. Esquema de Producto**

```javascript
// src/models/schemas/productSchema.js
const mongoose = require('mongoose');

const productSchema = new mongoose.Schema({
  name: {
    type: String,
    required: [true, 'El nombre del producto es requerido'],
    trim: true,
    minlength: [3, 'El nombre debe tener al menos 3 caracteres'],
    maxlength: [100, 'El nombre no puede exceder 100 caracteres'],
    index: 'text' // Índice de texto para búsquedas
  },
  
  description: {
    type: String,
    required: [true, 'La descripción es requerida'],
    minlength: [10, 'La descripción debe tener al menos 10 caracteres'],
    maxlength: [1000, 'La descripción no puede exceder 1000 caracteres']
  },
  
  price: {
    type: Number,
    required: [true, 'El precio es requerido'],
    min: [0, 'El precio no puede ser negativo'],
    max: [1000000, 'El precio no puede exceder $1,000,000']
  },
  
  comparePrice: {
    type: Number,
    min: [0, 'El precio de comparación no puede ser negativo']
  },
  
  cost: {
    type: Number,
    min: [0, 'El costo no puede ser negativo']
  },
  
  sku: {
    type: String,
    unique: true,
    sparse: true, // Permite valores null/undefined únicos
    uppercase: true,
    trim: true
  },
  
  barcode: {
    type: String,
    unique: true,
    sparse: true
  },
  
  category: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'Category',
    required: [true, 'La categoría es requerida']
  },
  
  brand: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'Brand'
  },
  
  tags: [{
    type: String,
    trim: true,
    lowercase: true
  }],
  
  images: [{
    url: {
      type: String,
      required: true
    },
    alt: String,
    isPrimary: {
      type: Boolean,
      default: false
    }
  }],
  
  variants: [{
    name: String,
    value: String,
    priceModifier: {
      type: Number,
      default: 0
    },
    stock: {
      type: Number,
      default: 0
    }
  }],
  
  stock: {
    type: Number,
    required: [true, 'El stock es requerido'],
    min: [0, 'El stock no puede ser negativo'],
    default: 0
  },
  
  lowStockThreshold: {
    type: Number,
    default: 10
  },
  
  weight: {
    value: {
      type: Number,
      min: [0, 'El peso no puede ser negativo']
    },
    unit: {
      type: String,
      enum: ['g', 'kg', 'lb', 'oz'],
      default: 'g'
    }
  },
  
  dimensions: {
    length: Number,
    width: Number,
    height: Number,
    unit: {
      type: String,
      enum: ['cm', 'in'],
      default: 'cm'
    }
  },
  
  // Configuración de ventas
  isActive: {
    type: Boolean,
    default: true
  },
  
  isFeatured: {
    type: Boolean,
    default: false
  },
  
  allowBackorders: {
    type: Boolean,
    default: false
  },
  
  // Métricas
  viewCount: {
    type: Number,
    default: 0
  },
  
  purchaseCount: {
    type: Number,
    default: 0
  },
  
  rating: {
    average: {
      type: Number,
      default: 0,
      min: 0,
      max: 5
    },
    count: {
      type: Number,
      default: 0
    }
  }
}, {
  timestamps: true,
  toJSON: { virtuals: true },
  toObject: { virtuals: true }
});

// Índices para consultas eficientes
productSchema.index({ name: 'text', description: 'text' });
productSchema.index({ category: 1, isActive: 1 });
productSchema.index({ price: 1 });
productSchema.index({ 'rating.average': -1 });
productSchema.index({ createdAt: -1 });

// Campos virtuales
productSchema.virtual('isOnSale').get(function() {
  return this.comparePrice && this.comparePrice > this.price;
});

productSchema.virtual('discountPercentage').get(function() {
  if (!this.isOnSale) return 0;
  return Math.round(((this.comparePrice - this.price) / this.comparePrice) * 100);
});

productSchema.virtual('isLowStock').get(function() {
  return this.stock <= this.lowStockThreshold;
});

productSchema.virtual('isOutOfStock').get(function() {
  return this.stock === 0;
});

// Métodos de instancia
productSchema.methods.incrementViewCount = function() {
  this.viewCount += 1;
  return this.save();
};

productSchema.methods.updateRating = function(newRating) {
  const totalRating = this.rating.average * this.rating.count + newRating;
  this.rating.count += 1;
  this.rating.average = totalRating / this.rating.count;
  return this.save();
};

productSchema.methods.decreaseStock = function(quantity) {
  if (this.stock < quantity && !this.allowBackorders) {
    throw new Error('Stock insuficiente');
  }
  this.stock = Math.max(0, this.stock - quantity);
  return this.save();
};

// Métodos estáticos
productSchema.statics.findByCategory = function(categoryId) {
  return this.find({ category: categoryId, isActive: true });
};

productSchema.statics.findOnSale = function() {
  return this.find({ 
    comparePrice: { $exists: true, $gt: 0 },
    isActive: true 
  });
};

productSchema.statics.findLowStock = function() {
  return this.find({
    $expr: { $lte: ['$stock', '$lowStockThreshold'] },
    isActive: true
  });
};

// Middleware
productSchema.pre('save', function(next) {
  // Generar SKU automáticamente si no existe
  if (!this.sku) {
    this.sku = `SKU-${Date.now()}-${Math.random().toString(36).substr(2, 9)}`;
  }
  
  // Asegurar que solo una imagen sea primaria
  if (this.images && this.images.length > 0) {
    const primaryImages = this.images.filter(img => img.isPrimary);
    if (primaryImages.length > 1) {
      // Marcar solo la primera como primaria
      this.images.forEach((img, index) => {
        img.isPrimary = index === 0;
      });
    }
  }
  
  next();
});

productSchema.post('save', function(doc) {
  console.log(`Producto guardado: ${doc.name}`);
});

module.exports = productSchema;
```

---

## 🗄️ Sequelize - ORM para PostgreSQL

### **¿Qué es Sequelize?**

Sequelize es un ORM moderno para Node.js que soporta múltiples bases de datos relacionales, incluyendo PostgreSQL, MySQL, SQLite y Microsoft SQL Server.

### **Instalación y Configuración**

```bash
npm install sequelize pg pg-hstore
```

```javascript
// src/config/sequelize.js
const { Sequelize } = require('sequelize');

const sequelize = new Sequelize(
  process.env.DB_NAME,
  process.env.DB_USER,
  process.env.DB_PASSWORD,
  {
    host: process.env.DB_HOST,
    port: process.env.DB_PORT || 5432,
    dialect: 'postgres',
    logging: process.env.NODE_ENV === 'development' ? console.log : false,
    
    // Configuración de pool
    pool: {
      max: 20,
      min: 5,
      acquire: 30000,
      idle: 10000
    },
    
    // Configuración de timeouts
    timeout: 60000,
    
    // Configuración de SSL
    dialectOptions: {
      ssl: process.env.NODE_ENV === 'production' ? {
        require: true,
        rejectUnauthorized: false
      } : false
    }
  }
);

module.exports = sequelize;
```

### **1. Modelo de Usuario con Sequelize**

```javascript
// src/models/User.js
const { DataTypes, Model } = require('sequelize');
const bcrypt = require('bcrypt');
const sequelize = require('../config/sequelize');

class User extends Model {
  // Métodos de instancia
  async comparePassword(candidatePassword) {
    return await bcrypt.compare(candidatePassword, this.password);
  }
  
  incrementLoginCount() {
    this.loginCount += 1;
    this.lastLogin = new Date();
    return this.save();
  }
  
  getPublicProfile() {
    const userData = this.toJSON();
    delete userData.password;
    return userData;
  }
}

User.init({
  id: {
    type: DataTypes.UUID,
    defaultValue: DataTypes.UUIDV4,
    primaryKey: true
  },
  
  firstName: {
    type: DataTypes.STRING(50),
    allowNull: false,
    validate: {
      len: [2, 50],
      is: /^[a-zA-ZáéíóúÁÉÍÓÚñÑ\s]+$/
    }
  },
  
  lastName: {
    type: DataTypes.STRING(50),
    allowNull: false,
    validate: {
      len: [2, 50],
      is: /^[a-zA-ZáéíóúÁÉÍÓÚñÑ\s]+$/
    }
  },
  
  email: {
    type: DataTypes.STRING(255),
    allowNull: false,
    unique: true,
    validate: {
      isEmail: true
    }
  },
  
  password: {
    type: DataTypes.STRING(128),
    allowNull: false,
    validate: {
      len: [8, 128]
    }
  },
  
  avatar: {
    type: DataTypes.STRING(255),
    defaultValue: 'default-avatar.jpg'
  },
  
  bio: {
    type: DataTypes.TEXT,
    validate: {
      len: [0, 500]
    }
  },
  
  phone: {
    type: DataTypes.STRING(20),
    validate: {
      is: /^(\+?1)?[-.\s]?\(?([0-9]{3})\)?[-.\s]?([0-9]{3})[-.\s]?([0-9]{4})$/
    }
  },
  
  role: {
    type: DataTypes.ENUM('user', 'admin', 'moderator'),
    defaultValue: 'user'
  },
  
  isActive: {
    type: DataTypes.BOOLEAN,
    defaultValue: true
  },
  
  isVerified: {
    type: DataTypes.BOOLEAN,
    defaultValue: false
  },
  
  preferences: {
    type: DataTypes.JSONB,
    defaultValue: {
      language: 'es',
      timezone: 'America/New_York',
      notifications: {
        email: true,
        sms: false,
        push: true
      }
    }
  },
  
  loginCount: {
    type: DataTypes.INTEGER,
    defaultValue: 0
  },
  
  lastLogin: {
    type: DataTypes.DATE
  }
}, {
  sequelize,
  modelName: 'User',
  tableName: 'users',
  
  // Opciones del modelo
  timestamps: true,
  paranoid: true, // Soft delete
  
  // Hooks
  hooks: {
    beforeSave: async (user) => {
      if (user.changed('password')) {
        const salt = await bcrypt.genSalt(12);
        user.password = await bcrypt.hash(user.password, salt);
      }
      
      if (user.changed('email')) {
        user.email = user.email.toLowerCase().trim();
      }
    },
    
    afterSave: (user) => {
      console.log(`Usuario guardado: ${user.email}`);
    }
  },
  
  // Índices
  indexes: [
    {
      fields: ['email']
    },
    {
      fields: ['role', 'isActive']
    },
    {
      fields: ['createdAt']
    }
  ]
});

// Métodos estáticos
User.findByEmail = function(email) {
  return this.findOne({ where: { email: email.toLowerCase() } });
};

User.findActiveUsers = function() {
  return this.findAll({ where: { isActive: true } });
};

User.findByRole = function(role) {
  return this.findAll({ where: { role, isActive: true } });
};

module.exports = User;
```

### **2. Modelo de Producto con Sequelize**

```javascript
// src/models/Product.js
const { DataTypes, Model } = require('sequelize');
const sequelize = require('../config/sequelize');

class Product extends Model {
  // Métodos de instancia
  incrementViewCount() {
    this.viewCount += 1;
    return this.save();
  }
  
  updateRating(newRating) {
    const totalRating = this.rating.average * this.rating.count + newRating;
    this.rating.count += 1;
    this.rating.average = totalRating / this.rating.count;
    return this.save();
  }
  
  decreaseStock(quantity) {
    if (this.stock < quantity && !this.allowBackorders) {
      throw new Error('Stock insuficiente');
    }
    this.stock = Math.max(0, this.stock - quantity);
    return this.save();
  }
  
  get isOnSale() {
    return this.comparePrice && this.comparePrice > this.price;
  }
  
  get discountPercentage() {
    if (!this.isOnSale) return 0;
    return Math.round(((this.comparePrice - this.price) / this.comparePrice) * 100);
  }
  
  get isLowStock() {
    return this.stock <= this.lowStockThreshold;
  }
  
  get isOutOfStock() {
    return this.stock === 0;
  }
}

Product.init({
  id: {
    type: DataTypes.UUID,
    defaultValue: DataTypes.UUIDV4,
    primaryKey: true
  },
  
  name: {
    type: DataTypes.STRING(100),
    allowNull: false,
    validate: {
      len: [3, 100]
    }
  },
  
  description: {
    type: DataTypes.TEXT,
    allowNull: false,
    validate: {
      len: [10, 1000]
    }
  },
  
  price: {
    type: DataTypes.DECIMAL(10, 2),
    allowNull: false,
    validate: {
      min: 0,
      max: 1000000
    }
  },
  
  comparePrice: {
    type: DataTypes.DECIMAL(10, 2),
    validate: {
      min: 0
    }
  },
  
  cost: {
    type: DataTypes.DECIMAL(10, 2),
    validate: {
      min: 0
    }
  },
  
  sku: {
    type: DataTypes.STRING(50),
    unique: true,
    allowNull: false
  },
  
  barcode: {
    type: DataTypes.STRING(50),
    unique: true
  },
  
  categoryId: {
    type: DataTypes.UUID,
    allowNull: false,
    references: {
      model: 'categories',
      key: 'id'
    }
  },
  
  brandId: {
    type: DataTypes.UUID,
    references: {
      model: 'brands',
      key: 'id'
    }
  },
  
  tags: {
    type: DataTypes.ARRAY(DataTypes.STRING),
    defaultValue: []
  },
  
  images: {
    type: DataTypes.JSONB,
    defaultValue: []
  },
  
  variants: {
    type: DataTypes.JSONB,
    defaultValue: []
  },
  
  stock: {
    type: DataTypes.INTEGER,
    allowNull: false,
    defaultValue: 0,
    validate: {
      min: 0
    }
  },
  
  lowStockThreshold: {
    type: DataTypes.INTEGER,
    defaultValue: 10,
    validate: {
      min: 0
    }
  },
  
  weight: {
    type: DataTypes.JSONB,
    defaultValue: {
      value: 0,
      unit: 'g'
    }
  },
  
  dimensions: {
    type: DataTypes.JSONB,
    defaultValue: {
      length: 0,
      width: 0,
      height: 0,
      unit: 'cm'
    }
  },
  
  isActive: {
    type: DataTypes.BOOLEAN,
    defaultValue: true
  },
  
  isFeatured: {
    type: DataTypes.BOOLEAN,
    defaultValue: false
  },
  
  allowBackorders: {
    type: DataTypes.BOOLEAN,
    defaultValue: false
  },
  
  viewCount: {
    type: DataTypes.INTEGER,
    defaultValue: 0
  },
  
  purchaseCount: {
    type: DataTypes.INTEGER,
    defaultValue: 0
  },
  
  rating: {
    type: DataTypes.JSONB,
    defaultValue: {
      average: 0,
      count: 0
    }
  }
}, {
  sequelize,
  modelName: 'Product',
  tableName: 'products',
  
  timestamps: true,
  paranoid: true,
  
  hooks: {
    beforeSave: (product) => {
      // Generar SKU automáticamente si no existe
      if (!product.sku) {
        product.sku = `SKU-${Date.now()}-${Math.random().toString(36).substr(2, 9)}`;
      }
      
      // Asegurar que solo una imagen sea primaria
      if (product.images && product.images.length > 0) {
        const primaryImages = product.images.filter(img => img.isPrimary);
        if (primaryImages.length > 1) {
          product.images.forEach((img, index) => {
            img.isPrimary = index === 0;
          });
        }
      }
    },
    
    afterSave: (product) => {
      console.log(`Producto guardado: ${product.name}`);
    }
  },
  
  indexes: [
    {
      fields: ['name']
    },
    {
      fields: ['categoryId', 'isActive']
    },
    {
      fields: ['price']
    },
    {
      fields: ['createdAt']
    }
  ]
});

// Métodos estáticos
Product.findByCategory = function(categoryId) {
  return this.findAll({ 
    where: { categoryId, isActive: true } 
  });
};

Product.findOnSale = function() {
  return this.findAll({
    where: {
      comparePrice: { [sequelize.Op.gt]: 0 },
      isActive: true
    }
  });
};

Product.findLowStock = function() {
  return this.findAll({
    where: {
      stock: { [sequelize.Op.lte]: sequelize.col('lowStockThreshold') },
      isActive: true
    }
  });
};

module.exports = Product;
```

---

## 🔗 Relaciones entre Modelos

### **1. Relaciones con Mongoose**

```javascript
// src/models/index.js
const mongoose = require('mongoose');
const userSchema = require('./schemas/userSchema');
const productSchema = require('./schemas/productSchema');
const categorySchema = require('./schemas/categorySchema');

// Definir modelos
const User = mongoose.model('User', userSchema);
const Product = mongoose.model('Product', productSchema);
const Category = mongoose.model('Category', categorySchema);

// Configurar relaciones
userSchema.virtual('products', {
  ref: 'Product',
  localField: '_id',
  foreignField: 'sellerId'
});

productSchema.virtual('seller', {
  ref: 'User',
  localField: 'sellerId',
  foreignField: '_id',
  justOne: true
});

productSchema.virtual('category', {
  ref: 'Category',
  localField: 'categoryId',
  foreignField: '_id',
  justOne: true
});

module.exports = {
  User,
  Product,
  Category
};
```

### **2. Relaciones con Sequelize**

```javascript
// src/models/associations.js
const User = require('./User');
const Product = require('./Product');
const Category = require('./Category');
const Order = require('./Order');

// Relaciones User - Product
User.hasMany(Product, {
  foreignKey: 'sellerId',
  as: 'products'
});

Product.belongsTo(User, {
  foreignKey: 'sellerId',
  as: 'seller'
});

// Relaciones Product - Category
Category.hasMany(Product, {
  foreignKey: 'categoryId',
  as: 'products'
});

Product.belongsTo(Category, {
  foreignKey: 'categoryId',
  as: 'category'
});

// Relaciones User - Order
User.hasMany(Order, {
  foreignKey: 'userId',
  as: 'orders'
});

Order.belongsTo(User, {
  foreignKey: 'userId',
  as: 'user'
});

// Relaciones Product - Order (many-to-many)
Product.belongsToMany(Order, {
  through: 'OrderItems',
  foreignKey: 'productId',
  otherKey: 'orderId',
  as: 'orders'
});

Order.belongsToMany(Product, {
  through: 'OrderItems',
  foreignKey: 'orderId',
  otherKey: 'productId',
  as: 'products'
});

module.exports = {
  User,
  Product,
  Category,
  Order
};
```

---

## 📚 Próximos Pasos

### **Después de completar modelos y ORMs:**

1. ✅ **Esquemas definidos** para MongoDB con Mongoose
2. ✅ **Modelos creados** para PostgreSQL con Sequelize
3. ✅ **Relaciones configuradas** entre modelos
4. ✅ **Validaciones implementadas** a nivel de esquema

### **Próximo paso:**
- [Implementar autenticación avanzada](03-advanced-authentication.md)

---

## 🔗 Recursos Adicionales

### **Documentación:**
- [Mongoose Documentation](https://mongoosejs.com/docs/)
- [Sequelize Documentation](https://sequelize.org/docs/)
- [MongoDB Schema Design](https://docs.mongodb.com/manual/data-modeling/)
- [PostgreSQL Best Practices](https://www.postgresql.org/docs/current/)

---

*Contenido del Módulo 3: Bases de Datos y Autenticación*
*Archivo: 02-models-orms.md*
