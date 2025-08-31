# 🐳 Fundamentos de Docker y Contenedores

## 🎯 Objetivo

Dominar los conceptos fundamentales de Docker, crear imágenes optimizadas, gestionar contenedores eficientemente y entender las mejores prácticas para entornos de producción.

---

## 📚 Conceptos Fundamentales

### **¿Qué es Docker?**

Docker es una plataforma para desarrollar, enviar y ejecutar aplicaciones en contenedores. Los contenedores son unidades estandarizadas de software que incluyen todo lo necesario para ejecutar una aplicación.

### **Ventajas de Docker**

- **Portabilidad**: Funciona igual en cualquier entorno
- **Consistencia**: Mismo comportamiento en desarrollo y producción
- **Aislamiento**: Aplicaciones independientes y seguras
- **Eficiencia**: Menor uso de recursos que máquinas virtuales
- **Escalabilidad**: Fácil replicación y distribución

---

## 🏗️ Arquitectura de Docker

### **Componentes Principales**

```
┌─────────────────────────────────────────────────────────┐
│                    Docker Host                         │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐ │
│  │   Docker    │    │   Docker    │    │   Docker    │ │
│  │  Container  │    │  Container  │    │  Container  │ │
│  └─────────────┘    └─────────────┘    └─────────────┘ │
├─────────────────────────────────────────────────────────┤
│                    Docker Engine                        │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐ │
│  │   Docker    │    │   Docker    │    │   Docker    │ │
│  │    Daemon   │    │   Client    │    │   Registry  │ │
│  └─────────────┘    └─────────────┘    └─────────────┘ │
└─────────────────────────────────────────────────────────┘
```

### **Docker Daemon**
- Servicio que ejecuta en segundo plano
- Gestiona imágenes, contenedores, redes y volúmenes
- Escucha comandos del Docker Client

### **Docker Client**
- Interfaz de línea de comandos (CLI)
- Envía comandos al Docker Daemon
- Puede ser local o remoto

### **Docker Registry**
- Almacén de imágenes Docker
- Docker Hub (público)
- Registros privados (AWS ECR, Google GCR, Azure ACR)

---

## 🖼️ Imágenes Docker

### **¿Qué es una Imagen?**

Una imagen Docker es un template inmutable que contiene:
- Sistema operativo base
- Dependencias de la aplicación
- Código de la aplicación
- Configuración del entorno

### **Capas de Imágenes**

```
┌─────────────────────────────────────────────────────────┐
│                    Image Layer                          │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │
│  │   App Code  │  │ Dependencies│  │     OS      │    │
│  │   (Layer 3) │  │  (Layer 2) │  │  (Layer 1) │    │
│  └─────────────┘  └─────────────┘  └─────────────┘    │
└─────────────────────────────────────────────────────────┘
```

### **Comandos Básicos de Imágenes**

```bash
# Listar imágenes locales
docker images
docker image ls

# Descargar imagen desde Docker Hub
docker pull node:18-alpine

# Construir imagen desde Dockerfile
docker build -t my-app:latest .

# Eliminar imagen
docker rmi my-app:latest
docker image rm my-app:latest

# Inspeccionar imagen
docker inspect node:18-alpine

# Historial de capas
docker history node:18-alpine
```

---

## 📦 Contenedores Docker

### **¿Qué es un Contenedor?**

Un contenedor es una instancia ejecutable de una imagen. Puede ser:
- **Running**: En ejecución
- **Stopped**: Detenido
- **Exited**: Terminado

### **Ciclo de Vida del Contenedor**

```
    Created
       │
       ▼
    Running ←──────┐
       │           │
       ▼           │
    Paused         │
       │           │
       ▼           │
    Stopped        │
       │           │
       ▼           │
    Exited         │
       │           │
       └───────────┘
```

### **Comandos Básicos de Contenedores**

```bash
# Crear y ejecutar contenedor
docker run -d --name my-container -p 3000:3000 my-app:latest

# Listar contenedores
docker ps          # Solo contenedores ejecutándose
docker ps -a       # Todos los contenedores

# Iniciar contenedor detenido
docker start my-container

# Detener contenedor
docker stop my-container

# Reiniciar contenedor
docker restart my-container

# Eliminar contenedor
docker rm my-container

# Ver logs del contenedor
docker logs my-container
docker logs -f my-container  # Seguir logs en tiempo real

# Ejecutar comando en contenedor ejecutándose
docker exec -it my-container /bin/bash

# Inspeccionar contenedor
docker inspect my-container
```

---

## 📝 Dockerfiles

### **Estructura Básica**

```dockerfile
# Imagen base
FROM node:18-alpine

# Metadatos
LABEL maintainer="dev@company.com"
LABEL version="1.0.0"

# Directorio de trabajo
WORKDIR /app

# Copiar archivos de dependencias
COPY package*.json ./

# Instalar dependencias
RUN npm ci --only=production

# Copiar código de la aplicación
COPY . .

# Exponer puerto
EXPOSE 3000

# Usuario no-root para seguridad
USER node

# Comando de inicio
CMD ["npm", "start"]
```

### **Instrucciones Principales**

#### **FROM**
```dockerfile
# Imagen base
FROM node:18-alpine

# Con tag específico
FROM node:18.17.0-alpine3.18

# Con digest SHA
FROM node@sha256:abc123...
```

#### **COPY vs ADD**
```dockerfile
# COPY - Copia simple de archivos
COPY package*.json ./
COPY src/ ./src/

# ADD - Con funcionalidades adicionales
ADD https://example.com/file.txt ./
ADD archive.tar.gz /tmp/
```

#### **RUN**
```dockerfile
# Instalación de dependencias
RUN npm ci --only=production

# Múltiples comandos en una capa
RUN apk add --no-cache \
    curl \
    wget \
    && rm -rf /var/cache/apk/*

# Limpieza en la misma capa
RUN npm install && npm cache clean --force
```

#### **ENV vs ARG**
```dockerfile
# ENV - Variables de entorno en tiempo de ejecución
ENV NODE_ENV=production
ENV PORT=3000

# ARG - Variables de construcción
ARG BUILD_VERSION
ARG NODE_VERSION=18
FROM node:${NODE_VERSION}-alpine
```

### **Multi-stage Builds**

```dockerfile
# Stage 1: Build
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: Production
FROM node:18-alpine AS production
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY --from=builder /app/dist ./dist
EXPOSE 3000
CMD ["npm", "start"]
```

---

## 🔧 Docker Compose

### **¿Qué es Docker Compose?**

Docker Compose es una herramienta para definir y ejecutar aplicaciones Docker multi-contenedor usando archivos YAML.

### **Archivo docker-compose.yml Básico**

```yaml
version: '3.8'

services:
  # Aplicación principal
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgresql://user:pass@db:5432/myapp
    depends_on:
      - db
      - redis
    volumes:
      - ./logs:/app/logs
    networks:
      - app-network

  # Base de datos
  db:
    image: postgres:15-alpine
    environment:
      - POSTGRES_DB=myapp
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=pass
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - app-network

  # Cache Redis
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    networks:
      - app-network

volumes:
  postgres_data:
  redis_data:

networks:
  app-network:
    driver: bridge
```

### **Comandos de Docker Compose**

```bash
# Iniciar servicios
docker-compose up

# Ejecutar en segundo plano
docker-compose up -d

# Ver logs
docker-compose logs
docker-compose logs -f app

# Detener servicios
docker-compose down

# Reconstruir y reiniciar
docker-compose up --build

# Escalar servicios
docker-compose up --scale app=3

# Ejecutar comando en servicio específico
docker-compose exec app npm test
```

---

## 🚀 Optimización de Imágenes

### **Mejores Prácticas**

#### **1. Usar Imágenes Base Ligeras**
```dockerfile
# ❌ Malo
FROM ubuntu:22.04

# ✅ Bueno
FROM alpine:3.18
FROM node:18-alpine
FROM python:3.11-slim
```

#### **2. Minimizar Número de Capas**
```dockerfile
# ❌ Malo - Múltiples capas
RUN apt-get update
RUN apt-get install -y curl
RUN apt-get install -y wget

# ✅ Bueno - Una sola capa
RUN apt-get update && \
    apt-get install -y \
    curl \
    wget \
    && rm -rf /var/lib/apt/lists/*
```

#### **3. Usar .dockerignore**
```dockerignore
node_modules
npm-debug.log
.git
.gitignore
README.md
.env
.nyc_output
coverage
.DS_Store
```

#### **4. Optimizar Dependencias**
```dockerfile
# Copiar solo package.json primero
COPY package*.json ./
RUN npm ci --only=production

# Luego copiar código
COPY . .
```

#### **5. Usar Usuario No-Root**
```dockerfile
# Crear usuario no-root
RUN addgroup -g 1001 -S nodejs
RUN adduser -S nodejs -u 1001

# Cambiar a usuario no-root
USER nodejs
```

### **Ejemplo de Dockerfile Optimizado**

```dockerfile
# Multi-stage build para Node.js
FROM node:18-alpine AS builder

# Instalar dependencias de construcción
RUN apk add --no-cache python3 make g++

WORKDIR /app

# Copiar archivos de dependencias
COPY package*.json ./

# Instalar todas las dependencias (incluyendo devDependencies)
RUN npm ci

# Copiar código fuente
COPY . .

# Construir aplicación
RUN npm run build

# Stage de producción
FROM node:18-alpine AS production

# Crear usuario no-root
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001

WORKDIR /app

# Copiar solo archivos necesarios
COPY package*.json ./
RUN npm ci --only=production && npm cache clean --force

# Copiar archivos construidos
COPY --from=builder --chown=nodejs:nodejs /app/dist ./dist

# Cambiar a usuario no-root
USER nodejs

# Exponer puerto
EXPOSE 3000

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD node healthcheck.js

# Comando de inicio
CMD ["npm", "start"]
```

---

## 🔒 Seguridad en Docker

### **Principios de Seguridad**

#### **1. Usar Imágenes Oficiales y Actualizadas**
```dockerfile
# ✅ Bueno - Imagen oficial y actualizada
FROM node:18.17.0-alpine3.18

# ❌ Malo - Imagen no oficial o desactualizada
FROM someuser/node:latest
```

#### **2. Escanear Vulnerabilidades**
```bash
# Usar Trivy para escanear imágenes
trivy image my-app:latest

# Usar Snyk
snyk container test my-app:latest

# Usar Docker Scout
docker scout cves my-app:latest
```

#### **3. Minimizar Superficie de Ataque**
```dockerfile
# ✅ Bueno - Solo paquetes necesarios
RUN apk add --no-cache curl

# ❌ Malo - Paquetes innecesarios
RUN apk add --no-cache curl wget vim nano
```

#### **4. Usar Usuarios No-Root**
```dockerfile
# Crear usuario específico
RUN adduser -D -s /bin/sh appuser
USER appuser
```

#### **5. Firmar Imágenes**
```bash
# Firmar imagen con Docker Content Trust
export DOCKER_CONTENT_TRUST=1
docker build -t my-app:latest .
```

---

## 📊 Monitoreo y Debugging

### **Comandos de Monitoreo**

```bash
# Estadísticas de contenedores
docker stats

# Uso de recursos en tiempo real
docker stats --format "table {{.Container}}\t{{.CPUPerc}}\t{{.MemUsage}}"

# Información detallada del sistema
docker system df

# Limpiar recursos no utilizados
docker system prune -a

# Ver información del daemon
docker info
```

### **Debugging de Contenedores**

```bash
# Ver logs en tiempo real
docker logs -f container_name

# Ejecutar shell interactivo
docker exec -it container_name /bin/bash

# Inspeccionar contenedor
docker inspect container_name

# Ver cambios en el sistema de archivos
docker diff container_name

# Exportar contenedor
docker export container_name > container.tar

# Importar contenedor
docker import container.tar new_image:tag
```

---

## 🧪 Testing de Imágenes Docker

### **Testing con Docker**

```bash
# Ejecutar tests en contenedor
docker run --rm my-app:latest npm test

# Testing de integración
docker-compose -f docker-compose.test.yml up --abort-on-container-exit

# Testing de seguridad
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
  aquasec/trivy image my-app:latest

# Testing de performance
docker run --rm my-app:latest npm run test:performance
```

### **Dockerfile Testing**

```dockerfile
# Dockerfile para testing
FROM my-app:latest

# Instalar dependencias de testing
RUN npm install --only=dev

# Copiar archivos de testing
COPY tests/ ./tests/

# Ejecutar tests
CMD ["npm", "test"]
```

---

## 🎯 Ejercicios Prácticos

### **Ejercicio 1: Crear Imagen Básica**
Crear una imagen Docker para una aplicación Node.js simple.

### **Ejercicio 2: Multi-stage Build**
Implementar un multi-stage build para optimizar el tamaño de la imagen.

### **Ejercicio 3: Docker Compose**
Crear un archivo docker-compose.yml para una aplicación con base de datos.

### **Ejercicio 4: Optimización**
Optimizar una imagen Docker existente siguiendo las mejores prácticas.

### **Ejercicio 5: Seguridad**
Implementar medidas de seguridad en una imagen Docker.

---

## 🔗 Próximos Pasos

### **Después de dominar Docker:**
- [CI/CD Pipelines](02-ci-cd-pipelines.md)
- [Kubernetes Basics](03-kubernetes-basics.md)

### **Recursos Adicionales:**
- [Docker Documentation](https://docs.docker.com/)
- [Docker Best Practices](https://docs.docker.com/develop/dev-best-practices/)
- [Docker Security](https://docs.docker.com/engine/security/)

---

*Contenido del Módulo 8: DevOps y CI/CD*  
*Archivo: 01-docker-fundamentals.md*
