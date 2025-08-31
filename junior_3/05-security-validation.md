# 🛡️ Seguridad y Validación

## 🎯 Objetivo

Implementar sistemas robustos de seguridad, validación de datos, sanitización, protección contra ataques comunes y auditoría de seguridad para aplicaciones de producción.

---

## 🔒 Seguridad de Base de Datos

### **¿Por qué es importante la seguridad en bases de datos?**

La seguridad en bases de datos es fundamental porque:

✅ **Protege datos sensibles** - Información personal y confidencial  
✅ **Previene ataques** - Inyección SQL, NoSQL injection, XSS  
✅ **Cumple regulaciones** - GDPR, HIPAA, PCI DSS  
✅ **Mantiene integridad** - Datos consistentes y confiables  
✅ **Preserva reputación** - Confianza de usuarios y clientes  

---

## 🚀 Implementación de Seguridad

### **1. Middleware de Seguridad Básica**

```javascript
// src/middleware/securityMiddleware.js
const helmet = require('helmet');
const cors = require('cors');
const rateLimit = require('express-rate-limit');
const mongoSanitize = require('express-mongo-sanitize');
const xss = require('xss-clean');
const hpp = require('hpp');

class SecurityMiddleware {
  /**
   * Configura middleware de seguridad básica
   * @returns {Array} Array de middleware de seguridad
   */
  static getBasicSecurity() {
    return [
      // Headers de seguridad
      helmet({
        contentSecurityPolicy: {
          directives: {
            defaultSrc: ["'self'"],
            styleSrc: ["'self'", "'unsafe-inline'"],
            scriptSrc: ["'self'"],
            imgSrc: ["'self'", "data:", "https:"],
            connectSrc: ["'self'"],
            fontSrc: ["'self'"],
            objectSrc: ["'none'"],
            mediaSrc: ["'self'"],
            frameSrc: ["'none'"]
          }
        },
        hsts: {
          maxAge: 31536000,
          includeSubDomains: true,
          preload: true
        },
        noSniff: true,
        referrerPolicy: { policy: 'strict-origin-when-cross-origin' },
        frameguard: { action: 'deny' },
        xssFilter: true
      }),
      
      // CORS configurado
      cors({
        origin: process.env.ALLOWED_ORIGINS?.split(',') || ['http://localhost:3000'],
        credentials: true,
        methods: ['GET', 'POST', 'PUT', 'DELETE', 'PATCH'],
        allowedHeaders: ['Content-Type', 'Authorization', 'X-Requested-With'],
        exposedHeaders: ['X-Total-Count', 'X-Page-Count']
      }),
      
      // Rate limiting
      rateLimit({
        windowMs: 15 * 60 * 1000, // 15 minutos
        max: 100, // máximo 100 requests por ventana
        message: {
          success: false,
          error: 'Demasiadas requests desde esta IP',
          code: 'RATE_LIMIT_EXCEEDED'
        },
        standardHeaders: true,
        legacyHeaders: false,
        skipSuccessfulRequests: false,
        skipFailedRequests: false
      }),
      
      // Sanitización de MongoDB
      mongoSanitize({
        replaceWith: '_',
        onSanitize: ({ req, key }) => {
          console.warn(`⚠️ Intento de inyección NoSQL detectado: ${key}`);
        }
      }),
      
      // Protección XSS
      xss(),
      
      // Protección contra HTTP Parameter Pollution
      hpp({
        whitelist: ['tags', 'categories'] // Campos permitidos para múltiples valores
      })
    ];
  }
  
  /**
   * Configura middleware de seguridad avanzada
   * @returns {Array} Array de middleware de seguridad avanzada
   */
  static getAdvancedSecurity() {
    return [
      // Rate limiting específico para autenticación
      rateLimit({
        windowMs: 15 * 60 * 1000, // 15 minutos
        max: 5, // máximo 5 intentos de login
        message: {
          success: false,
          error: 'Demasiados intentos de autenticación',
          code: 'AUTH_RATE_LIMIT_EXCEEDED'
        },
        skipSuccessfulRequests: true,
        keyGenerator: (req) => {
          // Usar IP + email para rate limiting de auth
          return req.ip + ':' + (req.body.email || 'unknown');
        }
      }),
      
      // Rate limiting para API
      rateLimit({
        windowMs: 15 * 60 * 1000,
        max: 1000, // 1000 requests por 15 minutos
        message: {
          success: false,
          error: 'Límite de API excedido',
          code: 'API_RATE_LIMIT_EXCEEDED'
        },
        skip: (req) => {
          // Saltar rate limiting para health checks
          return req.path === '/health' || req.path === '/metrics';
        }
      }),
      
      // Headers de seguridad adicionales
      (req, res, next) => {
        // Prevenir clickjacking
        res.setHeader('X-Frame-Options', 'DENY');
        
        // Prevenir MIME type sniffing
        res.setHeader('X-Content-Type-Options', 'nosniff');
        
        // Prevenir XSS
        res.setHeader('X-XSS-Protection', '1; mode=block');
        
        // Política de referrer
        res.setHeader('Referrer-Policy', 'strict-origin-when-cross-origin');
        
        // Política de permisos
        res.setHeader('Permissions-Policy', 'geolocation=(), microphone=(), camera=()');
        
        // Cross-Origin Embedder Policy
        res.setHeader('Cross-Origin-Embedder-Policy', 'require-corp');
        
        next();
      }
    ];
  }
  
  /**
   * Middleware de validación de origen
   * @param {Array} allowedOrigins - Orígenes permitidos
   * @returns {Function} Middleware de validación de origen
   */
  static validateOrigin(allowedOrigins = []) {
    return (req, res, next) => {
      const origin = req.get('Origin');
      
      if (!origin) {
        return next();
      }
      
      if (allowedOrigins.length === 0 || allowedOrigins.includes(origin)) {
        return next();
      }
      
      console.warn(`⚠️ Origen no permitido: ${origin}`);
      
      return res.status(403).json({
        success: false,
        error: 'Origen no permitido',
        code: 'ORIGIN_NOT_ALLOWED'
      });
    };
  }
  
  /**
   * Middleware de validación de IP
   * @param {Array} allowedIPs - IPs permitidas
   * @returns {Function} Middleware de validación de IP
   */
  static validateIP(allowedIPs = []) {
    return (req, res, next) => {
      const clientIP = req.ip || req.connection.remoteAddress;
      
      if (allowedIPs.length === 0) {
        return next();
      }
      
      if (allowedIPs.includes(clientIP)) {
        return next();
      }
      
      console.warn(`⚠️ IP no permitida: ${clientIP}`);
      
      return res.status(403).json({
        success: false,
        error: 'IP no permitida',
        code: 'IP_NOT_ALLOWED'
      });
    };
  }
}

module.exports = SecurityMiddleware;
```

---

## ✅ Validación de Datos

### **1. Esquemas de Validación con Joi**

```javascript
// src/validation/schemas.js
const Joi = require('joi');

class ValidationSchemas {
  /**
   * Esquema de validación para usuarios
   * @returns {Object} Esquema Joi
   */
  static getUserSchema() {
    return Joi.object({
      // Información básica
      firstName: Joi.string()
        .min(2)
        .max(50)
        .pattern(/^[a-zA-ZáéíóúÁÉÍÓÚñÑ\s]+$/)
        .required()
        .messages({
          'string.min': 'El nombre debe tener al menos 2 caracteres',
          'string.max': 'El nombre no puede exceder 50 caracteres',
          'string.pattern.base': 'El nombre solo puede contener letras y espacios',
          'any.required': 'El nombre es requerido'
        }),
      
      lastName: Joi.string()
        .min(2)
        .max(50)
        .pattern(/^[a-zA-ZáéíóúÁÉÍÓÚñÑ\s]+$/)
        .required()
        .messages({
          'string.min': 'El apellido debe tener al menos 2 caracteres',
          'string.max': 'El apellido no puede exceder 50 caracteres',
          'string.pattern.base': 'El apellido solo puede contener letras y espacios',
          'any.required': 'El apellido es requerido'
        }),
      
      email: Joi.string()
        .email({ tlds: { allow: false } })
        .max(255)
        .required()
        .messages({
          'string.email': 'El email debe tener un formato válido',
          'string.max': 'El email no puede exceder 255 caracteres',
          'any.required': 'El email es requerido'
        }),
      
      password: Joi.string()
        .min(8)
        .max(128)
        .pattern(/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]/)
        .required()
        .messages({
          'string.min': 'La contraseña debe tener al menos 8 caracteres',
          'string.max': 'La contraseña no puede exceder 128 caracteres',
          'string.pattern.base': 'La contraseña debe contener al menos una minúscula, una mayúscula, un número y un carácter especial',
          'any.required': 'La contraseña es requerida'
        }),
      
      // Información de contacto
      phone: Joi.string()
        .pattern(/^\+?[1-9]\d{1,14}$/)
        .optional()
        .messages({
          'string.pattern.base': 'El teléfono debe tener un formato válido'
        }),
      
      // Información de ubicación
      address: Joi.object({
        street: Joi.string().max(255).optional(),
        city: Joi.string().max(100).optional(),
        state: Joi.string().max(100).optional(),
        country: Joi.string().max(100).optional(),
        zipCode: Joi.string().max(20).optional()
      }).optional(),
      
      // Configuración de cuenta
      role: Joi.string()
        .valid('user', 'admin', 'moderator')
        .default('user')
        .messages({
          'any.only': 'El rol debe ser user, admin o moderator'
        }),
      
      isActive: Joi.boolean().default(true),
      isVerified: Joi.boolean().default(false),
      
      // Preferencias
      preferences: Joi.object({
        language: Joi.string().valid('es', 'en', 'fr').default('es'),
        timezone: Joi.string().max(50).default('America/Mexico_City'),
        notifications: Joi.object({
          email: Joi.boolean().default(true),
          push: Joi.boolean().default(false),
          sms: Joi.boolean().default(false)
        }).default()
      }).default()
    });
  }
  
  /**
   * Esquema de validación para productos
   * @returns {Object} Esquema Joi
   */
  static getProductSchema() {
    return Joi.object({
      // Información básica
      name: Joi.string()
        .min(3)
        .max(200)
        .required()
        .messages({
          'string.min': 'El nombre debe tener al menos 3 caracteres',
          'string.max': 'El nombre no puede exceder 200 caracteres',
          'any.required': 'El nombre es requerido'
        }),
      
      description: Joi.string()
        .min(10)
        .max(2000)
        .required()
        .messages({
          'string.min': 'La descripción debe tener al menos 10 caracteres',
          'string.max': 'La descripción no puede exceder 2000 caracteres',
          'any.required': 'La descripción es requerida'
        }),
      
      // Precios
      price: Joi.number()
        .positive()
        .precision(2)
        .required()
        .messages({
          'number.base': 'El precio debe ser un número',
          'number.positive': 'El precio debe ser positivo',
          'number.precision': 'El precio debe tener máximo 2 decimales',
          'any.required': 'El precio es requerido'
        }),
      
      comparePrice: Joi.number()
        .positive()
        .precision(2)
        .greater(Joi.ref('price'))
        .optional()
        .messages({
          'number.greater': 'El precio de comparación debe ser mayor al precio actual'
        }),
      
      cost: Joi.number()
        .positive()
        .precision(2)
        .max(Joi.ref('price'))
        .optional()
        .messages({
          'number.max': 'El costo no puede ser mayor al precio de venta'
        }),
      
      // Identificadores
      sku: Joi.string()
        .pattern(/^[A-Z0-9-]+$/)
        .max(50)
        .optional()
        .messages({
          'string.pattern.base': 'El SKU solo puede contener mayúsculas, números y guiones'
        }),
      
      barcode: Joi.string()
        .pattern(/^[0-9]+$/)
        .length(13)
        .optional()
        .messages({
          'string.pattern.base': 'El código de barras solo puede contener números',
          'string.length': 'El código de barras debe tener 13 dígitos'
        }),
      
      // Categorización
      categoryId: Joi.string()
        .pattern(/^[0-9a-fA-F]{24}$/)
        .required()
        .messages({
          'string.pattern.base': 'ID de categoría inválido',
          'any.required': 'La categoría es requerida'
        }),
      
      brandId: Joi.string()
        .pattern(/^[0-9a-fA-F]{24}$/)
        .optional()
        .messages({
          'string.pattern.base': 'ID de marca inválido'
        }),
      
      tags: Joi.array()
        .items(Joi.string().min(2).max(50))
        .max(20)
        .optional()
        .messages({
          'array.max': 'Máximo 20 tags permitidos'
        }),
      
      // Imágenes
      images: Joi.array()
        .items(Joi.string().uri())
        .max(10)
        .optional()
        .messages({
          'array.max': 'Máximo 10 imágenes permitidas'
        }),
      
      // Variantes
      variants: Joi.array()
        .items(Joi.object({
          name: Joi.string().required(),
          value: Joi.string().required(),
          price: Joi.number().positive().precision(2).optional(),
          sku: Joi.string().optional()
        }))
        .max(50)
        .optional()
        .messages({
          'array.max': 'Máximo 50 variantes permitidas'
        }),
      
      // Inventario
      stock: Joi.number()
        .integer()
        .min(0)
        .default(0)
        .messages({
          'number.integer': 'El stock debe ser un número entero',
          'number.min': 'El stock no puede ser negativo'
        }),
      
      lowStockThreshold: Joi.number()
        .integer()
        .min(0)
        .max(Joi.ref('stock'))
        .default(5)
        .messages({
          'number.max': 'El umbral de stock bajo no puede ser mayor al stock actual'
        }),
      
      // Configuración de ventas
      isActive: Joi.boolean().default(true),
      isFeatured: Joi.boolean().default(false),
      allowBackorders: Joi.boolean().default(false),
      
      // Métricas
      viewCount: Joi.number().integer().min(0).default(0),
      purchaseCount: Joi.number().integer().min(0).default(0),
      rating: Joi.number().min(0).max(5).precision(1).default(0)
    });
  }
  
  /**
   * Esquema de validación para paginación
   * @returns {Object} Esquema Joi
   */
  static getPaginationSchema() {
    return Joi.object({
      page: Joi.number()
        .integer()
        .min(1)
        .default(1)
        .messages({
          'number.integer': 'La página debe ser un número entero',
          'number.min': 'La página debe ser mayor a 0'
        }),
      
      limit: Joi.number()
        .integer()
        .min(1)
        .max(100)
        .default(10)
        .messages({
          'number.integer': 'El límite debe ser un número entero',
          'number.min': 'El límite debe ser mayor a 0',
          'number.max': 'El límite no puede exceder 100'
        }),
      
      sort: Joi.string()
        .pattern(/^[a-zA-Z0-9_,-]+$/)
        .max(100)
        .optional()
        .messages({
          'string.pattern.base': 'El ordenamiento contiene caracteres no válidos'
        }),
      
      select: Joi.string()
        .pattern(/^[a-zA-Z0-9_,\s]+$/)
        .max(200)
        .optional()
        .messages({
          'string.pattern.base': 'La selección contiene caracteres no válidos'
        }),
      
      populate: Joi.string()
        .pattern(/^[a-zA-Z0-9_,\s:]+$/)
        .max(200)
        .optional()
        .messages({
          'string.pattern.base': 'La población contiene caracteres no válidos'
        })
    });
  }
}

module.exports = ValidationSchemas;
```

---

## 🧹 Sanitización de Datos

### **1. Middleware de Sanitización**

```javascript
// src/middleware/sanitizationMiddleware.js
const xss = require('xss');
const DOMPurify = require('isomorphic-dompurify');

class SanitizationMiddleware {
  /**
   * Sanitiza datos de entrada básicos
   * @param {Object} options - Opciones de sanitización
   * @returns {Function} Middleware de sanitización
   */
  static sanitizeInput(options = {}) {
    const {
      fields = [],
      removeScripts = true,
      removeStyles = true,
      removeEvents = true
    } = options;
    
    return (req, res, next) => {
      try {
        // Sanitizar body
        if (req.body && typeof req.body === 'object') {
          req.body = this.sanitizeObject(req.body, {
            fields,
            removeScripts,
            removeStyles,
            removeEvents
          });
        }
        
        // Sanitizar query params
        if (req.query && typeof req.query === 'object') {
          req.query = this.sanitizeObject(req.query, {
            fields,
            removeScripts,
            removeStyles,
            removeEvents
          });
        }
        
        // Sanitizar params
        if (req.params && typeof req.params === 'object') {
          req.params = this.sanitizeObject(req.params, {
            fields,
            removeScripts,
            removeStyles,
            removeEvents
          });
        }
        
        next();
      } catch (error) {
        console.error('❌ Error en sanitización:', error);
        next();
      }
    };
  }
  
  /**
   * Sanitiza un objeto completo
   * @param {Object} obj - Objeto a sanitizar
   * @param {Object} options - Opciones de sanitización
   * @returns {Object} Objeto sanitizado
   */
  static sanitizeObject(obj, options = {}) {
    const sanitized = {};
    
    for (const [key, value] of Object.entries(obj)) {
      if (value === null || value === undefined) {
        sanitized[key] = value;
        continue;
      }
      
      if (typeof value === 'string') {
        sanitized[key] = this.sanitizeString(value, options);
      } else if (typeof value === 'object' && !Array.isArray(value)) {
        sanitized[key] = this.sanitizeObject(value, options);
      } else if (Array.isArray(value)) {
        sanitized[key] = value.map(item => {
          if (typeof item === 'string') {
            return this.sanitizeString(item, options);
          } else if (typeof item === 'object') {
            return this.sanitizeObject(item, options);
          }
          return item;
        });
      } else {
        sanitized[key] = value;
      }
    }
    
    return sanitized;
  }
  
  /**
   * Sanitiza una cadena de texto
   * @param {string} str - Cadena a sanitizar
   * @param {Object} options - Opciones de sanitización
   * @returns {string} Cadena sanitizada
   */
  static sanitizeString(str, options = {}) {
    const {
      removeScripts = true,
      removeStyles = true,
      removeEvents = true
    } = options;
    
    if (typeof str !== 'string') {
      return str;
    }
    
    let sanitized = str;
    
    // Remover scripts
    if (removeScripts) {
      sanitized = sanitized.replace(/<script\b[^<]*(?:(?!<\/script>)<[^<]*)*<\/script>/gi, '');
      sanitized = sanitized.replace(/javascript:/gi, '');
      sanitized = sanitized.replace(/on\w+\s*=/gi, '');
    }
    
    // Remover estilos
    if (removeStyles) {
      sanitized = sanitized.replace(/<style\b[^<]*(?:(?!<\/style>)<[^<]*)*<\/style>/gi, '');
      sanitized = sanitized.replace(/style\s*=/gi, '');
    }
    
    // Remover eventos
    if (removeEvents) {
      sanitized = sanitized.replace(/on\w+\s*=\s*["'][^"']*["']/gi, '');
    }
    
    // Sanitización XSS
    sanitized = xss(sanitized, {
      whiteList: {},
      stripIgnoreTag: true,
      stripIgnoreTagBody: ['script', 'style', 'iframe', 'object', 'embed']
    });
    
    // Sanitización con DOMPurify (para HTML)
    if (sanitized.includes('<') || sanitized.includes('>')) {
      sanitized = DOMPurify.sanitize(sanitized, {
        ALLOWED_TAGS: ['b', 'i', 'em', 'strong', 'a', 'p', 'br'],
        ALLOWED_ATTR: ['href', 'target']
      });
    }
    
    return sanitized.trim();
  }
  
  /**
   * Sanitiza campos específicos
   * @param {Array} fields - Campos a sanitizar
   * @returns {Function} Middleware de sanitización específica
   */
  static sanitizeFields(fields = []) {
    return (req, res, next) => {
      try {
        if (req.body && typeof req.body === 'object') {
          for (const field of fields) {
            if (req.body[field] && typeof req.body[field] === 'string') {
              req.body[field] = this.sanitizeString(req.body[field]);
            }
          }
        }
        
        next();
      } catch (error) {
        console.error('❌ Error en sanitización de campos:', error);
        next();
      }
    };
  }
  
  /**
   * Sanitiza emails
   * @returns {Function} Middleware de sanitización de emails
   */
  static sanitizeEmails() {
    return (req, res, next) => {
      try {
        if (req.body && req.body.email) {
          req.body.email = req.body.email.toLowerCase().trim();
        }
        
        if (req.query && req.query.email) {
          req.query.email = req.query.email.toLowerCase().trim();
        }
        
        next();
      } catch (error) {
        console.error('❌ Error en sanitización de emails:', error);
        next();
      }
    };
  }
  
  /**
   * Sanitiza números
   * @returns {Function} Middleware de sanitización de números
   */
  static sanitizeNumbers() {
    return (req, res, next) => {
      try {
        if (req.body && typeof req.body === 'object') {
          for (const [key, value] of Object.entries(req.body)) {
            if (typeof value === 'string' && !isNaN(value) && value.trim() !== '') {
              const num = parseFloat(value);
              if (!isNaN(num)) {
                req.body[key] = num;
              }
            }
          }
        }
        
        next();
      } catch (error) {
        console.error('❌ Error en sanitización de números:', error);
        next();
      }
    };
  }
}

module.exports = SanitizationMiddleware;
```

---

## 🔍 Validación de Middleware

### **1. Middleware de Validación con Joi**

```javascript
// src/middleware/validationMiddleware.js
const Joi = require('joi');

class ValidationMiddleware {
  /**
   * Valida el body de la request
   * @param {Object} schema - Esquema Joi para validación
   * @param {Object} options - Opciones de validación
   * @returns {Function} Middleware de validación
   */
  static validateBody(schema, options = {}) {
    return (req, res, next) => {
      const { error, value } = schema.validate(req.body, {
        abortEarly: false,
        allowUnknown: options.allowUnknown || false,
        stripUnknown: options.stripUnknown || true,
        ...options
      });
      
      if (error) {
        const errorDetails = error.details.map(detail => ({
          field: detail.path.join('.'),
          message: detail.message,
          type: detail.type
        }));
        
        return res.status(400).json({
          success: false,
          error: 'Error de validación',
          details: errorDetails,
          code: 'VALIDATION_ERROR'
        });
      }
      
      // Reemplazar body con datos validados
      req.body = value;
      next();
    };
  }
  
  /**
   * Valida los query parameters
   * @param {Object} schema - Esquema Joi para validación
   * @param {Object} options - Opciones de validación
   * @returns {Function} Middleware de validación
   */
  static validateQuery(schema, options = {}) {
    return (req, res, next) => {
      const { error, value } = schema.validate(req.query, {
        abortEarly: false,
        allowUnknown: options.allowUnknown || false,
        stripUnknown: options.stripUnknown || true,
        ...options
      });
      
      if (error) {
        const errorDetails = error.details.map(detail => ({
          field: detail.path.join('.'),
          message: detail.message,
          type: detail.type
        }));
        
        return res.status(400).json({
          success: false,
          error: 'Error de validación en query parameters',
          details: errorDetails,
          code: 'QUERY_VALIDATION_ERROR'
        });
      }
      
      // Reemplazar query con datos validados
      req.query = value;
      next();
    };
  }
  
  /**
   * Valida los parámetros de la URL
   * @param {Object} schema - Esquema Joi para validación
   * @param {Object} options - Opciones de validación
   * @returns {Function} Middleware de validación
   */
  static validateParams(schema, options = {}) {
    return (req, res, next) => {
      const { error, value } = schema.validate(req.params, {
        abortEarly: false,
        allowUnknown: options.allowUnknown || false,
        stripUnknown: options.stripUnknown || true,
        ...options
      });
      
      if (error) {
        const errorDetails = error.details.map(detail => ({
          field: detail.path.join('.'),
          message: detail.message,
          type: detail.type
        }));
        
        return res.status(400).json({
          success: false,
          error: 'Error de validación en parámetros',
          details: errorDetails,
          code: 'PARAMS_VALIDATION_ERROR'
        });
      }
      
      // Reemplazar params con datos validados
      req.params = value;
      next();
    };
  }
  
  /**
   * Valida headers específicos
   * @param {Object} schema - Esquema Joi para validación
   * @param {Object} options - Opciones de validación
   * @returns {Function} Middleware de validación
   */
  static validateHeaders(schema, options = {}) {
    return (req, res, next) => {
      const { error, value } = schema.validate(req.headers, {
        abortEarly: false,
        allowUnknown: options.allowUnknown || true,
        stripUnknown: options.stripUnknown || false,
        ...options
      });
      
      if (error) {
        const errorDetails = error.details.map(detail => ({
          field: detail.path.join('.'),
          message: detail.message,
          type: detail.type
        }));
        
        return res.status(400).json({
          success: false,
          error: 'Error de validación en headers',
          details: errorDetails,
          code: 'HEADERS_VALIDATION_ERROR'
        });
      }
      
      // Reemplazar headers con datos validados
      req.headers = { ...req.headers, ...value };
      next();
    };
  }
  
  /**
   * Valida archivos
   * @param {Object} options - Opciones de validación
   * @returns {Function} Middleware de validación
   */
  static validateFiles(options = {}) {
    const {
      maxFiles = 10,
      maxFileSize = 5 * 1024 * 1024, // 5MB
      allowedMimeTypes = ['image/jpeg', 'image/png', 'image/gif', 'application/pdf'],
      required = false
    } = options;
    
    return (req, res, next) => {
      try {
        if (!req.files || Object.keys(req.files).length === 0) {
          if (required) {
            return res.status(400).json({
              success: false,
              error: 'Archivos requeridos',
              code: 'FILES_REQUIRED'
            });
          }
          return next();
        }
        
        const files = Array.isArray(req.files) ? req.files : Object.values(req.files);
        
        // Validar número de archivos
        if (files.length > maxFiles) {
          return res.status(400).json({
            success: false,
            error: `Máximo ${maxFiles} archivos permitidos`,
            code: 'TOO_MANY_FILES'
          });
        }
        
        // Validar cada archivo
        for (const file of files) {
          // Validar tamaño
          if (file.size > maxFileSize) {
            return res.status(400).json({
              success: false,
              error: `Archivo ${file.name} excede el tamaño máximo de ${maxFileSize / (1024 * 1024)}MB`,
              code: 'FILE_TOO_LARGE'
            });
          }
          
          // Validar tipo MIME
          if (!allowedMimeTypes.includes(file.mimetype)) {
            return res.status(400).json({
              success: false,
              error: `Tipo de archivo ${file.mimetype} no permitido`,
              code: 'INVALID_FILE_TYPE'
            });
          }
          
          // Validar nombre de archivo
          if (!/^[a-zA-Z0-9._-]+$/.test(file.name)) {
            return res.status(400).json({
              success: false,
              error: `Nombre de archivo ${file.name} contiene caracteres no válidos`,
              code: 'INVALID_FILENAME'
            });
          }
        }
        
        next();
      } catch (error) {
        console.error('❌ Error en validación de archivos:', error);
        
        return res.status(500).json({
          success: false,
          error: 'Error en validación de archivos',
          code: 'FILE_VALIDATION_ERROR'
        });
      }
    };
  }
}

module.exports = ValidationMiddleware;
```

---

## 📚 Próximos Pasos

### **Después de completar la seguridad y validación:**

1. ✅ **Middleware de seguridad básica** implementado
2. ✅ **Esquemas de validación Joi** configurados
3. ✅ **Sanitización de datos** implementada
4. ✅ **Validación de middleware** configurada

### **Próximo paso:**
- [Implementar ejercicios prácticos](06-exercises.md)

---

## 🔗 Recursos Adicionales

### **Documentación:**
- [Joi Validation](https://joi.dev/)
- [Helmet.js](https://helmetjs.github.io/)
- [Express Rate Limit](https://github.com/nfriedly/express-rate-limit)
- [XSS Protection](https://github.com/OWASP/CheatSheetSeries)

---

*Contenido del Módulo 3: Bases de Datos y Autenticación*
*Archivo: 05-security-validation.md*
