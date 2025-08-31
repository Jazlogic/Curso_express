# Compresión y Rate Limiting

## Compresión de Respuestas

### Configuración de Compresión Gzip
```typescript
// src/config/compression.ts
import compression from 'compression';
import { Request, Response, NextFunction } from 'express';

// Configuración básica de compresión
export const compressionMiddleware = compression({
  level: 6, // Nivel de compresión (0-9)
  threshold: 1024, // Solo comprimir respuestas > 1KB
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

// Middleware de compresión condicional
export const conditionalCompression = (req: Request, res: Response, next: NextFunction) => {
  const userAgent = req.headers['user-agent'] || '';
  const acceptEncoding = req.headers['accept-encoding'] || '';
  
  // Detectar si el cliente soporta compresión
  const supportsGzip = acceptEncoding.includes('gzip');
  const supportsBrotli = acceptEncoding.includes('br');
  
  if (supportsBrotli) {
    res.setHeader('Content-Encoding', 'br');
  } else if (supportsGzip) {
    res.setHeader('Content-Encoding', 'gzip');
  }
  
  next();
};
```

### Compresión Brotli Avanzada
```typescript
// src/middleware/brotliCompression.ts
import { Request, Response, NextFunction } from 'express';
import zlib from 'zlib';
import { promisify } from 'util';

const brotliCompress = promisify(zlib.brotliCompress);

export const brotliCompressionMiddleware = (options: {
  level?: number;
  threshold?: number;
} = {}) => {
  const { level = 4, threshold = 1024 } = options;
  
  return async (req: Request, res: Response, next: NextFunction) => {
    const originalSend = res.send;
    
    res.send = async function(data: any) {
      if (typeof data === 'string' && data.length > threshold) {
        try {
          const compressed = await brotliCompress(data, { params: { [zlib.constants.BROTLI_PARAM_QUALITY]: level } });
          res.setHeader('Content-Encoding', 'br');
          res.setHeader('Content-Length', compressed.length.toString());
          return originalSend.call(this, compressed);
        } catch (error) {
          console.error('Brotli compression error:', error);
        }
      }
      
      return originalSend.call(this, data);
    };
    
    next();
  };
};
```

## Rate Limiting

### Configuración Básica de Rate Limiting
```typescript
// src/middleware/rateLimiter.ts
import rateLimit from 'express-rate-limit';
import { Request, Response, NextFunction } from 'express';
import redis from '../config/redis';

// Rate limiter básico
export const basicRateLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutos
  max: 100, // Máximo 100 requests por ventana
  message: {
    error: 'Too many requests from this IP, please try again later.',
    retryAfter: '15 minutes'
  },
  standardHeaders: true, // Incluir headers estándar
  legacyHeaders: false, // No incluir headers legacy
  handler: (req: Request, res: Response) => {
    res.status(429).json({
      error: 'Rate limit exceeded',
      retryAfter: Math.ceil(15 * 60 / 1000), // Segundos
      limit: 100,
      window: '15 minutes'
    });
  }
});

// Rate limiter para autenticación
export const authRateLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutos
  max: 5, // Solo 5 intentos de login
  skipSuccessfulRequests: true, // No contar requests exitosos
  message: {
    error: 'Too many login attempts, please try again later.',
    retryAfter: '15 minutes'
  }
});
```

### Rate Limiting con Redis
```typescript
// src/middleware/redisRateLimiter.ts
import { Request, Response, NextFunction } from 'express';
import redis from '../config/redis';

interface RateLimitConfig {
  windowMs: number;
  max: number;
  keyGenerator?: (req: Request) => string;
  skipSuccessfulRequests?: boolean;
}

export const createRedisRateLimiter = (config: RateLimitConfig) => {
  const { windowMs, max, keyGenerator, skipSuccessfulRequests = false } = config;
  
  return async (req: Request, res: Response, next: NextFunction) => {
    const key = keyGenerator ? keyGenerator(req) : `rate_limit:${req.ip}`;
    const now = Date.now();
    const windowStart = now - windowMs;
    
    try {
      // Obtener requests en la ventana actual
      const requests = await redis.zrangebyscore(key, windowStart, '+inf');
      
      if (requests.length >= max) {
        return res.status(429).json({
          error: 'Rate limit exceeded',
          retryAfter: Math.ceil(windowMs / 1000),
          limit: max,
          window: `${Math.ceil(windowMs / 60000)} minutes`
        });
      }
      
      // Agregar request actual
      await redis.zadd(key, now, `${now}-${Math.random()}`);
      
      // Establecer TTL para la key
      await redis.expire(key, Math.ceil(windowMs / 1000));
      
      // Agregar headers de rate limit
      res.setHeader('X-RateLimit-Limit', max.toString());
      res.setHeader('X-RateLimit-Remaining', Math.max(0, max - requests.length - 1).toString());
      res.setHeader('X-RateLimit-Reset', new Date(now + windowMs).toISOString());
      
      next();
    } catch (error) {
      console.error('Redis rate limiter error:', error);
      // En caso de error, permitir el request
      next();
    }
  };
};

// Rate limiter específico para APIs
export const apiRateLimiter = createRedisRateLimiter({
  windowMs: 60 * 1000, // 1 minuto
  max: 60, // 60 requests por minuto
  keyGenerator: (req) => `api_rate_limit:${req.ip}:${req.path}`,
  skipSuccessfulRequests: false
});
```

## Throttling y Control de Velocidad

### Throttling de Requests
```typescript
// src/middleware/throttler.ts
import { Request, Response, NextFunction } from 'express';

interface ThrottleConfig {
  requestsPerSecond: number;
  burstSize?: number;
}

export class Throttler {
  private tokens: Map<string, number> = new Map();
  private lastRefill: Map<string, number> = new Map();
  private readonly requestsPerSecond: number;
  private readonly burstSize: number;
  
  constructor(config: ThrottleConfig) {
    this.requestsPerSecond = config.requestsPerSecond;
    this.burstSize = config.burstSize || config.requestsPerSecond;
  }
  
  private refillTokens(key: string): number {
    const now = Date.now();
    const lastRefill = this.lastRefill.get(key) || now;
    const timePassed = (now - lastRefill) / 1000;
    const tokensToAdd = timePassed * this.requestsPerSecond;
    
    const currentTokens = this.tokens.get(key) || this.burstSize;
    const newTokens = Math.min(this.burstSize, currentTokens + tokensToAdd);
    
    this.tokens.set(key, newTokens);
    this.lastRefill.set(key, now);
    
    return newTokens;
  }
  
  middleware() {
    return (req: Request, res: Response, next: NextFunction) => {
      const key = req.ip;
      const tokens = this.refillTokens(key);
      
      if (tokens >= 1) {
        this.tokens.set(key, tokens - 1);
        next();
      } else {
        res.status(429).json({
          error: 'Throttle limit exceeded',
          retryAfter: Math.ceil(1 / this.requestsPerSecond)
        });
      }
    };
  }
}

// Uso del throttler
export const apiThrottler = new Throttler({
  requestsPerSecond: 10,
  burstSize: 20
}).middleware();
```

## Circuit Breaker Pattern

### Implementación de Circuit Breaker
```typescript
// src/utils/circuitBreaker.ts
export enum CircuitState {
  CLOSED = 'CLOSED',
  OPEN = 'OPEN',
  HALF_OPEN = 'HALF_OPEN'
}

export interface CircuitBreakerOptions {
  failureThreshold: number;
  recoveryTimeout: number;
  monitoringWindow: number;
}

export class CircuitBreaker {
  private state: CircuitState = CircuitState.CLOSED;
  private failureCount: number = 0;
  private lastFailureTime: number = 0;
  private successCount: number = 0;
  private readonly options: CircuitBreakerOptions;
  
  constructor(options: CircuitBreakerOptions) {
    this.options = options;
  }
  
  async execute<T>(fn: () => Promise<T>): Promise<T> {
    if (this.state === CircuitState.OPEN) {
      if (Date.now() - this.lastFailureTime > this.options.recoveryTimeout) {
        this.state = CircuitState.HALF_OPEN;
      } else {
        throw new Error('Circuit breaker is OPEN');
      }
    }
    
    try {
      const result = await fn();
      this.onSuccess();
      return result;
    } catch (error) {
      this.onFailure();
      throw error;
    }
  }
  
  private onSuccess(): void {
    this.failureCount = 0;
    this.successCount++;
    
    if (this.state === CircuitState.HALF_OPEN && this.successCount >= this.options.failureThreshold) {
      this.state = CircuitState.CLOSED;
      this.successCount = 0;
    }
  }
  
  private onFailure(): void {
    this.failureCount++;
    this.lastFailureTime = Date.now();
    
    if (this.failureCount >= this.options.failureThreshold) {
      this.state = CircuitState.OPEN;
    }
  }
  
  getState(): CircuitState {
    return this.state;
  }
  
  getStats() {
    return {
      state: this.state,
      failureCount: this.failureCount,
      successCount: this.successCount,
      lastFailureTime: this.lastFailureTime
    };
  }
}

// Circuit breaker para servicios externos
export const externalServiceBreaker = new CircuitBreaker({
  failureThreshold: 5,
  recoveryTimeout: 60000, // 1 minuto
  monitoringWindow: 300000 // 5 minutos
});
```

## Implementación en Aplicación

### Configuración en App Principal
```typescript
// src/index.ts
import express from 'express';
import { compressionMiddleware } from './config/compression';
import { basicRateLimiter, authRateLimiter } from './middleware/rateLimiter';
import { apiThrottler } from './middleware/throttler';

const app = express();

// Middleware de compresión
app.use(compressionMiddleware);

// Rate limiting global
app.use(basicRateLimiter);

// Rate limiting específico para autenticación
app.use('/auth', authRateLimiter);

// Throttling para APIs
app.use('/api', apiThrottler);

// ... resto de la configuración
```

### Uso en Rutas Específicas
```typescript
// src/routes/products.ts
import express from 'express';
import { apiRateLimiter } from '../middleware/redisRateLimiter';
import { externalServiceBreaker } from '../utils/circuitBreaker';

const router = express.Router();

// Rate limiting específico para productos
router.get('/', apiRateLimiter, async (req, res) => {
  try {
    const products = await externalServiceBreaker.execute(async () => {
      // Llamada a servicio externo
      return await externalProductService.getProducts();
    });
    
    res.json(products);
  } catch (error) {
    res.status(500).json({ error: 'Service temporarily unavailable' });
  }
});

export default router;
```

## Configuración de Environment

### Variables de Entorno
```bash
# .env
COMPRESSION_LEVEL=6
COMPRESSION_THRESHOLD=1024
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100
REDIS_RATE_LIMIT_ENABLED=true
THROTTLE_REQUESTS_PER_SECOND=10
CIRCUIT_BREAKER_FAILURE_THRESHOLD=5
CIRCUIT_BREAKER_RECOVERY_TIMEOUT=60000
```

## Ejercicios Prácticos

### Ejercicio 1: Implementar Compresión Gzip
Configura middleware de compresión que comprima respuestas JSON y HTML.

### Ejercicio 2: Rate Limiting con Redis
Implementa un rate limiter que use Redis para almacenar el estado de los límites.

### Ejercicio 3: Throttling Personalizado
Crea un sistema de throttling que permita diferentes velocidades por tipo de usuario.

### Ejercicio 4: Circuit Breaker
Implementa un circuit breaker para proteger contra fallos de servicios externos.

### Ejercicio 5: Compresión Condicional
Crea middleware que comprima respuestas solo cuando sea beneficioso.

## Próximos Pasos
- [Métricas de Rendimiento](04-performance-metrics.md)
- [Load Testing y Benchmarking](05-load-testing.md)
- [Técnicas de Optimización Avanzadas](06-advanced-optimization.md)
