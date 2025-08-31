# 🔧 Middleware Avanzado

## 🎯 Objetivo

Profundizar en el concepto de middleware en Express.js, aprendiendo a crear middleware personalizado, manejar el orden de ejecución y implementar patrones avanzados.

---

## 📚 Conceptos Avanzados de Middleware

### **Tipos de Middleware**

#### **1. Middleware de Aplicación (Global)**
```javascript
// Se ejecuta para TODAS las peticiones
app.use((req, res, next) => {
  console.log(`${req.method} ${req.url}`);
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

#### **2. Middleware de Router**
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

#### **3. Middleware de Error**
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

## 🔄 Orden de Ejecución

### **Orden Correcto del Middleware**

```javascript
// 1. Middleware de seguridad (primero)
app.use(helmet());
app.use(cors());

// 2. Middleware de parsing
app.use(express.json());
app.use(express.urlencoded({ extended: true }));

// 3. Middleware de logging
app.use(morgan('dev'));
app.use(loggingMiddleware);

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

### **Ejemplo de Orden Incorrecto**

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

### **Después de completar el middleware avanzado:**

1. ✅ **Tipos de middleware** comprendidos
2. ✅ **Orden de ejecución** configurado correctamente
3. ✅ **Middleware condicional** implementado
4. ✅ **Patrones de middleware** aplicados

### **Próximo paso:**
- [Implementar middleware personalizado](02-custom-middleware.md)

---

## 🔗 Recursos Adicionales

### **Documentación:**
- [Express.js Middleware](https://expressjs.com/en/guide/using-middleware.html)
- [Express.js Middleware List](https://expressjs.com/en/resources/middleware.html)
- [Express.js Error Handling](https://expressjs.com/en/guide/error-handling.html)

---

*Contenido del Módulo 2: Middleware y Rutas*
*Archivo: 01-advanced-middleware.md*
