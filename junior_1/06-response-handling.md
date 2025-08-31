# 📤 Manejo de Respuestas

## 🎯 Objetivo

Aprender a manejar diferentes tipos de respuestas HTTP en Express.js, incluyendo JSON, códigos de estado, headers personalizados y manejo robusto de errores.

---

## 📤 Tipos de Respuestas

### **1. Respuestas JSON**

```javascript
// Respuesta JSON básica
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

// Respuesta JSON con estructura estándar
const sendResponse = (res, data, message = '', statusCode = 200) => {
  res.status(statusCode).json({
    success: true,
    data,
    message,
    timestamp: new Date().toISOString()
  });
};

// Uso del helper
app.get('/productos', (req, res) => {
  const productos = [
    { id: 1, nombre: 'Laptop', precio: 999 },
    { id: 2, nombre: 'Mouse', precio: 25 }
  ];
  
  sendResponse(res, productos, 'Productos obtenidos exitosamente');
});
```

### **2. Respuestas de Texto**

```javascript
// Respuesta de texto plano
app.get('/version', (req, res) => {
  res.type('text/plain');
  res.send('v1.0.0');
});

// Respuesta HTML
app.get('/welcome', (req, res) => {
  res.type('text/html');
  res.send(`
    <html>
      <head><title>Bienvenido</title></head>
      <body>
        <h1>¡Bienvenido a Express.js!</h1>
        <p>Tu servidor está funcionando correctamente.</p>
      </body>
    </html>
  `);
});

// Respuesta con formato personalizado
app.get('/status', (req, res) => {
  const status = {
    server: 'running',
    uptime: process.uptime(),
    memory: process.memoryUsage(),
    timestamp: new Date().toISOString()
  };
  
  res.type('text/plain');
  res.send(JSON.stringify(status, null, 2));
});
```

### **3. Respuestas de Archivos**

```javascript
// Enviar archivo
app.get('/download/:filename', (req, res) => {
  const { filename } = req.params;
  const filePath = path.join(__dirname, '../uploads', filename);
  
  // Verificar que el archivo existe
  if (!fs.existsSync(filePath)) {
    return res.status(404).json({
      success: false,
      error: 'Archivo no encontrado'
    });
  }
  
  // Enviar archivo para descarga
  res.download(filePath, filename, (err) => {
    if (err) {
      console.error('Error enviando archivo:', err);
      if (!res.headersSent) {
        res.status(500).json({
          success: false,
          error: 'Error enviando archivo'
        });
      }
    }
  });
});

// Enviar archivo como stream
app.get('/stream/:filename', (req, res) => {
  const { filename } = req.params;
  const filePath = path.join(__dirname, '../uploads', filename);
  
  if (!fs.existsSync(filePath)) {
    return res.status(404).json({
      success: false,
      error: 'Archivo no encontrado'
    });
  }
  
  const stream = fs.createReadStream(filePath);
  stream.pipe(res);
  
  stream.on('error', (err) => {
    console.error('Error en stream:', err);
    if (!res.headersSent) {
      res.status(500).json({
        success: false,
        error: 'Error leyendo archivo'
      });
    }
  });
});
```

---

## 🔢 Códigos de Estado HTTP

### **1. Códigos de Éxito (2xx)**

```javascript
// 200 OK - Respuesta exitosa
app.get('/usuarios', (req, res) => {
  const usuarios = getUsers();
  res.status(200).json({
    success: true,
    data: usuarios
  });
});

// 201 Created - Recurso creado
app.post('/usuarios', (req, res) => {
  const nuevoUsuario = createUser(req.body);
  res.status(201).json({
    success: true,
    message: 'Usuario creado exitosamente',
    data: nuevoUsuario
  });
});

// 204 No Content - Sin contenido
app.delete('/usuarios/:id', (req, res) => {
  deleteUser(req.params.id);
  res.status(204).send();
});

// 202 Accepted - Petición aceptada pero no procesada
app.post('/tareas', (req, res) => {
  // Enviar tarea a cola de procesamiento
  queueTask(req.body);
  res.status(202).json({
    success: true,
    message: 'Tarea aceptada para procesamiento',
    taskId: generateTaskId()
  });
});
```

### **2. Códigos de Redirección (3xx)**

```javascript
// 301 Moved Permanently - Redirección permanente
app.get('/old-url', (req, res) => {
  res.redirect(301, '/new-url');
});

// 302 Found - Redirección temporal
app.get('/login', (req, res) => {
  if (req.user) {
    res.redirect(302, '/dashboard');
  } else {
    res.render('login');
  }
});

// 304 Not Modified - No modificado (para cache)
app.get('/usuarios', (req, res) => {
  const etag = generateETag(getUsers());
  
  if (req.headers['if-none-match'] === etag) {
    res.status(304).send();
  } else {
    res.set('ETag', etag);
    res.json({
      success: true,
      data: getUsers()
    });
  }
});
```

### **3. Códigos de Error del Cliente (4xx)**

```javascript
// 400 Bad Request - Error del cliente
app.post('/usuarios', (req, res) => {
  const { nombre, email } = req.body;
  
  if (!nombre || !email) {
    return res.status(400).json({
      success: false,
      error: 'Nombre y email son requeridos',
      code: 'MISSING_FIELDS',
      details: {
        nombre: !nombre ? 'Campo requerido' : null,
        email: !email ? 'Campo requerido' : null
      }
    });
  }
  
  // Continuar con la lógica...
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
  
  // Continuar con la lógica...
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
  
  // Continuar con la lógica...
});

// 404 Not Found - Recurso no encontrado
app.get('/usuarios/:id', (req, res) => {
  const usuario = findUserById(req.params.id);
  
  if (!usuario) {
    return res.status(404).json({
      success: false,
      error: 'Usuario no encontrado',
      code: 'USER_NOT_FOUND',
      requestedId: req.params.id
    });
  }
  
  res.json({
    success: true,
    data: usuario
  });
});

// 409 Conflict - Conflicto
app.post('/usuarios', (req, res) => {
  const { email } = req.body;
  
  if (userExists(email)) {
    return res.status(409).json({
      success: false,
      error: 'El email ya está registrado',
      code: 'EMAIL_EXISTS',
      existingUser: findUserByEmail(email)
    });
  }
  
  // Continuar con la lógica...
});

// 422 Unprocessable Entity - Entidad no procesable
app.post('/usuarios', (req, res) => {
  const { edad } = req.body;
  
  if (edad && (edad < 0 || edad > 120)) {
    return res.status(422).json({
      success: false,
      error: 'La edad debe estar entre 0 y 120 años',
      code: 'INVALID_AGE',
      receivedAge: edad,
      validRange: { min: 0, max: 120 }
    });
  }
  
  // Continuar con la lógica...
});

// 429 Too Many Requests - Demasiadas peticiones
app.get('/api/usuarios', (req, res) => {
  if (isRateLimited(req.ip)) {
    return res.status(429).json({
      success: false,
      error: 'Demasiadas peticiones',
      code: 'RATE_LIMIT_EXCEEDED',
      retryAfter: 60, // segundos
      limit: '100 requests per hour'
    });
  }
  
  // Continuar con la lógica...
});
```

### **4. Códigos de Error del Servidor (5xx)**

```javascript
// 500 Internal Server Error - Error interno
app.get('/usuarios', (req, res, next) => {
  try {
    const usuarios = getUsersFromDatabase();
    res.json({
      success: true,
      data: usuarios
    });
  } catch (error) {
    console.error('Error obteniendo usuarios:', error);
    next(error); // Pasar al middleware de manejo de errores
  }
});

// 502 Bad Gateway - Error del gateway
app.get('/external-api', async (req, res) => {
  try {
    const response = await fetch('https://api.external.com/data');
    
    if (!response.ok) {
      return res.status(502).json({
        success: false,
        error: 'Error en servicio externo',
        code: 'EXTERNAL_API_ERROR',
        externalStatus: response.status,
        externalStatusText: response.statusText
      });
    }
    
    const data = await response.json();
    res.json({
      success: true,
      data
    });
  } catch (error) {
    res.status(502).json({
      success: false,
      error: 'Error conectando con servicio externo',
      code: 'CONNECTION_ERROR'
    });
  }
});

// 503 Service Unavailable - Servicio no disponible
app.get('/usuarios', (req, res) => {
  if (isDatabaseDown()) {
    return res.status(503).json({
      success: false,
      error: 'Servicio temporalmente no disponible',
      code: 'SERVICE_UNAVAILABLE',
      estimatedRecovery: '5 minutes',
      maintenance: false
    });
  }
  
  // Continuar con la lógica...
});
```

---

## 📋 Headers Personalizados

### **1. Headers Básicos**

```javascript
// Configurar headers básicos
app.get('/usuarios', (req, res) => {
  res.set({
    'Content-Type': 'application/json',
    'X-Total-Count': '100',
    'X-Page-Count': '10',
    'Cache-Control': 'no-cache',
    'ETag': `"${Date.now()}"`
  });
  
  res.json({
    success: true,
    data: getUsers()
  });
});

// Headers individuales
app.get('/productos', (req, res) => {
  res.setHeader('X-API-Version', 'v1.0.0');
  res.setHeader('X-Response-Time', `${Date.now() - req.startTime}ms`);
  res.setHeader('X-Request-ID', req.requestId);
  
  res.json({
    success: true,
    data: getProductos()
  });
});
```

### **2. Headers de CORS**

```javascript
// Headers CORS básicos
app.get('/api/usuarios', (req, res) => {
  res.header('Access-Control-Allow-Origin', '*');
  res.header('Access-Control-Allow-Methods', 'GET, POST, PUT, DELETE');
  res.header('Access-Control-Allow-Headers', 'Content-Type, Authorization');
  res.header('Access-Control-Max-Age', '86400'); // 24 horas
  
  res.json({
    success: true,
    data: getUsers()
  });
});

// Headers CORS con origen específico
app.get('/api/usuarios', (req, res) => {
  const allowedOrigins = ['http://localhost:3000', 'https://myapp.com'];
  const origin = req.headers.origin;
  
  if (allowedOrigins.includes(origin)) {
    res.header('Access-Control-Allow-Origin', origin);
  }
  
  res.json({
    success: true,
    data: getUsers()
  });
});
```

### **3. Headers de Paginación**

```javascript
// Headers de paginación
app.get('/usuarios', (req, res) => {
  const { page = 1, limit = 10 } = req.query;
  const total = getTotalUsers();
  const totalPages = Math.ceil(total / limit);
  
  res.set({
    'X-Page': page,
    'X-Limit': limit,
    'X-Total': total,
    'X-Total-Pages': totalPages,
    'X-Has-Next': page < totalPages,
    'X-Has-Prev': page > 1,
    'Link': generatePaginationLinks(page, totalPages, req.baseUrl)
  });
  
  res.json({
    success: true,
    data: getUsers(page, limit),
    pagination: {
      page: parseInt(page),
      limit: parseInt(limit),
      total,
      totalPages
    }
  });
});

// Función para generar links de paginación
const generatePaginationLinks = (page, totalPages, baseUrl) => {
  const links = [];
  
  if (page > 1) {
    links.push(`<${baseUrl}?page=${page - 1}>; rel="prev"`);
  }
  
  if (page < totalPages) {
    links.push(`<${baseUrl}?page=${page + 1}>; rel="next"`);
  }
  
  links.push(`<${baseUrl}?page=1>; rel="first"`);
  links.push(`<${baseUrl}?page=${totalPages}>; rel="last"`);
  
  return links.join(', ');
};
```

### **4. Headers de Seguridad**

```javascript
// Headers de seguridad
app.get('/api/usuarios', (req, res) => {
  res.set({
    'X-Content-Type-Options': 'nosniff',
    'X-Frame-Options': 'DENY',
    'X-XSS-Protection': '1; mode=block',
    'Strict-Transport-Security': 'max-age=31536000; includeSubDomains',
    'Content-Security-Policy': "default-src 'self'",
    'Referrer-Policy': 'strict-origin-when-cross-origin'
  });
  
  res.json({
    success: true,
    data: getUsers()
  });
});
```

---

## 🚨 Manejo de Errores

### **1. Middleware de Manejo de Errores**

```javascript
// Middleware de manejo de errores global
app.use((err, req, res, next) => {
  console.error('Error:', err);
  
  // Log del error
  console.error('Error Stack:', err.stack);
  console.error('Request URL:', req.url);
  console.error('Request Method:', req.method);
  console.error('Request Headers:', req.headers);
  console.error('Request Body:', req.body);
  
  // Determinar tipo de error
  let statusCode = err.status || 500;
  let message = err.message || 'Error interno del servidor';
  let code = err.code || 'INTERNAL_ERROR';
  
  // Manejo de errores específicos
  if (err.name === 'ValidationError') {
    statusCode = 400;
    message = 'Error de validación';
    code = 'VALIDATION_ERROR';
  } else if (err.name === 'CastError') {
    statusCode = 400;
    message = 'ID inválido';
    code = 'INVALID_ID';
  } else if (err.code === 11000) {
    statusCode = 409;
    message = 'Dato duplicado';
    code = 'DUPLICATE_KEY';
  }
  
  // Respuesta de error
  const errorResponse = {
    success: false,
    error: {
      message,
      code,
      status: statusCode,
      ...(process.env.NODE_ENV === 'development' && { stack: err.stack })
    },
    timestamp: new Date().toISOString(),
    path: req.url,
    method: req.method,
    requestId: req.requestId
  };
  
  res.status(statusCode).json(errorResponse);
});
```

### **2. Clases de Error Personalizadas**

```javascript
// Clase base de error
class AppError extends Error {
  constructor(message, statusCode = 500, code = 'INTERNAL_ERROR') {
    super(message);
    this.statusCode = statusCode;
    this.code = code;
    this.isOperational = true;
    
    Error.captureStackTrace(this, this.constructor);
  }
}

// Errores específicos
class ValidationError extends AppError {
  constructor(message, details = null) {
    super(message, 400, 'VALIDATION_ERROR');
    this.details = details;
  }
}

class AuthenticationError extends AppError {
  constructor(message = 'No autenticado') {
    super(message, 401, 'AUTHENTICATION_ERROR');
  }
}

class AuthorizationError extends AppError {
  constructor(message = 'No autorizado') {
    super(message, 403, 'AUTHORIZATION_ERROR');
  }
}

class NotFoundError extends AppError {
  constructor(resource = 'Recurso') {
    super(`${resource} no encontrado`, 404, 'NOT_FOUND_ERROR');
  }
}

class ConflictError extends AppError {
  constructor(message = 'Conflicto') {
    super(message, 409, 'CONFLICT_ERROR');
  }
}

// Uso de errores personalizados
app.get('/usuarios/:id', (req, res, next) => {
  const { id } = req.params;
  
  if (isNaN(id) || parseInt(id) <= 0) {
    return next(new ValidationError('ID debe ser un número positivo'));
  }
  
  const usuario = findUserById(id);
  
  if (!usuario) {
    return next(new NotFoundError('Usuario'));
  }
  
  res.json({
    success: true,
    data: usuario
  });
});
```

### **3. Manejo de Errores Asíncronos**

```javascript
// Wrapper para manejar errores asíncronos
const asyncHandler = (fn) => {
  return (req, res, next) => {
    Promise.resolve(fn(req, res, next)).catch(next);
  };
};

// Uso del wrapper
app.get('/usuarios', asyncHandler(async (req, res) => {
  const usuarios = await getUsersFromDatabase();
  res.json({
    success: true,
    data: usuarios
  });
}));

// Sin wrapper (manejo manual)
app.get('/productos', async (req, res, next) => {
  try {
    const productos = await getProductosFromDatabase();
    res.json({
      success: true,
      data: productos
    });
  } catch (error) {
    next(error);
  }
});
```

---

## 🧪 Testing de Respuestas

### **1. Testing con curl**

```bash
# Test de códigos de estado
curl -i http://localhost:3000/usuarios/999
# Debería devolver 404

curl -i -X POST http://localhost:3000/usuarios \
  -H "Content-Type: application/json" \
  -d '{}'
# Debería devolver 400

# Test de headers
curl -i http://localhost:3000/usuarios
# Verificar headers personalizados
```

### **2. Testing con Postman**

1. **Verificar códigos de estado** en la respuesta
2. **Revisar headers** personalizados
3. **Validar estructura** de respuesta JSON
4. **Probar casos de error** para verificar manejo

---

## 🚨 Mejores Prácticas

### **1. Estructura Consistente de Respuestas**

```javascript
// ✅ Respuesta exitosa estándar
{
  "success": true,
  "data": {}, // o [] para listas
  "message": "Mensaje opcional",
  "pagination": {}, // opcional
  "meta": {}, // opcional
  "timestamp": "2024-01-01T00:00:00.000Z"
}

// ✅ Respuesta de error estándar
{
  "success": false,
  "error": {
    "message": "Descripción del error",
    "code": "ERROR_CODE",
    "status": 400,
    "details": {} // opcional
  },
  "timestamp": "2024-01-01T00:00:00.000Z",
  "path": "/usuarios",
  "method": "GET"
}
```

### **2. Manejo de Errores**

```javascript
// ✅ CORRECTO: Usar next() para errores
app.get('/usuarios/:id', (req, res, next) => {
  try {
    const usuario = findUserById(req.params.id);
    if (!usuario) {
      const error = new NotFoundError('Usuario');
      return next(error);
    }
    res.json({ success: true, data: usuario });
  } catch (error) {
    next(error);
  }
});

// ❌ INCORRECTO: Manejar errores directamente
app.get('/usuarios/:id', (req, res) => {
  try {
    const usuario = findUserById(req.params.id);
    if (!usuario) {
      return res.status(404).json({ error: 'No encontrado' }); // ❌
    }
    res.json({ success: true, data: usuario });
  } catch (error) {
    res.status(500).json({ error: 'Error interno' }); // ❌
  }
});
```

---

## 📚 Próximos Pasos

### **Después de completar el manejo de respuestas:**

1. ✅ **Tipos de respuesta** implementados (JSON, texto, archivos)
2. ✅ **Códigos de estado HTTP** manejados correctamente
3. ✅ **Headers personalizados** configurados
4. ✅ **Manejo de errores** robusto implementado
5. ✅ **Clases de error** personalizadas creadas
6. ✅ **Estructura de respuesta** consistente implementada

### **Próximo paso:**
- [Ejercicios prácticos](07-exercises.md)

---

## 🔗 Recursos Adicionales

### **Documentación:**
- [Express.js Response](https://expressjs.com/en/4x/api.html#res)
- [HTTP Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)
- [HTTP Headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers)

### **Herramientas de Testing:**
- [Postman](https://www.postman.com/) - Cliente HTTP completo
- [Insomnia](https://insomnia.rest/) - Alternativa a Postman
- [curl](https://curl.se/) - Cliente HTTP de línea de comandos
- [HTTPie](https://httpie.io/) - Cliente HTTP amigable

---

*Contenido del Módulo 1: Fundamentos de Express.js*
*Archivo: 06-response-handling.md*
