# 📅 Event Sourcing y Event Store

## 🎯 Objetivo

Implementar Event Sourcing en aplicaciones Express.js para mantener un historial completo de todos los cambios en el sistema, permitiendo auditoría, debugging y reconstrucción de estado.

---

## 🚀 ¿Qué es Event Sourcing?

### **Definición**
Event Sourcing es un patrón arquitectónico donde todos los cambios en el estado de la aplicación se almacenan como una secuencia de eventos. En lugar de almacenar solo el estado actual, se mantiene un historial completo de todos los eventos que han ocurrido.

### **Beneficios**
✅ **Auditoría completa** - Historial de todos los cambios  
✅ **Debugging avanzado** - Reconstrucción de cualquier punto en el tiempo  
✅ **Temporal queries** - Consultas sobre el estado en momentos específicos  
✅ **Escalabilidad** - Separación de lecturas y escrituras  
✅ **Resiliencia** - Recuperación de fallos mediante replay de eventos  

---

## 🏗️ Componentes de Event Sourcing

### **1. Domain Events (Eventos de Dominio)**

```typescript
// src/domain/events/DomainEvent.ts
export abstract class DomainEvent {
  public readonly eventId: string;
  public readonly aggregateId: string;
  public readonly version: number;
  public readonly timestamp: Date;
  public readonly correlationId: string;
  public readonly causationId: string;

  constructor(
    aggregateId: string,
    version: number,
    correlationId?: string,
    causationId?: string
  ) {
    this.eventId = this.generateEventId();
    this.aggregateId = aggregateId;
    this.version = version;
    this.timestamp = new Date();
    this.correlationId = correlationId || this.eventId;
    this.causationId = causationId || this.eventId;
  }

  private generateEventId(): string {
    return `evt_${Date.now()}_${Math.random().toString(36).substr(2, 9)}`;
  }

  abstract getEventType(): string;
}

// src/domain/events/user/UserCreatedEvent.ts
export class UserCreatedEvent extends DomainEvent {
  constructor(
    aggregateId: string,
    public readonly email: string,
    public readonly name: string,
    public readonly role: string,
    version: number,
    correlationId?: string,
    causationId?: string
  ) {
    super(aggregateId, version, correlationId, causationId);
  }

  getEventType(): string {
    return 'UserCreatedEvent';
  }
}

// src/domain/events/user/UserUpdatedEvent.ts
export class UserUpdatedEvent extends DomainEvent {
  constructor(
    aggregateId: string,
    public readonly changes: UserChanges,
    version: number,
    correlationId?: string,
    causationId?: string
  ) {
    super(aggregateId, version, correlationId, causationId);
  }

  getEventType(): string {
    return 'UserUpdatedEvent';
  }
}

// src/domain/events/user/UserDeletedEvent.ts
export class UserDeletedEvent extends DomainEvent {
  constructor(
    aggregateId: string,
    public readonly reason: string,
    version: number,
    correlationId?: string,
    causationId?: string
  ) {
    super(aggregateId, version, correlationId, causationId);
  }

  getEventType(): string {
    return 'UserDeletedEvent';
  }
}

// src/domain/events/user/UserRoleChangedEvent.ts
export class UserRoleChangedEvent extends DomainEvent {
  constructor(
    aggregateId: string,
    public readonly oldRole: string,
    public readonly newRole: string,
    public readonly changedBy: string,
    version: number,
    correlationId?: string,
    causationId?: string
  ) {
    super(aggregateId, version, correlationId, causationId);
  }

  getEventType(): string {
    return 'UserRoleChangedEvent';
  }
}
```

### **2. Event Store (Almacén de Eventos)**

```typescript
// src/infrastructure/events/EventStore.ts
export interface EventStore {
  appendEvents(streamId: string, events: DomainEvent[], expectedVersion: number): Promise<void>;
  getEvents(streamId: string, fromVersion?: number): Promise<DomainEvent[]>;
  getEventsByType(eventType: string): Promise<DomainEvent[]>;
  getEventsByAggregateId(aggregateId: string): Promise<DomainEvent[]>;
  getEventsByCorrelationId(correlationId: string): Promise<DomainEvent[]>;
  getEventStreams(): Promise<string[]>;
  deleteStream(streamId: string): Promise<void>;
}

// src/infrastructure/events/MongoEventStore.ts
export class MongoEventStore implements EventStore {
  constructor(
    private readonly eventCollection: Collection,
    private readonly logger: Logger
  ) {}

  async appendEvents(streamId: string, events: DomainEvent[], expectedVersion: number): Promise<void> {
    const session = this.eventCollection.conn.startSession();
    
    try {
      await session.withTransaction(async () => {
        // 1. Verificar versión esperada
        const lastEvent = await this.eventCollection
          .findOne({ streamId }, { sort: { version: -1 } });
        
        if (lastEvent && lastEvent.version !== expectedVersion) {
          throw new ConcurrencyError(
            `Expected version ${expectedVersion}, but got ${lastEvent.version}`
          );
        }

        // 2. Preparar documentos de eventos
        const eventDocuments = events.map((event, index) => ({
          streamId,
          version: expectedVersion + index + 1,
          eventType: event.getEventType(),
          eventData: this.serializeEvent(event),
          aggregateId: event.aggregateId,
          correlationId: event.correlationId,
          causationId: event.causationId,
          timestamp: event.timestamp,
          metadata: {
            eventId: event.eventId,
            aggregateType: this.getAggregateType(event),
            userId: this.extractUserId(event),
            source: 'api'
          }
        }));

        // 3. Insertar eventos
        await this.eventCollection.insertMany(eventDocuments, { session });
        
        this.logger.info('Events appended successfully', {
          streamId,
          eventCount: events.length,
          fromVersion: expectedVersion + 1,
          toVersion: expectedVersion + events.length
        });
      });
    } catch (error) {
      this.logger.error('Failed to append events', {
        streamId,
        expectedVersion,
        error: error.message
      });
      throw error;
    } finally {
      await session.endSession();
    }
  }

  async getEvents(streamId: string, fromVersion: number = 0): Promise<DomainEvent[]> {
    try {
      const events = await this.eventCollection
        .find({ streamId, version: { $gt: fromVersion } })
        .sort({ version: 1 })
        .toArray();

      return events.map(event => this.deserializeEvent(event));
    } catch (error) {
      this.logger.error('Failed to get events', {
        streamId,
        fromVersion,
        error: error.message
      });
      throw new EventStoreError('Failed to retrieve events');
    }
  }

  async getEventsByType(eventType: string): Promise<DomainEvent[]> {
    try {
      const events = await this.eventCollection
        .find({ eventType })
        .sort({ timestamp: 1 })
        .toArray();

      return events.map(event => this.deserializeEvent(event));
    } catch (error) {
      this.logger.error('Failed to get events by type', {
        eventType,
        error: error.message
      });
      throw new EventStoreError('Failed to retrieve events by type');
    }
  }

  async getEventsByAggregateId(aggregateId: string): Promise<DomainEvent[]> {
    try {
      const events = await this.eventCollection
        .find({ aggregateId })
        .sort({ version: 1 })
        .toArray();

      return events.map(event => this.deserializeEvent(event));
    } catch (error) {
      this.logger.error('Failed to get events by aggregate id', {
        aggregateId,
        error: error.message
      });
      throw new EventStoreError('Failed to retrieve events by aggregate id');
    }
  }

  async getEventsByCorrelationId(correlationId: string): Promise<DomainEvent[]> {
    try {
      const events = await this.eventCollection
        .find({ correlationId })
        .sort({ timestamp: 1 })
        .toArray();

      return events.map(event => this.deserializeEvent(event));
    } catch (error) {
      this.logger.error('Failed to get events by correlation id', {
        correlationId,
        error: error.message
      });
      throw new EventStoreError('Failed to retrieve events by correlation id');
    }
  }

  async getEventStreams(): Promise<string[]> {
    try {
      const streams = await this.eventCollection
        .distinct('streamId');
      
      return streams;
    } catch (error) {
      this.logger.error('Failed to get event streams', { error: error.message });
      throw new EventStoreError('Failed to retrieve event streams');
    }
  }

  async deleteStream(streamId: string): Promise<void> {
    try {
      await this.eventCollection.deleteMany({ streamId });
      this.logger.info('Event stream deleted', { streamId });
    } catch (error) {
      this.logger.error('Failed to delete event stream', {
        streamId,
        error: error.message
      });
      throw new EventStoreError('Failed to delete event stream');
    }
  }

  private serializeEvent(event: DomainEvent): any {
    // Serialización personalizada del evento
    const serialized = { ...event };
    delete serialized.eventId;
    delete serialized.aggregateId;
    delete serialized.version;
    delete serialized.timestamp;
    delete serialized.correlationId;
    delete serialized.causationId;
    return serialized;
  }

  private deserializeEvent(eventDocument: any): DomainEvent {
    try {
      const EventClass = this.getEventClass(eventDocument.eventType);
      const event = Object.assign(new EventClass(), eventDocument.eventData);
      
      // Restaurar propiedades del evento
      Object.defineProperty(event, 'eventId', { value: eventDocument.eventId });
      Object.defineProperty(event, 'aggregateId', { value: eventDocument.aggregateId });
      Object.defineProperty(event, 'version', { value: eventDocument.version });
      Object.defineProperty(event, 'timestamp', { value: eventDocument.timestamp });
      Object.defineProperty(event, 'correlationId', { value: eventDocument.correlationId });
      Object.defineProperty(event, 'causationId', { value: eventDocument.causationId });
      
      return event;
    } catch (error) {
      this.logger.error('Failed to deserialize event', {
        eventType: eventDocument.eventType,
        error: error.message
      });
      throw new EventDeserializationError('Failed to deserialize event');
    }
  }

  private getEventClass(eventType: string): any {
    const eventMap: { [key: string]: any } = {
      'UserCreatedEvent': UserCreatedEvent,
      'UserUpdatedEvent': UserUpdatedEvent,
      'UserDeletedEvent': UserDeletedEvent,
      'UserRoleChangedEvent': UserRoleChangedEvent
    };

    const EventClass = eventMap[eventType];
    if (!EventClass) {
      throw new Error(`Unknown event type: ${eventType}`);
    }

    return EventClass;
  }

  private getAggregateType(event: DomainEvent): string {
    return event.constructor.name.replace('Event', '');
  }

  private extractUserId(event: DomainEvent): string | null {
    // Extraer ID del usuario que realizó la acción
    if ('changedBy' in event) {
      return (event as any).changedBy;
    }
    return null;
  }
}
```

### **3. Event Sourced Aggregates (Agregados con Event Sourcing)**

```typescript
// src/domain/aggregates/EventSourcedAggregate.ts
export abstract class EventSourcedAggregate<TId> {
  private uncommittedEvents: DomainEvent[] = [];
  private version: number = 0;

  constructor(public readonly id: TId) {}

  protected apply(event: DomainEvent): void {
    this.handleEvent(event);
    this.uncommittedEvents.push(event);
    this.version++;
  }

  protected abstract handleEvent(event: DomainEvent): void;

  getUncommittedEvents(): DomainEvent[] {
    return [...this.uncommittedEvents];
  }

  markEventsAsCommitted(): void {
    this.uncommittedEvents = [];
  }

  getVersion(): number {
    return this.version;
  }

  loadFromHistory(events: DomainEvent[]): void {
    events.forEach(event => {
      this.handleEvent(event);
      this.version = event.version;
    });
  }

  protected raiseEvent(event: DomainEvent): void {
    this.apply(event);
  }
}

// src/domain/aggregates/User.ts
export class User extends EventSourcedAggregate<UserId> {
  private email: Email;
  private name: UserName;
  private role: UserRole;
  private isActive: boolean;
  private createdAt: Date;
  private updatedAt: Date;

  private constructor(id: UserId) {
    super(id);
  }

  // Factory method
  static create(
    email: Email,
    name: UserName,
    role: UserRole = UserRole.USER
  ): User {
    const user = new User(UserId.generate());
    
    user.raiseEvent(new UserCreatedEvent(
      user.id.value,
      email.value,
      name.value,
      role.value,
      user.version + 1
    ));

    return user;
  }

  // Reconstruir desde eventos
  static reconstruct(id: UserId, events: DomainEvent[]): User {
    const user = new User(id);
    user.loadFromHistory(events);
    return user;
  }

  // Métodos de negocio
  updateProfile(name: UserName, email: Email): void {
    if (!this.isActive) {
      throw new BusinessRuleError('Cannot update inactive user');
    }

    this.raiseEvent(new UserUpdatedEvent(
      this.id.value,
      { name: name.value, email: email.value },
      this.version + 1
    ));
  }

  changeRole(newRole: UserRole, changedBy: string): void {
    if (!this.isActive) {
      throw new BusinessRuleError('Cannot change role of inactive user');
    }

    if (this.role.equals(newRole)) {
      return; // No change needed
    }

    this.raiseEvent(new UserRoleChangedEvent(
      this.id.value,
      this.role.value,
      newRole.value,
      changedBy,
      this.version + 1
    ));
  }

  deactivate(reason: string): void {
    if (!this.isActive) {
      return; // Already inactive
    }

    this.raiseEvent(new UserDeletedEvent(
      this.id.value,
      reason,
      this.version + 1
    ));
  }

  // Event handlers
  protected handleEvent(event: DomainEvent): void {
    if (event instanceof UserCreatedEvent) {
      this.handleUserCreated(event);
    } else if (event instanceof UserUpdatedEvent) {
      this.handleUserUpdated(event);
    } else if (event instanceof UserRoleChangedEvent) {
      this.handleUserRoleChanged(event);
    } else if (event instanceof UserDeletedEvent) {
      this.handleUserDeleted(event);
    }
  }

  private handleUserCreated(event: UserCreatedEvent): void {
    this.email = new Email(event.email);
    this.name = new UserName(event.name);
    this.role = UserRole.fromValue(event.role);
    this.isActive = true;
    this.createdAt = event.timestamp;
    this.updatedAt = event.timestamp;
  }

  private handleUserUpdated(event: UserUpdatedEvent): void {
    if (event.changes.name) {
      this.name = new UserName(event.changes.name);
    }
    if (event.changes.email) {
      this.email = new Email(event.changes.email);
    }
    this.updatedAt = event.timestamp;
  }

  private handleUserRoleChanged(event: UserRoleChangedEvent): void {
    this.role = UserRole.fromValue(event.newRole);
    this.updatedAt = event.timestamp;
  }

  private handleUserDeleted(event: UserDeletedEvent): void {
    this.isActive = false;
    this.updatedAt = event.timestamp;
  }

  // Getters
  getEmail(): Email { return this.email; }
  getName(): UserName { return this.name; }
  getRole(): UserRole { return this.role; }
  isUserActive(): boolean { return this.isActive; }
  getCreatedAt(): Date { return this.createdAt; }
  getUpdatedAt(): Date { return this.updatedAt; }
}
```

### **4. Event Handlers (Manejadores de Eventos)**

```typescript
// src/application/events/UserEventHandlers.ts
export class UserEventHandlers {
  constructor(
    private readonly userReadRepository: UserReadRepository,
    private readonly userCache: UserCache,
    private readonly emailService: EmailService,
    private readonly logger: Logger,
    private readonly eventBus: EventBus
  ) {}

  @EventHandler(UserCreatedEvent)
  async handleUserCreated(event: UserCreatedEvent): Promise<void> {
    try {
      this.logger.info('Handling UserCreatedEvent', {
        userId: event.aggregateId,
        email: event.email
      });

      // 1. Actualizar modelo de lectura
      const userReadModel = new UserReadModel(
        event.aggregateId,
        event.email,
        event.name,
        event.role,
        true,
        event.timestamp,
        event.timestamp
      );

      await this.userReadRepository.save(userReadModel);

      // 2. Limpiar cache
      await this.userCache.delete(event.aggregateId);

      // 3. Enviar email de bienvenida
      await this.emailService.sendWelcomeEmail(event.email, event.name);

      // 4. Publicar evento de integración
      await this.eventBus.publish(new UserCreatedIntegrationEvent(
        event.aggregateId,
        event.email,
        event.name,
        event.role
      ));

      this.logger.info('UserCreatedEvent handled successfully', {
        userId: event.aggregateId
      });
    } catch (error) {
      this.logger.error('Failed to handle UserCreatedEvent', {
        userId: event.aggregateId,
        error: error.message
      });
      throw error;
    }
  }

  @EventHandler(UserUpdatedEvent)
  async handleUserUpdated(event: UserUpdatedEvent): Promise<void> {
    try {
      this.logger.info('Handling UserUpdatedEvent', {
        userId: event.aggregateId,
        changes: event.changes
      });

      // 1. Actualizar modelo de lectura
      const updateData: Partial<UserReadModel> = {
        updatedAt: event.timestamp
      };

      if (event.changes.name) {
        updateData.name = event.changes.name;
      }

      if (event.changes.email) {
        updateData.email = event.changes.email;
      }

      await this.userReadRepository.update(event.aggregateId, updateData);

      // 2. Limpiar cache
      await this.userCache.delete(event.aggregateId);

      // 3. Publicar evento de integración
      await this.eventBus.publish(new UserUpdatedIntegrationEvent(
        event.aggregateId,
        event.changes
      ));

      this.logger.info('UserUpdatedEvent handled successfully', {
        userId: event.aggregateId
      });
    } catch (error) {
      this.logger.error('Failed to handle UserUpdatedEvent', {
        userId: event.aggregateId,
        error: error.message
      });
      throw error;
    }
  }

  @EventHandler(UserRoleChangedEvent)
  async handleUserRoleChanged(event: UserRoleChangedEvent): Promise<void> {
    try {
      this.logger.info('Handling UserRoleChangedEvent', {
        userId: event.aggregateId,
        oldRole: event.oldRole,
        newRole: event.newRole,
        changedBy: event.changedBy
      });

      // 1. Actualizar modelo de lectura
      await this.userReadRepository.update(event.aggregateId, {
        role: event.newRole,
        updatedAt: event.timestamp
      });

      // 2. Limpiar cache
      await this.userCache.delete(event.aggregateId);

      // 3. Enviar notificación de cambio de rol
      await this.emailService.sendRoleChangeNotification(
        event.aggregateId,
        event.oldRole,
        event.newRole
      );

      // 4. Publicar evento de integración
      await this.eventBus.publish(new UserRoleChangedIntegrationEvent(
        event.aggregateId,
        event.oldRole,
        event.newRole,
        event.changedBy
      ));

      this.logger.info('UserRoleChangedEvent handled successfully', {
        userId: event.aggregateId
      });
    } catch (error) {
      this.logger.error('Failed to handle UserRoleChangedEvent', {
        userId: event.aggregateId,
        error: error.message
      });
      throw error;
    }
  }

  @EventHandler(UserDeletedEvent)
  async handleUserDeleted(event: UserDeletedEvent): Promise<void> {
    try {
      this.logger.info('Handling UserDeletedEvent', {
        userId: event.aggregateId,
        reason: event.reason
      });

      // 1. Marcar como inactivo en modelo de lectura
      await this.userReadRepository.update(event.aggregateId, {
        isActive: false,
        updatedAt: event.timestamp
      });

      // 2. Limpiar cache
      await this.userCache.delete(event.aggregateId);

      // 3. Publicar evento de integración
      await this.eventBus.publish(new UserDeletedIntegrationEvent(
        event.aggregateId,
        event.reason
      ));

      this.logger.info('UserDeletedEvent handled successfully', {
        userId: event.aggregateId
      });
    } catch (error) {
      this.logger.error('Failed to handle UserDeletedEvent', {
        userId: event.aggregateId,
        error: error.message
      });
      throw error;
    }
  }
}
```

---

## 🔄 Snapshots y Optimización

### **1. Snapshot Strategy**

```typescript
// src/infrastructure/events/SnapshotStrategy.ts
export interface SnapshotStrategy {
  shouldCreateSnapshot(aggregate: EventSourcedAggregate<any>): boolean;
  createSnapshot(aggregate: EventSourcedAggregate<any>): Snapshot;
  applySnapshot(aggregate: EventSourcedAggregate<any>, snapshot: Snapshot): void;
}

export class VersionBasedSnapshotStrategy implements SnapshotStrategy {
  constructor(private readonly snapshotInterval: number = 100) {}

  shouldCreateSnapshot(aggregate: EventSourcedAggregate<any>): boolean {
    return aggregate.getVersion() % this.snapshotInterval === 0;
  }

  createSnapshot(aggregate: EventSourcedAggregate<any>): Snapshot {
    return {
      aggregateId: aggregate.id.value,
      version: aggregate.getVersion(),
      state: this.serializeAggregate(aggregate),
      timestamp: new Date()
    };
  }

  applySnapshot(aggregate: EventSourcedAggregate<any>, snapshot: Snapshot): void {
    this.deserializeAggregate(aggregate, snapshot.state);
    Object.defineProperty(aggregate, 'version', { value: snapshot.version });
  }

  private serializeAggregate(aggregate: EventSourcedAggregate<any>): any {
    // Serialización del estado del agregado
    if (aggregate instanceof User) {
      return {
        email: aggregate.getEmail().value,
        name: aggregate.getName().value,
        role: aggregate.getRole().value,
        isActive: aggregate.isUserActive(),
        createdAt: aggregate.getCreatedAt(),
        updatedAt: aggregate.getUpdatedAt()
      };
    }
    return {};
  }

  private deserializeAggregate(aggregate: EventSourcedAggregate<any>, state: any): void {
    // Deserialización del estado del agregado
    if (aggregate instanceof User) {
      Object.defineProperty(aggregate, 'email', { value: new Email(state.email) });
      Object.defineProperty(aggregate, 'name', { value: new UserName(state.name) });
      Object.defineProperty(aggregate, 'role', { value: UserRole.fromValue(state.role) });
      Object.defineProperty(aggregate, 'isActive', { value: state.isActive });
      Object.defineProperty(aggregate, 'createdAt', { value: state.createdAt });
      Object.defineProperty(aggregate, 'updatedAt', { value: state.updatedAt });
    }
  }
}

// src/infrastructure/events/SnapshotStore.ts
export interface SnapshotStore {
  save(snapshot: Snapshot): Promise<void>;
  getLatest(aggregateId: string): Promise<Snapshot | null>;
  getByVersion(aggregateId: string, version: number): Promise<Snapshot | null>;
}

export class MongoSnapshotStore implements SnapshotStore {
  constructor(
    private readonly snapshotCollection: Collection,
    private readonly logger: Logger
  ) {}

  async save(snapshot: Snapshot): Promise<void> {
    try {
      await this.snapshotCollection.replaceOne(
        { aggregateId: snapshot.aggregateId },
        snapshot,
        { upsert: true }
      );

      this.logger.info('Snapshot saved successfully', {
        aggregateId: snapshot.aggregateId,
        version: snapshot.version
      });
    } catch (error) {
      this.logger.error('Failed to save snapshot', {
        aggregateId: snapshot.aggregateId,
        error: error.message
      });
      throw new SnapshotStoreError('Failed to save snapshot');
    }
  }

  async getLatest(aggregateId: string): Promise<Snapshot | null> {
    try {
      const snapshot = await this.snapshotCollection
        .findOne({ aggregateId }, { sort: { version: -1 } });

      return snapshot;
    } catch (error) {
      this.logger.error('Failed to get latest snapshot', {
        aggregateId,
        error: error.message
      });
      throw new SnapshotStoreError('Failed to retrieve snapshot');
    }
  }

  async getByVersion(aggregateId: string, version: number): Promise<Snapshot | null> {
    try {
      const snapshot = await this.snapshotCollection
        .findOne({ aggregateId, version });

      return snapshot;
    } catch (error) {
      this.logger.error('Failed to get snapshot by version', {
        aggregateId,
        version,
        error: error.message
      });
      throw new SnapshotStoreError('Failed to retrieve snapshot');
    }
  }
}
```

---

## 🧪 Testing de Event Sourcing

### **Testing de Agregados con Event Sourcing**

```typescript
// tests/domain/aggregates/User.test.ts
import { User } from '../../../src/domain/aggregates/User';
import { Email } from '../../../src/domain/value-objects/Email';
import { UserName } from '../../../src/domain/value-objects/UserName';
import { UserRole } from '../../../src/domain/value-objects/UserRole';
import { UserCreatedEvent } from '../../../src/domain/events/user/UserCreatedEvent';
import { UserUpdatedEvent } from '../../../src/domain/events/user/UserUpdatedEvent';
import { UserRoleChangedEvent } from '../../../src/domain/events/user/UserRoleChangedEvent';
import { UserDeletedEvent } from '../../../src/domain/events/user/UserDeletedEvent';

describe('User Aggregate with Event Sourcing', () => {
  let email: Email;
  let name: UserName;
  let role: UserRole;

  beforeEach(() => {
    email = new Email('test@example.com');
    name = new UserName('Test User');
    role = UserRole.USER;
  });

  describe('Creation', () => {
    test('should create user and raise UserCreatedEvent', () => {
      // Act
      const user = User.create(email, name, role);

      // Assert
      expect(user.getEmail()).toBe(email);
      expect(user.getName()).toBe(name);
      expect(user.getRole()).toBe(role);
      expect(user.isUserActive()).toBe(true);
      expect(user.getVersion()).toBe(1);

      const events = user.getUncommittedEvents();
      expect(events).toHaveLength(1);
      expect(events[0]).toBeInstanceOf(UserCreatedEvent);
      expect(events[0].aggregateId).toBe(user.id.value);
    });
  });

  describe('Event Handling', () => {
    test('should handle UserCreatedEvent correctly', () => {
      // Arrange
      const user = new User(UserId.generate());
      const event = new UserCreatedEvent(
        user.id.value,
        email.value,
        name.value,
        role.value,
        1
      );

      // Act
      user.loadFromHistory([event]);

      // Assert
      expect(user.getEmail()).toBe(email);
      expect(user.getName()).toBe(name);
      expect(user.getRole()).toBe(role);
      expect(user.isUserActive()).toBe(true);
      expect(user.getVersion()).toBe(1);
    });

    test('should handle UserUpdatedEvent correctly', () => {
      // Arrange
      const user = User.create(email, name, role);
      const newName = new UserName('Updated Name');
      const newEmail = new Email('updated@example.com');

      // Act
      user.updateProfile(newName, newEmail);

      // Assert
      expect(user.getName()).toBe(newName);
      expect(user.getEmail()).toBe(newEmail);
      expect(user.getVersion()).toBe(2);

      const events = user.getUncommittedEvents();
      expect(events).toHaveLength(2); // Created + Updated
      expect(events[1]).toBeInstanceOf(UserUpdatedEvent);
    });
  });

  describe('Reconstruction from Events', () => {
    test('should reconstruct user from event history', () => {
      // Arrange
      const userId = UserId.generate();
      const events = [
        new UserCreatedEvent(userId.value, email.value, name.value, role.value, 1),
        new UserUpdatedEvent(userId.value, { name: 'Updated Name' }, 2),
        new UserRoleChangedEvent(userId.value, role.value, 'admin', 'admin@example.com', 3)
      ];

      // Act
      const user = User.reconstruct(userId, events);

      // Assert
      expect(user.getEmail()).toBe(email);
      expect(user.getName().value).toBe('Updated Name');
      expect(user.getRole().value).toBe('admin');
      expect(user.getVersion()).toBe(3);
      expect(user.getUncommittedEvents()).toHaveLength(0);
    });
  });

  describe('Business Rules', () => {
    test('should not allow updates for inactive users', () => {
      // Arrange
      const user = User.create(email, name, role);
      user.deactivate('Test deactivation');

      // Act & Assert
      expect(() => {
        user.updateProfile(new UserName('New Name'), new Email('new@example.com'));
      }).toThrow('Cannot update inactive user');
    });

    test('should not allow role changes for inactive users', () => {
      // Arrange
      const user = User.create(email, name, role);
      user.deactivate('Test deactivation');

      // Act & Assert
      expect(() => {
        user.changeRole(UserRole.ADMIN, 'admin@example.com');
      }).toThrow('Cannot change role of inactive user');
    });
  });
});
```

---

## 📚 Próximos Pasos

### **Después de implementar Event Sourcing:**

1. ✅ **Domain events** implementados
2. ✅ **Event store** implementado
3. ✅ **Event sourced aggregates** implementados
4. ✅ **Event handlers** implementados
5. ✅ **Snapshots** implementados

### **Próximo paso:**
- [Implementar Patrones de Microservicios](06-microservices-patterns.md)

---

## 🔗 Recursos Adicionales

### **Documentación:**
- [Event Sourcing](https://martinfowler.com/eaaDev/EventSourcing.html)
- [Event Store](https://eventstore.com/docs/getting-started/)
- [CQRS with Event Sourcing](https://docs.microsoft.com/en-us/azure/architecture/patterns/cqrs)
- [Event Sourcing Best Practices](https://eventstore.com/docs/event-sourcing/)

---

*Contenido del Módulo 7: Arquitectura Empresarial*
*Archivo: 05-event-sourcing.md*
