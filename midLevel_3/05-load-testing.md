# Load Testing y Benchmarking

## Autocannon para Testing de Carga

### Configuración Básica de Autocannon
```typescript
// src/scripts/loadTest.ts
import autocannon from 'autocannon';
import { EventEmitter } from 'events';

interface LoadTestConfig {
  url: string;
  connections: number;
  duration: number;
  pipelining: number;
  headers?: Record<string, string>;
  method?: string;
  body?: string;
}

export class LoadTester extends EventEmitter {
  private instance: any = null;
  
  async runTest(config: LoadTestConfig): Promise<any> {
    const testConfig = {
      url: config.url,
      connections: config.connections,
      duration: config.duration,
      pipelining: config.pipelining,
      headers: config.headers || {},
      method: config.method || 'GET',
      body: config.body,
      setupClient: (client: any) => {
        client.on('response', (client: any, statusCode: number, resBytes: number, responseTime: number) => {
          this.emit('response', { statusCode, resBytes, responseTime });
        });
      }
    };
    
    return new Promise((resolve, reject) => {
      this.instance = autocannon(testConfig, (err: any, result: any) => {
        if (err) {
          reject(err);
        } else {
          resolve(result);
        }
      });
      
      this.instance.on('tick', (stats: any) => {
        this.emit('tick', stats);
      });
      
      this.instance.on('done', (stats: any) => {
        this.emit('done', stats);
      });
    });
  }
  
  stopTest(): void {
    if (this.instance) {
      autocannon.stop(this.instance);
      this.instance = null;
    }
  }
  
  // Test de carga básico
  async basicLoadTest(url: string): Promise<any> {
    return this.runTest({
      url,
      connections: 10,
      duration: 10,
      pipelining: 1
    });
  }
  
  // Test de carga intensivo
  async intensiveLoadTest(url: string): Promise<any> {
    return this.runTest({
      url,
      connections: 100,
      duration: 30,
      pipelining: 10
    });
  }
  
  // Test de carga con autenticación
  async authenticatedLoadTest(url: string, token: string): Promise<any> {
    return this.runTest({
      url,
      connections: 20,
      duration: 15,
      pipelining: 5,
      headers: {
        'Authorization': `Bearer ${token}`,
        'Content-Type': 'application/json'
      }
    });
  }
}

// Script de testing de carga
export async function runLoadTests() {
  const loadTester = new LoadTester();
  
  // Escuchar eventos
  loadTester.on('tick', (stats) => {
    console.log(`Requests/sec: ${stats.requests.average}`);
    console.log(`Latency: ${stats.latency.average}ms`);
    console.log(`Errors: ${stats.errors}`);
  });
  
  loadTester.on('done', (stats) => {
    console.log('\n=== Load Test Results ===');
    console.log(`Total Requests: ${stats.requests.total}`);
    console.log(`Average RPS: ${stats.requests.average}`);
    console.log(`Average Latency: ${stats.latency.average}ms`);
    console.log(`P95 Latency: ${stats.latency.p95}ms`);
    console.log(`P99 Latency: ${stats.latency.p99}ms`);
    console.log(`Total Errors: ${stats.errors}`);
    console.log(`Throughput: ${stats.throughput.average} KB/s`);
  });
  
  try {
    // Test básico
    console.log('Running basic load test...');
    await loadTester.basicLoadTest('http://localhost:3000/api/products');
    
    // Test intensivo
    console.log('\nRunning intensive load test...');
    await loadTester.intensiveLoadTest('http://localhost:3000/api/products');
    
  } catch (error) {
    console.error('Load test failed:', error);
  }
}

// Ejecutar si es el archivo principal
if (require.main === module) {
  runLoadTests();
}
```

## Artillery para Testing de APIs

### Configuración de Artillery
```yaml
# artillery-config.yml
config:
  target: 'http://localhost:3000'
  phases:
    - duration: 60
      arrivalRate: 10
      name: "Warm up phase"
    - duration: 120
      arrivalRate: 50
      name: "Sustained load"
    - duration: 60
      arrivalRate: 100
      name: "Peak load"
    - duration: 60
      arrivalRate: 10
      name: "Cool down"
  
  defaults:
    headers:
      Content-Type: 'application/json'
      User-Agent: 'Artillery Load Test'
  
  environments:
    development:
      target: 'http://localhost:3000'
    staging:
      target: 'https://staging-api.example.com'
    production:
      target: 'https://api.example.com'

scenarios:
  - name: "Product API Load Test"
    weight: 70
    flow:
      - get:
          url: "/api/products"
          expect:
            - statusCode: 200
            - contentType: json
      - think: 1
      - get:
          url: "/api/products/{{ $randomInt(1, 100) }}"
          expect:
            - statusCode: 200
            - contentType: json
      - think: 2
  
  - name: "User Authentication Load Test"
    weight: 30
    flow:
      - post:
          url: "/auth/login"
          json:
            email: "{{ $randomString() }}@example.com"
            password: "password123"
          expect:
            - statusCode: [200, 401]
      - think: 1
      - get:
          url: "/api/users/profile"
          headers:
            Authorization: "Bearer {{ $randomString() }}"
          expect:
            - statusCode: [200, 401]

  - name: "Database Query Load Test"
    weight: 20
    flow:
      - get:
          url: "/api/products?category=electronics&page={{ $randomInt(1, 10) }}&limit=20"
          expect:
            - statusCode: 200
            - contentType: json
            - hasProperty: "products"
      - think: 1
      - get:
          url: "/api/products/search?q={{ $randomString() }}"
          expect:
            - statusCode: 200
            - contentType: json
```

### Script de Artillery con TypeScript
```typescript
// src/scripts/artilleryRunner.ts
import { exec } from 'child_process';
import { promisify } from 'util';
import * as fs from 'fs';
import * as path from 'path';

const execAsync = promisify(exec);

interface ArtilleryResult {
  summary: {
    requests: {
      total: number;
      p95: number;
      p99: number;
      median: number;
      mean: number;
    };
    responses: {
      [statusCode: string]: number;
    };
    errors: number;
    duration: number;
  };
  metrics: {
    http: {
      requests: Array<{
        timestamp: string;
        responseTime: number;
        statusCode: number;
        url: string;
      }>;
    };
  };
}

export class ArtilleryRunner {
  private configPath: string;
  private outputDir: string;
  
  constructor(configPath: string = 'artillery-config.yml', outputDir: string = 'load-test-results') {
    this.configPath = configPath;
    this.outputDir = outputDir;
    
    // Crear directorio de resultados si no existe
    if (!fs.existsSync(this.outputDir)) {
      fs.mkdirSync(this.outputDir, { recursive: true });
    }
  }
  
  async runTest(environment: string = 'development'): Promise<ArtilleryResult> {
    const timestamp = new Date().toISOString().replace(/[:.]/g, '-');
    const outputFile = path.join(this.outputDir, `artillery-result-${timestamp}.json`);
    
    const command = `npx artillery run --environment ${environment} --output ${outputFile} ${this.configPath}`;
    
    try {
      console.log(`Running Artillery test for environment: ${environment}`);
      console.log(`Command: ${command}`);
      
      const { stdout, stderr } = await execAsync(command);
      
      if (stderr) {
        console.warn('Artillery warnings:', stderr);
      }
      
      console.log('Artillery output:', stdout);
      
      // Leer y parsear resultados
      const results = JSON.parse(fs.readFileSync(outputFile, 'utf8'));
      
      // Generar reporte HTML
      await this.generateHTMLReport(results, timestamp);
      
      return results;
      
    } catch (error) {
      console.error('Artillery test failed:', error);
      throw error;
    }
  }
  
  private async generateHTMLReport(results: ArtilleryResult, timestamp: string): Promise<void> {
    const htmlReport = `
<!DOCTYPE html>
<html>
<head>
    <title>Load Test Report - ${timestamp}</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 20px; }
        .metric { margin: 20px 0; padding: 15px; border: 1px solid #ddd; border-radius: 5px; }
        .metric h3 { margin-top: 0; color: #333; }
        .chart { width: 100%; height: 400px; background: #f5f5f5; margin: 20px 0; }
        .status-2xx { color: green; }
        .status-4xx { color: orange; }
        .status-5xx { color: red; }
    </style>
</head>
<body>
    <h1>Load Test Report</h1>
    <p><strong>Timestamp:</strong> ${timestamp}</p>
    
    <div class="metric">
        <h3>Request Summary</h3>
        <p><strong>Total Requests:</strong> ${results.summary.requests.total}</p>
        <p><strong>Duration:</strong> ${(results.summary.duration / 1000).toFixed(2)}s</p>
        <p><strong>Errors:</strong> ${results.summary.errors}</p>
    </div>
    
    <div class="metric">
        <h3>Response Times</h3>
        <p><strong>Mean:</strong> ${results.summary.requests.mean.toFixed(2)}ms</p>
        <p><strong>Median:</strong> ${results.summary.requests.median.toFixed(2)}ms</p>
        <p><strong>P95:</strong> ${results.summary.requests.p95.toFixed(2)}ms</p>
        <p><strong>P99:</strong> ${results.summary.requests.p99.toFixed(2)}ms</p>
    </div>
    
    <div class="metric">
        <h3>Response Status Codes</h3>
        ${Object.entries(results.summary.responses).map(([status, count]) => {
          const className = status.startsWith('2') ? 'status-2xx' : 
                           status.startsWith('4') ? 'status-4xx' : 'status-5xx';
          return `<p class="${className}"><strong>${status}:</strong> ${count}</p>`;
        }).join('')}
    </div>
    
    <div class="metric">
        <h3>Response Time Distribution</h3>
        <div class="chart">
            <!-- Aquí se podría agregar un gráfico con Chart.js o similar -->
            <p style="text-align: center; padding-top: 180px; color: #666;">
                Response time distribution chart would go here
            </p>
        </div>
    </div>
</body>
</html>`;
    
    const htmlFile = path.join(this.outputDir, `artillery-report-${timestamp}.html`);
    fs.writeFileSync(htmlFile, htmlReport);
    console.log(`HTML report generated: ${htmlFile}`);
  }
  
  async runMultipleTests(environments: string[]): Promise<Record<string, ArtilleryResult>> {
    const results: Record<string, ArtilleryResult> = {};
    
    for (const env of environments) {
      try {
        console.log(`\n=== Running test for ${env} environment ===`);
        results[env] = await this.runTest(env);
      } catch (error) {
        console.error(`Test failed for ${env}:`, error);
        results[env] = null as any;
      }
    }
    
    return results;
  }
}

// Uso del runner
export async function runArtilleryTests() {
  const runner = new ArtilleryRunner();
  
  try {
    // Test individual
    const result = await runner.runTest('development');
    console.log('Test completed successfully');
    
    // Test múltiple
    const multiResults = await runner.runMultipleTests(['development', 'staging']);
    console.log('Multiple tests completed');
    
  } catch (error) {
    console.error('Artillery tests failed:', error);
  }
}
```

## Benchmarking de Funciones

### Benchmarking con Node.js Built-in
```typescript
// src/utils/benchmark.ts
import { performance } from 'perf_hooks';

export interface BenchmarkResult {
  name: string;
  iterations: number;
  totalTime: number;
  averageTime: number;
  minTime: number;
  maxTime: number;
  operationsPerSecond: number;
}

export class Benchmark {
  static async run<T>(
    name: string,
    fn: () => T | Promise<T>,
    iterations: number = 1000
  ): Promise<BenchmarkResult> {
    const times: number[] = [];
    
    // Warm up
    for (let i = 0; i < 10; i++) {
      await fn();
    }
    
    // Benchmark
    for (let i = 0; i < iterations; i++) {
      const start = performance.now();
      await fn();
      const end = performance.now();
      times.push(end - start);
    }
    
    const totalTime = times.reduce((sum, time) => sum + time, 0);
    const averageTime = totalTime / iterations;
    const minTime = Math.min(...times);
    const maxTime = Math.max(...times);
    const operationsPerSecond = 1000 / averageTime;
    
    return {
      name,
      iterations,
      totalTime,
      averageTime,
      minTime,
      maxTime,
      operationsPerSecond
    };
  }
  
  static async compare<T>(
    functions: Array<{ name: string; fn: () => T | Promise<T> }>,
    iterations: number = 1000
  ): Promise<BenchmarkResult[]> {
    const results: BenchmarkResult[] = [];
    
    for (const { name, fn } of functions) {
      const result = await this.run(name, fn, iterations);
      results.push(result);
    }
    
    // Ordenar por tiempo promedio
    results.sort((a, b) => a.averageTime - b.averageTime);
    
    return results;
  }
  
  static printResults(results: BenchmarkResult[]): void {
    console.log('\n=== Benchmark Results ===\n');
    
    results.forEach((result, index) => {
      const rank = index === 0 ? '🥇' : index === 1 ? '🥈' : index === 2 ? '🥉' : `${index + 1}.`;
      
      console.log(`${rank} ${result.name}`);
      console.log(`   Iterations: ${result.iterations.toLocaleString()}`);
      console.log(`   Total Time: ${result.totalTime.toFixed(2)}ms`);
      console.log(`   Average Time: ${result.averageTime.toFixed(4)}ms`);
      console.log(`   Min Time: ${result.minTime.toFixed(4)}ms`);
      console.log(`   Max Time: ${result.maxTime.toFixed(4)}ms`);
      console.log(`   Ops/Second: ${result.operationsPerSecond.toFixed(2)}`);
      console.log('');
    });
    
    // Análisis comparativo
    if (results.length > 1) {
      const fastest = results[0];
      const slowest = results[results.length - 1];
      const speedup = slowest.averageTime / fastest.averageTime;
      
      console.log(`Fastest: ${fastest.name} (${speedup.toFixed(2)}x faster than ${slowest.name})`);
    }
  }
}

// Ejemplos de uso
export async function benchmarkExamples() {
  // Benchmark de funciones de validación
  const validationFunctions = [
    {
      name: 'Joi Validation',
      fn: async () => {
        const Joi = require('joi');
        const schema = Joi.object({
          email: Joi.string().email().required(),
          password: Joi.string().min(8).required()
        });
        await schema.validateAsync({
          email: 'test@example.com',
          password: 'password123'
        });
      }
    },
    {
      name: 'Manual Validation',
      fn: async () => {
        const email = 'test@example.com';
        const password = 'password123';
        
        if (!email || !email.includes('@')) {
          throw new Error('Invalid email');
        }
        if (!password || password.length < 8) {
          throw new Error('Password too short');
        }
      }
    }
  ];
  
  const results = await Benchmark.compare(validationFunctions, 10000);
  Benchmark.printResults(results);
}
```

## Configuración de Environment

### Variables de Entorno
```bash
# .env
LOAD_TEST_ENABLED=true
LOAD_TEST_CONNECTIONS=100
LOAD_TEST_DURATION=60
LOAD_TEST_PIPELINING=10
ARTILLERY_CONFIG_PATH=artillery-config.yml
BENCHMARK_ITERATIONS=10000
```

## Ejercicios Prácticos

### Ejercicio 1: Load Testing Básico con Autocannon
Implementa tests de carga básicos para endpoints de productos y usuarios.

### Ejercicio 2: Artillery para APIs Complejas
Crea configuraciones de Artillery que simulen flujos de usuario reales.

### Ejercicio 3: Benchmarking de Middleware
Compara el rendimiento de diferentes middlewares de autenticación y validación.

### Ejercicio 4: Load Testing con Autenticación
Implementa tests de carga que incluyan flujos de login y requests autenticados.

### Ejercicio 5: Análisis de Resultados
Crea dashboards y reportes que analicen los resultados de los tests de carga.

## Próximos Pasos
- [Técnicas de Optimización Avanzadas](06-advanced-optimization.md)
- [Monitoreo y Observabilidad](07-monitoring-observability.md)
- [Arquitectura y Patrones de Diseño](../senior_1/README.md)
