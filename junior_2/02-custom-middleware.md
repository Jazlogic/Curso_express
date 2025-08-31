# 🔧 Middleware Personalizado

## 🎯 Objetivo

Aprender a crear middleware personalizado para diferentes propósitos: logging, autenticación, validación, rate limiting y más.

---

## 📝 Middleware de Logging Avanzado

### **Middleware de Logging con Diferentes Niveles**

```javascript
// Middleware de logging con diferentes niveles
const createLogger = (level = 'info') => {
  return (req, res, next) => {
    const start = Date.now();
    
    // Log de la petición
    if (level === 'verbose') {
      console.log(`[${new Date().toISOString()}] ${req.method} ${req.url}`);
      console.log('Headers:', req.headers);
      console.log('Body:', req.body);
    }
    
    // Interceptar la respuesta
    res.on('finish', () => {
      const duration = Date.now() - start;
      console.log(`[${new Date().toISOString()}] ${req.method} ${req.url} - ${res.statusCode} - ${duration}ms`);
    });
    
    next();
  };
};

app.use(createLogger(process.env.LOG_LEVEL));
```

### **Middleware de Logging con Rotación**

```javascript
const fs = require('fs');
const path = require('path');

const createRotatingLogger = (logDir = 'logs') => {
  // Crear directorio de logs si no existe
  if (!fs.existsSync(logDir)) {
    fs.mkdirSync(logDir, { recursive: true });
  }
  
  return (req, res, next) => {
    const start = Date.now();
    const timestamp = new Date().toISOString();
    
    // Log de la petición
    const logEntry = {
      timestamp,
      method: req.method,
      url: req.url,
      ip: req.ip,
      userAgent: req.get('User-Agent')
    };
    
    // Interceptar la respuesta
    res.on('finish', () => {
      const duration = Date.now() - start;
      logEntry.statusCode = res.statusCode;
      logEntry.duration = duration;
      
      // Escribir log en archivo
      const logFile = path.join(logDir, `${new Date().toISOString().split('T')[0]}.log`);
      const logLine = JSON.stringify(logEntry) + '\n';
      
      fs.appendFileSync(logFile, logLine);
    });
    
    next();
  };
};

app.use(createRotatingLogger());
```

---

## 🔐 Middleware de Autenticación

### **Middleware de Autenticación JWT**

```javascript
const jwt = require('jsonwebtoken');

const authMiddleware = (req, res, next) => {
  try {
    const token = req.headers.authorization?.replace('Bearer ', '');
    
    if (!token) {
      return res.status(401).json({ error: 'Token de acceso requerido' });
    }
    
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    req.user = decoded;
    next();
  } catch (error) {
    return res.status(401).json({ error: 'Token inválido' });
  }
};

// Middleware de autorización por roles
const authorize = (...roles) => {
  return (req, res, next) => {
    if (!req.user) {
      return res.status(401).json({ error: 'Usuario no autenticado' });
    }
    
    if (!roles.includes(req.user.role)) {
      return res.status(403).json({ error: 'Acceso denegado' });
    }
    
    next();
  };
};

// Uso
app.get('/admin', authMiddleware, authorize('admin'), (req, res) => {
  res.json({ mensaje: 'Panel de administración' });
});
```

### **Middleware de Autenticación con Sesiones**

```javascript
const session = require('express-session');

const requireAuth = (req, res, next) => {
  if (!req.session.userId) {
    return res.status(401).json({ error: 'Sesión no válida' });
  }
  
  next();
};

const requireRole = (role) => {
  return (req, res, next) => {
    if (!req.session.userRole || req.session.userRole !== role) {
      return res.status(403).json({ error: 'Permisos insuficientes' });
    }
    
    next();
  };
};

// Uso
app.get('/admin', requireAuth, requireRole('admin'), (req, res) => {
  res.json({ mensaje: 'Panel de administración' });
});
```

---

## ✅ Middleware de Validación

### **Middleware de Validación con Joi**

```javascript
const Joi = require('joi');

const validate = (schema) => {
  return (req, res, next) => {
    const { error } = schema.validate(req.body);
    
    if (error) {
      return res.status(400).json({
        error: 'Datos de entrada inválidos',
        details: error.details.map(detail => detail.message)
      });
    }
    
    next();
  };
};

// Esquemas de validación
const userSchema = Joi.object({
  nombre: Joi.string().min(2).max(50).required(),
  email: Joi.string().email().required(),
  edad: Joi.number().min(18).max(100).optional()
});

// Uso
app.post('/usuarios', validate(userSchema), (req, res) => {
  // Los datos ya están validados
  res.status(201).json({ mensaje: 'Usuario creado', usuario: req.body });
});
```

### **Middleware de Validación Personalizado**

```javascript
const validateRequiredFields = (fields) => {
  return (req, res, next) => {
    const missingFields = [];
    
    for (const field of fields) {
      if (!req.body[field] || req.body[field].toString().trim() === '') {
        missingFields.push(field);
      }
    }
    
    if (missingFields.length > 0) {
      return res.status(400).json({
        error: 'Campos requeridos faltantes',
        missingFields
      });
    }
    
    next();
  };
};

const validateEmail = (req, res, next) => {
  const { email } = req.body;
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  
  if (!emailRegex.test(email)) {
    return res.status(400).json({
      error: 'Formato de email inválido'
    });
  }
  
  next();
};

// Uso
app.post('/usuarios', 
  validateRequiredFields(['nombre', 'email', 'password']),
  validateEmail,
  (req, res) => {
    // Los datos están validados
    res.status(201).json({ mensaje: 'Usuario creado' });
  }
);
```

---

## 🚫 Middleware de Rate Limiting

### **Rate Limiting Básico**

```javascript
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

### **Rate Limiting por Usuario**

```javascript
const userRateLimit = (maxRequests = 50, windowMs = 15 * 60 * 1000) => {
  const userRequests = new Map();
  
  return (req, res, next) => {
    if (!req.user) {
      return next(); // No aplicar rate limiting a usuarios no autenticados
    }
    
    const userId = req.user.id;
    const now = Date.now();
    
    if (userRequests.has(userId)) {
      const requests = userRequests.get(userId);
      requests.requests = requests.requests.filter(
        timestamp => now - timestamp < windowMs
      );
      
      if (requests.requests.length >= maxRequests) {
        return res.status(429).json({
          error: 'Demasiadas peticiones para este usuario',
          retryAfter: Math.ceil(windowMs / 1000)
        });
      }
    }
    
    if (!userRequests.has(userId)) {
      userRequests.set(userId, { requests: [] });
    }
    
    userRequests.get(userId).requests.push(now);
    next();
  };
};

// Aplicar rate limiting por usuario
app.use('/api', userRateLimit(50, 15 * 60 * 1000));
```

---

## 🗜️ Middleware de Compresión

### **Middleware de Compresión Personalizado**

```javascript
const zlib = require('zlib');

const compressionMiddleware = (options = {}) => {
  const {
    threshold = 1024, // Comprimir solo archivos mayores a 1KB
    level = 6, // Nivel de compresión (0-9)
    enabled = true
  } = options;
  
  if (!enabled) {
    return (req, res, next) => next();
  }
  
  return (req, res, next) => {
    const originalSend = res.send;
    
    res.send = function(data) {
      const dataSize = Buffer.byteLength(data);
      
      if (dataSize > threshold) {
        const acceptEncoding = req.headers['accept-encoding'] || '';
        
        if (acceptEncoding.includes('gzip')) {
          res.setHeader('Content-Encoding', 'gzip');
          res.setHeader('Content-Length', zlib.gzipSync(data, { level }).length);
          return originalSend.call(this, zlib.gzipSync(data, { level }));
        }
      }
      
      return originalSend.call(this, data);
    };
    
    next();
  };
};

// Aplicar compresión
app.use(compressionMiddleware({ threshold: 1024, level: 6 }));
```

---

## 🔒 Middleware de Seguridad

### **Middleware de Headers de Seguridad**

```javascript
const securityHeaders = (req, res, next) => {
  // Headers de seguridad básicos
  res.setHeader('X-Content-Type-Options', 'nosniff');
  res.setHeader('X-Frame-Options', 'DENY');
  res.setHeader('X-XSS-Protection', '1; mode=block');
  res.setHeader('Referrer-Policy', 'strict-origin-when-cross-origin');
  
  // Headers de seguridad adicionales
  res.setHeader('Permissions-Policy', 'geolocation=(), microphone=()');
  res.setHeader('Cross-Origin-Embedder-Policy', 'require-corp');
  
  next();
};

// Aplicar headers de seguridad
app.use(securityHeaders);
```

### **Middleware de Validación de Origen**

```javascript
const validateOrigin = (allowedOrigins = []) => {
  return (req, res, next) => {
    const origin = req.headers.origin;
    
    if (origin && !allowedOrigins.includes(origin)) {
      return res.status(403).json({
        error: 'Origen no permitido'
      });
    }
    
    next();
  };
};

// Aplicar validación de origen
app.use(validateOrigin(['http://localhost:3000', 'https://myapp.com']));
```

---

## 📊 Middleware de Métricas

### **Middleware de Métricas de Rendimiento**

```javascript
const performanceMetrics = (req, res, next) => {
  const start = process.hrtime();
  
  // Interceptar la respuesta
  res.on('finish', () => {
    const [seconds, nanoseconds] = process.hrtime(start);
    const duration = seconds * 1000 + nanoseconds / 1000000; // en milisegundos
    
    // Registrar métricas
    console.log(`Performance: ${req.method} ${req.url} - ${duration.toFixed(2)}ms`);
    
    // Aquí podrías enviar métricas a un sistema de monitoreo
    // como Prometheus, DataDog, etc.
  });
  
  next();
};

// Aplicar métricas de rendimiento
app.use(performanceMetrics);
```

---

## 🧪 Testing del Middleware

### **Testing Básico**

```javascript
// Test del middleware de logging
app.get('/test', (req, res) => {
  res.json({ message: 'Test endpoint' });
});

// Verificar en consola que se ejecute el logging
// Deberías ver: [timestamp] GET /test - 200 - Xms
```

### **Testing de Middleware de Autenticación**

```bash
# Sin token (debería fallar)
curl http://localhost:3000/admin

# Con token (debería funcionar)
curl -H "Authorization: Bearer token123" http://localhost:3000/admin
```

---

## 📚 Próximos Pasos

### **Después de completar el middleware personalizado:**

1. ✅ **Middleware de logging** implementado
2. ✅ **Middleware de autenticación** creado
3. ✅ **Middleware de validación** implementado
4. ✅ **Middleware de rate limiting** configurado
5. ✅ **Middleware de compresión** implementado
6. ✅ **Middleware de seguridad** configurado

### **Próximo paso:**
- [Organizar rutas de manera modular](03-route-organization.md)

---

## 🔗 Recursos Adicionales

### **Documentación:**
- [Express.js Middleware](https://expressjs.com/en/guide/using-middleware.html)
- [JWT Documentation](https://jwt.io/)
- [Joi Validation](https://joi.dev/)

---

*Contenido del Módulo 2: Middleware y Rutas*
*Archivo: 02-custom-middleware.md*
