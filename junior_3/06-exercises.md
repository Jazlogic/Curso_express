# 🧪 Ejercicios Prácticos

## 🎯 Objetivo

Implementar 10 ejercicios prácticos que consoliden el aprendizaje de bases de datos, autenticación avanzada, operaciones CRUD, seguridad y validación.

---

## 📋 Lista de Ejercicios

### **Ejercicio 1: Sistema de Autenticación JWT Completo**
**Objetivo:** Implementar un sistema completo de autenticación JWT con refresh tokens.

**Implementación:**
```javascript
// Implementar login, logout, refresh token y middleware de autenticación
// Usar Redis para blacklist de tokens
// Implementar rate limiting para endpoints de auth
```

**Tareas:**
- [ ] Configurar JWT con diferentes secretos
- [ ] Implementar refresh token con Redis
- [ ] Crear middleware de autenticación
- [ ] Agregar rate limiting específico para auth

---

### **Ejercicio 2: OAuth con Múltiples Proveedores**
**Objetivo:** Implementar autenticación OAuth con Google, Facebook y GitHub.

**Implementación:**
```javascript
// Configurar Passport.js con estrategias OAuth
// Manejar usuarios existentes y nuevos
// Implementar unificación de cuentas
```

**Tareas:**
- [ ] Configurar estrategias OAuth
- [ ] Manejar perfiles de usuarios
- [ ] Implementar unificación de cuentas
- [ ] Agregar validación de datos OAuth

---

### **Ejercicio 3: CRUD Avanzado con Filtros Dinámicos**
**Objetivo:** Crear un sistema CRUD con filtros, búsqueda y paginación avanzada.

**Implementación:**
```javascript
// Implementar BaseController y AdvancedCrudController
// Crear sistema de filtros dinámicos
// Implementar búsqueda de texto completo
```

**Tareas:**
- [ ] Crear controladores base CRUD
- [ ] Implementar filtros dinámicos
- [ ] Agregar búsqueda avanzada
- [ ] Configurar paginación y ordenamiento

---

### **Ejercicio 4: Operaciones en Lote con Transacciones**
**Objetivo:** Implementar operaciones CRUD en lote con manejo de transacciones.

**Implementación:**
```javascript
// Crear BatchController para operaciones masivas
// Implementar transacciones de MongoDB
// Manejar errores y rollback
```

**Tareas:**
- [ ] Implementar operaciones en lote
- [ ] Agregar transacciones de MongoDB
- [ ] Manejar errores y rollback
- [ ] Implementar validación de lotes

---

### **Ejercicio 5: Sistema de Validación Robusto**
**Objetivo:** Crear un sistema completo de validación con Joi y sanitización.

**Implementación:**
```javascript
// Crear esquemas de validación para diferentes entidades
// Implementar middleware de sanitización
// Agregar validación de archivos
```

**Tareas:**
- [ ] Crear esquemas Joi para User y Product
- [ ] Implementar sanitización XSS
- [ ] Agregar validación de archivos
- [ ] Crear middleware de validación

---

### **Ejercicio 6: Middleware de Seguridad Avanzado**
**Objetivo:** Implementar un sistema completo de seguridad con múltiples capas.

**Implementación:**
```javascript
// Configurar Helmet, CORS y rate limiting
// Implementar validación de origen e IP
// Agregar headers de seguridad personalizados
```

**Tareas:**
- [ ] Configurar middleware de seguridad básica
- [ ] Implementar validación de origen
- [ ] Agregar headers de seguridad
- [ ] Configurar rate limiting específico

---

### **Ejercicio 7: Sistema de Auditoría y Logging**
**Objetivo:** Implementar un sistema de auditoría completo para todas las operaciones.

**Implementación:**
```javascript
// Crear middleware de auditoría
// Implementar logging estructurado
// Agregar trazabilidad de operaciones
```

**Tareas:**
- [ ] Crear middleware de auditoría
- [ ] Implementar logging con Winston
- [ ] Agregar trazabilidad de requests
- [ ] Crear sistema de métricas

---

### **Ejercicio 8: API de Usuarios con Roles y Permisos**
**Objetivo:** Crear un sistema completo de usuarios con roles y permisos granulares.

**Implementación:**
```javascript
// Implementar sistema de roles (user, admin, moderator)
// Crear permisos específicos por recurso
// Implementar middleware de autorización
```

**Tareas:**
- [ ] Crear sistema de roles
- [ ] Implementar permisos granulares
- [ ] Crear middleware de autorización
- [ ] Agregar validación de permisos

---

### **Ejercicio 9: Sistema de Productos con Categorías**
**Objetivo:** Implementar un sistema completo de productos con categorías y variantes.

**Implementación:**
```javascript
// Crear modelos de Product y Category
// Implementar relaciones y población
// Agregar búsqueda y filtros avanzados
```

**Tareas:**
- [ ] Crear modelos Product y Category
- [ ] Implementar relaciones entre modelos
- [ ] Agregar búsqueda avanzada
- [ ] Implementar filtros por categoría

---

### **Ejercicio 10: Testing y Validación de Seguridad**
**Objetivo:** Crear tests completos para validar la seguridad y funcionalidad.

**Implementación:**
```javascript
// Crear tests unitarios para middleware
// Implementar tests de integración
// Agregar tests de seguridad
```

**Tareas:**
- [ ] Crear tests unitarios
- [ ] Implementar tests de integración
- [ ] Agregar tests de seguridad
- [ ] Validar rate limiting y validación

---

## 🚀 Checklist de Implementación

### **Autenticación y Seguridad:**
- [ ] JWT con refresh tokens
- [ ] OAuth con múltiples proveedores
- [ ] Middleware de seguridad
- [ ] Rate limiting y validación

### **Base de Datos y CRUD:**
- [ ] Conexiones MongoDB y PostgreSQL
- [ ] Modelos con Mongoose y Sequelize
- [ ] Operaciones CRUD básicas y avanzadas
- [ ] Filtros y búsqueda

### **Validación y Sanitización:**
- [ ] Esquemas Joi
- [ ] Sanitización XSS
- [ ] Validación de archivos
- [ ] Middleware de validación

### **Testing y Auditoría:**
- [ ] Tests unitarios
- [ ] Tests de integración
- [ ] Sistema de auditoría
- [ ] Logging estructurado

---

## 📊 Criterios de Evaluación

### **Funcionalidad (40%):**
- ✅ Sistema de autenticación completo
- ✅ CRUD operativo con filtros
- ✅ Validación y sanitización
- ✅ Seguridad implementada

### **Calidad del Código (30%):**
- ✅ Estructura modular
- ✅ Manejo de errores
- ✅ Documentación del código
- ✅ Patrones de diseño

### **Seguridad (20%):**
- ✅ Protección contra ataques comunes
- ✅ Validación de entrada
- ✅ Rate limiting
- ✅ Headers de seguridad

### **Testing (10%):**
- ✅ Tests unitarios
- ✅ Tests de integración
- ✅ Cobertura de código
- ✅ Tests de seguridad

---

## 🔗 Próximos Pasos

### **Después de completar los ejercicios:**

1. ✅ **10 ejercicios prácticos** implementados
2. ✅ **Sistema completo** de autenticación y CRUD
3. ✅ **Seguridad y validación** implementados
4. ✅ **Testing y auditoría** configurados

### **Próximo paso:**
- [Implementar proyecto integrador](07-project-integrator.md)

---

*Contenido del Módulo 3: Bases de Datos y Autenticación*
*Archivo: 06-exercises.md*
