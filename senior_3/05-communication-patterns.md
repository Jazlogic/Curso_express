# 🔄 Communication Patterns

## 🎯 Objetivo

Implementar patrones avanzados de comunicación entre microservicios, incluyendo comunicación síncrona, asíncrona, circuit breaker y estrategias de resiliencia.

---

## 🔍 Patrones de Comunicación

### **1. Synchronous Communication (HTTP/REST)**

Comunicación directa entre servicios usando HTTP.

```typescript
// HTTP Client Service
class HttpClientService {
  private readonly timeout: number;
  private readonly retries: number;

  constructor(timeout: number = 5000, retries: number = 3) {
    this.timeout = timeout;
    this.retries = retries;
  }

  async get<T>(url: string, headers?: Record<string, string>): Promise<T> {
    return this.executeWithRetry(async () => {
      const response = await axios.get(url, {
        headers,
        timeout: this.timeout
      });
      return response.data;
    });
  }

  async post<T>(url: string, data: any, headers?: Record<string, string>): Promise<T> {
    return this.executeWithRetry(async () => {
      const response = await axios.post(url, data, {
        headers,
        timeout: this.timeout
      });
      return response.data;
    });
  }

  private async executeWithRetry<T>(fn: () => Promise<T>): Promise<T> {
    let lastError: Error;
    
    for (let attempt = 1; attempt <= this.retries; attempt++) {
      try {
        return await fn();
      } catch (error) {
        lastError = error;
        if (attempt < this.retries) {
          await this.delay(attempt * 1000); // Exponential backoff
        }
      }
    }
    
    throw lastError!;
  }

  private delay(ms: number): Promise<void> {
    return new Promise(resolve => setTimeout(resolve, ms));
  }
}
```

### **2. Asynchronous Communication (Message Queue)**

Comunicación a través de colas de mensajes.

```typescript
// Message Queue Service
class MessageQueueService {
  private redis: Redis;
  private eventEmitter: EventEmitter;

  constructor() {
    this.redis = new Redis({
      host: process.env.REDIS_HOST || 'localhost',
      port: parseInt(process.env.REDIS_PORT || '6379')
    });
    this.eventEmitter = new EventEmitter();
  }

  async publish(channel: string, message: any): Promise<void> {
    const messageWithMetadata = {
      id: uuid(),
      timestamp: new Date(),
      data: message,
      correlationId: this.getCorrelationId()
    };

    await this.redis.publish(channel, JSON.stringify(messageWithMetadata));
  }

  async subscribe(channel: string, handler: (message: any) => Promise<void>): Promise<void> {
    const subscriber = new Redis({
      host: process.env.REDIS_HOST || 'localhost',
      port: parseInt(process.env.REDIS_PORT || '6379')
    });

    subscriber.subscribe(channel, (err) => {
      if (err) {
        console.error('Failed to subscribe:', err);
        return;
      }
    });

    subscriber.on('message', async (chan, message) => {
      try {
        const parsedMessage = JSON.parse(message);
        await handler(parsedMessage);
      } catch (error) {
        console.error('Failed to process message:', error);
      }
    });
  }

  private getCorrelationId(): string {
    return process.env.CORRELATION_ID || uuid();
  }
}
```

---

## 🚦 Circuit Breaker Pattern

### **Circuit Breaker Implementation**

```typescript
// Circuit Breaker
class CircuitBreaker {
  private state: 'CLOSED' | 'OPEN' | 'HALF_OPEN' = 'CLOSED';
  private failureCount: number = 0;
  private lastFailureTime: number = 0;
  private readonly failureThreshold: number;
  private readonly resetTimeout: number;
  private readonly successThreshold: number;

  constructor(
    failureThreshold: number = 5,
    resetTimeout: number = 60000,
    successThreshold: number = 2
  ) {
    this.failureThreshold = failureThreshold;
    this.resetTimeout = resetTimeout;
    this.successThreshold = successThreshold;
  }

  async execute<T>(fn: () => Promise<T>): Promise<T> {
    if (this.state === 'OPEN') {
      if (Date.now() - this.lastFailureTime > this.resetTimeout) {
        this.state = 'HALF_OPEN';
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
    
    if (this.state === 'HALF_OPEN') {
      this.state = 'CLOSED';
    }
  }

  private onFailure(): void {
    this.failureCount++;
    this.lastFailureTime = Date.now();

    if (this.failureCount >= this.failureThreshold) {
      this.state = 'OPEN';
    }
  }

  getState(): string {
    return this.state;
  }

  getFailureCount(): number {
    return this.failureCount;
  }
}

// Usage Example
const circuitBreaker = new CircuitBreaker(3, 30000);

try {
  const result = await circuitBreaker.execute(async () => {
    return await externalService.call();
  });
  console.log('Success:', result);
} catch (error) {
  console.error('Error:', error.message);
}
```

---

## 🔄 Retry Patterns

### **Exponential Backoff**

```typescript
// Retry Service with Exponential Backoff
class RetryService {
  private readonly maxRetries: number;
  private readonly baseDelay: number;
  private readonly maxDelay: number;

  constructor(maxRetries: number = 3, baseDelay: number = 1000, maxDelay: number = 10000) {
    this.maxRetries = maxRetries;
    this.baseDelay = baseDelay;
    this.maxDelay = maxDelay;
  }

  async execute<T>(
    fn: () => Promise<T>,
    retryCondition?: (error: Error) => boolean
  ): Promise<T> {
    let lastError: Error;
    
    for (let attempt = 1; attempt <= this.maxRetries; attempt++) {
      try {
        return await fn();
      } catch (error) {
        lastError = error;
        
        if (attempt === this.maxRetries) {
          break;
        }
        
        if (retryCondition && !retryCondition(error)) {
          break;
        }
        
        const delay = this.calculateDelay(attempt);
        await this.delay(delay);
      }
    }
    
    throw lastError!;
  }

  private calculateDelay(attempt: number): number {
    const delay = this.baseDelay * Math.pow(2, attempt - 1);
    return Math.min(delay, this.maxDelay);
  }

  private delay(ms: number): Promise<void> {
    return new Promise(resolve => setTimeout(resolve, ms));
  }
}

// Usage Example
const retryService = new RetryService(3, 1000, 5000);

const result = await retryService.execute(
  async () => await externalService.call(),
  (error) => error.message.includes('timeout') || error.message.includes('network')
);
```

---

## ⏱️ Timeout Strategies

### **Timeout Implementation**

```typescript
// Timeout Service
class TimeoutService {
  private readonly defaultTimeout: number;

  constructor(defaultTimeout: number = 5000) {
    this.defaultTimeout = defaultTimeout;
  }

  async executeWithTimeout<T>(
    fn: () => Promise<T>,
    timeout?: number
  ): Promise<T> {
    const timeoutMs = timeout || this.defaultTimeout;
    
    return Promise.race([
      fn(),
      this.createTimeout(timeoutMs)
    ]);
  }

  private createTimeout(ms: number): Promise<never> {
    return new Promise((_, reject) => {
      setTimeout(() => {
        reject(new Error(`Operation timed out after ${ms}ms`));
      }, ms);
    });
  }
}

// Usage Example
const timeoutService = new TimeoutService(3000);

try {
  const result = await timeoutService.executeWithTimeout(
    async () => await slowService.call(),
    5000
  );
  console.log('Result:', result);
} catch (error) {
  if (error.message.includes('timed out')) {
    console.log('Service is slow, using fallback');
    // Use fallback strategy
  } else {
    throw error;
  }
}
```

---

## 🎭 Bulkhead Pattern

### **Bulkhead Implementation**

```typescript
// Bulkhead Service
class BulkheadService {
  private readonly maxConcurrent: number;
  private readonly maxQueueSize: number;
  private currentExecuting: number = 0;
  private queue: Array<() => Promise<any>> = [];

  constructor(maxConcurrent: number = 10, maxQueueSize: number = 100) {
    this.maxConcurrent = maxConcurrent;
    this.maxQueueSize = maxQueueSize;
  }

  async execute<T>(fn: () => Promise<T>): Promise<T> {
    if (this.currentExecuting >= this.maxConcurrent) {
      if (this.queue.length >= this.maxQueueSize) {
        throw new Error('Bulkhead queue is full');
      }
      
      return new Promise((resolve, reject) => {
        this.queue.push(async () => {
          try {
            const result = await this.executeInternal(fn);
            resolve(result);
          } catch (error) {
            reject(error);
          }
        });
      });
    }
    
    return this.executeInternal(fn);
  }

  private async executeInternal<T>(fn: () => Promise<T>): Promise<T> {
    this.currentExecuting++;
    
    try {
      return await fn();
    } finally {
      this.currentExecuting--;
      this.processQueue();
    }
  }

  private processQueue(): void {
    if (this.queue.length > 0 && this.currentExecuting < this.maxConcurrent) {
      const nextTask = this.queue.shift();
      if (nextTask) {
        nextTask();
      }
    }
  }

  getStats() {
    return {
      currentExecuting: this.currentExecuting,
      queueLength: this.queue.length,
      maxConcurrent: this.maxConcurrent,
      maxQueueSize: this.maxQueueSize
    };
  }
}

// Usage Example
const userBulkhead = new BulkheadService(5, 50);
const orderBulkhead = new BulkheadService(3, 30);

// User operations
const userResult = await userBulkhead.execute(async () => {
  return await userService.createUser(userData);
});

// Order operations
const orderResult = await orderBulkhead.execute(async () => {
  return await orderService.createOrder(orderData);
});
```

---

## 🔗 Service Discovery

### **Service Discovery Implementation**

```typescript
// Service Discovery
class ServiceDiscovery {
  private services: Map<string, ServiceInfo[]> = new Map();
  private healthCheckInterval: NodeJS.Timeout;

  constructor() {
    this.startHealthCheck();
  }

  register(serviceName: string, serviceUrl: string, healthCheckUrl: string): void {
    if (!this.services.has(serviceName)) {
      this.services.set(serviceName, []);
    }
    
    const serviceInfo: ServiceInfo = {
      url: serviceUrl,
      healthCheckUrl,
      isHealthy: true,
      lastHealthCheck: new Date(),
      load: 0
    };
    
    this.services.get(serviceName)!.push(serviceInfo);
  }

  discover(serviceName: string): ServiceInfo | undefined {
    const serviceInstances = this.services.get(serviceName);
    if (!serviceInstances || serviceInstances.length === 0) {
      return undefined;
    }
    
    // Simple round-robin load balancing
    const healthyInstances = serviceInstances.filter(s => s.isHealthy);
    if (healthyInstances.length === 0) {
      return undefined;
    }
    
    const index = Math.floor(Math.random() * healthyInstances.length);
    return healthyInstances[index];
  }

  private async startHealthCheck(): Promise<void> {
    this.healthCheckInterval = setInterval(async () => {
      for (const [serviceName, instances] of this.services) {
        for (const instance of instances) {
          try {
            const response = await axios.get(instance.healthCheckUrl, {
              timeout: 5000
            });
            instance.isHealthy = response.status === 200;
            instance.lastHealthCheck = new Date();
          } catch (error) {
            instance.isHealthy = false;
            instance.lastHealthCheck = new Date();
          }
        }
      }
    }, 30000); // Check every 30 seconds
  }

  stop(): void {
    if (this.healthCheckInterval) {
      clearInterval(this.healthCheckInterval);
    }
  }
}

interface ServiceInfo {
  url: string;
  healthCheckUrl: string;
  isHealthy: boolean;
  lastHealthCheck: Date;
  load: number;
}
```

---

## 🔗 Próximos Pasos

### **Después de dominar Communication Patterns:**
- [Data Consistency](06-data-consistency.md)
- [Saga Pattern Advanced](07-saga-pattern-advanced.md)

---

*Contenido del Módulo 9: Arquitectura de Microservicios Avanzada*  
*Archivo: 05-communication-patterns.md*
