# 🏗️ Organización de Rutas

## 🎯 Objetivo

Aprender a organizar rutas de manera modular y escalable en Express.js, implementando patrones de organización avanzados y routers anidados.

---

## 🏗️ Estructura Modular de Rutas

### **1. Router Principal de la Aplicación**

```javascript
// src/routes/index.js
const express = require('express');
const router = express.Router();

const userRoutes = require('./userRoutes');
const productRoutes = require('./productRoutes');
const orderRoutes = require('./orderRoutes');
const authRoutes = require('./authRoutes');

// Middleware específico para todas las rutas
router.use((req, res, next) => {
  req.apiVersion = 'v1';
  req.requestId = Date.now();
  next();
});

// Middleware de logging para todas las rutas
router.use((req, res, next) => {
  console.log(`[${new Date().toISOString()}] ${req.method} ${req.url}`);
  next();
});

// Montar rutas
router.use('/auth', authRoutes);
router.use('/usuarios', userRoutes);
router.use('/productos', productRoutes);
router.use('/pedidos', orderRoutes);

// Ruta de información de la API
router.get('/', (req, res) => {
  res.json({
    message: 'API REST v1',
    version: '1.0.0',
    endpoints: {
      auth: '/auth',
      usuarios: '/usuarios',
      productos: '/productos',
      pedidos: '/pedidos'
    },
    timestamp: new Date().toISOString()
  });
});

module.exports = router;
```

### **2. Router de Usuarios**

```javascript
// src/routes/userRoutes.js
const express = require('express');
const router = express.Router();
const userController = require('../controllers/userController');
const authMiddleware = require('../middleware/authMiddleware');
const validateUser = require('../middleware/validationMiddleware');

// Middleware específico para rutas de usuarios
router.use((req, res, next) => {
  console.log('Accediendo a rutas de usuarios');
  req.resourceType = 'user';
  next();
});

// Rutas públicas
router.post('/registro', validateUser.registration, userController.register);
router.post('/login', validateUser.login, userController.login);
router.post('/forgot-password', validateUser.forgotPassword, userController.forgotPassword);
router.post('/reset-password', validateUser.resetPassword, userController.resetPassword);

// Rutas protegidas
router.use(authMiddleware.authenticate); // Aplica autenticación a todas las rutas siguientes

router.get('/perfil', userController.getProfile);
router.put('/perfil', validateUser.updateProfile, userController.updateProfile);
router.delete('/perfil', userController.deleteProfile);

// Rutas de administración (solo admin)
router.use('/admin', authMiddleware.authorize('admin'));
router.get('/admin', userController.getAllUsers);
router.get('/admin/:id', userController.getUserById);
router.put('/admin/:id', validateUser.adminUpdate, userController.updateUserByAdmin);
router.delete('/admin/:id', userController.deleteUserByAdmin);

module.exports = router;
```

### **3. Router de Productos**

```javascript
// src/routes/productRoutes.js
const express = require('express');
const router = express.Router();
const productController = require('../controllers/productController');
const authMiddleware = require('../middleware/authMiddleware');
const validateProduct = require('../middleware/validationMiddleware');

// Middleware específico para rutas de productos
router.use((req, res, next) => {
  console.log('Accediendo a rutas de productos');
  req.resourceType = 'product';
  next();
});

// Rutas públicas
router.get('/', productController.getAllProducts);
router.get('/:id', productController.getProductById);
router.get('/categoria/:categoria', productController.getProductsByCategory);
router.get('/buscar/:query', productController.searchProducts);

// Rutas protegidas (solo usuarios autenticados)
router.use(authMiddleware.authenticate);

router.post('/:id/review', validateProduct.review, productController.addReview);
router.put('/:id/review/:reviewId', validateProduct.review, productController.updateReview);
router.delete('/:id/review/:reviewId', productController.deleteReview);

// Rutas de administración (solo admin)
router.use('/admin', authMiddleware.authorize('admin'));

router.post('/admin', validateProduct.create, productController.createProduct);
router.put('/admin/:id', validateProduct.update, productController.updateProduct);
router.delete('/admin/:id', productController.deleteProduct);
router.post('/admin/:id/images', productController.uploadImages);

module.exports = router;
```

---

## 🔗 Routers Anidados

### **1. Router de Administración Anidado**

```javascript
// src/routes/adminRoutes.js
const express = require('express');
const router = express.Router();
const adminController = require('../controllers/adminController');

// Middleware específico para administración
router.use((req, res, next) => {
  console.log('Accediendo a panel de administración');
  req.adminAccess = true;
  next();
});

// Dashboard de administración
router.get('/dashboard', adminController.getDashboard);

// Gestión de usuarios
router.get('/usuarios', adminController.getAllUsers);
router.get('/usuarios/:id', adminController.getUserById);
router.put('/usuarios/:id', adminController.updateUser);
router.delete('/usuarios/:id', adminController.deleteUser);

// Gestión de productos
router.get('/productos', adminController.getAllProducts);
router.get('/productos/:id', adminController.getProductById);
router.post('/productos', adminController.createProduct);
router.put('/productos/:id', adminController.updateProduct);
router.delete('/productos/:id', adminController.deleteProduct);

// Estadísticas
router.get('/stats', adminController.getStats);
router.get('/stats/ventas', adminController.getSalesStats);
router.get('/stats/usuarios', adminController.getUserStats);

module.exports = router;
```

### **2. Router de Usuario con Sub-rutas**

```javascript
// src/routes/userRoutes.js
const express = require('express');
const router = express.Router();

// Router para perfiles de usuario
const profileRouter = express.Router();
profileRouter.get('/', userController.getProfile);
profileRouter.put('/', userController.updateProfile);
profileRouter.delete('/', userController.deleteProfile);

// Router para preferencias de usuario
const preferencesRouter = express.Router();
preferencesRouter.get('/', userController.getPreferences);
preferencesRouter.put('/', userController.updatePreferences);

// Router para historial de usuario
const historyRouter = express.Router();
historyRouter.get('/pedidos', userController.getOrderHistory);
historyRouter.get('/pedidos/:id', userController.getOrderDetails);
historyRouter.get('/reviews', userController.getReviewHistory);

// Montar routers anidados
router.use('/perfil', authMiddleware.authenticate, profileRouter);
router.use('/preferencias', authMiddleware.authenticate, preferencesRouter);
router.use('/historial', authMiddleware.authenticate, historyRouter);

module.exports = router;
```

---

## 📁 Patrones de Organización

### **1. Organización por Módulos**

```javascript
// src/routes/modules/userModule.js
const express = require('express');
const router = express.Router();

// Importar controladores del módulo
const userController = require('../../controllers/userController');
const userValidation = require('../../middleware/userValidation');
const userAuth = require('../../middleware/userAuth');

// Rutas del módulo de usuarios
router.post('/registro', userValidation.registration, userController.register);
router.post('/login', userValidation.login, userController.login);
router.get('/perfil', userAuth.authenticate, userController.getProfile);

module.exports = router;

// src/routes/modules/productModule.js
const express = require('express');
const router = express.Router();

const productController = require('../../controllers/productController');
const productValidation = require('../../middleware/productValidation');

router.get('/', productController.getAllProducts);
router.get('/:id', productController.getProductById);
router.post('/', productValidation.create, productController.createProduct);

module.exports = router;
```

### **2. Organización por Versiones de API**

```javascript
// src/routes/v1/index.js
const express = require('express');
const router = express.Router();

const v1UserRoutes = require('./userRoutes');
const v1ProductRoutes = require('./productRoutes');

router.use('/usuarios', v1UserRoutes);
router.use('/productos', v1ProductRoutes);

module.exports = router;

// src/routes/v2/index.js
const express = require('express');
const router = express.Router();

const v2UserRoutes = require('./userRoutes');
const v2ProductRoutes = require('./productRoutes');

// Middleware específico de v2
router.use((req, res, next) => {
  req.apiVersion = 'v2';
  next();
});

router.use('/usuarios', v2UserRoutes);
router.use('/productos', v2ProductRoutes);

module.exports = router;

// src/app.js
app.use('/api/v1', require('./routes/v1'));
app.use('/api/v2', require('./routes/v2'));
```

---

## 🔧 Middleware Específico por Ruta

### **1. Middleware de Autenticación por Ruta**

```javascript
// src/middleware/routeAuth.js
const routeAuth = {
  // Rutas públicas (sin autenticación)
  public: (req, res, next) => {
    req.authRequired = false;
    next();
  },
  
  // Rutas de usuario (autenticación requerida)
  user: (req, res, next) => {
    req.authRequired = true;
    req.minRole = 'user';
    next();
  },
  
  // Rutas de admin (rol admin requerido)
  admin: (req, res, next) => {
    req.authRequired = true;
    req.minRole = 'admin';
    next();
  },
  
  // Rutas de super admin (rol superadmin requerido)
  superAdmin: (req, res, next) => {
    req.authRequired = true;
    req.minRole = 'superadmin';
    next();
  }
};

module.exports = routeAuth;
```

### **2. Aplicar Middleware por Ruta**

```javascript
// src/routes/userRoutes.js
const routeAuth = require('../middleware/routeAuth');

// Rutas públicas
router.post('/registro', routeAuth.public, userController.register);
router.post('/login', routeAuth.public, userController.login);

// Rutas de usuario
router.get('/perfil', routeAuth.user, authMiddleware.authenticate, userController.getProfile);

// Rutas de admin
router.get('/admin', routeAuth.admin, authMiddleware.authenticate, userController.getAllUsers);
```

---

## 📊 Estructura de Directorios Recomendada

### **Estructura Completa**

```
src/
├── routes/
│   ├── index.js                 # Router principal
│   ├── modules/                 # Módulos organizados
│   │   ├── userModule.js
│   │   ├── productModule.js
│   │   ├── orderModule.js
│   │   └── adminModule.js
│   ├── v1/                      # Versión 1 de la API
│   │   ├── index.js
│   │   ├── userRoutes.js
│   │   ├── productRoutes.js
│   │   └── orderRoutes.js
│   ├── v2/                      # Versión 2 de la API
│   │   ├── index.js
│   │   ├── userRoutes.js
│   │   ├── productRoutes.js
│   │   └── orderRoutes.js
│   └── shared/                  # Rutas compartidas
│       ├── healthRoutes.js
│       └── docsRoutes.js
├── controllers/
├── middleware/
├── models/
└── app.js
```

---

## 🧪 Testing de Organización de Rutas

### **1. Testing de Rutas Modulares**

```javascript
// tests/routes/userRoutes.test.js
const request = require('supertest');
const app = require('../../src/app');

describe('User Routes', () => {
  describe('POST /api/usuarios/registro', () => {
    it('should create a new user', async () => {
      const response = await request(app)
        .post('/api/usuarios/registro')
        .send({
          nombre: 'Test User',
          email: 'test@test.com',
          password: 'password123'
        });
      
      expect(response.status).toBe(201);
      expect(response.body).toHaveProperty('message', 'Usuario creado');
    });
  });
});
```

---

## 📚 Próximos Pasos

### **Después de completar la organización de rutas:**

1. ✅ **Estructura modular** implementada
2. ✅ **Routers anidados** configurados
3. ✅ **Patrones de organización** aplicados
4. ✅ **Middleware específico** por ruta implementado

### **Próximo paso:**
- [Implementar manejo de archivos y uploads](04-file-uploads.md)

---

## 🔗 Recursos Adicionales

### **Documentación:**
- [Express.js Routing](https://expressjs.com/en/guide/routing.html)
- [Express.js Router](https://expressjs.com/en/4x/api.html#router)

---

*Contenido del Módulo 2: Middleware y Rutas*
*Archivo: 03-route-organization.md*
