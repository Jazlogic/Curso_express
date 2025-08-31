# 🔄 Data Consistency

## 🎯 Objetivo

Implementar estrategias para mantener la consistencia de datos en arquitecturas de microservicios, incluyendo eventual consistency, distributed transactions y patrones de sincronización.

---

## 🔍 Tipos de Consistencia

### **1. Strong Consistency**

Todos los nodos ven los mismos datos al mismo tiempo.

### **2. Eventual Consistency**

Los datos eventualmente convergen a un estado consistente.

### **3. Causal Consistency**

Los eventos relacionados mantienen un orden causal.

---

## 🏗️ Eventual Consistency

### **Implementation con Event Sourcing**

```typescript
// Event Store with Eventual Consistency
class EventStore {
  private events: Event[] = [];
  private projections: Map<string, any> = new Map();

  async appendEvent(event: Event): Promise<void> {
    // Store event
    this.events.push(event);
    
    // Update projections asynchronously
    this.updateProjections(event);
  }

  private async updateProjections(event: Event): Promise<void> {
    // Update user projection
    if (event.type === 'UserCreated' || event.type === 'ProfileUpdated') {
      await this.updateUserProjection(event);
    }
    
    // Update order projection
    if (event.type === 'OrderCreated' || event.type === 'OrderStatusChanged') {
      await this.updateOrderProjection(event);
    }
  }

  private async updateUserProjection(event: Event): Promise<void> {
    const userId = event.aggregateId;
    let user = this.projections.get(`user:${userId}`) || {};
    
    switch (event.type) {
      case 'UserCreated':
        user = { ...user, ...event.data };
        break;
      case 'ProfileUpdated':
        user = { ...user, ...event.data };
        break;
    }
    
    this.projections.set(`user:${userId}`, user);
  }

  private async updateOrderProjection(event: Event): Promise<void> {
    const orderId = event.aggregateId;
    let order = this.projections.get(`order:${orderId}`) || {};
    
    switch (event.type) {
      case 'OrderCreated':
        order = { ...order, ...event.data };
        break;
      case 'OrderStatusChanged':
        order.status = event.data.status;
        break;
    }
    
    this.projections.set(`order:${orderId}`, order);
  }

  async getProjection(key: string): Promise<any> {
    return this.projections.get(key);
  }
}
```

---

## 🔄 Distributed Transactions

### **Two-Phase Commit (2PC)**

```typescript
// Two-Phase Commit Coordinator
class TwoPhaseCommitCoordinator {
  private participants: string[] = [];
  private transactionId: string;

  constructor(participants: string[]) {
    this.participants = participants;
    this.transactionId = uuid();
  }

  async executeTransaction(operations: TransactionOperation[]): Promise<boolean> {
    try {
      // Phase 1: Prepare
      const prepared = await this.preparePhase(operations);
      if (!prepared) {
        await this.rollback(operations);
        return false;
      }

      // Phase 2: Commit
      const committed = await this.commitPhase(operations);
      if (!committed) {
        await this.rollback(operations);
        return false;
      }

      return true;
    } catch (error) {
      await this.rollback(operations);
      throw error;
    }
  }

  private async preparePhase(operations: TransactionOperation[]): Promise<boolean> {
    const preparePromises = operations.map(async (op) => {
      try {
        const response = await axios.post(`${op.serviceUrl}/prepare`, {
          transactionId: this.transactionId,
          operation: op
        });
        return response.status === 200;
      } catch (error) {
        return false;
      }
    });

    const results = await Promise.all(preparePromises);
    return results.every(result => result);
  }

  private async commitPhase(operations: TransactionOperation[]): Promise<boolean> {
    const commitPromises = operations.map(async (op) => {
      try {
        const response = await axios.post(`${op.serviceUrl}/commit`, {
          transactionId: this.transactionId
        });
        return response.status === 200;
      } catch (error) {
        return false;
      }
    });

    const results = await Promise.all(commitPromises);
    return results.every(result => result);
  }

  private async rollback(operations: TransactionOperation[]): Promise<void> {
    const rollbackPromises = operations.map(async (op) => {
      try {
        await axios.post(`${op.serviceUrl}/rollback`, {
          transactionId: this.transactionId
        });
      } catch (error) {
        console.error(`Failed to rollback ${op.serviceUrl}:`, error);
      }
    });

    await Promise.all(rollbackPromises);
  }
}

interface TransactionOperation {
  serviceUrl: string;
  operation: string;
  data: any;
}
```

---

## 📊 CQRS Implementation

### **Command and Query Separation**

```typescript
// Command Bus
class CommandBus {
  private handlers: Map<string, CommandHandler<any>> = new Map();

  register<T extends Command>(commandType: string, handler: CommandHandler<T>): void {
    this.handlers.set(commandType, handler);
  }

  async execute<T extends Command>(command: T): Promise<void> {
    const handler = this.handlers.get(command.constructor.name);
    if (!handler) {
      throw new Error(`No handler registered for command: ${command.constructor.name}`);
    }

    await handler.handle(command);
  }
}

// Query Bus
class QueryBus {
  private handlers: Map<string, QueryHandler<any, any>> = new Map();

  register<T extends Query, R>(queryType: string, handler: QueryHandler<T, R>): void {
    this.handlers.set(queryType, handler);
  }

  async execute<T extends Query, R>(query: T): Promise<R> {
    const handler = this.handlers.get(query.constructor.name);
    if (!handler) {
      throw new Error(`No handler registered for query: ${query.constructor.name}`);
    }

    return await handler.handle(query);
  }
}

// Command Handler
class CreateUserCommandHandler implements CommandHandler<CreateUserCommand> {
  constructor(private eventStore: EventStore) {}

  async handle(command: CreateUserCommand): Promise<void> {
    const user = new User(command.userId);
    user.createUser(command.email, command.profile);
    
    const events = user.getUncommittedEvents();
    for (const event of events) {
      await this.eventStore.appendEvent(event);
    }
    user.markEventsAsCommitted();
  }
}

// Query Handler
class GetUserQueryHandler implements QueryHandler<GetUserQuery, UserDTO> {
  constructor(private userReadModel: UserReadModel) {}

  async handle(query: GetUserQuery): Promise<UserDTO> {
    return this.userReadModel.findById(query.userId);
  }
}
```

---

## 🔄 Data Synchronization

### **Outbox Pattern**

```typescript
// Outbox Pattern Implementation
class OutboxService {
  private outbox: OutboxMessage[] = [];
  private processing: boolean = false;

  async addToOutbox(message: OutboxMessage): Promise<void> {
    this.outbox.push(message);
    
    if (!this.processing) {
      this.processOutbox();
    }
  }

  private async processOutbox(): Promise<void> {
    this.processing = true;
    
    while (this.outbox.length > 0) {
      const message = this.outbox.shift();
      if (message) {
        try {
          await this.publishMessage(message);
          await this.markAsProcessed(message.id);
        } catch (error) {
          console.error('Failed to process outbox message:', error);
          // Re-add to outbox for retry
          this.outbox.unshift(message);
          break;
        }
      }
    }
    
    this.processing = false;
  }

  private async publishMessage(message: OutboxMessage): Promise<void> {
    // Publish to message queue
    await this.messageQueue.publish(message.channel, message.data);
  }

  private async markAsProcessed(messageId: string): Promise<void> {
    // Mark message as processed in database
    await this.outboxRepository.markAsProcessed(messageId);
  }
}

interface OutboxMessage {
  id: string;
  channel: string;
  data: any;
  timestamp: Date;
  processed: boolean;
}
```

---

## 🔗 Próximos Pasos

### **Después de dominar Data Consistency:**
- [Saga Pattern Advanced](07-saga-pattern-advanced.md)
- [Exercises](08-exercises.md)

---

*Contenido del Módulo 9: Arquitectura de Microservicios Avanzada*  
*Archivo: 06-data-consistency.md*
