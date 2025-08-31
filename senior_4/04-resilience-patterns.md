# 🛡️ Patrones de Resiliencia Avanzados

## 🎯 Objetivo

Implementar patrones de resiliencia extremos incluyendo Chaos Engineering, tolerancia a fallos, degradación elegante y mecanismos de recuperación automática para sistemas críticos.

---

## 🔍 ¿Qué son los Patrones de Resiliencia?

### **Definición**

Los Patrones de Resiliencia son estrategias de diseño que permiten a los sistemas mantener su funcionalidad y performance incluso cuando ocurren fallos, ataques o condiciones adversas.

### **Objetivos de Resiliencia Críticos**

| Patrón | Objetivo Básico | Objetivo Avanzado | Objetivo Extremo |
|--------|-----------------|-------------------|------------------|
| **Fault Tolerance** | 99% uptime | 99.9% uptime | 99.99% uptime |
| **Recovery Time** | <5 minutos | <1 minuto | <100ms |
| **Graceful Degradation** | Funcionalidad básica | Funcionalidad core | Funcionalidad crítica |
| **Chaos Engineering** | Simulación básica | Simulación realista | Simulación extrema |

---

## 🏗️ Estrategias de Resiliencia

### **1. Chaos Engineering Avanzado**

```typescript
// Advanced Chaos Engineering Engine
class AdvancedChaosEngineeringEngine {
  private chaosScenarios: Map<string, ChaosScenario> = new Map();
  private safetyNet: SafetyNet;
  private monitoring: ChaosMonitoring;
  private rollback: RollbackManager;

  constructor() {
    this.safetyNet = new SafetyNet();
    this.monitoring = new ChaosMonitoring();
    this.rollback = new RollbackManager();
    this.initializeChaosScenarios();
  }

  private initializeChaosScenarios(): void {
    // Network Chaos Scenarios
    this.chaosScenarios.set('network-latency', {
      name: 'Network Latency Chaos',
      type: 'network',
      severity: 'medium',
      probability: 0.3,
      duration: 300000, // 5 minutes
      implementation: () => this.injectNetworkLatency(),
      rollback: () => this.rollbackNetworkLatency(),
      safetyThresholds: {
        errorRate: 0.1,
        responseTime: 5000,
        cpuUsage: 0.9
      }
    });

    // Service Failure Scenarios
    this.chaosScenarios.set('service-failure', {
      name: 'Service Failure Chaos',
      type: 'service',
      severity: 'high',
      probability: 0.2,
      duration: 180000, // 3 minutes
      implementation: () => this.injectServiceFailure(),
      rollback: () => this.rollbackServiceFailure(),
      safetyThresholds: {
        errorRate: 0.2,
        responseTime: 10000,
        cpuUsage: 0.95
      }
    });

    // Database Chaos Scenarios
    this.chaosScenarios.set('database-chaos', {
      name: 'Database Chaos',
      type: 'database',
      severity: 'critical',
      probability: 0.1,
      duration: 120000, // 2 minutes
      implementation: () => this.injectDatabaseChaos(),
      rollback: () => this.rollbackDatabaseChaos(),
      safetyThresholds: {
        errorRate: 0.3,
        responseTime: 15000,
        cpuUsage: 0.98
      }
    });

    // Memory Chaos Scenarios
    this.chaosScenarios.set('memory-chaos', {
      name: 'Memory Chaos',
      type: 'memory',
      severity: 'high',
      probability: 0.25,
      duration: 240000, // 4 minutes
      implementation: () => this.injectMemoryChaos(),
      rollback: () => this.rollbackMemoryChaos(),
      safetyThresholds: {
        errorRate: 0.15,
        responseTime: 8000,
        memoryUsage: 0.95
      }
    });
  }

  async startChaosEngineering(): Promise<void> {
    console.log('🚀 Starting Advanced Chaos Engineering...');
    
    // Start continuous chaos injection
    setInterval(async () => {
      await this.injectRandomChaos();
    }, 60000); // Every minute
    
    // Start monitoring
    await this.monitoring.startMonitoring();
    
    // Start safety net
    await this.safetyNet.activate();
  }

  private async injectRandomChaos(): Promise<void> {
    const random = Math.random();
    let cumulativeProbability = 0;
    
    for (const scenario of this.chaosScenarios.values()) {
      cumulativeProbability += scenario.probability;
      
      if (random <= cumulativeProbability) {
        await this.executeChaosScenario(scenario);
        break;
      }
    }
  }

  private async executeChaosScenario(scenario: ChaosScenario): Promise<void> {
    try {
      console.log(`🔥 Executing chaos scenario: ${scenario.name}`);
      
      // Check if system is healthy enough for chaos
      const systemHealth = await this.monitoring.getSystemHealth();
      if (!this.canInjectChaos(systemHealth, scenario)) {
        console.log(`⚠️ Skipping ${scenario.name} - system not healthy enough`);
        return;
      }
      
      // Take snapshot for rollback
      const snapshot = await this.rollback.createSnapshot();
      
      // Execute chaos
      await scenario.implementation();
      
      // Monitor during chaos
      const chaosResult = await this.monitorDuringChaos(scenario);
      
      // Check if rollback is needed
      if (this.shouldRollback(chaosResult, scenario)) {
        console.log(`🔄 Rolling back chaos scenario: ${scenario.name}`);
        await this.rollback.rollbackToSnapshot(snapshot);
        await scenario.rollback();
      } else {
        console.log(`✅ Chaos scenario ${scenario.name} completed successfully`);
      }
      
      // Wait for scenario duration
      await this.sleep(scenario.duration);
      
    } catch (error) {
      console.error(`💥 Chaos scenario ${scenario.name} failed:`, error);
      // Emergency rollback
      await this.emergencyRollback();
    }
  }

  private canInjectChaos(health: SystemHealth, scenario: ChaosScenario): boolean {
    return health.errorRate < scenario.safetyThresholds.errorRate &&
           health.responseTime < scenario.safetyThresholds.responseTime &&
           health.cpuUsage < scenario.safetyThresholds.cpuUsage;
  }

  private shouldRollback(chaosResult: ChaosResult, scenario: ChaosScenario): boolean {
    return chaosResult.errorRate > scenario.safetyThresholds.errorRate ||
           chaosResult.responseTime > scenario.safetyThresholds.responseTime ||
           chaosResult.cpuUsage > scenario.safetyThresholds.cpuUsage;
  }

  private async monitorDuringChaos(scenario: ChaosScenario): Promise<ChaosResult> {
    const startTime = Date.now();
    const measurements: SystemHealth[] = [];
    
    // Monitor every 10 seconds during chaos
    const interval = setInterval(async () => {
      const health = await this.monitoring.getSystemHealth();
      measurements.push(health);
      
      if (Date.now() - startTime >= scenario.duration) {
        clearInterval(interval);
      }
    }, 10000);
    
    // Wait for chaos to complete
    await this.sleep(scenario.duration);
    
    // Calculate average metrics
    return this.calculateAverageMetrics(measurements);
  }

  private calculateAverageMetrics(measurements: SystemHealth[]): ChaosResult {
    const total = measurements.reduce((acc, curr) => ({
      errorRate: acc.errorRate + curr.errorRate,
      responseTime: acc.responseTime + curr.responseTime,
      cpuUsage: acc.cpuUsage + curr.cpuUsage,
      memoryUsage: acc.memoryUsage + curr.memoryUsage
    }), { errorRate: 0, responseTime: 0, cpuUsage: 0, memoryUsage: 0 });
    
    const count = measurements.length;
    
    return {
      errorRate: total.errorRate / count,
      responseTime: total.responseTime / count,
      cpuUsage: total.cpuUsage / count,
      memoryUsage: total.memoryUsage / count
    };
  }

  private async emergencyRollback(): Promise<void> {
    console.log('🚨 Emergency rollback initiated');
    await this.rollback.emergencyRollback();
  }

  // Chaos injection implementations
  private async injectNetworkLatency(): Promise<void> {
    console.log('🌐 Injecting network latency chaos...');
    // Implementation for network latency injection
  }

  private async injectServiceFailure(): Promise<void> {
    console.log('💥 Injecting service failure chaos...');
    // Implementation for service failure injection
  }

  private async injectDatabaseChaos(): Promise<void> {
    console.log('🗄️ Injecting database chaos...');
    // Implementation for database chaos injection
  }

  private async injectMemoryChaos(): Promise<void> {
    console.log('🧠 Injecting memory chaos...');
    // Implementation for memory chaos injection
  }

  // Rollback implementations
  private async rollbackNetworkLatency(): Promise<void> {
    console.log('🔄 Rolling back network latency chaos...');
  }

  private async rollbackServiceFailure(): Promise<void> {
    console.log('🔄 Rolling back service failure chaos...');
  }

  private async rollbackDatabaseChaos(): Promise<void> {
    console.log('🔄 Rolling back database chaos...');
  }

  private async rollbackMemoryChaos(): Promise<void> {
    console.log('🔄 Rolling back memory chaos...');
  }

  private async sleep(ms: number): Promise<void> {
    return new Promise(resolve => setTimeout(resolve, ms));
  }
}

interface ChaosScenario {
  name: string;
  type: string;
  severity: 'low' | 'medium' | 'high' | 'critical';
  probability: number;
  duration: number;
  implementation: () => Promise<void>;
  rollback: () => Promise<void>;
  safetyThresholds: SafetyThresholds;
}

interface SafetyThresholds {
  errorRate: number;
  responseTime: number;
  cpuUsage: number;
  memoryUsage?: number;
}

interface SystemHealth {
  errorRate: number;
  responseTime: number;
  cpuUsage: number;
  memoryUsage: number;
}

interface ChaosResult {
  errorRate: number;
  responseTime: number;
  cpuUsage: number;
  memoryUsage: number;
}
```

### **2. Circuit Breaker Avanzado**

```typescript
// Advanced Circuit Breaker
class AdvancedCircuitBreaker {
  private state: CircuitState = 'CLOSED';
  private failureCount: number = 0;
  private successCount: number = 0;
  private lastFailureTime: number = 0;
  private nextAttemptTime: number = 0;
  
  private config: CircuitBreakerConfig;
  private metrics: CircuitBreakerMetrics;
  private healthChecker: HealthChecker;

  constructor(config: CircuitBreakerConfig) {
    this.config = config;
    this.metrics = new CircuitBreakerMetrics();
    this.healthChecker = new HealthChecker();
  }

  async execute<T>(operation: () => Promise<T>): Promise<T> {
    if (!this.canExecute()) {
      throw new CircuitBreakerOpenError('Circuit breaker is OPEN');
    }

    try {
      const result = await operation();
      this.onSuccess();
      return result;
    } catch (error) {
      this.onFailure(error);
      throw error;
    }
  }

  private canExecute(): boolean {
    switch (this.state) {
      case 'CLOSED':
        return true;
      
      case 'OPEN':
        if (Date.now() >= this.nextAttemptTime) {
          this.transitionToHalfOpen();
          return true;
        }
        return false;
      
      case 'HALF_OPEN':
        return true;
      
      default:
        return false;
    }
  }

  private onSuccess(): void {
    this.successCount++;
    this.failureCount = 0;
    
    if (this.state === 'HALF_OPEN') {
      this.transitionToClosed();
    }
    
    this.metrics.recordSuccess();
  }

  private onFailure(error: any): void {
    this.failureCount++;
    this.lastFailureTime = Date.now();
    
    if (this.shouldOpenCircuit()) {
      this.transitionToOpen();
    }
    
    this.metrics.recordFailure(error);
  }

  private shouldOpenCircuit(): boolean {
    const failureRate = this.failureCount / (this.failureCount + this.successCount);
    const timeSinceLastFailure = Date.now() - this.lastFailureTime;
    
    return failureRate >= this.config.failureThreshold &&
           timeSinceLastFailure >= this.config.minimumRequestCount;
  }

  private transitionToOpen(): void {
    this.state = 'OPEN';
    this.nextAttemptTime = Date.now() + this.config.timeout;
    
    console.log(`🔴 Circuit breaker opened. Next attempt at: ${new Date(this.nextAttemptTime)}`);
    
    this.metrics.recordStateChange('OPEN');
  }

  private transitionToHalfOpen(): void {
    this.state = 'HALF_OPEN';
    console.log('🟡 Circuit breaker half-open. Testing service health...');
    
    this.metrics.recordStateChange('HALF_OPEN');
  }

  private transitionToClosed(): void {
    this.state = 'CLOSED';
    this.failureCount = 0;
    this.successCount = 0;
    
    console.log('🟢 Circuit breaker closed. Service is healthy again.');
    
    this.metrics.recordStateChange('CLOSED');
  }

  async getHealth(): Promise<CircuitBreakerHealth> {
    const serviceHealth = await this.healthChecker.checkServiceHealth();
    
    return {
      state: this.state,
      failureCount: this.failureCount,
      successCount: this.successCount,
      failureRate: this.failureCount / (this.failureCount + this.successCount),
      lastFailureTime: this.lastFailureTime,
      nextAttemptTime: this.nextAttemptTime,
      serviceHealth,
      metrics: this.metrics.getMetrics()
    };
  }

  async forceOpen(): Promise<void> {
    this.transitionToOpen();
    console.log('🔴 Circuit breaker forced open manually');
  }

  async forceClose(): Promise<void> {
    this.transitionToClosed();
    console.log('🟢 Circuit breaker forced closed manually');
  }

  async reset(): Promise<void> {
    this.failureCount = 0;
    this.successCount = 0;
    this.lastFailureTime = 0;
    this.nextAttemptTime = 0;
    this.transitionToClosed();
    
    console.log('🔄 Circuit breaker reset');
  }
}

type CircuitState = 'CLOSED' | 'OPEN' | 'HALF_OPEN';

interface CircuitBreakerConfig {
  failureThreshold: number;      // 0.5 = 50% failure rate
  timeout: number;               // 60000ms = 1 minute
  minimumRequestCount: number;   // Minimum requests before opening
  healthCheckInterval: number;   // Health check frequency
}

interface CircuitBreakerHealth {
  state: CircuitState;
  failureCount: number;
  successCount: number;
  failureRate: number;
  lastFailureTime: number;
  nextAttemptTime: number;
  serviceHealth: ServiceHealth;
  metrics: CircuitBreakerMetricsData;
}

interface ServiceHealth {
  status: 'healthy' | 'unhealthy' | 'degraded';
  responseTime: number;
  errorRate: number;
  timestamp: Date;
}

class CircuitBreakerOpenError extends Error {
  constructor(message: string) {
    super(message);
    this.name = 'CircuitBreakerOpenError';
  }
}
```

---

## 🔄 Graceful Degradation

### **Graceful Degradation Manager**

```typescript
// Graceful Degradation Manager
class GracefulDegradationManager {
  private degradationLevels: Map<string, DegradationLevel> = new Map();
  private currentLevel: string = 'full';
  private healthMonitor: HealthMonitor;
  private featureManager: FeatureManager;

  constructor() {
    this.healthMonitor = new HealthMonitor();
    this.featureManager = new FeatureManager();
    this.initializeDegradationLevels();
  }

  private initializeDegradationLevels(): void {
    // Full Functionality Level
    this.degradationLevels.set('full', {
      id: 'full',
      name: 'Full Functionality',
      priority: 1,
      features: ['all'],
      performance: 100,
      userExperience: 'excellent'
    });

    // Core Functionality Level
    this.degradationLevels.set('core', {
      id: 'core',
      name: 'Core Functionality',
      priority: 2,
      features: ['authentication', 'basic-crud', 'essential-apis'],
      performance: 80,
      userExperience: 'good'
    });

    // Essential Functionality Level
    this.degradationLevels.set('essential', {
      id: 'essential',
      name: 'Essential Functionality',
      priority: 3,
      features: ['authentication', 'read-only'],
      performance: 60,
      userExperience: 'basic'
    });

    // Emergency Functionality Level
    this.degradationLevels.set('emergency', {
      id: 'emergency',
      name: 'Emergency Functionality',
      priority: 4,
      features: ['authentication', 'status-check'],
      performance: 40,
      userExperience: 'minimal'
    });
  }

  async startDegradationMonitoring(): Promise<void> {
    console.log('🔄 Starting graceful degradation monitoring...');
    
    setInterval(async () => {
      await this.evaluateDegradationLevel();
    }, 30000); // Check every 30 seconds
  }

  private async evaluateDegradationLevel(): Promise<void> {
    const systemHealth = await this.healthMonitor.getSystemHealth();
    const recommendedLevel = this.determineDegradationLevel(systemHealth);
    
    if (recommendedLevel !== this.currentLevel) {
      await this.transitionToLevel(recommendedLevel);
    }
  }

  private determineDegradationLevel(health: SystemHealth): string {
    if (health.errorRate > 0.3 || health.responseTime > 10000) {
      return 'emergency';
    } else if (health.errorRate > 0.2 || health.responseTime > 5000) {
      return 'essential';
    } else if (health.errorRate > 0.1 || health.responseTime > 2000) {
      return 'core';
    } else {
      return 'full';
    }
  }

  private async transitionToLevel(levelId: string): Promise<void> {
    const newLevel = this.degradationLevels.get(levelId);
    const currentLevel = this.degradationLevels.get(this.currentLevel);
    
    if (!newLevel || !currentLevel) {
      throw new Error('Invalid degradation level');
    }
    
    console.log(`🔄 Transitioning from ${currentLevel.name} to ${newLevel.name}`);
    
    // Disable non-essential features
    await this.disableFeatures(currentLevel.features, newLevel.features);
    
    // Update current level
    this.currentLevel = levelId;
    
    // Notify stakeholders
    await this.notifyDegradationChange(currentLevel, newLevel);
    
    console.log(`✅ Successfully transitioned to ${newLevel.name}`);
  }

  private async disableFeatures(currentFeatures: string[], newFeatures: string[]): Promise<void> {
    const featuresToDisable = currentFeatures.filter(f => !newFeatures.includes(f));
    
    for (const feature of featuresToDisable) {
      await this.featureManager.disableFeature(feature);
      console.log(`🔴 Disabled feature: ${feature}`);
    }
  }

  private async notifyDegradationChange(oldLevel: DegradationLevel, newLevel: DegradationLevel): Promise<void> {
    // Implementation for notification
    console.log(`📢 Degradation level changed: ${oldLevel.name} → ${newLevel.name}`);
  }

  async getCurrentLevel(): Promise<DegradationLevel> {
    return this.degradationLevels.get(this.currentLevel)!;
  }

  async getDegradationStatus(): Promise<DegradationStatus> {
    const currentLevel = await this.getCurrentLevel();
    const systemHealth = await this.healthMonitor.getSystemHealth();
    
    return {
      currentLevel,
      systemHealth,
      availableFeatures: currentLevel.features,
      performance: currentLevel.performance,
      userExperience: currentLevel.userExperience,
      timestamp: new Date()
    };
  }
}

interface DegradationLevel {
  id: string;
  name: string;
  priority: number;
  features: string[];
  performance: number;
  userExperience: string;
}

interface DegradationStatus {
  currentLevel: DegradationLevel;
  systemHealth: SystemHealth;
  availableFeatures: string[];
  performance: number;
  userExperience: string;
  timestamp: Date;
}
```

---

## 🔗 Próximos Pasos

### **Después de dominar Resilience Patterns:**
- [Security Architecture](05-security-architecture.md)
- [Crisis Monitoring](06-monitoring-crisis.md)

---

*Contenido del Módulo 10: Arquitectura de Sistemas Críticos*  
*Archivo: 04-resilience-patterns.md*
