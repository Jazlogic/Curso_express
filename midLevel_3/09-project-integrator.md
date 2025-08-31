# Proyecto Integrador - API de E-commerce Optimizada

## Descripción
Este proyecto integrador implementa una API de e-commerce completa que aplica todas las técnicas de optimización aprendidas en el módulo. La aplicación demuestra cómo combinar caching, compresión, rate limiting, métricas y monitoreo para crear una API de alto rendimiento.

## Arquitectura del Proyecto

### Estructura de Directorios
```
ecommerce-optimized/
├── src/
│   ├── config/
│   │   ├── redis.ts
│   │   ├── database.ts
│   │   ├── compression.ts
│   │   └── logger.ts
│   ├── middleware/
│   │   ├── cache.ts
│   │   ├── compression.ts
│   │   ├── rateLimiting.ts
│   │   ├── metrics.ts
│   │   ├── tracing.ts
│   │   └── logging.ts
│   ├── models/
│   │   ├── User.ts
│   │   ├── Product.ts
│   │   ├── Order.ts
│   │   └── Cart.ts
│   ├── services/
│   │   ├── UserService.ts
│   │   ├── ProductService.ts
│   │   ├── OrderService.ts
│   │   ├── CartService.ts
│   │   ├── CacheService.ts
│   │   └── MetricsService.ts
│   ├── controllers/
│   │   ├── UserController.ts
│   │   ├── ProductController.ts
│   │   ├── OrderController.ts
│   │   └── CartController.ts
│   ├── routes/
│   │   ├── users.ts
│   │   ├── products.ts
│   │   ├── orders.ts
│   │   ├── cart.ts
│   │   ├── health.ts
│   │   └── metrics.ts
│   ├── utils/
│   │   ├── cacheInvalidator.ts
│   │   ├── performanceOptimizer.ts
│   │   └── loadBalancer.ts
│   └── index.ts
├── tests/
│   ├── unit/
│   ├── integration/
│   └── load/
├── scripts/
│   ├── loadTest.ts
│   ├── benchmark.ts
│   └── monitor.ts
├── docs/
│   ├── api.md
│   ├── performance.md
│   └── deployment.md
├── package.json
├── tsconfig.json
├── jest.config.js
└── README.md
```

## Implementación de Optimizaciones

### 1. Sistema de Cache Inteligente
```typescript
// src/services/CacheService.ts
import Redis from 'ioredis';
import { logger } from '../config/logger';

export class CacheService {
  private redis: Redis;
  private localCache: Map<string, { data: any; expiry: number }> = new Map();
  
  constructor() {
    this.redis = new Redis({
      host: process.env.REDIS_HOST || 'localhost',
      port: parseInt(process.env.REDIS_PORT || '6379'),
      password: process.env.REDIS_PASSWORD,
      retryDelayOnFailover: 100,
      maxRetriesPerRequest: 3
    });
    
    this.setupEventHandlers();
  }
  
  private setupEventHandlers(): void {
    this.redis.on('error', (error) => {
      logger.error('Redis connection error:', error);
    });
    
    this.redis.on('connect', () => {
      logger.info('Redis connected successfully');
    });
  }
  
  // Cache en múltiples niveles
  async get<T>(key: string): Promise<T | null> {
    try {
      // Nivel 1: Cache local
      const localData = this.localCache.get(key);
      if (localData && localData.expiry > Date.now()) {
        return localData.data;
      }
      
      // Nivel 2: Redis
      const redisData = await this.redis.get(key);
      if (redisData) {
        const parsed = JSON.parse(redisData);
        // Actualizar cache local
        this.localCache.set(key, {
          data: parsed,
          expiry: Date.now() + 60000 // 1 minuto
        });
        return parsed;
      }
      
      return null;
    } catch (error) {
      logger.error('Cache get error:', error);
      return null;
    }
  }
  
  async set(key: string, value: any, ttl: number = 300): Promise<void> {
    try {
      // Guardar en Redis
      await this.redis.setex(key, ttl, JSON.stringify(value));
      
      // Actualizar cache local
      this.localCache.set(key, {
        data: value,
        expiry: Date.now() + (ttl * 1000)
      });
    } catch (error) {
      logger.error('Cache set error:', error);
    }
  }
  
  async invalidate(pattern: string): Promise<void> {
    try {
      const keys = await this.redis.keys(pattern);
      if (keys.length > 0) {
        await this.redis.del(...keys);
        
        // Limpiar cache local
        for (const key of this.localCache.keys()) {
          if (key.includes(pattern.replace('*', ''))) {
            this.localCache.delete(key);
          }
        }
      }
    } catch (error) {
      logger.error('Cache invalidation error:', error);
    }
  }
  
  // Cache de consultas de base de datos
  async getCachedQuery<T>(queryKey: string, queryFn: () => Promise<T>, ttl: number = 300): Promise<T> {
    const cached = await this.get<T>(queryKey);
    if (cached) {
      return cached;
    }
    
    const result = await queryFn();
    await this.set(queryKey, result, ttl);
    return result;
  }
}
```

### 2. Optimización de Base de Datos
```typescript
// src/models/Product.ts
import mongoose, { Schema, Document } from 'mongoose';

export interface IProduct extends Document {
  name: string;
  description: string;
  price: number;
  category: string;
  stock: number;
  tags: string[];
  images: string[];
  rating: number;
  reviewCount: number;
  createdAt: Date;
  updatedAt: Date;
}

const productSchema = new Schema<IProduct>({
  name: { 
    type: String, 
    required: true, 
    index: true,
    text: true // Índice de texto para búsquedas
  },
  description: { 
    type: String, 
    required: true 
  },
  price: { 
    type: Number, 
    required: true,
    index: true // Índice para ordenamiento por precio
  },
  category: { 
    type: String, 
    required: true,
    index: true 
  },
  stock: { 
    type: Number, 
    required: true,
    index: true 
  },
  tags: [{ 
    type: String,
    index: true 
  }],
  images: [{ 
    type: String 
  }],
  rating: { 
    type: Number, 
    default: 0,
    index: true 
  },
  reviewCount: { 
    type: Number, 
    default: 0 
  }
}, {
  timestamps: true
});

// Índices compuestos para consultas frecuentes
productSchema.index({ category: 1, price: 1 });
productSchema.index({ category: 1, rating: -1 });
productSchema.index({ stock: 1, category: 1 });
productSchema.index({ tags: 1, price: 1 });

// Índice de texto para búsquedas
productSchema.index({ 
  name: 'text', 
  description: 'text', 
  tags: 'text' 
});

export default mongoose.model<IProduct>('Product', productSchema);
```

### 3. Middleware de Compresión y Rate Limiting
```typescript
// src/middleware/compression.ts
import compression from 'compression';
import { Request, Response, NextFunction } from 'express';

export const compressionMiddleware = compression({
  level: parseInt(process.env.COMPRESSION_LEVEL || '6'),
  threshold: parseInt(process.env.COMPRESSION_THRESHOLD || '1024'),
  filter: (req: Request, res: Response) => {
    // No comprimir requests de navegadores antiguos
    if (req.headers['x-no-compression']) {
      return false;
    }
    
    // Solo comprimir respuestas de texto
    const contentType = res.getHeader('Content-Type') as string;
    return /text|javascript|json|xml/.test(contentType);
  }
});

// src/middleware/rateLimiting.ts
import rateLimit from 'express-rate-limit';
import RedisStore from 'rate-limit-redis';
import Redis from 'ioredis';

const redis = new Redis({
  host: process.env.REDIS_HOST || 'localhost',
  port: parseInt(process.env.REDIS_PORT || '6379')
});

// Rate limiter global
export const globalRateLimiter = rateLimit({
  store: new RedisStore({
    sendCommand: (...args: string[]) => redis.call(...args)
  }),
  windowMs: 15 * 60 * 1000, // 15 minutos
  max: 100, // Máximo 100 requests por ventana
  message: {
    error: 'Too many requests from this IP, please try again later.',
    retryAfter: '15 minutes'
  },
  standardHeaders: true,
  legacyHeaders: false
});

// Rate limiter para autenticación
export const authRateLimiter = rateLimit({
  store: new RedisStore({
    sendCommand: (...args: string[]) => redis.call(...args)
  }),
  windowMs: 15 * 60 * 1000, // 15 minutos
  max: 5, // Solo 5 intentos de login
  skipSuccessfulRequests: true,
  message: {
    error: 'Too many login attempts, please try again later.',
    retryAfter: '15 minutes'
  }
});

// Rate limiter para operaciones sensibles
export const sensitiveRateLimiter = rateLimit({
  store: new RedisStore({
    sendCommand: (...args: string[]) => redis.call(...args)
  }),
  windowMs: 60 * 1000, // 1 minuto
  max: 10, // Máximo 10 operaciones por minuto
  message: {
    error: 'Too many sensitive operations, please try again later.',
    retryAfter: '1 minute'
  }
});
```

### 4. Sistema de Métricas y Monitoreo
```typescript
// src/services/MetricsService.ts
import { EventEmitter } from 'events';
import { logger } from '../config/logger';

export class MetricsService extends EventEmitter {
  private metrics: Map<string, any> = new Map();
  private startTime: number = Date.now();
  
  // Métricas de requests HTTP
  recordHTTPRequest(method: string, path: string, statusCode: number, duration: number): void {
    const key = `http_requests_total`;
    const metric = this.metrics.get(key) || { count: 0, totalDuration: 0, statusCodes: {} };
    
    metric.count++;
    metric.totalDuration += duration;
    metric.statusCodes[statusCode] = (metric.statusCodes[statusCode] || 0) + 1;
    
    this.metrics.set(key, metric);
    
    // Emitir evento para dashboard
    this.emit('metric', {
      type: 'http_request',
      method,
      path,
      statusCode,
      duration
    });
  }
  
  // Métricas de base de datos
  recordDatabaseQuery(collection: string, operation: string, duration: number): void {
    const key = `database_queries_total`;
    const metric = this.metrics.get(key) || { count: 0, totalDuration: 0, collections: {} };
    
    metric.count++;
    metric.totalDuration += duration;
    metric.collections[collection] = metric.collections[collection] || {};
    metric.collections[collection][operation] = (metric.collections[collection][operation] || 0) + 1;
    
    this.metrics.set(key, metric);
  }
  
  // Métricas de cache
  recordCacheHit(key: string): void {
    const metric = this.metrics.get('cache_hits_total') || 0;
    this.metrics.set('cache_hits_total', metric + 1);
  }
  
  recordCacheMiss(key: string): void {
    const metric = this.metrics.get('cache_misses_total') || 0;
    this.metrics.set('cache_misses_total', metric + 1);
  }
  
  // Obtener estadísticas
  getStats(): any {
    const uptime = Date.now() - this.startTime;
    const httpRequests = this.metrics.get('http_requests_total') || {};
    const dbQueries = this.metrics.get('database_queries_total') || {};
    const cacheHits = this.metrics.get('cache_hits_total') || 0;
    const cacheMisses = this.metrics.get('cache_misses_total') || 0;
    
    const totalRequests = httpRequests.count || 0;
    const avgResponseTime = totalRequests > 0 ? (httpRequests.totalDuration || 0) / totalRequests : 0;
    const cacheHitRate = (cacheHits + cacheMisses) > 0 ? (cacheHits / (cacheHits + cacheMisses)) * 100 : 0;
    
    return {
      uptime,
      requests: {
        total: totalRequests,
        averageResponseTime: avgResponseTime,
        statusCodes: httpRequests.statusCodes || {}
      },
      database: {
        totalQueries: dbQueries.count || 0,
        averageQueryTime: (dbQueries.count || 0) > 0 ? (dbQueries.totalDuration || 0) / (dbQueries.count || 0) : 0,
        collections: dbQueries.collections || {}
      },
      cache: {
        hits: cacheHits,
        misses: cacheMisses,
        hitRate: cacheHitRate
      }
    };
  }
  
  // Exportar en formato Prometheus
  getPrometheusMetrics(): string {
    const stats = this.getStats();
    let output = '';
    
    // Métricas de requests
    output += `# HELP http_requests_total Total HTTP requests\n`;
    output += `# TYPE http_requests_total counter\n`;
    output += `http_requests_total ${stats.requests.total}\n`;
    
    output += `# HELP http_request_duration_seconds Average HTTP request duration\n`;
    output += `# TYPE http_request_duration_seconds gauge\n`;
    output += `http_request_duration_seconds ${stats.requests.averageResponseTime / 1000}\n`;
    
    // Métricas de cache
    output += `# HELP cache_hit_rate Cache hit rate percentage\n`;
    output += `# TYPE cache_hit_rate gauge\n`;
    output += `cache_hit_rate ${stats.cache.hitRate}\n`;
    
    return output;
  }
}

export const metricsService = new MetricsService();
```

### 5. Controlador Optimizado
```typescript
// src/controllers/ProductController.ts
import { Request, Response } from 'express';
import Product from '../models/Product';
import { CacheService } from '../services/CacheService';
import { MetricsService } from '../services/MetricsService';

export class ProductController {
  private cacheService: CacheService;
  private metricsService: MetricsService;
  
  constructor() {
    this.cacheService = new CacheService();
    this.metricsService = MetricsService.getInstance();
  }
  
  // Obtener productos con cache y paginación optimizada
  async getProducts(req: Request, res: Response): Promise<void> {
    const startTime = Date.now();
    
    try {
      const page = parseInt(req.query.page as string) || 1;
      const limit = parseInt(req.query.limit as string) || 20;
      const category = req.query.category as string;
      const sortBy = req.query.sortBy as string || 'createdAt';
      const sortOrder = req.query.sortOrder as string || 'desc';
      
      // Crear clave de cache
      const cacheKey = `products:${page}:${limit}:${category}:${sortBy}:${sortOrder}`;
      
      // Intentar obtener del cache
      let products = await this.cacheService.get(cacheKey);
      
      if (!products) {
        // Construir query optimizada
        const query: any = {};
        if (category) query.category = category;
        
        const sort: any = {};
        sort[sortBy] = sortOrder === 'desc' ? -1 : 1;
        
        // Ejecutar consulta con índices
        products = await Product.find(query)
          .select('name price category stock rating images')
          .sort(sort)
          .skip((page - 1) * limit)
          .limit(limit)
          .lean()
          .exec();
        
        // Guardar en cache por 5 minutos
        await this.cacheService.set(cacheKey, products, 300);
        
        // Registrar métrica de cache miss
        this.metricsService.recordCacheMiss(cacheKey);
      } else {
        // Registrar métrica de cache hit
        this.metricsService.recordCacheHit(cacheKey);
      }
      
      // Contar total para paginación
      const totalCacheKey = `products_count:${category}`;
      let total = await this.cacheService.get(totalCacheKey);
      
      if (total === null) {
        const countQuery = category ? { category } : {};
        total = await Product.countDocuments(countQuery);
        await this.cacheService.set(totalCacheKey, total, 600); // 10 minutos
      }
      
      const duration = Date.now() - startTime;
      
      // Registrar métrica de request
      this.metricsService.recordHTTPRequest(req.method, req.path, 200, duration);
      
      res.json({
        products,
        pagination: {
          page,
          limit,
          total,
          totalPages: Math.ceil(total / limit),
          hasNext: page < Math.ceil(total / limit),
          hasPrev: page > 1
        }
      });
      
    } catch (error) {
      const duration = Date.now() - startTime;
      this.metricsService.recordHTTPRequest(req.method, req.path, 500, duration);
      
      res.status(500).json({ error: 'Failed to fetch products' });
    }
  }
  
  // Obtener producto individual con cache
  async getProduct(req: Request, res: Response): Promise<void> {
    const startTime = Date.now();
    
    try {
      const { id } = req.params;
      const cacheKey = `product:${id}`;
      
      let product = await this.cacheService.get(cacheKey);
      
      if (!product) {
        product = await Product.findById(id).lean().exec();
        
        if (!product) {
          res.status(404).json({ error: 'Product not found' });
          return;
        }
        
        // Cache por 1 hora para productos individuales
        await this.cacheService.set(cacheKey, product, 3600);
        this.metricsService.recordCacheMiss(cacheKey);
      } else {
        this.metricsService.recordCacheHit(cacheKey);
      }
      
      const duration = Date.now() - startTime;
      this.metricsService.recordHTTPRequest(req.method, req.path, 200, duration);
      
      res.json(product);
      
    } catch (error) {
      const duration = Date.now() - startTime;
      this.metricsService.recordHTTPRequest(req.method, req.path, 500, duration);
      
      res.status(500).json({ error: 'Failed to fetch product' });
    }
  }
  
  // Crear producto con invalidación de cache
  async createProduct(req: Request, res: Response): Promise<void> {
    const startTime = Date.now();
    
    try {
      const product = new Product(req.body);
      await product.save();
      
      // Invalidar caches relacionados
      await this.cacheService.invalidate('products:*');
      await this.cacheService.invalidate('products_count:*');
      
      const duration = Date.now() - startTime;
      this.metricsService.recordHTTPRequest(req.method, req.path, 201, duration);
      
      res.status(201).json(product);
      
    } catch (error) {
      const duration = Date.now() - startTime;
      this.metricsService.recordHTTPRequest(req.method, req.path, 500, duration);
      
      res.status(500).json({ error: 'Failed to create product' });
    }
  }
}
```

## Configuración de la Aplicación

### Archivo Principal
```typescript
// src/index.ts
import express from 'express';
import cors from 'cors';
import helmet from 'helmet';
import { compressionMiddleware } from './middleware/compression';
import { globalRateLimiter, authRateLimiter } from './middleware/rateLimiting';
import { performanceMetricsMiddleware } from './middleware/metrics';
import { requestLoggingMiddleware } from './middleware/logging';
import { tracingMiddleware } from './middleware/tracing';

// Importar rutas
import userRoutes from './routes/users';
import productRoutes from './routes/products';
import orderRoutes from './routes/orders';
import cartRoutes from './routes/cart';
import healthRoutes from './routes/health';
import metricsRoutes from './routes/metrics';

const app = express();

// Middleware de seguridad
app.use(helmet());
app.use(cors());

// Middleware de optimización
app.use(compressionMiddleware);
app.use(globalRateLimiter);

// Middleware de monitoreo
app.use(requestLoggingMiddleware);
app.use(tracingMiddleware);
app.use(performanceMetricsMiddleware);

// Rate limiting específico para autenticación
app.use('/auth', authRateLimiter);

// Rutas
app.use('/api/users', userRoutes);
app.use('/api/products', productRoutes);
app.use('/api/orders', orderRoutes);
app.use('/api/cart', cartRoutes);
app.use('/health', healthRoutes);
app.use('/metrics', metricsRoutes);

// Health check básico
app.get('/', (req, res) => {
  res.json({ 
    status: 'healthy', 
    message: 'E-commerce API Optimized',
    timestamp: new Date().toISOString()
  });
});

const PORT = process.env.PORT || 3000;

app.listen(PORT, () => {
  console.log(`🚀 E-commerce API running on port ${PORT}`);
  console.log(`📊 Metrics available at /metrics`);
  console.log(`🏥 Health check at /health`);
});

export default app;
```

## Tests de Rendimiento

### Load Testing Script
```typescript
// scripts/loadTest.ts
import autocannon from 'autocannon';
import { EventEmitter } from 'events';

export class LoadTester extends EventEmitter {
  async runProductAPITest(): Promise<any> {
    return this.runTest({
      url: 'http://localhost:3000/api/products',
      connections: 50,
      duration: 30,
      pipelining: 5
    });
  }
  
  async runProductDetailTest(): Promise<any> {
    return this.runTest({
      url: 'http://localhost:3000/api/products/1',
      connections: 30,
      duration: 20,
      pipelining: 3
    });
  }
  
  async runSearchTest(): Promise<any> {
    return this.runTest({
      url: 'http://localhost:3000/api/products?category=electronics&page=1&limit=20',
      connections: 40,
      duration: 25,
      pipelining: 4
    });
  }
  
  private async runTest(config: any): Promise<any> {
    return new Promise((resolve, reject) => {
      const instance = autocannon(config, (err: any, result: any) => {
        if (err) {
          reject(err);
        } else {
          resolve(result);
        }
      });
      
      instance.on('tick', (stats: any) => {
        this.emit('tick', stats);
      });
      
      instance.on('done', (stats: any) => {
        this.emit('done', stats);
      });
    });
  }
}

// Ejecutar tests
async function runLoadTests() {
  const loadTester = new LoadTester();
  
  loadTester.on('tick', (stats) => {
    console.log(`Requests/sec: ${stats.requests.average}, Latency: ${stats.latency.average}ms`);
  });
  
  loadTester.on('done', (stats) => {
    console.log('\n=== Load Test Results ===');
    console.log(`Total Requests: ${stats.requests.total}`);
    console.log(`Average RPS: ${stats.requests.average}`);
    console.log(`Average Latency: ${stats.latency.average}ms`);
    console.log(`P95 Latency: ${stats.latency.p95}ms`);
    console.log(`Total Errors: ${stats.errors}`);
  });
  
  try {
    console.log('Running Product API Load Test...');
    await loadTester.runProductAPITest();
    
    console.log('\nRunning Product Detail Load Test...');
    await loadTester.runProductDetailTest();
    
    console.log('\nRunning Search Load Test...');
    await loadTester.runSearchTest();
    
  } catch (error) {
    console.error('Load test failed:', error);
  }
}

if (require.main === module) {
  runLoadTests();
}
```

## Configuración de Environment

### Variables de Entorno
```bash
# .env
NODE_ENV=development
PORT=3000

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=

# MongoDB
MONGODB_URI=mongodb://localhost:27017/ecommerce_optimized

# Rate Limiting
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100

# Compression
COMPRESSION_LEVEL=6
COMPRESSION_THRESHOLD=1024

# Logging
LOGGING_LEVEL=info
TRACING_ENABLED=true

# Cache
CACHE_TTL_DEFAULT=300
CACHE_TTL_PRODUCTS=300
CACHE_TTL_PRODUCT_DETAIL=3600
```

## Instrucciones de Uso

### 1. Instalación
```bash
# Clonar el proyecto
git clone <repository-url>
cd ecommerce-optimized

# Instalar dependencias
npm install

# Configurar variables de entorno
cp .env.example .env
# Editar .env con tus configuraciones

# Iniciar Redis y MongoDB
# (Asegúrate de que estén corriendo)
```

### 2. Ejecución
```bash
# Desarrollo
npm run dev

# Producción
npm run build
npm start

# Tests
npm test
npm run test:load
npm run test:integration
```

### 3. Monitoreo
```bash
# Ver métricas
curl http://localhost:3000/metrics

# Health check
curl http://localhost:3000/health

# Dashboard de métricas
# Abrir http://localhost:3000/metrics en el navegador
```

## Métricas de Rendimiento Esperadas

### Antes de Optimización
- **Response Time**: 200-500ms
- **Throughput**: 100-200 req/s
- **Memory Usage**: 150-200MB
- **Cache Hit Rate**: 0%

### Después de Optimización
- **Response Time**: 50-150ms
- **Throughput**: 500-1000 req/s
- **Memory Usage**: 100-150MB
- **Cache Hit Rate**: 70-90%

## Próximos Pasos

### Mejoras Futuras
1. **Microservicios**: Dividir en servicios independientes
2. **CDN**: Implementar cache distribuido
3. **Load Balancing**: Balanceador de carga con múltiples instancias
4. **Database Sharding**: Particionamiento de base de datos
5. **Message Queues**: Colas de mensajes para operaciones asíncronas

### Monitoreo Avanzado
1. **APM**: Application Performance Monitoring
2. **Distributed Tracing**: Trazado distribuido con Jaeger
3. **Alerting**: Sistema de alertas inteligente
4. **Dashboards**: Grafana dashboards personalizados

---

**Nota**: Este proyecto integrador demuestra cómo aplicar todas las técnicas de optimización aprendidas en una aplicación real. Se recomienda ejecutar los tests de rendimiento antes y después de implementar las optimizaciones para medir la mejora real.
