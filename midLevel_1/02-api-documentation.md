# 📚 Documentación Automática de APIs

## 🎯 Objetivo

Implementar sistemas de documentación automática con Swagger/OpenAPI que generen documentación interactiva y actualizada automáticamente para todas las APIs.

---

## 🔧 Swagger/OpenAPI Implementation

### **¿Por qué documentación automática?**

✅ **Siempre actualizada** - Se genera automáticamente del código  
✅ **Interactiva** - Permite probar endpoints directamente  
✅ **Estándar de la industria** - OpenAPI 3.0 es el estándar  
✅ **Integración con herramientas** - Postman, Insomnia, etc.  
✅ **Generación de clientes** - SDKs automáticos para diferentes lenguajes  

---

## 🚀 Implementación de Swagger

### **1. Configuración Básica de Swagger**

```javascript
// src/config/swagger.js
const swaggerJsdoc = require('swagger-jsdoc');
const swaggerUi = require('swagger-ui-express');

class SwaggerConfig {
  constructor() {
    this.options = {
      definition: {
        openapi: '3.0.0',
        info: {
          title: 'API RESTful Avanzada',
          version: '1.0.0',
          description: 'API completa con versionado, autenticación y documentación automática',
          contact: {
            name: 'Equipo de Desarrollo',
            email: 'dev@example.com',
            url: 'https://github.com/example/api'
          },
          license: {
            name: 'MIT',
            url: 'https://opensource.org/licenses/MIT'
          }
        },
        servers: [
          {
            url: 'http://localhost:3000',
            description: 'Servidor de desarrollo'
          },
          {
            url: 'https://api.example.com',
            description: 'Servidor de producción'
          }
        ],
        components: {
          securitySchemes: {
            bearerAuth: {
              type: 'http',
              scheme: 'bearer',
              bearerFormat: 'JWT',
              description: 'JWT token de autenticación'
            },
            apiKey: {
              type: 'apiKey',
              in: 'header',
              name: 'X-API-Key',
              description: 'API key para acceso'
            }
          },
          schemas: {
            Error: {
              type: 'object',
              properties: {
                success: {
                  type: 'boolean',
                  example: false
                },
                error: {
                  type: 'string',
                  example: 'Mensaje de error'
                },
                code: {
                  type: 'string',
                  example: 'ERROR_CODE'
                },
                details: {
                  type: 'array',
                  items: {
                    type: 'object'
                  }
                }
              }
            },
            Success: {
              type: 'object',
              properties: {
                success: {
                  type: 'boolean',
                  example: true
                },
                message: {
                  type: 'string',
                  example: 'Operación exitosa'
                },
                data: {
                  type: 'object'
                }
              }
            }
          }
        },
        security: [
          {
            bearerAuth: []
          }
        ]
      },
      apis: [
        './src/routes/*.js',
        './src/models/*.js',
        './src/controllers/*.js'
      ]
    };
    
    this.specs = swaggerJsdoc(this.options);
  }
  
  /**
   * Configura Swagger en la aplicación
   * @param {Object} app - Instancia de Express
   * @param {Object} options - Opciones de configuración
   */
  setup(app, options = {}) {
    const {
      path = '/api-docs',
      serveStatic = true,
      customCss = '',
      customJs = '',
      customSiteTitle = 'API Documentation',
      customfavIcon = '/favicon.ico',
      swaggerOptions = {}
    } = options;
    
    // Configurar Swagger UI
    app.use(path, swaggerUi.serve, swaggerUi.setup(this.specs, {
      customCss,
      customJs,
      customSiteTitle,
      customfavIcon,
      swaggerOptions: {
        persistAuthorization: true,
        displayRequestDuration: true,
        filter: true,
        tryItOutEnabled: true,
        ...swaggerOptions
      }
    }));
    
    // Endpoint para obtener especificación en JSON
    app.get(`${path}/json`, (req, res) => {
      res.setHeader('Content-Type', 'application/json');
      res.send(this.specs);
    });
    
    // Endpoint para obtener especificación en YAML
    app.get(`${path}/yaml`, (req, res) => {
      const yaml = require('js-yaml');
      res.setHeader('Content-Type', 'text/yaml');
      res.send(yaml.dump(this.specs));
    });
    
    console.log(`✅ Swagger configurado en: ${path}`);
    console.log(`📖 Especificación JSON: ${path}/json`);
    console.log(`📖 Especificación YAML: ${path}/yaml`);
  }
  
  /**
   * Agrega esquemas personalizados
   * @param {Object} schemas - Esquemas a agregar
   */
  addSchemas(schemas) {
    Object.assign(this.options.definition.components.schemas, schemas);
    this.specs = swaggerJsdoc(this.options);
  }
  
  /**
   * Agrega servidores
   * @param {Array} servers - Servidores a agregar
   */
  addServers(servers) {
    this.options.definition.servers.push(...servers);
    this.specs = swaggerJsdoc(this.options);
  }
  
  /**
   * Obtiene la especificación actual
   * @returns {Object} Especificación de Swagger
   */
  getSpecs() {
    return this.specs;
  }
}

module.exports = SwaggerConfig;
```

### **2. Documentación de Rutas con JSDoc**

```javascript
// src/routes/users.js
const express = require('express');
const router = express.Router();

/**
 * @swagger
 * components:
 *   schemas:
 *     User:
 *       type: object
 *       required:
 *         - email
 *         - firstName
 *         - lastName
 *       properties:
 *         _id:
 *           type: string
 *           description: ID único del usuario
 *           example: "507f1f77bcf86cd799439011"
 *         email:
 *           type: string
 *           format: email
 *           description: Email del usuario
 *           example: "usuario@example.com"
 *         firstName:
 *           type: string
 *           minLength: 2
 *           maxLength: 50
 *           description: Nombre del usuario
 *           example: "Juan"
 *         lastName:
 *           type: string
 *           minLength: 2
 *           maxLength: 50
 *           description: Apellido del usuario
 *           example: "Pérez"
 *         role:
 *           type: string
 *           enum: [user, admin, moderator]
 *           default: user
 *           description: Rol del usuario
 *           example: "user"
 *         isActive:
 *           type: boolean
 *           default: true
 *           description: Estado activo del usuario
 *         createdAt:
 *           type: string
 *           format: date-time
 *           description: Fecha de creación
 *         updatedAt:
 *           type: string
 *           format: date-time
 *           description: Fecha de última actualización
 *       example:
 *         _id: "507f1f77bcf86cd799439011"
 *         email: "usuario@example.com"
 *         firstName: "Juan"
 *         lastName: "Pérez"
 *         role: "user"
 *         isActive: true
 *         createdAt: "2023-01-01T00:00:00.000Z"
 *         updatedAt: "2023-01-01T00:00:00.000Z"
 */

/**
 * @swagger
 * /api/users:
 *   get:
 *     summary: Obtener lista de usuarios
 *     description: Retorna una lista paginada de usuarios con opciones de filtrado
 *     tags: [Users]
 *     security:
 *       - bearerAuth: []
 *     parameters:
 *       - in: query
 *         name: page
 *         schema:
 *           type: integer
 *           minimum: 1
 *           default: 1
 *         description: Número de página
 *       - in: query
 *         name: limit
 *         schema:
 *           type: integer
 *           minimum: 1
 *           maximum: 100
 *           default: 10
 *         description: Número de usuarios por página
 *       - in: query
 *         name: role
 *         schema:
 *           type: string
 *           enum: [user, admin, moderator]
 *         description: Filtrar por rol
 *       - in: query
 *         name: isActive
 *         schema:
 *           type: boolean
 *         description: Filtrar por estado activo
 *       - in: query
 *         name: search
 *         schema:
 *           type: string
 *         description: Búsqueda en nombre, apellido o email
 *     responses:
 *       200:
 *         description: Lista de usuarios obtenida exitosamente
 *         content:
 *           application/json:
 *             schema:
 *               type: object
 *               properties:
 *                 success:
 *                   type: boolean
 *                   example: true
 *                 data:
 *                   type: array
 *                   items:
 *                     $ref: '#/components/schemas/User'
 *                 pagination:
 *                   type: object
 *                   properties:
 *                     currentPage:
 *                       type: integer
 *                       example: 1
 *                     totalPages:
 *                       type: integer
 *                       example: 5
 *                     totalItems:
 *                       type: integer
 *                       example: 50
 *                     itemsPerPage:
 *                       type: integer
 *                       example: 10
 *       401:
 *         description: No autorizado
 *         content:
 *           application/json:
 *             schema:
 *               $ref: '#/components/schemas/Error'
 *       403:
 *         description: Prohibido
 *         content:
 *           application/json:
 *             schema:
 *               $ref: '#/components/schemas/Error'
 *       500:
 *         description: Error interno del servidor
 *         content:
 *           application/json:
 *             schema:
 *               $ref: '#/components/schemas/Error'
 */
router.get('/', async (req, res) => {
  try {
    // Implementación del endpoint
    const { page = 1, limit = 10, role, isActive, search } = req.query;
    
    // Lógica de filtrado y paginación
    const users = []; // Obtener usuarios de la base de datos
    const total = 0; // Total de usuarios
    
    res.json({
      success: true,
      data: users,
      pagination: {
        currentPage: parseInt(page),
        totalPages: Math.ceil(total / limit),
        totalItems: total,
        itemsPerPage: parseInt(limit)
      }
    });
  } catch (error) {
    res.status(500).json({
      success: false,
      error: 'Error interno del servidor',
      code: 'INTERNAL_ERROR'
    });
  }
});

/**
 * @swagger
 * /api/users/{id}:
 *   get:
 *     summary: Obtener usuario por ID
 *     description: Retorna un usuario específico por su ID
 *     tags: [Users]
 *     security:
 *       - bearerAuth: []
 *     parameters:
 *       - in: path
 *         name: id
 *         required: true
 *         schema:
 *           type: string
 *           pattern: '^[0-9a-fA-F]{24}$'
 *         description: ID del usuario
 *         example: "507f1f77bcf86cd799439011"
 *     responses:
 *       200:
 *         description: Usuario obtenido exitosamente
 *         content:
 *           application/json:
 *             schema:
 *               type: object
 *               properties:
 *                 success:
 *                   type: boolean
 *                   example: true
 *                 data:
 *                   $ref: '#/components/schemas/User'
 *       400:
 *         description: ID inválido
 *         content:
 *           application/json:
 *             schema:
 *               $ref: '#/components/schemas/Error'
 *       404:
 *         description: Usuario no encontrado
 *         content:
 *           application/json:
 *             schema:
 *               $ref: '#/components/schemas/Error'
 *       500:
 *         description: Error interno del servidor
 *         content:
 *           application/json:
 *             schema:
 *               $ref: '#/components/schemas/Error'
 */
router.get('/:id', async (req, res) => {
  try {
    const { id } = req.params;
    
    // Validar formato del ID
    if (!/^[0-9a-fA-F]{24}$/.test(id)) {
      return res.status(400).json({
        success: false,
        error: 'ID inválido',
        code: 'INVALID_ID'
      });
    }
    
    // Buscar usuario en la base de datos
    const user = null; // Obtener usuario
    
    if (!user) {
      return res.status(404).json({
        success: false,
        error: 'Usuario no encontrado',
        code: 'USER_NOT_FOUND'
      });
    }
    
    res.json({
      success: true,
      data: user
    });
  } catch (error) {
    res.status(500).json({
      success: false,
      error: 'Error interno del servidor',
      code: 'INTERNAL_ERROR'
    });
  }
});

/**
 * @swagger
 * /api/users:
 *   post:
 *     summary: Crear nuevo usuario
 *     description: Crea un nuevo usuario en el sistema
 *     tags: [Users]
 *     security:
 *       - bearerAuth: []
 *     requestBody:
 *       required: true
 *       content:
 *         application/json:
 *           schema:
 *             type: object
 *             required:
 *               - email
 *               - password
 *               - firstName
 *               - lastName
 *             properties:
 *               email:
 *                 type: string
 *                 format: email
 *                 description: Email del usuario
 *                 example: "nuevo@example.com"
 *               password:
 *                 type: string
 *                 minLength: 8
 *                 description: Contraseña del usuario
 *                 example: "Contraseña123!"
 *               firstName:
 *                 type: string
 *                 minLength: 2
 *                 maxLength: 50
 *                 description: Nombre del usuario
 *                 example: "María"
 *               lastName:
 *                 type: string
 *                 minLength: 2
 *                 maxLength: 50
 *                 description: Apellido del usuario
 *                 example: "García"
 *               role:
 *                 type: string
 *                 enum: [user, admin, moderator]
 *                 default: user
 *                 description: Rol del usuario
 *                 example: "user"
 *     responses:
 *       201:
 *         description: Usuario creado exitosamente
 *         content:
 *           application/json:
 *             schema:
 *               type: object
 *               properties:
 *                 success:
 *                   type: boolean
 *                   example: true
 *                 message:
 *                   type: string
 *                   example: "Usuario creado exitosamente"
 *                 data:
 *                   $ref: '#/components/schemas/User'
 *       400:
 *         description: Datos inválidos
 *         content:
 *           application/json:
 *             schema:
 *               $ref: '#/components/schemas/Error'
 *       409:
 *         description: Email ya existe
 *         content:
 *           application/json:
 *             schema:
 *               $ref: '#/components/schemas/Error'
 *       500:
 *         description: Error interno del servidor
 *         content:
 *           application/json:
 *             schema:
 *               $ref: '#/components/schemas/Error'
 */
router.post('/', async (req, res) => {
  try {
    const { email, password, firstName, lastName, role = 'user' } = req.body;
    
    // Validar datos requeridos
    if (!email || !password || !firstName || !lastName) {
      return res.status(400).json({
        success: false,
        error: 'Todos los campos son requeridos',
        code: 'MISSING_FIELDS'
      });
    }
    
    // Crear usuario en la base de datos
    const newUser = {}; // Crear usuario
    
    res.status(201).json({
      success: true,
      message: 'Usuario creado exitosamente',
      data: newUser
    });
  } catch (error) {
    res.status(500).json({
      success: false,
      error: 'Error interno del servidor',
      code: 'INTERNAL_ERROR'
    });
  }
});

module.exports = router;
```

---

## 📖 Generación de Documentación Avanzada

### **1. Documentación de Modelos**

```javascript
// src/models/User.js
const mongoose = require('mongoose');

/**
 * @swagger
 * components:
 *   schemas:
 *     UserInput:
 *       type: object
 *       required:
 *         - email
 *         - password
 *         - firstName
 *         - lastName
 *       properties:
 *         email:
 *           type: string
 *           format: email
 *           description: Email único del usuario
 *           example: "usuario@example.com"
 *         password:
 *           type: string
 *           minLength: 8
 *           pattern: '^(?=.*[a-z])(?=.*[A-Z])(?=.*\\d)(?=.*[@$!%*?&])[A-Za-z\\d@$!%*?&]'
 *           description: Contraseña con requisitos de seguridad
 *           example: "Contraseña123!"
 *         firstName:
 *           type: string
 *           minLength: 2
 *           maxLength: 50
 *           pattern: '^[a-zA-ZáéíóúÁÉÍÓÚñÑ\\s]+$'
 *           description: Nombre del usuario (solo letras y espacios)
 *           example: "Juan Carlos"
 *         lastName:
 *           type: string
 *           minLength: 2
 *           maxLength: 50
 *           pattern: '^[a-zA-ZáéíóúÁÉÍÓÚñÑ\\s]+$'
 *           description: Apellido del usuario (solo letras y espacios)
 *           example: "Pérez García"
 *         role:
 *           type: string
 *           enum: [user, admin, moderator]
 *           default: user
 *           description: Rol del usuario en el sistema
 *           example: "user"
 *         isActive:
 *           type: boolean
 *           default: true
 *           description: Estado activo del usuario
 *         preferences:
 *           type: object
 *           properties:
 *             language:
 *               type: string
 *               enum: [es, en, fr]
 *               default: es
 *               description: Idioma preferido del usuario
 *             notifications:
 *               type: object
 *               properties:
 *                 email:
 *                   type: boolean
 *                   default: true
 *                   description: Notificaciones por email
 *                 push:
 *                   type: boolean
 *                   default: false
 *                   description: Notificaciones push
 *     UserUpdate:
 *       type: object
 *       properties:
 *         firstName:
 *           type: string
 *           minLength: 2
 *           maxLength: 50
 *         lastName:
 *           type: string
 *           minLength: 2
 *           maxLength: 50
 *         role:
 *           type: string
 *           enum: [user, admin, moderator]
 *         isActive:
 *           type: boolean
 *         preferences:
 *           type: object
 *           properties:
 *             language:
 *               type: string
 *               enum: [es, en, fr]
 *             notifications:
 *               type: object
 *               properties:
 *                 email:
 *                   type: boolean
 *                 push:
 *                   type: boolean
 */

const userSchema = new mongoose.Schema({
  // ... implementación del esquema
});

module.exports = mongoose.model('User', userSchema);
```

---

## 📚 Próximos Pasos

### **Después de completar la documentación automática:**

1. ✅ **Configuración de Swagger** implementada
2. ✅ **Documentación de rutas** con JSDoc
3. ✅ **Esquemas de modelos** documentados
4. ✅ **Especificaciones OpenAPI** generadas

### **Próximo paso:**
- [Implementar testing integral](03-testing-integral.md)

---

## 🔗 Recursos Adicionales

### **Documentación:**
- [OpenAPI Specification](https://swagger.io/specification/)
- [Swagger JSDoc](https://github.com/Surnet/swagger-jsdoc)
- [Swagger UI Express](https://github.com/scottie1984/swagger-ui-express)

---

*Contenido del Módulo 4: APIs RESTful Avanzadas*
*Archivo: 02-api-documentation.md*
