# 🔐 Autenticación Avanzada

## 🎯 Objetivo

Implementar sistemas robustos de autenticación JWT, OAuth con proveedores externos, manejo de sesiones avanzado y sistemas de autorización granular para aplicaciones de producción.

---

## 🔑 Sistema JWT Avanzado

### **¿Qué es JWT (JSON Web Token)?**

JWT es un estándar abierto para crear tokens de acceso que permiten la transmisión segura de información entre partes como un objeto JSON. Los tokens JWT están compuestos por tres partes:

1. **Header** - Metadatos del token (tipo y algoritmo de firma)
2. **Payload** - Datos del usuario y claims
3. **Signature** - Firma digital para verificar autenticidad

### **Ventajas de JWT**

✅ **Stateless** - No requiere almacenamiento en servidor  
✅ **Escalable** - Funciona en múltiples servidores  
✅ **Seguro** - Firma digital para verificar integridad  
✅ **Estandarizado** - Implementación consistente  
✅ **Flexible** - Contiene información personalizada  

---

## 🚀 Implementación de JWT

### **1. Configuración Básica**

```javascript
// src/auth/jwtConfig.js
const jwt = require('jsonwebtoken');

const jwtConfig = {
  // Secretos para diferentes tipos de tokens
  secrets: {
    access: process.env.JWT_ACCESS_SECRET || 'your-access-secret-key',
    refresh: process.env.JWT_REFRESH_SECRET || 'your-refresh-secret-key',
    emailVerification: process.env.JWT_EMAIL_VERIFICATION_SECRET || 'your-email-verification-secret',
    passwordReset: process.env.JWT_PASSWORD_RESET_SECRET || 'your-password-reset-secret'
  },
  
  // Configuración de expiración
  expiresIn: {
    access: '15m',        // 15 minutos
    refresh: '7d',        // 7 días
    emailVerification: '24h', // 24 horas
    passwordReset: '1h'   // 1 hora
  },
  
  // Configuración de algoritmos
  algorithms: {
    access: 'HS256',
    refresh: 'HS512',
    emailVerification: 'HS256',
    passwordReset: 'HS256'
  }
};

module.exports = jwtConfig;
```

### **2. Generación de Tokens**

```javascript
// src/auth/tokenGenerator.js
const jwt = require('jsonwebtoken');
const jwtConfig = require('./jwtConfig');

class TokenGenerator {
  /**
   * Genera un token de acceso
   * @param {Object} payload - Datos del usuario
   * @param {Object} options - Opciones adicionales
   * @returns {string} Token JWT
   */
  static generateAccessToken(payload, options = {}) {
    const {
      expiresIn = jwtConfig.expiresIn.access,
      algorithm = jwtConfig.algorithms.access
    } = options;
    
    const tokenPayload = {
      ...payload,
      type: 'access',
      iat: Math.floor(Date.now() / 1000),
      iss: process.env.JWT_ISSUER || 'your-app-name'
    };
    
    return jwt.sign(tokenPayload, jwtConfig.secrets.access, {
      expiresIn,
      algorithm
    });
  }
  
  /**
   * Genera un refresh token
   * @param {Object} payload - Datos del usuario
   * @param {Object} options - Opciones adicionales
   * @returns {string} Token JWT
   */
  static generateRefreshToken(payload, options = {}) {
    const {
      expiresIn = jwtConfig.expiresIn.refresh,
      algorithm = jwtConfig.algorithms.refresh
    } = options;
    
    const tokenPayload = {
      ...payload,
      type: 'refresh',
      iat: Math.floor(Date.now() / 1000),
      iss: process.env.JWT_ISSUER || 'your-app-name'
    };
    
    return jwt.sign(tokenPayload, jwtConfig.secrets.refresh, {
      expiresIn,
      algorithm
    });
  }
  
  /**
   * Genera un token de verificación de email
   * @param {Object} payload - Datos del usuario
   * @returns {string} Token JWT
   */
  static generateEmailVerificationToken(payload) {
    const tokenPayload = {
      ...payload,
      type: 'emailVerification',
      iat: Math.floor(Date.now() / 1000),
      iss: process.env.JWT_ISSUER || 'your-app-name'
    };
    
    return jwt.sign(tokenPayload, jwtConfig.secrets.emailVerification, {
      expiresIn: jwtConfig.expiresIn.emailVerification,
      algorithm: jwtConfig.algorithms.emailVerification
    });
  }
  
  /**
   * Genera un token de reset de contraseña
   * @param {Object} payload - Datos del usuario
   * @returns {string} Token JWT
   */
  static generatePasswordResetToken(payload) {
    const tokenPayload = {
      ...payload,
      type: 'passwordReset',
      iat: Math.floor(Date.now() / 1000),
      iss: process.env.JWT_ISSUER || 'your-app-name'
    };
    
    return jwt.sign(tokenPayload, jwtConfig.secrets.passwordReset, {
      expiresIn: jwtConfig.expiresIn.passwordReset,
      algorithm: jwtConfig.algorithms.passwordReset
    });
  }
  
  /**
   * Genera tokens de acceso y refresh
   * @param {Object} payload - Datos del usuario
   * @returns {Object} Objeto con accessToken y refreshToken
   */
  static generateTokenPair(payload) {
    return {
      accessToken: this.generateAccessToken(payload),
      refreshToken: this.generateRefreshToken(payload)
    };
  }
}

module.exports = TokenGenerator;
```

### **3. Verificación de Tokens**

```javascript
// src/auth/tokenVerifier.js
const jwt = require('jsonwebtoken');
const jwtConfig = require('./jwtConfig');

class TokenVerifier {
  /**
   * Verifica un token de acceso
   * @param {string} token - Token JWT a verificar
   * @returns {Object} Resultado de la verificación
   */
  static verifyAccessToken(token) {
    try {
      const decoded = jwt.verify(token, jwtConfig.secrets.access, {
        algorithms: [jwtConfig.algorithms.access]
      });
      
      // Verificar tipo de token
      if (decoded.type !== 'access') {
        throw new Error('Tipo de token inválido');
      }
      
      // Verificar emisor
      if (decoded.iss !== (process.env.JWT_ISSUER || 'your-app-name')) {
        throw new Error('Emisor de token inválido');
      }
      
      return {
        valid: true,
        decoded,
        error: null
      };
    } catch (error) {
      return {
        valid: false,
        decoded: null,
        error: error.message
      };
    }
  }
  
  /**
   * Verifica un refresh token
   * @param {string} token - Token JWT a verificar
   * @returns {Object} Resultado de la verificación
   */
  static verifyRefreshToken(token) {
    try {
      const decoded = jwt.verify(token, jwtConfig.secrets.refresh, {
        algorithms: [jwtConfig.algorithms.refresh]
      });
      
      // Verificar tipo de token
      if (decoded.type !== 'refresh') {
        throw new Error('Tipo de token inválido');
      }
      
      return {
        valid: true,
        decoded,
        error: null
      };
    } catch (error) {
      return {
        valid: false,
        decoded: null,
        error: error.message
      };
    }
  }
  
  /**
   * Verifica un token de verificación de email
   * @param {string} token - Token JWT a verificar
   * @returns {Object} Resultado de la verificación
   */
  static verifyEmailVerificationToken(token) {
    try {
      const decoded = jwt.verify(token, jwtConfig.secrets.emailVerification, {
        algorithms: [jwtConfig.algorithms.emailVerification]
      });
      
      if (decoded.type !== 'emailVerification') {
        throw new Error('Tipo de token inválido');
      }
      
      return {
        valid: true,
        decoded,
        error: null
      };
    } catch (error) {
      return {
        valid: false,
        decoded: null,
        error: error.message
      };
    }
  }
  
  /**
   * Verifica un token de reset de contraseña
   * @param {string} token - Token JWT a verificar
   * @returns {Object} Resultado de la verificación
   */
  static verifyPasswordResetToken(token) {
    try {
      const decoded = jwt.verify(token, jwtConfig.secrets.passwordReset, {
        algorithms: [jwtConfig.algorithms.passwordReset]
      });
      
      if (decoded.type !== 'passwordReset') {
        throw new Error('Tipo de token inválido');
      }
      
      return {
        valid: true,
        decoded,
        error: null
      };
    } catch (error) {
      return {
        valid: false,
        decoded: null,
        error: error.message
      };
    }
  }
  
  /**
   * Decodifica un token sin verificar (solo para información)
   * @param {string} token - Token JWT a decodificar
   * @returns {Object} Token decodificado
   */
  static decodeToken(token) {
    return jwt.decode(token, { complete: true });
  }
}

module.exports = TokenVerifier;
```

---

## 🔄 Sistema de Refresh Tokens

### **1. Gestión de Refresh Tokens**

```javascript
// src/auth/refreshTokenManager.js
const jwt = require('jsonwebtoken');
const TokenGenerator = require('./tokenGenerator');
const TokenVerifier = require('./tokenVerifier');
const Redis = require('ioredis');

class RefreshTokenManager {
  constructor() {
    this.redis = new Redis(process.env.REDIS_URL);
    this.tokenPrefix = 'refresh_token:';
    this.blacklistPrefix = 'blacklist:';
  }
  
  /**
   * Almacena un refresh token en Redis
   * @param {string} userId - ID del usuario
   * @param {string} refreshToken - Token de refresh
   * @param {number} expiresIn - Tiempo de expiración en segundos
   */
  async storeRefreshToken(userId, refreshToken, expiresIn = 7 * 24 * 60 * 60) {
    const key = `${this.tokenPrefix}${userId}`;
    const tokenData = {
      token: refreshToken,
      createdAt: Date.now(),
      expiresAt: Date.now() + (expiresIn * 1000)
    };
    
    await this.redis.setex(key, expiresIn, JSON.stringify(tokenData));
  }
  
  /**
   * Verifica si un refresh token es válido
   * @param {string} userId - ID del usuario
   * @param {string} refreshToken - Token de refresh
   * @returns {boolean} True si el token es válido
   */
  async validateRefreshToken(userId, refreshToken) {
    const key = `${this.tokenPrefix}${userId}`;
    const storedData = await this.redis.get(key);
    
    if (!storedData) {
      return false;
    }
    
    const tokenData = JSON.parse(storedData);
    
    // Verificar que el token coincida
    if (tokenData.token !== refreshToken) {
      return false;
    }
    
    // Verificar que no haya expirado
    if (Date.now() > tokenData.expiresAt) {
      await this.redis.del(key);
      return false;
    }
    
    return true;
  }
  
  /**
   * Revoca un refresh token
   * @param {string} userId - ID del usuario
   */
  async revokeRefreshToken(userId) {
    const key = `${this.tokenPrefix}${userId}`;
    await this.redis.del(key);
  }
  
  /**
   * Renueva tokens de acceso y refresh
   * @param {string} refreshToken - Token de refresh actual
   * @returns {Object} Nuevos tokens
   */
  async refreshTokens(refreshToken) {
    // Verificar el refresh token
    const verification = TokenVerifier.verifyRefreshToken(refreshToken);
    
    if (!verification.valid) {
      throw new Error('Refresh token inválido');
    }
    
    const { userId } = verification.decoded;
    
    // Verificar que el token esté almacenado
    const isValid = await this.validateRefreshToken(userId, refreshToken);
    
    if (!isValid) {
      throw new Error('Refresh token no encontrado o expirado');
    }
    
    // Generar nuevos tokens
    const newTokens = TokenGenerator.generateTokenPair({
      userId,
      role: verification.decoded.role
    });
    
    // Almacenar el nuevo refresh token
    await this.storeRefreshToken(userId, newTokens.refreshToken);
    
    return newTokens;
  }
  
  /**
   * Agrega un token a la blacklist
   * @param {string} token - Token a blacklistear
   * @param {number} expiresIn - Tiempo de expiración en segundos
   */
  async blacklistToken(token, expiresIn) {
    const key = `${this.blacklistPrefix}${token}`;
    await this.redis.setex(key, expiresIn, '1');
  }
  
  /**
   * Verifica si un token está en la blacklist
   * @param {string} token - Token a verificar
   * @returns {boolean} True si el token está blacklisteado
   */
  async isTokenBlacklisted(token) {
    const key = `${this.blacklistPrefix}${token}`;
    const result = await this.redis.get(key);
    return result === '1';
  }
  
  /**
   * Limpia tokens expirados
   */
  async cleanupExpiredTokens() {
    const keys = await this.redis.keys(`${this.tokenPrefix}*`);
    
    for (const key of keys) {
      const storedData = await this.redis.get(key);
      if (storedData) {
        const tokenData = JSON.parse(storedData);
        if (Date.now() > tokenData.expiresAt) {
          await this.redis.del(key);
        }
      }
    }
  }
}

module.exports = RefreshTokenManager;
```

---

## 🔐 OAuth con Proveedores Externos

### **1. Configuración de OAuth**

```javascript
// src/auth/oauthConfig.js
const passport = require('passport');
const GoogleStrategy = require('passport-google-oauth20').Strategy;
const FacebookStrategy = require('passport-facebook').Strategy;
const GitHubStrategy = require('passport-github2').Strategy;

const oauthConfig = {
  google: {
    clientID: process.env.GOOGLE_CLIENT_ID,
    clientSecret: process.env.GOOGLE_CLIENT_SECRET,
    callbackURL: process.env.GOOGLE_CALLBACK_URL || '/auth/google/callback',
    scope: ['profile', 'email']
  },
  
  facebook: {
    clientID: process.env.FACEBOOK_APP_ID,
    clientSecret: process.env.FACEBOOK_APP_SECRET,
    callbackURL: process.env.FACEBOOK_CALLBACK_URL || '/auth/facebook/callback',
    profileFields: ['id', 'emails', 'name', 'photos']
  },
  
  github: {
    clientID: process.env.GITHUB_CLIENT_ID,
    clientSecret: process.env.GITHUB_CLIENT_SECRET,
    callbackURL: process.env.GITHUB_CALLBACK_URL || '/auth/github/callback',
    scope: ['user:email']
  }
};

module.exports = { oauthConfig };
```

### **2. Estrategias de OAuth**

```javascript
// src/auth/oauthStrategies.js
const passport = require('passport');
const GoogleStrategy = require('passport-google-oauth20').Strategy;
const FacebookStrategy = require('passport-facebook').Strategy;
const GitHubStrategy = require('passport-github2').Strategy;
const User = require('../models/User');
const TokenGenerator = require('./tokenGenerator');

// Estrategia de Google
passport.use(new GoogleStrategy({
  clientID: process.env.GOOGLE_CLIENT_ID,
  clientSecret: process.env.GOOGLE_CLIENT_SECRET,
  callbackURL: '/auth/google/callback'
}, async (accessToken, refreshToken, profile, done) => {
  try {
    // Buscar usuario existente por Google ID
    let user = await User.findOne({ 'oauth.google.id': profile.id });
    
    if (!user) {
      // Buscar por email
      user = await User.findOne({ email: profile.emails[0].value });
      
      if (user) {
        // Agregar información de OAuth a usuario existente
        user.oauth = {
          ...user.oauth,
          google: {
            id: profile.id,
            accessToken,
            refreshToken
          }
        };
        await user.save();
      } else {
        // Crear nuevo usuario
        user = new User({
          email: profile.emails[0].value,
          firstName: profile.name.givenName,
          lastName: profile.name.familyName,
          avatar: profile.photos[0].value,
          isVerified: true,
          oauth: {
            google: {
              id: profile.id,
              accessToken,
              refreshToken
            }
          }
        });
        await user.save();
      }
    }
    
    return done(null, user);
  } catch (error) {
    return done(error, null);
  }
}));

// Estrategia de Facebook
passport.use(new FacebookStrategy({
  clientID: process.env.FACEBOOK_APP_ID,
  clientSecret: process.env.FACEBOOK_APP_SECRET,
  callbackURL: '/auth/facebook/callback',
  profileFields: ['id', 'emails', 'name', 'photos']
}, async (accessToken, refreshToken, profile, done) => {
  try {
    let user = await User.findOne({ 'oauth.facebook.id': profile.id });
    
    if (!user) {
      user = await User.findOne({ email: profile.emails[0].value });
      
      if (user) {
        user.oauth = {
          ...user.oauth,
          facebook: {
            id: profile.id,
            accessToken,
            refreshToken
          }
        };
        await user.save();
      } else {
        user = new User({
          email: profile.emails[0].value,
          firstName: profile.name.givenName,
          lastName: profile.name.familyName,
          avatar: profile.photos[0].value,
          isVerified: true,
          oauth: {
            facebook: {
              id: profile.id,
              accessToken,
              refreshToken
            }
          }
        });
        await user.save();
      }
    }
    
    return done(null, user);
  } catch (error) {
    return done(error, null);
  }
}));

// Estrategia de GitHub
passport.use(new GitHubStrategy({
  clientID: process.env.GITHUB_CLIENT_ID,
  clientSecret: process.env.GITHUB_CLIENT_SECRET,
  callbackURL: '/auth/github/callback',
  scope: ['user:email']
}, async (accessToken, refreshToken, profile, done) => {
  try {
    let user = await User.findOne({ 'oauth.github.id': profile.id });
    
    if (!user) {
      // GitHub puede no proporcionar email público
      const email = profile.emails?.[0]?.value;
      
      if (email) {
        user = await User.findOne({ email });
      }
      
      if (user) {
        user.oauth = {
          ...user.oauth,
          github: {
            id: profile.id,
            accessToken,
            refreshToken
          }
        };
        await user.save();
      } else {
        user = new User({
          email: email || `github-${profile.id}@example.com`,
          firstName: profile.displayName || profile.username,
          lastName: '',
          avatar: profile.photos[0].value,
          isVerified: !!email,
          oauth: {
            github: {
              id: profile.id,
              accessToken,
              refreshToken
            }
          }
        });
        await user.save();
      }
    }
    
    return done(null, user);
  } catch (error) {
    return done(error, null);
  }
}));

// Serialización del usuario
passport.serializeUser((user, done) => {
  done(null, user.id);
});

// Deserialización del usuario
passport.deserializeUser(async (id, done) => {
  try {
    const user = await User.findById(id);
    done(null, user);
  } catch (error) {
    done(error, null);
  }
});

module.exports = passport;
```

---

## 🗂️ Manejo de Sesiones Avanzado

### **1. Configuración de Sesiones con Redis**

```javascript
// src/auth/sessionManager.js
const session = require('express-session');
const RedisStore = require('connect-redis').default;
const Redis = require('ioredis');

class SessionManager {
  constructor() {
    this.redis = new Redis(process.env.REDIS_URL);
    this.sessionStore = new RedisStore({ client: this.redis });
  }
  
  /**
   * Configura el middleware de sesiones
   * @returns {Function} Middleware de sesiones
   */
  getSessionMiddleware() {
    return session({
      store: this.sessionStore,
      secret: process.env.SESSION_SECRET || 'your-session-secret',
      name: 'sessionId', // Cambiar nombre por defecto
      resave: false,
      saveUninitialized: false,
      cookie: {
        secure: process.env.NODE_ENV === 'production',
        httpOnly: true,
        maxAge: 24 * 60 * 60 * 1000, // 24 horas
        sameSite: 'strict',
        domain: process.env.COOKIE_DOMAIN
      },
      
      // Configuración de seguridad
      rolling: true, // Renovar cookie en cada request
      unset: 'destroy', // Eliminar sesión al cerrar navegador
      
      // Configuración de Redis
      ttl: 24 * 60 * 60, // 24 horas en segundos
      
      // Configuración de logging
      logErrors: process.env.NODE_ENV === 'development'
    });
  }
  
  /**
   * Crea una sesión para un usuario
   * @param {Object} req - Request object
   * @param {Object} user - Usuario a autenticar
   */
  createSession(req, user) {
    req.session.userId = user.id;
    req.session.userEmail = user.email;
    req.session.userRole = user.role;
    req.session.loginTime = Date.now();
    req.session.userAgent = req.get('User-Agent');
    req.session.ip = req.ip;
    
    // Información adicional de seguridad
    req.session.lastActivity = Date.now();
    req.session.isAuthenticated = true;
  }
  
  /**
   * Destruye la sesión actual
   * @param {Object} req - Request object
   */
  destroySession(req) {
    return new Promise((resolve, reject) => {
      req.session.destroy((err) => {
        if (err) {
          reject(err);
        } else {
          resolve();
        }
      });
    });
  }
  
  /**
   * Verifica si una sesión es válida
   * @param {Object} req - Request object
   * @returns {boolean} True si la sesión es válida
   */
  isSessionValid(req) {
    if (!req.session || !req.session.userId) {
      return false;
    }
    
    // Verificar tiempo de inactividad
    const maxInactivity = 30 * 60 * 1000; // 30 minutos
    if (Date.now() - req.session.lastActivity > maxInactivity) {
      return false;
    }
    
    // Actualizar tiempo de actividad
    req.session.lastActivity = Date.now();
    
    return true;
  }
  
  /**
   * Obtiene información de la sesión
   * @param {string} sessionId - ID de la sesión
   * @returns {Object} Información de la sesión
   */
  async getSessionInfo(sessionId) {
    try {
      const sessionData = await this.sessionStore.get(sessionId);
      return sessionData;
    } catch (error) {
      console.error('Error obteniendo información de sesión:', error);
      return null;
    }
  }
  
  /**
   * Invalida todas las sesiones de un usuario
   * @param {string} userId - ID del usuario
   */
  async invalidateUserSessions(userId) {
    try {
      const sessions = await this.sessionStore.all();
      
      for (const [sessionId, sessionData] of Object.entries(sessions)) {
        if (sessionData.userId === userId) {
          await this.sessionStore.destroy(sessionId);
        }
      }
    } catch (error) {
      console.error('Error invalidando sesiones del usuario:', error);
    }
  }
  
  /**
   * Limpia sesiones expiradas
   */
  async cleanupExpiredSessions() {
    try {
      const sessions = await this.sessionStore.all();
      const now = Date.now();
      
      for (const [sessionId, sessionData] of Object.entries(sessions)) {
        if (sessionData.lastActivity && (now - sessionData.lastActivity) > (24 * 60 * 60 * 1000)) {
          await this.sessionStore.destroy(sessionId);
        }
      }
    } catch (error) {
      console.error('Error limpiando sesiones expiradas:', error);
    }
  }
}

module.exports = SessionManager;
```

---

## 🛡️ Middleware de Autenticación

### **1. Middleware de Autenticación JWT**

```javascript
// src/middleware/authMiddleware.js
const TokenVerifier = require('../auth/tokenVerifier');
const RefreshTokenManager = require('../auth/refreshTokenManager');

class AuthMiddleware {
  /**
   * Middleware de autenticación JWT
   * @param {Object} options - Opciones de configuración
   * @returns {Function} Middleware de autenticación
   */
  static authenticateJWT(options = {}) {
    const {
      required = true,
      allowRefresh = false,
      checkBlacklist = true
    } = options;
    
    return async (req, res, next) => {
      try {
        const authHeader = req.headers.authorization;
        const token = authHeader && authHeader.split(' ')[1];
        
        if (!token) {
          if (required) {
            return res.status(401).json({
              success: false,
              error: 'Token de acceso requerido',
              code: 'MISSING_TOKEN'
            });
          }
          return next();
        }
        
        // Verificar blacklist si está habilitado
        if (checkBlacklist) {
          const refreshTokenManager = new RefreshTokenManager();
          const isBlacklisted = await refreshTokenManager.isTokenBlacklisted(token);
          
          if (isBlacklisted) {
            return res.status(401).json({
              success: false,
              error: 'Token revocado',
              code: 'TOKEN_REVOKED'
            });
          }
        }
        
        // Verificar token
        const verification = TokenVerifier.verifyAccessToken(token);
        
        if (!verification.valid) {
          if (required) {
            return res.status(401).json({
              success: false,
              error: verification.error,
              code: 'INVALID_TOKEN'
            });
          }
          return next();
        }
        
        // Agregar información del usuario al request
        req.user = verification.decoded;
        req.userId = verification.decoded.userId;
        req.userRole = verification.decoded.role;
        req.tokenType = verification.decoded.type;
        
        next();
      } catch (error) {
        if (required) {
          return res.status(401).json({
            success: false,
            error: 'Error de autenticación',
            code: 'AUTH_ERROR'
          });
        }
        next();
      }
    };
  }
  
  /**
   * Middleware de autenticación de sesión
   * @param {Object} options - Opciones de configuración
   * @returns {Function} Middleware de autenticación
   */
  static authenticateSession(options = {}) {
    const { required = true } = options;
    
    return (req, res, next) => {
      if (!req.session || !req.session.userId) {
        if (required) {
          return res.status(401).json({
            success: false,
            error: 'Sesión no válida',
            code: 'INVALID_SESSION'
          });
        }
        return next();
      }
      
      // Agregar información del usuario al request
      req.user = {
        id: req.session.userId,
        email: req.session.userEmail,
        role: req.session.userRole
      };
      
      req.userId = req.session.userId;
      req.userRole = req.session.userRole;
      
      next();
    };
  }
  
  /**
   * Middleware de autenticación híbrida (JWT o sesión)
   * @param {Object} options - Opciones de configuración
   * @returns {Function} Middleware de autenticación
   */
  static authenticateHybrid(options = {}) {
    const { required = true } = options;
    
    return async (req, res, next) => {
      // Intentar autenticación JWT primero
      const authHeader = req.headers.authorization;
      const token = authHeader && authHeader.split(' ')[1];
      
      if (token) {
        try {
          const verification = TokenVerifier.verifyAccessToken(token);
          
          if (verification.valid) {
            req.user = verification.decoded;
            req.userId = verification.decoded.userId;
            req.userRole = verification.decoded.role;
            req.tokenType = verification.decoded.type;
            return next();
          }
        } catch (error) {
          // Continuar con autenticación de sesión
        }
      }
      
      // Intentar autenticación de sesión
      if (req.session && req.session.userId) {
        req.user = {
          id: req.session.userId,
          email: req.session.userEmail,
          role: req.session.userRole
        };
        
        req.userId = req.session.userId;
        req.userRole = req.session.userRole;
        return next();
      }
      
      // Si no se pudo autenticar
      if (required) {
        return res.status(401).json({
          success: false,
          error: 'Autenticación requerida',
          code: 'AUTHENTICATION_REQUIRED'
        });
      }
      
      next();
    };
  }
}

module.exports = AuthMiddleware;
```

---

## 📚 Próximos Pasos

### **Después de completar la autenticación avanzada:**

1. ✅ **Sistema JWT completo** implementado
2. ✅ **Refresh tokens** configurados
3. ✅ **OAuth con proveedores externos** implementado
4. ✅ **Manejo de sesiones avanzado** configurado

### **Próximo paso:**
- [Implementar operaciones CRUD](04-crud-operations.md)

---

## 🔗 Recursos Adicionales

### **Documentación:**
- [JWT Documentation](https://jwt.io/)
- [Passport.js Documentation](http://www.passportjs.org/)
- [Express Session](https://github.com/expressjs/session)
- [Redis Documentation](https://redis.io/documentation)

---

*Contenido del Módulo 3: Bases de Datos y Autenticación*
*Archivo: 03-advanced-authentication.md*
