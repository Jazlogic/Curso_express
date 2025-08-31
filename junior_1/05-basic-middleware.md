# 🔧 Middleware Básico

## 🎯 Objetivo

Aprender qué es el middleware en Express.js, cómo funciona, los tipos disponibles y cómo crear middleware personalizado para diferentes propósitos.

---

## 📚 ¿Qué es el Middleware?

### **Definición:**

El middleware en Express.js son funciones que tienen acceso al objeto de la petición (req), al objeto de la respuesta (res) y a la siguiente función middleware en el ciclo de solicitud-respuesta. Estas funciones pueden:

- Ejecutar cualquier código
- Modificar los objetos req y res
- Terminar el ciclo de solicitud-respuesta
- Llamar al siguiente middleware en la pila

### **Flujo del Middleware:**

```javascript
Request → Middleware 1 → Middleware 2 → ... → Route Handler → Response
```

### **Características Clave:**

- **Orden de ejecución**: Se ejecutan secuencialmente
- **Acceso completo**: A req, res y next
- **Reutilizable**: Se pueden aplicar a múltiples rutas
- **Modificable**: Pueden alterar req y res
- **Terminable**: Pueden terminar la cadena de middleware

---

## 🔄 Tipos de Middleware

### **1. Middleware de Aplicación (Global)**

```javascript
// Se ejecuta para TODAS las peticiones
app.use((req, res, next) => {
  console.log(`${new Date().toISOString()} - ${req.method} ${req.url}`);
  next();
});

// Middleware global con ruta específica
app.use('/api', (req, res, next) => {
  req.apiVersion = 'v1';
  next();
});

// Middleware global con múltiples funciones
app.use((req, res, next) => {
  req.requestId = Date.now();
  next();
}, (req, res, next) => {
  req.timestamp = new Date().toISOString();
  next();
});
```

### **2. Middleware de Router**

```javascript
// Solo para rutas específicas
const userRouter = express.Router();

userRouter.use((req, res, next) => {
  console.log('Accediendo a rutas de usuarios');
  next();
});

userRouter.get('/', (req, res) => {
  res.json({ message: 'Lista de usuarios' });
});

// Montar en la aplicación principal
app.use('/usuarios', userRouter);
```

### **3. Middleware de Error**

```javascript
// Debe tener 4 parámetros (err, req, res, next)
app.use((err, req, res, next) => {
  console.error('Error:', err.stack);
  
  res.status(err.status || 500).json({
    success: false,
    error: {
      message: err.message || 'Error interno del servidor',
      status: err.status || 500,
      ...(process.env.NODE_ENV === 'development' && { stack: err.stack })
    }
  });
});
```

---

## ⚙️ Middleware Incorporado

### **1. express.json() - Parsear JSON**

```javascript
// Parsear JSON en el body de las peticiones
app.use(express.json());

// Con opciones personalizadas
app.use(express.json({
  limit: '10mb',           // Límite de tamaño
  strict: true,            // Solo objetos y arrays
  type: 'application/json' // Solo para este content-type
}));

// Ejemplo de uso
app.post('/usuarios', (req, res) => {
  // req.body ya contiene el JSON parseado
  const { nombre, email, edad } = req.body;
  
  res.json({
    success: true,
    message: 'Usuario recibido',
    data: { nombre, email, edad }
  });
});
```

### **2. express.urlencoded() - Parsear Formularios**

```javascript
// Parsear datos de formulario
app.use(express.urlencoded({ extended: true }));

// Con opciones personalizadas
app.use(express.urlencoded({
  extended: true,          // Usar qs en lugar de querystring
  limit: '10mb',          // Límite de tamaño
  parameterLimit: 1000,   // Límite de parámetros
  type: 'application/x-www-form-urlencoded'
}));

// Ejemplo de uso
app.post('/formulario', (req, res) => {
  // req.body contiene los datos del formulario
  const { nombre, email, comentario } = req.body;
  
  res.json({
    success: true,
    message: 'Formulario recibido',
    data: { nombre, email, comentario }
  });
});
```

### **3. express.static() - Archivos Estáticos**

```javascript
// Servir archivos estáticos desde el directorio 'public'
app.use(express.static('public'));

// Con opciones personalizadas
app.use(express.static('public', {
  maxAge: '1d',           // Cache por 1 día
  etag: true,             // ETags habilitados
  lastModified: true,     // Last-Modified headers
  setHeaders: (res, path) => {
    if (path.endsWith('.css')) {
      res.setHeader('Content-Type', 'text/css');
    }
    if (path.endsWith('.js')) {
      res.setHeader('Content-Type', 'application/javascript');
    }
  }
}));

// Múltiples directorios estáticos
app.use('/public', express.static('public'));
app.use('/uploads', express.static('uploads'));
app.use('/assets', express.static('assets'));
```

### **4. express.raw() - Datos Binarios**

```javascript
// Parsear datos binarios
app.use(express.raw({
  type: 'application/octet-stream',
  limit: '10mb'
}));

// Ejemplo de uso
app.post('/archivo', (req, res) => {
  // req.body contiene el buffer de datos
  const buffer = req.body;
  
  res.json({
    success: true,
    message: 'Archivo recibido',
    size: buffer.length
  });
});
```

---

## 🔧 Middleware Personalizado

### **1. Middleware de Logging**

```javascript
// Middleware básico de logging
const logger = (req, res, next) => {
  const timestamp = new Date().toISOString();
  console.log(`[${timestamp}] ${req.method} ${req.url}`);
  next();
};

// Middleware de logging avanzado
const advancedLogger = (req, res, next) => {
  const start = Date.now();
  
  // Log de la petición
  console.log(`📝 ${new Date().toISOString()} - ${req.method} ${req.url}`);
  console.log(`📋 Headers:`, req.headers);
  console.log(`📦 Body:`, req.body);
  console.log(`🔍 Query:`, req.query);
  console.log(`📍 Params:`, req.params);
  
  // Interceptar la respuesta
  res.on('finish', () => {
    const duration = Date.now() - start;
    console.log(`✅ ${req.method} ${req.url} - ${res.statusCode} - ${duration}ms`);
  });
  
  next();
};

// Aplicar middleware
app.use(logger);
app.use(advancedLogger);
```

### **2. Middleware de Autenticación Básica**

```javascript
// Middleware de autenticación básica
const authMiddleware = (req, res, next) => {
  const token = req.headers.authorization;
  
  if (!token) {
    return res.status(401).json({
      success: false,
      error: 'Token de autorización requerido',
      code: 'MISSING_TOKEN'
    });
  }
  
  // Aquí iría la validación del token
  // Por ahora, simulamos un usuario
  req.user = {
    id: 1,
    nombre: 'Usuario Demo',
    email: 'demo@email.com',
    role: 'user'
  };
  
  next();
};

// Middleware de autorización por roles
const authorize = (...roles) => {
  return (req, res, next) => {
    if (!req.user) {
      return res.status(401).json({
        success: false,
        error: 'Usuario no autenticado',
        code: 'NOT_AUTHENTICATED'
      });
    }
    
    if (!roles.includes(req.user.role)) {
      return res.status(403).json({
        success: false,
        error: 'No tienes permisos para acceder a este recurso',
        code: 'INSUFFICIENT_PERMISSIONS'
      });
    }
    
    next();
  };
};

// Uso de los middlewares
app.get('/perfil', authMiddleware, (req, res) => {
  res.json({
    success: true,
    data: req.user
  });
});

app.get('/admin', authMiddleware, authorize('admin'), (req, res) => {
  res.json({
    success: true,
    message: 'Panel de administración'
  });
});
```

### **3. Middleware de Validación**

```javascript
// Middleware de validación básica
const validateUser = (req, res, next) => {
  const { nombre, email, edad } = req.body;
  
  const errors = [];
  
  if (!nombre || nombre.trim().length < 2) {
    errors.push('Nombre debe tener al menos 2 caracteres');
  }
  
  if (!email || !email.includes('@')) {
    errors.push('Email debe ser válido');
  }
  
  if (edad && (isNaN(edad) || edad < 0 || edad > 120)) {
    errors.push('Edad debe ser un número entre 0 y 120');
  }
  
  if (errors.length > 0) {
    return res.status(400).json({
      success: false,
      error: 'Datos de entrada inválidos',
      details: errors
    });
  }
  
  next();
};

// Middleware de validación con esquema
const validateSchema = (schema) => {
  return (req, res, next) => {
    const { error, value } = schema.validate(req.body);
    
    if (error) {
      return res.status(400).json({
        success: false,
        error: 'Datos de entrada inválidos',
        details: error.details.map(detail => detail.message)
      });
    }
    
    // Reemplazar body con datos validados
    req.body = value;
    next();
  };
};

// Uso de validación
app.post('/usuarios', validateUser, (req, res) => {
  // Los datos ya están validados
  res.json({
    success: true,
    message: 'Usuario válido'
  });
});
```

### **4. Middleware de Rate Limiting**

```javascript
// Middleware básico de rate limiting
const rateLimit = (maxRequests = 100, windowMs = 15 * 60 * 1000) => {
  const requests = new Map();
  
  return (req, res, next) => {
    const ip = req.ip || req.connection.remoteAddress;
    const now = Date.now();
    
    // Limpiar requests antiguos
    if (requests.has(ip)) {
      const userRequests = requests.get(ip);
      userRequests.requests = userRequests.requests.filter(
        timestamp => now - timestamp < windowMs
      );
      
      if (userRequests.requests.length >= maxRequests) {
        return res.status(429).json({
          success: false,
          error: 'Demasiadas peticiones',
          retryAfter: Math.ceil(windowMs / 1000)
        });
      }
    }
    
    // Registrar nueva petición
    if (!requests.has(ip)) {
      requests.set(ip, { requests: [] });
    }
    
    requests.get(ip).requests.push(now);
    next();
  };
};

// Aplicar rate limiting
app.use(rateLimit(100, 15 * 60 * 1000)); // 100 requests por 15 minutos
```

---

## 📍 Orden de Ejecución

### **Orden Correcto del Middleware:**

```javascript
// 1. Middleware de seguridad (primero)
app.use(helmet());
app.use(cors());

// 2. Middleware de parsing
app.use(express.json());
app.use(express.urlencoded({ extended: true }));

// 3. Middleware de logging
app.use(morgan('dev'));
app.use(logger);

// 4. Middleware de archivos estáticos
app.use('/public', express.static('public'));

// 5. Middleware de autenticación (para rutas específicas)
app.use('/api', authMiddleware);

// 6. Rutas de la aplicación
app.use('/api/usuarios', userRoutes);
app.use('/api/productos', productRoutes);

// 7. Middleware de manejo de errores (último)
app.use('*', (req, res) => {
  res.status(404).json({ error: 'Ruta no encontrada' });
});

app.use((err, req, res, next) => {
  // Manejo de errores
});
```

### **Ejemplo de Orden Incorrecto:**

```javascript
// ❌ INCORRECTO: Middleware de error antes de las rutas
app.use((err, req, res, next) => {
  // Esto nunca se ejecutará para errores de rutas
});

app.get('/usuarios', (req, res) => {
  // Si hay un error aquí, no se manejará
});

// ✅ CORRECTO: Middleware de error al final
app.get('/usuarios', (req, res) => {
  // Si hay un error aquí, se manejará
});

app.use((err, req, res, next) => {
  // Esto se ejecutará para cualquier error
});
```

---

## 🔄 Middleware Condicional

### **1. Middleware por Entorno**

```javascript
// Middleware solo en desarrollo
if (process.env.NODE_ENV === 'development') {
  app.use((req, res, next) => {
    console.log('🔍 Middleware de desarrollo');
    console.log('📋 Request Headers:', req.headers);
    console.log('📦 Request Body:', req.body);
    next();
  });
}

// Middleware solo en producción
if (process.env.NODE_ENV === 'production') {
  app.use(helmet());
  app.use(compression());
}
```

### **2. Middleware Dinámico**

```javascript
// Crear middleware dinámicamente
const createLoggingMiddleware = (level = 'info') => {
  return (req, res, next) => {
    if (level === 'verbose') {
      console.log(`[${new Date().toISOString()}] ${req.method} ${req.url}`);
      console.log('Headers:', req.headers);
      console.log('Body:', req.body);
    } else if (level === 'info') {
      console.log(`[${new Date().toISOString()}] ${req.method} ${req.url}`);
    }
    next();
  };
};

// Aplicar middleware con nivel configurable
app.use(createLoggingMiddleware(process.env.LOG_LEVEL || 'info'));
```

### **3. Middleware con Configuración**

```javascript
// Middleware configurable
const configurableMiddleware = (options = {}) => {
  const {
    enabled = true,
    logLevel = 'info',
    includeHeaders = false,
    includeBody = false
  } = options;
  
  if (!enabled) {
    return (req, res, next) => next();
  }
  
  return (req, res, next) => {
    if (logLevel === 'verbose') {
      console.log(`[${new Date().toISOString()}] ${req.method} ${req.url}`);
      
      if (includeHeaders) {
        console.log('Headers:', req.headers);
      }
      
      if (includeBody) {
        console.log('Body:', req.body);
      }
    }
    next();
  };
};

// Aplicar middleware con configuración
app.use(configurableMiddleware({
  enabled: process.env.LOGGING_ENABLED === 'true',
  logLevel: process.env.LOG_LEVEL || 'info',
  includeHeaders: true,
  includeBody: false
}));
```

---

## 🧪 Testing del Middleware

### **1. Testing Básico**

```javascript
// Test del middleware de logging
app.get('/test', (req, res) => {
  res.json({ message: 'Test endpoint' });
});

// Verificar en consola que se ejecute el logging
// Deberías ver: [timestamp] GET /test
```

### **2. Testing de Middleware de Autenticación**

```bash
# Sin token (debería fallar)
curl http://localhost:3000/perfil

# Con token (debería funcionar)
curl -H "Authorization: Bearer token123" http://localhost:3000/perfil
```

### **3. Testing de Rate Limiting**

```bash
# Hacer múltiples requests rápidamente
for i in {1..110}; do
  curl http://localhost:3000/api/usuarios
done

# El request 101 debería fallar con 429
```

---

## 🚨 Mejores Prácticas

### **1. Orden del Middleware**

```javascript
// ✅ ORDEN CORRECTO
// 1. Seguridad
// 2. Parsing
// 3. Logging
// 4. Archivos estáticos
// 5. Autenticación
// 6. Rutas
// 7. Manejo de errores
```

### **2. Manejo de Errores en Middleware**

```javascript
// ✅ CORRECTO: Pasar errores al siguiente middleware
const authMiddleware = (req, res, next) => {
  try {
    // Lógica de autenticación
    if (!token) {
      const error = new Error('Token requerido');
      error.status = 401;
      return next(error);
    }
    next();
  } catch (error) {
    next(error);
  }
};

// ❌ INCORRECTO: Manejar errores directamente
const authMiddleware = (req, res, next) => {
  try {
    // Lógica de autenticación
  } catch (error) {
    res.status(500).json({ error: 'Error interno' }); // ❌
  }
};
```

### **3. Reutilización de Middleware**

```javascript
// ✅ Crear middleware reutilizable
const validateRequiredFields = (fields) => {
  return (req, res, next) => {
    for (const field of fields) {
      if (!req.body[field]) {
        return res.status(400).json({
          error: `Campo ${field} es requerido`
        });
      }
    }
    next();
  };
};

// Uso
app.post('/usuarios', validateRequiredFields(['nombre', 'email']), (req, res) => {
  // Los campos ya están validados
});
```

---

## 📚 Próximos Pasos

### **Después de completar el middleware básico:**

1. ✅ **Concepto de middleware** comprendido
2. ✅ **Tipos de middleware** implementados
3. ✅ **Middleware incorporado** configurado
4. ✅ **Middleware personalizado** creado
5. ✅ **Orden de ejecución** configurado correctamente
6. ✅ **Middleware condicional** implementado

### **Próximo paso:**
- [Implementar manejo de respuestas](06-response-handling.md)

---

## 🔗 Recursos Adicionales

### **Documentación:**
- [Express.js Middleware](https://expressjs.com/en/guide/using-middleware.html)
- [Express.js Middleware List](https://expressjs.com/en/resources/middleware.html)
- [Express.js Error Handling](https://expressjs.com/en/guide/error-handling.html)

### **Middleware Popular:**
- [Helmet](https://helmetjs.github.io/) - Seguridad
- [CORS](https://github.com/expressjs/cors) - Cross-Origin Resource Sharing
- [Morgan](https://github.com/expressjs/morgan) - Logging
- [Compression](https://github.com/expressjs/compression) - Compresión

---

*Contenido del Módulo 1: Fundamentos de Express.js*
*Archivo: 05-basic-middleware.md*
