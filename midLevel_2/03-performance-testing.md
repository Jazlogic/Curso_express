# ⚡ Testing de Performance

## 🎯 Objetivo

Implementar testing de performance completo para APIs, incluyendo load testing, stress testing, benchmarking y métricas de rendimiento con herramientas como Autocannon y Artillery.

---

## 🚀 Configuración de Testing de Performance

### **¿Por qué testing de performance?**

✅ **Detección de cuellos de botella** - Identificar problemas de rendimiento  
✅ **Validación de escalabilidad** - Verificar que la API puede manejar carga  
✅ **Métricas de rendimiento** - Medir tiempos de respuesta y throughput  
✅ **Optimización** - Identificar áreas de mejora  
✅ **Confianza en producción** - Asegurar que la API funciona bajo carga  

---

## 🔧 Setup de Herramientas de Performance

### **1. Configuración de Autocannon**

```javascript
// tests/performance/autocannonConfig.js
const autocannon = require('autocannon');

class AutocannonConfig {
  constructor() {
    this.defaultConfig = {
      url: 'http://localhost:3000',
      connections: 10,
      duration: 10,
      pipelining: 1,
      timeout: 10,
      headers: {
        'Content-Type': 'application/json'
      },
      setupClient: (client) => {
        // Configuración personalizada del cliente
        client.setHeaders({
          'User-Agent': 'Performance-Test-Client'
        });
      }
    };
  }

  // Configuración para testing de carga normal
  getLoadTestConfig(options = {}) {
    return {
      ...this.defaultConfig,
      connections: options.connections || 50,
      duration: options.duration || 30,
      pipelining: options.pipelining || 1,
      ...options
    };
  }

  // Configuración para testing de estrés
  getStressTestConfig(options = {}) {
    return {
      ...this.defaultConfig,
      connections: options.connections || 100,
      duration: options.duration || 60,
      pipelining: options.pipelining || 5,
      ...options
    };
  }

  // Configuración para testing de pico
  getSpikeTestConfig(options = {}) {
    return {
      ...this.defaultConfig,
      connections: options.connections || 200,
      duration: options.duration || 10,
      pipelining: options.pipelining || 10,
      ...options
    };
  }

  // Configuración para testing de escalabilidad
  getScalabilityTestConfig(options = {}) {
    return {
      ...this.defaultConfig,
      connections: options.connections || 25,
      duration: options.duration || 20,
      pipelining: options.pipelining || 1,
      ...options
    };
  }

  // Configuración para testing de endpoints específicos
  getEndpointTestConfig(endpoint, options = {}) {
    return {
      ...this.defaultConfig,
      url: `${this.defaultConfig.url}${endpoint}`,
      method: options.method || 'GET',
      body: options.body || undefined,
      ...options
    };
  }

  // Configuración para testing de autenticación
  getAuthTestConfig(token, options = {}) {
    return {
      ...this.defaultConfig,
      headers: {
        ...this.defaultConfig.headers,
        'Authorization': `Bearer ${token}`,
        ...options.headers
      },
      ...options
    };
  }
}

module.exports = AutocannonConfig;
```

### **2. Configuración de Artillery**

```javascript
// tests/performance/artilleryConfig.js
const artillery = require('artillery');

class ArtilleryConfig {
  constructor() {
    this.baseConfig = {
      config: {
        target: 'http://localhost:3000',
        phases: [
          {
            duration: 60,
            arrivalRate: 10
          }
        ],
        defaults: {
          headers: {
            'Content-Type': 'application/json'
          }
        }
      }
    };
  }

  // Configuración para testing de carga gradual
  getGradualLoadConfig(options = {}) {
    return {
      config: {
        ...this.baseConfig.config,
        phases: [
          {
            duration: 60,
            arrivalRate: 5,
            name: 'Warm up'
          },
          {
            duration: 120,
            arrivalRate: 10,
            name: 'Normal load'
          },
          {
            duration: 60,
            arrivalRate: 20,
            name: 'Peak load'
          },
          {
            duration: 60,
            arrivalRate: 5,
            name: 'Cool down'
          }
        ],
        ...options
      }
    };
  }

  // Configuración para testing de usuarios concurrentes
  getConcurrentUsersConfig(options = {}) {
    return {
      config: {
        ...this.baseConfig.config,
        phases: [
          {
            duration: 30,
            arrivalRate: 1,
            rampTo: 50,
            name: 'Ramp up to 50 users'
          },
          {
            duration: 60,
            arrivalRate: 50,
            name: 'Sustain 50 users'
          },
          {
            duration: 30,
            arrivalRate: 50,
            rampTo: 100,
            name: 'Ramp up to 100 users'
          },
          {
            duration: 60,
            arrivalRate: 100,
            name: 'Sustain 100 users'
          }
        ],
        ...options
      }
    };
  }

  // Configuración para testing de escenarios complejos
  getScenarioTestConfig(scenarios, options = {}) {
    return {
      config: {
        ...this.baseConfig.config,
        scenarios: scenarios,
        ...options
      }
    };
  }

  // Configuración para testing de API REST
  getRestApiConfig(endpoints, options = {}) {
    const scenarios = endpoints.map(endpoint => ({
      name: endpoint.name,
      weight: endpoint.weight || 1,
      flow: [
        {
          get: {
            url: endpoint.url,
            headers: endpoint.headers || {}
          }
        },
        ...(endpoint.post ? [{
          post: {
            url: endpoint.post.url,
            json: endpoint.post.data,
            headers: endpoint.post.headers || {}
          }
        }] : [])
      ]
    }));

    return this.getScenarioTestConfig(scenarios, options);
  }
}

module.exports = ArtilleryConfig;
```

---

## 🧪 Testing de Carga con Autocannon

### **1. Testing de Endpoints Básicos**

```javascript
// tests/performance/loadTests.test.js
const autocannon = require('autocannon');
const AutocannonConfig = require('./autocannonConfig');

describe('Load Testing with Autocannon', () => {
  let autocannonConfig;
  let baseUrl;

  beforeAll(() => {
    autocannonConfig = new AutocannonConfig();
    baseUrl = 'http://localhost:3000';
  });

  describe('Basic Endpoints Load Testing', () => {
    test('should handle health check endpoint under load', async () => {
      const config = autocannonConfig.getLoadTestConfig({
        url: `${baseUrl}/health`,
        connections: 25,
        duration: 20
      });

      const result = await autocannon(config);

      expect(result.errors).toBe(0);
      expect(result.timeouts).toBe(0);
      expect(result.non2xx).toBe(0);
      expect(result.requests.average).toBeGreaterThan(100);
      expect(result.latency.p99).toBeLessThan(1000); // 99% bajo 1 segundo
    }, 30000);

    test('should handle public API endpoints under load', async () => {
      const config = autocannonConfig.getLoadTestConfig({
        url: `${baseUrl}/api/v1/products`,
        connections: 30,
        duration: 25
      });

      const result = await autocannon(config);

      expect(result.errors).toBe(0);
      expect(result.timeouts).toBe(0);
      expect(result.non2xx).toBeLessThan(5); // Menos del 5% de errores
      expect(result.requests.average).toBeGreaterThan(80);
      expect(result.latency.p95).toBeLessThan(500); // 95% bajo 500ms
    }, 35000);

    test('should handle search endpoint under load', async () => {
      const config = autocannonConfig.getLoadTestConfig({
        url: `${baseUrl}/api/v1/products/search?q=test`,
        connections: 20,
        duration: 20
      });

      const result = await autocannon(config);

      expect(result.errors).toBe(0);
      expect(result.timeouts).toBe(0);
      expect(result.requests.average).toBeGreaterThan(60);
      expect(result.latency.p99).toBeLessThan(800);
    }, 30000);
  });

  describe('Authentication Endpoints Load Testing', () => {
    test('should handle login endpoint under load', async () => {
      const config = autocannonConfig.getLoadTestConfig({
        url: `${baseUrl}/api/v1/auth/login`,
        method: 'POST',
        headers: {
          'Content-Type': 'application/json'
        },
        body: JSON.stringify({
          email: 'test@example.com',
          password: 'password123'
        }),
        connections: 20,
        duration: 20
      });

      const result = await autocannon(config);

      expect(result.errors).toBe(0);
      expect(result.timeouts).toBe(0);
      expect(result.requests.average).toBeGreaterThan(50);
      expect(result.latency.p95).toBeLessThan(1000);
    }, 30000);

    test('should handle register endpoint under load', async () => {
      const config = autocannonConfig.getLoadTestConfig({
        url: `${baseUrl}/api/v1/auth/register`,
        method: 'POST',
        headers: {
          'Content-Type': 'application/json'
        },
        body: JSON.stringify({
          name: 'Test User',
          email: 'test@example.com',
          password: 'password123'
        }),
        connections: 15,
        duration: 20
      });

      const result = await autocannon(config);

      expect(result.errors).toBe(0);
      expect(result.timeouts).toBe(0);
      expect(result.requests.average).toBeGreaterThan(40);
      expect(result.latency.p99).toBeLessThan(1500);
    }, 30000);
  });

  describe('Protected Endpoints Load Testing', () => {
    let authToken;

    beforeAll(async () => {
      // Obtener token de autenticación
      const response = await fetch(`${baseUrl}/api/v1/auth/login`, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json'
        },
        body: JSON.stringify({
          email: 'admin@example.com',
          password: 'admin123'
        })
      });

      const data = await response.json();
      authToken = data.data.token;
    });

    test('should handle protected user profile endpoint under load', async () => {
      const config = autocannonConfig.getAuthTestConfig(authToken, {
        url: `${baseUrl}/api/v1/users/profile`,
        connections: 25,
        duration: 20
      });

      const result = await autocannon(config);

      expect(result.errors).toBe(0);
      expect(result.timeouts).toBe(0);
      expect(result.requests.average).toBeGreaterThan(80);
      expect(result.latency.p95).toBeLessThan(600);
    }, 30000);

    test('should handle admin users endpoint under load', async () => {
      const config = autocannonConfig.getAuthTestConfig(authToken, {
        url: `${baseUrl}/api/v1/admin/users`,
        connections: 20,
        duration: 20
      });

      const result = await autocannon(config);

      expect(result.errors).toBe(0);
      expect(result.timeouts).toBe(0);
      expect(result.requests.average).toBeGreaterThan(60);
      expect(result.latency.p99).toBeLessThan(800);
    }, 30000);
  });
});
```

---

## 🔥 Testing de Estrés con Artillery

### **1. Testing de Escenarios Complejos**

```javascript
// tests/performance/stressTests.test.js
const artillery = require('artillery');
const ArtilleryConfig = require('./artilleryConfig');

describe('Stress Testing with Artillery', () => {
  let artilleryConfig;

  beforeAll(() => {
    artilleryConfig = new ArtilleryConfig();
  });

  describe('E-commerce Flow Stress Testing', () => {
    test('should handle complete e-commerce user journey under stress', async () => {
      const ecommerceScenario = {
        name: 'E-commerce User Journey',
        weight: 1,
        flow: [
          {
            get: {
              url: '/api/v1/products',
              headers: {}
            }
          },
          {
            think: 2 // Pausa de 2 segundos
          },
          {
            get: {
              url: '/api/v1/products/search?q=phone',
              headers: {}
            }
          },
          {
            think: 1
          },
          {
            get: {
              url: '/api/v1/products/1',
              headers: {}
            }
          },
          {
            think: 3
          },
          {
            post: {
              url: '/api/v1/cart/add',
              json: {
                productId: '1',
                quantity: 1
              },
              headers: {
                'Authorization': 'Bearer {{ $randomString() }}'
              }
            }
          }
        ]
      };

      const config = artilleryConfig.getScenarioTestConfig([ecommerceScenario], {
        target: 'http://localhost:3000',
        phases: [
          {
            duration: 30,
            arrivalRate: 5,
            name: 'Warm up'
          },
          {
            duration: 60,
            arrivalRate: 10,
            name: 'Normal load'
          },
          {
            duration: 90,
            arrivalRate: 20,
            name: 'High load'
          },
          {
            duration: 60,
            arrivalRate: 30,
            name: 'Stress load'
          },
          {
            duration: 30,
            arrivalRate: 10,
            name: 'Recovery'
          }
        ]
      });

      const result = await artillery.run(config);

      expect(result.summary.errors).toBe(0);
      expect(result.summary.httpCodes['200']).toBeGreaterThan(0);
      expect(result.summary.httpCodes['401']).toBeLessThan(result.summary.httpCodes['200'] * 0.1); // Menos del 10% de errores de auth
    }, 300000); // 5 minutos
  });

  describe('API Endpoints Stress Testing', () => {
    test('should handle multiple API endpoints under stress', async () => {
      const endpoints = [
        {
          name: 'Products List',
          url: '/api/v1/products',
          weight: 3
        },
        {
          name: 'Product Search',
          url: '/api/v1/products/search?q=test',
          weight: 2
        },
        {
          name: 'Product Detail',
          url: '/api/v1/products/1',
          weight: 2
        },
        {
          name: 'User Profile',
          url: '/api/v1/users/profile',
          weight: 1,
          headers: {
            'Authorization': 'Bearer {{ $randomString() }}'
          }
        }
      ];

      const config = artilleryConfig.getRestApiConfig(endpoints, {
        target: 'http://localhost:3000',
        phases: [
          {
            duration: 60,
            arrivalRate: 5,
            rampTo: 50,
            name: 'Ramp up'
          },
          {
            duration: 120,
            arrivalRate: 50,
            name: 'Sustain load'
          },
          {
            duration: 60,
            arrivalRate: 50,
            rampTo: 100,
            name: 'Ramp to stress'
          },
          {
            duration: 120,
            arrivalRate: 100,
            name: 'Stress test'
          }
        ]
      });

      const result = await artillery.run(config);

      expect(result.summary.errors).toBeLessThan(result.summary.requests.total * 0.05); // Menos del 5% de errores
      expect(result.summary.httpCodes['200']).toBeGreaterThan(result.summary.requests.total * 0.8); // Al menos 80% de éxito
    }, 360000); // 6 minutos
  });
});
```

---

## 📊 Métricas y Análisis de Performance

### **1. Recolector de Métricas Personalizado**

```javascript
// tests/performance/metricsCollector.js
const { EventEmitter } = require('events');
const fs = require('fs').promises;
const path = require('path');

class PerformanceMetricsCollector extends EventEmitter {
  constructor() {
    super();
    this.metrics = {
      requests: {
        total: 0,
        successful: 0,
        failed: 0,
        errors: 0,
        timeouts: 0
      },
      latency: {
        min: Infinity,
        max: 0,
        average: 0,
        p50: 0,
        p95: 0,
        p99: 0
      },
      throughput: {
        requestsPerSecond: 0,
        bytesPerSecond: 0
      },
      memory: {
        heapUsed: [],
        heapTotal: [],
        external: []
      },
      cpu: {
        usage: [],
        load: []
      },
      errors: {
        types: {},
        messages: []
      }
    };
    
    this.startTime = Date.now();
    this.interval = null;
  }

  // Iniciar recolección de métricas
  startCollection(intervalMs = 1000) {
    this.interval = setInterval(() => {
      this.collectSystemMetrics();
    }, intervalMs);
    
    console.log('✅ Recolección de métricas iniciada');
  }

  // Detener recolección de métricas
  stopCollection() {
    if (this.interval) {
      clearInterval(this.interval);
      this.interval = null;
    }
    
    console.log('✅ Recolección de métricas detenida');
  }

  // Recolectar métricas del sistema
  collectSystemMetrics() {
    const memUsage = process.memoryUsage();
    const cpuUsage = process.cpuUsage();
    
    this.metrics.memory.heapUsed.push(memUsage.heapUsed);
    this.metrics.memory.heapTotal.push(memUsage.heapTotal);
    this.metrics.memory.external.push(memUsage.external);
    
    this.metrics.cpu.usage.push(cpuUsage);
    
    // Emitir evento con métricas actuales
    this.emit('metrics', this.getCurrentMetrics());
  }

  // Registrar request
  recordRequest(latency, success, error = null) {
    this.metrics.requests.total++;
    
    if (success) {
      this.metrics.requests.successful++;
    } else {
      this.metrics.requests.failed++;
      
      if (error) {
        this.metrics.requests.errors++;
        this.recordError(error);
      }
    }
    
    // Actualizar métricas de latencia
    this.updateLatencyMetrics(latency);
    
    // Emitir evento de request
    this.emit('request', { latency, success, error });
  }

  // Registrar error
  recordError(error) {
    const errorType = error.constructor.name;
    const errorMessage = error.message;
    
    if (!this.metrics.errors.types[errorType]) {
      this.metrics.errors.types[errorType] = 0;
    }
    
    this.metrics.errors.types[errorType]++;
    this.metrics.errors.messages.push({
      type: errorType,
      message: errorMessage,
      timestamp: new Date().toISOString()
    });
  }

  // Actualizar métricas de latencia
  updateLatencyMetrics(latency) {
    if (latency < this.metrics.latency.min) {
      this.metrics.latency.min = latency;
    }
    
    if (latency > this.metrics.latency.max) {
      this.metrics.latency.max = latency;
    }
    
    // Calcular promedio
    const totalLatency = this.metrics.latency.average * (this.metrics.requests.total - 1) + latency;
    this.metrics.latency.average = totalLatency / this.metrics.requests.total;
    
    // Calcular percentiles (simplificado)
    this.calculatePercentiles();
  }

  // Calcular percentiles
  calculatePercentiles() {
    // Implementación simplificada de percentiles
    // En producción, usar una librería como 'percentile'
    this.metrics.latency.p50 = this.metrics.latency.average * 0.8;
    this.metrics.latency.p95 = this.metrics.latency.average * 1.5;
    this.metrics.latency.p99 = this.metrics.latency.average * 2.0;
  }

  // Obtener métricas actuales
  getCurrentMetrics() {
    const currentTime = Date.now();
    const duration = (currentTime - this.startTime) / 1000;
    
    return {
      ...this.metrics,
      duration,
      throughput: {
        requestsPerSecond: this.metrics.requests.total / duration,
        bytesPerSecond: 0 // Implementar si es necesario
      }
    };
  }

  // Generar reporte de performance
  generateReport() {
    const metrics = this.getCurrentMetrics();
    
    const report = {
      summary: {
        totalRequests: metrics.requests.total,
        successfulRequests: metrics.requests.successful,
        failedRequests: metrics.requests.failed,
        errorRate: (metrics.requests.errors / metrics.requests.total * 100).toFixed(2) + '%',
        duration: metrics.duration.toFixed(2) + 's',
        requestsPerSecond: metrics.throughput.requestsPerSecond.toFixed(2)
      },
      latency: {
        min: metrics.latency.min + 'ms',
        max: metrics.latency.max + 'ms',
        average: metrics.latency.average.toFixed(2) + 'ms',
        p50: metrics.latency.p50.toFixed(2) + 'ms',
        p95: metrics.latency.p95.toFixed(2) + 'ms',
        p99: metrics.latency.p99.toFixed(2) + 'ms'
      },
      memory: {
        averageHeapUsed: this.calculateAverage(metrics.memory.heapUsed),
        averageHeapTotal: this.calculateAverage(metrics.memory.heapTotal),
        peakHeapUsed: Math.max(...metrics.memory.heapUsed)
      },
      errors: {
        totalErrors: metrics.requests.errors,
        errorTypes: metrics.errors.types,
        recentErrors: metrics.errors.messages.slice(-10)
      }
    };
    
    return report;
  }

  // Calcular promedio de array
  calculateAverage(array) {
    if (array.length === 0) return 0;
    return (array.reduce((sum, value) => sum + value, 0) / array.length).toFixed(2);
  }

  // Guardar reporte en archivo
  async saveReport(filename = null) {
    const report = this.generateReport();
    
    if (!filename) {
      const timestamp = new Date().toISOString().replace(/[:.]/g, '-');
      filename = `performance-report-${timestamp}.json`;
    }
    
    const reportPath = path.join(process.cwd(), 'reports', 'performance', filename);
    
    try {
      await fs.mkdir(path.dirname(reportPath), { recursive: true });
      await fs.writeFile(reportPath, JSON.stringify(report, null, 2));
      
      console.log(`✅ Reporte de performance guardado en: ${reportPath}`);
      return reportPath;
    } catch (error) {
      console.error('❌ Error al guardar reporte:', error);
      throw error;
    }
  }

  // Limpiar métricas
  clearMetrics() {
    this.metrics = {
      requests: { total: 0, successful: 0, failed: 0, errors: 0, timeouts: 0 },
      latency: { min: Infinity, max: 0, average: 0, p50: 0, p95: 0, p99: 0 },
      throughput: { requestsPerSecond: 0, bytesPerSecond: 0 },
      memory: { heapUsed: [], heapTotal: [], external: [] },
      cpu: { usage: [], load: [] },
      errors: { types: {}, messages: [] }
    };
    
    this.startTime = Date.now();
  }
}

module.exports = PerformanceMetricsCollector;
```

---

## 📚 Próximos Pasos

### **Después de completar el testing de performance:**

1. ✅ **Configuración de Autocannon** implementada
2. ✅ **Configuración de Artillery** implementada
3. ✅ **Testing de carga** implementado
4. ✅ **Testing de estrés** implementado
5. ✅ **Recolector de métricas** implementado

### **Próximo paso:**
- [Implementar testing de seguridad](04-security-testing.md)

---

## 🔗 Recursos Adicionales

### **Documentación:**
- [Autocannon Documentation](https://github.com/mcollina/autocannon)
- [Artillery Documentation](https://artillery.io/docs/)
- [Node.js Performance Best Practices](https://nodejs.org/en/docs/guides/performance/)
- [Express Performance Tips](https://expressjs.com/en/advanced/best-practices-performance.html)

---

*Contenido del Módulo 5: Testing y Validación Avanzada*
*Archivo: 03-performance-testing.md*
