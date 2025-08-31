# 🖥️ Primer Servidor Express.js

## 🎯 Objetivo

Crear tu primer servidor web funcional con Express.js que responda a peticiones HTTP básicas y esté configurado para desarrollo.

---

## 🚀 Creación del Servidor Básico

### **1. Archivo Principal: `src/app.js`**

```javascript
// src/app.js
const express = require('express');
const app = express();
const PORT = process.env.PORT || 3000;

// Middleware para parsear JSON
app.use(express.json());

// Middleware para parsear datos de formulario
app.use(express.urlencoded({ extended: true }));

// Ruta de prueba
app.get('/', (req, res) => {
  res.json({ 
    message: '¡Hola desde Express.js!',
    timestamp: new Date().toISOString(),
    version: '1.0.0'
  });
});

// Ruta de estado del servidor
app.get('/health', (req, res) => {
  res.json({
    status: 'OK',
    uptime: process.uptime(),
    timestamp: new Date().toISOString(),
    environment: process.env.NODE_ENV || 'development'
  });
});

// Iniciar servidor
app.listen(PORT, () => {
  console.log(`🚀 Servidor corriendo en http://localhost:${PORT}`);
  console.log(`📊 Health check: http://localhost:${PORT}/health`);
  console.log(`🌍 Entorno: ${process.env.NODE_ENV || 'development'}`);
});

// Manejo de señales de terminación
process.on('SIGTERM', () => {
  console.log('🛑 Señal SIGTERM recibida, cerrando servidor...');
  process.exit(0);
});

process.on('SIGINT', () => {
  console.log('🛑 Señal SIGINT recibida, cerrando servidor...');
  process.exit(0);
});
```

### **2. Archivo de Configuración: `src/config/server.js`**

```javascript
// src/config/server.js
const path = require('path');

const serverConfig = {
  // Configuración del servidor
  port: process.env.PORT || 3000,
  host: process.env.HOST || 'localhost',
  
  // Configuración de entorno
  environment: process.env.NODE_ENV || 'development',
  isDevelopment: process.env.NODE_ENV === 'development',
  isProduction: process.env.NODE_ENV === 'production',
  isTest: process.env.NODE_ENV === 'test',
  
  // Configuración de archivos estáticos
  staticPath: path.join(__dirname, '../../public'),
  uploadsPath: path.join(__dirname, '../../uploads'),
  
  // Configuración de CORS
  cors: {
    origin: process.env.CORS_ORIGIN || 'http://localhost:3000',
    credentials: true
  },
  
  // Configuración de rate limiting
  rateLimit: {
    windowMs: parseInt(process.env.RATE_LIMIT_WINDOW_MS) || 15 * 60 * 1000, // 15 minutos
    max: parseInt(process.env.RATE_LIMIT_MAX_REQUESTS) || 100
  },
  
  // Configuración de logging
  logging: {
    level: process.env.LOG_LEVEL || 'info',
    file: process.env.LOG_FILE || 'logs/app.log'
  }
};

module.exports = serverConfig;
```

---

## ⚙️ Configuración de Variables de Entorno

### **1. Archivo `.env`**

```bash
# .env
# Configuración del servidor
PORT=3000
HOST=localhost
NODE_ENV=development

# Configuración de logging
LOG_LEVEL=info
LOG_FILE=logs/app.log

# Configuración de CORS
CORS_ORIGIN=http://localhost:3000

# Configuración de rate limiting
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100

# Configuración de seguridad
HELMET_ENABLED=true
CORS_ENABLED=true
RATE_LIMIT_ENABLED=true
```

### **2. Cargar Variables de Entorno**

```javascript
// src/app.js (al inicio)
require('dotenv').config();

// Verificar variables críticas
if (!process.env.NODE_ENV) {
  console.warn('⚠️  NODE_ENV no configurado, usando "development" por defecto');
}

if (!process.env.PORT) {
  console.warn('⚠️  PORT no configurado, usando 3000 por defecto');
}
```

---

## 🔧 Configuración Avanzada del Servidor

### **1. Servidor con Configuración Completa**

```javascript
// src/app.js
const express = require('express');
const cors = require('cors');
const helmet = require('helmet');
const morgan = require('morgan');
const path = require('path');
require('dotenv').config();

const serverConfig = require('./config/server');

const app = express();

// Middleware de seguridad
if (process.env.HELMET_ENABLED !== 'false') {
  app.use(helmet());
}

// Middleware de CORS
if (process.env.CORS_ENABLED !== 'false') {
  app.use(cors(serverConfig.cors));
}

// Middleware de logging
if (serverConfig.isDevelopment) {
  app.use(morgan('dev'));
} else {
  app.use(morgan('combined'));
}

// Middleware para parsear JSON
app.use(express.json({ limit: '10mb' }));
app.use(express.urlencoded({ extended: true, limit: '10mb' }));

// Servir archivos estáticos
app.use('/public', express.static(serverConfig.staticPath));
app.use('/uploads', express.static(serverConfig.uploadsPath));

// Middleware personalizado de logging
app.use((req, res, next) => {
  console.log(`📝 ${new Date().toISOString()} - ${req.method} ${req.url}`);
  next();
});

// Rutas básicas
app.get('/', (req, res) => {
  res.json({
    message: '¡Bienvenido a tu primer servidor Express.js!',
    timestamp: new Date().toISOString(),
    version: '1.0.0',
    environment: serverConfig.environment,
    endpoints: {
      health: '/health',
      info: '/info',
      public: '/public',
      uploads: '/uploads'
    }
  });
});

app.get('/health', (req, res) => {
  res.json({
    status: 'OK',
    uptime: process.uptime(),
    timestamp: new Date().toISOString(),
    environment: serverConfig.environment,
    memory: process.memoryUsage(),
    platform: process.platform,
    nodeVersion: process.version
  });
});

app.get('/info', (req, res) => {
  res.json({
    app: {
      name: 'Mi Primer Express',
      version: '1.0.0',
      description: 'Servidor básico de Express.js'
    },
    server: {
      port: serverConfig.port,
      host: serverConfig.host,
      environment: serverConfig.environment
    },
    system: {
      platform: process.platform,
      arch: process.arch,
      nodeVersion: process.version,
      uptime: process.uptime()
    }
  });
});

// Middleware de manejo de errores 404
app.use('*', (req, res) => {
  res.status(404).json({
    error: 'Ruta no encontrada',
    message: `La ruta ${req.originalUrl} no existe`,
    timestamp: new Date().toISOString(),
    availableEndpoints: ['/', '/health', '/info', '/public', '/uploads']
  });
});

// Middleware de manejo de errores global
app.use((err, req, res, next) => {
  console.error('❌ Error:', err);
  
  res.status(err.status || 500).json({
    error: {
      message: err.message || 'Error interno del servidor',
      status: err.status || 500,
      timestamp: new Date().toISOString(),
      ...(serverConfig.isDevelopment && { stack: err.stack })
    }
  });
});

// Función para iniciar el servidor
const startServer = () => {
  return new Promise((resolve, reject) => {
    const server = app.listen(serverConfig.port, serverConfig.host, (err) => {
      if (err) {
        reject(err);
        return;
      }
      
      console.log('🚀 Servidor iniciado exitosamente!');
      console.log(`📍 URL: http://${serverConfig.host}:${serverConfig.port}`);
      console.log(`📊 Health: http://${serverConfig.host}:${serverConfig.port}/health`);
      console.log(`ℹ️  Info: http://${serverConfig.host}:${serverConfig.port}/info`);
      console.log(`🌍 Entorno: ${serverConfig.environment}`);
      console.log(`⏰ Timestamp: ${new Date().toISOString()}`);
      
      resolve(server);
    });
    
    // Manejo de errores del servidor
    server.on('error', (err) => {
      console.error('❌ Error del servidor:', err);
      reject(err);
    });
  });
};

// Manejo de señales de terminación
const gracefulShutdown = (signal) => {
  console.log(`\n🛑 Señal ${signal} recibida, cerrando servidor...`);
  process.exit(0);
};

process.on('SIGTERM', () => gracefulShutdown('SIGTERM'));
process.on('SIGINT', () => gracefulShutdown('SIGINT'));

// Iniciar servidor si este archivo se ejecuta directamente
if (require.main === module) {
  startServer().catch((err) => {
    console.error('❌ Error iniciando servidor:', err);
    process.exit(1);
  });
}

module.exports = { app, startServer };
```

---

## 📁 Estructura de Archivos Estáticos

### **1. Crear Archivos de Prueba**

```bash
# Crear directorio public
mkdir -p public/css public/js public/images

# Crear archivo CSS básico
touch public/css/style.css
```

```css
/* public/css/style.css */
body {
  font-family: 'Arial', sans-serif;
  margin: 0;
  padding: 20px;
  background-color: #f5f5f5;
}

.container {
  max-width: 800px;
  margin: 0 auto;
  background: white;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}

h1 {
  color: #333;
  text-align: center;
}

.endpoint {
  background: #f8f9fa;
  padding: 15px;
  margin: 10px 0;
  border-radius: 5px;
  border-left: 4px solid #007bff;
}

.method {
  font-weight: bold;
  color: #007bff;
}

.url {
  font-family: monospace;
  background: #e9ecef;
  padding: 2px 6px;
  border-radius: 3px;
}
```

### **2. Crear Archivo HTML de Prueba**

```html
<!-- public/index.html -->
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mi Primer Servidor Express.js</title>
    <link rel="stylesheet" href="/public/css/style.css">
</head>
<body>
    <div class="container">
        <h1>🚀 Mi Primer Servidor Express.js</h1>
        
        <div class="endpoint">
            <div class="method">GET</div>
            <div class="url">/</div>
            <p>Página principal del servidor</p>
        </div>
        
        <div class="endpoint">
            <div class="method">GET</div>
            <div class="url">/health</div>
            <p>Estado de salud del servidor</p>
        </div>
        
        <div class="endpoint">
            <div class="method">GET</div>
            <div class="url">/info</div>
            <p>Información del servidor y sistema</p>
        </div>
        
        <div class="endpoint">
            <div class="method">GET</div>
            <div class="url">/public</div>
            <p>Archivos estáticos (CSS, JS, imágenes)</p>
        </div>
        
        <div id="status"></div>
    </div>
    
    <script src="/public/js/app.js"></script>
</body>
</html>
```

### **3. Crear Archivo JavaScript del Cliente**

```javascript
// public/js/app.js
document.addEventListener('DOMContentLoaded', function() {
    const statusDiv = document.getElementById('status');
    
    // Función para verificar el estado del servidor
    async function checkServerStatus() {
        try {
            const response = await fetch('/health');
            const data = await response.json();
            
            statusDiv.innerHTML = `
                <div class="endpoint" style="border-left-color: #28a745;">
                    <h3>✅ Servidor Funcionando</h3>
                    <p><strong>Estado:</strong> ${data.status}</p>
                    <p><strong>Uptime:</strong> ${Math.floor(data.uptime)}s</p>
                    <p><strong>Entorno:</strong> ${data.environment}</p>
                    <p><strong>Última verificación:</strong> ${new Date().toLocaleTimeString()}</p>
                </div>
            `;
        } catch (error) {
            statusDiv.innerHTML = `
                <div class="endpoint" style="border-left-color: #dc3545;">
                    <h3>❌ Error del Servidor</h3>
                    <p><strong>Error:</strong> ${error.message}</p>
                    <p><strong>Última verificación:</strong> ${new Date().toLocaleTimeString()}</p>
                </div>
            `;
        }
    }
    
    // Verificar estado inicial
    checkServerStatus();
    
    // Verificar estado cada 30 segundos
    setInterval(checkServerStatus, 30000);
});
```

---

## 🚀 Scripts de Inicio

### **1. Scripts en `package.json`**

```json
{
  "scripts": {
    "start": "node src/app.js",
    "dev": "nodemon src/app.js",
    "dev:debug": "nodemon --inspect src/app.js",
    "dev:watch": "nodemon --watch src src/app.js",
    "test": "echo \"Error: no test specified\" && exit 1",
    "lint": "eslint src/",
    "lint:fix": "eslint src/ --fix"
  }
}
```

### **2. Configuración de Nodemon**

```json
// nodemon.json
{
  "watch": ["src/", "public/"],
  "ext": "js,json,html,css",
  "ignore": ["node_modules/", "logs/", "uploads/"],
  "env": {
    "NODE_ENV": "development"
  },
  "delay": "1000",
  "verbose": true
}
```

---

## 🧪 Testing del Servidor

### **1. Verificar Funcionamiento**

```bash
# Iniciar servidor en modo desarrollo
npm run dev

# En otra terminal, probar endpoints
curl http://localhost:3000
curl http://localhost:3000/health
curl http://localhost:3000/info
```

### **2. Verificar Archivos Estáticos**

```bash
# Verificar que se sirven archivos estáticos
curl http://localhost:3000/public/css/style.css
curl http://localhost:3000/public/index.html
```

### **3. Verificar en el Navegador**

1. Abrir `http://localhost:3000` - Debería mostrar la API
2. Abrir `http://localhost:3000/public/index.html` - Debería mostrar la página HTML
3. Verificar que el CSS se carga correctamente
4. Verificar que el JavaScript funciona y muestra el estado del servidor

---

## 🔍 Debugging y Logging

### **1. Logging Básico**

```javascript
// Agregar logging detallado
app.use((req, res, next) => {
  const start = Date.now();
  
  console.log(`📝 ${new Date().toISOString()} - ${req.method} ${req.url}`);
  console.log(`📋 Headers:`, req.headers);
  console.log(`📦 Body:`, req.body);
  console.log(`🔍 Query:`, req.query);
  console.log(`📍 Params:`, req.params);
  
  res.on('finish', () => {
    const duration = Date.now() - start;
    console.log(`✅ ${req.method} ${req.url} - ${res.statusCode} - ${duration}ms`);
  });
  
  next();
});
```

### **2. Debugging con Node.js Inspector**

```bash
# Iniciar con debugging habilitado
npm run dev:debug

# En Chrome, ir a chrome://inspect
# Hacer clic en "Open dedicated DevTools for Node"
```

---

## 🚨 Solución de Problemas Comunes

### **Problema: Puerto ya en uso**
```bash
# Solución 1: Cambiar puerto
PORT=3001 npm run dev

# Solución 2: Matar proceso en el puerto
# Linux/macOS
lsof -ti:3000 | xargs kill -9

# Windows
netstat -ano | findstr :3000
taskkill /PID <PID> /F
```

### **Problema: Archivos estáticos no se sirven**
```bash
# Verificar que el directorio public existe
ls -la public/

# Verificar permisos
chmod 755 public/

# Verificar ruta en el código
console.log('Static path:', serverConfig.staticPath);
```

### **Problema: Middleware no se ejecuta**
```javascript
// Verificar orden de middleware
// El orden es CRÍTICO en Express.js
app.use(express.json());        // 1. Parsear JSON
app.use(express.static(...));   // 2. Archivos estáticos
app.use(cors());               // 3. CORS
app.use(helmet());            // 4. Seguridad
app.use(morgan('dev'));       // 5. Logging
// ... rutas después
```

---

## 📚 Próximos Pasos

### **Después de completar este servidor básico:**

1. ✅ **Servidor Express.js** funcionando
2. ✅ **Variables de entorno** configuradas
3. ✅ **Archivos estáticos** servidos correctamente
4. ✅ **Endpoints básicos** implementados
5. ✅ **Manejo de errores** configurado
6. ✅ **Logging y debugging** implementado

### **Próximo paso:**
- [Implementar rutas HTTP básicas](04-http-routes.md)

---

## 🔗 Recursos Adicionales

### **Documentación:**
- [Express.js Application](https://expressjs.com/en/4x/api.html#app)
- [Express.js Static Files](https://expressjs.com/en/starter/static-files.html)
- [Express.js Error Handling](https://expressjs.com/en/guide/error-handling.html)

### **Herramientas de Testing:**
- [Postman](https://www.postman.com/) - Cliente HTTP
- [Insomnia](https://insomnia.rest/) - Alternativa a Postman
- [curl](https://curl.se/) - Cliente HTTP de línea de comandos

---

*Contenido del Módulo 1: Fundamentos de Express.js*
*Archivo: 03-first-server.md*
