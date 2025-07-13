# 🔧 API Reference Completa

## 📊 Información General

**Base URL:** `http://localhost:3000/api/auth`
**Formato:** JSON
**Autenticación:** Bearer Token (para rutas protegidas)

## 🔐 Endpoints de Autenticación

### POST /register
Registra un nuevo usuario en el sistema.

**Request:**
```http
POST /api/auth/register
Content-Type: application/json

{
  "username": "string",
  "password": "string"
}

Validation Rules:

username: 3-50 caracteres, solo letras, números y guión bajo
password: mínimo 6 caracteres
Response Examples:
```
// Success (201)
{
  "message": "User registered successfully"
}

// Error (400)
{
  "message": "Username already exists"
}
```

cURL Example:

```
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username":"johndoe","password":"securepass123"}'
```
POST /login
Autentica un usuario y retorna un token JWT.

Request:
```
POST /api/auth/login
Content-Type: application/json

{
  "username": "string",
  "password": "string"
}
```

Response Examples:
```
// Success (200)
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "message": "Login successful"
}

// Error (400)
{
  "message": "Invalid credentials"
}
```
GET /protected
Accede a una ruta protegida que requiere autenticación.

Request:

```
GET /api/auth/protected
Authorization: Bearer <JWT_TOKEN>
```

Response:`

```
{
  "message": "This is a protected route",
  "user": {
    "username": "johndoe",
    "iat": 1609459200,
    "exp": 1609462800
  }
}
```






