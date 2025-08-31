# 🎭 Saga Pattern Advanced

## 🎯 Objetivo

Implementar el patrón Saga avanzado para gestionar transacciones distribuidas complejas en microservicios, incluyendo orchestration, choreography y compensation logic.

---

## 🔍 ¿Qué es el Patrón Saga?

### **Definición**

El patrón Saga es una secuencia de transacciones locales que mantienen la consistencia de datos en sistemas distribuidos, donde cada transacción local tiene una transacción de compensación correspondiente.

### **Tipos de Saga**

1. **Choreography**: Los servicios se comunican a través de eventos
2. **Orchestration**: Un coordinador central orquesta la secuencia

---

## 🎼 Saga Orchestration

### **Saga Coordinator**

```typescript
// Saga Coordinator
class SagaCoordinator {
  private sagaId: string;
  private steps: SagaStep[] = [];
  private currentStep: number = 0;
  private status: 'RUNNING' | 'COMPLETED' | 'FAILED' | 'COMPENSATING' = 'RUNNING';

  constructor(sagaId: string) {
    this.sagaId = sagaId;
  }

  addStep(step: SagaStep): void {
    this.steps.push(step);
  }

  async execute(): Promise<void> {
    try {
      for (let i = 0; i < this.steps.length; i++) {
        this.currentStep = i;
        const step = this.steps[i];
        
        console.log(`Executing step ${i + 1}: ${step.name}`);
        await step.execute();
        
        console.log(`Step ${i + 1} completed successfully`);
      }
      
      this.status = 'COMPLETED';
      console.log('Saga completed successfully');
    } catch (error) {
      console.error('Saga failed, starting compensation:', error);
      this.status = 'FAILED';
      await this.compensate();
    }
  }

  private async compensate(): Promise<void> {
    this.status = 'COMPENSATING';
    
    // Compensate in reverse order
    for (let i = this.currentStep; i >= 0; i--) {
      const step = this.steps[i];
      if (step.compensate) {
        try {
          console.log(`Compensating step ${i + 1}: ${step.name}`);
          await step.compensate();
          console.log(`Step ${i + 1} compensated successfully`);
        } catch (error) {
          console.error(`Failed to compensate step ${i + 1}:`, error);
        }
      }
    }
    
    console.log('Saga compensation completed');
  }

  getStatus(): string {
    return this.status;
  }

  getCurrentStep(): number {
    return this.currentStep;
  }
}

interface SagaStep {
  name: string;
  execute: () => Promise<void>;
  compensate?: () => Promise<void>;
}
```

### **E-commerce Saga Example**

```typescript
// E-commerce Order Saga
class OrderSaga {
  private coordinator: SagaCoordinator;

  constructor(orderId: string) {
    this.coordinator = new SagaCoordinator(`order-${orderId}`);
    this.setupSteps();
  }

  private setupSteps(): void {
    // Step 1: Reserve inventory
    this.coordinator.addStep({
      name: 'Reserve Inventory',
      execute: async () => {
        await this.inventoryService.reserveInventory(this.orderId, this.items);
      },
      compensate: async () => {
        await this.inventoryService.releaseInventory(this.orderId, this.items);
      }
    });

    // Step 2: Process payment
    this.coordinator.addStep({
      name: 'Process Payment',
      execute: async () => {
        await this.paymentService.processPayment(this.orderId, this.amount);
      },
      compensate: async () => {
        await this.paymentService.refundPayment(this.orderId, this.amount);
      }
    });

    // Step 3: Create order
    this.coordinator.addStep({
      name: 'Create Order',
      execute: async () => {
        await this.orderService.createOrder(this.orderId, this.orderData);
      },
      compensate: async () => {
        await this.orderService.cancelOrder(this.orderId);
      }
    });

    // Step 4: Send notification
    this.coordinator.addStep({
      name: 'Send Notification',
      execute: async () => {
        await this.notificationService.sendOrderConfirmation(this.userId, this.orderId);
      }
      // No compensation needed for notifications
    });
  }

  async execute(): Promise<void> {
    return this.coordinator.execute();
  }
}
```

---

## 💃 Saga Choreography

### **Event-Based Saga**

```typescript
// Event-Based Saga Implementation
class EventBasedSaga {
  private events: Map<string, EventHandler[]> = new Map();
  private sagaState: Map<string, any> = new Map();

  registerEventHandler(eventType: string, handler: EventHandler): void {
    if (!this.events.has(eventType)) {
      this.events.set(eventType, []);
    }
    this.events.get(eventType)!.push(handler);
  }

  async handleEvent(event: SagaEvent): Promise<void> {
    const handlers = this.events.get(event.type) || [];
    
    for (const handler of handlers) {
      try {
        await handler.handle(event, this.sagaState);
      } catch (error) {
        console.error(`Failed to handle event ${event.type}:`, error);
        await this.handleCompensation(event);
      }
    }
  }

  private async handleCompensation(event: SagaEvent): Promise<void> {
    // Trigger compensation events
    const compensationEvent: SagaEvent = {
      id: uuid(),
      type: `${event.type}Compensated`,
      data: event.data,
      timestamp: new Date(),
      correlationId: event.correlationId
    };

    await this.handleEvent(compensationEvent);
  }
}

interface SagaEvent {
  id: string;
  type: string;
  data: any;
  timestamp: Date;
  correlationId: string;
}

interface EventHandler {
  handle(event: SagaEvent, state: Map<string, any>): Promise<void>;
}
```

### **Order Processing Choreography**

```typescript
// Order Processing Event Handlers
class OrderCreatedHandler implements EventHandler {
  async handle(event: SagaEvent, state: Map<string, any>): Promise<void> {
    const { orderId, items, userId } = event.data;
    
    // Store order data in saga state
    state.set(`order:${orderId}`, { items, userId, status: 'created' });
    
    // Reserve inventory
    await this.inventoryService.reserveInventory(orderId, items);
    
    // Publish inventory reserved event
    await this.eventBus.publish('InventoryReserved', {
      orderId,
      items,
      correlationId: event.correlationId
    });
  }
}

class InventoryReservedHandler implements EventHandler {
  async handle(event: SagaEvent, state: Map<string, any>): Promise<void> {
    const { orderId, amount } = event.data;
    
    // Update saga state
    const orderData = state.get(`order:${orderId}`);
    orderData.status = 'inventory_reserved';
    state.set(`order:${orderId}`, orderData);
    
    // Process payment
    await this.paymentService.processPayment(orderId, amount);
    
    // Publish payment processed event
    await this.eventBus.publish('PaymentProcessed', {
      orderId,
      amount,
      correlationId: event.correlationId
    });
  }
}

class PaymentProcessedHandler implements EventHandler {
  async handle(event: SagaEvent, state: Map<string, any>): Promise<void> {
    const { orderId } = event.data;
    
    // Update saga state
    const orderData = state.get(`order:${orderId}`);
    orderData.status = 'payment_processed';
    state.set(`order:${orderId}`, orderData);
    
    // Confirm order
    await this.orderService.confirmOrder(orderId);
    
    // Publish order confirmed event
    await this.eventBus.publish('OrderConfirmed', {
      orderId,
      correlationId: event.correlationId
    });
  }
}
```

---

## 🔄 Compensation Logic

### **Compensation Strategies**

```typescript
// Compensation Service
class CompensationService {
  private compensationActions: Map<string, CompensationAction[]> = new Map();

  registerCompensation(sagaType: string, action: CompensationAction): void {
    if (!this.compensationActions.has(sagaType)) {
      this.compensationActions.set(sagaType, []);
    }
    this.compensationActions.get(sagaType)!.push(action);
  }

  async executeCompensation(sagaType: string, sagaId: string): Promise<void> {
    const actions = this.compensationActions.get(sagaType) || [];
    
    for (const action of actions) {
      try {
        await action.execute(sagaId);
        console.log(`Compensation action ${action.name} executed successfully`);
      } catch (error) {
        console.error(`Failed to execute compensation action ${action.name}:`, error);
        // Continue with other compensation actions
      }
    }
  }
}

interface CompensationAction {
  name: string;
  execute: (sagaId: string) => Promise<void>;
}

// Compensation Actions
class InventoryCompensationAction implements CompensationAction {
  name = 'Release Inventory';

  async execute(sagaId: string): Promise<void> {
    const order = await this.orderService.getOrder(sagaId);
    if (order && order.status === 'inventory_reserved') {
      await this.inventoryService.releaseInventory(sagaId, order.items);
    }
  }
}

class PaymentCompensationAction implements CompensationAction {
  name = 'Refund Payment';

  async execute(sagaId: string): Promise<void> {
    const order = await this.orderService.getOrder(sagaId);
    if (order && order.status === 'payment_processed') {
      await this.paymentService.refundPayment(sagaId, order.amount);
    }
  }
}
```

---

## 📊 Saga Monitoring

### **Saga State Tracking**

```typescript
// Saga State Tracker
class SagaStateTracker {
  private sagaStates: Map<string, SagaState> = new Map();

  async trackSaga(sagaId: string, step: string, status: 'STARTED' | 'COMPLETED' | 'FAILED'): Promise<void> {
    if (!this.sagaStates.has(sagaId)) {
      this.sagaStates.set(sagaId, {
        id: sagaId,
        steps: [],
        status: 'RUNNING',
        startTime: new Date(),
        lastUpdate: new Date()
      });
    }

    const sagaState = this.sagaStates.get(sagaId)!;
    sagaState.steps.push({ name: step, status, timestamp: new Date() });
    sagaState.lastUpdate = new Date();

    if (status === 'FAILED') {
      sagaState.status = 'FAILED';
    } else if (status === 'COMPLETED' && this.isAllStepsCompleted(sagaState)) {
      sagaState.status = 'COMPLETED';
    }

    // Persist to database
    await this.saveSagaState(sagaState);
  }

  private isAllStepsCompleted(sagaState: SagaState): boolean {
    return sagaState.steps.every(step => step.status === 'COMPLETED');
  }

  async getSagaState(sagaId: string): Promise<SagaState | undefined> {
    return this.sagaStates.get(sagaId);
  }

  async getAllSagas(): Promise<SagaState[]> {
    return Array.from(this.sagaStates.values());
  }

  private async saveSagaState(state: SagaState): Promise<void> {
    // Save to database
    await this.sagaRepository.save(state);
  }
}

interface SagaState {
  id: string;
  steps: SagaStepState[];
  status: 'RUNNING' | 'COMPLETED' | 'FAILED';
  startTime: Date;
  lastUpdate: Date;
}

interface SagaStepState {
  name: string;
  status: 'STARTED' | 'COMPLETED' | 'FAILED';
  timestamp: Date;
}
```

---

## 🔗 Próximos Pasos

### **Después de dominar Saga Pattern Advanced:**
- [Exercises](08-exercises.md)
- [Project Integrator](09-project-integrator.md)

---

*Contenido del Módulo 9: Arquitectura de Microservicios Avanzada*  
*Archivo: 07-saga-pattern-advanced.md*
