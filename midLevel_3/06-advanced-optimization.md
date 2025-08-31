# Técnicas de Optimización Avanzadas

## Lazy Loading y Code Splitting

### Lazy Loading de Módulos
```typescript
// src/utils/lazyLoader.ts
export class LazyLoader {
  private modules: Map<string, any> = new Map();
  private loaders: Map<string, () => Promise<any>> = new Map();
  
  // Registrar un módulo para lazy loading
  register<T>(name: string, loader: () => Promise<T>): void {
    this.loaders.set(name, loader);
  }
  
  // Cargar un módulo cuando sea necesario
  async load<T>(name: string): Promise<T> {
    if (this.modules.has(name)) {
      return this.modules.get(name);
    }
    
    const loader = this.loaders.get(name);
    if (!loader) {
      throw new Error(`Module ${name} not registered`);
    }
    
    try {
      const module = await loader();
      this.modules.set(name, module);
      return module;
    } catch (error) {
      console.error(`Failed to load module ${name}:`, error);
      throw error;
    }
  }
  
  // Precargar módulos en background
  async preload(names: string[]): Promise<void> {
    const promises = names.map(name => this.load(name));
    await Promise.allSettled(promises);
  }
  
  // Verificar si un módulo está cargado
  isLoaded(name: string): boolean {
    return this.modules.has(name);
  }
  
  // Obtener estadísticas de carga
  getStats() {
    return {
      loaded: this.modules.size,
      registered: this.loaders.size,
      modules: Array.from(this.modules.keys())
    };
  }
}

// Uso del lazy loader
export const lazyLoader = new LazyLoader();

// Registrar módulos
lazyLoader.register('emailService', async () => {
  const { EmailService } = await import('../services/EmailService');
  return new EmailService();
});

lazyLoader.register('paymentService', async () => {
  const { PaymentService } = await import('../services/PaymentService');
  return new PaymentService();
});

lazyLoader.register('analyticsService', async () => {
  const { AnalyticsService } => await import('../services/AnalyticsService');
  return new AnalyticsService();
});
```

### Middleware de Lazy Loading
```typescript
// src/middleware/lazyLoading.ts
import { Request, Response, NextFunction } from 'express';
import { lazyLoader } from '../utils/lazyLoader';

export const lazyLoadMiddleware = (moduleName: string) => {
  return async (req: Request, res: Response, next: NextFunction) => {
    try {
      // Cargar el módulo si no está cargado
      if (!lazyLoader.isLoaded(moduleName)) {
        await lazyLoader.load(moduleName);
      }
      
      // Agregar el módulo al request para uso posterior
      req.loadedModules = req.loadedModules || {};
      req.loadedModules[moduleName] = lazyLoader.modules.get(moduleName);
      
      next();
    } catch (error) {
      console.error(`Failed to lazy load ${moduleName}:`, error);
      res.status(500).json({ error: 'Service temporarily unavailable' });
    }
  };
};

// Uso en rutas
export const withLazyLoadedService = (serviceName: string) => {
  return lazyLoadMiddleware(serviceName);
};
```

## Optimización de Memoria

### Memory Pool para Objetos Frecuentes
```typescript
// src/utils/memoryPool.ts
export class MemoryPool<T> {
  private pool: T[] = [];
  private factory: () => T;
  private maxSize: number;
  private currentSize: number = 0;
  
  constructor(factory: () => T, maxSize: number = 100) {
    this.factory = factory;
    this.maxSize = maxSize;
  }
  
  // Obtener un objeto del pool
  acquire(): T {
    if (this.pool.length > 0) {
      return this.pool.pop()!;
    }
    
    if (this.currentSize < this.maxSize) {
      this.currentSize++;
      return this.factory();
    }
    
    // Si el pool está lleno, crear uno nuevo temporalmente
    return this.factory();
  }
  
  // Devolver un objeto al pool
  release(obj: T): void {
    if (this.pool.length < this.maxSize) {
      // Resetear el objeto antes de devolverlo al pool
      this.resetObject(obj);
      this.pool.push(obj);
    }
  }
  
  // Resetear un objeto para reutilización
  private resetObject(obj: T): void {
    if (typeof obj === 'object' && obj !== null) {
      // Limpiar propiedades del objeto
      Object.keys(obj).forEach(key => {
        if (Array.isArray(obj[key])) {
          obj[key] = [];
        } else if (typeof obj[key] === 'object') {
          obj[key] = null;
        } else {
          obj[key] = undefined;
        }
      });
    }
  }
  
  // Obtener estadísticas del pool
  getStats() {
    return {
      poolSize: this.pool.length,
      currentSize: this.currentSize,
      maxSize: this.maxSize,
      utilization: (this.currentSize / this.maxSize) * 100
    };
  }
  
  // Limpiar el pool
  clear(): void {
    this.pool = [];
    this.currentSize = 0;
  }
}

// Pool para objetos de respuesta HTTP
export const responsePool = new MemoryPool(() => ({
  status: 200,
  headers: {},
  body: null,
  timestamp: Date.now()
}), 50);

// Pool para objetos de request
export const requestPool = new MemoryPool(() => ({
  method: 'GET',
  url: '',
  headers: {},
  body: null,
  timestamp: Date.now()
}), 50);
```

### Garbage Collection Optimization
```typescript
// src/utils/gcOptimizer.ts
export class GCOptimizer {
  private static instance: GCOptimizer;
  private gcStats: {
    collections: number;
    lastCollection: number;
    memoryBefore: NodeJS.MemoryUsage;
    memoryAfter: NodeJS.MemoryUsage;
  }[] = [];
  
  static getInstance(): GCOptimizer {
    if (!GCOptimizer.instance) {
      GCOptimizer.instance = new GCOptimizer();
    }
    return GCOptimizer.instance;
  }
  
  // Forzar garbage collection (solo en desarrollo)
  forceGC(): void {
    if (process.env.NODE_ENV === 'development' && global.gc) {
      const memoryBefore = process.memoryUsage();
      global.gc();
      const memoryAfter = process.memoryUsage();
      
      this.gcStats.push({
        collections: this.gcStats.length + 1,
        lastCollection: Date.now(),
        memoryBefore,
        memoryAfter
      });
      
      console.log('Garbage collection completed');
      console.log('Memory freed:', 
        (memoryBefore.heapUsed - memoryAfter.heapUsed) / 1024 / 1024, 'MB');
    }
  }
  
  // Monitorear uso de memoria
  monitorMemory(): void {
    const memory = process.memoryUsage();
    const usagePercent = (memory.heapUsed / memory.heapTotal) * 100;
    
    if (usagePercent > 80) {
      console.warn(`High memory usage: ${usagePercent.toFixed(2)}%`);
      console.warn('Consider forcing garbage collection');
    }
    
    return {
      heapUsed: memory.heapUsed,
      heapTotal: memory.heapTotal,
      usagePercent,
      external: memory.external,
      rss: memory.rss
    };
  }
  
  // Optimizar memoria automáticamente
  autoOptimize(): void {
    const memory = this.monitorMemory();
    
    if (memory.usagePercent > 85) {
      console.log('Auto-optimizing memory...');
      this.forceGC();
      
      // Limpiar caches si es necesario
      if (global.gc) {
        global.gc();
      }
    }
  }
  
  // Obtener estadísticas de GC
  getGCStats() {
    return {
      totalCollections: this.gcStats.length,
      lastCollection: this.gcStats[this.gcStats.length - 1]?.lastCollection,
      averageMemoryFreed: this.gcStats.reduce((sum, stat) => {
        return sum + (stat.memoryBefore.heapUsed - stat.memoryAfter.heapUsed);
      }, 0) / Math.max(this.gcStats.length, 1)
    };
  }
}

export const gcOptimizer = GCOptimizer.getInstance();
```

## Optimización Asíncrona

### Async Queue con Prioridades
```typescript
// src/utils/asyncQueue.ts
interface QueueItem<T> {
  id: string;
  priority: number;
  task: () => Promise<T>;
  resolve: (value: T) => void;
  reject: (error: Error) => void;
  timestamp: number;
}

export class AsyncQueue {
  private queue: QueueItem<any>[] = [];
  private processing: Set<string> = new Set();
  private maxConcurrent: number;
  private defaultPriority: number = 5;
  
  constructor(maxConcurrent: number = 5) {
    this.maxConcurrent = maxConcurrent;
  }
  
  // Agregar tarea a la cola
  async add<T>(
    id: string,
    task: () => Promise<T>,
    priority: number = this.defaultPriority
  ): Promise<T> {
    return new Promise<T>((resolve, reject) => {
      const item: QueueItem<T> = {
        id,
        priority,
        task,
        resolve,
        reject,
        timestamp: Date.now()
      };
      
      this.queue.push(item);
      this.queue.sort((a, b) => b.priority - a.priority);
      
      this.processQueue();
    });
  }
  
  // Procesar la cola
  private async processQueue(): Promise<void> {
    if (this.processing.size >= this.maxConcurrent || this.queue.length === 0) {
      return;
    }
    
    const item = this.queue.shift();
    if (!item) return;
    
    this.processing.add(item.id);
    
    try {
      const result = await item.task();
      item.resolve(result);
    } catch (error) {
      item.reject(error as Error);
    } finally {
      this.processing.delete(item.id);
      // Continuar procesando
      setImmediate(() => this.processQueue());
    }
  }
  
  // Obtener estadísticas de la cola
  getStats() {
    return {
      queueLength: this.queue.length,
      processing: this.processing.size,
      maxConcurrent: this.maxConcurrent,
      oldestItem: this.queue[0]?.timestamp
    };
  }
  
  // Limpiar la cola
  clear(): void {
    this.queue.forEach(item => {
      item.reject(new Error('Queue cleared'));
    });
    this.queue = [];
  }
  
  // Cambiar prioridad de una tarea
  changePriority(id: string, newPriority: number): boolean {
    const item = this.queue.find(q => q.id === id);
    if (item) {
      item.priority = newPriority;
      this.queue.sort((a, b) => b.priority - a.priority);
      return true;
    }
    return false;
  }
}

// Cola global para tareas de background
export const backgroundQueue = new AsyncQueue(3);

// Cola para tareas de alta prioridad
export const highPriorityQueue = new AsyncQueue(2);
```

### Worker Threads para Tareas Pesadas
```typescript
// src/utils/workerManager.ts
import { Worker, isMainThread, parentPort, workerData } from 'worker_threads';
import { cpus } from 'os';

export class WorkerManager {
  private workers: Worker[] = [];
  private taskQueue: Array<{
    id: string;
    task: string;
    data: any;
    resolve: (value: any) => void;
    reject: (error: Error) => void;
  }> = [];
  private availableWorkers: Worker[] = [];
  
  constructor(workerCount: number = cpus().length) {
    this.initializeWorkers(workerCount);
  }
  
  private initializeWorkers(count: number): void {
    for (let i = 0; i < count; i++) {
      const worker = new Worker(__filename, {
        workerData: { workerId: i }
      });
      
      worker.on('message', (result) => {
        this.handleWorkerMessage(worker, result);
      });
      
      worker.on('error', (error) => {
        console.error(`Worker ${i} error:`, error);
        this.restartWorker(worker);
      });
      
      worker.on('exit', (code) => {
        if (code !== 0) {
          console.error(`Worker ${i} exited with code ${code}`);
          this.restartWorker(worker);
        }
      });
      
      this.workers.push(worker);
      this.availableWorkers.push(worker);
    }
  }
  
  // Ejecutar tarea en worker
  async executeTask<T>(task: string, data: any): Promise<T> {
    return new Promise<T>((resolve, reject) => {
      const taskId = Math.random().toString(36).substr(2, 9);
      
      this.taskQueue.push({
        id: taskId,
        task,
        data,
        resolve,
        reject
      });
      
      this.assignTaskToWorker();
    });
  }
  
  private assignTaskToWorker(): void {
    if (this.taskQueue.length === 0 || this.availableWorkers.length === 0) {
      return;
    }
    
    const task = this.taskQueue.shift()!;
    const worker = this.availableWorkers.shift()!;
    
    worker.postMessage({
      id: task.id,
      task: task.task,
      data: task.data
    });
    
    // Marcar worker como ocupado
    this.workers.forEach(w => {
      if (w === worker) {
        w['taskId'] = task.id;
      }
    });
  }
  
  private handleWorkerMessage(worker: Worker, result: any): void {
    const taskId = result.id;
    const task = this.taskQueue.find(t => t.id === taskId);
    
    if (task) {
      if (result.error) {
        task.reject(new Error(result.error));
      } else {
        task.resolve(result.data);
      }
    }
    
    // Marcar worker como disponible
    this.availableWorkers.push(worker);
    
    // Asignar siguiente tarea
    this.assignTaskToWorker();
  }
  
  private restartWorker(worker: Worker): void {
    const index = this.workers.indexOf(worker);
    if (index > -1) {
      this.workers.splice(index, 1);
      this.availableWorkers = this.availableWorkers.filter(w => w !== worker);
      
      // Crear nuevo worker
      this.initializeWorkers(1);
    }
  }
  
  // Obtener estadísticas
  getStats() {
    return {
      totalWorkers: this.workers.length,
      availableWorkers: this.availableWorkers.length,
      busyWorkers: this.workers.length - this.availableWorkers.length,
      queuedTasks: this.taskQueue.length
    };
  }
  
  // Limpiar y cerrar workers
  async shutdown(): Promise<void> {
    const promises = this.workers.map(worker => worker.terminate());
    await Promise.all(promises);
    
    this.workers = [];
    this.availableWorkers = [];
    this.taskQueue = [];
  }
}

// Solo ejecutar en el thread principal
if (isMainThread) {
  export const workerManager = new WorkerManager();
} else {
  // Código del worker
  const { workerId } = workerData;
  
  parentPort?.on('message', async (message) => {
    const { id, task, data } = message;
    
    try {
      let result;
      
      switch (task) {
        case 'heavyComputation':
          result = await heavyComputation(data);
          break;
        case 'imageProcessing':
          result = await imageProcessing(data);
          break;
        default:
          throw new Error(`Unknown task: ${task}`);
      }
      
      parentPort?.postMessage({ id, data: result });
    } catch (error) {
      parentPort?.postMessage({ id, error: error.message });
    }
  });
  
  // Funciones de ejemplo para el worker
  async function heavyComputation(data: any) {
    // Simular computación pesada
    await new Promise(resolve => setTimeout(resolve, 1000));
    return { result: `Processed by worker ${workerId}`, data };
  }
  
  async function imageProcessing(data: any) {
    // Simular procesamiento de imagen
    await new Promise(resolve => setTimeout(resolve, 2000));
    return { result: `Image processed by worker ${workerId}`, data };
  }
}
```

## Configuración de Environment

### Variables de Entorno
```bash
# .env
LAZY_LOADING_ENABLED=true
MEMORY_POOL_MAX_SIZE=100
WORKER_THREADS_COUNT=4
GC_OPTIMIZATION_ENABLED=true
ASYNC_QUEUE_MAX_CONCURRENT=5
```

## Ejercicios Prácticos

### Ejercicio 1: Implementar Lazy Loading
Crea un sistema de lazy loading para servicios de email y pagos.

### Ejercicio 2: Memory Pool para Respuestas
Implementa un pool de memoria para objetos de respuesta HTTP frecuentes.

### Ejercicio 3: Async Queue con Prioridades
Crea una cola asíncrona que maneje tareas con diferentes prioridades.

### Ejercicio 4: Worker Threads para Tareas Pesadas
Implementa worker threads para procesamiento de imágenes y computación pesada.

### Ejercicio 5: Optimización de Garbage Collection
Crea un sistema que monitoree y optimice automáticamente el uso de memoria.

## Próximos Pasos
- [Monitoreo y Observabilidad](07-monitoring-observability.md)
- [Arquitectura y Patrones de Diseño](../senior_1/README.md)
- [DevOps y Despliegue](../senior_2/README.md)
