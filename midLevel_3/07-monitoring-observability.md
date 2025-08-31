# Monitoreo y Observabilidad

## Logging Avanzado con Winston

### Configuración de Winston
```typescript
// src/config/logger.ts
import winston from 'winston';
import DailyRotateFile from 'winston-daily-rotate-file';
import { format } from 'winston';

// Formato personalizado para logs
const customFormat = format.combine(
  format.timestamp({ format: 'YYYY-MM-DD HH:mm:ss' }),
  format.errors({ stack: true }),
  format.json(),
  format.printf(({ timestamp, level, message, stack, ...meta }) => {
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

// Configuración de transportes
const transports = [
  // Console transport para desarrollo
  new winston.transports.Console({
    level: process.env.LOG_LEVEL || 'info',
    format: format.combine(
      format.colorize(),
      format.simple()
    )
  }),
  
  // File transport para logs generales
  new DailyRotateFile({
    filename: 'logs/application-%DATE%.log',
    datePattern: 'YYYY-MM-DD',
    maxSize: '20m',
    maxFiles: '14d',
    level: 'info'
  }),
  
  // File transport para errores
  new DailyRotateFile({
    filename: 'logs/error-%DATE%.log',
    datePattern: 'YYYY-MM-DD',
    maxSize: '20m',
    maxFiles: '30d',
    level: 'error'
  }),
  
  // File transport para logs de acceso
  new DailyRotateFile({
    filename: 'logs/access-%DATE%.log',
    datePattern: 'YYYY-MM-DD',
    maxSize: '20m',
    maxFiles: '14d',
    level: 'info'
  })
];

// Crear logger principal
export const logger = winston.createLogger({
  level: process.env.LOG_LEVEL || 'info',
  format: customFormat,
  transports,
  exitOnError: false
});

// Logger específico para acceso
export const accessLogger = winston.createLogger({
  level: 'info',
  format: customFormat,
  transports: [
    new DailyRotateFile({
      filename: 'logs/access-%DATE%.log',
      datePattern: 'YYYY-MM-DD',
      maxSize: '20m',
      maxFiles: '14d'
    })
  ]
});

// Logger específico para errores
export const errorLogger = winston.createLogger({
  level: 'error',
  format: customFormat,
  transports: [
    new DailyRotateFile({
      filename: 'logs/error-%DATE%.log',
      datePattern: 'YYYY-MM-DD',
      maxSize: '20m',
      maxFiles: '30d'
    })
  ]
});

// Logger específico para auditoría
export const auditLogger = winston.createLogger({
  level: 'info',
  format: customFormat,
  transports: [
    new DailyRotateFile({
      filename: 'logs/audit-%DATE%.log',
      datePattern: 'YYYY-MM-DD',
      maxSize: '20m',
      maxFiles: '90d'
    })
  ]
});
```

### Middleware de Logging Avanzado
```typescript
// src/middleware/advancedLogging.ts
import { Request, Response, NextFunction } from 'express';
import { logger, accessLogger, auditLogger } from '../config/logger';
import { v4 as uuidv4 } from 'uuid';

// Extender Request para incluir requestId
declare global {
  namespace Express {
    interface Request {
      requestId: string;
      startTime: number;
      user?: any;
    }
  }
}

export const requestLoggingMiddleware = (req: Request, res: Response, next: NextFunction) => {
  // Generar ID único para el request
  req.requestId = uuidv4();
  req.startTime = Date.now();
  
  // Log del request entrante
  accessLogger.info('Request started', {
    requestId: req.requestId,
    method: req.method,
    url: req.originalUrl,
    ip: req.ip,
    userAgent: req.get('User-Agent'),
    headers: req.headers,
    body: req.method !== 'GET' ? req.body : undefined,
    timestamp: new Date().toISOString()
  });
  
  // Interceptar la respuesta para logging
  const originalSend = res.send;
  res.send = function(data: any) {
    const duration = Date.now() - req.startTime;
    
    // Log del request completado
    accessLogger.info('Request completed', {
      requestId: req.requestId,
      method: req.method,
      url: req.originalUrl,
      statusCode: res.statusCode,
      duration,
      responseSize: JSON.stringify(data).length,
      timestamp: new Date().toISOString()
    });
    
    // Log de auditoría para operaciones sensibles
    if (req.method !== 'GET' && req.user) {
      auditLogger.info('User action', {
        requestId: req.requestId,
        userId: req.user.id,
        action: `${req.method} ${req.originalUrl}`,
        statusCode: res.statusCode,
        timestamp: new Date().toISOString()
      });
    }
    
    return originalSend.call(this, data);
  };
  
  next();
};

// Middleware para logging de errores
export const errorLoggingMiddleware = (error: Error, req: Request, res: Response, next: NextFunction) => {
  const duration = Date.now() - (req.startTime || Date.now());
  
  errorLogger.error('Request error', {
    requestId: req.requestId,
    method: req.method,
    url: req.originalUrl,
    error: {
      message: error.message,
      stack: error.stack,
      name: error.name
    },
    duration,
    user: req.user?.id,
    timestamp: new Date().toISOString()
  });
  
  next(error);
};

// Middleware para logging de performance
export const performanceLoggingMiddleware = (req: Request, res: Response, next: NextFunction) => {
  const startTime = process.hrtime.bigint();
  
  res.on('finish', () => {
    const endTime = process.hrtime.bigint();
    const duration = Number(endTime - startTime) / 1000000; // Convertir a milisegundos
    
    if (duration > 1000) { // Log requests lentos (> 1 segundo)
      logger.warn('Slow request detected', {
        requestId: req.requestId,
        method: req.method,
        url: req.originalUrl,
        duration: duration.toFixed(2),
        statusCode: res.statusCode,
        timestamp: new Date().toISOString()
      });
    }
  });
  
  next();
};
```

## Tracing y Distributed Tracing

### Implementación de Tracing
```typescript
// src/utils/tracing.ts
import { v4 as uuidv4 } from 'uuid';

export interface TraceContext {
  traceId: string;
  spanId: string;
  parentSpanId?: string;
  correlationId?: string;
}

export interface Span {
  id: string;
  name: string;
  startTime: number;
  endTime?: number;
  duration?: number;
  tags: Record<string, any>;
  events: Array<{
    timestamp: number;
    name: string;
    attributes: Record<string, any>;
  }>;
}

export class Tracer {
  private static instance: Tracer;
  private spans: Map<string, Span> = new Map();
  private currentTraceId: string | null = null;
  private currentSpanId: string | null = null;
  
  static getInstance(): Tracer {
    if (!Tracer.instance) {
      Tracer.instance = new Tracer();
    }
    return Tracer.instance;
  }
  
  // Iniciar un nuevo trace
  startTrace(name: string, correlationId?: string): TraceContext {
    const traceId = uuidv4();
    const spanId = uuidv4();
    
    this.currentTraceId = traceId;
    this.currentSpanId = spanId;
    
    const span: Span = {
      id: spanId,
      name,
      startTime: Date.now(),
      tags: {},
      events: []
    };
    
    this.spans.set(spanId, span);
    
    return {
      traceId,
      spanId,
      correlationId
    };
  }
  
  // Iniciar un span hijo
  startSpan(name: string, parentSpanId?: string): string {
    const spanId = uuidv4();
    const parentId = parentSpanId || this.currentSpanId;
    
    const span: Span = {
      id: spanId,
      name,
      startTime: Date.now(),
      tags: {},
      events: []
    };
    
    if (parentId) {
      span.tags.parentSpanId = parentId;
    }
    
    this.spans.set(spanId, span);
    this.currentSpanId = spanId;
    
    return spanId;
  }
  
  // Finalizar un span
  endSpan(spanId: string): void {
    const span = this.spans.get(spanId);
    if (span) {
      span.endTime = Date.now();
      span.duration = span.endTime - span.startTime;
    }
  }
  
  // Agregar tags a un span
  addTags(spanId: string, tags: Record<string, any>): void {
    const span = this.spans.get(spanId);
    if (span) {
      Object.assign(span.tags, tags);
    }
  }
  
  // Agregar evento a un span
  addEvent(spanId: string, name: string, attributes: Record<string, any> = {}): void {
    const span = this.spans.get(spanId);
    if (span) {
      span.events.push({
        timestamp: Date.now(),
        name,
        attributes
      });
    }
  }
  
  // Obtener contexto actual
  getCurrentContext(): TraceContext | null {
    if (!this.currentTraceId || !this.currentSpanId) {
      return null;
    }
    
    return {
      traceId: this.currentTraceId,
      spanId: this.currentSpanId
    };
  }
  
  // Obtener spans de un trace
  getTraceSpans(traceId: string): Span[] {
    return Array.from(this.spans.values()).filter(span => 
      span.tags.traceId === traceId
    );
  }
  
  // Limpiar spans antiguos
  cleanup(olderThanMs: number = 3600000): void { // 1 hora por defecto
    const cutoff = Date.now() - olderThanMs;
    
    for (const [spanId, span] of this.spans) {
      if (span.startTime < cutoff) {
        this.spans.delete(spanId);
      }
    }
  }
  
  // Exportar spans para análisis
  exportSpans(): Span[] {
    return Array.from(this.spans.values());
  }
}

export const tracer = Tracer.getInstance();
```

### Middleware de Tracing
```typescript
// src/middleware/tracing.ts
import { Request, Response, NextFunction } from 'express';
import { tracer } from '../utils/tracing';

export const tracingMiddleware = (req: Request, res: Response, next: NextFunction) => {
  // Extraer trace ID del header si existe
  const traceId = req.headers['x-trace-id'] as string || undefined;
  const parentSpanId = req.headers['x-span-id'] as string || undefined;
  
  // Iniciar trace o continuar existente
  let context;
  if (traceId) {
    // Continuar trace existente
    context = {
      traceId,
      spanId: parentSpanId || uuidv4(),
      parentSpanId
    };
  } else {
    // Iniciar nuevo trace
    context = tracer.startTrace(`${req.method} ${req.originalUrl}`);
  }
  
  // Agregar contexto al request
  req.traceContext = context;
  
  // Iniciar span para este request
  const spanId = tracer.startSpan('HTTP Request', context.spanId);
  
  // Agregar tags útiles
  tracer.addTags(spanId, {
    method: req.method,
    url: req.originalUrl,
    ip: req.ip,
    userAgent: req.get('User-Agent'),
    traceId: context.traceId
  });
  
  // Interceptar respuesta para finalizar span
  const originalSend = res.send;
  res.send = function(data: any) {
    tracer.addTags(spanId, {
      statusCode: res.statusCode,
      responseSize: JSON.stringify(data).length
    });
    
    tracer.endSpan(spanId);
    return originalSend.call(this, data);
  };
  
  // Agregar headers de tracing a la respuesta
  res.set('X-Trace-Id', context.traceId);
  res.set('X-Span-Id', spanId);
  
  next();
};
```

## Sistema de Alertas

### Configuración de Alertas
```typescript
// src/utils/alerting.ts
import { EventEmitter } from 'events';
import { logger } from '../config/logger';

export interface Alert {
  id: string;
  level: 'info' | 'warning' | 'error' | 'critical';
  message: string;
  source: string;
  timestamp: Date;
  metadata: Record<string, any>;
  acknowledged: boolean;
  acknowledgedBy?: string;
  acknowledgedAt?: Date;
}

export interface AlertRule {
  id: string;
  name: string;
  condition: (data: any) => boolean;
  level: Alert['level'];
  message: string;
  cooldown: number; // Tiempo mínimo entre alertas (ms)
  enabled: boolean;
}

export class AlertManager extends EventEmitter {
  private alerts: Map<string, Alert> = new Map();
  private rules: Map<string, AlertRule> = new Map();
  private lastAlertTime: Map<string, number> = new Map();
  
  // Registrar regla de alerta
  registerRule(rule: AlertRule): void {
    this.rules.set(rule.id, rule);
  }
  
  // Evaluar reglas y generar alertas
  evaluateRules(data: any): void {
    for (const [ruleId, rule] of this.rules) {
      if (!rule.enabled) continue;
      
      const lastAlert = this.lastAlertTime.get(ruleId) || 0;
      const now = Date.now();
      
      // Verificar cooldown
      if (now - lastAlert < rule.cooldown) continue;
      
      // Evaluar condición
      if (rule.condition(data)) {
        this.createAlert(rule, data);
        this.lastAlertTime.set(ruleId, now);
      }
    }
  }
  
  // Crear alerta
  private createAlert(rule: AlertRule, data: any): void {
    const alert: Alert = {
      id: `${rule.id}-${Date.now()}`,
      level: rule.level,
      message: rule.message,
      source: rule.source || 'system',
      timestamp: new Date(),
      metadata: { ruleId: rule.id, data },
      acknowledged: false
    };
    
    this.alerts.set(alert.id, alert);
    
    // Emitir evento de alerta
    this.emit('alert', alert);
    
    // Log de alerta
    logger[alert.level](`Alert: ${alert.message}`, {
      alertId: alert.id,
      ruleId: rule.id,
      level: alert.level,
      source: alert.source,
      metadata: alert.metadata
    });
    
    // Notificar por diferentes canales según el nivel
    this.notifyAlert(alert);
  }
  
  // Notificar alerta por diferentes canales
  private notifyAlert(alert: Alert): void {
    switch (alert.level) {
      case 'critical':
        this.notifyCritical(alert);
        break;
      case 'error':
        this.notifyError(alert);
        break;
      case 'warning':
        this.notifyWarning(alert);
        break;
      case 'info':
        this.notifyInfo(alert);
        break;
    }
  }
  
  // Métodos de notificación (implementar según necesidades)
  private notifyCritical(alert: Alert): void {
    // Notificar por Slack, email, SMS, etc.
    console.error('🚨 CRITICAL ALERT:', alert.message);
  }
  
  private notifyError(alert: Alert): void {
    // Notificar por Slack, email
    console.error('❌ ERROR ALERT:', alert.message);
  }
  
  private notifyWarning(alert: Alert): void {
    // Notificar por Slack
    console.warn('⚠️ WARNING ALERT:', alert.message);
  }
  
  private notifyInfo(alert: Alert): void {
    // Solo log
    console.info('ℹ️ INFO ALERT:', alert.message);
  }
  
  // Reconocer alerta
  acknowledgeAlert(alertId: string, acknowledgedBy: string): boolean {
    const alert = this.alerts.get(alertId);
    if (alert) {
      alert.acknowledged = true;
      alert.acknowledgedBy = acknowledgedBy;
      alert.acknowledgedAt = new Date();
      
      this.emit('alert-acknowledged', alert);
      return true;
    }
    return false;
  }
  
  // Obtener alertas activas
  getActiveAlerts(): Alert[] {
    return Array.from(this.alerts.values()).filter(alert => !alert.acknowledged);
  }
  
  // Obtener alertas por nivel
  getAlertsByLevel(level: Alert['level']): Alert[] {
    return Array.from(this.alerts.values()).filter(alert => alert.level === level);
  }
  
  // Limpiar alertas antiguas
  cleanup(olderThanDays: number = 30): void {
    const cutoff = new Date();
    cutoff.setDate(cutoff.getDate() - olderThanDays);
    
    for (const [alertId, alert] of this.alerts) {
      if (alert.timestamp < cutoff) {
        this.alerts.delete(alertId);
      }
    }
  }
}

export const alertManager = new AlertManager();

// Reglas de alerta predefinidas
alertManager.registerRule({
  id: 'high-error-rate',
  name: 'High Error Rate',
  condition: (data: any) => data.errorRate > 5, // > 5% de errores
  level: 'warning',
  message: 'Error rate is above 5%',
  cooldown: 300000, // 5 minutos
  enabled: true
});

alertManager.registerRule({
  id: 'high-memory-usage',
  name: 'High Memory Usage',
  condition: (data: any) => data.memoryUsage > 90, // > 90% de memoria
  level: 'critical',
  message: 'Memory usage is above 90%',
  cooldown: 60000, // 1 minuto
  enabled: true
});

alertManager.registerRule({
  id: 'slow-response-time',
  name: 'Slow Response Time',
  condition: (data: any) => data.avgResponseTime > 2000, // > 2 segundos
  level: 'warning',
  message: 'Average response time is above 2 seconds',
  cooldown: 300000, // 5 minutos
  enabled: true
});
```

## Dashboards de Monitoreo

### Dashboard en Tiempo Real
```typescript
// src/utils/dashboard.ts
import { EventEmitter } from 'events';
import { metricsCollector } from './metrics';
import { tracer } from './tracing';
import { alertManager } from './alerting';

export interface DashboardData {
  timestamp: string;
  metrics: {
    requestsPerSecond: number;
    avgResponseTime: number;
    errorRate: number;
    memoryUsage: number;
    cpuUsage: number;
    activeConnections: number;
  };
  traces: {
    total: number;
    active: number;
    completed: number;
  };
  alerts: {
    total: number;
    critical: number;
    error: number;
    warning: number;
    info: number;
  };
  system: {
    uptime: number;
    version: string;
    environment: string;
  };
}

export class Dashboard extends EventEmitter {
  private updateInterval: NodeJS.Timeout | null = null;
  private readonly updateIntervalMs: number = 5000; // 5 segundos
  
  constructor() {
    super();
    this.setupEventListeners();
  }
  
  private setupEventListeners(): void {
    // Escuchar eventos de métricas
    metricsCollector.on('metric', () => {
      this.emit('dashboard-update', this.getDashboardData());
    });
    
    // Escuchar eventos de alertas
    alertManager.on('alert', () => {
      this.emit('dashboard-update', this.getDashboardData());
    });
    
    alertManager.on('alert-acknowledged', () => {
      this.emit('dashboard-update', this.getDashboardData());
    });
  }
  
  // Iniciar actualizaciones automáticas
  startAutoUpdates(): void {
    if (this.updateInterval) {
      clearInterval(this.updateInterval);
    }
    
    this.updateInterval = setInterval(() => {
      this.emit('dashboard-update', this.getDashboardData());
    }, this.updateIntervalMs);
  }
  
  // Detener actualizaciones automáticas
  stopAutoUpdates(): void {
    if (this.updateInterval) {
      clearInterval(this.updateInterval);
      this.updateInterval = null;
    }
  }
  
  // Obtener datos del dashboard
  getDashboardData(): DashboardData {
    const metrics = metricsCollector.getMetricStats('http_requests_total');
    const responseTime = metricsCollector.getMetricStats('http_request_duration_ms');
    const memoryUsage = process.memoryUsage();
    
    return {
      timestamp: new Date().toISOString(),
      metrics: {
        requestsPerSecond: this.calculateRequestsPerSecond(),
        avgResponseTime: responseTime?.avg || 0,
        errorRate: this.calculateErrorRate(),
        memoryUsage: (memoryUsage.heapUsed / memoryUsage.heapTotal) * 100,
        cpuUsage: this.getCPUUsage(),
        activeConnections: this.getActiveConnections()
      },
      traces: {
        total: tracer.exportSpans().length,
        active: tracer.exportSpans().filter(s => !s.endTime).length,
        completed: tracer.exportSpans().filter(s => s.endTime).length
      },
      alerts: {
        total: alertManager.getActiveAlerts().length,
        critical: alertManager.getAlertsByLevel('critical').length,
        error: alertManager.getAlertsByLevel('error').length,
        warning: alertManager.getAlertsByLevel('warning').length,
        info: alertManager.getAlertsByLevel('info').length
      },
      system: {
        uptime: process.uptime(),
        version: process.env.npm_package_version || '1.0.0',
        environment: process.env.NODE_ENV || 'development'
      }
    };
  }
  
  // Calcular requests por segundo
  private calculateRequestsPerSecond(): number {
    const requests = metricsCollector.getMetricStats('http_requests_completed_total');
    if (!requests) return 0;
    
    // Implementar lógica para calcular RPS
    return 0;
  }
  
  // Calcular tasa de errores
  private calculateErrorRate(): number {
    const totalRequests = metricsCollector.getMetricStats('http_requests_total');
    const errorRequests = metricsCollector.getMetricStats('http_requests_total');
    
    if (!totalRequests || !errorRequests) return 0;
    
    return (errorRequests.count / totalRequests.count) * 100;
  }
  
  // Obtener uso de CPU
  private getCPUUsage(): number {
    // Implementar lógica para obtener uso de CPU
    return 0;
  }
  
  // Obtener conexiones activas
  private getActiveConnections(): number {
    // Implementar lógica para contar conexiones activas
    return 0;
  }
  
  // Obtener datos históricos
  getHistoricalData(hours: number = 24): DashboardData[] {
    // Implementar lógica para obtener datos históricos
    return [];
  }
  
  // Exportar datos del dashboard
  exportData(): DashboardData {
    return this.getDashboardData();
  }
}

export const dashboard = new Dashboard();
```

## Configuración de Environment

### Variables de Entorno
```bash
# .env
LOGGING_LEVEL=info
LOGGING_ROTATION_MAX_SIZE=20m
LOGGING_ROTATION_MAX_FILES=14d
TRACING_ENABLED=true
ALERTING_ENABLED=true
DASHBOARD_UPDATE_INTERVAL=5000
```

## Ejercicios Prácticos

### Ejercicio 1: Sistema de Logging Estructurado
Implementa un sistema de logging con Winston que incluya rotación de archivos y diferentes niveles.

### Ejercicio 2: Distributed Tracing
Crea un sistema de tracing que permita seguir requests a través de múltiples servicios.

### Ejercicio 3: Sistema de Alertas Inteligente
Implementa un sistema de alertas que evalúe métricas en tiempo real y notifique por diferentes canales.

### Ejercicio 4: Dashboard en Tiempo Real
Crea un dashboard que muestre métricas, traces y alertas en tiempo real con WebSockets.

### Ejercicio 5: Correlación de Logs
Implementa un sistema que correlacione logs, traces y métricas para debugging efectivo.

## Próximos Pasos
- [Arquitectura y Patrones de Diseño](../senior_1/README.md)
- [DevOps y Despliegue](../senior_2/README.md)
- [Microservicios y Escalabilidad](../senior_3/README.md)
