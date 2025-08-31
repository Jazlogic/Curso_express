# 🎯 Event-Driven Architecture

## 🎯 Objetivo

Implementar arquitecturas orientadas a eventos con event sourcing, CQRS y patrones de comunicación asíncrona para microservicios escalables.

---

## 🔍 ¿Qué es Event-Driven Architecture?

### **Definición**

La arquitectura orientada a eventos es un patrón donde los componentes del sistema se comunican a través de eventos, permitiendo desacoplamiento y escalabilidad.

### **Ventajas**

- **Desacoplamiento**: Los servicios no conocen entre sí
- **Escalabilidad**: Cada servicio puede escalar independientemente
- **Resiliencia**: Los fallos no se propagan en cascada
- **Flexibilidad**: Fácil agregar nuevos consumidores de eventos

---

## 🏗️ Event Sourcing

### **Concepto Básico**

Event Sourcing almacena todos los cambios como una secuencia de eventos en lugar de solo el estado final.

```typescript
// Event Store Implementation
interface Event {
  id: string;
  aggregateId: string;
  type: string;
  data: any;
  timestamp: Date;
  version: number;
}

class EventStore {
  private events: Event[] = [];

  async appendEvent(event: Event): Promise<void> {
    event.version = this.getNextVersion(event.aggregateId);
    this.events.push(event);
  }

  async getEvents(aggregateId: string): Promise<Event[]> {
    return this.events.filter(e => e.aggregateId === aggregateId);
  }

  private getNextVersion(aggregateId: string): number {
    const existingEvents = this.events.filter(e => e.aggregateId === aggregateId);
    return existingEvents.length + 1;
  }
}
```

### **Aggregate con Event Sourcing**

```typescript
// User Aggregate
class User {
  private id: string;
  private email: string;
  private profile: UserProfile;
  private uncommittedEvents: Event[] = [];

  constructor(id: string) {
    this.id = id;
    this.email = '';
    this.profile = { firstName: '', lastName: '' };
  }

  static fromEvents(events: Event[]): User {
    const user = new User('');
    events.forEach(event => user.apply(event));
    return user;
  }

  createUser(email: string, profile: UserProfile): void {
    this.apply({
      id: uuid(),
      aggregateId: this.id,
      type: 'UserCreated',
      data: { email, profile },
      timestamp: new Date(),
      version: 0
    });
  }

  updateProfile(profile: Partial<UserProfile>): void {
    this.apply({
      id: uuid(),
      aggregateId: this.id,
      type: 'ProfileUpdated',
      data: profile,
      timestamp: new Date(),
      version: 0
    });
  }

  private apply(event: Event): void {
    switch (event.type) {
      case 'UserCreated':
        this.email = event.data.email;
        this.profile = event.data.profile;
        break;
      case 'ProfileUpdated':
        this.profile = { ...this.profile, ...event.data };
        break;
    }
    this.uncommittedEvents.push(event);
  }

  getUncommittedEvents(): Event[] {
    return this.uncommittedEvents;
  }

  markEventsAsCommitted(): void {
    this.uncommittedEvents = [];
  }
}
```

---

## 📊 CQRS (Command Query Responsibility Segregation)

### **Separación de Comandos y Consultas**

CQRS separa las operaciones de lectura y escritura en diferentes modelos.

```typescript
// Command Handler
class CreateUserCommandHandler {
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
class UserQueryHandler {
  constructor(private userReadModel: UserReadModel) {}

  async getUserById(userId: string): Promise<UserDTO> {
    return this.userReadModel.findById(userId);
  }

  async searchUsers(query: string): Promise<UserDTO[]> {
    return this.userReadModel.search(query);
  }
}
```

### **Read Model**

```typescript
// User Read Model
class UserReadModel {
  private users: Map<string, UserDTO> = new Map();

  async handleEvent(event: Event): Promise<void> {
    switch (event.type) {
      case 'UserCreated':
        this.users.set(event.aggregateId, {
          id: event.aggregateId,
          email: event.data.email,
          profile: event.data.profile
        });
        break;
      case 'ProfileUpdated':
        const user = this.users.get(event.aggregateId);
        if (user) {
          user.profile = { ...user.profile, ...event.data };
        }
        break;
    }
  }

  async findById(userId: string): Promise<UserDTO | undefined> {
    return this.users.get(userId);
  }

  async search(query: string): Promise<UserDTO[]> {
    return Array.from(this.users.values()).filter(user =>
      user.email.includes(query) ||
      user.profile.firstName.includes(query) ||
      user.profile.lastName.includes(query)
    );
  }
}
```

---

## 🔄 Event Handlers

### **Event Handler Implementation**

```typescript
// Event Handler Base
abstract class EventHandler<T extends Event> {
  abstract handle(event: T): Promise<void>;
}

// User Created Event Handler
class UserCreatedEventHandler extends EventHandler<UserCreatedEvent> {
  constructor(
    private emailService: EmailService,
    private notificationService: NotificationService
  ) {
    super();
  }

  async handle(event: UserCreatedEvent): Promise<void> {
    // Send welcome email
    await this.emailService.sendWelcomeEmail(event.data.email);
    
    // Send notification
    await this.notificationService.sendWelcomeNotification(event.aggregateId);
  }
}

// Profile Updated Event Handler
class ProfileUpdatedEventHandler extends EventHandler<ProfileUpdatedEvent> {
  constructor(private auditService: AuditService) {
    super();
  }

  async handle(event: ProfileUpdatedEvent): Promise<void> {
    // Log audit trail
    await this.auditService.logProfileUpdate(
      event.aggregateId,
      event.data,
      event.timestamp
    );
  }
}
```

### **Event Bus**

```typescript
// Event Bus Implementation
class EventBus {
  private handlers: Map<string, EventHandler<any>[]> = new Map();

  register<T extends Event>(eventType: string, handler: EventHandler<T>): void {
    if (!this.handlers.has(eventType)) {
      this.handlers.set(eventType, []);
    }
    this.handlers.get(eventType)!.push(handler);
  }

  async publish(event: Event): Promise<void> {
    const handlers = this.handlers.get(event.type) || [];
    
    const promises = handlers.map(handler => 
      handler.handle(event).catch(error => {
        console.error(`Error handling event ${event.type}:`, error);
      })
    );
    
    await Promise.all(promises);
  }
}
```

---

## 🚀 Message Queue Implementation

### **Redis Pub/Sub**

```typescript
// Redis Event Bus
class RedisEventBus {
  private redis: Redis;
  private handlers: Map<string, EventHandler<any>[]> = new Map();

  constructor() {
    this.redis = new Redis({
      host: process.env.REDIS_HOST || 'localhost',
      port: parseInt(process.env.REDIS_PORT || '6379')
    });
  }

  async publish(event: Event): Promise<void> {
    await this.redis.publish('events', JSON.stringify(event));
  }

  async subscribe(): Promise<void> {
    const subscriber = new Redis({
      host: process.env.REDIS_HOST || 'localhost',
      port: parseInt(process.env.REDIS_PORT || '6379')
    });

    subscriber.subscribe('events', (err) => {
      if (err) {
        console.error('Failed to subscribe:', err);
        return;
      }
    });

    subscriber.on('message', async (channel, message) => {
      try {
        const event: Event = JSON.parse(message);
        await this.handleEvent(event);
      } catch (error) {
        console.error('Failed to process event:', error);
      }
    });
  }

  private async handleEvent(event: Event): Promise<void> {
    const handlers = this.handlers.get(event.type) || [];
    
    const promises = handlers.map(handler => 
      handler.handle(event).catch(error => {
        console.error(`Error handling event ${event.type}:`, error);
      })
    );
    
    await Promise.all(promises);
  }

  register<T extends Event>(eventType: string, handler: EventHandler<T>): void {
    if (!this.handlers.has(eventType)) {
      this.handlers.set(eventType, []);
    }
    this.handlers.get(eventType)!.push(handler);
  }
}
```

---

## 🔗 Próximos Pasos

### **Después de dominar Event-Driven Architecture:**
- [API Gateway Patterns](04-api-gateway-patterns.md)
- [Communication Patterns](05-communication-patterns.md)

---

*Contenido del Módulo 9: Arquitectura de Microservicios Avanzada*  
*Archivo: 03-event-driven-architecture.md*
