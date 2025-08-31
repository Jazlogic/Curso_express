# Estrategias de Caching

## Redis como Cache Principal

### Configuración de Redis
```typescript
// src/config/redis.ts
import Redis from 'ioredis';

const redis = new Redis({
  host: process.env.REDIS_HOST || 'localhost',
  port: parseInt(process.env.REDIS_PORT || '6379'),
  password: process.env.REDIS_PASSWORD,
  retryDelayOnFailover: 100,
  maxRetriesPerRequest: 3
});

redis.on('error', (error) => {
  console.error('Redis connection error:', error);
});

export default redis;
```

### Middleware de Cache
```typescript
// src/middleware/cache.ts
import { Request, Response, NextFunction } from 'express';
import redis from '../config/redis';

export const cacheMiddleware = (ttl: number = 300) => {
  return async (req: Request, res: Response, next: NextFunction) => {
    const key = `cache:${req.originalUrl}`;
    
    try {
      const cached = await redis.get(key);
      if (cached) {
        return res.json(JSON.parse(cached));
      }
      
      // Interceptar la respuesta para cachearla
      const originalSend = res.json;
      res.json = function(data) {
        redis.setex(key, ttl, JSON.stringify(data));
        return originalSend.call(this, data);
      };
      
      next();
    } catch (error) {
      next(error);
    }
  };
};
```

## Cache en Memoria

### Node-Cache Implementation
```typescript
// src/utils/memoryCache.ts
import NodeCache from 'node-cache';

class MemoryCache {
  private cache: NodeCache;
  
  constructor(ttlSeconds: number = 300) {
    this.cache = new NodeCache({ 
      stdTTL: ttlSeconds,
      checkperiod: 600,
      useClones: false
    });
  }
  
  get<T>(key: string): T | undefined {
    return this.cache.get(key);
  }
  
  set<T>(key: string, value: T, ttl?: number): boolean {
    return this.cache.set(key, value, ttl);
  }
  
  del(key: string): number {
    return this.cache.del(key);
  }
  
  flush(): void {
    this.cache.flushAll();
  }
}

export const memoryCache = new MemoryCache();
```

### Cache de Respuestas HTTP
```typescript
// src/middleware/httpCache.ts
import { Request, Response, NextFunction } from 'express';

export const httpCacheMiddleware = (maxAge: number = 300) => {
  return (req: Request, res: Response, next: NextFunction) => {
    // Solo cachear GET requests
    if (req.method === 'GET') {
      res.set('Cache-Control', `public, max-age=${maxAge}`);
      res.set('ETag', `"${Date.now()}"`);
    }
    next();
  };
};
```

## Cache de Consultas de Base de Datos

### Cache de Consultas MongoDB
```typescript
// src/services/cachedUserService.ts
import User from '../models/User';
import redis from '../config/redis';

export class CachedUserService {
  async getUsersWithCache(page: number = 1, limit: number = 10) {
    const cacheKey = `users:${page}:${limit}`;
    
    try {
      // Intentar obtener del cache
      const cached = await redis.get(cacheKey);
      if (cached) {
        return JSON.parse(cached);
      }
      
      // Si no está en cache, obtener de DB
      const users = await User.find()
        .skip((page - 1) * limit)
        .limit(limit)
        .lean();
      
      // Guardar en cache por 5 minutos
      await redis.setex(cacheKey, 300, JSON.stringify(users));
      
      return users;
    } catch (error) {
      console.error('Cache error:', error);
      // Fallback a DB sin cache
      return await User.find()
        .skip((page - 1) * limit)
        .limit(limit)
        .lean();
    }
  }
}
```

## Estrategias de Invalidation

### Invalidation por Patrones
```typescript
// src/utils/cacheInvalidator.ts
import redis from '../config/redis';

export class CacheInvalidator {
  async invalidatePattern(pattern: string): Promise<void> {
    const keys = await redis.keys(pattern);
    if (keys.length > 0) {
      await redis.del(...keys);
    }
  }
  
  async invalidateUserCache(userId: string): Promise<void> {
    await this.invalidatePattern(`users:*`);
    await this.invalidatePattern(`user:${userId}:*`);
  }
  
  async invalidateProductCache(productId: string): Promise<void> {
    await this.invalidatePattern(`products:*`);
    await this.invalidatePattern(`product:${productId}:*`);
  }
}
```

## Implementación en Rutas

### Uso del Middleware de Cache
```typescript
// src/routes/products.ts
import express from 'express';
import { cacheMiddleware } from '../middleware/cache';
import { ProductController } from '../controllers/ProductController';

const router = express.Router();
const productController = new ProductController();

// Cache por 10 minutos para listado de productos
router.get('/', cacheMiddleware(600), productController.getAllProducts);

// Cache por 1 hora para producto específico
router.get('/:id', cacheMiddleware(3600), productController.getProductById);

export default router;
```

## Métricas de Cache

### Monitoreo de Performance
```typescript
// src/utils/cacheMetrics.ts
class CacheMetrics {
  private hits = 0;
  private misses = 0;
  
  recordHit(): void {
    this.hits++;
  }
  
  recordMiss(): void {
    this.misses++;
  }
  
  getHitRate(): number {
    const total = this.hits + this.misses;
    return total > 0 ? (this.hits / total) * 100 : 0;
  }
  
  getStats() {
    return {
      hits: this.hits,
      misses: this.misses,
      hitRate: this.getHitRate(),
      total: this.hits + this.misses
    };
  }
}

export const cacheMetrics = new CacheMetrics();
```

## Configuración de Environment

### Variables de Entorno
```bash
# .env
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=your_password
CACHE_TTL=300
MEMORY_CACHE_TTL=600
```

## Ejercicios Prácticos

### Ejercicio 1: Implementar Cache Básico
Implementa un middleware de cache simple que cachee respuestas GET por 5 minutos.

### Ejercicio 2: Cache con Redis
Configura Redis y crea un servicio de cache que maneje usuarios con TTL configurable.

### Ejercicio 3: Cache de Consultas
Implementa cache para consultas de productos con invalidación automática.

### Ejercicio 4: Cache Inteligente
Crea un sistema que cachee solo respuestas exitosas y maneje errores gracefully.

### Ejercicio 5: Métricas de Cache
Implementa un sistema de métricas que muestre hit rate y estadísticas de cache.

## Próximos Pasos
- [Optimización de Base de Datos](02-database-optimization.md)
- [Compresión y Rate Limiting](03-compression-rate-limiting.md)
- [Métricas de Rendimiento](04-performance-metrics.md)
