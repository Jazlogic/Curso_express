# 🗄️ Integración con Bases de Datos

## 🎯 Objetivo

Aprender a integrar diferentes tipos de bases de datos (MongoDB y PostgreSQL) con Express.js, configurar conexiones y manejar entornos de desarrollo y producción.

---

## 🚀 Introducción a Bases de Datos

### **¿Qué es una Base de Datos?**

Una base de datos es un sistema organizado para almacenar, gestionar y recuperar información de manera eficiente. En el contexto de aplicaciones web, las bases de datos son fundamentales para:

- **Persistencia de datos** - Mantener información entre sesiones
- **Escalabilidad** - Manejar grandes volúmenes de información
- **Integridad** - Garantizar consistencia y validez de los datos
- **Rendimiento** - Optimizar consultas y operaciones

### **Tipos de Bases de Datos**

#### **1. Bases de Datos Relacionales (SQL)**
- **PostgreSQL** - Base de datos relacional avanzada y open source
- **MySQL** - Sistema de gestión de bases de datos relacionales
- **SQLite** - Base de datos ligera y embebida

#### **2. Bases de Datos NoSQL**
- **MongoDB** - Base de datos de documentos orientada a objetos
- **Redis** - Base de datos en memoria para caché y sesiones
- **Cassandra** - Base de datos distribuida de alto rendimiento

---

## 🎯 MongoDB - Base de Datos NoSQL

### **¿Qué es MongoDB?**

MongoDB es una base de datos NoSQL orientada a documentos que almacena datos en formato JSON flexible. Es ideal para:

- **Aplicaciones web modernas** con esquemas flexibles
- **Big Data** y análisis de datos
- **Desarrollo rápido** sin esquemas rígidos
- **Escalabilidad horizontal** automática

### **Ventajas de MongoDB**

✅ **Flexibilidad de esquema** - No requiere estructura fija  
✅ **Escalabilidad horizontal** - Distribución automática de datos  
✅ **Alto rendimiento** - Optimizado para operaciones de lectura/escritura  
✅ **Soporte nativo JSON** - Integración natural con JavaScript  
✅ **Comunidad activa** - Gran cantidad de recursos y librerías  

### **Desventajas de MongoDB**

❌ **Consistencia eventual** - No garantiza ACID completo  
❌ **Uso de memoria** - Requiere más RAM que bases relacionales  
❌ **Consultas complejas** - Limitaciones en joins y transacciones  
❌ **Curva de aprendizaje** - Conceptos diferentes a SQL  

---

## 🎯 PostgreSQL - Base de Datos Relacional

### **¿Qué es PostgreSQL?**

PostgreSQL es una base de datos relacional avanzada y open source que soporta estándares SQL completos. Es ideal para:

- **Aplicaciones empresariales** que requieren ACID
- **Datos estructurados** con relaciones complejas
- **Transacciones complejas** y consultas avanzadas
- **Integridad referencial** y validaciones

### **Ventajas de PostgreSQL**

✅ **ACID completo** - Garantiza consistencia de transacciones  
✅ **SQL estándar** - Soporte completo para consultas complejas  
✅ **Integridad referencial** - Claves foráneas y restricciones  
✅ **Extensibilidad** - Funciones personalizadas y tipos de datos  
✅ **Confiabilidad** - Sistema robusto y probado en producción  

### **Desventajas de PostgreSQL**

❌ **Escalabilidad horizontal** - Más compleja que NoSQL  
❌ **Rigidez de esquema** - Cambios requieren migraciones  
❌ **Recursos del sistema** - Mayor uso de CPU y memoria  
❌ **Configuración** - Requiere más tuning inicial  

---

## 🔧 Configuración del Entorno

### **1. Instalación de Dependencias**

```bash
# Instalar dependencias para MongoDB
npm install mongoose mongodb

# Instalar dependencias para PostgreSQL
npm install sequelize pg pg-hstore

# Instalar dependencias adicionales
npm install dotenv bcrypt jsonwebtoken
```

### **2. Variables de Entorno (.env)**

```bash
# Configuración de MongoDB
MONGODB_URI=mongodb://localhost:27017/ecommerce_db
MONGODB_URI_PROD=mongodb+srv://username:password@cluster.mongodb.net/ecommerce_db

# Configuración de PostgreSQL
DB_HOST=localhost
DB_PORT=5432
DB_NAME=ecommerce_db
DB_USER=postgres
DB_PASSWORD=your_password
DB_URL=postgresql://username:password@localhost:5432/ecommerce_db

# Configuración general
NODE_ENV=development
PORT=3000
JWT_SECRET=your_jwt_secret_key
JWT_REFRESH_SECRET=your_refresh_secret_key
```

---

## 🗄️ Conexión con MongoDB

### **1. Configuración Básica**

```javascript
// src/config/database.js
const mongoose = require('mongoose');

const connectMongoDB = async () => {
  try {
    const conn = await mongoose.connect(process.env.MONGODB_URI, {
      useNewUrlParser: true,
      useUnifiedTopology: true,
      maxPoolSize: 10, // Máximo 10 conexiones en el pool
      serverSelectionTimeoutMS: 5000, // Timeout de 5 segundos
      socketTimeoutMS: 45000, // Timeout de socket de 45 segundos
    });

    console.log(`✅ MongoDB conectado: ${conn.connection.host}`);
    
    // Eventos de conexión
    mongoose.connection.on('error', (err) => {
      console.error('❌ Error de conexión MongoDB:', err);
    });

    mongoose.connection.on('disconnected', () => {
      console.log('⚠️ MongoDB desconectado');
    });

    // Manejo graceful shutdown
    process.on('SIGINT', async () => {
      await mongoose.connection.close();
      console.log('🔄 Conexión MongoDB cerrada por terminación de la app');
      process.exit(0);
    });

    return conn;
  } catch (error) {
    console.error('❌ Error conectando a MongoDB:', error);
    process.exit(1);
  }
};

module.exports = connectMongoDB;
```

### **2. Configuración Avanzada**

```javascript
// src/config/mongoAdvanced.js
const mongoose = require('mongoose');

const mongoOptions = {
  useNewUrlParser: true,
  useUnifiedTopology: true,
  
  // Configuración de pool de conexiones
  maxPoolSize: 10,
  minPoolSize: 2,
  
  // Timeouts
  serverSelectionTimeoutMS: 5000,
  socketTimeoutMS: 45000,
  connectTimeoutMS: 10000,
  
  // Configuración de heartbeat
  heartbeatFrequencyMS: 10000,
  
  // Configuración de retry
  retryWrites: true,
  retryReads: true,
  
  // Configuración de compresión
  compressors: ['zlib'],
  
  // Configuración de SSL (para producción)
  ssl: process.env.NODE_ENV === 'production',
  sslValidate: process.env.NODE_ENV === 'production',
  
  // Configuración de autenticación
  authSource: 'admin',
  
  // Configuración de logging
  loggerLevel: process.env.NODE_ENV === 'development' ? 'debug' : 'error'
};

const connectMongoDBAdvanced = async () => {
  try {
    const conn = await mongoose.connect(process.env.MONGODB_URI, mongoOptions);
    
    // Configurar eventos de conexión
    mongoose.connection.on('connected', () => {
      console.log('✅ MongoDB conectado exitosamente');
    });

    mongoose.connection.on('error', (err) => {
      console.error('❌ Error de conexión MongoDB:', err);
    });

    mongoose.connection.on('disconnected', () => {
      console.log('⚠️ MongoDB desconectado');
    });

    mongoose.connection.on('reconnected', () => {
      console.log('🔄 MongoDB reconectado');
    });

    return conn;
  } catch (error) {
    console.error('❌ Error conectando a MongoDB:', error);
    throw error;
  }
};

module.exports = { connectMongoDBAdvanced, mongoOptions };
```

### **3. Manejo de Errores y Reconexión**

```javascript
// src/config/mongoErrorHandler.js
const mongoose = require('mongoose');

class MongoErrorHandler {
  constructor() {
    this.reconnectAttempts = 0;
    this.maxReconnectAttempts = 5;
    this.reconnectDelay = 5000; // 5 segundos
  }

  handleConnectionError(error) {
    console.error('❌ Error de conexión MongoDB:', error);
    
    if (this.reconnectAttempts < this.maxReconnectAttempts) {
      this.reconnectAttempts++;
      console.log(`🔄 Intento de reconexión ${this.reconnectAttempts}/${this.maxReconnectAttempts}`);
      
      setTimeout(() => {
        this.reconnect();
      }, this.reconnectDelay * this.reconnectAttempts);
    } else {
      console.error('❌ Máximo de intentos de reconexión alcanzado');
      process.exit(1);
    }
  }

  async reconnect() {
    try {
      await mongoose.connect(process.env.MONGODB_URI, {
        useNewUrlParser: true,
        useUnifiedTopology: true,
      });
      
      console.log('✅ MongoDB reconectado exitosamente');
      this.reconnectAttempts = 0;
    } catch (error) {
      console.error('❌ Error en reconexión:', error);
      this.handleConnectionError(error);
    }
  }

  setupEventHandlers() {
    mongoose.connection.on('error', (error) => {
      this.handleConnectionError(error);
    });

    mongoose.connection.on('disconnected', () => {
      console.log('⚠️ MongoDB desconectado, iniciando reconexión...');
      this.reconnect();
    });
  }
}

module.exports = MongoErrorHandler;
```

---

## 🗄️ Conexión con PostgreSQL

### **1. Configuración Básica**

```javascript
// src/config/postgresql.js
const { Sequelize } = require('sequelize');

const connectPostgreSQL = async () => {
  try {
    const sequelize = new Sequelize(
      process.env.DB_NAME,
      process.env.DB_USER,
      process.env.DB_PASSWORD,
      {
        host: process.env.DB_HOST,
        port: process.env.DB_PORT || 5432,
        dialect: 'postgres',
        
        // Configuración de logging
        logging: process.env.NODE_ENV === 'development' ? console.log : false,
        
        // Configuración de pool
        pool: {
          max: 20, // Máximo 20 conexiones
          min: 5,  // Mínimo 5 conexiones
          acquire: 30000, // Timeout de adquisición: 30 segundos
          idle: 10000,    // Timeout de inactividad: 10 segundos
        },
        
        // Configuración de timeouts
        timeout: 60000, // Timeout general: 60 segundos
        
        // Configuración de SSL (para producción)
        dialectOptions: {
          ssl: process.env.NODE_ENV === 'production' ? {
            require: true,
            rejectUnauthorized: false
          } : false
        }
      }
    );

    // Probar conexión
    await sequelize.authenticate();
    console.log('✅ PostgreSQL conectado exitosamente');
    
    return sequelize;
  } catch (error) {
    console.error('❌ Error conectando a PostgreSQL:', error);
    process.exit(1);
  }
};

module.exports = connectPostgreSQL;
```

### **2. Configuración Avanzada**

```javascript
// src/config/postgresAdvanced.js
const { Sequelize } = require('sequelize');

const postgresOptions = {
  host: process.env.DB_HOST,
  port: process.env.DB_PORT || 5432,
  dialect: 'postgres',
  
  // Configuración de logging
  logging: process.env.NODE_ENV === 'development' ? 
    (sql, timing) => console.log(`[${timing}ms] ${sql}`) : false,
  
  // Configuración de pool
  pool: {
    max: 20,
    min: 5,
    acquire: 30000,
    idle: 10000,
    evict: 60000, // Evictor runs every 60 seconds
  },
  
  // Configuración de timeouts
  timeout: 60000,
  query: {
    timeout: 30000, // Timeout de consultas: 30 segundos
  },
  
  // Configuración de SSL
  dialectOptions: {
    ssl: process.env.NODE_ENV === 'production' ? {
      require: true,
      rejectUnauthorized: false,
      ca: process.env.DB_CA_CERT,
      key: process.env.DB_CLIENT_KEY,
      cert: process.env.DB_CLIENT_CERT,
    } : false,
    
    // Configuración de timeouts de socket
    connect_timeout: 10000,
    socket_timeout: 30000,
    
    // Configuración de statement timeout
    statement_timeout: 30000,
  },
  
  // Configuración de hooks
  hooks: {
    beforeConnect: (config) => {
      console.log('🔌 Conectando a PostgreSQL...');
    },
    afterConnect: (connection) => {
      console.log('✅ Conexión PostgreSQL establecida');
    },
    beforeDisconnect: (connection) => {
      console.log('🔄 Desconectando de PostgreSQL...');
    },
  },
  
  // Configuración de retry
  retry: {
    max: 3,
    timeout: 1000,
  }
};

const connectPostgreSQLAdvanced = async () => {
  try {
    const sequelize = new Sequelize(
      process.env.DB_NAME,
      process.env.DB_USER,
      process.env.DB_PASSWORD,
      postgresOptions
    );

    // Probar conexión
    await sequelize.authenticate();
    console.log('✅ PostgreSQL conectado exitosamente');
    
    // Configurar eventos
    sequelize.addHook('beforeConnect', (config) => {
      console.log('🔌 Conectando a PostgreSQL...');
    });
    
    sequelize.addHook('afterConnect', (connection) => {
      console.log('✅ Conexión PostgreSQL establecida');
    });
    
    return sequelize;
  } catch (error) {
    console.error('❌ Error conectando a PostgreSQL:', error);
    throw error;
  }
};

module.exports = { connectPostgreSQLAdvanced, postgresOptions };
```

---

## 🔄 Manejo de Conexiones Múltiples

### **1. Configuración de Múltiples Bases de Datos**

```javascript
// src/config/multiDatabase.js
const mongoose = require('mongoose');
const { Sequelize } = require('sequelize');

class MultiDatabaseManager {
  constructor() {
    this.connections = {
      mongodb: null,
      postgresql: null,
      redis: null
    };
    this.isConnected = {
      mongodb: false,
      postgresql: false,
      redis: false
    };
  }

  async connectMongoDB() {
    try {
      const conn = await mongoose.connect(process.env.MONGODB_URI, {
        useNewUrlParser: true,
        useUnifiedTopology: true,
      });
      
      this.connections.mongodb = conn;
      this.isConnected.mongodb = true;
      console.log('✅ MongoDB conectado');
      
      return conn;
    } catch (error) {
      console.error('❌ Error conectando MongoDB:', error);
      throw error;
    }
  }

  async connectPostgreSQL() {
    try {
      const sequelize = new Sequelize(
        process.env.DB_NAME,
        process.env.DB_USER,
        process.env.DB_PASSWORD,
        {
          host: process.env.DB_HOST,
          dialect: 'postgres',
          logging: false,
        }
      );
      
      await sequelize.authenticate();
      this.connections.postgresql = sequelize;
      this.isConnected.postgresql = true;
      console.log('✅ PostgreSQL conectado');
      
      return sequelize;
    } catch (error) {
      console.error('❌ Error conectando PostgreSQL:', error);
      throw error;
    }
  }

  async connectAll() {
    try {
      await Promise.all([
        this.connectMongoDB(),
        this.connectPostgreSQL()
      ]);
      
      console.log('✅ Todas las bases de datos conectadas');
      return this.connections;
    } catch (error) {
      console.error('❌ Error conectando bases de datos:', error);
      throw error;
    }
  }

  async disconnectAll() {
    try {
      if (this.connections.mongodb) {
        await mongoose.connection.close();
        this.isConnected.mongodb = false;
        console.log('🔄 MongoDB desconectado');
      }
      
      if (this.connections.postgresql) {
        await this.connections.postgresql.close();
        this.isConnected.postgresql = false;
        console.log('🔄 PostgreSQL desconectado');
      }
      
      console.log('✅ Todas las bases de datos desconectadas');
    } catch (error) {
      console.error('❌ Error desconectando bases de datos:', error);
    }
  }

  getConnection(type) {
    return this.connections[type];
  }

  isDatabaseConnected(type) {
    return this.isConnected[type];
  }

  getStatus() {
    return {
      mongodb: this.isConnected.mongodb,
      postgresql: this.isConnected.postgresql,
      redis: this.isConnected.redis
    };
  }
}

module.exports = MultiDatabaseManager;
```

---

## 🧪 Testing de Conexiones

### **1. Test de Conexión MongoDB**

```javascript
// tests/database/mongoConnection.test.js
const mongoose = require('mongoose');
const { MongoMemoryServer } = require('mongodb-memory-server');

describe('MongoDB Connection', () => {
  let mongoServer;
  let mongoUri;

  beforeAll(async () => {
    // Iniciar servidor MongoDB en memoria
    mongoServer = await MongoMemoryServer.create();
    mongoUri = mongoServer.getUri();
  });

  afterAll(async () => {
    // Limpiar y cerrar servidor
    await mongoose.disconnect();
    await mongoServer.stop();
  });

  it('should connect to MongoDB successfully', async () => {
    try {
      await mongoose.connect(mongoUri, {
        useNewUrlParser: true,
        useUnifiedTopology: true,
      });
      
      expect(mongoose.connection.readyState).toBe(1); // Connected
    } catch (error) {
      fail('MongoDB connection failed: ' + error.message);
    }
  });

  it('should handle connection errors gracefully', async () => {
    try {
      await mongoose.connect('mongodb://invalid:27017/test');
      fail('Should have thrown connection error');
    } catch (error) {
      expect(error).toBeDefined();
      expect(error.message).toContain('ECONNREFUSED');
    }
  });
});
```

### **2. Test de Conexión PostgreSQL**

```javascript
// tests/database/postgresConnection.test.js
const { Sequelize } = require('sequelize');

describe('PostgreSQL Connection', () => {
  let sequelize;

  afterEach(async () => {
    if (sequelize) {
      await sequelize.close();
    }
  });

  it('should connect to PostgreSQL successfully', async () => {
    try {
      sequelize = new Sequelize({
        dialect: 'postgres',
        host: process.env.TEST_DB_HOST || 'localhost',
        port: process.env.TEST_DB_PORT || 5432,
        username: process.env.TEST_DB_USER || 'postgres',
        password: process.env.TEST_DB_PASSWORD || 'password',
        database: process.env.TEST_DB_NAME || 'test_db',
        logging: false,
      });
      
      await sequelize.authenticate();
      expect(sequelize.connectionManager.getConnection).toBeDefined();
    } catch (error) {
      fail('PostgreSQL connection failed: ' + error.message);
    }
  });

  it('should handle connection errors gracefully', async () => {
    try {
      sequelize = new Sequelize({
        dialect: 'postgres',
        host: 'invalid-host',
        port: 5432,
        username: 'user',
        password: 'password',
        database: 'test',
        logging: false,
      });
      
      await sequelize.authenticate();
      fail('Should have thrown connection error');
    } catch (error) {
      expect(error).toBeDefined();
    }
  });
});
```

---

## 📚 Próximos Pasos

### **Después de completar la integración con bases de datos:**

1. ✅ **Conexiones configuradas** para MongoDB y PostgreSQL
2. ✅ **Manejo de errores** implementado
3. ✅ **Reconexión automática** configurada
4. ✅ **Testing de conexiones** implementado

### **Próximo paso:**
- [Crear modelos y esquemas](02-models-orms.md)

---

## 🔗 Recursos Adicionales

### **Documentación:**
- [MongoDB Connection Guide](https://docs.mongodb.com/drivers/node/current/quick-start/)
- [PostgreSQL Connection](https://node-postgres.com/guides/connecting)
- [Mongoose Connection](https://mongoosejs.com/docs/connections.html)
- [Sequelize Connection](https://sequelize.org/docs/v6/getting-started/)

---

*Contenido del Módulo 3: Bases de Datos y Autenticación*
*Archivo: 01-database-integration.md*
