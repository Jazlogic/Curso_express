# 📁 Manejo de Archivos y Uploads

## 🎯 Objetivo

Aprender a manejar archivos estáticos, implementar uploads de archivos con Multer, validar tipos de archivo y gestionar el almacenamiento de manera segura.

---

## 📂 Servir Archivos Estáticos

### **1. Configuración Básica de Archivos Estáticos**

```javascript
// Servir archivos estáticos desde múltiples directorios
app.use('/public', express.static('public'));
app.use('/uploads', express.static('uploads'));
app.use('/assets', express.static('assets'));

// Configuración avanzada de archivos estáticos
app.use('/public', express.static('public', {
  maxAge: '1d', // Cache por 1 día
  etag: true, // ETags habilitados
  lastModified: true, // Last-Modified headers
  setHeaders: (res, path) => {
    if (path.endsWith('.css')) {
      res.setHeader('Content-Type', 'text/css');
    }
    if (path.endsWith('.js')) {
      res.setHeader('Content-Type', 'application/javascript');
    }
    if (path.endsWith('.png') || path.endsWith('.jpg') || path.endsWith('.jpeg')) {
      res.setHeader('Content-Type', 'image/' + path.split('.').pop());
    }
  }
}));
```

### **2. Middleware de Seguridad para Archivos**

```javascript
const path = require('path');

const secureStaticFiles = (directory, options = {}) => {
  const {
    allowedExtensions = ['.html', '.css', '.js', '.png', '.jpg', '.jpeg', '.gif', '.svg'],
    maxAge = '1d'
  } = options;
  
  return (req, res, next) => {
    const filePath = req.path;
    const extension = path.extname(filePath).toLowerCase();
    
    // Verificar extensión permitida
    if (!allowedExtensions.includes(extension)) {
      return res.status(403).json({
        error: 'Tipo de archivo no permitido',
        allowedExtensions
      });
    }
    
    // Verificar ruta segura (no permitir acceso a directorios padre)
    if (filePath.includes('..')) {
      return res.status(403).json({
        error: 'Acceso denegado'
      });
    }
    
    next();
  };
};

// Aplicar middleware de seguridad
app.use('/public', secureStaticFiles('public'), express.static('public'));
```

---

## 📤 Upload de Archivos con Multer

### **1. Configuración Básica de Multer**

```javascript
const multer = require('multer');
const path = require('path');

// Configuración de almacenamiento
const storage = multer.diskStorage({
  destination: (req, file, cb) => {
    cb(null, 'uploads/');
  },
  filename: (req, file, cb) => {
    const uniqueSuffix = Date.now() + '-' + Math.round(Math.random() * 1E9);
    cb(null, file.fieldname + '-' + uniqueSuffix + path.extname(file.originalname));
  }
});

// Filtro de archivos
const fileFilter = (req, file, cb) => {
  const allowedTypes = ['image/jpeg', 'image/png', 'image/gif'];
  
  if (allowedTypes.includes(file.mimetype)) {
    cb(null, true);
  } else {
    cb(new Error('Tipo de archivo no permitido'), false);
  }
};

// Configuración de Multer
const upload = multer({
  storage: storage,
  fileFilter: fileFilter,
  limits: {
    fileSize: 5 * 1024 * 1024, // 5MB máximo
    files: 5 // máximo 5 archivos
  }
});
```

### **2. Middleware de Upload Avanzado**

```javascript
const createUploadMiddleware = (options = {}) => {
  const {
    fieldName = 'file',
    maxCount = 1,
    allowedMimeTypes = ['image/jpeg', 'image/png', 'image/gif'],
    maxFileSize = 5 * 1024 * 1024, // 5MB
    destination = 'uploads/',
    filename = null
  } = options;
  
  // Configuración de almacenamiento
  const storage = multer.diskStorage({
    destination: (req, file, cb) => {
      cb(null, destination);
    },
    filename: (req, file, cb) => {
      if (filename) {
        cb(null, filename(req, file));
      } else {
        const uniqueSuffix = Date.now() + '-' + Math.round(Math.random() * 1E9);
        cb(null, file.fieldname + '-' + uniqueSuffix + path.extname(file.originalname));
      }
    }
  });
  
  // Filtro de archivos
  const fileFilter = (req, file, cb) => {
    if (allowedMimeTypes.includes(file.mimetype)) {
      cb(null, true);
    } else {
      cb(new Error(`Tipo de archivo no permitido: ${file.originalname}`), false);
    }
  };
  
  // Configuración de Multer
  const multerConfig = multer({
    storage: storage,
    fileFilter: fileFilter,
    limits: {
      fileSize: maxFileSize,
      files: maxCount
    }
  });
  
  // Retornar middleware configurado
  if (maxCount === 1) {
    return multerConfig.single(fieldName);
  } else {
    return multerConfig.array(fieldName, maxCount);
  }
};

// Uso del middleware configurable
const uploadAvatar = createUploadMiddleware({
  fieldName: 'avatar',
  maxCount: 1,
  allowedMimeTypes: ['image/jpeg', 'image/png'],
  maxFileSize: 2 * 1024 * 1024, // 2MB
  destination: 'uploads/avatars/'
});

const uploadGallery = createUploadMiddleware({
  fieldName: 'gallery',
  maxCount: 5,
  allowedMimeTypes: ['image/jpeg', 'image/png', 'image/gif'],
  maxFileSize: 5 * 1024 * 1024, // 5MB
  destination: 'uploads/gallery/'
});
```

---

## 🔍 Validación de Archivos

### **1. Middleware de Validación de Archivos**

```javascript
const validateFileUpload = (options = {}) => {
  const {
    required = true,
    allowedMimeTypes = ['image/jpeg', 'image/png', 'image/gif'],
    maxFileSize = 5 * 1024 * 1024, // 5MB
    minFileSize = 0
  } = options;
  
  return (req, res, next) => {
    // Verificar si se subieron archivos
    if (required && (!req.files || Object.keys(req.files).length === 0)) {
      return res.status(400).json({
        error: 'No se seleccionaron archivos',
        required: true
      });
    }
    
    if (req.files) {
      const files = Object.values(req.files).flat();
      
      for (const file of files) {
        // Validar tipo MIME
        if (!allowedMimeTypes.includes(file.mimetype)) {
          return res.status(400).json({
            error: `Tipo de archivo no permitido: ${file.originalname}`,
            allowedTypes: allowedMimeTypes,
            receivedType: file.mimetype
          });
        }
        
        // Validar tamaño mínimo
        if (file.size < minFileSize) {
          return res.status(400).json({
            error: `Archivo demasiado pequeño: ${file.originalname}`,
            minSize: minFileSize,
            receivedSize: file.size
          });
        }
        
        // Validar tamaño máximo
        if (file.size > maxFileSize) {
          return res.status(400).json({
            error: `Archivo demasiado grande: ${file.originalname}`,
            maxSize: maxFileSize,
            receivedSize: file.size
          });
        }
        
        // Validar extensión del archivo
        const extension = path.extname(file.originalname).toLowerCase();
        const allowedExtensions = allowedMimeTypes.map(type => {
          if (type === 'image/jpeg') return '.jpg';
          if (type === 'image/png') return '.png';
          if (type === 'image/gif') return '.gif';
          return '.' + type.split('/')[1];
        });
        
        if (!allowedExtensions.includes(extension)) {
          return res.status(400).json({
            error: `Extensión de archivo no permitida: ${file.originalname}`,
            allowedExtensions,
            receivedExtension: extension
          });
        }
      }
    }
    
    next();
  };
};
```

### **2. Validación de Imágenes Específicas**

```javascript
const validateImageUpload = (options = {}) => {
  const {
    maxWidth = 4096,
    maxHeight = 4096,
    minWidth = 100,
    minHeight = 100,
    aspectRatio = null // null para cualquier ratio
  } = options;
  
  return async (req, res, next) => {
    if (!req.files) return next();
    
    const files = Object.values(req.files).flat();
    
    for (const file of files) {
      try {
        // Verificar que es una imagen
        if (!file.mimetype.startsWith('image/')) {
          continue; // No es una imagen, continuar
        }
        
        // Obtener dimensiones de la imagen
        const dimensions = await getImageDimensions(file.path);
        
        // Validar dimensiones mínimas
        if (dimensions.width < minWidth || dimensions.height < minHeight) {
          return res.status(400).json({
            error: `Imagen demasiado pequeña: ${file.originalname}`,
            minDimensions: { width: minWidth, height: minHeight },
            receivedDimensions: dimensions
          });
        }
        
        // Validar dimensiones máximas
        if (dimensions.width > maxWidth || dimensions.height > maxHeight) {
          return res.status(400).json({
            error: `Imagen demasiado grande: ${file.originalname}`,
            maxDimensions: { width: maxWidth, height: maxHeight },
            receivedDimensions: dimensions
          });
        }
        
        // Validar ratio de aspecto si se especifica
        if (aspectRatio) {
          const currentRatio = dimensions.width / dimensions.height;
          const tolerance = 0.1; // 10% de tolerancia
          
          if (Math.abs(currentRatio - aspectRatio) > tolerance) {
            return res.status(400).json({
              error: `Ratio de aspecto no válido: ${file.originalname}`,
              expectedRatio: aspectRatio,
              receivedRatio: currentRatio
            });
          }
        }
        
      } catch (error) {
        console.error('Error validando imagen:', error);
        return res.status(400).json({
          error: `Error validando imagen: ${file.originalname}`,
          details: error.message
        });
      }
    }
    
    next();
  };
};

// Función auxiliar para obtener dimensiones de imagen
const getImageDimensions = (filePath) => {
  return new Promise((resolve, reject) => {
    const sharp = require('sharp');
    
    sharp(filePath)
      .metadata()
      .then(metadata => {
        resolve({
          width: metadata.width,
          height: metadata.height
        });
      })
      .catch(reject);
  });
};
```

---

## 🖼️ Procesamiento de Imágenes

### **1. Compresión de Imágenes**

```javascript
const sharp = require('sharp');

const compressImage = (options = {}) => {
  const {
    quality = 80,
    maxWidth = 1920,
    maxHeight = 1080,
    format = 'jpeg'
  } = options;
  
  return async (req, res, next) => {
    if (!req.files) return next();
    
    const files = Object.values(req.files).flat();
    
    for (const file of files) {
      if (file.mimetype.startsWith('image/')) {
        try {
          const originalPath = file.path;
          const compressedPath = originalPath.replace(/\.[^/.]+$/, '_compressed.' + format);
          
          // Comprimir imagen
          await sharp(originalPath)
            .resize(maxWidth, maxHeight, {
              fit: 'inside',
              withoutEnlargement: true
            })
            .toFormat(format, { quality })
            .toFile(compressedPath);
          
          // Reemplazar archivo original con el comprimido
          file.path = compressedPath;
          file.filename = path.basename(compressedPath);
          
        } catch (error) {
          console.error('Error comprimiendo imagen:', error);
        }
      }
    }
    
    next();
  };
};
```

### **2. Generación de Thumbnails**

```javascript
const generateThumbnail = (options = {}) => {
  const {
    width = 300,
    height = 300,
    fit = 'cover',
    quality = 80
  } = options;
  
  return async (req, res, next) => {
    if (!req.files) return next();
    
    const files = Object.values(req.files).flat();
    
    for (const file of files) {
      if (file.mimetype.startsWith('image/')) {
        try {
          const originalPath = file.path;
          const thumbnailPath = originalPath.replace(/\.[^/.]+$/, '_thumb.jpg');
          
          // Generar thumbnail
          await sharp(originalPath)
            .resize(width, height, { fit })
            .jpeg({ quality })
            .toFile(thumbnailPath);
          
          // Agregar información del thumbnail al objeto file
          file.thumbnail = {
            path: thumbnailPath,
            filename: path.basename(thumbnailPath),
            dimensions: { width, height }
          };
          
        } catch (error) {
          console.error('Error generando thumbnail:', error);
        }
      }
    }
    
    next();
  };
};
```

---

## 🗂️ Gestión de Archivos

### **1. Limpieza Automática de Archivos**

```javascript
const fs = require('fs');
const path = require('path');

const cleanupOldFiles = (directory, maxAge = 24 * 60 * 60 * 1000) => {
  return (req, res, next) => {
    try {
      const files = fs.readdirSync(directory);
      const now = Date.now();
      
      for (const file of files) {
        const filePath = path.join(directory, file);
        const stats = fs.statSync(filePath);
        const fileAge = now - stats.mtime.getTime();
        
        // Eliminar archivos antiguos
        if (fileAge > maxAge) {
          fs.unlinkSync(filePath);
          console.log(`Archivo eliminado por antigüedad: ${file}`);
        }
      }
    } catch (error) {
      console.error('Error limpiando archivos:', error);
    }
    
    next();
  };
};

// Aplicar limpieza automática
app.use('/uploads', cleanupOldFiles('uploads', 7 * 24 * 60 * 60 * 1000)); // 7 días
```

### **2. Middleware de Organización de Archivos**

```javascript
const organizeUploads = (req, res, next) => {
  if (!req.files) return next();
  
  const files = Object.values(req.files).flat();
  
  for (const file of files) {
    // Crear estructura de directorios por fecha
    const date = new Date();
    const year = date.getFullYear();
    const month = String(date.getMonth() + 1).padStart(2, '0');
    const day = String(date.getDate()).padStart(2, '0');
    
    const datePath = path.join('uploads', String(year), month, day);
    
    // Crear directorio si no existe
    if (!fs.existsSync(datePath)) {
      fs.mkdirSync(datePath, { recursive: true });
    }
    
    // Mover archivo a directorio organizado
    const newPath = path.join(datePath, file.filename);
    fs.renameSync(file.path, newPath);
    
    // Actualizar información del archivo
    file.path = newPath;
    file.organizedPath = datePath;
  }
  
  next();
};
```

---

## 🧪 Testing de Uploads

### **1. Testing con Postman**

```bash
# Test de upload de avatar
POST /api/usuarios/1/avatar
Content-Type: multipart/form-data
Body: form-data
- avatar: [archivo de imagen]

# Test de upload de galería
POST /api/productos/1/gallery
Content-Type: multipart/form-data
Body: form-data
- gallery: [archivo 1]
- gallery: [archivo 2]
- gallery: [archivo 3]
```

### **2. Testing con curl**

```bash
# Upload de archivo único
curl -X POST http://localhost:3000/api/usuarios/1/avatar \
  -H "Authorization: Bearer token123" \
  -F "avatar=@/path/to/image.jpg"

# Upload de múltiples archivos
curl -X POST http://localhost:3000/api/productos/1/gallery \
  -H "Authorization: Bearer token123" \
  -F "gallery=@/path/to/image1.jpg" \
  -F "gallery=@/path/to/image2.jpg"
```

---

## 📚 Próximos Pasos

### **Después de completar el manejo de archivos:**

1. ✅ **Archivos estáticos** configurados correctamente
2. ✅ **Upload de archivos** implementado con Multer
3. ✅ **Validación de archivos** robusta implementada
4. ✅ **Procesamiento de imágenes** configurado
5. ✅ **Gestión de archivos** automatizada

### **Próximo paso:**
- [Implementar autenticación y autorización](05-authentication.md)

---

## 🔗 Recursos Adicionales

### **Documentación:**
- [Multer Documentation](https://github.com/expressjs/multer)
- [Sharp Image Processing](https://sharp.pixelplumbing.com/)
- [Express.js Static Files](https://expressjs.com/en/starter/static-files.html)

---

*Contenido del Módulo 2: Middleware y Rutas*
*Archivo: 04-file-uploads.md*
