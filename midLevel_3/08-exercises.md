# Ejercicios Prácticos - Módulo 6: Performance y Optimización

## Descripción
Este archivo contiene 10 ejercicios prácticos que cubren todos los conceptos del módulo de Performance y Optimización. Cada ejercicio está diseñado para aplicar las técnicas aprendidas en situaciones reales.

## Objetivos
- Implementar estrategias de caching efectivas
- Optimizar consultas de base de datos
- Configurar compresión y rate limiting
- Implementar métricas de rendimiento
- Realizar load testing y benchmarking
- Aplicar técnicas de optimización avanzadas

## Ejercicios

### Ejercicio 1: Sistema de Cache Inteligente con Redis
**Objetivo**: Implementar un sistema de cache que optimice el rendimiento de una API de productos.

**Requisitos**:
- Configurar Redis como cache
- Implementar cache para listado de productos
- Cache para productos individuales con TTL diferente
- Invalidación automática cuando se actualiza un producto
- Fallback a base de datos si Redis falla

**Entregables**:
- Middleware de cache configurable
- Servicio de productos con cache integrado
- Sistema de invalidación de cache
- Tests que demuestren la mejora de rendimiento

**Criterios de Evaluación**:
- Cache funciona correctamente con Redis
- Fallback graceful a base de datos
- Invalidación automática implementada
- Mejora medible en tiempo de respuesta

---

### Ejercicio 2: Optimización de Base de Datos con Índices
**Objetivo**: Optimizar consultas de base de datos implementando índices estratégicos y consultas eficientes.

**Requisitos**:
- Crear índices compuestos para consultas frecuentes
- Implementar paginación eficiente con índices
- Optimizar consultas de agregación
- Usar `lean()` para consultas de solo lectura
- Implementar connection pooling

**Entregables**:
- Modelos con índices optimizados
- Servicios con consultas optimizadas
- Sistema de paginación eficiente
- Configuración de connection pooling
- Comparación de rendimiento antes/después

**Criterios de Evaluación**:
- Índices creados correctamente
- Consultas optimizadas implementadas
- Mejora medible en tiempo de consulta
- Connection pooling configurado

---

### Ejercicio 3: Sistema de Compresión y Rate Limiting
**Objetivo**: Implementar compresión de respuestas y rate limiting inteligente para proteger la API.

**Requisitos**:
- Configurar compresión gzip/brotli
- Implementar rate limiting por IP y usuario
- Rate limiting específico para endpoints sensibles
- Compresión condicional basada en tipo de contenido
- Circuit breaker para servicios externos

**Entregables**:
- Middleware de compresión configurado
- Sistema de rate limiting con Redis
- Circuit breaker implementado
- Tests de carga que demuestren la protección
- Métricas de compresión y rate limiting

**Criterios de Evaluación**:
- Compresión funciona correctamente
- Rate limiting protege contra abuso
- Circuit breaker maneja fallos gracefully
- Métricas disponibles para monitoreo

---

### Ejercicio 4: Sistema de Métricas de Rendimiento
**Objetivo**: Crear un sistema completo de métricas que monitoree el rendimiento de la aplicación.

**Requisitos**:
- Recolector de métricas personalizado
- Métricas de requests HTTP (RPS, latencia, errores)
- Métricas de base de datos (tiempo de consulta, conexiones)
- Métricas de sistema (memoria, CPU)
- Endpoints de health check y métricas

**Entregables**:
- Sistema de métricas implementado
- Endpoints de health check
- Dashboard básico de métricas
- Exportación en formato Prometheus
- Alertas para métricas críticas

**Criterios de Evaluación**:
- Métricas se recolectan correctamente
- Health checks funcionan
- Dashboard muestra información útil
- Formato Prometheus implementado

---

### Ejercicio 5: Load Testing y Benchmarking
**Objetivo**: Implementar tests de carga y benchmarking para medir el rendimiento de la aplicación.

**Requisitos**:
- Tests de carga con Autocannon
- Configuración de Artillery para APIs complejas
- Benchmarking de funciones críticas
- Comparación de rendimiento antes/después de optimizaciones
- Reportes de testing automatizados

**Entregables**:
- Scripts de load testing configurados
- Configuración de Artillery
- Sistema de benchmarking
- Reportes de rendimiento
- Análisis de resultados

**Criterios de Evaluación**:
- Tests de carga ejecutan correctamente
- Artillery simula flujos reales
- Benchmarking compara funciones
- Reportes son claros y útiles

---

### Ejercicio 6: Lazy Loading y Code Splitting
**Objetivo**: Implementar técnicas de lazy loading para optimizar el uso de memoria y tiempo de carga.

**Requisitos**:
- Sistema de lazy loading para servicios
- Middleware que cargue módulos bajo demanda
- Precarga de módulos críticos
- Pool de memoria para objetos frecuentes
- Optimización de garbage collection

**Entregables**:
- Sistema de lazy loading implementado
- Middleware de carga diferida
- Pool de memoria configurado
- Optimizador de garbage collection
- Tests de rendimiento de memoria

**Criterios de Evaluación**:
- Lazy loading funciona correctamente
- Pool de memoria optimiza uso
- Garbage collection optimizado
- Mejora en uso de memoria

---

### Ejercicio 7: Async Queue con Prioridades
**Objetivo**: Crear un sistema de colas asíncronas que maneje tareas con diferentes prioridades.

**Requisitos**:
- Cola asíncrona con sistema de prioridades
- Worker threads para tareas pesadas
- Manejo de tareas en background
- Monitoreo de estado de la cola
- Sistema de reintentos y fallbacks

**Entregables**:
- Sistema de colas implementado
- Worker threads configurados
- Monitoreo de colas
- Sistema de reintentos
- Tests de concurrencia

**Criterios de Evaluación**:
- Colas manejan prioridades correctamente
- Worker threads procesan tareas
- Monitoreo funciona
- Sistema es robusto bajo carga

---

### Ejercicio 8: Sistema de Monitoreo y Observabilidad
**Objetivo**: Implementar un sistema completo de monitoreo con logging, tracing y alertas.

**Requisitos**:
- Logging estructurado con Winston
- Sistema de tracing distribuido
- Alertas automáticas basadas en métricas
- Dashboard en tiempo real
- Correlación de logs, traces y métricas

**Entregables**:
- Sistema de logging configurado
- Tracing implementado
- Sistema de alertas funcionando
- Dashboard operativo
- Correlación de datos implementada

**Criterios de Evaluación**:
- Logging funciona correctamente
- Tracing sigue requests
- Alertas se disparan apropiadamente
- Dashboard muestra información útil
- Correlación funciona

---

### Ejercicio 9: Optimización de API REST
**Objetivo**: Aplicar todas las técnicas de optimización a una API REST completa.

**Requisitos**:
- API con endpoints optimizados
- Cache en múltiples niveles
- Compresión y rate limiting
- Métricas y monitoreo
- Tests de rendimiento

**Entregables**:
- API REST optimizada
- Sistema de cache implementado
- Compresión y rate limiting
- Métricas y monitoreo
- Tests de rendimiento

**Criterios de Evaluación**:
- API responde rápidamente
- Cache funciona en múltiples niveles
- Protecciones implementadas
- Monitoreo completo
- Tests pasan exitosamente

---

### Ejercicio 10: Proyecto Integrador - E-commerce Optimizado
**Objetivo**: Crear una aplicación de e-commerce que implemente todas las técnicas de optimización aprendidas.

**Requisitos**:
- API de productos con cache
- Sistema de usuarios con autenticación
- Carrito de compras optimizado
- Procesamiento de pagos
- Dashboard de métricas
- Tests de carga completos

**Entregables**:
- Aplicación de e-commerce completa
- Todas las optimizaciones implementadas
- Dashboard de métricas
- Tests de carga
- Documentación de optimizaciones

**Criterios de Evaluación**:
- Aplicación funciona correctamente
- Todas las optimizaciones implementadas
- Dashboard muestra métricas
- Tests de carga pasan
- Documentación es clara

## Configuración del Entorno

### Instalación de Dependencias
```bash
# Dependencias principales
npm install redis ioredis compression express-rate-limit
npm install winston winston-daily-rotate-file
npm install uuid

# Dependencias de desarrollo
npm install --save-dev autocannon artillery
npm install --save-dev @types/uuid
```

### Configuración de Environment
```bash
# .env
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=your_password

COMPRESSION_LEVEL=6
COMPRESSION_THRESHOLD=1024

RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100

LOGGING_LEVEL=info
TRACING_ENABLED=true
ALERTING_ENABLED=true

LOAD_TEST_ENABLED=true
BENCHMARK_ITERATIONS=10000
```

### Scripts de Package.json
```json
{
  "scripts": {
    "test:load": "node src/scripts/loadTest.js",
    "test:artillery": "artillery run artillery-config.yml",
    "benchmark": "node src/scripts/benchmark.js",
    "start:optimized": "NODE_ENV=production node dist/index.js",
    "monitor": "node src/scripts/monitor.js"
  }
}
```

## Criterios Generales de Evaluación

### Funcionalidad (40%)
- El código funciona correctamente
- Las optimizaciones están implementadas
- Los tests pasan exitosamente

### Performance (30%)
- Mejora medible en rendimiento
- Uso eficiente de recursos
- Cache funciona efectivamente

### Código (20%)
- Código limpio y bien estructurado
- Patrones de diseño aplicados
- Manejo de errores apropiado

### Documentación (10%)
- README claro y completo
- Comentarios en el código
- Instrucciones de uso

## Recursos Adicionales

### Documentación
- [Redis Documentation](https://redis.io/documentation)
- [Winston Documentation](https://github.com/winstonjs/winston)
- [Autocannon Documentation](https://github.com/mcollina/autocannon)
- [Artillery Documentation](https://www.artillery.io/docs)

### Herramientas de Testing
- [Redis CLI](https://redis.io/topics/rediscli)
- [RedisInsight](https://redis.com/redis-enterprise/redis-insight/)
- [Postman](https://www.postman.com/) para testing manual
- [New Relic](https://newrelic.com/) para APM

### Monitoreo
- [Grafana](https://grafana.com/) para dashboards
- [Prometheus](https://prometheus.io/) para métricas
- [Jaeger](https://www.jaegertracing.io/) para tracing

---

**Nota**: Estos ejercicios están diseñados para ser completados en orden, ya que cada uno construye sobre los conceptos del anterior. Se recomienda dedicar tiempo suficiente a cada ejercicio para asegurar una comprensión completa de las técnicas de optimización.
