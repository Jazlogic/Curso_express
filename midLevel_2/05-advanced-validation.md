# ✅ Validación Avanzada

## 🎯 Objetivo

Implementar sistemas de validación avanzada para APIs, incluyendo validación condicional, validadores personalizados, validación de archivos y validación de relaciones complejas.

---

## 🚀 Configuración de Validación Avanzada

### **¿Por qué validación avanzada?**

✅ **Integridad de datos** - Asegurar que los datos son válidos y seguros  
✅ **Experiencia del usuario** - Proporcionar mensajes de error claros  
✅ **Seguridad** - Prevenir inyección de datos maliciosos  
✅ **Consistencia** - Mantener formato uniforme en toda la API  
✅ **Mantenibilidad** - Código de validación reutilizable y organizado  

---

## 🔧 Setup de Validación con Joi Avanzado

### **1. Configuración de Esquemas de Validación**

```javascript
// src/validation/schemas/advancedSchemas.js
const Joi = require('joi');

class AdvancedValidationSchemas {
  constructor() {
    this.customValidators = this.initializeCustomValidators();
  }

  // Inicializar validadores personalizados
  initializeCustomValidators() {
    return {
      // Validador de contraseña fuerte
      strongPassword: (value, helpers) => {
        const hasUpperCase = /[A-Z]/.test(value);
        const hasLowerCase = /[a-z]/.test(value);
        const hasNumbers = /\d/.test(value);
        const hasSpecialChar = /[!@#$%^&*(),.?":{}|<>]/.test(value);
        const isLongEnough = value.length >= 8;

        if (!hasUpperCase) {
          return helpers.error('password.missing.uppercase');
        }
        if (!hasLowerCase) {
          return helpers.error('password.missing.lowercase');
        }
        if (!hasNumbers) {
          return helpers.error('password.missing.numbers');
        }
        if (!hasSpecialChar) {
          return helpers.error('password.missing.special');
        }
        if (!isLongEnough) {
          return helpers.error('password.too.short');
        }

        return value;
      },

      // Validador de email corporativo
      corporateEmail: (value, helpers) => {
        const corporateDomains = [
          'company.com',
          'enterprise.org',
          'business.net'
        ];
        
        const domain = value.split('@')[1];
        
        if (!corporateDomains.includes(domain)) {
          return helpers.error('email.not.corporate');
        }
        
        return value;
      },

      // Validador de número de teléfono internacional
      internationalPhone: (value, helpers) => {
        const phoneRegex = /^\+[1-9]\d{1,14}$/;
        
        if (!phoneRegex.test(value)) {
          return helpers.error('phone.invalid.format');
        }
        
        return value;
      },

      // Validador de código postal
      postalCode: (value, helpers) => {
        const postalRegex = /^\d{5}(-\d{4})?$/;
        
        if (!postalRegex.test(value)) {
          return helpers.error('postal.invalid.format');
        }
        
        return value;
      },

      // Validador de fecha futura
      futureDate: (value, helpers) => {
        const inputDate = new Date(value);
        const currentDate = new Date();
        
        if (inputDate <= currentDate) {
          return helpers.error('date.must.be.future');
        }
        
        return value;
      },

      // Validador de rango de edad
      ageRange: (min, max) => (value, helpers) => {
        const birthDate = new Date(value);
        const today = new Date();
        const age = today.getFullYear() - birthDate.getFullYear();
        
        if (age < min || age > max) {
          return helpers.error('age.out.of.range', { min, max });
        }
        
        return value;
      },

      // Validador de moneda
      currency: (value, helpers) => {
        const currencyRegex = /^\d+(\.\d{1,2})?$/;
        
        if (!currencyRegex.test(value.toString())) {
          return helpers.error('currency.invalid.format');
        }
        
        if (value <= 0) {
          return helpers.error('currency.must.be.positive');
        }
        
        return value;
      },

      // Validador de código de descuento
      discountCode: (value, helpers) => {
        const discountRegex = /^[A-Z]{3,5}\d{2,4}$/;
        
        if (!discountRegex.test(value)) {
          return helpers.error('discount.invalid.format');
        }
        
        return value;
      }
    };
  }

  // Esquema de usuario avanzado
  getUserSchema() {
    return Joi.object({
      // Información personal
      personalInfo: Joi.object({
        firstName: Joi.string()
          .min(2)
          .max(50)
          .pattern(/^[a-zA-ZáéíóúÁÉÍÓÚñÑ\s]+$/)
          .required()
          .messages({
            'string.pattern.base': 'El nombre solo puede contener letras y espacios',
            'string.min': 'El nombre debe tener al menos 2 caracteres',
            'string.max': 'El nombre no puede exceder 50 caracteres'
          }),
        
        lastName: Joi.string()
          .min(2)
          .max(50)
          .pattern(/^[a-zA-ZáéíóúÁÉÍÓÚñÑ\s]+$/)
          .required()
          .messages({
            'string.pattern.base': 'El apellido solo puede contener letras y espacios'
          }),
        
        dateOfBirth: Joi.date()
          .max('now')
          .custom(this.customValidators.ageRange(18, 100))
          .required()
          .messages({
            'date.max': 'La fecha de nacimiento no puede ser futura',
            'age.out.of.range': 'La edad debe estar entre {{#min}} y {{#max}} años'
          }),
        
        gender: Joi.string()
          .valid('male', 'female', 'other', 'prefer-not-to-say')
          .required()
      }).required(),

      // Información de contacto
      contactInfo: Joi.object({
        email: Joi.string()
          .email({ tlds: { allow: false } })
          .custom(this.customValidators.corporateEmail)
          .required()
          .messages({
            'email.not.corporate': 'Solo se permiten emails corporativos'
          }),
        
        phone: Joi.string()
          .custom(this.customValidators.internationalPhone)
          .required(),
        
        address: Joi.object({
          street: Joi.string().min(5).max(100).required(),
          city: Joi.string().min(2).max(50).required(),
          state: Joi.string().min(2).max(50).required(),
          postalCode: Joi.string()
            .custom(this.customValidators.postalCode)
            .required(),
          country: Joi.string().valid('US', 'CA', 'MX').required()
        }).required()
      }).required(),

      // Información de cuenta
      accountInfo: Joi.object({
        username: Joi.string()
          .alphanum()
          .min(3)
          .max(30)
          .pattern(/^[a-zA-Z][a-zA-Z0-9_]*$/)
          .required()
          .messages({
            'string.pattern.base': 'El nombre de usuario debe comenzar con una letra'
          }),
        
        password: Joi.string()
          .custom(this.customValidators.strongPassword)
          .required()
          .messages({
            'password.missing.uppercase': 'La contraseña debe contener al menos una mayúscula',
            'password.missing.lowercase': 'La contraseña debe contener al menos una minúscula',
            'password.missing.numbers': 'La contraseña debe contener al menos un número',
            'password.missing.special': 'La contraseña debe contener al menos un carácter especial',
            'password.too.short': 'La contraseña debe tener al menos 8 caracteres'
          }),
        
        confirmPassword: Joi.string()
          .valid(Joi.ref('password'))
          .required()
          .messages({
            'any.only': 'Las contraseñas no coinciden'
          })
      }).required(),

      // Preferencias
      preferences: Joi.object({
        newsletter: Joi.boolean().default(false),
        marketing: Joi.boolean().default(false),
        language: Joi.string().valid('es', 'en', 'fr').default('es'),
        timezone: Joi.string().valid('UTC', 'EST', 'PST', 'CST').default('UTC')
      }).default({}),

      // Metadatos
      metadata: Joi.object({
        source: Joi.string().valid('web', 'mobile', 'api').required(),
        ipAddress: Joi.string().ip().optional(),
        userAgent: Joi.string().max(500).optional()
      }).required()
    });
  }

  // Esquema de producto avanzado
  getProductSchema() {
    return Joi.object({
      // Información básica
      basicInfo: Joi.object({
        name: Joi.string()
          .min(3)
          .max(100)
          .trim()
          .required()
          .messages({
            'string.min': 'El nombre del producto debe tener al menos 3 caracteres',
            'string.max': 'El nombre del producto no puede exceder 100 caracteres'
          }),
        
        description: Joi.string()
          .min(10)
          .max(1000)
          .trim()
          .required()
          .messages({
            'string.min': 'La descripción debe tener al menos 10 caracteres',
            'string.max': 'La descripción no puede exceder 1000 caracteres'
          }),
        
        sku: Joi.string()
          .pattern(/^[A-Z]{2,3}-\d{4,6}$/)
          .required()
          .messages({
            'string.pattern.base': 'El SKU debe tener el formato XX-12345'
          })
      }).required(),

      // Información de precios
      pricing: Joi.object({
        basePrice: Joi.number()
          .custom(this.customValidators.currency)
          .required()
          .messages({
            'currency.invalid.format': 'El precio base debe ser un número válido',
            'currency.must.be.positive': 'El precio base debe ser positivo'
          }),
        
        salePrice: Joi.number()
          .custom(this.customValidators.currency)
          .less(Joi.ref('basePrice'))
          .optional()
          .messages({
            'number.less': 'El precio de venta debe ser menor al precio base'
          }),
        
        currency: Joi.string()
          .valid('USD', 'EUR', 'MXN', 'CAD')
          .default('USD'),
        
        discountCode: Joi.string()
          .custom(this.customValidators.discountCode)
          .optional()
          .messages({
            'discount.invalid.format': 'El código de descuento tiene un formato inválido'
          })
      }).required(),

      // Información de inventario
      inventory: Joi.object({
        stock: Joi.number()
          .integer()
          .min(0)
          .max(10000)
          .required()
          .messages({
            'number.integer': 'El stock debe ser un número entero',
            'number.min': 'El stock no puede ser negativo',
            'number.max': 'El stock no puede exceder 10,000 unidades'
          }),
        
        lowStockThreshold: Joi.number()
          .integer()
          .min(1)
          .max(Joi.ref('stock'))
          .default(10)
          .messages({
            'number.max': 'El umbral de stock bajo no puede exceder el stock actual'
          }),
        
        reorderPoint: Joi.number()
          .integer()
          .min(0)
          .max(Joi.ref('stock'))
          .default(5)
      }).required(),

      // Categorización
      categorization: Joi.object({
        category: Joi.string()
          .valid('electronics', 'clothing', 'books', 'home', 'sports')
          .required(),
        
        subcategory: Joi.string()
          .when('category', {
            is: 'electronics',
            then: Joi.valid('phones', 'laptops', 'tablets', 'accessories'),
            otherwise: Joi.string().max(50)
          })
          .required(),
        
        tags: Joi.array()
          .items(Joi.string().min(2).max(20))
          .min(1)
          .max(10)
          .unique()
          .required()
          .messages({
            'array.min': 'Debe incluir al menos una etiqueta',
            'array.max': 'No puede exceder 10 etiquetas',
            'array.unique': 'Las etiquetas deben ser únicas'
          })
      }).required(),

      // Información de envío
      shipping: Joi.object({
        weight: Joi.number()
          .positive()
          .max(100)
          .required()
          .messages({
            'number.positive': 'El peso debe ser positivo',
            'number.max': 'El peso no puede exceder 100 kg'
          }),
        
        dimensions: Joi.object({
          length: Joi.number().positive().max(200).required(),
          width: Joi.number().positive().max(200).required(),
          height: Joi.number().positive().max(200).required()
        }).required(),
        
        shippingClass: Joi.string()
          .valid('standard', 'express', 'overnight')
          .default('standard')
      }).required(),

      // Metadatos
      metadata: Joi.object({
        isActive: Joi.boolean().default(true),
        isFeatured: Joi.boolean().default(false),
        createdAt: Joi.date().default(Date.now),
        updatedAt: Joi.date().default(Date.now)
      }).default({})
    });
  }

  // Esquema de orden avanzado
  getOrderSchema() {
    return Joi.object({
      // Información del cliente
      customer: Joi.object({
        id: Joi.string().required(),
        email: Joi.string().email().required(),
        phone: Joi.string().custom(this.customValidators.internationalPhone).required()
      }).required(),

      // Productos de la orden
      items: Joi.array()
        .items(
          Joi.object({
            productId: Joi.string().required(),
            quantity: Joi.number().integer().min(1).max(100).required(),
            unitPrice: Joi.number().custom(this.customValidators.currency).required(),
            discount: Joi.number().min(0).max(1).default(0)
          })
        )
        .min(1)
        .max(50)
        .required()
        .messages({
          'array.min': 'La orden debe contener al menos un producto',
          'array.max': 'La orden no puede exceder 50 productos'
        }),

      // Información de envío
      shipping: Joi.object({
        address: Joi.object({
          street: Joi.string().min(5).max(100).required(),
          city: Joi.string().min(2).max(50).required(),
          state: Joi.string().min(2).max(50).required(),
          postalCode: Joi.string().custom(this.customValidators.postalCode).required(),
          country: Joi.string().valid('US', 'CA', 'MX').required()
        }).required(),
        
        method: Joi.string()
          .valid('standard', 'express', 'overnight')
          .required(),
        
        cost: Joi.number()
          .custom(this.customValidators.currency)
          .required()
      }).required(),

      // Información de pago
      payment: Joi.object({
        method: Joi.string()
          .valid('credit_card', 'debit_card', 'paypal', 'bank_transfer')
          .required(),
        
        status: Joi.string()
          .valid('pending', 'processing', 'completed', 'failed')
          .default('pending'),
        
        transactionId: Joi.string().when('status', {
          is: 'completed',
          then: Joi.required(),
          otherwise: Joi.optional()
        })
      }).required(),

      // Validaciones condicionales
      total: Joi.number()
        .custom((value, helpers) => {
          const items = helpers.state.ancestors[0].items;
          const shippingCost = helpers.state.ancestors[0].shipping.cost;
          
          let calculatedTotal = 0;
          items.forEach(item => {
            const itemTotal = item.quantity * item.unitPrice * (1 - item.discount);
            calculatedTotal += itemTotal;
          });
          
          calculatedTotal += shippingCost;
          
          if (Math.abs(value - calculatedTotal) > 0.01) {
            return helpers.error('order.total.mismatch');
          }
          
          return value;
        })
        .required()
        .messages({
          'order.total.mismatch': 'El total de la orden no coincide con los cálculos'
        })
    });
  }
}

module.exports = AdvancedValidationSchemas;
```

---

## 🔄 Validación Condicional y Contextual

### **1. Validación Basada en Roles**

```javascript
// src/validation/conditionalValidation.js
const Joi = require('joi');

class ConditionalValidation {
  constructor() {
    this.roleBasedSchemas = this.initializeRoleBasedSchemas();
  }

  // Inicializar esquemas basados en roles
  initializeRoleBasedSchemas() {
    return {
      // Esquema para usuarios normales
      user: Joi.object({
        name: Joi.string().min(2).max(50).required(),
        email: Joi.string().email().required(),
        phone: Joi.string().optional(),
        address: Joi.object({
          street: Joi.string().min(5).max(100).required(),
          city: Joi.string().min(2).max(50).required(),
          state: Joi.string().min(2).max(50).required(),
          postalCode: Joi.string().required(),
          country: Joi.string().valid('US', 'CA', 'MX').required()
        }).required()
      }),

      // Esquema para administradores
      admin: Joi.object({
        name: Joi.string().min(2).max(50).required(),
        email: Joi.string().email().required(),
        phone: Joi.string().required(),
        address: Joi.object({
          street: Joi.string().min(5).max(100).required(),
          city: Joi.string().min(2).max(50).required(),
          state: Joi.string().min(2).max(50).required(),
          postalCode: Joi.string().required(),
          country: Joi.string().valid('US', 'CA', 'MX').required()
        }).required(),
        department: Joi.string().valid('IT', 'HR', 'Finance', 'Marketing').required(),
        permissions: Joi.array().items(Joi.string()).min(1).required()
      }),

      // Esquema para super administradores
      superAdmin: Joi.object({
        name: Joi.string().min(2).max(50).required(),
        email: Joi.string().email().required(),
        phone: Joi.string().required(),
        address: Joi.object({
          street: Joi.string().min(5).max(100).required(),
          city: Joi.string().min(2).max(50).required(),
          state: Joi.string().min(2).max(50).required(),
          postalCode: Joi.string().required(),
          country: Joi.string().valid('US', 'CA', 'MX').required()
        }).required(),
        department: Joi.string().valid('IT', 'HR', 'Finance', 'Marketing').required(),
        permissions: Joi.array().items(Joi.string()).min(1).required(),
        systemAccess: Joi.boolean().default(true),
        auditLog: Joi.boolean().default(true)
      })
    };
  }

  // Obtener esquema basado en rol
  getSchemaByRole(role) {
    return this.roleBasedSchemas[role] || this.roleBasedSchemas.user;
  }

  // Validación condicional basada en estado
  getConditionalSchema() {
    return Joi.object({
      // Información básica
      type: Joi.string()
        .valid('individual', 'business', 'enterprise')
        .required(),
      
      // Información personal (solo para individuos)
      personalInfo: Joi.when('type', {
        is: 'individual',
        then: Joi.object({
          firstName: Joi.string().min(2).max(50).required(),
          lastName: Joi.string().min(2).max(50).required(),
          dateOfBirth: Joi.date().max('now').required(),
          ssn: Joi.string().pattern(/^\d{3}-\d{2}-\d{4}$/).required()
        }).required(),
        otherwise: Joi.forbidden()
      }),

      // Información de negocio (solo para business y enterprise)
      businessInfo: Joi.when('type', {
        is: Joi.string().valid('business', 'enterprise'),
        then: Joi.object({
          companyName: Joi.string().min(2).max(100).required(),
          taxId: Joi.string().pattern(/^\d{2}-\d{7}$/).required(),
          industry: Joi.string().valid('technology', 'healthcare', 'finance', 'retail').required(),
          employeeCount: Joi.when('type', {
            is: 'business',
            then: Joi.number().integer().min(1).max(100),
            is: 'enterprise',
            then: Joi.number().integer().min(100).max(10000)
          }).required()
        }).required(),
        otherwise: Joi.forbidden()
      }),

      // Información de contacto
      contactInfo: Joi.object({
        email: Joi.string().email().required(),
        phone: Joi.string().required(),
        address: Joi.object({
          street: Joi.string().min(5).max(100).required(),
          city: Joi.string().min(2).max(50).required(),
          state: Joi.string().min(2).max(50).required(),
          postalCode: Joi.string().required(),
          country: Joi.string().valid('US', 'CA', 'MX').required()
        }).required()
      }).required(),

      // Configuración de cuenta
      accountConfig: Joi.object({
        plan: Joi.when('type', {
          is: 'individual',
          then: Joi.string().valid('basic', 'premium').default('basic'),
          is: 'business',
          then: Joi.string().valid('professional', 'business').default('professional'),
          is: 'enterprise',
          then: Joi.string().valid('enterprise', 'custom').default('enterprise')
        }).required(),
        
        features: Joi.array().items(Joi.string()).default([]),
        
        billingCycle: Joi.when('type', {
          is: 'individual',
          then: Joi.string().valid('monthly', 'yearly').default('monthly'),
          is: Joi.string().valid('business', 'enterprise'),
          then: Joi.string().valid('monthly', 'quarterly', 'yearly').default('monthly')
        }).required()
      }).required()
    });
  }

  // Validación de archivos condicional
  getFileValidationSchema() {
    return Joi.object({
      fileType: Joi.string()
        .valid('image', 'document', 'video', 'audio')
        .required(),
      
      // Validación de imagen
      imageValidation: Joi.when('fileType', {
        is: 'image',
        then: Joi.object({
          maxSize: Joi.number().max(5 * 1024 * 1024).required(), // 5MB
          allowedFormats: Joi.array().items(Joi.string().valid('jpg', 'jpeg', 'png', 'gif')).required(),
          dimensions: Joi.object({
            minWidth: Joi.number().min(100).max(8000).default(100),
            maxWidth: Joi.number().min(100).max(8000).default(8000),
            minHeight: Joi.number().min(100).max(8000).default(100),
            maxHeight: Joi.number().min(100).max(8000).default(8000)
          }).default({}),
          compression: Joi.boolean().default(true)
        }).required(),
        otherwise: Joi.forbidden()
      }),

      // Validación de documento
      documentValidation: Joi.when('fileType', {
        is: 'document',
        then: Joi.object({
          maxSize: Joi.number().max(10 * 1024 * 1024).required(), // 10MB
          allowedFormats: Joi.array().items(Joi.string().valid('pdf', 'doc', 'docx', 'txt')).required(),
          virusScan: Joi.boolean().default(true),
          encryption: Joi.boolean().default(false)
        }).required(),
        otherwise: Joi.forbidden()
      }),

      // Validación de video
      videoValidation: Joi.when('fileType', {
        is: 'video',
        then: Joi.object({
          maxSize: Joi.number().max(100 * 1024 * 1024).required(), // 100MB
          allowedFormats: Joi.array().items(Joi.string().valid('mp4', 'avi', 'mov', 'wmv')).required(),
          maxDuration: Joi.number().max(300).default(300), // 5 minutos
          quality: Joi.string().valid('low', 'medium', 'high').default('medium')
        }).required(),
        otherwise: Joi.forbidden()
      }),

      // Validación de audio
      audioValidation: Joi.when('fileType', {
        is: 'audio',
        then: Joi.object({
          maxSize: Joi.number().max(20 * 1024 * 1024).required(), // 20MB
          allowedFormats: Joi.array().items(Joi.string().valid('mp3', 'wav', 'aac', 'ogg')).required(),
          maxDuration: Joi.number().max(600).default(600), // 10 minutos
          bitrate: Joi.number().min(64).max(320).default(128)
        }).required(),
        otherwise: Joi.forbidden()
      })
    });
  }
}

module.exports = ConditionalValidation;
```

---

## 🎯 Validadores Personalizados Avanzados

### **1. Validadores de Negocio**

```javascript
// src/validation/customValidators/businessValidators.js
const Joi = require('joi');

class BusinessValidators {
  constructor() {
    this.initializeValidators();
  }

  // Inicializar validadores personalizados
  initializeValidators() {
    // Validador de horario de negocio
    Joi.extend((joi) => ({
      type: 'businessHours',
      base: joi.object({
        open: joi.string().pattern(/^([01]?[0-9]|2[0-3]):[0-5][0-9]$/).required(),
        close: joi.string().pattern(/^([01]?[0-9]|2[0-3]):[0-5][0-9]$/).required(),
        days: joi.array().items(joi.string().valid('monday', 'tuesday', 'wednesday', 'thursday', 'friday', 'saturday', 'sunday')).min(1).required()
      }),
      rules: {
        validHours: {
          validate(value, helpers) {
            const openTime = new Date(`2000-01-01 ${value.open}`);
            const closeTime = new Date(`2000-01-01 ${value.close}`);
            
            if (openTime >= closeTime) {
              return helpers.error('business.hours.invalid');
            }
            
            return value;
          }
        }
      }
    }));

    // Validador de rango de precios
    Joi.extend((joi) => ({
      type: 'priceRange',
      base: joi.object({
        min: joi.number().positive().required(),
        max: joi.number().positive().required(),
        currency: joi.string().valid('USD', 'EUR', 'MXN').default('USD')
      }),
      rules: {
        validRange: {
          validate(value, helpers) {
            if (value.min >= value.max) {
              return helpers.error('price.range.invalid');
            }
            
            if (value.max - value.min < 0.01) {
              return helpers.error('price.range.too.small');
            }
            
            return value;
          }
        }
      }
    }));

    // Validador de inventario
    Joi.extend((joi) => ({
      type: 'inventory',
      base: joi.object({
        current: joi.number().integer().min(0).required(),
        reserved: joi.number().integer().min(0).required(),
        available: joi.number().integer().min(0).required(),
        threshold: jooi.number().integer().min(0).required()
      }),
      rules: {
        validInventory: {
          validate(value, helpers) {
            if (value.reserved > value.current) {
              return helpers.error('inventory.reserved.exceeds.current');
            }
            
            if (value.available !== value.current - value.reserved) {
              return helpers.error('inventory.available.mismatch');
            }
            
            if (value.threshold > value.current) {
              return helpers.error('inventory.threshold.exceeds.current');
            }
            
            return value;
          }
        }
      }
    }));

    // Validador de descuentos
    Joi.extend((joi) => ({
      type: 'discount',
      base: joi.object({
        type: joi.string().valid('percentage', 'fixed', 'buy-one-get-one').required(),
        value: joi.number().positive().required(),
        minPurchase: joi.number().positive().optional(),
        maxDiscount: joi.number().positive().optional(),
        validFrom: joi.date().required(),
        validTo: joi.date().min(joi.ref('validFrom')).required()
      }),
      rules: {
        validDiscount: {
          validate(value, helpers) {
            if (value.type === 'percentage' && value.value > 100) {
              return helpers.error('discount.percentage.exceeds.100');
            }
            
            if (value.type === 'fixed' && value.value > 1000) {
              return helpers.error('discount.fixed.exceeds.limit');
            }
            
            const now = new Date();
            if (value.validFrom <= now && value.validTo <= now) {
              return helpers.error('discount.expired');
            }
            
            return value;
          }
        }
      }
    }));
  }

  // Validador de disponibilidad de horario
  validateScheduleAvailability(schedule) {
    const schema = Joi.object({
      monday: Joi.object({
        open: Joi.string().pattern(/^([01]?[0-9]|2[0-3]):[0-5][0-9]$/).required(),
        close: Joi.string().pattern(/^([01]?[0-9]|2[0-3]):[0-5][0-9]$/).required(),
        isOpen: Joi.boolean().default(true)
      }).required(),
      
      tuesday: Joi.object({
        open: Joi.string().pattern(/^([01]?[0-9]|2[0-3]):[0-5][0-9]$/).required(),
        close: Joi.string().pattern(/^([01]?[0-9]|2[0-3]):[0-5][0-9]$/).required(),
        isOpen: Joi.boolean().default(true)
      }).required(),
      
      wednesday: Joi.object({
        open: Joi.string().pattern(/^([01]?[0-9]|2[0-3]):[0-5][0-9]$/).required(),
        close: Joi.string().pattern(/^([01]?[0-9]|2[0-3]):[0-5][0-9]$/).required(),
        isOpen: Joi.boolean().default(true)
      }).required(),
      
      thursday: Joi.object({
        open: Joi.string().pattern(/^([01]?[0-9]|2[0-3]):[0-5][0-9]$/).required(),
        close: Joi.string().pattern(/^([01]?[0-9]|2[0-3]):[0-5][0-9]$/).required(),
        isOpen: Joi.boolean().default(true)
      }).required(),
      
      friday: Joi.object({
        open: Joi.string().pattern(/^([01]?[0-9]|2[0-3]):[0-5][0-9]$/).required(),
        close: Joi.string().pattern(/^([01]?[0-9]|2[0-3]):[0-5][0-9]$/).required(),
        isOpen: Joi.boolean().default(true)
      }).required(),
      
      saturday: Joi.object({
        open: Joi.string().pattern(/^([01]?[0-9]|2[0-3]):[0-5][0-9]$/).required(),
        close: Joi.string().pattern(/^([01]?[0-9]|2[0-3]):[0-5][0-9]$/).required(),
        isOpen: Joi.boolean().default(false)
      }).required(),
      
      sunday: Joi.object({
        open: Joi.string().pattern(/^([01]?[0-9]|2[0-3]):[0-5][0-9]$/).required(),
        close: Joi.string().pattern(/^([01]?[0-9]|2[0-3]):[0-5][0-9]$/).required(),
        isOpen: Joi.boolean().default(false)
      }).required()
    }).custom((value, helpers) => {
      // Validar que al menos un día esté abierto
      const openDays = Object.values(value).filter(day => day.isOpen);
      if (openDays.length === 0) {
        return helpers.error('schedule.no.open.days');
      }
      
      // Validar horarios válidos para cada día
      for (const [day, schedule] of Object.entries(value)) {
        if (schedule.isOpen) {
          const openTime = new Date(`2000-01-01 ${schedule.open}`);
          const closeTime = new Date(`2000-01-01 ${schedule.close}`);
          
          if (openTime >= closeTime) {
            return helpers.error(`schedule.${day}.invalid.hours`);
          }
        }
      }
      
      return value;
    });

    return schema.validate(schedule);
  }

  // Validador de políticas de devolución
  validateReturnPolicy(policy) {
    const schema = Joi.object({
      allowed: Joi.boolean().required(),
      timeLimit: Joi.when('allowed', {
        is: true,
        then: Joi.number().integer().min(1).max(365).required(),
        otherwise: Joi.forbidden()
      }),
      conditions: Joi.when('allowed', {
        is: true,
        then: Joi.array().items(Joi.string()).min(1).required(),
        otherwise: Joi.forbidden()
      }),
      restockingFee: Joi.when('allowed', {
        is: true,
        then: Joi.number().min(0).max(1).default(0),
        otherwise: Joi.forbidden()
      }),
      refundMethod: Joi.when('allowed', {
        is: true,
        then: Joi.string().valid('original_payment', 'store_credit', 'exchange').required(),
        otherwise: Joi.forbidden()
      })
    });

    return schema.validate(policy);
  }
}

module.exports = BusinessValidators;
```

---

## 📚 Próximos Pasos

### **Después de completar la validación avanzada:**

1. ✅ **Esquemas de validación avanzados** implementados
2. ✅ **Validación condicional** implementada
3. ✅ **Validadores personalizados** implementados
4. ✅ **Validación de negocio** implementada

### **Próximo paso:**
- [Implementar testing de base de datos](06-database-testing.md)

---

## 🔗 Recursos Adicionales

### **Documentación:**
- [Joi Validation](https://joi.dev/api/)
- [Joi Custom Validators](https://joi.dev/api/?v=17.9.2#custom)
- [Joi Conditional Validation](https://joi.dev/api/?v=17.9.2#when)
- [Express Validation Best Practices](https://expressjs.com/en/guide/error-handling.html)

---

*Contenido del Módulo 5: Testing y Validación Avanzada*
*Archivo: 05-advanced-validation.md*
