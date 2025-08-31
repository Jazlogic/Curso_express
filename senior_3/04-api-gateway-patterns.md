# 🌐 API Gateway Patterns

## 🎯 Objetivo

Implementar patrones avanzados de API Gateway para gestionar el tráfico, seguridad y transformación de datos en arquitecturas de microservicios.

---

## 🔍 ¿Qué es un API Gateway?

### **Definición**

Un API Gateway es un punto de entrada único que actúa como proxy inverso, enrutando solicitudes a los microservicios apropiados y proporcionando funcionalidades como autenticación, rate limiting y transformación de datos.

### **Funcionalidades Principales**

- **Routing**: Enrutar solicitudes a servicios específicos
- **Authentication**: Verificar tokens y credenciales
- **Rate Limiting**: Controlar el número de solicitudes
- **Load Balancing**: Distribuir carga entre instancias
- **Transformation**: Modificar requests/responses
- **Monitoring**: Recopilar métricas y logs

---

## 🏗️ Patrones de API Gateway

### **1. Kong Gateway**

Kong es un API Gateway open-source basado en Nginx.

```yaml
# docker-compose.yml
version: '3.8'

services:
  kong:
    image: kong:3.4
    environment:
      KONG_DATABASE: postgres
      KONG_PG_HOST: postgres
      KONG_PG_USER: kong
      KONG_PG_PASSWORD: kong
      KONG_PG_DATABASE: kong
      KONG_PROXY_ACCESS_LOG: /dev/stdout
      KONG_ADMIN_ACCESS_LOG: /dev/stdout
      KONG_PROXY_ERROR_LOG: /dev/stderr
      KONG_ADMIN_ERROR_LOG: /dev/stderr
      KONG_ADMIN_LISTEN: 0.0.0.0:8001
      KONG_ADMIN_GUI_URL: http://localhost:8002
    ports:
      - "8000:8000"
      - "8001:8001"
      - "8002:8002"
    depends_on:
      - postgres

  postgres:
    image: postgres:13
    environment:
      POSTGRES_USER: kong
      POSTGRES_DB: kong
      POSTGRES_PASSWORD: kong
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

### **2. Kong Configuration**

```bash
# Crear servicio
curl -i -X POST http://localhost:8001/services \
  --data name=user-service \
  --data url='http://user-service:8001'

# Crear ruta
curl -i -X POST http://localhost:8001/services/user-service/routes \
  --data name=user-route \
  --data paths[]=/api/users

# Habilitar rate limiting
curl -i -X POST http://localhost:8001/plugins \
  --data name=rate-limiting \
  --data config.minute=100 \
  --data config.hour=1000

# Habilitar JWT
curl -i -X POST http://localhost:8001/plugins \
  --data name=jwt \
  --data config.secret_is_base64=false \
  --data config.secret=your-secret-key
```

---

## 🔐 Authentication & Authorization

### **JWT Plugin Configuration**

```yaml
# JWT Plugin
name: jwt
config:
  secret: your-secret-key
  key_claim_name: iss
  claims_to_verify:
    - exp
    - nbf
  anonymous: null
  run_on_preflight: false
```

### **Custom Authentication Plugin**

```lua
-- custom-auth.lua
local jwt = require "cjson"
local base64 = require "base64"

local function decode_jwt(token)
  local parts = {}
  for part in token:gmatch("[^%.]+") do
    table.insert(parts, part)
  end
  
  if #parts ~= 3 then
    return nil, "Invalid JWT format"
  end
  
  local header = base64.decode(parts[1])
  local payload = base64.decode(parts[2])
  
  return jwt.decode(header), jwt.decode(payload)
end

local function authenticate(conf)
  local token = kong.request.get_header("Authorization")
  
  if not token then
    return kong.response.exit(401, { message = "No token provided" })
  end
  
  token = token:gsub("Bearer ", "")
  
  local header, payload = decode_jwt(token)
  if not payload then
    return kong.response.exit(401, { message = "Invalid token" })
  end
  
  -- Verify expiration
  if payload.exp and payload.exp < os.time() then
    return kong.response.exit(401, { message = "Token expired" })
  end
  
  -- Set user info in headers
  kong.service.request.set_header("X-User-ID", payload.sub)
  kong.service.request.set_header("X-User-Role", payload.role)
end

return {
  authenticate = authenticate
}
```

---

## 🚦 Rate Limiting

### **Rate Limiting Configuration**

```yaml
# Rate Limiting Plugin
name: rate-limiting
config:
  minute: 100
  hour: 1000
  day: 10000
  policy: local
  fault_tolerant: true
  hide_client_headers: false
```

### **Custom Rate Limiting**

```lua
-- custom-rate-limiting.lua
local redis = require "resty.redis"

local function get_client_identifier(conf)
  local identifier = kong.client.get_credential()
  
  if not identifier then
    identifier = kong.client.get_forwarded_ip()
  end
  
  return identifier
end

local function check_rate_limit(conf)
  local identifier = get_client_identifier(conf)
  local key = "rate_limit:" .. identifier
  
  local red = redis:new()
  local ok, err = red:connect("127.0.0.1", 6379)
  
  if not ok then
    kong.log.err("Failed to connect to Redis: ", err)
    return true -- Allow request if Redis is down
  end
  
  local current = red:incr(key)
  red:expire(key, 60) -- Expire after 1 minute
  
  if current > conf.minute then
    return kong.response.exit(429, { message = "Rate limit exceeded" })
  end
  
  -- Set rate limit headers
  kong.response.set_header("X-RateLimit-Limit", conf.minute)
  kong.response.set_header("X-RateLimit-Remaining", conf.minute - current)
  kong.response.set_header("X-RateLimit-Reset", os.time() + 60)
  
  return true
end

return {
  check_rate_limit = check_rate_limit
}
```

---

## 🔄 Request/Response Transformation

### **Request Transformation**

```lua
-- request-transformer.lua
local function transform_request(conf)
  -- Add correlation ID
  local correlation_id = kong.request.get_header("X-Correlation-ID")
  if not correlation_id then
    correlation_id = uuid()
    kong.service.request.set_header("X-Correlation-ID", correlation_id)
  end
  
  -- Transform user ID from JWT to header
  local user_id = kong.request.get_header("X-User-ID")
  if user_id then
    kong.service.request.set_header("X-User-ID", user_id)
  end
  
  -- Add timestamp
  kong.service.request.set_header("X-Timestamp", os.time())
end

return {
  transform_request = transform_request
}
```

### **Response Transformation**

```lua
-- response-transformer.lua
local function transform_response(conf)
  -- Add CORS headers
  kong.response.set_header("Access-Control-Allow-Origin", "*")
  kong.response.set_header("Access-Control-Allow-Methods", "GET, POST, PUT, DELETE, OPTIONS")
  kong.response.set_header("Access-Control-Allow-Headers", "Content-Type, Authorization")
  
  -- Add security headers
  kong.response.set_header("X-Content-Type-Options", "nosniff")
  kong.response.set_header("X-Frame-Options", "DENY")
  kong.response.set_header("X-XSS-Protection", "1; mode=block")
  
  -- Add correlation ID to response
  local correlation_id = kong.request.get_header("X-Correlation-ID")
  if correlation_id then
    kong.response.set_header("X-Correlation-ID", correlation_id)
  end
end

return {
  transform_response = transform_response
}
```

---

## 📊 Monitoring & Logging

### **Prometheus Metrics**

```lua
-- prometheus.lua
local prometheus = require "prometheus"

local http_requests = prometheus:counter("http_requests_total", "Total HTTP requests", {"method", "status", "service"})
local http_latency = prometheus:histogram("http_request_duration_seconds", "HTTP request latency", {"method", "service"})

local function log_request(conf)
  local method = kong.request.get_method()
  local status = kong.response.get_status()
  local service = kong.router.get_service().name
  
  http_requests:inc(1, {method, status, service})
  
  local start_time = ngx.now()
  kong.response.set_header("X-Request-Start", start_time)
end

local function log_response(conf)
  local method = kong.request.get_method()
  local service = kong.router.get_service().name
  local start_time = tonumber(kong.response.get_header("X-Request-Start") or 0)
  
  if start_time > 0 then
    local latency = ngx.now() - start_time
    http_latency:observe(latency, {method, service})
  end
end

return {
  log_request = log_request,
  log_response = log_response
}
```

### **Structured Logging**

```lua
-- structured-logging.lua
local function log_request(conf)
  local log_data = {
    timestamp = os.date("%Y-%m-%d %H:%M:%S"),
    method = kong.request.get_method(),
    uri = kong.request.get_path(),
    user_agent = kong.request.get_header("User-Agent"),
    client_ip = kong.client.get_ip(),
    correlation_id = kong.request.get_header("X-Correlation-ID"),
    user_id = kong.request.get_header("X-User-ID")
  }
  
  kong.log.info(log_data)
end

return {
  log_request = log_request
}
```

---

## 🚀 Load Balancing

### **Upstream Configuration**

```yaml
# upstreams.yml
upstreams:
  - name: user-service
    algorithm: round_robin
    targets:
      - target: user-service-1:8001
        weight: 50
      - target: user-service-2:8001
        weight: 50

  - name: order-service
    algorithm: least_connections
    targets:
      - target: order-service-1:8002
        weight: 100
      - target: order-service-2:8002
        weight: 100
```

### **Health Checks**

```yaml
# health-checks.yml
upstreams:
  - name: user-service
    health_checks:
      active:
        type: http
        http_path: /health
        healthy:
          interval: 30
          successes: 2
        unhealthy:
          interval: 10
          http_failures: 3
          tcp_failures: 3
```

---

## 🔗 Próximos Pasos

### **Después de dominar API Gateway Patterns:**
- [Communication Patterns](05-communication-patterns.md)
- [Data Consistency](06-data-consistency.md)

---

*Contenido del Módulo 9: Arquitectura de Microservicios Avanzada*  
*Archivo: 04-api-gateway-patterns.md*
