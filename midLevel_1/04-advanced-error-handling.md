# 🚨 Manejo de Errores Avanzado

## 🎯 Objetivo

Implementar un sistema robusto y centralizado de manejo de errores que proporcione respuestas consistentes, logging detallado y debugging efectivo para todas las APIs.

---

## 🔧 Sistema de Manejo de Errores

### **¿Por qué manejo de errores avanzado?**

✅ **Consistencia** - Respuestas de error uniformes en toda la API  
✅ **Debugging** - Información detallada para desarrolladores  
✅ **Logging** - Registro centralizado de todos los errores  
✅ **Monitoreo** - Alertas y métricas de errores  
✅ **UX** - Mensajes claros para usuarios finales  

---

## 🚀 Implementación del Sistema

### **1. Clases de Error Personalizadas**

```javascript
// src/errors/AppError.js
class AppError extends Error {
  constructor(message, statusCode, errorCode, details = null) {
    super(message);
    
    this.statusCode = statusCode;
    this.errorCode = errorCode;
    this.details = details;
    this.isOperational = true;
    this.timestamp = new Date().toISOString();
    this.requestId = null;
    
    // Capturar stack trace
    Error.captureStackTrace(this, this.constructor);
  }
  
  // Métodos estáticos para crear errores comunes
  static badRequest(message, details = null) {
    return new AppError(message, 400, 'BAD_REQUEST', details);
  }
  
  static unauthorized(message = 'No autorizado', details = null) {
    return new AppError(message, 401, 'UNAUTHORIZED', details);
  }
  
  static forbidden(message = 'Acceso prohibido', details = null) {
    return new AppError(message, 403, 'FORBIDDEN', details);
  }
  
  static notFound(message = 'Recurso no encontrado', details = null) {
    return new AppError(message, 404, 'NOT_FOUND', details);
  }
  
  static conflict(message, details = null) {
    return new AppError(message, 409, 'CONFLICT', details);
  }
  
  static validationError(message = 'Error de validación', details = null) {
    return new AppError(message, 422, 'VALIDATION_ERROR', details);
  }
  
  static tooManyRequests(message = 'Demasiadas solicitudes', details = null) {
    return new AppError(message, 429, 'TOO_MANY_REQUESTS', details);
  }
  
  static internal(message = 'Error interno del servidor', details = null) {
    return new AppError(message, 500, 'INTERNAL_ERROR', details);
  }
  
  static serviceUnavailable(message = 'Servicio no disponible', details = null) {
    return new AppError(message, 503, 'SERVICE_UNAVAILABLE', details);
  }
  
  // Método para agregar request ID
  setRequestId(requestId) {
    this.requestId = requestId;
    return this;
  }
  
  // Método para serializar el error
  toJSON() {
    return {
      success: false,
      error: {
        message: this.message,
        code: this.errorCode,
        statusCode: this.statusCode,
        timestamp: this.timestamp,
        requestId: this.requestId,
        ...(this.details && { details: this.details })
      }
    };
  }
}

module.exports = AppError;
```

### **2. Errores Específicos del Dominio**

```javascript
// src/errors/DomainErrors.js
const AppError = require('./AppError');

class DomainErrors {
  // Errores de Usuario
  static userNotFound(userId) {
    return AppError.notFound(
      'Usuario no encontrado',
      { userId, resource: 'User' }
    );
  }
  
  static userAlreadyExists(email) {
    return AppError.conflict(
      'El usuario ya existe',
      { email, field: 'email' }
    );
  }
  
  static invalidCredentials() {
    return AppError.unauthorized(
      'Credenciales inválidas',
      { field: 'email/password' }
    );
  }
  
  static insufficientPermissions(requiredRole, userRole) {
    return AppError.forbidden(
      'Permisos insuficientes',
      { 
        requiredRole, 
        userRole, 
        action: 'access_resource' 
      }
    );
  }
  
  // Errores de Producto
  static productNotFound(productId) {
    return AppError.notFound(
      'Producto no encontrado',
      { productId, resource: 'Product' }
    );
  }
  
  static productOutOfStock(productId, requestedQuantity, availableQuantity) {
    return AppError.conflict(
      'Producto sin stock suficiente',
      { 
        productId, 
        requestedQuantity, 
        availableQuantity 
      }
    );
  }
  
  // Errores de Validación
  static validationFailed(validationErrors) {
    return AppError.validationError(
      'Error de validación',
      validationErrors
    );
  }
  
  static invalidIdFormat(id, field) {
    return AppError.badRequest(
      'Formato de ID inválido',
      { id, field, expectedFormat: 'ObjectId' }
    );
  }
  
  // Errores de Base de Datos
  static databaseConnectionFailed(operation) {
    return AppError.serviceUnavailable(
      'Error de conexión a la base de datos',
      { operation, retry: true }
    );
  }
  
  static databaseOperationFailed(operation, details) {
    return AppError.internal(
      'Error en operación de base de datos',
      { operation, details }
    );
  }
  
  // Errores de Autenticación
  static tokenExpired(tokenType) {
    return AppError.unauthorized(
      'Token expirado',
      { tokenType, action: 'refresh_token' }
    );
  }
  
  static invalidToken(tokenType, reason) {
    return AppError.unauthorized(
      'Token inválido',
      { tokenType, reason }
    );
  }
  
  static tokenBlacklisted(tokenId) {
    return AppError.unauthorized(
      'Token revocado',
      { tokenId, action: 'login_required' }
    );
  }
  
  // Errores de Rate Limiting
  static rateLimitExceeded(limit, window, retryAfter) {
    return AppError.tooManyRequests(
      'Límite de solicitudes excedido',
      { 
        limit, 
        window, 
        retryAfter,
        action: 'wait_and_retry' 
      }
    );
  }
  
  // Errores de Archivos
  static fileUploadFailed(originalName, reason) {
    return AppError.internal(
      'Error al subir archivo',
      { originalName, reason }
    );
  }
  
  static fileNotFound(fileId) {
    return AppError.notFound(
      'Archivo no encontrado',
      { fileId, resource: 'File' }
    );
  }
  
  static invalidFileType(allowedTypes, receivedType) {
    return AppError.badRequest(
      'Tipo de archivo no permitido',
      { allowedTypes, receivedType }
    );
  }
  
  static fileTooLarge(maxSize, receivedSize) {
    return AppError.badRequest(
      'Archivo demasiado grande',
      { maxSize, receivedSize, unit: 'bytes' }
    );
  }
}

module.exports = DomainErrors;
```

### **3. Middleware de Manejo de Errores**

```javascript
// src/middleware/errorHandler.js
const AppError = require('../errors/AppError');
const DomainErrors = require('../errors/DomainErrors');
const { logger } = require('../utils/logger');

class ErrorHandler {
  // Middleware principal de manejo de errores
  static handleError(err, req, res, next) {
    // Generar request ID si no existe
    const requestId = req.id || this.generateRequestId();
    
    // Agregar request ID al error
    if (err instanceof AppError) {
      err.setRequestId(requestId);
    }
    
    // Log del error
    this.logError(err, req, requestId);
    
    // Determinar si es un error operacional
    if (err.isOperational) {
      return this.sendOperationalError(err, res);
    }
    
    // Error no operacional (crítico)
    return this.sendCriticalError(err, res, requestId);
  }
  
  // Manejar errores operacionales
  static sendOperationalError(err, res) {
    const errorResponse = err.toJSON();
    
    res.status(err.statusCode).json(errorResponse);
  }
  
  // Manejar errores críticos
  static sendCriticalError(err, res, requestId) {
    // En producción, no exponer detalles internos
    const isProduction = process.env.NODE_ENV === 'production';
    
    const errorResponse = {
      success: false,
      error: {
        message: isProduction ? 'Error interno del servidor' : err.message,
        code: 'INTERNAL_ERROR',
        statusCode: 500,
        timestamp: new Date().toISOString(),
        requestId,
        ...(isProduction && { 
          support: process.env.SUPPORT_EMAIL || 'support@api.com' 
        })
      }
    };
    
    res.status(500).json(errorResponse);
  }
  
  // Log de errores
  static logError(err, req, requestId) {
    const errorLog = {
      requestId,
      timestamp: new Date().toISOString(),
      method: req.method,
      url: req.url,
      userAgent: req.get('User-Agent'),
      ip: req.ip,
      userId: req.user?.id || 'anonymous',
      error: {
        message: err.message,
        stack: err.stack,
        statusCode: err.statusCode || 500,
        errorCode: err.errorCode || 'UNKNOWN_ERROR',
        isOperational: err.isOperational || false
      },
      request: {
        body: req.body,
        query: req.query,
        params: req.params,
        headers: this.sanitizeHeaders(req.headers)
      }
    };
    
    if (err.isOperational) {
      logger.warn('Error operacional:', errorLog);
    } else {
      logger.error('Error crítico:', errorLog);
    }
  }
  
  // Sanitizar headers sensibles
  static sanitizeHeaders(headers) {
    const sanitized = { ...headers };
    const sensitiveFields = ['authorization', 'cookie', 'x-api-key'];
    
    sensitiveFields.forEach(field => {
      if (sanitized[field]) {
        sanitized[field] = '[REDACTED]';
      }
    });
    
    return sanitized;
  }
  
  // Generar request ID
  static generateRequestId() {
    return `req_${Date.now()}_${Math.random().toString(36).substr(2, 9)}`;
  }
  
  // Middleware para capturar errores asíncronos
  static catchAsync(fn) {
    return (req, res, next) => {
      Promise.resolve(fn(req, res, next)).catch(next);
    };
  }
  
  // Middleware para manejar errores de validación
  static handleValidationError(err) {
    if (err.name === 'ValidationError') {
      const validationErrors = Object.values(err.errors).map(error => ({
        field: error.path,
        message: error.message,
        value: error.value
      }));
      
      return DomainErrors.validationFailed(validationErrors);
    }
    
    return err;
  }
  
  // Middleware para manejar errores de MongoDB
  static handleMongoError(err) {
    if (err.name === 'MongoError' || err.name === 'MongoServerError') {
      switch (err.code) {
        case 11000: // Duplicate key
          const field = Object.keys(err.keyValue)[0];
          const value = err.keyValue[field];
          return DomainErrors.userAlreadyExists(value);
          
        case 121: // Document validation failed
          return DomainErrors.validationFailed(err.errmsg);
          
        default:
          return DomainErrors.databaseOperationFailed('unknown', err.message);
      }
    }
    
    return err;
  }
  
  // Middleware para manejar errores de JWT
  static handleJWTError(err) {
    if (err.name === 'JsonWebTokenError') {
      return DomainErrors.invalidToken('access', 'malformed');
    }
    
    if (err.name === 'TokenExpiredError') {
      return DomainErrors.tokenExpired('access');
    }
    
    return err;
  }
  
  // Middleware para manejar errores de Cast (ObjectId inválido)
  static handleCastError(err) {
    if (err.name === 'CastError') {
      return DomainErrors.invalidIdFormat(err.value, err.path);
    }
    
    return err;
  }
  
  // Middleware para manejar errores de archivos
  static handleMulterError(err) {
    if (err.code === 'LIMIT_FILE_SIZE') {
      return DomainErrors.fileTooLarge(
        process.env.MAX_FILE_SIZE || 5242880, // 5MB default
        err.size
      );
    }
    
    if (err.code === 'LIMIT_FILE_COUNT') {
      return AppError.badRequest(
        'Demasiados archivos',
        { 
          maxFiles: process.env.MAX_FILES || 5,
          receivedFiles: err.files?.length || 0
        }
      );
    }
    
    if (err.code === 'LIMIT_UNEXPECTED_FILE') {
      return AppError.badRequest(
        'Campo de archivo inesperado',
        { field: err.field }
      );
    }
    
    return err;
  }
}

module.exports = ErrorHandler;
```

---

## 🔄 Middleware de Respuesta

### **1. Middleware de Respuesta Exitosa**

```javascript
// src/middleware/responseHandler.js
class ResponseHandler {
  // Respuesta exitosa estándar
  static success(res, data = null, message = 'Operación exitosa', statusCode = 200) {
    const response = {
      success: true,
      message,
      timestamp: new Date().toISOString(),
      requestId: res.locals.requestId
    };
    
    if (data !== null) {
      response.data = data;
    }
    
    res.status(statusCode).json(response);
  }
  
  // Respuesta de creación
  static created(res, data, message = 'Recurso creado exitosamente') {
    return this.success(res, data, message, 201);
  }
  
  // Respuesta de actualización
  static updated(res, data, message = 'Recurso actualizado exitosamente') {
    return this.success(res, data, message, 200);
  }
  
  // Respuesta de eliminación
  static deleted(res, message = 'Recurso eliminado exitosamente') {
    return this.success(res, null, message, 200);
  }
  
  // Respuesta con paginación
  static paginated(res, data, pagination, message = 'Datos obtenidos exitosamente') {
    const response = {
      success: true,
      message,
      data,
      pagination,
      timestamp: new Date().toISOString(),
      requestId: res.locals.requestId
    };
    
    res.status(200).json(response);
  }
  
  // Respuesta de lista vacía
  static emptyList(res, message = 'No se encontraron resultados') {
    return this.success(res, [], message, 200);
  }
  
  // Respuesta de operación en lote
  static batchOperation(res, results, message = 'Operación en lote completada') {
    const response = {
      success: true,
      message,
      results: {
        total: results.length,
        successful: results.filter(r => r.success).length,
        failed: results.filter(r => !r.success).length,
        details: results
      },
      timestamp: new Date().toISOString(),
      requestId: res.locals.requestId
    };
    
    res.status(200).json(response);
  }
  
  // Respuesta de validación exitosa
  static validationSuccess(res, message = 'Validación exitosa') {
    return this.success(res, null, message, 200);
  }
  
  // Respuesta de autenticación exitosa
  static authenticationSuccess(res, user, token, refreshToken = null) {
    const response = {
      success: true,
      message: 'Autenticación exitosa',
      data: {
        user: {
          id: user._id,
          email: user.email,
          firstName: user.firstName,
          lastName: user.lastName,
          role: user.role,
          isActive: user.isActive
        },
        token,
        expiresIn: process.env.JWT_EXPIRES_IN || '1h'
      },
      timestamp: new Date().toISOString(),
      requestId: res.locals.requestId
    };
    
    if (refreshToken) {
      response.data.refreshToken = refreshToken;
    }
    
    res.status(200).json(response);
  }
  
  // Respuesta de logout exitoso
  static logoutSuccess(res, message = 'Sesión cerrada exitosamente') {
    return this.success(res, null, message, 200);
  }
  
  // Respuesta de refresh token exitoso
  static refreshSuccess(res, newToken, message = 'Token renovado exitosamente') {
    const response = {
      success: true,
      message,
      data: {
        token: newToken,
        expiresIn: process.env.JWT_EXPIRES_IN || '1h'
      },
      timestamp: new Date().toISOString(),
      requestId: res.locals.requestId
    };
    
    res.status(200).json(response);
  }
}

module.exports = ResponseHandler;
```

---

## 📚 Próximos Pasos

### **Después de completar el manejo de errores avanzado:**

1. ✅ **Clases de error personalizadas** implementadas
2. ✅ **Errores específicos del dominio** definidos
3. ✅ **Middleware de manejo de errores** configurado
4. ✅ **Middleware de respuesta exitosa** implementado

### **Próximo paso:**
- [Implementar logging y monitoreo](05-logging-monitoring.md)

---

## 🔗 Recursos Adicionales

### **Documentación:**
- [Express Error Handling](https://expressjs.com/en/guide/error-handling.html)
- [Node.js Error Handling](https://nodejs.org/api/errors.html)
- [HTTP Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)

---

*Contenido del Módulo 4: APIs RESTful Avanzadas*
*Archivo: 04-advanced-error-handling.md*
