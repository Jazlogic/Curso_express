# ⚙️ Configuración del Entorno de Desarrollo

## 📋 Prerrequisitos

### **Sistema Operativo Compatible:**
- ✅ **Windows** 10/11 (64-bit)
- ✅ **macOS** 10.15 o superior
- ✅ **Linux** Ubuntu 18.04+, CentOS 7+, etc.

### **Requisitos Mínimos:**
- **RAM**: 4GB mínimo, 8GB recomendado
- **Espacio en disco**: 2GB mínimo
- **Procesador**: Dual-core 2.0GHz o superior
- **Conexión a internet**: Para descargar paquetes

---

## 🚀 Instalación de Node.js

### **Opción 1: Instalación Directa (Recomendada para principiantes)**

#### **Windows:**
1. Ve a [nodejs.org](https://nodejs.org/)
2. Descarga la versión LTS (Long Term Support)
3. Ejecuta el instalador `.msi`
4. Sigue el asistente de instalación
5. Reinicia tu terminal/PowerShell

#### **macOS:**
1. Ve a [nodejs.org](https://nodejs.org/)
2. Descarga la versión LTS para macOS
3. Abre el archivo `.pkg` descargado
4. Sigue el asistente de instalación
5. Reinicia tu terminal

#### **Linux (Ubuntu/Debian):**
```bash
# Actualizar repositorios
sudo apt update

# Instalar Node.js y npm
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt-get install -y nodejs

# Verificar instalación
node --version
npm --version
```

### **Opción 2: Gestor de Versiones (Recomendada para desarrolladores)**

#### **Windows (nvm-windows):**
```bash
# Instalar nvm-windows desde: https://github.com/coreybutler/nvm-windows/releases

# Después de instalar nvm
nvm install lts
nvm use lts
```

#### **macOS/Linux (nvm):**
```bash
# Instalar nvm
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash

# Reiniciar terminal o ejecutar
source ~/.bashrc

# Instalar Node.js LTS
nvm install --lts
nvm use --lts
```

### **Verificación de la Instalación:**
```bash
# Verificar Node.js
node --version
# Debería mostrar: v18.x.x o v20.x.x

# Verificar npm
npm --version
# Debería mostrar: 9.x.x o 10.x.x

# Verificar npx
npx --version
# Debería mostrar: 9.x.x o 10.x.x
```

---

## 📦 Configuración de npm

### **Configuración Inicial:**
```bash
# Configurar usuario npm (opcional)
npm config set init.author.name "Tu Nombre"
npm config set init.author.email "tu@email.com"
npm config set init.license "MIT"

# Ver configuración actual
npm config list
```

### **Configuración de Proxy (si es necesario):**
```bash
# Configurar proxy HTTP
npm config set proxy http://proxy.company.com:8080
npm config set https-proxy http://proxy.company.com:8080

# Configurar registro npm (si usas registro privado)
npm config set registry https://registry.npmjs.org/
```

### **Configuración de Seguridad:**
```bash
# Habilitar auditoría de seguridad
npm config set audit true

# Configurar nivel de logging
npm config set loglevel warn
```

---

## 🏗️ Creación de un Proyecto

### **1. Crear Directorio del Proyecto:**
```bash
# Crear directorio
mkdir mi-primer-express
cd mi-primer-express

# Verificar ubicación
pwd
```

### **2. Inicializar Proyecto npm:**
```bash
# Inicializar con valores por defecto
npm init -y

# O inicializar interactivamente
npm init
```

### **3. Estructura de Directorios Recomendada:**
```bash
# Crear estructura de directorios
mkdir src
mkdir src/routes
mkdir src/controllers
mkdir src/middleware
mkdir src/models
mkdir src/services
mkdir src/config
mkdir public
mkdir tests
mkdir logs

# Ver estructura creada
tree
# En Windows: dir /s
```

### **4. Instalar Dependencias:**
```bash
# Dependencias de producción
npm install express

# Dependencias de desarrollo
npm install --save-dev nodemon dotenv

# Dependencias opcionales pero recomendadas
npm install cors helmet morgan
npm install --save-dev @types/node @types/express
```

---

## 📁 Estructura de Directorios Detallada

### **Estructura Completa Recomendada:**
```
mi-primer-express/
├── src/                    # Código fuente
│   ├── routes/            # Definición de rutas
│   │   ├── index.js       # Rutas principales
│   │   ├── userRoutes.js  # Rutas de usuarios
│   │   └── apiRoutes.js   # Rutas de API
│   ├── controllers/       # Controladores
│   │   ├── userController.js
│   │   └── apiController.js
│   ├── middleware/        # Middleware personalizado
│   │   ├── auth.js
│   │   ├── validation.js
│   │   └── errorHandler.js
│   ├── models/            # Modelos de datos
│   │   └── User.js
│   ├── services/          # Servicios de negocio
│   │   └── userService.js
│   ├── config/            # Configuración
│   │   ├── database.js
│   │   └── environment.js
│   ├── utils/             # Utilidades
│   │   └── helpers.js
│   └── app.js             # Punto de entrada
├── public/                # Archivos estáticos
│   ├── css/
│   ├── js/
│   └── images/
├── uploads/               # Archivos subidos
├── logs/                  # Archivos de log
├── tests/                 # Tests
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── docs/                  # Documentación
├── .env                   # Variables de entorno
├── .env.example          # Ejemplo de variables
├── .gitignore            # Archivos a ignorar por Git
├── package.json           # Dependencias y scripts
├── README.md              # Documentación del proyecto
└── .eslintrc.js          # Configuración de ESLint
```

### **Explicación de Cada Directorio:**

#### **`src/` - Código Fuente:**
- **`routes/`**: Definición de endpoints de la API
- **`controllers/`**: Lógica de manejo de peticiones
- **`middleware/`**: Funciones intermedias (auth, validación, etc.)
- **`models/`**: Esquemas y modelos de datos
- **`services/`**: Lógica de negocio reutilizable
- **`config/`**: Configuración de la aplicación
- **`utils/`**: Funciones auxiliares y helpers

#### **`public/` - Archivos Estáticos:**
- **`css/`**: Hojas de estilo
- **`js/`**: JavaScript del cliente
- **`images/`**: Imágenes y recursos visuales

#### **`uploads/` - Archivos Subidos:**
- Archivos temporales o permanentes subidos por usuarios
- Imágenes de perfil, documentos, etc.

#### **`logs/` - Archivos de Log:**
- Logs de aplicación
- Logs de errores
- Logs de acceso

---

## 🔧 Configuración de Variables de Entorno

### **1. Crear Archivo .env:**
```bash
# Crear archivo .env
touch .env
# En Windows: echo. > .env
```

### **2. Contenido del Archivo .env:**
```bash
# Configuración del servidor
PORT=3000
NODE_ENV=development

# Configuración de base de datos
DB_HOST=localhost
DB_PORT=27017
DB_NAME=mi_app
DB_USER=usuario
DB_PASSWORD=contraseña

# Configuración de JWT
JWT_SECRET=mi_secreto_super_seguro
JWT_EXPIRES_IN=24h

# Configuración de logging
LOG_LEVEL=info
LOG_FILE=logs/app.log

# Configuración de CORS
CORS_ORIGIN=http://localhost:3000

# Configuración de rate limiting
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100
```

### **3. Crear Archivo .env.example:**
```bash
# Crear archivo de ejemplo
touch .env.example
```

```bash
# .env.example
PORT=3000
NODE_ENV=development
DB_HOST=localhost
DB_PORT=27017
DB_NAME=mi_app
DB_USER=usuario
DB_PASSWORD=contraseña
JWT_SECRET=tu_secreto_aqui
JWT_EXPIRES_IN=24h
LOG_LEVEL=info
CORS_ORIGIN=http://localhost:3000
```

### **4. Configurar .gitignore:**
```bash
# Crear archivo .gitignore
touch .gitignore
```

```gitignore
# Dependencias
node_modules/
npm-debug.log*
yarn-debug.log*
yarn-error.log*

# Variables de entorno
.env
.env.local
.env.development.local
.env.test.local
.env.production.local

# Logs
logs/
*.log

# Archivos temporales
tmp/
temp/
uploads/

# Cobertura de tests
coverage/

# Archivos del sistema
.DS_Store
Thumbs.db

# IDEs
.vscode/
.idea/
*.swp
*.swo

# Build
dist/
build/
```

---

## 📝 Configuración de package.json

### **1. Scripts Básicos:**
```json
{
  "name": "mi-primer-express",
  "version": "1.0.0",
  "description": "Mi primera aplicación Express.js",
  "main": "src/app.js",
  "scripts": {
    "start": "node src/app.js",
    "dev": "nodemon src/app.js",
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage",
    "lint": "eslint src/",
    "lint:fix": "eslint src/ --fix",
    "format": "prettier --write src/",
    "build": "echo 'No build step required'",
    "clean": "rimraf logs/* uploads/*"
  },
  "keywords": ["express", "nodejs", "api", "rest"],
  "author": "Tu Nombre",
  "license": "MIT"
}
```

### **2. Dependencias Recomendadas:**
```json
{
  "dependencies": {
    "express": "^4.18.2",
    "cors": "^2.8.5",
    "helmet": "^7.1.0",
    "morgan": "^1.10.0",
    "dotenv": "^16.3.1",
    "express-rate-limit": "^7.1.5",
    "express-validator": "^7.0.1",
    "multer": "^1.4.5-lts.1",
    "bcryptjs": "^2.4.3",
    "jsonwebtoken": "^9.0.2"
  },
  "devDependencies": {
    "nodemon": "^3.0.2",
    "@types/node": "^20.8.0",
    "@types/express": "^4.17.20",
    "jest": "^29.7.0",
    "supertest": "^6.3.3",
    "eslint": "^8.51.0",
    "prettier": "^3.0.3",
    "rimraf": "^5.0.5"
  }
}
```

---

## 🛠️ Herramientas de Desarrollo

### **1. Nodemon (Reinicio Automático):**
```bash
# Instalar nodemon
npm install --save-dev nodemon

# Configurar en package.json
{
  "scripts": {
    "dev": "nodemon src/app.js"
  }
}

# Configuración de nodemon (nodemon.json)
{
  "watch": ["src/"],
  "ext": "js,json",
  "ignore": ["node_modules/", "logs/", "uploads/"],
  "env": {
    "NODE_ENV": "development"
  }
}
```

### **2. ESLint (Linting de Código):**
```bash
# Instalar ESLint
npm install --save-dev eslint

# Inicializar configuración
npx eslint --init

# Configuración básica (.eslintrc.js)
module.exports = {
  env: {
    node: true,
    es2021: true
  },
  extends: ['eslint:recommended'],
  parserOptions: {
    ecmaVersion: 12,
    sourceType: 'module'
  },
  rules: {
    'no-console': 'warn',
    'no-unused-vars': 'warn'
  }
};
```

### **3. Prettier (Formateo de Código):**
```bash
# Instalar Prettier
npm install --save-dev prettier

# Configuración (.prettierrc)
{
  "semi": true,
  "trailingComma": "es5",
  "singleQuote": true,
  "printWidth": 80,
  "tabWidth": 2
}
```

---

## 🧪 Verificación de la Configuración

### **1. Test de Instalación:**
```bash
# Verificar que todo funciona
npm run dev

# Deberías ver algo como:
# [nodemon] starting `node src/app.js`
# Servidor corriendo en http://localhost:3000
```

### **2. Test de Estructura:**
```bash
# Verificar estructura de directorios
tree -I node_modules
# En Windows: dir /s /b

# Verificar archivos de configuración
ls -la
# En Windows: dir
```

### **3. Test de Dependencias:**
```bash
# Verificar dependencias instaladas
npm list --depth=0

# Verificar scripts disponibles
npm run
```

---

## 🚨 Solución de Problemas Comunes

### **Problema: Node.js no se reconoce**
```bash
# Solución: Verificar PATH
echo $PATH
# En Windows: echo %PATH%

# Agregar Node.js al PATH si es necesario
export PATH=$PATH:/usr/local/bin/node
# En Windows: set PATH=%PATH%;C:\Program Files\nodejs\
```

### **Problema: npm no se reconoce**
```bash
# Solución: Reinstalar Node.js
# npm viene incluido con Node.js

# Verificar instalación
node --version
npm --version
```

### **Problema: Permisos en Linux/macOS**
```bash
# Solución: Cambiar permisos
sudo chown -R $USER:$GROUP ~/.npm
sudo chown -R $USER:$GROUP ~/.config
```

### **Problema: Puerto ya en uso**
```bash
# Solución: Cambiar puerto en .env
PORT=3001

# O matar proceso en el puerto
lsof -ti:3000 | xargs kill -9
# En Windows: netstat -ano | findstr :3000
```

---

## 📚 Próximos Pasos

### **Después de completar esta configuración:**

1. ✅ **Node.js instalado** y funcionando
2. ✅ **npm configurado** correctamente
3. ✅ **Proyecto inicializado** con estructura básica
4. ✅ **Dependencias instaladas** (Express.js, nodemon, etc.)
5. ✅ **Variables de entorno** configuradas
6. ✅ **Scripts de desarrollo** configurados

### **Próximo paso:**
- [Crear tu primer servidor Express.js](03-first-server.md)

---

## 🔗 Recursos Adicionales

### **Documentación:**
- [Node.js Installation Guide](https://nodejs.org/en/download/)
- [npm Configuration](https://docs.npmjs.com/cli/v8/using-npm/config)
- [Express.js Installation](https://expressjs.com/en/starter/installing.html)

### **Herramientas Recomendadas:**
- [Visual Studio Code](https://code.visualstudio.com/) - Editor de código
- [Postman](https://www.postman.com/) - Cliente HTTP para testing
- [Insomnia](https://insomnia.rest/) - Alternativa a Postman
- [Git](https://git-scm.com/) - Control de versiones

---

*Contenido del Módulo 1: Fundamentos de Express.js*
*Archivo: 02-environment-setup.md*
