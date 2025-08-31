# 🔄 Versionado de APIs

## 🎯 Objetivo

Implementar estrategias robustas de versionado de APIs que permitan mantener compatibilidad hacia atrás mientras se introducen nuevas funcionalidades y mejoras.

---

## 📋 Estrategias de Versionado

### **¿Por qué versionar APIs?**

✅ **Compatibilidad hacia atrás** - APIs existentes siguen funcionando  
✅ **Evolución controlada** - Nuevas funcionalidades sin romper cambios  
✅ **Migración gradual** - Los clientes pueden migrar a su ritmo  
✅ **Documentación clara** - Cada versión tiene su especificación  
✅ **Testing independiente** - Cada versión puede ser testeada por separado  

---

## 🚀 Implementación de Versionado

### **1. Versionado por URL (URL Versioning)**

```javascript
// src/routes/versioning.js
const express = require('express');
const v1Routes = require('./v1');
const v2Routes = require('./v2');
const v3Routes = require('./v3');

class APIVersioning {
  constructor() {
    this.router = express.Router();
    this.versions = new Map();
    this.defaultVersion = 'v1';
    this.supportedVersions = ['v1', 'v2', 'v3'];
  }
  
  /**
   * Registra una versión de la API
   * @param {string} version - Versión de la API
   * @param {Object} routes - Rutas de la versión
   * @param {Object} options - Opciones adicionales
   */
  registerVersion(version, routes, options = {}) {
    const {
      deprecated = false,
      sunsetDate = null,
      migrationGuide = null,
      breakingChanges = []
    } = options;
    
    this.versions.set(version, {
      routes,
      deprecated,
      sunsetDate,
      migrationGuide,
      breakingChanges,
      registeredAt: new Date()
    });
    
    // Registrar rutas con prefijo de versión
    this.router.use(`/${version}`, routes);
    
    console.log(`✅ Versión ${version} de la API registrada`);
  }
  
  /**
   * Obtiene información de una versión
   * @param {string} version - Versión a consultar
   * @returns {Object} Información de la versión
   */
  getVersionInfo(version) {
    return this.versions.get(version) || null;
  }
  
  /**
   * Obtiene todas las versiones disponibles
   * @returns {Array} Lista de versiones
   */
  getAvailableVersions() {
    return Array.from(this.versions.keys());
  }
  
  /**
   * Verifica si una versión está deprecada
   * @param {string} version - Versión a verificar
   * @returns {boolean} True si está deprecada
   */
  isVersionDeprecated(version) {
    const versionInfo = this.versions.get(version);
    return versionInfo ? versionInfo.deprecated : false;
  }
  
  /**
   * Obtiene la fecha de sunset de una versión
   * @param {string} version - Versión a consultar
   * @returns {Date|null} Fecha de sunset
   */
  getVersionSunsetDate(version) {
    const versionInfo = this.versions.get(version);
    return versionInfo ? versionInfo.sunsetDate : null;
  }
  
  /**
   * Middleware para validar versión
   * @returns {Function} Middleware de validación
   */
  validateVersion() {
    return (req, res, next) => {
      const version = req.params.version || req.query.version || this.defaultVersion;
      
      if (!this.supportedVersions.includes(version)) {
        return res.status(400).json({
          success: false,
          error: 'Versión de API no soportada',
          code: 'UNSUPPORTED_VERSION',
          supportedVersions: this.supportedVersions,
          defaultVersion: this.defaultVersion
        });
      }
      
      // Verificar si la versión está deprecada
      if (this.isVersionDeprecated(version)) {
        const versionInfo = this.getVersionInfo(version);
        const sunsetDate = this.getVersionSunsetDate(version);
        
        res.set({
          'Deprecation': 'true',
          'Sunset': sunsetDate ? sunsetDate.toISOString() : undefined,
          'Link': versionInfo.migrationGuide ? `<${versionInfo.migrationGuide}>; rel="deprecation"` : undefined
        });
        
        console.warn(`⚠️ Versión deprecada ${version} utilizada por ${req.ip}`);
      }
      
      req.apiVersion = version;
      req.versionInfo = this.getVersionInfo(version);
      next();
    };
  }
  
  /**
   * Middleware para logging de versiones
   * @returns {Function} Middleware de logging
   */
  logVersionUsage() {
    return (req, res, next) => {
      const version = req.apiVersion;
      
      // Log de uso de versiones
      console.log(`📊 API ${version} utilizada: ${req.method} ${req.originalUrl}`);
      
      // Agregar métricas de uso
      if (req.versionInfo) {
        const { deprecated, sunsetDate } = req.versionInfo;
        
        if (deprecated) {
          console.warn(`⚠️ Uso de versión deprecada ${version}`);
        }
        
        if (sunsetDate && new Date() > sunsetDate) {
          console.error(`❌ Versión ${version} ha expirado`);
        }
      }
      
      next();
    };
  }
  
  /**
   * Endpoint para información de versiones
   * @returns {Function} Middleware del endpoint
   */
  getVersionsEndpoint() {
    return (req, res) => {
      const versions = [];
      
      for (const [version, info] of this.versions) {
        versions.push({
          version,
          deprecated: info.deprecated,
          sunsetDate: info.sunsetDate,
          migrationGuide: info.migrationGuide,
          breakingChanges: info.breakingChanges,
          registeredAt: info.registeredAt
        });
      }
      
      res.json({
        success: true,
        data: {
          versions,
          defaultVersion: this.defaultVersion,
          supportedVersions: this.supportedVersions,
          currentTime: new Date().toISOString()
        }
      });
    };
  }
  
  /**
   * Configura el router principal
   * @returns {Object} Router configurado
   */
  setup() {
    // Middleware de validación de versión
    this.router.use(this.validateVersion());
    
    // Middleware de logging
    this.router.use(this.logVersionUsage());
    
    // Endpoint de información de versiones
    this.router.get('/versions', this.getVersionsEndpoint());
    
    return this.router;
  }
}

module.exports = APIVersioning;
```

### **2. Versionado por Headers**

```javascript
// src/middleware/headerVersioning.js
class HeaderVersioning {
  constructor(options = {}) {
    this.headerName = options.headerName || 'api-version';
    this.defaultVersion = options.defaultVersion || 'v1';
    this.supportedVersions = options.supportedVersions || ['v1', 'v2', 'v3'];
    this.requireVersion = options.requireVersion || false;
  }
  
  /**
   * Middleware de versionado por headers
   * @returns {Function} Middleware de versionado
   */
  middleware() {
    return (req, res, next) => {
      let version = req.headers[this.headerName.toLowerCase()];
      
      // Si no se especifica versión, usar la por defecto
      if (!version) {
        if (this.requireVersion) {
          return res.status(400).json({
            success: false,
            error: 'Versión de API requerida en headers',
            code: 'VERSION_REQUIRED',
            headerName: this.headerName,
            supportedVersions: this.supportedVersions
          });
        }
        version = this.defaultVersion;
      }
      
      // Validar versión
      if (!this.supportedVersions.includes(version)) {
        return res.status(400).json({
          success: false,
          error: 'Versión de API no soportada',
          code: 'UNSUPPORTED_VERSION',
          providedVersion: version,
          supportedVersions: this.supportedVersions,
          defaultVersion: this.defaultVersion
        });
      }
      
      // Agregar información de versión al request
      req.apiVersion = version;
      req.versionHeader = this.headerName;
      
      // Agregar headers de respuesta
      res.set({
        'X-API-Version': version,
        'X-API-Version-Header': this.headerName
      });
      
      next();
    };
  }
  
  /**
   * Middleware para deprecación de versiones
   * @param {Object} deprecationInfo - Información de deprecación
   * @returns {Function} Middleware de deprecación
   */
  deprecationWarning(deprecationInfo = {}) {
    const {
      deprecatedVersions = [],
      sunsetDates = {},
      migrationGuides = {}
    } = deprecationInfo;
    
    return (req, res, next) => {
      const version = req.apiVersion;
      
      if (deprecatedVersions.includes(version)) {
        const sunsetDate = sunsetDates[version];
        const migrationGuide = migrationGuides[version];
        
        // Agregar headers de deprecación
        res.set({
          'Deprecation': 'true',
          'Sunset': sunsetDate ? sunsetDate.toISOString() : undefined,
          'Link': migrationGuide ? `<${migrationGuide}>; rel="deprecation"` : undefined
        });
        
        // Log de advertencia
        console.warn(`⚠️ Versión deprecada ${version} utilizada`);
      }
      
      next();
    };
  }
}

module.exports = HeaderVersioning;
```

### **3. Versionado por Query Parameters**

```javascript
// src/middleware/queryVersioning.js
class QueryVersioning {
  constructor(options = {}) {
    this.paramName = options.paramName || 'version';
    this.defaultVersion = options.defaultVersion || 'v1';
    this.supportedVersions = options.supportedVersions || ['v1', 'v2', 'v3'];
    this.requireVersion = options.requireVersion || false;
  }
  
  /**
   * Middleware de versionado por query parameters
   * @returns {Function} Middleware de versionado
   */
  middleware() {
    return (req, res, next) => {
      let version = req.query[this.paramName];
      
      // Si no se especifica versión, usar la por defecto
      if (!version) {
        if (this.requireVersion) {
          return res.status(400).json({
            success: false,
            error: 'Versión de API requerida en query parameters',
            code: 'VERSION_REQUIRED',
            paramName: this.paramName,
            supportedVersions: this.supportedVersions
          });
        }
        version = this.defaultVersion;
      }
      
      // Validar versión
      if (!this.supportedVersions.includes(version)) {
        return res.status(400).json({
          success: false,
          error: 'Versión de API no soportada',
          code: 'UNSUPPORTED_VERSION',
          providedVersion: version,
          supportedVersions: this.supportedVersions,
          defaultVersion: this.defaultVersion
        });
      }
      
      // Agregar información de versión al request
      req.apiVersion = version;
      req.versionParam = this.paramName;
      
      // Agregar headers de respuesta
      res.set({
        'X-API-Version': version,
        'X-API-Version-Param': this.paramName
      });
      
      next();
    };
  }
  
  /**
   * Middleware para logging de versiones
   * @returns {Function} Middleware de logging
   */
  versionLogging() {
    return (req, res, next) => {
      const version = req.apiVersion;
      const url = req.originalUrl;
      
      // Log de uso de versiones
      console.log(`📊 API ${version} utilizada: ${req.method} ${url}`);
      
      // Métricas de uso por versión
      // Aquí podrías integrar con sistemas de métricas como Prometheus
      
      next();
    };
  }
}

module.exports = QueryVersioning;
```

---

## 🔧 Configuración del Sistema de Versionado

### **1. Configuración Principal**

```javascript
// src/config/versioning.js
const APIVersioning = require('../routes/versioning');
const HeaderVersioning = require('../middleware/headerVersioning');
const QueryVersioning = require('../middleware/queryVersioning');

class VersioningConfig {
  constructor() {
    this.apiVersioning = new APIVersioning();
    this.headerVersioning = new HeaderVersioning({
      headerName: 'api-version',
      defaultVersion: 'v1',
      supportedVersions: ['v1', 'v2', 'v3'],
      requireVersion: false
    });
    
    this.queryVersioning = new QueryVersioning({
      paramName: 'version',
      defaultVersion: 'v1',
      supportedVersions: ['v1', 'v2', 'v3'],
      requireVersion: false
    });
  }
  
  /**
   * Configura el sistema de versionado
   * @param {Object} app - Instancia de Express
   * @param {Object} options - Opciones de configuración
   */
  setup(app, options = {}) {
    const {
      strategy = 'url', // 'url', 'header', 'query', 'hybrid'
      enableDeprecationWarnings = true,
      enableVersionLogging = true
    } = options;
    
    switch (strategy) {
      case 'url':
        this.setupURLVersioning(app);
        break;
      case 'header':
        this.setupHeaderVersioning(app);
        break;
      case 'query':
        this.setupQueryVersioning(app);
        break;
      case 'hybrid':
        this.setupHybridVersioning(app);
        break;
      default:
        this.setupURLVersioning(app);
    }
    
    // Configurar deprecación si está habilitada
    if (enableDeprecationWarnings) {
      this.setupDeprecationWarnings();
    }
    
    // Configurar logging si está habilitado
    if (enableVersionLogging) {
      this.setupVersionLogging();
    }
    
    console.log(`✅ Sistema de versionado configurado con estrategia: ${strategy}`);
  }
  
  /**
   * Configura versionado por URL
   * @param {Object} app - Instancia de Express
   */
  setupURLVersioning(app) {
    // Registrar versiones
    this.apiVersioning.registerVersion('v1', require('./v1'), {
      deprecated: false
    });
    
    this.apiVersioning.registerVersion('v2', require('./v2'), {
      deprecated: false
    });
    
    this.apiVersioning.registerVersion('v3', require('./v3'), {
      deprecated: false
    });
    
    // Configurar router
    const versioningRouter = this.apiVersioning.setup();
    app.use('/api', versioningRouter);
  }
  
  /**
   * Configura versionado por headers
   * @param {Object} app - Instancia de Express
   */
  setupHeaderVersioning(app) {
    app.use(this.headerVersioning.middleware());
    
    // Configurar rutas sin prefijo de versión
    app.use('/api', require('./routes'));
  }
  
  /**
   * Configura versionado por query parameters
   * @param {Object} app - Instancia de Express
   */
  setupQueryVersioning(app) {
    app.use(this.queryVersioning.middleware());
    
    // Configurar rutas sin prefijo de versión
    app.use('/api', require('./routes'));
  }
  
  /**
   * Configura versionado híbrido
   * @param {Object} app - Instancia de Express
   */
  setupHybridVersioning(app) {
    // Prioridad: Headers > Query > URL
    app.use(this.headerVersioning.middleware());
    app.use(this.queryVersioning.middleware());
    
    // Configurar rutas con prefijo de versión como fallback
    const versioningRouter = this.apiVersioning.setup();
    app.use('/api', versioningRouter);
  }
  
  /**
   * Configura advertencias de deprecación
   */
  setupDeprecationWarnings() {
    const deprecationInfo = {
      deprecatedVersions: ['v1'],
      sunsetDates: {
        'v1': new Date('2024-12-31')
      },
      migrationGuides: {
        'v1': 'https://api.example.com/migration/v1-to-v2'
      }
    };
    
    // Aplicar a header versioning
    this.headerVersioning.deprecationWarning(deprecationInfo);
    
    // Aplicar a query versioning
    this.queryVersioning.versionLogging();
  }
  
  /**
   * Configura logging de versiones
   */
  setupVersionLogging() {
    // El logging ya está configurado en los middlewares
    console.log('✅ Logging de versiones configurado');
  }
  
  /**
   * Obtiene información de versiones
   * @returns {Object} Información de versiones
   */
  getVersionInfo() {
    return {
      urlVersioning: this.apiVersioning.getAvailableVersions(),
      headerVersioning: this.headerVersioning.supportedVersions,
      queryVersioning: this.queryVersioning.supportedVersions,
      defaultVersion: this.headerVersioning.defaultVersion
    };
  }
}

module.exports = VersioningConfig;
```

---

## 📚 Próximos Pasos

### **Después de completar el versionado de APIs:**

1. ✅ **Estrategias de versionado** implementadas
2. ✅ **Versionado por URL** configurado
3. ✅ **Versionado por headers** implementado
4. ✅ **Versionado por query** configurado

### **Próximo paso:**
- [Implementar documentación automática](02-api-documentation.md)

---

## 🔗 Recursos Adicionales

### **Documentación:**
- [API Versioning Best Practices](https://restfulapi.net/versioning/)
- [Express.js Routing](https://expressjs.com/en/guide/routing.html)
- [HTTP Headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers)

---

*Contenido del Módulo 4: APIs RESTful Avanzadas*
*Archivo: 01-api-versioning.md*
