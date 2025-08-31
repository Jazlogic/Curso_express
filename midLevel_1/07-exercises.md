# 🧪 Ejercicios Prácticos

## 🎯 Objetivo

Implementar 10 ejercicios prácticos que consoliden todos los conceptos aprendidos en el Módulo 4: APIs RESTful Avanzadas.

---

## 📋 Lista de Ejercicios

### **Ejercicio 1: Sistema de Versionado de APIs Completo**

**Objetivo**: Implementar un sistema completo de versionado que soporte múltiples estrategias.

**Implementación**:
```javascript
// Implementar:
// 1. Versionado por URL (/api/v1/users, /api/v2/users)
// 2. Versionado por headers (Accept: application/vnd.api+json;version=2)
// 3. Versionado por query parameters (?version=2)
// 4. Sistema de deprecación con warnings
// 5. Logging de uso de versiones
// 6. Endpoint de información de versiones disponibles
```

**Tareas**:
- [ ] Crear middleware de versionado por URL
- [ ] Implementar versionado por headers
- [ ] Agregar versionado por query parameters
- [ ] Sistema de deprecación automática
- [ ] Logging de uso de versiones
- [ ] Endpoint `/api/versions` con información
- [ ] Tests unitarios para cada estrategia
- [ ] Documentación de uso

---

### **Ejercicio 2: Documentación Automática con Swagger Avanzado**

**Objetivo**: Crear una documentación completa y automática de la API.

**Implementación**:
```javascript
// Implementar:
// 1. Configuración completa de Swagger/OpenAPI 3.0
// 2. Documentación automática de todas las rutas
// 3. Esquemas de request/response detallados
// 4. Ejemplos de uso para cada endpoint
// 5. Autenticación en la documentación
// 6. Endpoints de especificación JSON/YAML
// 7. UI personalizada de Swagger
```

**Tareas**:
- [ ] Configurar Swagger con OpenAPI 3.0
- [ ] Documentar todas las rutas con JSDoc
- [ ] Crear esquemas de modelos completos
- [ ] Agregar ejemplos de request/response
- [ ] Configurar autenticación Bearer
- [ ] Endpoints de especificación
- [ ] UI personalizada con CSS/JS
- [ ] Tests de generación de documentación

---

### **Ejercicio 3: Sistema de Testing Integral Completo**

**Objetivo**: Implementar un sistema completo de testing que cubra todos los aspectos.

**Implementación**:
```javascript
// Implementar:
// 1. Testing unitario de controladores
// 2. Testing de integración de rutas
// 3. Testing de base de datos con MongoMemoryServer
// 4. Testing de middleware personalizado
// 5. Testing de validaciones
// 6. Testing de manejo de errores
// 7. Cobertura de código > 90%
// 8. Tests de performance
```

**Tareas**:
- [ ] Configurar Jest con cobertura completa
- [ ] Tests unitarios para todos los controladores
- [ ] Tests de integración para todas las rutas
- [ ] Tests de middleware (auth, validation, etc.)
- [ ] Tests de base de datos con datos mock
- [ ] Tests de manejo de errores
- [ ] Tests de validaciones Joi
- [ ] Tests de performance con autocannon
- [ ] Configurar CI/CD con tests automáticos

---

### **Ejercicio 4: Sistema de Manejo de Errores Robusto**

**Objetivo**: Crear un sistema completo de manejo de errores con logging y métricas.

**Implementación**:
```javascript
// Implementar:
// 1. Clases de error personalizadas (AppError, DomainErrors)
// 2. Middleware de manejo de errores centralizado
// 3. Logging estructurado de todos los errores
// 4. Métricas de errores en tiempo real
// 5. Respuestas de error consistentes
// 6. Manejo de errores de base de datos
// 7. Manejo de errores de validación
// 8. Sistema de alertas para errores críticos
```

**Tareas**:
- [ ] Crear jerarquía de clases de error
- [ ] Middleware de manejo de errores
- [ ] Logging estructurado con Winston
- [ ] Métricas de errores con Prometheus
- [ ] Respuestas de error estandarizadas
- [ ] Manejo específico de errores de DB
- [ ] Validación de errores con Joi
- [ ] Sistema de alertas con EventEmitter
- [ ] Tests de manejo de errores

---

### **Ejercicio 5: Sistema de Logging y Monitoreo Avanzado**

**Objetivo**: Implementar un sistema completo de logging y métricas de performance.

**Implementación**:
```javascript
// Implementar:
// 1. Logging estructurado con Winston
// 2. Rotación automática de archivos de log
// 3. Métricas de performance en tiempo real
// 4. Métricas de requests HTTP
// 5. Métricas de base de datos
// 6. Métricas de memoria y CPU
// 7. Endpoints de métricas (/metrics)
// 8. Integración con Prometheus
```

**Tareas**:
- [ ] Configurar Winston con rotación de archivos
- [ ] Middleware de logging de requests
- [ ] Sistema de métricas de performance
- [ ] Métricas de HTTP requests
- [ ] Métricas de operaciones de DB
- [ ] Monitoreo de recursos del sistema
- [ ] Endpoint de métricas Prometheus
- [ ] Dashboard de métricas en tiempo real
- [ ] Tests de logging y métricas

---

### **Ejercicio 6: Arquitectura Clean Architecture Completa**

**Objetivo**: Implementar una arquitectura completa siguiendo principios de Clean Architecture.

**Implementación**:
```javascript
// Implementar:
// 1. Estructura de directorios modular
// 2. Capa de entidades (Entities)
// 3. Capa de casos de uso (Use Cases)
// 4. Capa de interfaces (Interfaces)
// 5. Patrón Repository para acceso a datos
// 6. Inyección de dependencias
// 7. Separación de responsabilidades
// 8. Tests unitarios por capa
```

**Tareas**:
- [ ] Reorganizar estructura de directorios
- [ ] Crear entidades de dominio
- [ ] Implementar casos de uso
- [ ] Crear interfaces abstractas
- [ ] Implementar patrón Repository
- [ ] Sistema de inyección de dependencias
- [ ] Separar lógica de negocio
- [ ] Tests unitarios por capa
- [ ] Documentación de arquitectura

---

### **Ejercicio 7: Sistema de Validación Avanzado**

**Objetivo**: Crear un sistema robusto de validación con sanitización y customización.

**Implementación**:
```javascript
// Implementar:
// 1. Validación con Joi para todos los endpoints
// 2. Sanitización de datos de entrada
// 3. Validación personalizada de dominios
// 4. Middleware de validación reutilizable
// 5. Mensajes de error personalizados
// 6. Validación de archivos
// 7. Validación condicional
// 8. Tests de validación
```

**Tareas**:
- [ ] Esquemas Joi para todos los modelos
- [ ] Middleware de validación genérico
- [ ] Sanitización de datos con DOMPurify
- [ ] Validaciones personalizadas por dominio
- [ ] Mensajes de error en múltiples idiomas
- [ ] Validación de archivos con Multer
- [ ] Validaciones condicionales
- [ ] Tests de todos los esquemas
- [ ] Performance de validaciones

---

### **Ejercicio 8: API de E-commerce Completa**

**Objetivo**: Crear una API completa de e-commerce que integre todos los conceptos.

**Implementación**:
```javascript
// Implementar:
// 1. Sistema de usuarios con roles
// 2. Catálogo de productos con categorías
// 3. Sistema de órdenes y carrito
// 4. Sistema de pagos con Stripe
// 5. Sistema de notificaciones
// 6. API de búsqueda avanzada
// 7. Sistema de reviews y ratings
// 8. Dashboard de administración
```

**Tareas**:
- [ ] Modelos de datos completos
- [ ] API RESTful para todos los recursos
- [ ] Sistema de autenticación JWT
- [ ] Autorización basada en roles
- [ ] Integración con Stripe
- [ ] Sistema de notificaciones
- [ ] Búsqueda con Elasticsearch
- [ ] Tests de integración
- [ ] Documentación completa

---

### **Ejercicio 9: Sistema de Cache y Performance**

**Objetivo**: Implementar un sistema completo de cache para optimizar performance.

**Implementación**:
```javascript
// Implementar:
// 1. Cache en memoria con Redis
// 2. Cache de respuestas HTTP
// 3. Cache de consultas de base de datos
// 4. Invalidación inteligente de cache
// 5. Compresión de respuestas
// 6. Rate limiting inteligente
// 7. Métricas de performance
// 8. Tests de performance
```

**Tareas**:
- [ ] Configurar Redis para cache
- [ ] Middleware de cache HTTP
- [ ] Cache de consultas de DB
- [ ] Sistema de invalidación
- [ ] Compresión con gzip/brotli
- [ ] Rate limiting por usuario/IP
- [ ] Métricas de hit/miss ratio
- [ ] Tests de performance
- [ ] Benchmarking con autocannon

---

### **Ejercicio 10: Sistema de Monitoreo y Alertas**

**Objetivo**: Crear un sistema completo de monitoreo con alertas automáticas.

**Implementación**:
```javascript
// Implementar:
// 1. Health checks para todos los servicios
// 2. Métricas de uptime y performance
// 3. Sistema de alertas automáticas
// 4. Dashboard de monitoreo
// 5. Logs centralizados
// 6. Trazabilidad de requests
// 7. Métricas de negocio
// 8. Tests de monitoreo
```

**Tareas**:
- [ ] Health checks para DB, Redis, servicios externos
- [ ] Métricas de uptime y performance
- [ ] Sistema de alertas con thresholds
- [ ] Dashboard con métricas en tiempo real
- [ ] Logs centralizados con Winston
- [ ] Request tracing con UUIDs
- [ ] Métricas de negocio (usuarios, órdenes)
- [ ] Tests de health checks
- [ ] Documentación de monitoreo

---

## 📊 Checklist de Evaluación

### **Criterios de Evaluación**:

- [ ] **Funcionalidad**: ¿El código funciona correctamente?
- [ ] **Arquitectura**: ¿Sigue principios de Clean Architecture?
- [ ] **Testing**: ¿Tiene cobertura de tests > 90%?
- [ ] **Documentación**: ¿Está bien documentado?
- [ ] **Performance**: ¿Cumple con métricas de performance?
- [ ] **Seguridad**: ¿Implementa medidas de seguridad?
- [ ] **Error Handling**: ¿Maneja errores correctamente?
- [ ] **Logging**: ¿Tiene logging estructurado?
- [ ] **Métricas**: ¿Proporciona métricas útiles?
- [ ] **Escalabilidad**: ¿Es escalable horizontalmente?

---

## 🎯 Métricas de Éxito

### **Objetivos de Performance**:
- **Response Time**: < 200ms para 95% de requests
- **Throughput**: > 1000 requests/segundo
- **Error Rate**: < 1% de requests
- **Uptime**: > 99.9%
- **Memory Usage**: < 512MB
- **CPU Usage**: < 70%

### **Objetivos de Calidad**:
- **Test Coverage**: > 90%
- **Code Quality**: A+ en SonarQube
- **Documentation**: 100% de endpoints documentados
- **Security**: 0 vulnerabilidades críticas
- **Performance**: Cumple todos los benchmarks

---

## 🚀 Próximos Pasos

### **Después de completar los ejercicios:**

1. ✅ **Sistema de versionado** implementado
2. ✅ **Documentación automática** configurada
3. ✅ **Testing integral** implementado
4. ✅ **Manejo de errores** robusto
5. ✅ **Logging y monitoreo** avanzado
6. ✅ **Arquitectura escalable** implementada
7. ✅ **Validación avanzada** configurada
8. ✅ **API de e-commerce** completa
9. ✅ **Sistema de cache** optimizado
10. ✅ **Monitoreo y alertas** implementado

### **Próximo paso:**
- [Implementar proyecto integrador](08-project-integrator.md)

---

## 🔗 Recursos Adicionales

### **Herramientas de Testing**:
- [Jest](https://jestjs.io/)
- [Supertest](https://github.com/visionmedia/supertest)
- [MongoDB Memory Server](https://github.com/nodkz/mongodb-memory-server)

### **Herramientas de Performance**:
- [Autocannon](https://github.com/mcollina/autocannon)
- [Artillery](https://artillery.io/)
- [Newman](https://github.com/postmanlabs/newman)

---

*Contenido del Módulo 4: APIs RESTful Avanzadas*
*Archivo: 07-exercises.md*
