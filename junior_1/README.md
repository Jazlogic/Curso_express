# 🚀 Módulo 1: Fundamentos de Express.js

## 📚 Descripción del Módulo

**Fundamentos de Express.js** es tu primer paso en el mundo del desarrollo backend con Node.js. En este módulo aprenderás los conceptos esenciales para crear servidores web, manejar rutas básicas y entender la arquitectura de aplicaciones Express.js.

### 🎯 Objetivos de Aprendizaje

Al finalizar este módulo serás capaz de:
- **Comprender** qué es Node.js y Express.js
- **Configurar** un proyecto Express.js desde cero
- **Crear** un servidor web básico
- **Manejar** rutas HTTP básicas (GET, POST, PUT, DELETE)
- **Entender** la estructura de una aplicación Express.js
- **Implementar** middleware básico
- **Desplegar** tu primera aplicación web

---

## 🏗️ Estructura del Módulo

### 📁 Archivos del Módulo

1. **[README.md](README.md)** - Este archivo principal
2. **[01-introduction.md](01-introduction.md)** - Introducción a Node.js y Express.js
3. **[02-environment-setup.md](02-environment-setup.md)** - Configuración del entorno de desarrollo
4. **[03-first-server.md](03-first-server.md)** - Primer servidor Express.js
5. **[04-http-routes.md](04-http-routes.md)** - Rutas HTTP básicas
6. **[05-basic-middleware.md](05-basic-middleware.md)** - Middleware básico
7. **[06-response-handling.md](06-response-handling.md)** - Manejo de respuestas
8. **[07-exercises.md](07-exercises.md)** - 10 ejercicios prácticos
9. **[08-project-integrator.md](08-project-integrator.md)** - Proyecto integrador
10. **[09-learning-metrics.md](09-learning-metrics.md)** - Métricas de aprendizaje

---

## 🚀 Inicio Rápido

### 1. Instalación de Dependencias
```bash
npm install express nodemon dotenv
npm install --save-dev @types/node @types/express
```

### 2. Estructura de Directorios
```
mi-primer-express/
├── src/
│   ├── routes/
│   ├── controllers/
│   ├── middleware/
│   └── app.js
├── public/
├── package.json
├── .env
└── README.md
```

### 3. Scripts Básicos
```json
{
  "scripts": {
    "start": "node src/app.js",
    "dev": "nodemon src/app.js",
    "test": "echo \"Error: no test specified\" && exit 1"
  }
}
```

---

## 📚 Contenido Detallado

### 🌟 **Introducción** - [01-introduction.md](01-introduction.md)
- ¿Qué es Node.js?
- ¿Qué es Express.js?
- Ventajas y casos de uso
- Comparación con otros frameworks

### ⚙️ **Configuración del Entorno** - [02-environment-setup.md](02-environment-setup.md)
- Instalación de Node.js
- Configuración de npm
- Creación de un proyecto
- Estructura de directorios

### 🖥️ **Primer Servidor** - [03-first-server.md](03-first-server.md)
- Creación del servidor
- Configuración básica
- Manejo de puertos
- Variables de entorno

### 🛣️ **Rutas HTTP** - [04-http-routes.md](04-http-routes.md)
- Concepto de rutas
- Métodos HTTP (GET, POST, PUT, DELETE)
- Parámetros de ruta
- Query strings

### 🔧 **Middleware Básico** - [05-basic-middleware.md](05-basic-middleware.md)
- ¿Qué es el middleware?
- Middleware incorporado
- Orden de ejecución
- Middleware personalizado básico

### 📤 **Manejo de Respuestas** - [06-response-handling.md](06-response-handling.md)
- Envío de JSON
- Códigos de estado HTTP
- Headers personalizados
- Manejo de errores básico

---

## 🧪 Ejercicios Prácticos

### [Ver todos los ejercicios →](07-exercises.md)

1. **Configuración Inicial** - Proyecto Express.js desde cero
2. **Primer Servidor** - Servidor web básico funcional
3. **Rutas Básicas** - Operaciones CRUD básicas
4. **Middleware de Logging** - Sistema de logging personalizado
5. **Validación Básica** - Validación de datos de entrada
6. **Manejo de Errores** - Sistema robusto de manejo de errores
7. **Archivos Estáticos** - Servir archivos estáticos
8. **API de Productos** - API REST básica para productos
9. **Middleware de Autenticación** - Autenticación básica
10. **Configuración de Entorno** - Diferentes entornos de desarrollo

---

## 🚀 Proyecto Integrador

### [Ver proyecto completo →](08-project-integrator.md)

**Servidor Express Básico** - Una API REST básica para gestión de tareas (Todo List) con:
- Servidor Express.js configurado
- Variables de entorno configuradas
- Estructura de directorios organizada
- Middleware de logging implementado
- Manejo de errores robusto
- API REST completa para tareas
- Validación de datos de entrada
- Códigos de estado HTTP apropiados
- Respuestas JSON estructuradas
- Manejo de parámetros de ruta
- Middleware de autenticación básica
- Filtrado y búsqueda de tareas
- Archivos estáticos servidos
- Documentación de API básica
- Testing manual con Postman

---

## 📊 Métricas de Aprendizaje

### **Al finalizar este módulo serás capaz de:**
- ✅ Configurar proyectos Express.js desde cero
- ✅ Crear servidores web básicos
- ✅ Implementar APIs REST simples
- ✅ Manejar middleware personalizado
- ✅ Validar datos básicos
- ✅ Manejar errores HTTP
- ✅ Servir archivos estáticos
- ✅ Implementar autenticación básica
- ✅ Organizar código de manera modular
- ✅ Desplegar aplicaciones web

---

## 🔗 Navegación del Curso

### **Próximo Módulo:**
- [Módulo 2: Middleware y Rutas](../junior_2/README.md)

### **Navegación Principal:**
- [Índice Completo del Curso](../INDICE_COMPLETO.md)
- [README Principal](../README.md)

---

**Nota**: Este módulo está diseñado para ser estudiado secuencialmente. Cada archivo complementa al anterior, construyendo conocimiento de manera progresiva.

*Desarrollado con ❤️ para la comunidad de desarrolladores*
*Módulo 1 del Curso Completo de Express.js*
*Última actualización: Diciembre 2024*
