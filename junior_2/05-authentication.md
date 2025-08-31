# 🔐 Autenticación y Autorización

## 🎯 Objetivo

Implementar sistemas robustos de autenticación JWT, manejo de sesiones, autorización por roles y medidas de seguridad avanzadas.

---

## 🔑 Sistema JWT Completo

### **1. Generación y Verificación de Tokens**

```javascript
const jwt = require('jsonwebtoken');
const bcrypt = require('bcrypt');

// Generar tokens
const generateTokens = (userId, options = {}) => {
  const {
    accessTokenExpiry = '15m',
    refreshTokenExpiry = '7d',
    additionalPayload = {}
  } = options;
  
  const accessToken = jwt.sign(
    { 
      userId, 
      type: 'access',
      ...additionalPayload
    },
    process.env.JWT_SECRET,
    { expiresIn: accessTokenExpiry }
  );
  
  const refreshToken = jwt.sign(
    { 
      userId, 
      type: 'refresh',
      ...additionalPayload
    },
    process.env.JWT_REFRESH_SECRET,
    { expiresIn: refreshTokenExpiry }
  );
  
  return { accessToken, refreshToken };
};

// Verificar token de acceso
const verifyAccessToken = (token) => {
  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    
    if (decoded.type !== 'access') {
      throw new Error('Tipo de token inválido');
    }
    
    return decoded;
  } catch (error) {
    throw new Error('Token inválido o expirado');
  }
};

// Verificar refresh token
const verifyRefreshToken = (token) => {
  try {
    const decoded = jwt.verify(token, process.env.JWT_REFRESH_SECRET);
    
    if (decoded.type !== 'refresh') {
      throw new Error('Tipo de token inválido');
    }
    
    return decoded;
  } catch (error) {
    throw new Error('Refresh token inválido o expirado');
  }
};
```

### **2. Middleware de Autenticación JWT**

```javascript
const authenticateToken = (req, res, next) => {
  try {
    const authHeader = req.headers.authorization;
    const token = authHeader && authHeader.split(' ')[1];
    
    if (!token) {
      return res.status(401).json({
        success: false,
        error: 'Token de acceso requerido',
        code: 'MISSING_TOKEN'
      });
    }
    
    const decoded = verifyAccessToken(token);
    req.user = decoded;
    
    // Agregar información adicional del usuario
    req.userId = decoded.userId;
    req.userRole = decoded.role;
    req.tokenType = decoded.type;
    
    next();
  } catch (error) {
    return res.status(401).json({
      success: false,
      error: error.message,
      code: 'INVALID_TOKEN'
    });
  }
};

// Middleware de autenticación opcional
const optionalAuth = (req, res, next) => {
  try {
    const authHeader = req.headers.authorization;
    const token = authHeader && authHeader.split(' ')[1];
    
    if (token) {
      const decoded = verifyAccessToken(token);
      req.user = decoded;
      req.userId = decoded.userId;
      req.userRole = decoded.role;
    }
    
    next();
  } catch (error) {
    // Si hay error, continuar sin autenticación
    next();
  }
};
```

### **3. Middleware de Autorización por Roles**

```javascript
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
        code: 'INSUFFICIENT_PERMISSIONS',
        requiredRoles: roles,
        userRole: req.user.role
      });
    }
    
    next();
  };
};

// Middleware de autorización con permisos específicos
const authorizeWithPermissions = (requiredPermissions) => {
  return (req, res, next) => {
    if (!req.user) {
      return res.status(401).json({
        success: false,
        error: 'Usuario no autenticado',
        code: 'NOT_AUTHENTICATED'
      });
    }
    
    const userPermissions = req.user.permissions || [];
    const hasAllPermissions = requiredPermissions.every(permission => 
      userPermissions.includes(permission)
    );
    
    if (!hasAllPermissions) {
      return res.status(403).json({
        success: false,
        error: 'Permisos insuficientes',
        code: 'INSUFFICIENT_PERMISSIONS',
        requiredPermissions,
        userPermissions
      });
    }
    
    next();
  };
};
```

---

## 🔄 Manejo de Refresh Tokens

### **1. Sistema de Refresh Tokens**

```javascript
const refreshAccessToken = async (req, res) => {
  try {
    const { refreshToken } = req.body;
    
    if (!refreshToken) {
      return res.status(400).json({
        success: false,
        error: 'Refresh token requerido',
        code: 'MISSING_REFRESH_TOKEN'
      });
    }
    
    // Verificar refresh token
    const decoded = verifyRefreshToken(refreshToken);
    
    // Verificar si el usuario existe y está activo
    const user = await findUserById(decoded.userId);
    if (!user || !user.isActive) {
      return res.status(401).json({
        success: false,
        error: 'Usuario no válido',
        code: 'INVALID_USER'
      });
    }
    
    // Generar nuevos tokens
    const newTokens = generateTokens(user.id, {
      additionalPayload: { role: user.role }
    });
    
    res.json({
      success: true,
      message: 'Token renovado exitosamente',
      data: {
        accessToken: newTokens.accessToken,
        refreshToken: newTokens.refreshToken,
        user: {
          id: user.id,
          email: user.email,
          role: user.role
        }
      }
    });
    
  } catch (error) {
    res.status(401).json({
      success: false,
      error: 'Refresh token inválido',
      code: 'INVALID_REFRESH_TOKEN'
    });
  }
};

// Ruta para renovar tokens
app.post('/auth/refresh', refreshAccessToken);
```

### **2. Blacklist de Tokens**

```javascript
const Redis = require('ioredis');
const redis = new Redis(process.env.REDIS_URL);

// Agregar token a blacklist
const blacklistToken = async (token, expiresIn) => {
  try {
    // Calcular tiempo de expiración
    const decoded = jwt.decode(token);
    const expiresAt = decoded.exp * 1000; // Convertir a milisegundos
    const ttl = Math.ceil((expiresAt - Date.now()) / 1000);
    
    if (ttl > 0) {
      await redis.setex(`blacklist:${token}`, ttl, '1');
    }
    
    return true;
  } catch (error) {
    console.error('Error blacklisting token:', error);
    return false;
  }
};

// Verificar si token está en blacklist
const isTokenBlacklisted = async (token) => {
  try {
    const result = await redis.get(`blacklist:${token}`);
    return result === '1';
  } catch (error) {
    console.error('Error checking blacklist:', error);
    return false;
  }
};

// Middleware para verificar blacklist
const checkBlacklist = async (req, res, next) => {
  try {
    const token = req.headers.authorization?.split(' ')[1];
    
    if (token) {
      const isBlacklisted = await isTokenBlacklisted(token);
      
      if (isBlacklisted) {
        return res.status(401).json({
          success: false,
          error: 'Token revocado',
          code: 'TOKEN_REVOKED'
        });
      }
    }
    
    next();
  } catch (error) {
    next(error);
  }
};
```

---

## 🗂️ Manejo de Sesiones

### **1. Configuración de Sesiones con Redis**

```javascript
const session = require('express-session');
const RedisStore = require('connect-redis').default;

// Configurar Redis
const redisClient = redis.createClient({
  host: process.env.REDIS_HOST,
  port: process.env.REDIS_PORT,
  password: process.env.REDIS_PASSWORD
});

// Configurar sesiones
app.use(session({
  store: new RedisStore({ client: redisClient }),
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  cookie: {
    secure: process.env.NODE_ENV === 'production',
    httpOnly: true,
    maxAge: 24 * 60 * 60 * 1000, // 24 horas
    sameSite: 'strict'
  },
  name: 'sessionId' // Cambiar nombre por defecto
}));

// Middleware de autenticación con sesiones
const requireAuth = (req, res, next) => {
  if (!req.session.userId) {
    return res.status(401).json({
      success: false,
      error: 'Sesión no válida',
      code: 'INVALID_SESSION'
    });
  }
  
  next();
};

// Middleware de autorización por rol con sesiones
const requireRole = (role) => {
  return (req, res, next) => {
    if (!req.session.userRole || req.session.userRole !== role) {
      return res.status(403).json({
        success: false,
        error: 'Permisos insuficientes',
        code: 'INSUFFICIENT_PERMISSIONS'
      });
    }
    
    next();
  };
};
```

### **2. Login y Logout con Sesiones**

```javascript
// Login con sesiones
app.post('/auth/login', async (req, res) => {
  try {
    const { email, password } = req.body;
    
    // Verificar credenciales
    const user = await findUserByEmail(email);
    if (!user || !await bcrypt.compare(password, user.password)) {
      return res.status(401).json({
        success: false,
        error: 'Credenciales inválidas',
        code: 'INVALID_CREDENTIALS'
      });
    }
    
    // Verificar si el usuario está activo
    if (!user.isActive) {
      return res.status(401).json({
        success: false,
        error: 'Cuenta desactivada',
        code: 'ACCOUNT_DEACTIVATED'
      });
    }
    
    // Crear sesión
    req.session.userId = user.id;
    req.session.userEmail = user.email;
    req.session.userRole = user.role;
    req.session.loginTime = Date.now();
    
    res.json({
      success: true,
      message: 'Login exitoso',
      data: {
        user: {
          id: user.id,
          email: user.email,
          role: user.role
        },
        sessionId: req.sessionID
      }
    });
    
  } catch (error) {
    res.status(500).json({
      success: false,
      error: 'Error en el servidor',
      code: 'SERVER_ERROR'
    });
  }
});

// Logout
app.post('/auth/logout', (req, res) => {
  req.session.destroy((err) => {
    if (err) {
      return res.status(500).json({
        success: false,
        error: 'Error al cerrar sesión',
        code: 'LOGOUT_ERROR'
      });
    }
    
    res.json({
      success: true,
      message: 'Sesión cerrada exitosamente'
    });
  });
});
```

---

## 🔒 Medidas de Seguridad

### **1. Rate Limiting para Autenticación**

```javascript
const rateLimit = require('express-rate-limit');

// Rate limiting para login
const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutos
  max: 5, // máximo 5 intentos
  message: {
    success: false,
    error: 'Demasiados intentos de login, intenta más tarde',
    code: 'RATE_LIMIT_EXCEEDED',
    retryAfter: '15 minutes'
  },
  skipSuccessfulRequests: true,
  keyGenerator: (req) => req.ip, // Limitar por IP
  handler: (req, res) => {
    res.status(429).json({
      success: false,
      error: 'Demasiados intentos de login, intenta más tarde',
      code: 'RATE_LIMIT_EXCEEDED',
      retryAfter: '15 minutes'
    });
  }
});

// Rate limiting para registro
const registerLimiter = rateLimit({
  windowMs: 60 * 60 * 1000, // 1 hora
  max: 3, // máximo 3 registros por hora
  message: {
    success: false,
    error: 'Demasiados intentos de registro, intenta más tarde',
    code: 'RATE_LIMIT_EXCEEDED',
    retryAfter: '1 hour'
  },
  keyGenerator: (req) => req.ip
});

// Aplicar limiters
app.use('/auth/login', loginLimiter);
app.use('/auth/register', registerLimiter);
```

### **2. Middleware de Seguridad de Headers**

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
  
  // Headers específicos de autenticación
  res.setHeader('X-Auth-Required', req.authRequired ? 'true' : 'false');
  
  next();
};

// Middleware de validación de origen
const validateOrigin = (allowedOrigins = []) => {
  return (req, res, next) => {
    const origin = req.headers.origin;
    
    if (origin && !allowedOrigins.includes(origin)) {
      return res.status(403).json({
        success: false,
        error: 'Origen no permitido',
        code: 'ORIGIN_NOT_ALLOWED'
      });
    }
    
    next();
  };
};
```

---

## 🧪 Testing de Autenticación

### **1. Testing con Postman**

```bash
# Test de login
POST /api/auth/login
Content-Type: application/json
Body: {
  "email": "test@test.com",
  "password": "password123"
}

# Test de ruta protegida
GET /api/usuarios/perfil
Authorization: Bearer <access_token>

# Test de refresh token
POST /api/auth/refresh
Content-Type: application/json
Body: {
  "refreshToken": "<refresh_token>"
}
```

### **2. Testing con curl**

```bash
# Login
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@test.com","password":"password123"}'

# Acceso a ruta protegida
curl -H "Authorization: Bearer <token>" \
  http://localhost:3000/api/usuarios/perfil

# Refresh token
curl -X POST http://localhost:3000/api/auth/refresh \
  -H "Content-Type: application/json" \
  -d '{"refreshToken":"<refresh_token>"}'
```

---

## 📚 Próximos Pasos

### **Después de completar la autenticación:**

1. ✅ **Sistema JWT** implementado completamente
2. ✅ **Refresh tokens** configurados
3. ✅ **Blacklist de tokens** implementada
4. ✅ **Manejo de sesiones** configurado
5. ✅ **Medidas de seguridad** implementadas

### **Próximo paso:**
- [Implementar validación y sanitización](06-validation.md)

---

## 🔗 Recursos Adicionales

### **Documentación:**
- [JWT Documentation](https://jwt.io/)
- [Express Session](https://github.com/expressjs/session)
- [Connect Redis](https://github.com/tj/connect-redis)

---

*Contenido del Módulo 2: Middleware y Rutas*
*Archivo: 05-authentication.md*
