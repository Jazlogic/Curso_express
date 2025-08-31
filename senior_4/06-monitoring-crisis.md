# 🚨 Monitoreo y Gestión de Crisis

## 🎯 Objetivo

Implementar sistemas de monitoreo de crisis en tiempo real con alertas inteligentes, gestión de incidentes automatizada y procedimientos de escalación para sistemas críticos.

---

## 🔍 ¿Qué es el Monitoreo de Crisis?

### **Definición**

El Monitoreo de Crisis es la capacidad de detectar, analizar y responder a situaciones críticas del sistema en tiempo real, minimizando el impacto en la operación y facilitando la recuperación rápida.

### **Objetivos de Monitoreo Críticos**

| Métrica | Objetivo Básico | Objetivo Avanzado | Objetivo Crítico |
|---------|-----------------|-------------------|------------------|
| **Detección** | <5 minutos | <1 minuto | <30 segundos |
| **Análisis** | <15 minutos | <5 minutos | <2 minutos |
| **Respuesta** | <30 minutos | <10 minutos | <5 minutos |
| **Recuperación** | <2 horas | <30 minutos | <15 minutos |

---

## 🏗️ Estrategias de Monitoreo de Crisis

### **1. Real-Time Crisis Detection Engine**

```typescript
// Real-Time Crisis Detection Engine
class RealTimeCrisisDetectionEngine {
  private detectors: Map<string, CrisisDetector> = new Map();
  private alertManager: AlertManager;
  private incidentManager: IncidentManager;
  private escalationEngine: EscalationEngine;

  constructor() {
    this.alertManager = new AlertManager();
    this.incidentManager = new IncidentManager();
    this.escalationEngine = new EscalationEngine();
    this.initializeDetectors();
  }

  private initializeDetectors(): void {
    // Performance Crisis Detector
    this.detectors.set('performance', {
      name: 'Performance Crisis Detector',
      type: 'performance',
      thresholds: {
        responseTime: 5000,      // 5 seconds
        errorRate: 0.1,          // 10%
        cpuUsage: 0.9,           // 90%
        memoryUsage: 0.95,       // 95%
        throughput: 0.5          // 50% of baseline
      },
      detection: () => this.detectPerformanceCrisis(),
      severity: 'high'
    });

    // Security Crisis Detector
    this.detectors.set('security', {
      name: 'Security Crisis Detector',
      type: 'security',
      thresholds: {
        failedLogins: 10,        // 10 failed logins per minute
        suspiciousIPs: 5,        // 5 suspicious IPs
        dataBreachAttempts: 1,   // Any data breach attempt
        ddosAttacks: 1,          // Any DDoS attack
        unauthorizedAccess: 3     // 3 unauthorized access attempts
      },
      detection: () => this.detectSecurityCrisis(),
      severity: 'critical'
    });

    // Infrastructure Crisis Detector
    this.detectors.set('infrastructure', {
      name: 'Infrastructure Crisis Detector',
      type: 'infrastructure',
      thresholds: {
        diskUsage: 0.95,         // 95% disk usage
        networkLatency: 1000,    // 1 second latency
        serviceUnavailable: 0.1, // 10% services down
        databaseConnections: 0.9, // 90% connection pool
        cacheHitRate: 0.5        // 50% cache hit rate
      },
      detection: () => this.detectInfrastructureCrisis(),
      severity: 'high'
    });

    // Business Logic Crisis Detector
    this.detectors.set('business', {
      name: 'Business Logic Crisis Detector',
      type: 'business',
      thresholds: {
        transactionFailures: 0.05, // 5% transaction failures
        orderRejections: 0.1,      // 10% order rejections
        paymentFailures: 0.02,     // 2% payment failures
        userComplaints: 10,        // 10 complaints per hour
        revenueImpact: 0.1         // 10% revenue impact
      },
      detection: () => this.detectBusinessCrisis(),
      severity: 'medium'
    });
  }

  async startCrisisMonitoring(): Promise<void> {
    console.log('🚨 Starting Real-Time Crisis Monitoring...');
    
    // Start continuous monitoring
    setInterval(async () => {
      await this.runCrisisDetection();
    }, 10000); // Check every 10 seconds
    
    // Start alert manager
    await this.alertManager.startMonitoring();
    
    // Start incident manager
    await this.incidentManager.startMonitoring();
    
    console.log('✅ Crisis monitoring started successfully');
  }

  private async runCrisisDetection(): Promise<void> {
    const detectionPromises = Array.from(this.detectors.values()).map(async (detector) => {
      try {
        const crisis = await detector.detection();
        
        if (crisis.detected) {
          await this.handleCrisis(crisis, detector);
        }
      } catch (error) {
        console.error(`Error in crisis detection for ${detector.name}:`, error);
      }
    });

    await Promise.allSettled(detectionPromises);
  }

  private async handleCrisis(crisis: CrisisEvent, detector: CrisisDetector): Promise<void> {
    console.log(`🚨 Crisis detected by ${detector.name}:`, crisis);
    
    // Create incident
    const incident = await this.incidentManager.createIncident({
      type: detector.type,
      severity: detector.severity,
      description: crisis.description,
      metrics: crisis.metrics,
      timestamp: new Date(),
      detector: detector.name,
      status: 'open'
    });

    // Send immediate alert
    await this.alertManager.sendCrisisAlert(incident, crisis);

    // Check if escalation is needed
    if (this.shouldEscalate(crisis, detector)) {
      await this.escalationEngine.escalateIncident(incident);
    }

    // Log crisis event
    await this.logCrisisEvent(crisis, incident);
  }

  private shouldEscalate(crisis: CrisisEvent, detector: CrisisDetector): boolean {
    // Escalate critical security issues immediately
    if (detector.type === 'security' && detector.severity === 'critical') {
      return true;
    }

    // Escalate if crisis persists for more than 5 minutes
    if (crisis.duration > 300000) { // 5 minutes
      return true;
    }

    // Escalate if multiple crises are detected
    if (crisis.relatedCrises && crisis.relatedCrises.length > 2) {
      return true;
    }

    return false;
  }

  private async detectPerformanceCrisis(): Promise<CrisisEvent> {
    const metrics = await this.getPerformanceMetrics();
    
    const crisisDetected = 
      metrics.responseTime > 5000 ||
      metrics.errorRate > 0.1 ||
      metrics.cpuUsage > 0.9 ||
      metrics.memoryUsage > 0.95 ||
      metrics.throughput < 0.5;

    if (crisisDetected) {
      return {
        detected: true,
        type: 'performance',
        description: 'Performance degradation detected',
        metrics,
        severity: 'high',
        duration: this.calculateCrisisDuration('performance'),
        relatedCrises: await this.getRelatedCrises('performance'),
        timestamp: new Date()
      };
    }

    return { detected: false, type: 'performance' };
  }

  private async detectSecurityCrisis(): Promise<CrisisEvent> {
    const metrics = await this.getSecurityMetrics();
    
    const crisisDetected = 
      metrics.failedLogins > 10 ||
      metrics.suspiciousIPs > 5 ||
      metrics.dataBreachAttempts > 0 ||
      metrics.ddosAttacks > 0 ||
      metrics.unauthorizedAccess > 3;

    if (crisisDetected) {
      return {
        detected: true,
        type: 'security',
        description: 'Security threat detected',
        metrics,
        severity: 'critical',
        duration: this.calculateCrisisDuration('security'),
        relatedCrises: await this.getRelatedCrises('security'),
        timestamp: new Date()
      };
    }

    return { detected: false, type: 'security' };
  }

  private async detectInfrastructureCrisis(): Promise<CrisisEvent> {
    const metrics = await this.getInfrastructureMetrics();
    
    const crisisDetected = 
      metrics.diskUsage > 0.95 ||
      metrics.networkLatency > 1000 ||
      metrics.serviceUnavailable > 0.1 ||
      metrics.databaseConnections > 0.9 ||
      metrics.cacheHitRate < 0.5;

    if (crisisDetected) {
      return {
        detected: true,
        type: 'infrastructure',
        description: 'Infrastructure issue detected',
        metrics,
        severity: 'high',
        duration: this.calculateCrisisDuration('infrastructure'),
        relatedCrises: await this.getRelatedCrises('infrastructure'),
        timestamp: new Date()
      };
    }

    return { detected: false, type: 'infrastructure' };
  }

  private async detectBusinessCrisis(): Promise<CrisisEvent> {
    const metrics = await this.getBusinessMetrics();
    
    const crisisDetected = 
      metrics.transactionFailures > 0.05 ||
      metrics.orderRejections > 0.1 ||
      metrics.paymentFailures > 0.02 ||
      metrics.userComplaints > 10 ||
      metrics.revenueImpact > 0.1;

    if (crisisDetected) {
      return {
        detected: true,
        type: 'business',
        description: 'Business impact detected',
        metrics,
        severity: 'medium',
        duration: this.calculateCrisisDuration('business'),
        relatedCrises: await this.getRelatedCrises('business'),
        timestamp: new Date()
      };
    }

    return { detected: false, type: 'business' };
  }

  private calculateCrisisDuration(type: string): number {
    // Implementation for calculating crisis duration
    return 0;
  }

  private async getRelatedCrises(type: string): Promise<string[]> {
    // Implementation for getting related crises
    return [];
  }

  private async logCrisisEvent(crisis: CrisisEvent, incident: Incident): Promise<void> {
    const logEntry = {
      timestamp: new Date(),
      crisis,
      incident,
      metadata: {
        detector: crisis.type,
        severity: crisis.severity,
        duration: crisis.duration
      }
    };

    console.log('Crisis event logged:', logEntry);
  }

  // Placeholder methods for metrics
  private async getPerformanceMetrics(): Promise<any> {
    return {
      responseTime: 100,
      errorRate: 0.01,
      cpuUsage: 0.3,
      memoryUsage: 0.4,
      throughput: 0.9
    };
  }

  private async getSecurityMetrics(): Promise<any> {
    return {
      failedLogins: 0,
      suspiciousIPs: 0,
      dataBreachAttempts: 0,
      ddosAttacks: 0,
      unauthorizedAccess: 0
    };
  }

  private async getInfrastructureMetrics(): Promise<any> {
    return {
      diskUsage: 0.6,
      networkLatency: 50,
      serviceUnavailable: 0.0,
      databaseConnections: 0.3,
      cacheHitRate: 0.8
    };
  }

  private async getBusinessMetrics(): Promise<any> {
    return {
      transactionFailures: 0.01,
      orderRejections: 0.02,
      paymentFailures: 0.005,
      userComplaints: 2,
      revenueImpact: 0.02
    };
  }
}

interface CrisisDetector {
  name: string;
  type: string;
  thresholds: any;
  detection: () => Promise<CrisisEvent>;
  severity: string;
}

interface CrisisEvent {
  detected: boolean;
  type: string;
  description?: string;
  metrics?: any;
  severity?: string;
  duration?: number;
  relatedCrises?: string[];
  timestamp?: Date;
}

interface Incident {
  id: string;
  type: string;
  severity: string;
  description: string;
  metrics: any;
  timestamp: Date;
  detector: string;
  status: string;
}
```

### **2. Intelligent Alert Management System**

```typescript
// Intelligent Alert Management System
class IntelligentAlertManagementSystem {
  private alertRules: Map<string, AlertRule> = new Map();
  private notificationChannels: Map<string, NotificationChannel> = new Map();
  private alertAggregator: AlertAggregator;
  private alertPrioritizer: AlertPrioritizer;

  constructor() {
    this.alertAggregator = new AlertAggregator();
    this.alertPrioritizer = new AlertPrioritizer();
    this.initializeAlertRules();
    this.initializeNotificationChannels();
  }

  private initializeAlertRules(): void {
    // Critical Alert Rule
    this.alertRules.set('critical', {
      id: 'critical',
      name: 'Critical Alert Rule',
      priority: 1,
      conditions: {
        severity: 'critical',
        responseTime: 10000,
        errorRate: 0.2
      },
      actions: ['immediate', 'escalate', 'notify-all'],
      channels: ['sms', 'email', 'slack', 'pagerduty'],
      escalationDelay: 0,
      aggregationWindow: 60000 // 1 minute
    });

    // High Alert Rule
    this.alertRules.set('high', {
      id: 'high',
      name: 'High Alert Rule',
      priority: 2,
      conditions: {
        severity: 'high',
        responseTime: 5000,
        errorRate: 0.1
      },
      actions: ['notify', 'escalate'],
      channels: ['email', 'slack'],
      escalationDelay: 300000, // 5 minutes
      aggregationWindow: 300000 // 5 minutes
    });

    // Medium Alert Rule
    this.alertRules.set('medium', {
      id: 'medium',
      name: 'Medium Alert Rule',
      priority: 3,
      conditions: {
        severity: 'medium',
        responseTime: 2000,
        errorRate: 0.05
      },
      actions: ['notify'],
      channels: ['email', 'slack'],
      escalationDelay: 900000, // 15 minutes
      aggregationWindow: 900000 // 15 minutes
    });
  }

  private initializeNotificationChannels(): void {
    // SMS Channel
    this.notificationChannels.set('sms', {
      id: 'sms',
      type: 'sms',
      priority: 1,
      deliveryTime: 1000, // 1 second
      reliability: 0.99,
      cost: 0.05,
      send: (message: string, recipients: string[]) => this.sendSMS(message, recipients)
    });

    // Email Channel
    this.notificationChannels.set('email', {
      id: 'email',
      type: 'email',
      priority: 2,
      deliveryTime: 5000, // 5 seconds
      reliability: 0.95,
      cost: 0.001,
      send: (message: string, recipients: string[]) => this.sendEmail(message, recipients)
    });

    // Slack Channel
    this.notificationChannels.set('slack', {
      id: 'slack',
      type: 'slack',
      priority: 3,
      deliveryTime: 2000, // 2 seconds
      reliability: 0.98,
      cost: 0.0,
      send: (message: string, recipients: string[]) => this.sendSlack(message, recipients)
    });

    // PagerDuty Channel
    this.notificationChannels.set('pagerduty', {
      id: 'pagerduty',
      type: 'pagerduty',
      priority: 1,
      deliveryTime: 1000, // 1 second
      reliability: 0.99,
      cost: 0.0,
      send: (message: string, recipients: string[]) => this.sendPagerDuty(message, recipients)
    });
  }

  async processAlert(alert: Alert): Promise<AlertProcessingResult> {
    const startTime = Date.now();
    
    try {
      // Step 1: Determine alert rule
      const rule = this.determineAlertRule(alert);
      if (!rule) {
        return this.createProcessingResult('No matching alert rule', startTime, false);
      }

      // Step 2: Check if alert should be aggregated
      const shouldAggregate = await this.alertAggregator.shouldAggregate(alert, rule);
      if (shouldAggregate) {
        return this.createProcessingResult('Alert aggregated', startTime, true);
      }

      // Step 3: Prioritize alert
      const priority = await this.alertPrioritizer.calculatePriority(alert, rule);
      alert.priority = priority;

      // Step 4: Execute alert actions
      const actionsResult = await this.executeAlertActions(alert, rule);
      
      // Step 5: Send notifications
      const notificationsResult = await this.sendNotifications(alert, rule);
      
      // Step 6: Schedule escalation if needed
      if (rule.actions.includes('escalate')) {
        await this.scheduleEscalation(alert, rule);
      }

      const duration = Date.now() - startTime;
      
      return {
        success: true,
        rule: rule.id,
        priority,
        actionsExecuted: actionsResult.length,
        notificationsSent: notificationsResult.length,
        escalationScheduled: rule.actions.includes('escalate'),
        processingTime: duration,
        timestamp: new Date()
      };

    } catch (error) {
      const duration = Date.now() - startTime;
      
      return {
        success: false,
        error: error.message,
        processingTime: duration,
        timestamp: new Date()
      };
    }
  }

  private determineAlertRule(alert: Alert): AlertRule | null {
    for (const rule of this.alertRules.values()) {
      if (this.matchesAlertRule(alert, rule)) {
        return rule;
      }
    }
    return null;
  }

  private matchesAlertRule(alert: Alert, rule: AlertRule): boolean {
    const conditions = rule.conditions;
    
    return (
      alert.severity === conditions.severity &&
      alert.responseTime >= conditions.responseTime &&
      alert.errorRate >= conditions.errorRate
    );
  }

  private async executeAlertActions(alert: Alert, rule: AlertRule): Promise<ActionResult[]> {
    const actions: ActionResult[] = [];
    
    for (const action of rule.actions) {
      try {
        const result = await this.executeAction(action, alert);
        actions.push(result);
      } catch (error) {
        actions.push({
          action,
          success: false,
          error: error.message,
          timestamp: new Date()
        });
      }
    }
    
    return actions;
  }

  private async executeAction(action: string, alert: Alert): Promise<ActionResult> {
    switch (action) {
      case 'immediate':
        return await this.executeImmediateAction(alert);
      
      case 'notify':
        return await this.executeNotifyAction(alert);
      
      case 'escalate':
        return await this.executeEscalateAction(alert);
      
      case 'notify-all':
        return await this.executeNotifyAllAction(alert);
      
      default:
        throw new Error(`Unknown action: ${action}`);
    }
  }

  private async executeImmediateAction(alert: Alert): Promise<ActionResult> {
    // Execute immediate response actions
    console.log(`🚨 Executing immediate action for alert: ${alert.id}`);
    
    return {
      action: 'immediate',
      success: true,
      timestamp: new Date()
    };
  }

  private async executeNotifyAction(alert: Alert): Promise<ActionResult> {
    // Execute notification action
    console.log(`📢 Executing notify action for alert: ${alert.id}`);
    
    return {
      action: 'notify',
      success: true,
      timestamp: new Date()
    };
  }

  private async executeEscalateAction(alert: Alert): Promise<ActionResult> {
    // Execute escalation action
    console.log(`⬆️ Executing escalate action for alert: ${alert.id}`);
    
    return {
      action: 'escalate',
      success: true,
      timestamp: new Date()
    };
  }

  private async executeNotifyAllAction(alert: Alert): Promise<ActionResult> {
    // Execute notify all action
    console.log(`📢 Executing notify all action for alert: ${alert.id}`);
    
    return {
      action: 'notify-all',
      success: true,
      timestamp: new Date()
    };
  }

  private async sendNotifications(alert: Alert, rule: AlertRule): Promise<NotificationResult[]> {
    const results: NotificationResult[] = [];
    
    for (const channelId of rule.channels) {
      const channel = this.notificationChannels.get(channelId);
      if (channel) {
        try {
          const result = await this.sendNotification(alert, channel);
          results.push(result);
        } catch (error) {
          results.push({
            channel: channelId,
            success: false,
            error: error.message,
            timestamp: new Date()
          });
        }
      }
    }
    
    return results;
  }

  private async sendNotification(alert: Alert, channel: NotificationChannel): Promise<NotificationResult> {
    const message = this.formatAlertMessage(alert);
    const recipients = this.getRecipientsForAlert(alert);
    
    const startTime = Date.now();
    
    try {
      await channel.send(message, recipients);
      
      const duration = Date.now() - startTime;
      
      return {
        channel: channel.id,
        success: true,
        message,
        recipients,
        deliveryTime: duration,
        timestamp: new Date()
      };
    } catch (error) {
      const duration = Date.now() - startTime;
      
      return {
        channel: channel.id,
        success: false,
        error: error.message,
        deliveryTime: duration,
        timestamp: new Date()
      };
    }
  }

  private async scheduleEscalation(alert: Alert, rule: AlertRule): Promise<void> {
    if (rule.escalationDelay > 0) {
      setTimeout(async () => {
        await this.escalateAlert(alert);
      }, rule.escalationDelay);
    }
  }

  private async escalateAlert(alert: Alert): Promise<void> {
    console.log(`⬆️ Escalating alert: ${alert.id}`);
    // Implementation for alert escalation
  }

  private formatAlertMessage(alert: Alert): string {
    return `🚨 CRISIS ALERT: ${alert.type.toUpperCase()}
Severity: ${alert.severity}
Description: ${alert.description}
Response Time: ${alert.responseTime}ms
Error Rate: ${(alert.errorRate * 100).toFixed(2)}%
Timestamp: ${alert.timestamp.toISOString()}`;
  }

  private getRecipientsForAlert(alert: Alert): string[] {
    // Implementation for getting recipients based on alert type and severity
    return ['admin@company.com', 'oncall@company.com'];
  }

  private createProcessingResult(message: string, startTime: number, success: boolean): AlertProcessingResult {
    return {
      success,
      message,
      processingTime: Date.now() - startTime,
      timestamp: new Date()
    };
  }

  // Placeholder methods for channel implementations
  private async sendSMS(message: string, recipients: string[]): Promise<void> {
    console.log(`📱 Sending SMS to ${recipients.join(', ')}: ${message}`);
  }

  private async sendEmail(message: string, recipients: string[]): Promise<void> {
    console.log(`📧 Sending email to ${recipients.join(', ')}: ${message}`);
  }

  private async sendSlack(message: string, recipients: string[]): Promise<void> {
    console.log(`💬 Sending Slack message to ${recipients.join(', ')}: ${message}`);
  }

  private async sendPagerDuty(message: string, recipients: string[]): Promise<void> {
    console.log(`📟 Sending PagerDuty alert to ${recipients.join(', ')}: ${message}`);
  }
}

interface AlertRule {
  id: string;
  name: string;
  priority: number;
  conditions: any;
  actions: string[];
  channels: string[];
  escalationDelay: number;
  aggregationWindow: number;
}

interface NotificationChannel {
  id: string;
  type: string;
  priority: number;
  deliveryTime: number;
  reliability: number;
  cost: number;
  send: (message: string, recipients: string[]) => Promise<void>;
}

interface Alert {
  id: string;
  type: string;
  severity: string;
  description: string;
  responseTime: number;
  errorRate: number;
  priority?: number;
  timestamp: Date;
}

interface AlertProcessingResult {
  success: boolean;
  rule?: string;
  priority?: number;
  actionsExecuted?: number;
  notificationsSent?: number;
  escalationScheduled?: boolean;
  processingTime: number;
  timestamp: Date;
  message?: string;
  error?: string;
}

interface ActionResult {
  action: string;
  success: boolean;
  error?: string;
  timestamp: Date;
}

interface NotificationResult {
  channel: string;
  success: boolean;
  message?: string;
  recipients?: string[];
  deliveryTime?: number;
  error?: string;
  timestamp: Date;
}
```

---

## 🔗 Próximos Pasos

### **Después de dominar Crisis Monitoring:**
- [Extreme Scalability](07-scalability-extreme.md)
- [Critical Exercises](08-exercises.md)

---

*Contenido del Módulo 10: Arquitectura de Sistemas Críticos*  
*Archivo: 06-monitoring-crisis.md*
