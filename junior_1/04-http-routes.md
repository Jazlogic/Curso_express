# 🛣️ Rutas HTTP Básicas

## 🎯 Objetivo

Aprender a crear y manejar rutas HTTP en Express.js, incluyendo todos los métodos HTTP estándar, parámetros de ruta, query strings y respuestas apropiadas.

---

## 📚 Concepto de Rutas

### **¿Qué son las Rutas?**

Las rutas en Express.js son la forma de definir cómo tu aplicación responde a las peticiones HTTP en diferentes URLs y métodos HTTP. Cada ruta define un patrón de URL y especifica qué función se ejecuta cuando se hace una petición a esa URL.

### **Componentes de una Ruta:**

```javascript
app.METHOD(PATH, HANDLER)
//   ↑      ↑      ↑
// Método  Ruta  Controlador
```

- **METHOD**: GET, POST, PUT, DELETE, PATCH, etc.
- **PATH**: La URL de la ruta (ej: `/usuarios`, `/productos/:id`)
- **HANDLER**: Función que se ejecuta cuando se accede a la ruta

---

## 🔄 Métodos HTTP Básicos

### **1. GET - Obtener Datos**

```javascript
// Ruta básica GET
app.get('/', (req, res) => {
  res.json({ 
    message: '¡Bienvenido a la API!',
    timestamp: new Date().toISOString()
  });
});

// GET con datos específicos
app.get('/usuarios', (req, res) => {
  const usuarios = [
    { id: 1, nombre: 'Juan', email: 'juan@email.com' },
    { id: 2, nombre: 'María', email: 'maria@email.com' }
  ];
  
  res.json({
    success: true,
    data: usuarios,
    total: usuarios.length,
    timestamp: new Date().toISOString()
  });
});

// GET con parámetros de ruta
app.get('/usuarios/:id', (req, res) => {
  const { id } = req.params;
  
  // Simular búsqueda de usuario
  const usuario = { id: parseInt(id), nombre: 'Usuario ' + id, email: `user${id}@email.com` };
  
  res.json({
    success: true,
    data: usuario,
    timestamp: new Date().toISOString()
  });
});
```

### **2. POST - Crear Datos**

```javascript
// POST para crear un nuevo usuario
app.post('/usuarios', (req, res) => {
  const { nombre, email, edad } = req.body;
  
  // Validación básica
  if (!nombre || !email) {
    return res.status(400).json({
      success: false,
      error: 'Nombre y email son requeridos',
      timestamp: new Date().toISOString()
    });
  }
  
  // Simular creación de usuario
  const nuevoUsuario = {
    id: Date.now(), // ID temporal
    nombre,
    email,
    edad: edad || null,
    createdAt: new Date().toISOString()
  };
  
  res.status(201).json({
    success: true,
    message: 'Usuario creado exitosamente',
    data: nuevoUsuario,
    timestamp: new Date().toISOString()
  });
});

// POST para login
app.post('/auth/login', (req, res) => {
  const { email, password } = req.body;
  
  if (!email || !password) {
    return res.status(400).json({
      success: false,
      error: 'Email y contraseña son requeridos'
    });
  }
  
  // Simular autenticación
  if (email === 'admin@email.com' && password === '123456') {
    res.json({
      success: true,
      message: 'Login exitoso',
      data: {
        user: { id: 1, email, role: 'admin' },
        token: 'jwt_token_aqui'
      }
    });
  } else {
    res.status(401).json({
      success: false,
      error: 'Credenciales inválidas'
    });
  }
});
```

### **3. PUT - Actualizar Datos Completamente**

```javascript
// PUT para actualizar un usuario completo
app.put('/usuarios/:id', (req, res) => {
  const { id } = req.params;
  const { nombre, email, edad, activo } = req.body;
  
  if (!nombre || !email) {
    return res.status(400).json({
      success: false,
      error: 'Nombre y email son requeridos'
    });
  }
  
  // Simular actualización
  const usuarioActualizado = {
    id: parseInt(id),
    nombre,
    email,
    edad: edad || null,
    activo: activo !== undefined ? activo : true,
    updatedAt: new Date().toISOString()
  };
  
  res.json({
    success: true,
    message: 'Usuario actualizado exitosamente',
    data: usuarioActualizado,
    timestamp: new Date().toISOString()
  });
});
```

### **4. PATCH - Actualizar Datos Parcialmente**

```javascript
// PATCH para actualización parcial
app.patch('/usuarios/:id', (req, res) => {
  const { id } = req.params;
  const updates = req.body;
  
  // Simular usuario existente
  const usuarioExistente = {
    id: parseInt(id),
    nombre: 'Usuario Original',
    email: 'original@email.com',
    edad: 25,
    activo: true
  };
  
  // Aplicar solo los campos proporcionados
  const usuarioActualizado = {
    ...usuarioExistente,
    ...updates,
    updatedAt: new Date().toISOString()
  };
  
  res.json({
    success: true,
    message: 'Usuario actualizado parcialmente',
    data: usuarioActualizado,
    timestamp: new Date().toISOString()
  });
});
```

### **5. DELETE - Eliminar Datos**

```javascript
// DELETE para eliminar un usuario
app.delete('/usuarios/:id', (req, res) => {
  const { id } = req.params;
  
  // Simular eliminación
  res.json({
    success: true,
    message: `Usuario con ID ${id} eliminado exitosamente`,
    data: { id: parseInt(id) },
    timestamp: new Date().toISOString()
  });
});

// DELETE múltiple
app.delete('/usuarios', (req, res) => {
  const { ids } = req.body;
  
  if (!ids || !Array.isArray(ids)) {
    return res.status(400).json({
      success: false,
      error: 'Array de IDs es requerido'
    });
  }
  
  res.json({
    success: true,
    message: `${ids.length} usuarios eliminados exitosamente`,
    data: { deletedIds: ids },
    timestamp: new Date().toISOString()
  });
});
```

---

## 🔗 Parámetros de Ruta

### **1. Parámetros Simples**

```javascript
// Parámetro único
app.get('/productos/:id', (req, res) => {
  const { id } = req.params;
  res.json({
    message: `Detalles del producto ${id}`,
    data: { id: parseInt(id), nombre: 'Producto ' + id }
  });
});

// Múltiples parámetros
app.get('/categorias/:categoriaId/productos/:productoId', (req, res) => {
  const { categoriaId, productoId } = req.params;
  
  res.json({
    message: `Producto ${productoId} de la categoría ${categoriaId}`,
    data: {
      categoriaId: parseInt(categoriaId),
      productoId: parseInt(productoId),
      nombre: `Producto ${productoId}`,
      categoria: `Categoría ${categoriaId}`
    }
  });
});
```

### **2. Parámetros con Expresiones Regulares**

```javascript
// Solo números
app.get('/usuarios/:id([0-9]+)', (req, res) => {
  const { id } = req.params;
  res.json({ id: parseInt(id), message: 'ID válido' });
});

// Solo letras
app.get('/usuarios/:nombre([a-zA-Z]+)', (req, res) => {
  const { nombre } = req.params;
  res.json({ nombre, message: 'Nombre válido' });
});

// Formato específico (ej: email)
app.get('/usuarios/email/:email([a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,})', (req, res) => {
  const { email } = req.params;
  res.json({ email, message: 'Email válido' });
});
```

### **3. Parámetros Opcionales**

```javascript
// Parámetro opcional con ?
app.get('/blog/:postId?', (req, res) => {
  const { postId } = req.params;
  
  if (postId) {
    res.json({ message: `Post específico: ${postId}` });
  } else {
    res.json({ message: 'Lista de posts' });
  }
});

// Múltiples parámetros opcionales
app.get('/archivo/:carpeta?/:subcarpeta?/:archivo?', (req, res) => {
  const { carpeta, subcarpeta, archivo } = req.params;
  
  let ruta = '';
  if (carpeta) ruta += `/${carpeta}`;
  if (subcarpeta) ruta += `/${subcarpeta}`;
  if (archivo) ruta += `/${archivo}`;
  
  res.json({
    message: `Accediendo a: ${ruta || 'raíz'}`,
    ruta: ruta || '/',
    parametros: { carpeta, subcarpeta, archivo }
  });
});
```

---

## 🔍 Query Strings

### **1. Parámetros de Consulta Básicos**

```javascript
// GET con query parameters
app.get('/usuarios', (req, res) => {
  const { 
    page = 1, 
    limit = 10, 
    search, 
    sort = 'nombre',
    order = 'asc' 
  } = req.query;
  
  // Simular datos
  let usuarios = [
    { id: 1, nombre: 'Juan', edad: 25, ciudad: 'Madrid' },
    { id: 2, nombre: 'María', edad: 30, ciudad: 'Barcelona' },
    { id: 3, nombre: 'Pedro', edad: 28, ciudad: 'Valencia' }
  ];
  
  // Aplicar búsqueda
  if (search) {
    usuarios = usuarios.filter(user => 
      user.nombre.toLowerCase().includes(search.toLowerCase()) ||
      user.ciudad.toLowerCase().includes(search.toLowerCase())
    );
  }
  
  // Aplicar ordenamiento
  usuarios.sort((a, b) => {
    const aValue = a[sort];
    const bValue = b[sort];
    
    if (order === 'desc') {
      return bValue > aValue ? 1 : -1;
    }
    return aValue > bValue ? 1 : -1;
  });
  
  // Aplicar paginación
  const startIndex = (page - 1) * limit;
  const endIndex = startIndex + parseInt(limit);
  const usuariosPaginados = usuarios.slice(startIndex, endIndex);
  
  res.json({
    success: true,
    data: usuariosPaginados,
    pagination: {
      page: parseInt(page),
      limit: parseInt(limit),
      total: usuarios.length,
      totalPages: Math.ceil(usuarios.length / limit),
      hasNext: endIndex < usuarios.length,
      hasPrev: page > 1
    },
    filters: { search, sort, order },
    timestamp: new Date().toISOString()
  });
});
```

### **2. Filtros Avanzados**

```javascript
// Filtros múltiples
app.get('/productos', (req, res) => {
  const { 
    categoria, 
    precio_min, 
    precio_max, 
    disponible,
    tags 
  } = req.query;
  
  // Simular productos
  let productos = [
    { id: 1, nombre: 'Laptop', categoria: 'Electrónicos', precio: 999, disponible: true, tags: ['tecnología', 'portátil'] },
    { id: 2, nombre: 'Mouse', categoria: 'Electrónicos', precio: 25, disponible: true, tags: ['tecnología', 'accesorio'] },
    { id: 3, nombre: 'Libro', categoria: 'Educación', precio: 15, disponible: false, tags: ['educación', 'lectura'] }
  ];
  
  // Aplicar filtros
  if (categoria) {
    productos = productos.filter(p => p.categoria === categoria);
  }
  
  if (precio_min) {
    productos = productos.filter(p => p.precio >= parseFloat(precio_min));
  }
  
  if (precio_max) {
    productos = productos.filter(p => p.precio <= parseFloat(precio_max));
  }
  
  if (disponible !== undefined) {
    const disponibleBool = disponible === 'true';
    productos = productos.filter(p => p.disponible === disponibleBool);
  }
  
  if (tags) {
    const tagsArray = tags.split(',');
    productos = productos.filter(p => 
      tagsArray.some(tag => p.tags.includes(tag))
    );
  }
  
  res.json({
    success: true,
    data: productos,
    filters: { categoria, precio_min, precio_max, disponible, tags },
    total: productos.length,
    timestamp: new Date().toISOString()
  });
});
```

### **3. Validación de Query Parameters**

```javascript
// Middleware de validación de query parameters
const validateQueryParams = (schema) => {
  return (req, res, next) => {
    const { error, value } = schema.validate(req.query);
    
    if (error) {
      return res.status(400).json({
        success: false,
        error: 'Parámetros de consulta inválidos',
        details: error.details.map(detail => detail.message),
        timestamp: new Date().toISOString()
      });
    }
    
    // Reemplazar query con valores validados
    req.query = value;
    next();
  };
};

// Esquema de validación para usuarios
const userQuerySchema = Joi.object({
  page: Joi.number().integer().min(1).default(1),
  limit: Joi.number().integer().min(1).max(100).default(10),
  search: Joi.string().min(1).max(100).optional(),
  sort: Joi.string().valid('nombre', 'edad', 'ciudad', 'createdAt').default('nombre'),
  order: Joi.string().valid('asc', 'desc').default('asc')
});

// Aplicar validación
app.get('/usuarios', validateQueryParams(userQuerySchema), (req, res) => {
  // Los parámetros ya están validados
  const { page, limit, search, sort, order } = req.query;
  
  // ... resto de la lógica
});
```

---

## 📤 Respuestas HTTP Apropiadas

### **1. Códigos de Estado HTTP**

```javascript
// 200 OK - Respuesta exitosa
app.get('/usuarios', (req, res) => {
  res.json({ success: true, data: [] });
});

// 201 Created - Recurso creado
app.post('/usuarios', (req, res) => {
  const nuevoUsuario = { id: 1, nombre: 'Juan' };
  res.status(201).json({
    success: true,
    message: 'Usuario creado exitosamente',
    data: nuevoUsuario
  });
});

// 204 No Content - Sin contenido
app.delete('/usuarios/:id', (req, res) => {
  // Usuario eliminado
  res.status(204).send();
});

// 400 Bad Request - Error del cliente
app.post('/usuarios', (req, res) => {
  if (!req.body.nombre) {
    return res.status(400).json({
      success: false,
      error: 'Nombre es requerido',
      code: 'MISSING_NAME'
    });
  }
  // ... resto del código
});

// 401 Unauthorized - No autenticado
app.get('/perfil', (req, res) => {
  if (!req.headers.authorization) {
    return res.status(401).json({
      success: false,
      error: 'Token de autorización requerido',
      code: 'MISSING_TOKEN'
    });
  }
  // ... resto del código
});

// 403 Forbidden - No autorizado
app.delete('/usuarios/:id', (req, res) => {
  if (req.user.role !== 'admin') {
    return res.status(403).json({
      success: false,
      error: 'No tienes permisos para eliminar usuarios',
      code: 'INSUFFICIENT_PERMISSIONS'
    });
  }
  // ... resto del código
});

// 404 Not Found - Recurso no encontrado
app.get('/usuarios/:id', (req, res) => {
  const usuario = findUserById(req.params.id);
  
  if (!usuario) {
    return res.status(404).json({
      success: false,
      error: 'Usuario no encontrado',
      code: 'USER_NOT_FOUND'
    });
  }
  
  res.json({ success: true, data: usuario });
});

// 500 Internal Server Error - Error del servidor
app.get('/usuarios', (req, res, next) => {
  try {
    // Simular error
    throw new Error('Error de base de datos');
  } catch (error) {
    next(error); // Pasar al middleware de manejo de errores
  }
});
```

### **2. Headers Personalizados**

```javascript
// Headers básicos
app.get('/usuarios', (req, res) => {
  res.set({
    'Content-Type': 'application/json',
    'X-Total-Count': '100',
    'X-Page-Count': '10',
    'Cache-Control': 'no-cache',
    'ETag': `"${Date.now()}"`
  });
  
  res.json({ success: true, data: [] });
});

// Headers de CORS
app.get('/api/usuarios', (req, res) => {
  res.header('Access-Control-Allow-Origin', '*');
  res.header('Access-Control-Allow-Methods', 'GET, POST, PUT, DELETE');
  res.header('Access-Control-Allow-Headers', 'Content-Type, Authorization');
  
  res.json({ success: true, data: [] });
});

// Headers de paginación
app.get('/usuarios', (req, res) => {
  const { page = 1, limit = 10 } = req.query;
  const total = 100;
  const totalPages = Math.ceil(total / limit);
  
  res.set({
    'X-Page': page,
    'X-Limit': limit,
    'X-Total': total,
    'X-Total-Pages': totalPages,
    'X-Has-Next': page < totalPages,
    'X-Has-Prev': page > 1
  });
  
  res.json({ success: true, data: [] });
});
```

---

## 🏗️ Organización de Rutas

### **1. Rutas Modulares**

```javascript
// src/routes/userRoutes.js
const express = require('express');
const router = express.Router();

// GET /usuarios
router.get('/', (req, res) => {
  res.json({ message: 'Lista de usuarios' });
});

// GET /usuarios/:id
router.get('/:id', (req, res) => {
  const { id } = req.params;
  res.json({ message: `Usuario ${id}` });
});

// POST /usuarios
router.post('/', (req, res) => {
  res.json({ message: 'Usuario creado' });
});

// PUT /usuarios/:id
router.put('/:id', (req, res) => {
  const { id } = req.params;
  res.json({ message: `Usuario ${id} actualizado` });
});

// DELETE /usuarios/:id
router.delete('/:id', (req, res) => {
  const { id } = req.params;
  res.json({ message: `Usuario ${id} eliminado` });
});

module.exports = router;
```

### **2. Montar Rutas en la Aplicación Principal**

```javascript
// src/app.js
const userRoutes = require('./routes/userRoutes');
const productRoutes = require('./routes/productRoutes');

// Montar rutas
app.use('/usuarios', userRoutes);
app.use('/productos', productRoutes);

// Rutas con prefijo
app.use('/api/v1/usuarios', userRoutes);
app.use('/api/v1/productos', productRoutes);
```

### **3. Rutas Anidadas**

```javascript
// src/routes/userRoutes.js
const express = require('express');
const router = express.Router();

// GET /usuarios/:id/posts
router.get('/:id/posts', (req, res) => {
  const { id } = req.params;
  res.json({ message: `Posts del usuario ${id}` });
});

// GET /usuarios/:id/posts/:postId
router.get('/:id/posts/:postId', (req, res) => {
  const { id, postId } = req.params;
  res.json({ message: `Post ${postId} del usuario ${id}` });
});

// POST /usuarios/:id/posts
router.post('/:id/posts', (req, res) => {
  const { id } = req.params;
  res.json({ message: `Post creado para el usuario ${id}` });
});

module.exports = router;
```

---

## 🧪 Testing de Rutas

### **1. Testing con curl**

```bash
# GET requests
curl http://localhost:3000/usuarios
curl http://localhost:3000/usuarios/1
curl "http://localhost:3000/usuarios?page=1&limit=5&search=Juan"

# POST requests
curl -X POST http://localhost:3000/usuarios \
  -H "Content-Type: application/json" \
  -d '{"nombre":"Juan","email":"juan@email.com"}'

# PUT requests
curl -X PUT http://localhost:3000/usuarios/1 \
  -H "Content-Type: application/json" \
  -d '{"nombre":"Juan Actualizado","email":"juan.nuevo@email.com"}'

# DELETE requests
curl -X DELETE http://localhost:3000/usuarios/1
```

### **2. Testing con Postman**

1. **Crear colección** para tu API
2. **Configurar variables** de entorno (base URL)
3. **Crear requests** para cada endpoint
4. **Configurar headers** apropiados
5. **Probar diferentes** métodos HTTP
6. **Verificar respuestas** y códigos de estado

---

## 🚨 Mejores Prácticas

### **1. Convenciones de Nomenclatura**

```javascript
// ✅ URLs RESTful estándar
GET    /usuarios          // Listar usuarios
GET    /usuarios/:id      // Obtener usuario específico
POST   /usuarios          // Crear usuario
PUT    /usuarios/:id      // Actualizar usuario completo
PATCH  /usuarios/:id      // Actualizar usuario parcialmente
DELETE /usuarios/:id      // Eliminar usuario

// ✅ Sub-recursos
GET    /usuarios/:id/posts     // Posts del usuario
GET    /usuarios/:id/posts/:postId  // Post específico del usuario
POST   /usuarios/:id/posts     // Crear post para el usuario

// ✅ Filtros y búsqueda
GET    /usuarios?role=admin&status=active
GET    /usuarios?search=john&sort=name&order=asc
GET    /usuarios?page=1&limit=20
```

### **2. Respuestas Consistentes**

```javascript
// Estructura estándar de respuesta
{
  "success": true,
  "data": {}, // o [] para listas
  "message": "Mensaje opcional",
  "pagination": {}, // opcional
  "meta": {}, // opcional
  "timestamp": "2024-01-01T00:00:00.000Z"
}

// Estructura de error estándar
{
  "success": false,
  "error": {
    "message": "Descripción del error",
    "code": "ERROR_CODE",
    "details": {} // opcional
  },
  "timestamp": "2024-01-01T00:00:00.000Z"
}
```

### **3. Validación y Sanitización**

```javascript
// Validar parámetros de ruta
app.get('/usuarios/:id', (req, res) => {
  const { id } = req.params;
  
  if (isNaN(id) || parseInt(id) <= 0) {
    return res.status(400).json({
      success: false,
      error: 'ID debe ser un número positivo'
    });
  }
  
  // ... resto del código
});

// Sanitizar query parameters
app.get('/usuarios', (req, res) => {
  let { search, sort, order } = req.query;
  
  // Sanitizar búsqueda
  if (search) {
    search = search.trim().toLowerCase();
    if (search.length < 2) {
      return res.status(400).json({
        success: false,
        error: 'Búsqueda debe tener al menos 2 caracteres'
      });
    }
  }
  
  // Validar ordenamiento
  const allowedSorts = ['nombre', 'email', 'createdAt'];
  if (sort && !allowedSorts.includes(sort)) {
    sort = 'nombre'; // valor por defecto
  }
  
  // Validar dirección de ordenamiento
  if (order && !['asc', 'desc'].includes(order)) {
    order = 'asc'; // valor por defecto
  }
  
  // ... resto del código
});
```

---

## 📚 Próximos Pasos

### **Después de completar las rutas HTTP básicas:**

1. ✅ **Métodos HTTP** implementados (GET, POST, PUT, PATCH, DELETE)
2. ✅ **Parámetros de ruta** manejados correctamente
3. ✅ **Query strings** implementados con filtros
4. ✅ **Respuestas HTTP** apropiadas configuradas
5. ✅ **Códigos de estado** implementados correctamente
6. ✅ **Organización modular** de rutas implementada

### **Próximo paso:**
- [Implementar middleware básico](05-basic-middleware.md)

---

## 🔗 Recursos Adicionales

### **Documentación:**
- [Express.js Routing](https://expressjs.com/en/guide/routing.html)
- [Express.js Request](https://expressjs.com/en/4x/api.html#req)
- [Express.js Response](https://expressjs.com/en/4x/api.html#res)
- [HTTP Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)

### **Herramientas de Testing:**
- [Postman](https://www.postman.com/) - Cliente HTTP completo
- [Insomnia](https://insomnia.rest/) - Alternativa a Postman
- [curl](https://curl.se/) - Cliente HTTP de línea de comandos
- [HTTPie](https://httpie.io/) - Cliente HTTP amigable

---

*Contenido del Módulo 1: Fundamentos de Express.js*
*Archivo: 04-http-routes.md*
