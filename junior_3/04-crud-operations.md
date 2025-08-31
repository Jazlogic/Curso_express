# 🗃️ Operaciones CRUD

## 🎯 Objetivo

Implementar operaciones CRUD (Create, Read, Update, Delete) robustas y eficientes con manejo de errores, validación, paginación y filtros avanzados para aplicaciones de producción.

---

## 📝 Operaciones Básicas CRUD

### **¿Qué son las operaciones CRUD?**

CRUD son las operaciones fundamentales que se realizan en bases de datos:

- **C**reate - Crear nuevos registros
- **R**ead - Leer registros existentes  
- **U**pdate - Actualizar registros
- **D**elete - Eliminar registros

### **Ventajas de un CRUD bien implementado:**

✅ **Consistencia** - Operaciones estandarizadas  
✅ **Mantenibilidad** - Código reutilizable y organizado  
✅ **Escalabilidad** - Fácil de extender y modificar  
✅ **Seguridad** - Validación y autorización centralizada  
✅ **Performance** - Consultas optimizadas y paginación  

---

## 🚀 Implementación de CRUD con Mongoose

### **1. Controlador Base CRUD**

```javascript
// src/controllers/baseController.js
class BaseController {
  constructor(model) {
    this.model = model;
    this.modelName = model.modelName;
  }
  
  /**
   * Crear un nuevo documento
   * @param {Object} req - Request object
   * @param {Object} res - Response object
   */
  async create(req, res) {
    try {
      const data = req.body;
      
      // Crear instancia del modelo
      const document = new this.model(data);
      
      // Validar y guardar
      await document.save();
      
      // Log de auditoría
      console.log(`✅ ${this.modelName} creado:`, document._id);
      
      res.status(201).json({
        success: true,
        message: `${this.modelName} creado exitosamente`,
        data: document,
        timestamp: new Date().toISOString()
      });
    } catch (error) {
      console.error(`❌ Error creando ${this.modelName}:`, error);
      
      // Manejo de errores de validación
      if (error.name === 'ValidationError') {
        const validationErrors = Object.values(error.errors).map(err => err.message);
        return res.status(400).json({
          success: false,
          error: 'Error de validación',
          details: validationErrors,
          code: 'VALIDATION_ERROR'
        });
      }
      
      // Manejo de errores de duplicación
      if (error.code === 11000) {
        const field = Object.keys(error.keyValue)[0];
        return res.status(409).json({
          success: false,
          error: `${field} ya existe`,
          code: 'DUPLICATE_ERROR'
        });
      }
      
      res.status(500).json({
        success: false,
        error: 'Error interno del servidor',
        code: 'INTERNAL_ERROR'
      });
    }
  }
  
  /**
   * Obtener todos los documentos con paginación
   * @param {Object} req - Request object
   * @param {Object} res - Response object
   */
  async getAll(req, res) {
    try {
      const {
        page = 1,
        limit = 10,
        sort = '-createdAt',
        select = '',
        populate = ''
      } = req.query;
      
      // Configurar paginación
      const pageNum = parseInt(page);
      const limitNum = parseInt(limit);
      const skip = (pageNum - 1) * limitNum;
      
      // Construir query
      let query = this.model.find();
      
      // Aplicar selección de campos
      if (select) {
        query = query.select(select);
      }
      
      // Aplicar población
      if (populate) {
        const populateFields = populate.split(',').map(field => field.trim());
        query = query.populate(populateFields);
      }
      
      // Aplicar ordenamiento
      query = query.sort(sort);
      
      // Aplicar paginación
      query = query.skip(skip).limit(limitNum);
      
      // Ejecutar query
      const [documents, total] = await Promise.all([
        query.exec(),
        this.model.countDocuments()
      ]);
      
      // Calcular metadatos de paginación
      const totalPages = Math.ceil(total / limitNum);
      const hasNextPage = pageNum < totalPages;
      const hasPrevPage = pageNum > 1;
      
      res.json({
        success: true,
        data: documents,
        pagination: {
          currentPage: pageNum,
          totalPages,
          totalItems: total,
          itemsPerPage: limitNum,
          hasNextPage,
          hasPrevPage,
          nextPage: hasNextPage ? pageNum + 1 : null,
          prevPage: hasPrevPage ? pageNum - 1 : null
        },
        timestamp: new Date().toISOString()
      });
    } catch (error) {
      console.error(`❌ Error obteniendo ${this.modelName}:`, error);
      
      res.status(500).json({
        success: false,
        error: 'Error interno del servidor',
        code: 'INTERNAL_ERROR'
      });
    }
  }
  
  /**
   * Obtener un documento por ID
   * @param {Object} req - Request object
   * @param {Object} res - Response object
   */
  async getById(req, res) {
    try {
      const { id } = req.params;
      const { populate = '' } = req.query;
      
      // Construir query
      let query = this.model.findById(id);
      
      // Aplicar población
      if (populate) {
        const populateFields = populate.split(',').map(field => field.trim());
        query = query.populate(populateFields);
      }
      
      const document = await query.exec();
      
      if (!document) {
        return res.status(404).json({
          success: false,
          error: `${this.modelName} no encontrado`,
          code: 'NOT_FOUND'
        });
      }
      
      res.json({
        success: true,
        data: document,
        timestamp: new Date().toISOString()
      });
    } catch (error) {
      console.error(`❌ Error obteniendo ${this.modelName}:`, error);
      
      // Manejo de errores de ID inválido
      if (error.name === 'CastError') {
        return res.status(400).json({
          success: false,
          error: 'ID inválido',
          code: 'INVALID_ID'
        });
      }
      
      res.status(500).json({
        success: false,
        error: 'Error interno del servidor',
        code: 'INTERNAL_ERROR'
      });
    }
  }
  
  /**
   * Actualizar un documento por ID
   * @param {Object} req - Request object
   * @param {Object} res - Response object
   */
  async update(req, res) {
    try {
      const { id } = req.params;
      const updateData = req.body;
      
      // Opciones de actualización
      const options = {
        new: true, // Retornar documento actualizado
        runValidators: true, // Ejecutar validaciones
        context: 'query' // Contexto para hooks
      };
      
      const document = await this.model.findByIdAndUpdate(
        id,
        updateData,
        options
      );
      
      if (!document) {
        return res.status(404).json({
          success: false,
          error: `${this.modelName} no encontrado`,
          code: 'NOT_FOUND'
        });
      }
      
      // Log de auditoría
      console.log(`✅ ${this.modelName} actualizado:`, id);
      
      res.json({
        success: true,
        message: `${this.modelName} actualizado exitosamente`,
        data: document,
        timestamp: new Date().toISOString()
      });
    } catch (error) {
      console.error(`❌ Error actualizando ${this.modelName}:`, error);
      
      // Manejo de errores de validación
      if (error.name === 'ValidationError') {
        const validationErrors = Object.values(error.errors).map(err => err.message);
        return res.status(400).json({
          success: false,
          error: 'Error de validación',
          details: validationErrors,
          code: 'VALIDATION_ERROR'
        });
      }
      
      // Manejo de errores de duplicación
      if (error.code === 11000) {
        const field = Object.keys(error.keyValue)[0];
        return res.status(409).json({
          success: false,
          error: `${field} ya existe`,
          code: 'DUPLICATE_ERROR'
        });
      }
      
      res.status(500).json({
        success: false,
        error: 'Error interno del servidor',
        code: 'INTERNAL_ERROR'
      });
    }
  }
  
  /**
   * Eliminar un documento por ID
   * @param {Object} req - Request object
   * @param {Object} res - Response object
   */
  async delete(req, res) {
    try {
      const { id } = req.params;
      
      const document = await this.model.findByIdAndDelete(id);
      
      if (!document) {
        return res.status(404).json({
          success: false,
          error: `${this.modelName} no encontrado`,
          code: 'NOT_FOUND'
        });
      }
      
      // Log de auditoría
      console.log(`✅ ${this.modelName} eliminado:`, id);
      
      res.json({
        success: true,
        message: `${this.modelName} eliminado exitosamente`,
        timestamp: new Date().toISOString()
      });
    } catch (error) {
      console.error(`❌ Error eliminando ${this.modelName}:`, error);
      
      // Manejo de errores de ID inválido
      if (error.name === 'CastError') {
        return res.status(400).json({
          success: false,
          error: 'ID inválido',
          code: 'INVALID_ID'
        });
      }
      
      res.status(500).json({
        success: false,
        error: 'Error interno del servidor',
        code: 'INTERNAL_ERROR'
      });
    }
  }
  
  /**
   * Eliminación lógica (soft delete)
   * @param {Object} req - Request object
   * @param {Object} res - Response object
   */
  async softDelete(req, res) {
    try {
      const { id } = req.params;
      
      const document = await this.model.findByIdAndUpdate(
        id,
        {
          isDeleted: true,
          deletedAt: new Date(),
          deletedBy: req.user?.id || 'system'
        },
        { new: true, runValidators: true }
      );
      
      if (!document) {
        return res.status(404).json({
          success: false,
          error: `${this.modelName} no encontrado`,
          code: 'NOT_FOUND'
        });
      }
      
      // Log de auditoría
      console.log(`✅ ${this.modelName} eliminado lógicamente:`, id);
      
      res.json({
        success: true,
        message: `${this.modelName} eliminado exitosamente`,
        timestamp: new Date().toISOString()
      });
    } catch (error) {
      console.error(`❌ Error eliminando ${this.modelName}:`, error);
      
      res.status(500).json({
        success: false,
        error: 'Error interno del servidor',
        code: 'INTERNAL_ERROR'
      });
    }
  }
}

module.exports = BaseController;
```

---

## 🔍 Filtros y Búsquedas Avanzadas

### **1. Sistema de Filtros Dinámicos**

```javascript
// src/utils/queryBuilder.js
class QueryBuilder {
  /**
   * Construye filtros dinámicos para consultas
   * @param {Object} filters - Filtros de la query
   * @param {Array} allowedFields - Campos permitidos para filtrar
   * @returns {Object} Filtros procesados
   */
  static buildFilters(filters, allowedFields = []) {
    const processedFilters = {};
    
    for (const [key, value] of Object.entries(filters)) {
      // Solo procesar campos permitidos
      if (allowedFields.length > 0 && !allowedFields.includes(key)) {
        continue;
      }
      
      // Ignorar campos especiales
      if (['page', 'limit', 'sort', 'select', 'populate'].includes(key)) {
        continue;
      }
      
      // Procesar diferentes tipos de filtros
      if (typeof value === 'string') {
        // Búsqueda de texto (case-insensitive)
        if (value.includes('*')) {
          // Búsqueda con wildcard
          const regex = value.replace(/\*/g, '.*');
          processedFilters[key] = { $regex: regex, $options: 'i' };
        } else if (value.startsWith('!')) {
          // Exclusión
          processedFilters[key] = { $ne: value.substring(1) };
        } else if (value.includes(',')) {
          // Múltiples valores (OR)
          const values = value.split(',').map(v => v.trim());
          processedFilters[key] = { $in: values };
        } else {
          // Búsqueda exacta
          processedFilters[key] = value;
        }
      } else if (typeof value === 'object' && value !== null) {
        // Filtros de rango
        if (value.gte !== undefined || value.lte !== undefined) {
          const rangeFilter = {};
          if (value.gte !== undefined) rangeFilter.$gte = value.gte;
          if (value.lte !== undefined) rangeFilter.$lte = value.lte;
          processedFilters[key] = rangeFilter;
        }
        
        // Filtros de fecha
        if (value.startDate || value.endDate) {
          const dateFilter = {};
          if (value.startDate) dateFilter.$gte = new Date(value.startDate);
          if (value.endDate) dateFilter.$lte = new Date(value.endDate);
          processedFilters[key] = dateFilter;
        }
        
        // Filtros de array
        if (value.in) {
          processedFilters[key] = { $in: value.in };
        } else if (value.nin) {
          processedFilters[key] = { $nin: value.nin };
        } else if (value.all) {
          processedFilters[key] = { $all: value.all };
        }
      } else {
        // Valor directo
        processedFilters[key] = value;
      }
    }
    
    return processedFilters;
  }
  
  /**
   * Construye opciones de ordenamiento
   * @param {string} sort - String de ordenamiento
   * @returns {Object} Opciones de ordenamiento
   */
  static buildSort(sort) {
    if (!sort) return { createdAt: -1 };
    
    const sortFields = sort.split(',').map(field => field.trim());
    const sortOptions = {};
    
    for (const field of sortFields) {
      if (field.startsWith('-')) {
        sortOptions[field.substring(1)] = -1; // Descendente
      } else {
        sortOptions[field] = 1; // Ascendente
      }
    }
    
    return sortOptions;
  }
  
  /**
   * Construye opciones de selección de campos
   * @param {string} select - String de selección
   * @returns {string} String de selección procesado
   */
  static buildSelect(select) {
    if (!select) return '';
    
    return select.split(',').map(field => field.trim()).join(' ');
  }
  
  /**
   * Construye opciones de población
   * @param {string} populate - String de población
   * @returns {Array} Array de opciones de población
   */
  static buildPopulate(populate) {
    if (!populate) return [];
    
    return populate.split(',').map(field => {
      const trimmed = field.trim();
      
      // Verificar si hay opciones específicas
      if (trimmed.includes(':')) {
        const [path, options] = trimmed.split(':');
        return {
          path: path.trim(),
          select: options.trim()
        };
      }
      
      return trimmed;
    });
  }
}

module.exports = QueryBuilder;
```

### **2. Controlador con Filtros Avanzados**

```javascript
// src/controllers/advancedCrudController.js
const BaseController = require('./baseController');
const QueryBuilder = require('../utils/queryBuilder');

class AdvancedCrudController extends BaseController {
  /**
   * Obtener documentos con filtros avanzados
   * @param {Object} req - Request object
   * @param {Object} res - Response object
   */
  async getWithFilters(req, res) {
    try {
      const {
        page = 1,
        limit = 10,
        sort = '-createdAt',
        select = '',
        populate = '',
        ...filters
      } = req.query;
      
      // Configurar paginación
      const pageNum = parseInt(page);
      const limitNum = parseInt(limit);
      const skip = (pageNum - 1) * limitNum;
      
      // Construir filtros
      const processedFilters = QueryBuilder.buildFilters(filters, this.getAllowedFilterFields());
      
      // Aplicar filtros por defecto
      Object.assign(processedFilters, this.getDefaultFilters());
      
      // Construir query
      let query = this.model.find(processedFilters);
      
      // Aplicar selección
      const selectFields = QueryBuilder.buildSelect(select);
      if (selectFields) {
        query = query.select(selectFields);
      }
      
      // Aplicar población
      const populateOptions = QueryBuilder.buildPopulate(populate);
      if (populateOptions.length > 0) {
        query = query.populate(populateOptions);
      }
      
      // Aplicar ordenamiento
      const sortOptions = QueryBuilder.buildSort(sort);
      query = query.sort(sortOptions);
      
      // Aplicar paginación
      query = query.skip(skip).limit(limitNum);
      
      // Ejecutar query
      const [documents, total] = await Promise.all([
        query.exec(),
        this.model.countDocuments(processedFilters)
      ]);
      
      // Calcular metadatos de paginación
      const totalPages = Math.ceil(total / limitNum);
      const hasNextPage = pageNum < totalPages;
      const hasPrevPage = pageNum > 1;
      
      res.json({
        success: true,
        data: documents,
        filters: processedFilters,
        pagination: {
          currentPage: pageNum,
          totalPages,
          totalItems: total,
          itemsPerPage: limitNum,
          hasNextPage,
          hasPrevPage,
          nextPage: hasNextPage ? pageNum + 1 : null,
          prevPage: hasPrevPage ? pageNum - 1 : null
        },
        timestamp: new Date().toISOString()
      });
    } catch (error) {
      console.error(`❌ Error obteniendo ${this.modelName} con filtros:`, error);
      
      res.status(500).json({
        success: false,
        error: 'Error interno del servidor',
        code: 'INTERNAL_ERROR'
      });
    }
  }
  
  /**
   * Búsqueda de texto completo
   * @param {Object} req - Request object
   * @param {Object} res - Response object
   */
  async search(req, res) {
    try {
      const { q, fields, page = 1, limit = 10 } = req.query;
      
      if (!q) {
        return res.status(400).json({
          success: false,
          error: 'Término de búsqueda requerido',
          code: 'MISSING_QUERY'
        });
      }
      
      // Configurar paginación
      const pageNum = parseInt(page);
      const limitNum = parseInt(limit);
      const skip = (pageNum - 1) * limitNum;
      
      // Construir query de búsqueda
      const searchFields = fields ? fields.split(',') : this.getSearchableFields();
      const searchQuery = this.buildSearchQuery(q, searchFields);
      
      // Aplicar filtros por defecto
      Object.assign(searchQuery, this.getDefaultFilters());
      
      // Ejecutar búsqueda
      const [documents, total] = await Promise.all([
        this.model.find(searchQuery)
          .select(this.getSearchSelect())
          .sort({ score: { $meta: 'textScore' } })
          .skip(skip)
          .limit(limitNum)
          .exec(),
        this.model.countDocuments(searchQuery)
      ]);
      
      // Calcular metadatos de paginación
      const totalPages = Math.ceil(total / limitNum);
      const hasNextPage = pageNum < totalPages;
      const hasPrevPage = pageNum > 1;
      
      res.json({
        success: true,
        data: documents,
        search: {
          query: q,
          fields: searchFields,
          totalResults: total
        },
        pagination: {
          currentPage: pageNum,
          totalPages,
          totalItems: total,
          itemsPerPage: limitNum,
          hasNextPage,
          hasPrevPage,
          nextPage: hasNextPage ? pageNum + 1 : null,
          prevPage: hasPrevPage ? pageNum - 1 : null
        },
        timestamp: new Date().toISOString()
      });
    } catch (error) {
      console.error(`❌ Error en búsqueda de ${this.modelName}:`, error);
      
      res.status(500).json({
        success: false,
        error: 'Error interno del servidor',
        code: 'INTERNAL_ERROR'
      });
    }
  }
  
  /**
   * Obtener estadísticas agregadas
   * @param {Object} req - Request object
   * @param {Object} res - Response object
   */
  async getStats(req, res) {
    try {
      const { groupBy, filters = {} } = req.query;
      
      // Construir filtros
      const processedFilters = QueryBuilder.buildFilters(filters, this.getAllowedFilterFields());
      Object.assign(processedFilters, this.getDefaultFilters());
      
      // Pipeline de agregación
      const pipeline = [
        { $match: processedFilters }
      ];
      
      // Agrupación
      if (groupBy) {
        const groupFields = groupBy.split(',').map(field => field.trim());
        const groupStage = { _id: {} };
        
        for (const field of groupFields) {
          groupStage._id[field] = `$${field}`;
        }
        
        groupStage.count = { $sum: 1 };
        groupStage.total = { $sum: this.getAggregationField() || 1 };
        
        pipeline.push({ $group: groupStage });
        pipeline.push({ $sort: { count: -1 } });
      } else {
        // Estadísticas generales
        pipeline.push({
          $group: {
            _id: null,
            total: { $sum: 1 },
            avg: { $avg: this.getAggregationField() || 1 },
            min: { $min: this.getAggregationField() || 1 },
            max: { $max: this.getAggregationField() || 1 }
          }
        });
      }
      
      const stats = await this.model.aggregate(pipeline);
      
      res.json({
        success: true,
        data: stats,
        filters: processedFilters,
        timestamp: new Date().toISOString()
      });
    } catch (error) {
      console.error(`❌ Error obteniendo estadísticas de ${this.modelName}:`, error);
      
      res.status(500).json({
        success: false,
        error: 'Error interno del servidor',
        code: 'INTERNAL_ERROR'
      });
    }
  }
  
  // Métodos abstractos que deben ser implementados por las clases hijas
  
  /**
   * Obtener campos permitidos para filtrar
   * @returns {Array} Array de campos permitidos
   */
  getAllowedFilterFields() {
    return [];
  }
  
  /**
   * Obtener filtros por defecto
   * @returns {Object} Filtros por defecto
   */
  getDefaultFilters() {
    return {};
  }
  
  /**
   * Obtener campos para búsqueda
   * @returns {Array} Array de campos de búsqueda
   */
  getSearchableFields() {
    return [];
  }
  
  /**
   * Construir query de búsqueda
   * @param {string} query - Término de búsqueda
   * @param {Array} fields - Campos de búsqueda
   * @returns {Object} Query de búsqueda
   */
  buildSearchQuery(query, fields) {
    const searchConditions = fields.map(field => ({
      [field]: { $regex: query, $options: 'i' }
    }));
    
    return { $or: searchConditions };
  }
  
  /**
   * Obtener campos para selección en búsqueda
   * @returns {string} String de selección
   */
  getSearchSelect() {
    return '';
  }
  
  /**
   * Obtener campo para agregación
   * @returns {string} Campo para agregación
   */
  getAggregationField() {
    return null;
  }
}

module.exports = AdvancedCrudController;
```

---

## 🔄 Operaciones en Lote

### **1. Controlador de Operaciones en Lote**

```javascript
// src/controllers/batchController.js
const BaseController = require('./baseController');

class BatchController extends BaseController {
  /**
   * Crear múltiples documentos
   * @param {Object} req - Request object
   * @param {Object} res - Response object
   */
  async createMany(req, res) {
    try {
      const { documents, options = {} } = req.body;
      
      if (!Array.isArray(documents) || documents.length === 0) {
        return res.status(400).json({
          success: false,
          error: 'Array de documentos requerido',
          code: 'INVALID_INPUT'
        });
      }
      
      // Validar límite de documentos
      const maxDocuments = options.maxDocuments || 100;
      if (documents.length > maxDocuments) {
        return res.status(400).json({
          success: false,
          error: `Máximo ${maxDocuments} documentos permitidos`,
          code: 'TOO_MANY_DOCUMENTS'
        });
      }
      
      // Crear documentos
      const createdDocuments = [];
      const errors = [];
      
      for (let i = 0; i < documents.length; i++) {
        try {
          const document = new this.model(documents[i]);
          await document.save();
          createdDocuments.push(document);
        } catch (error) {
          errors.push({
            index: i,
            data: documents[i],
            error: error.message
          });
        }
      }
      
      // Log de auditoría
      console.log(`✅ ${createdDocuments.length} ${this.modelName} creados en lote`);
      
      res.status(201).json({
        success: true,
        message: `${createdDocuments.length} ${this.modelName} creados exitosamente`,
        data: {
          created: createdDocuments,
          errors: errors.length > 0 ? errors : undefined
        },
        summary: {
          total: documents.length,
          created: createdDocuments.length,
          errors: errors.length
        },
        timestamp: new Date().toISOString()
      });
    } catch (error) {
      console.error(`❌ Error creando ${this.modelName} en lote:`, error);
      
      res.status(500).json({
        success: false,
        error: 'Error interno del servidor',
        code: 'INTERNAL_ERROR'
      });
    }
  }
  
  /**
   * Actualizar múltiples documentos
   * @param {Object} req - Request object
   * @param {Object} res - Response object
   */
  async updateMany(req, res) {
    try {
      const { filter, update, options = {} } = req.body;
      
      if (!filter || !update) {
        return res.status(400).json({
          success: false,
          error: 'Filtro y datos de actualización requeridos',
          code: 'MISSING_PARAMETERS'
        });
      }
      
      // Opciones de actualización
      const updateOptions = {
        new: true,
        runValidators: true,
        ...options
      };
      
      // Ejecutar actualización
      const result = await this.model.updateMany(filter, update, updateOptions);
      
      // Log de auditoría
      console.log(`✅ ${result.modifiedCount} ${this.modelName} actualizados en lote`);
      
      res.json({
        success: true,
        message: `${result.modifiedCount} ${this.modelName} actualizados exitosamente`,
        data: result,
        timestamp: new Date().toISOString()
      });
    } catch (error) {
      console.error(`❌ Error actualizando ${this.modelName} en lote:`, error);
      
      res.status(500).json({
        success: false,
        error: 'Error interno del servidor',
        code: 'INTERNAL_ERROR'
      });
    }
  }
  
  /**
   * Eliminar múltiples documentos
   * @param {Object} req - Request object
   * @param {Object} res - Response object
   */
  async deleteMany(req, res) {
    try {
      const { filter, options = {} } = req.body;
      
      if (!filter) {
        return res.status(400).json({
          success: false,
          error: 'Filtro requerido',
          code: 'MISSING_FILTER'
        });
      }
      
      // Opciones de eliminación
      const deleteOptions = {
        ...options
      };
      
      // Ejecutar eliminación
      const result = await this.model.deleteMany(filter, deleteOptions);
      
      // Log de auditoría
      console.log(`✅ ${result.deletedCount} ${this.modelName} eliminados en lote`);
      
      res.json({
        success: true,
        message: `${result.deletedCount} ${this.modelName} eliminados exitosamente`,
        data: result,
        timestamp: new Date().toISOString()
      });
    } catch (error) {
      console.error(`❌ Error eliminando ${this.modelName} en lote:`, error);
      
      res.status(500).json({
        success: false,
        error: 'Error interno del servidor',
        code: 'INTERNAL_ERROR'
      });
    }
  }
  
  /**
   * Operaciones en lote mixtas
   * @param {Object} req - Request object
   * @param {Object} res - Response object
   */
  async batchOperations(req, res) {
    try {
      const { operations } = req.body;
      
      if (!Array.isArray(operations) || operations.length === 0) {
        return res.status(400).json({
          success: false,
          error: 'Array de operaciones requerido',
          code: 'INVALID_INPUT'
        });
      }
      
      // Validar límite de operaciones
      const maxOperations = 50;
      if (operations.length > maxOperations) {
        return res.status(400).json({
          success: false,
          error: `Máximo ${maxOperations} operaciones permitidas`,
          code: 'TOO_MANY_OPERATIONS'
        });
      }
      
      const results = [];
      const errors = [];
      
      // Ejecutar operaciones secuencialmente
      for (let i = 0; i < operations.length; i++) {
        const operation = operations[i];
        
        try {
          let result;
          
          switch (operation.type) {
            case 'create':
              const document = new this.model(operation.data);
              result = await document.save();
              break;
              
            case 'update':
              result = await this.model.findByIdAndUpdate(
                operation.id,
                operation.data,
                { new: true, runValidators: true }
              );
              break;
              
            case 'delete':
              result = await this.model.findByIdAndDelete(operation.id);
              break;
              
            default:
              throw new Error(`Tipo de operación no válido: ${operation.type}`);
          }
          
          results.push({
            index: i,
            type: operation.type,
            success: true,
            data: result
          });
        } catch (error) {
          errors.push({
            index: i,
            type: operation.type,
            success: false,
            error: error.message
          });
        }
      }
      
      // Log de auditoría
      console.log(`✅ ${results.length} operaciones en lote completadas`);
      
      res.json({
        success: true,
        message: `${results.length} operaciones completadas exitosamente`,
        data: {
          results,
          errors: errors.length > 0 ? errors : undefined
        },
        summary: {
          total: operations.length,
          successful: results.length,
          errors: errors.length
        },
        timestamp: new Date().toISOString()
      });
    } catch (error) {
      console.error(`❌ Error en operaciones en lote:`, error);
      
      res.status(500).json({
        success: false,
        error: 'Error interno del servidor',
        code: 'INTERNAL_ERROR'
      });
    }
  }
}

module.exports = BatchController;
```

---

## 📚 Próximos Pasos

### **Después de completar las operaciones CRUD:**

1. ✅ **Operaciones básicas CRUD** implementadas
2. ✅ **Filtros y búsquedas avanzadas** configurados
3. ✅ **Operaciones en lote** implementadas
4. ✅ **Sistema de paginación** configurado

### **Próximo paso:**
- [Implementar seguridad y validación](05-security-validation.md)

---

## 🔗 Recursos Adicionales

### **Documentación:**
- [Mongoose Documentation](https://mongoosejs.com/docs/)
- [MongoDB Aggregation](https://docs.mongodb.com/manual/aggregation/)
- [Express.js Best Practices](https://expressjs.com/en/advanced/best-practices-security.html)

---

*Contenido del Módulo 3: Bases de Datos y Autenticación*
*Archivo: 04-crud-operations.md*
