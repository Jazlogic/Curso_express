# 🚀 Proyecto Integrador - Módulo 1

## 🎯 Objetivo

Crear una aplicación completa que integre todos los conceptos aprendidos en el Módulo 1: API de Gestión de Usuarios y Productos.

---

## 📋 Descripción del Proyecto

### **API de Gestión de Usuarios y Productos**

Una API REST completa que permita:
- Gestionar usuarios (CRUD completo)
- Gestionar productos (CRUD completo)
- Autenticación básica
- Validación de datos
- Manejo robusto de errores
- Logging detallado
- Archivos estáticos

---

## 🏗️ Estructura del Proyecto

### **Estructura de Directorios**
```
api-gestion/
├── src/
│   ├── routes/
│   │   ├── userRoutes.js
│   │   ├── productRoutes.js
│   │   └── authRoutes.js
│   ├── controllers/
│   │   ├── userController.js
│   │   ├── productController.js
│   │   └── authController.js
│   ├── middleware/
│   │   ├── auth.js
│   │   ├── validation.js
│   │   ├── logging.js
│   │   └── errorHandler.js
│   ├── config/
│   │   ├── database.js
│   │   └── server.js
│   ├── models/
│   │   ├── User.js
│   │   └── Product.js
│   └── app.js
├── public/
│   ├── index.html
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── app.js
├── uploads/
├── logs/
├── package.json
├── .env
└── README.md
```

---

## 🔧 Implementación

### **1. Configuración Principal (app.js)**
```javascript
const express = require('express');
const cors = require('cors');
const helmet = require('helmet');
const morgan = require('morgan');
require('dotenv').config();

const authRoutes = require('./routes/authRoutes');
const userRoutes = require('./routes/userRoutes');
const productRoutes = require('./routes/productRoutes');
const errorHandler = require('./middleware/errorHandler');
const loggingMiddleware = require('./middleware/logging');

const app = express();

// Middleware de seguridad
app.use(helmet());
app.use(cors());

// Middleware de parsing
app.use(express.json({ limit: '10mb' }));
app.use(express.urlencoded({ extended: true }));

// Middleware de logging
app.use(morgan('combined'));
app.use(loggingMiddleware);

// Archivos estáticos
app.use('/public', express.static('public'));

// Rutas
app.use('/api/auth', authRoutes);
app.use('/api/users', userRoutes);
app.use('/api/products', productRoutes);

// Ruta principal
app.get('/', (req, res) => {
  res.json({
    message: 'API de Gestión de Usuarios y Productos',
    version: '1.0.0',
    endpoints: {
      auth: '/api/auth',
      users: '/api/users',
      products: '/api/products'
    }
  });
});

// Middleware de manejo de errores
app.use(errorHandler);

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
  console.log(`🚀 Servidor corriendo en puerto ${PORT}`);
});
```

### **2. Modelos de Datos**
```javascript
// models/User.js
class User {
  constructor(id, name, email, password, role = 'user') {
    this.id = id;
    this.name = name;
    this.email = email;
    this.password = password;
    this.role = role;
    this.createdAt = new Date().toISOString();
    this.updatedAt = new Date().toISOString();
  }
}

// models/Product.js
class Product {
  constructor(id, name, description, price, category, stock = 0) {
    this.id = id;
    this.name = name;
    this.description = description;
    this.price = price;
    this.category = category;
    this.stock = stock;
    this.createdAt = new Date().toISOString();
    this.updatedAt = new Date().toISOString();
  }
}
```

### **3. Controladores**
```javascript
// controllers/userController.js
const users = [];
let nextUserId = 1;

exports.getAllUsers = (req, res) => {
  const { page = 1, limit = 10, search } = req.query;
  
  let filteredUsers = users;
  if (search) {
    filteredUsers = users.filter(user => 
      user.name.toLowerCase().includes(search.toLowerCase()) ||
      user.email.toLowerCase().includes(search.toLowerCase())
    );
  }
  
  const startIndex = (page - 1) * limit;
  const endIndex = startIndex + parseInt(limit);
  const paginatedUsers = filteredUsers.slice(startIndex, endIndex);
  
  res.json({
    success: true,
    data: paginatedUsers,
    pagination: {
      page: parseInt(page),
      limit: parseInt(limit),
      total: filteredUsers.length,
      totalPages: Math.ceil(filteredUsers.length / limit)
    }
  });
};

exports.createUser = (req, res) => {
  const { name, email, password, role } = req.body;
  
  const newUser = new User(nextUserId++, name, email, password, role);
  users.push(newUser);
  
  res.status(201).json({
    success: true,
    message: 'Usuario creado exitosamente',
    data: newUser
  });
};
```

### **4. Middleware de Autenticación**
```javascript
// middleware/auth.js
const authenticateToken = (req, res, next) => {
  const authHeader = req.headers.authorization;
  const token = authHeader && authHeader.split(' ')[1];
  
  if (!token) {
    return res.status(401).json({
      success: false,
      error: 'Token de acceso requerido'
    });
  }
  
  // Simulación de verificación de token
  req.user = { id: 1, role: 'user' };
  next();
};

const authorizeRole = (...roles) => {
  return (req, res, next) => {
    if (!roles.includes(req.user.role)) {
      return res.status(403).json({
        success: false,
        error: 'Permisos insuficientes'
      });
    }
    next();
  };
};

module.exports = { authenticateToken, authorizeRole };
```

---

## 🧪 Testing del Proyecto

### **1. Endpoints de Autenticación**
```bash
# Login
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@test.com","password":"123456"}'

# Register
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Test User","email":"test@test.com","password":"123456"}'
```

### **2. Endpoints de Usuarios**
```bash
# Obtener usuarios
curl http://localhost:3000/api/users

# Crear usuario
curl -X POST http://localhost:3000/api/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Nuevo Usuario","email":"nuevo@test.com","password":"123456"}'

# Obtener usuario específico
curl http://localhost:3000/api/users/1
```

### **3. Endpoints de Productos**
```bash
# Obtener productos
curl http://localhost:3000/api/products

# Crear producto
curl -X POST http://localhost:3000/api/products \
  -H "Content-Type: application/json" \
  -d '{"name":"Laptop","description":"Laptop gaming","price":999,"category":"Electrónicos","stock":10}'
```

---

## 📊 Funcionalidades Implementadas

### **✅ Completadas**
- [x] Servidor Express.js configurado
- [x] Rutas CRUD para usuarios y productos
- [x] Middleware de autenticación
- [x] Validación de datos de entrada
- [x] Manejo robusto de errores
- [x] Logging detallado
- [x] Archivos estáticos servidos
- [x] Estructura modular del proyecto
- [x] Variables de entorno configuradas
- [x] Headers de seguridad implementados

---

## 🚀 Instrucciones de Uso

### **1. Instalación**
```bash
git clone <repository-url>
cd api-gestion
npm install
```

### **2. Configuración**
```bash
cp .env.example .env
# Editar .env con tus configuraciones
```

### **3. Ejecución**
```bash
# Desarrollo
npm run dev

# Producción
npm start
```

### **4. Acceso**
- **API**: http://localhost:3000
- **Documentación**: http://localhost:3000/public
- **Health Check**: http://localhost:3000/health

---

## 🔗 Próximos Pasos

### **Después de completar el proyecto:**
1. ✅ **Proyecto funcional** implementado
2. ✅ **Conceptos del Módulo 1** consolidados
3. ✅ **Preparación** para el Módulo 2
4. ✅ **Base sólida** para desarrollo avanzado

### **Próximo paso:**
- [Módulo 2: Middleware y Rutas](../junior_2/README.md)

---

*Contenido del Módulo 1: Fundamentos de Express.js*
*Archivo: 08-project-integrator.md*
