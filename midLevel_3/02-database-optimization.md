# Optimización de Base de Datos

## Índices y Consultas Optimizadas

### MongoDB con Mongoose

#### Configuración de Índices
```typescript
// src/models/User.ts
import mongoose, { Schema, Document } from 'mongoose';

export interface IUser extends Document {
  email: string;
  username: string;
  createdAt: Date;
  lastLogin: Date;
  isActive: boolean;
}

const userSchema = new Schema<IUser>({
  email: { 
    type: String, 
    required: true, 
    unique: true,
    index: true // Índice simple
  },
  username: { 
    type: String, 
    required: true,
    index: true 
  },
  createdAt: { 
    type: Date, 
    default: Date.now,
    index: true // Índice para ordenamiento
  },
  lastLogin: { 
    type: Date,
    index: true 
  },
  isActive: { 
    type: Boolean, 
    default: true,
    index: true 
  }
});

// Índices compuestos para consultas frecuentes
userSchema.index({ isActive: 1, createdAt: -1 });
userSchema.index({ email: 1, isActive: 1 });
userSchema.index({ username: 'text', email: 'text' }); // Índice de texto

export default mongoose.model<IUser>('User', userSchema);
```

#### Consultas Optimizadas
```typescript
// src/services/optimizedUserService.ts
import User, { IUser } from '../models/User';

export class OptimizedUserService {
  // Usar lean() para mejor performance
  async getActiveUsers(page: number = 1, limit: number = 20): Promise<IUser[]> {
    return await User.find({ isActive: true })
      .select('email username createdAt lastLogin') // Solo campos necesarios
      .sort({ createdAt: -1 })
      .skip((page - 1) * limit)
      .limit(limit)
      .lean()
      .exec();
  }

  // Consulta con agregación para estadísticas
  async getUserStats(): Promise<any> {
    return await User.aggregate([
      { $match: { isActive: true } },
      { 
        $group: { 
          _id: { 
            $dateToString: { format: "%Y-%m", date: "$createdAt" } 
          },
          count: { $sum: 1 },
          avgLastLogin: { $avg: "$lastLogin" }
        } 
      },
      { $sort: { _id: -1 } }
    ]);
  }

  // Consulta con lookup optimizado
  async getUsersWithProfiles(): Promise<any[]> {
    return await User.aggregate([
      { $match: { isActive: true } },
      {
        $lookup: {
          from: 'profiles',
          localField: '_id',
          foreignField: 'userId',
          as: 'profile'
        }
      },
      { $unwind: '$profile' },
      { $limit: 100 }
    ]);
  }
}
```

### PostgreSQL con Sequelize

#### Configuración de Índices
```typescript
// src/models/Product.ts
import { Model, DataTypes, Sequelize } from 'sequelize';
import { sequelize } from '../config/database';

export class Product extends Model {
  public id!: number;
  public name!: string;
  public price!: number;
  public categoryId!: number;
  public createdAt!: Date;
  public updatedAt!: Date;
}

Product.init({
  id: {
    type: DataTypes.INTEGER,
    autoIncrement: true,
    primaryKey: true,
  },
  name: {
    type: DataTypes.STRING(255),
    allowNull: false,
    unique: true,
  },
  price: {
    type: DataTypes.DECIMAL(10, 2),
    allowNull: false,
  },
  categoryId: {
    type: DataTypes.INTEGER,
    allowNull: false,
    references: {
      model: 'categories',
      key: 'id'
    }
  }
}, {
  sequelize,
  tableName: 'products',
  indexes: [
    {
      name: 'idx_products_name',
      fields: ['name']
    },
    {
      name: 'idx_products_category_price',
      fields: ['categoryId', 'price']
    },
    {
      name: 'idx_products_created_at',
      fields: ['createdAt']
    }
  ]
});

export default Product;
```

#### Consultas Optimizadas con Sequelize
```typescript
// src/services/optimizedProductService.ts
import { Op } from 'sequelize';
import Product from '../models/Product';
import Category from '../models/Category';

export class OptimizedProductService {
  async getProductsWithCategory(
    page: number = 1, 
    limit: number = 20,
    categoryId?: number
  ) {
    const whereClause = categoryId ? { categoryId } : {};
    
    const { rows, count } = await Product.findAndCountAll({
      where: whereClause,
      include: [{
        model: Category,
        as: 'category',
        attributes: ['id', 'name'] // Solo campos necesarios
      }],
      attributes: ['id', 'name', 'price', 'createdAt'],
      order: [['createdAt', 'DESC']],
      limit,
      offset: (page - 1) * limit,
      distinct: true
    });

    return {
      products: rows,
      total: count,
      page,
      totalPages: Math.ceil(count / limit)
    };
  }

  // Consulta con subconsulta optimizada
  async getExpensiveProducts(threshold: number = 100) {
    return await Product.findAll({
      where: {
        price: {
          [Op.gte]: threshold
        }
      },
      attributes: [
        'id',
        'name',
        'price',
        [
          sequelize.literal(`(
            SELECT COUNT(*) 
            FROM orders o 
            WHERE o.productId = Product.id
          )`),
          'orderCount'
        ]
      ],
      order: [['price', 'DESC']]
    });
  }
}
```

## Connection Pooling

### MongoDB Connection Pool
```typescript
// src/config/mongodb.ts
import mongoose from 'mongoose';

const connectDB = async (): Promise<void> => {
  try {
    const mongoURI = process.env.MONGODB_URI || 'mongodb://localhost:27017/app';
    
    await mongoose.connect(mongoURI, {
      maxPoolSize: 10, // Máximo 10 conexiones
      minPoolSize: 2,  // Mínimo 2 conexiones
      maxIdleTimeMS: 30000, // 30 segundos de inactividad
      serverSelectionTimeoutMS: 5000,
      socketTimeoutMS: 45000,
      bufferCommands: false,
      bufferMaxEntries: 0
    });

    console.log('MongoDB connected successfully');
  } catch (error) {
    console.error('MongoDB connection error:', error);
    process.exit(1);
  }
};

export default connectDB;
```

### PostgreSQL Connection Pool
```typescript
// src/config/postgresql.ts
import { Sequelize } from 'sequelize';

export const sequelize = new Sequelize({
  dialect: 'postgres',
  host: process.env.DB_HOST || 'localhost',
  port: parseInt(process.env.DB_PORT || '5432'),
  username: process.env.DB_USER || 'postgres',
  password: process.env.DB_PASSWORD || 'password',
  database: process.env.DB_NAME || 'app',
  pool: {
    max: 20,        // Máximo 20 conexiones
    min: 5,         // Mínimo 5 conexiones
    acquire: 30000, // 30 segundos para adquirir conexión
    idle: 10000     // 10 segundos de inactividad
  },
  logging: process.env.NODE_ENV === 'development' ? console.log : false,
  benchmark: true
});

export default sequelize;
```

## Query Optimization

### Análisis de Consultas Lentas
```typescript
// src/middleware/queryProfiler.ts
import { Request, Response, NextFunction } from 'express';
import mongoose from 'mongoose';

export const queryProfiler = (req: Request, res: Response, next: NextFunction) => {
  if (process.env.NODE_ENV === 'development') {
    const start = Date.now();
    
    // Interceptar consultas de Mongoose
    const originalExec = mongoose.Query.prototype.exec;
    mongoose.Query.prototype.exec = function() {
      const query = this.getQuery();
      const collection = this.mongooseCollection.name;
      
      console.log(`Query on ${collection}:`, JSON.stringify(query));
      
      return originalExec.apply(this, arguments);
    };
    
    res.on('finish', () => {
      const duration = Date.now() - start;
      console.log(`Request to ${req.path} took ${duration}ms`);
    });
  }
  
  next();
};
```

### Optimización de Consultas con Paginación
```typescript
// src/utils/pagination.ts
export interface PaginationOptions {
  page: number;
  limit: number;
  sortBy?: string;
  sortOrder?: 'asc' | 'desc';
}

export interface PaginatedResult<T> {
  data: T[];
  pagination: {
    page: number;
    limit: number;
    total: number;
    totalPages: number;
    hasNext: boolean;
    hasPrev: boolean;
  };
}

export class PaginationHelper {
  static async paginate<T>(
    query: any,
    options: PaginationOptions
  ): Promise<PaginatedResult<T>> {
    const { page, limit, sortBy, sortOrder } = options;
    const skip = (page - 1) * limit;
    
    // Ejecutar consulta con paginación
    const [data, total] = await Promise.all([
      query.skip(skip).limit(limit).exec(),
      query.model.countDocuments(query.getQuery())
    ]);
    
    const totalPages = Math.ceil(total / limit);
    
    return {
      data,
      pagination: {
        page,
        limit,
        total,
        totalPages,
        hasNext: page < totalPages,
        hasPrev: page > 1
      }
    };
  }
}
```

## Database Sharding

### Estrategia de Sharding por Usuario
```typescript
// src/config/sharding.ts
import mongoose from 'mongoose';

export class ShardingManager {
  private shards: Map<string, mongoose.Connection> = new Map();
  
  async getShardConnection(userId: string): Promise<mongoose.Connection> {
    // Determinar shard basado en userId
    const shardId = this.getShardId(userId);
    
    if (!this.shards.has(shardId)) {
      const connection = await this.createShardConnection(shardId);
      this.shards.set(shardId, connection);
    }
    
    return this.shards.get(shardId)!;
  }
  
  private getShardId(userId: string): string {
    // Hash simple del userId para determinar shard
    const hash = userId.split('').reduce((a, b) => {
      a = ((a << 5) - a) + b.charCodeAt(0);
      return a & a;
    }, 0);
    
    return `shard_${Math.abs(hash) % 3}`; // 3 shards
  }
  
  private async createShardConnection(shardId: string): Promise<mongoose.Connection> {
    const uri = process.env[`MONGODB_URI_${shardId.toUpperCase()}`] || 
                process.env.MONGODB_URI || 
                'mongodb://localhost:27017/app';
    
    return await mongoose.createConnection(uri, {
      maxPoolSize: 5,
      minPoolSize: 1
    });
  }
}

export const shardingManager = new ShardingManager();
```

## Ejercicios Prácticos

### Ejercicio 1: Crear Índices Optimizados
Crea índices compuestos para un modelo de Producto que optimice consultas por categoría y precio.

### Ejercicio 2: Implementar Connection Pooling
Configura un pool de conexiones para MongoDB con configuración optimizada.

### Ejercicio 3: Consultas con Agregación
Implementa consultas de agregación para obtener estadísticas de usuarios activos.

### Ejercicio 4: Paginación Eficiente
Crea un sistema de paginación que use índices para optimizar consultas grandes.

### Ejercicio 5: Sharding Básico
Implementa un sistema de sharding simple que distribuya usuarios en múltiples bases de datos.

## Próximos Pasos
- [Compresión y Rate Limiting](03-compression-rate-limiting.md)
- [Métricas de Rendimiento](04-performance-metrics.md)
- [Load Testing y Benchmarking](05-load-testing.md)
