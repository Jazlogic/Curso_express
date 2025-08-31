# Métricas de Rendimiento

## Custom Metrics Collector

### Sistema de Métricas Personalizado
```typescript
// src/utils/metrics.ts
import { EventEmitter } from 'events';

export interface MetricValue {
  value: number;
  timestamp: number;
  labels?: Record<string, string>;
}

export interface Metric {
  name: string;
  type: 'counter' | 'gauge' | 'histogram' | 'summary';
  description: string;
  values: MetricValue[];
  labels?: Record<string, string>;
}

export class MetricsCollector extends EventEmitter {
  private metrics: Map<string, Metric> = new Map();
  private readonly maxValues: number = 1000;
  
  // Contador de requests
  incrementCounter(name: string, value: number = 1, labels?: Record<string, string>): void {
    this.recordMetric(name, 'counter', value, labels);
  }
  
  // Medición de valores (gauge)
  setGauge(name: string, value: number, labels?: Record<string, string>): void {
    this.recordMetric(name, 'gauge', value, labels);
  }
  
  // Histograma para medir distribución
  recordHistogram(name: string, value: number, labels?: Record<string, string>): void {
    this.recordMetric(name, 'histogram', value, labels);
  }
  
  // Resumen estadístico
  recordSummary(name: string, value: number, labels?: Record<string, string>): void {
    this.recordMetric(name, 'summary', value, labels);
  }
  
  private recordMetric(
    name: string, 
    type: Metric['type'], 
    value: number, 
    labels?: Record<string, string>
  ): void {
    if (!this.metrics.has(name)) {
      this.metrics.set(name, {
        name,
        type,
        description: '',
        values: [],
        labels
      });
    }
    
    const metric = this.metrics.get(name)!;
    const metricValue: MetricValue = {
      value,
      timestamp: Date.now(),
      labels
    };
    
    metric.values.push(metricValue);
    
    // Mantener solo los últimos valores
    if (metric.values.length > this.maxValues) {
      metric.values = metric.values.slice(-this.maxValues);
    }
    
    this.emit('metric', { name, type, value, labels });
  }
  
  // Obtener métricas en formato Prometheus
  getPrometheusMetrics(): string {
    let output = '';
    
    for (const [name, metric] of this.metrics) {
      const labels = metric.labels ? 
        Object.entries(metric.labels)
          .map(([k, v]) => `${k}="${v}"`)
          .join(',') : '';
      
      const labelStr = labels ? `{${labels}}` : '';
      
      switch (metric.type) {
        case 'counter':
          const total = metric.values.reduce((sum, v) => sum + v.value, 0);
          output += `# HELP ${name} ${metric.description}\n`;
          output += `# TYPE ${name} counter\n`;
          output += `${name}${labelStr} ${total}\n`;
          break;
          
        case 'gauge':
          const current = metric.values[metric.values.length - 1]?.value || 0;
          output += `# HELP ${name} ${metric.description}\n`;
          output += `# TYPE ${name} gauge\n`;
          output += `${name}${labelStr} ${current}\n`;
          break;
          
        case 'histogram':
          const values = metric.values.map(v => v.value);
          const sorted = values.sort((a, b) => a - b);
          const count = values.length;
          const sum = values.reduce((s, v) => s + v, 0);
          const avg = count > 0 ? sum / count : 0;
          const min = sorted[0] || 0;
          const max = sorted[sorted.length - 1] || 0;
          
          output += `# HELP ${name} ${metric.description}\n`;
          output += `# TYPE ${name} histogram\n`;
          output += `${name}_count${labelStr} ${count}\n`;
          output += `${name}_sum${labelStr} ${sum}\n`;
          output += `${name}_avg${labelStr} ${avg}\n`;
          output += `${name}_min${labelStr} ${min}\n`;
          output += `${name}_max${labelStr} ${max}\n`;
          break;
      }
    }
    
    return output;
  }
  
  // Obtener estadísticas de una métrica específica
  getMetricStats(name: string): any {
    const metric = this.metrics.get(name);
    if (!metric) return null;
    
    const values = metric.values.map(v => v.value);
    const count = values.length;
    const sum = values.reduce((s, v) => s + v, 0);
    const avg = count > 0 ? sum / count : 0;
    const min = Math.min(...values);
    const max = Math.max(...values);
    
    return {
      name: metric.name,
      type: metric.type,
      count,
      sum,
      avg,
      min,
      max,
      lastValue: values[values.length - 1],
      lastUpdate: metric.values[metric.values.length - 1]?.timestamp
    };
  }
  
  // Limpiar métricas antiguas
  cleanup(olderThanMs: number = 3600000): void { // 1 hora por defecto
    const cutoff = Date.now() - olderThanMs;
    
    for (const [name, metric] of this.metrics) {
      metric.values = metric.values.filter(v => v.timestamp > cutoff);
      
      if (metric.values.length === 0) {
        this.metrics.delete(name);
      }
    }
  }
}

export const metricsCollector = new MetricsCollector();
```

## Middleware de Métricas

### Middleware de Performance
```typescript
// src/middleware/performanceMetrics.ts
import { Request, Response, NextFunction } from 'express';
import { metricsCollector } from '../utils/metrics';

export const performanceMetricsMiddleware = (req: Request, res: Response, next: NextFunction) => {
  const startTime = Date.now();
  const startMemory = process.memoryUsage();
  
  // Métricas de request
  metricsCollector.incrementCounter('http_requests_total', 1, {
    method: req.method,
    path: req.route?.path || req.path,
    status: 'pending'
  });
  
  // Métricas de memoria
  metricsCollector.setGauge('process_memory_usage_bytes', startMemory.heapUsed, {
    type: 'heap_used'
  });
  
  metricsCollector.setGauge('process_memory_usage_bytes', startMemory.heapTotal, {
    type: 'heap_total'
  });
  
  // Interceptar la respuesta para medir duración
  const originalSend = res.send;
  res.send = function(data: any) {
    const duration = Date.now() - startTime;
    const endMemory = process.memoryUsage();
    
    // Métricas de duración
    metricsCollector.recordHistogram('http_request_duration_ms', duration, {
      method: req.method,
      path: req.route?.path || req.path
    });
    
    // Métricas de status
    metricsCollector.incrementCounter('http_requests_total', 1, {
      method: req.method,
      path: req.route?.path || req.path,
      status: res.statusCode.toString()
    });
    
    // Métricas de memoria
    metricsCollector.setGauge('process_memory_usage_bytes', endMemory.heapUsed, {
      type: 'heap_used'
    });
    
    // Métricas de throughput
    metricsCollector.incrementCounter('http_requests_completed_total', 1, {
      method: req.method,
      path: req.route?.path || req.path
    });
    
    return originalSend.call(this, data);
  };
  
  next();
};
```

## Health Checks

### Endpoints de Estado
```typescript
// src/routes/health.ts
import express from 'express';
import { metricsCollector } from '../utils/metrics';
import mongoose from 'mongoose';
import redis from '../config/redis';

const router = express.Router();

// Health check básico
router.get('/health', async (req, res) => {
  const health = {
    status: 'healthy',
    timestamp: new Date().toISOString(),
    uptime: process.uptime(),
    memory: process.memoryUsage(),
    version: process.env.npm_package_version || '1.0.0'
  };
  
  res.json(health);
});

// Health check detallado
router.get('/health/detailed', async (req, res) => {
  const checks = {
    database: {
      status: 'unknown',
      responseTime: 0
    },
    redis: {
      status: 'unknown',
      responseTime: 0
    },
    memory: {
      status: 'unknown',
      usage: process.memoryUsage()
    }
  };
  
  // Verificar MongoDB
  try {
    const dbStart = Date.now();
    await mongoose.connection.db.admin().ping();
    checks.database.responseTime = Date.now() - dbStart;
    checks.database.status = 'healthy';
  } catch (error) {
    checks.database.status = 'unhealthy';
    checks.database.responseTime = -1;
  }
  
  // Verificar Redis
  try {
    const redisStart = Date.now();
    await redis.ping();
    checks.redis.responseTime = Date.now() - redisStart;
    checks.redis.status = 'healthy';
  } catch (error) {
    checks.redis.status = 'unhealthy';
    checks.redis.responseTime = -1;
  }
  
  // Verificar memoria
  const memUsage = process.memoryUsage();
  const memUsagePercent = (memUsage.heapUsed / memUsage.heapTotal) * 100;
  
  if (memUsagePercent > 90) {
    checks.memory.status = 'critical';
  } else if (memUsagePercent > 75) {
    checks.memory.status = 'warning';
  } else {
    checks.memory.status = 'healthy';
  }
  
  const overallStatus = Object.values(checks).every(check => 
    check.status === 'healthy' || check.status === 'warning'
  ) ? 'healthy' : 'unhealthy';
  
  res.json({
    status: overallStatus,
    timestamp: new Date().toISOString(),
    checks
  });
});

// Métricas en formato Prometheus
router.get('/metrics', (req, res) => {
  res.set('Content-Type', 'text/plain');
  res.send(metricsCollector.getPrometheusMetrics());
});

// Métricas en formato JSON
router.get('/metrics/json', (req, res) => {
  const metrics: Record<string, any> = {};
  
  for (const [name, metric] of metricsCollector['metrics']) {
    metrics[name] = metricsCollector.getMetricStats(name);
  }
  
  res.json({
    timestamp: new Date().toISOString(),
    metrics
  });
});

export default router;
```

## Monitoreo en Tiempo Real

### Dashboard de Métricas
```typescript
// src/utils/metricsDashboard.ts
import { metricsCollector } from './metrics';

export class MetricsDashboard {
  private static instance: MetricsDashboard;
  private updateInterval: NodeJS.Timeout | null = null;
  
  static getInstance(): MetricsDashboard {
    if (!MetricsDashboard.instance) {
      MetricsDashboard.instance = new MetricsDashboard();
    }
    return MetricsDashboard.instance;
  }
  
  startRealTimeUpdates(intervalMs: number = 5000): void {
    if (this.updateInterval) {
      clearInterval(this.updateInterval);
    }
    
    this.updateInterval = setInterval(() => {
      this.updateDashboard();
    }, intervalMs);
  }
  
  stopRealTimeUpdates(): void {
    if (this.updateInterval) {
      clearInterval(this.updateInterval);
      this.updateInterval = null;
    }
  }
  
  private updateDashboard(): void {
    const stats = this.getCurrentStats();
    
    // Emitir evento para actualización en tiempo real
    metricsCollector.emit('dashboard-update', stats);
    
    // Log de métricas importantes
    if (stats.httpRequestsPerSecond > 100) {
      console.warn(`High traffic detected: ${stats.httpRequestsPerSecond} req/s`);
    }
    
    if (stats.avgResponseTime > 1000) {
      console.warn(`Slow response time: ${stats.avgResponseTime}ms`);
    }
    
    if (stats.memoryUsagePercent > 80) {
      console.warn(`High memory usage: ${stats.memoryUsagePercent}%`);
    }
  }
  
  getCurrentStats(): any {
    const httpRequests = metricsCollector.getMetricStats('http_requests_total');
    const responseTime = metricsCollector.getMetricStats('http_request_duration_ms');
    const memoryUsage = metricsCollector.getMetricStats('process_memory_usage_bytes');
    
    return {
      timestamp: new Date().toISOString(),
      httpRequestsPerSecond: this.calculateRequestsPerSecond(),
      avgResponseTime: responseTime?.avg || 0,
      totalRequests: httpRequests?.count || 0,
      memoryUsagePercent: this.calculateMemoryUsagePercent(),
      activeConnections: this.getActiveConnections(),
      errorRate: this.calculateErrorRate()
    };
  }
  
  private calculateRequestsPerSecond(): number {
    const requests = metricsCollector.getMetricStats('http_requests_completed_total');
    if (!requests) return 0;
    
    const now = Date.now();
    const oneSecondAgo = now - 1000;
    
    const recentRequests = requests.count - (requests.count || 0);
    return recentRequests;
  }
  
  private calculateMemoryUsagePercent(): number {
    const memUsage = process.memoryUsage();
    return (memUsage.heapUsed / memUsage.heapTotal) * 100;
  }
  
  private getActiveConnections(): number {
    // Implementar lógica para contar conexiones activas
    return 0;
  }
  
  private calculateErrorRate(): number {
    const totalRequests = metricsCollector.getMetricStats('http_requests_total');
    const errorRequests = metricsCollector.getMetricStats('http_requests_total');
    
    if (!totalRequests || !errorRequests) return 0;
    
    return (errorRequests.count / totalRequests.count) * 100;
  }
}

export const metricsDashboard = MetricsDashboard.getInstance();
```

## Configuración de Environment

### Variables de Entorno
```bash
# .env
METRICS_ENABLED=true
METRICS_CLEANUP_INTERVAL=3600000
METRICS_MAX_VALUES=1000
HEALTH_CHECK_INTERVAL=30000
DASHBOARD_UPDATE_INTERVAL=5000
```

## Ejercicios Prácticos

### Ejercicio 1: Implementar Métricas Básicas
Crea un sistema de métricas que registre requests, duración y uso de memoria.

### Ejercicio 2: Health Checks Completos
Implementa endpoints de health check que verifiquen base de datos, Redis y memoria.

### Ejercicio 3: Dashboard en Tiempo Real
Crea un dashboard que muestre métricas en tiempo real con WebSockets.

### Ejercicio 4: Alertas Automáticas
Implementa un sistema de alertas que notifique cuando las métricas excedan umbrales.

### Ejercicio 5: Métricas de Negocio
Crea métricas personalizadas para medir KPIs específicos de tu aplicación.

## Próximos Pasos
- [Load Testing y Benchmarking](05-load-testing.md)
- [Técnicas de Optimización Avanzadas](06-advanced-optimization.md)
- [Monitoreo y Observabilidad](07-monitoring-observability.md)
