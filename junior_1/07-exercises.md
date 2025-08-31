# 🧪 Ejercicios Prácticos - Módulo 1

## 🎯 Objetivo

Completar 10 ejercicios prácticos que consoliden todos los conceptos aprendidos en el Módulo 1: Fundamentos de Express.js.

---

## 📋 Lista de Ejercicios

### **Ejercicio 1: Configuración Inicial**
**Objetivo**: Configurar un proyecto Express.js desde cero.

**Pasos**:
1. Crear directorio del proyecto
2. Inicializar proyecto npm
3. Instalar Express.js y nodemon
4. Crear estructura de directorios básica
5. Configurar archivo `.env` con variables básicas

**Resultado esperado**: Proyecto configurado con dependencias instaladas.

---

### **Ejercicio 2: Primer Servidor**
**Objetivo**: Crear tu primer servidor Express.js.

**Pasos**:
1. Crear archivo `app.js` en la carpeta `src`
2. Configurar servidor básico en puerto 3000
3. Agregar ruta GET `/` que devuelva mensaje de bienvenida
4. Iniciar servidor y verificar funcionamiento

**Resultado esperado**: Servidor corriendo en `http://localhost:3000` con ruta funcional.

---

### **Ejercicio 3: Rutas Básicas**
**Objetivo**: Implementar todas las operaciones CRUD básicas.

**Pasos**:
1. Crear rutas para GET, POST, PUT y DELETE en `/usuarios`
2. Implementar manejo básico de parámetros de ruta
3. Agregar manejo de query strings para filtrado
4. Probar todas las rutas con Postman

**Resultado esperado**: API REST básica funcional con todas las operaciones CRUD.

---

### **Ejercicio 4: Middleware de Logging**
**Objetivo**: Crear middleware personalizado para logging.

**Pasos**:
1. Crear middleware que registre todas las peticiones
2. Incluir timestamp, método HTTP, URL y tiempo de respuesta
3. Aplicar middleware a todas las rutas
4. Verificar que se registren todas las peticiones

**Resultado esperado**: Logs detallados de todas las peticiones HTTP.

---

### **Ejercicio 5: Validación Básica**
**Objetivo**: Implementar validación básica de datos de entrada.

**Pasos**:
1. Crear middleware para validar datos de entrada
2. Validar que campos requeridos estén presentes
3. Validar tipos de datos básicos (string, number)
4. Devolver errores apropiados para datos inválidos

**Resultado esperado**: Validación robusta de datos de entrada con mensajes de error claros.

---

### **Ejercicio 6: Manejo de Errores**
**Objetivo**: Implementar sistema básico de manejo de errores.

**Pasos**:
1. Crear middleware para manejo de errores
2. Manejar errores 404 para rutas no encontradas
3. Manejar errores 500 para errores internos
4. Incluir logging de errores

**Resultado esperado**: Sistema robusto de manejo de errores con respuestas apropiadas.

---

### **Ejercicio 7: Archivos Estáticos**
**Objetivo**: Servir archivos estáticos desde Express.js.

**Pasos**:
1. Crear carpeta `public` con archivos HTML, CSS y JS
2. Configurar middleware para servir archivos estáticos
3. Crear página HTML simple
4. Verificar que se sirvan correctamente

**Resultado esperado**: Archivos estáticos accesibles desde el navegador.

---

### **Ejercicio 8: API de Productos**
**Objetivo**: Crear API completa para gestión de productos.

**Pasos**:
1. Crear rutas para productos (GET, POST, PUT, DELETE)
2. Implementar almacenamiento en memoria (array)
3. Agregar validación de datos
4. Implementar búsqueda por nombre y categoría

**Resultado esperado**: API funcional para gestión de productos con validación.

---

### **Ejercicio 9: Middleware de Autenticación**
**Objetivo**: Implementar autenticación básica con middleware.

**Pasos**:
1. Crear middleware de autenticación básica
2. Verificar headers de autorización
3. Proteger rutas específicas
4. Implementar manejo de usuarios autenticados

**Resultado esperado**: Sistema de autenticación básico funcional.

---

### **Ejercicio 10: Configuración de Entorno**
**Objetivo**: Configurar diferentes entornos de desarrollo.

**Pasos**:
1. Crear archivos de configuración para desarrollo y producción
2. Configurar variables de entorno apropiadas
3. Implementar logging condicional por entorno
4. Verificar configuración en diferentes entornos

**Resultado esperado**: Configuración flexible para diferentes entornos.

---

## 🚀 Configuración del Entorno

### **Instalación de Dependencias**
```bash
npm install express nodemon dotenv cors helmet morgan
npm install --save-dev @types/node @types/express
```

### **Scripts de Package.json**
```json
{
  "scripts": {
    "start": "node src/app.js",
    "dev": "nodemon src/app.js",
    "test": "echo \"Error: no test specified\" && exit 1"
  }
}
```

### **Estructura de Directorios**
```
mi-primer-express/
├── src/
│   ├── routes/
│   ├── controllers/
│   ├── middleware/
│   ├── config/
│   └── app.js
├── public/
├── uploads/
├── logs/
├── package.json
├── .env
└── README.md
```

---

## 📊 Criterios de Evaluación

### **Funcionalidad (40%)**
- ✅ Todas las rutas CRUD funcionan correctamente
- ✅ Validación de datos implementada
- ✅ Manejo de errores robusto
- ✅ Autenticación básica funcional

### **Código (30%)**
- ✅ Estructura de código organizada
- ✅ Middleware implementado correctamente
- ✅ Variables de entorno configuradas
- ✅ Manejo de respuestas apropiado

### **Documentación (20%)**
- ✅ README del proyecto completo
- ✅ Comentarios en el código
- ✅ Documentación de API básica
- ✅ Instrucciones de instalación

### **Testing (10%)**
- ✅ Todas las rutas probadas manualmente
- ✅ Casos de error verificados
- ✅ Autenticación probada
- ✅ Funcionalidad completa validada

---

## 🔗 Próximos Pasos

### **Después de completar los ejercicios:**
1. ✅ **Proyecto funcional** implementado
2. ✅ **Conceptos básicos** consolidados
3. ✅ **Habilidades prácticas** desarrolladas
4. ✅ **Preparación** para el siguiente módulo

### **Próximo paso:**
- [Proyecto integrador](08-project-integrator.md)

---

*Contenido del Módulo 1: Fundamentos de Express.js*
*Archivo: 07-exercises.md*
