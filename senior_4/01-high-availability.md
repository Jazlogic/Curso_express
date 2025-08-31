# 🚀 Sistemas de Alta Disponibilidad

## 🎯 Objetivo

Implementar sistemas con 99.99% de uptime usando estrategias de alta disponibilidad, multi-region deployment y arquitecturas sin puntos únicos de fallo.

---

## 🔍 ¿Qué es Alta Disponibilidad?

### **Definición**

Alta Disponibilidad (HA) es la capacidad de un sistema para mantener operaciones continuas durante períodos prolongados, minimizando el tiempo de inactividad no planificado.

### **Objetivos de Disponibilidad**

| Nivel | Uptime | Downtime/Year | Clasificación |
|-------|---------|----------------|---------------|
| **99%** | 8.76h | 3.65 días | Básico |
| **99.9%** | 8.76h | 8.76 horas | Bueno |
| **99.99%** | 52.56 min | 52.56 minutos | Excelente |
| **99.999%** | 5.26 min | 5.26 minutos | Crítico |

---

## 🏗️ Estrategias de Alta Disponibilidad

### **1. Multi-Region Deployment**

```typescript
// Multi-Region Load Balancer
class MultiRegionLoadBalancer {
  private regions: Map<string, RegionHealth> = new Map();
  private healthChecker: HealthChecker;
  private trafficRouter: TrafficRouter;

  constructor() {
    this.healthChecker = new HealthChecker();
    this.trafficRouter = new TrafficRouter();
    this.initializeRegions();
  }

  private initializeRegions(): void {
    // Primary Region (US East)
    this.regions.set('us-east-1', {
      id: 'us-east-1',
      endpoint: 'https://api-us-east.example.com',
      health: 'healthy',
      latency: 0,
      capacity: 100,
      isPrimary: true
    });

    // Secondary Region (US West)
    this.regions.set('us-west-2', {
      id: 'us-west-2',
      endpoint: 'https://api-us-west.example.com',
      health: 'healthy',
      latency: 0,
      capacity: 100,
      isPrimary: false
    });

    // Failover Region (Europe)
    this.regions.set('eu-west-1', {
      id: 'eu-west-1',
      endpoint: 'https://api-eu-west.example.com',
      health: 'healthy',
      latency: 0,
      capacity: 80,
      isPrimary: false
    });
  }

  async routeRequest(request: Request): Promise<Response> {
    // Check health of all regions
    await this.checkAllRegionsHealth();

    // Select best region based on health, latency, and capacity
    const selectedRegion = this.selectOptimalRegion();
    
    if (!selectedRegion) {
      throw new Error('No healthy regions available');
    }

    // Route request to selected region
    return this.trafficRouter.routeToRegion(request, selectedRegion);
  }

  private async checkAllRegionsHealth(): Promise<void> {
    const healthChecks = Array.from(this.regions.values()).map(async (region) => {
      try {
        const health = await this.healthChecker.checkRegion(region.endpoint);
        region.health = health.status;
        region.latency = health.latency;
        region.capacity = health.capacity;
      } catch (error) {
        region.health = 'unhealthy';
        region.latency = Infinity;
        region.capacity = 0;
      }
    });

    await Promise.all(healthChecks);
  }

  private selectOptimalRegion(): RegionHealth | null {
    const healthyRegions = Array.from(this.regions.values())
      .filter(region => region.health === 'healthy' && region.capacity > 0)
      .sort((a, b) => {
        // Prioritize primary region if healthy
        if (a.isPrimary && a.health === 'healthy') return -1;
        if (b.isPrimary && b.health === 'healthy') return 1;
        
        // Then sort by latency and capacity
        const aScore = (1 / a.latency) * a.capacity;
        const bScore = (1 / b.latency) * b.capacity;
        return bScore - aScore;
      });

    return healthyRegions[0] || null;
  }
}

interface RegionHealth {
  id: string;
  endpoint: string;
  health: 'healthy' | 'unhealthy' | 'degraded';
  latency: number;
  capacity: number;
  isPrimary: boolean;
}
```

### **2. Active-Active Architecture**

```typescript
// Active-Active Service Cluster
class ActiveActiveServiceCluster {
  private services: Map<string, ServiceInstance> = new Map();
  private loadBalancer: LoadBalancer;
  private healthMonitor: HealthMonitor;

  constructor() {
    this.loadBalancer = new LoadBalancer();
    this.healthMonitor = new HealthMonitor();
    this.initializeServices();
  }

  private initializeServices(): void {
    // Service instances across multiple regions
    this.services.set('service-1-us-east', {
      id: 'service-1-us-east',
      region: 'us-east-1',
      endpoint: 'https://service-1-us-east.example.com',
      health: 'healthy',
      load: 0,
      capacity: 1000
    });

    this.services.set('service-1-us-west', {
      id: 'service-1-us-west',
      region: 'us-west-2',
      endpoint: 'https://service-1-us-west.example.com',
      health: 'healthy',
      load: 0,
      capacity: 1000
    });

    this.services.set('service-1-eu-west', {
      id: 'service-1-eu-west',
      region: 'eu-west-1',
      endpoint: 'https://service-1-eu-west.example.com',
      health: 'healthy',
      load: 0,
      capacity: 800
    });
  }

  async handleRequest(request: Request): Promise<Response> {
    // Get healthy services
    const healthyServices = this.getHealthyServices();
    
    if (healthyServices.length === 0) {
      throw new Error('No healthy services available');
    }

    // Select service using load balancing algorithm
    const selectedService = this.loadBalancer.selectService(healthyServices);
    
    // Route request to selected service
    return this.routeToService(request, selectedService);
  }

  private getHealthyServices(): ServiceInstance[] {
    return Array.from(this.services.values())
      .filter(service => service.health === 'healthy' && service.load < service.capacity);
  }

  private async routeToService(request: Request, service: ServiceInstance): Promise<Response> {
    try {
      // Update service load
      service.load++;
      
      // Make request to service
      const response = await fetch(service.endpoint, {
        method: request.method,
        headers: request.headers,
        body: request.body
      });

      return response;
    } finally {
      // Decrease service load
      service.load--;
    }
  }

  async startHealthMonitoring(): Promise<void> {
    setInterval(async () => {
      await this.monitorAllServices();
    }, 30000); // Check every 30 seconds
  }

  private async monitorAllServices(): Promise<void> {
    const healthChecks = Array.from(this.services.values()).map(async (service) => {
      try {
        const health = await this.healthMonitor.checkService(service.endpoint);
        service.health = health.status;
        service.load = health.currentLoad;
      } catch (error) {
        service.health = 'unhealthy';
        service.load = 0;
      }
    });

    await Promise.all(healthChecks);
  }
}

interface ServiceInstance {
  id: string;
  region: string;
  endpoint: string;
  health: 'healthy' | 'unhealthy' | 'degraded';
  load: number;
  capacity: number;
}
```

---

## 🔄 Health Checks y Auto-Recovery

### **Health Check Service**

```typescript
// Advanced Health Checker
class AdvancedHealthChecker {
  private checks: Map<string, HealthCheck> = new Map();
  private thresholds: HealthThresholds;

  constructor() {
    this.thresholds = {
      responseTime: 1000, // 1 second
      errorRate: 0.05,    // 5%
      memoryUsage: 0.9,   // 90%
      cpuUsage: 0.8       // 80%
    };
  }

  registerCheck(name: string, check: HealthCheck): void {
    this.checks.set(name, check);
  }

  async performHealthCheck(): Promise<HealthStatus> {
    const results = await Promise.allSettled(
      Array.from(this.checks.values()).map(check => check.execute())
    );

    const healthResults = results.map((result, index) => {
      const checkName = Array.from(this.checks.keys())[index];
      if (result.status === 'fulfilled') {
        return { name: checkName, status: 'healthy', details: result.value };
      } else {
        return { name: checkName, status: 'unhealthy', error: result.reason };
      }
    });

    const overallStatus = this.calculateOverallStatus(healthResults);
    
    return {
      status: overallStatus,
      timestamp: new Date(),
      checks: healthResults,
      details: this.generateHealthDetails(healthResults)
    };
  }

  private calculateOverallStatus(results: HealthCheckResult[]): 'healthy' | 'degraded' | 'unhealthy' {
    const unhealthyCount = results.filter(r => r.status === 'unhealthy').length;
    const totalCount = results.length;
    
    if (unhealthyCount === 0) return 'healthy';
    if (unhealthyCount / totalCount <= 0.2) return 'degraded';
    return 'unhealthy';
  }

  private generateHealthDetails(results: HealthCheckResult[]): HealthDetails {
    return {
      totalChecks: results.length,
      healthyChecks: results.filter(r => r.status === 'healthy').length,
      unhealthyChecks: results.filter(r => r.status === 'unhealthy').length,
      degradedChecks: results.filter(r => r.status === 'degraded').length,
      recommendations: this.generateRecommendations(results)
    };
  }

  private generateRecommendations(results: HealthCheckResult[]): string[] {
    const recommendations: string[] = [];
    
    const unhealthyChecks = results.filter(r => r.status === 'unhealthy');
    if (unhealthyChecks.length > 0) {
      recommendations.push(`Critical: ${unhealthyChecks.length} services are unhealthy`);
    }

    const degradedChecks = results.filter(r => r.status === 'degraded');
    if (degradedChecks.length > 0) {
      recommendations.push(`Warning: ${degradedChecks.length} services are degraded`);
    }

    return recommendations;
  }
}

interface HealthCheck {
  execute(): Promise<any>;
}

interface HealthStatus {
  status: 'healthy' | 'degraded' | 'unhealthy';
  timestamp: Date;
  checks: HealthCheckResult[];
  details: HealthDetails;
}

interface HealthCheckResult {
  name: string;
  status: 'healthy' | 'unhealthy' | 'degraded';
  details?: any;
  error?: any;
}

interface HealthDetails {
  totalChecks: number;
  healthyChecks: number;
  unhealthyChecks: number;
  degradedChecks: number;
  recommendations: string[];
}

interface HealthThresholds {
  responseTime: number;
  errorRate: number;
  memoryUsage: number;
  cpuUsage: number;
}
```

### **Auto-Recovery Service**

```typescript
// Auto-Recovery Service
class AutoRecoveryService {
  private recoveryStrategies: Map<string, RecoveryStrategy> = new Map();
  private incidentManager: IncidentManager;
  private notificationService: NotificationService;

  constructor() {
    this.incidentManager = new IncidentManager();
    this.notificationService = new NotificationService();
    this.initializeRecoveryStrategies();
  }

  private initializeRecoveryStrategies(): void {
    // Database connection recovery
    this.recoveryStrategies.set('database-connection', {
      name: 'Database Connection Recovery',
      execute: async (incident: Incident) => {
        await this.restartDatabaseConnection(incident);
      },
      maxAttempts: 3,
      backoffStrategy: 'exponential'
    });

    // Service restart recovery
    this.recoveryStrategies.set('service-restart', {
      name: 'Service Restart Recovery',
      execute: async (incident: Incident) => {
        await this.restartService(incident);
      },
      maxAttempts: 2,
      backoffStrategy: 'linear'
    });

    // Load balancer failover
    this.recoveryStrategies.set('load-balancer-failover', {
      name: 'Load Balancer Failover',
      execute: async (incident: Incident) => {
        await this.performLoadBalancerFailover(incident);
      },
      maxAttempts: 1,
      backoffStrategy: 'immediate'
    });
  }

  async handleIncident(incident: Incident): Promise<RecoveryResult> {
    try {
      // Log incident
      await this.incidentManager.logIncident(incident);

      // Send notification
      await this.notificationService.sendIncidentAlert(incident);

      // Execute recovery strategy
      const strategy = this.recoveryStrategies.get(incident.type);
      if (!strategy) {
        throw new Error(`No recovery strategy found for incident type: ${incident.type}`);
      }

      const result = await this.executeRecoveryStrategy(strategy, incident);
      
      // Update incident status
      await this.incidentManager.updateIncidentStatus(incident.id, 'resolved');

      // Send resolution notification
      await this.notificationService.sendResolutionNotification(incident, result);

      return result;
    } catch (error) {
      // Escalate if recovery fails
      await this.escalateIncident(incident, error);
      throw error;
    }
  }

  private async executeRecoveryStrategy(strategy: RecoveryStrategy, incident: Incident): Promise<RecoveryResult> {
    let lastError: Error | null = null;
    
    for (let attempt = 1; attempt <= strategy.maxAttempts; attempt++) {
      try {
        const startTime = Date.now();
        await strategy.execute(incident);
        const duration = Date.now() - startTime;

        return {
          success: true,
          strategy: strategy.name,
          attempts: attempt,
          duration,
          timestamp: new Date()
        };
      } catch (error) {
        lastError = error as Error;
        
        if (attempt < strategy.maxAttempts) {
          const delay = this.calculateBackoffDelay(strategy.backoffStrategy, attempt);
          await this.sleep(delay);
        }
      }
    }

    return {
      success: false,
      strategy: strategy.name,
      attempts: strategy.maxAttempts,
      error: lastError?.message || 'Unknown error',
      timestamp: new Date()
    };
  }

  private calculateBackoffDelay(strategy: string, attempt: number): number {
    switch (strategy) {
      case 'exponential':
        return Math.min(1000 * Math.pow(2, attempt - 1), 30000); // Max 30s
      case 'linear':
        return 5000 * attempt; // 5s, 10s, 15s
      case 'immediate':
        return 0;
      default:
        return 5000;
    }
  }

  private async sleep(ms: number): Promise<void> {
    return new Promise(resolve => setTimeout(resolve, ms));
  }

  private async escalateIncident(incident: Incident, error: Error): Promise<void> {
    incident.severity = 'critical';
    incident.status = 'escalated';
    
    await this.incidentManager.updateIncident(incident);
    await this.notificationService.sendEscalationAlert(incident, error);
  }

  // Recovery implementation methods
  private async restartDatabaseConnection(incident: Incident): Promise<void> {
    // Implementation for database connection recovery
    console.log(`Restarting database connection for incident: ${incident.id}`);
  }

  private async restartService(incident: Incident): Promise<void> {
    // Implementation for service restart
    console.log(`Restarting service for incident: ${incident.id}`);
  }

  private async performLoadBalancerFailover(incident: Incident): Promise<void> {
    // Implementation for load balancer failover
    console.log(`Performing load balancer failover for incident: ${incident.id}`);
  }
}

interface RecoveryStrategy {
  name: string;
  execute: (incident: Incident) => Promise<void>;
  maxAttempts: number;
  backoffStrategy: 'exponential' | 'linear' | 'immediate';
}

interface Incident {
  id: string;
  type: string;
  severity: 'low' | 'medium' | 'high' | 'critical';
  status: 'open' | 'in-progress' | 'resolved' | 'escalated';
  description: string;
  timestamp: Date;
  affectedServices: string[];
}

interface RecoveryResult {
  success: boolean;
  strategy: string;
  attempts: number;
  duration?: number;
  error?: string;
  timestamp: Date;
}
```

---

## 🔗 Próximos Pasos

### **Después de dominar High Availability:**
- [Disaster Recovery](02-disaster-recovery.md)
- [Performance Engineering](03-performance-engineering.md)

---

*Contenido del Módulo 10: Arquitectura de Sistemas Críticos*  
*Archivo: 01-high-availability.md*
