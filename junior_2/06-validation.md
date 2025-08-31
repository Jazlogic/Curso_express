# ✅ Validación y Sanitización

## 🎯 Objetivo

Implementar sistemas robustos de validación de datos, sanitización contra ataques XSS y validación personalizada para garantizar la integridad y seguridad de los datos.

---

## 🔍 Validación con Joi

### **1. Configuración Básica de Joi**

```javascript
const Joi = require('joi');

// Configuración global de Joi
const joiOptions = {
  abortEarly: false, // Mostrar todos los errores
  allowUnknown: false, // No permitir campos desconocidos
  stripUnknown: true, // Eliminar campos no validados
  convert: true, // Convertir tipos cuando sea posible
  presence: 'required' // Campos requeridos por defecto
};

// Configurar Joi con opciones globales
Joi.validate = (value, schema, options = {}) => {
  return schema.validate(value, { ...joiOptions, ...options });
};
```

### **2. Esquemas de Validación Comunes**

```javascript
// Esquema base para usuarios
const userSchema = Joi.object({
  email: Joi.string()
    .email({ tlds: { allow: false } })
    .required()
    .messages({
      'string.email': 'El email debe tener un formato válido',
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
  
  age: Joi.number()
    .integer()
    .min(13)
    .max(120)
    .optional()
    .messages({
      'number.base': 'La edad debe ser un número',
      'number.integer': 'La edad debe ser un número entero',
      'number.min': 'La edad mínima es 13 años',
      'number.max': 'La edad máxima es 120 años'
    }),
  
  role: Joi.string()
    .valid('user', 'admin', 'moderator')
    .default('user')
    .messages({
      'any.only': 'El rol debe ser user, admin o moderator'
    })
});

// Esquema para productos
const productSchema = Joi.object({
  name: Joi.string()
    .min(3)
    .max(100)
    .trim()
    .required()
    .messages({
      'string.min': 'El nombre del producto debe tener al menos 3 caracteres',
      'string.max': 'El nombre del producto no puede exceder 100 caracteres',
      'any.required': 'El nombre del producto es requerido'
    }),
  
  description: Joi.string()
    .min(10)
    .max(1000)
    .trim()
    .optional()
    .messages({
      'string.min': 'La descripción debe tener al menos 10 caracteres',
      'string.max': 'La descripción no puede exceder 1000 caracteres'
    }),
  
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
  
  category: Joi.string()
    .valid('electronics', 'clothing', 'books', 'home', 'sports')
    .required()
    .messages({
      'any.only': 'La categoría debe ser una de las opciones válidas',
      'any.required': 'La categoría es requerida'
    }),
  
  stock: Joi.number()
    .integer()
    .min(0)
    .default(0)
    .messages({
      'number.base': 'El stock debe ser un número',
      'number.integer': 'El stock debe ser un número entero',
      'number.min': 'El stock no puede ser negativo'
    }),
  
  tags: Joi.array()
    .items(Joi.string().min(2).max(20))
    .max(10)
    .optional()
    .messages({
      'array.max': 'No se pueden agregar más de 10 etiquetas',
      'string.min': 'Cada etiqueta debe tener al menos 2 caracteres',
      'string.max': 'Cada etiqueta no puede exceder 20 caracteres'
    })
});
```

### **3. Middleware de Validación**

```javascript
// Middleware de validación genérico
const validate = (schema, property = 'body') => {
  return (req, res, next) => {
    const { error, value } = schema.validate(req[property]);
    
    if (error) {
      const errorDetails = error.details.map(detail => ({
        field: detail.path.join('.'),
        message: detail.message,
        type: detail.type
      }));
      
      return res.status(400).json({
        success: false,
        error: 'Datos de entrada inválidos',
        code: 'VALIDATION_ERROR',
        details: errorDetails
      });
    }
    
    // Sanitizar y asignar datos validados
    req[property] = value;
    next();
  };
};

// Middleware de validación específico para body
const validateBody = (schema) => validate(schema, 'body');

// Middleware de validación para query parameters
const validateQuery = (schema) => validate(schema, 'query');

// Middleware de validación para parámetros de ruta
const validateParams = (schema) => validate(schema, 'params');

// Aplicar validación en rutas
app.post('/usuarios', validateBody(userSchema), createUser);
app.get('/productos', validateQuery(productQuerySchema), getProducts);
app.get('/usuarios/:id', validateParams(userIdSchema), getUserById);
```

---

## 🧹 Sanitización de Datos

### **1. Sanitización Básica**

```javascript
const xss = require('xss');

// Función de sanitización básica
const sanitizeString = (str) => {
  if (typeof str !== 'string') return str;
  
  return xss(str, {
    whiteList: {}, // No permitir HTML
    stripIgnoreTag: true, // Eliminar tags no permitidos
    stripIgnoreTagBody: ['script'] // Eliminar contenido de script tags
  });
};

// Sanitizar objeto completo
const sanitizeObject = (obj) => {
  if (Array.isArray(obj)) {
    return obj.map(item => sanitizeObject(item));
  }
  
  if (obj !== null && typeof obj === 'object') {
    const sanitized = {};
    for (const [key, value] of Object.entries(obj)) {
      sanitized[key] = sanitizeObject(value);
    }
    return sanitized;
  }
  
  if (typeof obj === 'string') {
    return sanitizeString(obj);
  }
  
  return obj;
};

// Middleware de sanitización automática
const sanitizeData = (req, res, next) => {
  if (req.body) {
    req.body = sanitizeObject(req.body);
  }
  
  if (req.query) {
    req.query = sanitizeObject(req.query);
  }
  
  next();
};
```

### **2. Sanitización Avanzada con RegEx**

```javascript
// Patrones de sanitización
const sanitizationPatterns = {
  // Eliminar caracteres especiales peligrosos
  removeSpecialChars: /[<>\"'&]/g,
  
  // Solo permitir letras, números y espacios
  alphanumeric: /[^a-zA-Z0-9\s]/g,
  
  // Solo permitir letras y espacios
  lettersOnly: /[^a-zA-ZáéíóúÁÉÍÓÚñÑ\s]/g,
  
  // Solo permitir números
  numbersOnly: /[^0-9]/g,
  
  // Solo permitir números decimales
  decimalNumbers: /[^0-9.]/g,
  
  // Eliminar múltiples espacios
  multipleSpaces: /\s+/g,
  
  // Eliminar espacios al inicio y final
  trimSpaces: /^\s+|\s+$/g
};

// Función de sanitización con patrones
const sanitizeWithPattern = (str, pattern) => {
  if (typeof str !== 'string') return str;
  
  return str
    .replace(pattern, '')
    .replace(sanitizationPatterns.multipleSpaces, ' ')
    .replace(sanitizationPatterns.trimSpaces, '');
};

// Sanitización específica por tipo de campo
const sanitizeField = (value, fieldType) => {
  switch (fieldType) {
    case 'name':
      return sanitizeWithPattern(value, sanitizationPatterns.lettersOnly);
    
    case 'email':
      return value.toLowerCase().trim();
    
    case 'phone':
      return sanitizeWithPattern(value, sanitizationPatterns.numbersOnly);
    
    case 'price':
      return sanitizeWithPattern(value, sanitizationPatterns.decimalNumbers);
    
    case 'description':
      return sanitizeString(value);
    
    default:
      return sanitizeString(value);
  }
};

// Middleware de sanitización específica
const sanitizeFields = (fieldTypes) => {
  return (req, res, next) => {
    if (req.body) {
      for (const [field, type] of Object.entries(fieldTypes)) {
        if (req.body[field]) {
          req.body[field] = sanitizeField(req.body[field], type);
        }
      }
    }
    
    next();
  };
};
```

---

## 🛡️ Validación Personalizada

### **1. Validadores de Negocio**

```javascript
// Validar que el email sea único
const validateUniqueEmail = async (email, excludeId = null) => {
  try {
    const query = { email: email.toLowerCase() };
    if (excludeId) {
      query._id = { $ne: excludeId };
    }
    
    const existingUser = await User.findOne(query);
    return !existingUser;
  } catch (error) {
    throw new Error('Error validando email único');
  }
};

// Validar formato de teléfono
const validatePhoneFormat = (phone) => {
  const phoneRegex = /^(\+?1)?[-.\s]?\(?([0-9]{3})\)?[-.\s]?([0-9]{3})[-.\s]?([0-9]{4})$/;
  return phoneRegex.test(phone);
};

// Validar que la fecha no sea futura
const validateNotFutureDate = (date) => {
  const inputDate = new Date(date);
  const now = new Date();
  return inputDate <= now;
};

// Validar que el precio esté en rango aceptable
const validatePriceRange = (price, min = 0, max = 1000000) => {
  return price >= min && price <= max;
};

// Validar que el stock no exceda límite
const validateStockLimit = (stock, maxStock = 100000) => {
  return stock >= 0 && stock <= maxStock;
};
```

### **2. Middleware de Validación Personalizada**

```javascript
// Middleware para validar email único
const validateUniqueEmailMiddleware = (excludeIdField = null) => {
  return async (req, res, next) => {
    try {
      const email = req.body.email;
      const excludeId = excludeIdField ? req.body[excludeIdField] : null;
      
      if (email) {
        const isUnique = await validateUniqueEmail(email, excludeId);
        
        if (!isUnique) {
          return res.status(400).json({
            success: false,
            error: 'El email ya está registrado',
            code: 'EMAIL_ALREADY_EXISTS'
          });
        }
      }
      
      next();
    } catch (error) {
      next(error);
    }
  };
};

// Middleware para validar formato de teléfono
const validatePhoneMiddleware = () => {
  return (req, res, next) => {
    const phone = req.body.phone;
    
    if (phone && !validatePhoneFormat(phone)) {
      return res.status(400).json({
        success: false,
        error: 'Formato de teléfono inválido',
        code: 'INVALID_PHONE_FORMAT'
      });
    }
    
    next();
  };
};

// Middleware para validar rango de precio
const validatePriceRangeMiddleware = (min = 0, max = 1000000) => {
  return (req, res, next) => {
    const price = req.body.price;
    
    if (price && !validatePriceRange(price, min, max)) {
      return res.status(400).json({
        success: false,
        error: `El precio debe estar entre $${min} y $${max}`,
        code: 'PRICE_OUT_OF_RANGE',
        validRange: { min, max }
      });
    }
    
    next();
  };
};
```

---

## 🔧 Validación de Archivos

### **1. Validación de Tipos MIME**

```javascript
const allowedMimeTypes = {
  image: ['image/jpeg', 'image/png', 'image/gif', 'image/webp'],
  document: ['application/pdf', 'application/msword', 'application/vnd.openxmlformats-officedocument.wordprocessingml.document'],
  video: ['video/mp4', 'video/avi', 'video/mov'],
  audio: ['audio/mpeg', 'audio/wav', 'audio/ogg']
};

// Validar tipo MIME
const validateMimeType = (mimeType, allowedTypes) => {
  if (Array.isArray(allowedTypes)) {
    return allowedTypes.includes(mimeType);
  }
  
  if (typeof allowedTypes === 'string') {
    return allowedMimeTypes[allowedTypes]?.includes(mimeType) || false;
  }
  
  return false;
};

// Middleware de validación de archivos
const validateFileUpload = (allowedTypes, maxSize = 5 * 1024 * 1024) => {
  return (req, res, next) => {
    if (!req.file) {
      return res.status(400).json({
        success: false,
        error: 'Archivo requerido',
        code: 'FILE_REQUIRED'
      });
    }
    
    // Validar tamaño
    if (req.file.size > maxSize) {
      return res.status(400).json({
        success: false,
        error: `El archivo excede el tamaño máximo de ${maxSize / (1024 * 1024)}MB`,
        code: 'FILE_TOO_LARGE',
        maxSize: maxSize / (1024 * 1024)
      });
    }
    
    // Validar tipo MIME
    if (!validateMimeType(req.file.mimetype, allowedTypes)) {
      return res.status(400).json({
        success: false,
        error: 'Tipo de archivo no permitido',
        code: 'INVALID_FILE_TYPE',
        allowedTypes: Array.isArray(allowedTypes) ? allowedTypes : allowedMimeTypes[allowedTypes]
      });
    }
    
    next();
  };
};
```

---

## 🧪 Testing de Validación

### **1. Testing con Postman**

```bash
# Test de validación de usuario
POST /api/usuarios
Content-Type: application/json
Body: {
  "email": "invalid-email",
  "password": "123",
  "firstName": "123",
  "lastName": ""
}

# Test de validación de producto
POST /api/productos
Content-Type: application/json
Body: {
  "name": "ab",
  "price": -10,
  "category": "invalid-category"
}
```

### **2. Testing con curl**

```bash
# Test de validación
curl -X POST http://localhost:3000/api/usuarios \
  -H "Content-Type: application/json" \
  -d '{"email":"invalid","password":"123"}'

# Test de sanitización
curl -X POST http://localhost:3000/api/productos \
  -H "Content-Type: application/json" \
  -d '{"name":"<script>alert(\"xss\")</script>","price":"100"}'
```

---

## 📚 Próximos Pasos

### **Después de completar la validación:**

1. ✅ **Validación con Joi** implementada
2. ✅ **Sanitización XSS** configurada
3. ✅ **Validación personalizada** implementada
4. ✅ **Validación de archivos** configurada

### **Próximo paso:**
- [Implementar ejercicios prácticos](07-exercises.md)

---

## 🔗 Recursos Adicionales

### **Documentación:**
- [Joi Validation](https://joi.dev/)
- [XSS Prevention](https://owasp.org/www-project-cheat-sheets/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)

---

*Contenido del Módulo 2: Middleware y Rutas*
*Archivo: 06-validation.md*
