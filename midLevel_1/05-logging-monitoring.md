# 📊 Logging y Monitoreo

## 🎯 Objetivo

Implementar un sistema completo de logging estructurado y monitoreo en tiempo real que permita el seguimiento, debugging y análisis del rendimiento de las APIs.

---

## 🔧 Sistema de Logging

### **¿Por qué logging y monitoreo avanzado?**

✅ **Debugging** - Rastreo completo de requests y errores  
✅ **Performance** - Monitoreo de tiempos de respuesta  
✅ **Seguridad** - Auditoría de accesos y operaciones  
✅ **Analytics** - Métricas de uso y comportamiento  
✅ **Alertas** - Notificaciones automáticas de problemas  

---

## 🚀 Implementación del Sistema

### **1. Configuración de Winston**

```javascript
// src/config/logger.js
const winston = require('winston');
const DailyRotateFile = require('winston-daily-rotate-file');
const path = require('path');

class LoggerConfig {
  constructor() {
    this.logDir = 'logs';
    this.maxSize = '20m';
    this.maxFiles = '14d';
    
    this.levels = {
      error: 0,
      warn: 1,
      info: 2,
      http: 3,
      debug: 4
    };
    
    this.colors = {
      error: 'red',
      warn: 'yellow',
      info: 'green',
      http: 'magenta',
      debug: 'white'
    };
    
    winston.addColors(this.colors);
  }
  
  // Formato personalizado para logs
  getCustomFormat() {
    return winston.format.combine(
      winston.format.timestamp({
        format: 'YYYY-MM-DD HH:mm:ss'
      }),
      winston.format.errors({ stack: true }),
      winston.format.json(),
      winston.format.printf(({ timestamp, level, message, stack, ...meta }) => {
        let log = `${timestamp} [${level.toUpperCase()}]: ${message}`;
        
        if (Object.keys(meta).length > 0) {
          log += ` ${JSON.stringify(meta)}`;
        }
        
        if (stack) {
          log += `\n${stack}`;
        }
        
        return log;
      })
    );
  }
  
  // Configurar transportes
  getTransports() {
    const transports = [];
    
    // Console transport para desarrollo
    if (process.env.NODE_ENV !== 'production') {
      transports.push(
        new winston.transports.Console({
          format: winston.format.combine(
            winston.format.colorize(),
            winston.format.simple()
          )
        })
      );
    }
    
    // File transport para todos los niveles
    transports.push(
      new DailyRotateFile({
        filename: path.join(this.logDir, 'application-%DATE%.log'),
        datePattern: 'YYYY-MM-DD',
        zippedArchive: true,
        maxSize: this.maxSize,
        maxFiles: this.maxFiles,
        level: 'info'
      })
    );
    
    // File transport solo para errores
    transports.push(
      new DailyRotateFile({
        filename: path.join(this.logDir, 'error-%DATE%.log'),
        datePattern: 'YYYY-MM-DD',
        zippedArchive: true,
        maxSize: this.maxSize,
        maxFiles: this.maxFiles,
        level: 'error'
      })
    );
    
    // File transport para HTTP requests
    transports.push(
      new DailyRotateFile({
        filename: path.join(this.logDir, 'http-%DATE%.log'),
        datePattern: 'YYYY-MM-DD',
        zippedArchive: true,
        maxSize: this.maxSize,
        maxFiles: this.maxFiles,
        level: 'http'
      })
    );
    
    // File transport para debugging
    if (process.env.NODE_ENV === 'development') {
      transports.push(
        new DailyRotateFile({
          filename: path.join(this.logDir, 'debug-%DATE%.log'),
          datePattern: 'YYYY-MM-DD',
          zippedArchive: true,
          maxSize: this.maxSize,
          maxFiles: this.maxFiles,
          level: 'debug'
        })
      );
    }
    
    return transports;
  }
  
  // Crear logger principal
  createLogger() {
    return winston.createLogger({
      level: process.env.LOG_LEVEL || 'info',
      levels: this.levels,
      format: this.getCustomFormat(),
      transports: this.getTransports(),
      exitOnError: false
    });
  }
}

module.exports = LoggerConfig;
```

### **2. Logger Principal**

```javascript
// src/utils/logger.js
const LoggerConfig = require('../config/logger');

class Logger {
  constructor() {
    const config = new LoggerConfig();
    this.winston = config.createLogger();
  }
  
  // Métodos de logging
  error(message, meta = {}) {
    this.winston.error(message, meta);
  }
  
  warn(message, meta = {}) {
    this.winston.warn(message, meta);
  }
  
  info(message, meta = {}) {
    this.winston.info(message, meta);
  }
  
  http(message, meta = {}) {
    this.winston.http(message, meta);
  }
  
  debug(message, meta = {}) {
    this.winston.debug(message, meta);
  }
  
  // Logging de requests HTTP
  logRequest(req, res, responseTime) {
    const logData = {
      method: req.method,
      url: req.url,
      statusCode: res.statusCode,
      responseTime: `${responseTime}ms`,
      userAgent: req.get('User-Agent'),
      ip: req.ip,
      userId: req.user?.id || 'anonymous',
      requestId: req.id,
      timestamp: new Date().toISOString()
    };
    
    // Log según el status code
    if (res.statusCode >= 400) {
      this.warn('HTTP Request', logData);
    } else {
      this.http('HTTP Request', logData);
    }
  }
  
  // Logging de errores
  logError(error, req = null, meta = {}) {
    const errorData = {
      message: error.message,
      stack: error.stack,
      name: error.name,
      code: error.code,
      statusCode: error.statusCode,
      timestamp: new Date().toISOString(),
      ...meta
    };
    
    if (req) {
      errorData.request = {
        method: req.method,
        url: req.url,
        ip: req.ip,
        userId: req.user?.id || 'anonymous',
        requestId: req.id
      };
    }
    
    this.error('Application Error', errorData);
  }
  
  // Logging de operaciones de base de datos
  logDatabaseOperation(operation, collection, duration, success, error = null) {
    const logData = {
      operation,
      collection,
      duration: `${duration}ms`,
      success,
      timestamp: new Date().toISOString()
    };
    
    if (error) {
      logData.error = error.message;
      this.warn('Database Operation', logData);
    } else {
      this.info('Database Operation', logData);
    }
  }
  
  // Logging de autenticación
  logAuthentication(userId, action, success, details = {}) {
    const logData = {
      userId,
      action,
      success,
      timestamp: new Date().toISOString(),
      ...details
    };
    
    if (success) {
      this.info('Authentication', logData);
    } else {
      this.warn('Authentication Failed', logData);
    }
  }
  
  // Logging de operaciones de archivos
  logFileOperation(operation, filename, size, success, error = null) {
    const logData = {
      operation,
      filename,
      size: `${size} bytes`,
      success,
      timestamp: new Date().toISOString()
    };
    
    if (error) {
      logData.error = error.message;
      this.warn('File Operation', logData);
    } else {
      this.info('File Operation', logData);
    }
  }
  
  // Logging de métricas de performance
  logPerformance(operation, duration, memory, cpu) {
    const logData = {
      operation,
      duration: `${duration}ms`,
      memory: `${memory} MB`,
      cpu: `${cpu}%`,
      timestamp: new Date().toISOString()
    };
    
    this.info('Performance Metrics', logData);
  }
}

// Crear instancia singleton
const logger = new Logger();

module.exports = { logger, Logger };
```

---

## 📊 Sistema de Monitoreo

### **1. Métricas de Performance**

```javascript
// src/utils/metrics.js
const { performance } = require('perf_hooks');
const { EventEmitter } = require('events');

class MetricsCollector extends EventEmitter {
  constructor() {
    super();
    this.metrics = {
      requests: {
        total: 0,
        successful: 0,
        failed: 0,
        byMethod: {},
        byEndpoint: {},
        byStatus: {}
      },
      performance: {
        responseTime: {
          min: Infinity,
          max: 0,
          avg: 0,
          p95: 0,
          p99: 0
        },
        memory: {
          min: Infinity,
          max: 0,
          avg: 0
        },
        cpu: {
          min: Infinity,
          max: 0,
          avg: 0
        }
      },
      errors: {
        total: 0,
        byType: {},
        byEndpoint: {}
      },
      database: {
        operations: 0,
        slowQueries: 0,
        errors: 0
      },
      authentication: {
        logins: 0,
        failures: 0,
        tokenRefreshes: 0
      }
    };
    
    this.responseTimes = [];
    this.memoryUsage = [];
    this.cpuUsage = [];
    
    // Limpiar métricas antiguas cada hora
    setInterval(() => this.cleanupMetrics(), 60 * 60 * 1000);
  }
  
  // Registrar request
  recordRequest(method, endpoint, statusCode, responseTime) {
    // Métricas generales
    this.metrics.requests.total++;
    
    if (statusCode < 400) {
      this.metrics.requests.successful++;
    } else {
      this.metrics.requests.failed++;
    }
    
    // Métricas por método
    if (!this.metrics.requests.byMethod[method]) {
      this.metrics.requests.byMethod[method] = 0;
    }
    this.metrics.requests.byMethod[method]++;
    
    // Métricas por endpoint
    if (!this.metrics.requests.byEndpoint[endpoint]) {
      this.metrics.requests.byEndpoint[endpoint] = 0;
    }
    this.metrics.requests.byEndpoint[endpoint]++;
    
    // Métricas por status
    if (!this.metrics.requests.byStatus[statusCode]) {
      this.metrics.requests.byStatus[statusCode] = 0;
    }
    this.metrics.requests.byStatus[statusCode]++;
    
    // Métricas de performance
    this.recordResponseTime(responseTime);
    
    // Emitir evento
    this.emit('request', { method, endpoint, statusCode, responseTime });
  }
  
  // Registrar tiempo de respuesta
  recordResponseTime(responseTime) {
    this.responseTimes.push(responseTime);
    
    // Mantener solo los últimos 1000 tiempos
    if (this.responseTimes.length > 1000) {
      this.responseTimes.shift();
    }
    
    // Calcular estadísticas
    const sorted = [...this.responseTimes].sort((a, b) => a - b);
    const len = sorted.length;
    
    this.metrics.performance.responseTime.min = Math.min(this.metrics.performance.responseTime.min, responseTime);
    this.metrics.performance.responseTime.max = Math.max(this.metrics.performance.responseTime.max, responseTime);
    this.metrics.performance.responseTime.avg = sorted.reduce((a, b) => a + b, 0) / len;
    this.metrics.performance.responseTime.p95 = sorted[Math.floor(len * 0.95)];
    this.metrics.performance.responseTime.p99 = sorted[Math.floor(len * 0.99)];
  }
  
  // Registrar uso de memoria
  recordMemoryUsage() {
    const memUsage = process.memoryUsage();
    const memoryMB = Math.round(memUsage.heapUsed / 1024 / 1024);
    
    this.memoryUsage.push(memoryMB);
    
    // Mantener solo los últimos 1000 registros
    if (this.memoryUsage.length > 1000) {
      this.memoryUsage.shift();
    }
    
    // Calcular estadísticas
    this.metrics.performance.memory.min = Math.min(this.metrics.performance.memory.min, memoryMB);
    this.metrics.performance.memory.max = Math.max(this.metrics.performance.memory.max, memoryMB);
    this.metrics.performance.memory.avg = this.memoryUsage.reduce((a, b) => a + b, 0) / this.memoryUsage.length;
  }
  
  // Registrar uso de CPU
  recordCpuUsage() {
    const startUsage = process.cpuUsage();
    
    setTimeout(() => {
      const endUsage = process.cpuUsage(startUsage);
      const cpuPercent = Math.round((endUsage.user + endUsage.system) / 1000);
      
      this.cpuUsage.push(cpuPercent);
      
      // Mantener solo los últimos 1000 registros
      if (this.cpuUsage.length > 1000) {
        this.cpuUsage.shift();
      }
      
      // Calcular estadísticas
      this.metrics.performance.cpu.min = Math.min(this.metrics.performance.cpu.min, cpuPercent);
      this.metrics.performance.cpu.max = Math.max(this.metrics.performance.cpu.max, cpuPercent);
      this.metrics.performance.cpu.avg = this.cpuUsage.reduce((a, b) => a + b, 0) / this.cpuUsage.length;
    }, 100);
  }
  
  // Registrar error
  recordError(errorType, endpoint, error) {
    this.metrics.errors.total++;
    
    if (!this.metrics.errors.byType[errorType]) {
      this.metrics.errors.byType[errorType] = 0;
    }
    this.metrics.errors.byType[errorType]++;
    
    if (!this.metrics.errors.byEndpoint[endpoint]) {
      this.metrics.errors.byEndpoint[endpoint] = 0;
    }
    this.metrics.errors.byEndpoint[endpoint]++;
    
    // Emitir evento
    this.emit('error', { errorType, endpoint, error });
  }
  
  // Registrar operación de base de datos
  recordDatabaseOperation(operation, duration, success, error = null) {
    this.metrics.database.operations++;
    
    if (!success) {
      this.metrics.database.errors++;
    }
    
    if (duration > 1000) { // Queries lentas > 1 segundo
      this.metrics.database.slowQueries++;
    }
    
    // Emitir evento
    this.emit('database', { operation, duration, success, error });
  }
  
  // Registrar autenticación
  recordAuthentication(action, success) {
    if (action === 'login') {
      if (success) {
        this.metrics.authentication.logins++;
      } else {
        this.metrics.authentication.failures++;
      }
    } else if (action === 'tokenRefresh') {
      this.metrics.authentication.tokenRefreshes++;
    }
    
    // Emitir evento
    this.emit('authentication', { action, success });
  }
  
  // Obtener métricas
  getMetrics() {
    return {
      ...this.metrics,
      timestamp: new Date().toISOString(),
      uptime: process.uptime()
    };
  }
  
  // Obtener métricas en formato Prometheus
  getPrometheusMetrics() {
    let prometheus = '';
    
    // Métricas de requests
    prometheus += `# HELP http_requests_total Total number of HTTP requests\n`;
    prometheus += `# TYPE http_requests_total counter\n`;
    prometheus += `http_requests_total{method="total"} ${this.metrics.requests.total}\n`;
    prometheus += `http_requests_total{method="successful"} ${this.metrics.requests.successful}\n`;
    prometheus += `http_requests_total{method="failed"} ${this.metrics.requests.failed}\n`;
    
    // Métricas de response time
    prometheus += `# HELP http_response_time_seconds HTTP response time in seconds\n`;
    prometheus += `# TYPE http_response_time_seconds histogram\n`;
    prometheus += `http_response_time_seconds{quantile="0.5"} ${this.metrics.performance.responseTime.avg / 1000}\n`;
    prometheus += `http_response_time_seconds{quantile="0.95"} ${this.metrics.performance.responseTime.p95 / 1000}\n`;
    prometheus += `http_response_time_seconds{quantile="0.99"} ${this.metrics.performance.responseTime.p99 / 1000}\n`;
    
    // Métricas de memoria
    prometheus += `# HELP process_memory_usage_bytes Memory usage in bytes\n`;
    prometheus += `# TYPE process_memory_usage_bytes gauge\n`;
    prometheus += `process_memory_usage_bytes ${this.metrics.performance.memory.avg * 1024 * 1024}\n`;
    
    return prometheus;
  }
  
  // Limpiar métricas antiguas
  cleanupMetrics() {
    // Limpiar arrays de métricas
    this.responseTimes = this.responseTimes.slice(-100);
    this.memoryUsage = this.memoryUsage.slice(-100);
    this.cpuUsage = this.cpuUsage.slice(-100);
    
    // Resetear contadores si es necesario
    if (this.metrics.requests.total > 1000000) {
      this.metrics.requests.total = Math.floor(this.metrics.requests.total / 2);
      this.metrics.requests.successful = Math.floor(this.metrics.requests.successful / 2);
      this.metrics.requests.failed = Math.floor(this.metrics.requests.failed / 2);
    }
  }
  
  // Resetear métricas
  resetMetrics() {
    this.metrics = {
      requests: { total: 0, successful: 0, failed: 0, byMethod: {}, byEndpoint: {}, byStatus: {} },
      performance: { responseTime: { min: Infinity, max: 0, avg: 0, p95: 0, p99: 0 }, memory: { min: Infinity, max: 0, avg: 0 }, cpu: { min: Infinity, max: 0, avg: 0 } },
      errors: { total: 0, byType: {}, byEndpoint: {} },
      database: { operations: 0, slowQueries: 0, errors: 0 },
      authentication: { logins: 0, failures: 0, tokenRefreshes: 0 }
    };
    
    this.responseTimes = [];
    this.memoryUsage = [];
    this.cpuUsage = [];
    
    this.emit('reset');
  }
}

module.exports = MetricsCollector;
```

---

## 🔍 Middleware de Logging

### **1. Middleware de Request Logging**

```javascript
// src/middleware/requestLogger.js
const { logger } = require('../utils/logger');
const MetricsCollector = require('../utils/metrics');

class RequestLogger {
  constructor(metricsCollector) {
    this.metrics = metricsCollector;
  }
  
  // Middleware principal de logging
  logRequest() {
    return (req, res, next) => {
      // Generar request ID si no existe
      if (!req.id) {
        req.id = this.generateRequestId();
      }
      
      // Agregar request ID a response locals
      res.locals.requestId = req.id;
      
      // Capturar tiempo de inicio
      const startTime = Date.now();
      
      // Capturar response body original
      const originalSend = res.send;
      let responseBody = '';
      
      res.send = function(body) {
        responseBody = body;
        originalSend.call(this, body);
      };
      
      // Log cuando la respuesta termine
      res.on('finish', () => {
        const responseTime = Date.now() - startTime;
        
        // Log del request
        logger.logRequest(req, res, responseTime);
        
        // Registrar métricas
        if (this.metrics) {
          this.metrics.recordRequest(
            req.method,
            req.route?.path || req.path,
            res.statusCode,
            responseTime
          );
        }
        
        // Log de response body para debugging (solo en desarrollo)
        if (process.env.NODE_ENV === 'development' && responseBody) {
          try {
            const parsed = JSON.parse(responseBody);
            logger.debug('Response Body', {
              requestId: req.id,
              url: req.url,
              statusCode: res.statusCode,
              body: parsed
            });
          } catch (e) {
            // Response no es JSON
          }
        }
      });
      
      next();
    };
  }
  
  // Middleware de logging de errores
  logErrors() {
    return (err, req, res, next) => {
      // Log del error
      logger.logError(err, req);
      
      // Registrar métricas de error
      if (this.metrics) {
        this.metrics.recordError(
          err.name || 'UnknownError',
          req.route?.path || req.path,
          err
        );
      }
      
      next(err);
    };
  }
  
  // Middleware de logging de performance
  logPerformance() {
    return (req, res, next) => {
      const startTime = process.hrtime();
      
      res.on('finish', () => {
        const [seconds, nanoseconds] = process.hrtime(startTime);
        const duration = (seconds * 1000 + nanoseconds / 1000000).toFixed(2);
        
        // Log de performance
        logger.logPerformance(
          `${req.method} ${req.route?.path || req.path}`,
          duration,
          Math.round(process.memoryUsage().heapUsed / 1024 / 1024),
          0 // CPU usage se mide por separado
        );
      });
      
      next();
    };
  }
  
  // Generar request ID
  generateRequestId() {
    return `req_${Date.now()}_${Math.random().toString(36).substr(2, 9)}`;
  }
}

module.exports = RequestLogger;
```

---

## 📚 Próximos Pasos

### **Después de completar logging y monitoreo:**

1. ✅ **Configuración de Winston** implementada
2. ✅ **Logger principal** configurado
3. ✅ **Sistema de métricas** implementado
4. ✅ **Middleware de logging** configurado

### **Próximo paso:**
- [Implementar arquitectura escalable](06-scalable-architecture.md)

---

## 🔗 Recursos Adicionales

### **Documentación:**
- [Winston Documentation](https://github.com/winstonjs/winston)
- [Winston Daily Rotate File](https://github.com/winstonjs/winston-daily-rotate-file)
- [Node.js Performance Hooks](https://nodejs.org/api/perf_hooks.html)

---

*Contenido del Módulo 4: APIs RESTful Avanzadas*
*Archivo: 05-logging-monitoring.md*
