# 🛠️ Guía de Configuración Backend - RestorAPP

Este es el backend de nuestra aplicación, construido con **.NET 8** y **Entity Framework Core**.

Sigan estos pasos para configurarlo y ponerlo a correr en sus máquinas.

---

## 🚀 1. Requisitos Previos

Asegúrate de tener instalado:
1.  **.NET 8 SDK**: [Descargar aquí](https://dotnet.microsoft.com/download/dotnet/8.0)
2.  **PostgreSQL**: ( Por ahora usaremos la compartida).

---

## ⚙️ 2. Configuración de Credenciales (IMPORTANTE)


Deben crear manualmente este archivo en la carpeta `backend/` con el siguiente contenido.

**Archivo: `backend/appsettings.json`**

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "ConnectionStrings": {
    "DefaultConnection": "Host=TU_HOST_AQUI;Port=5432;Database=restorapp;Username=TU_USUARIO;Password=TU_CONTRASEÑA"
  },
  "Jwt": {
    "Key": "RestorAPP_SecretKey_For_JWT_Token_Generation_Must_Be_Longer_Than_256_Bits",
    "Issuer": "RestorAPP.Backend",
    "Audience": "RestorAPP.Frontend"
  }
}
```

> ⚠️ **Nota:** Reemplacen `TU_HOST_AQUI`, `TU_USUARIO` y `TU_CONTRASEÑA` con los datos de la bd.

---

## ▶️ 3. Cómo Ejecutar el Backend

1.  Abre una terminal en la carpeta del proyecto:
    ```bash
    cd backend
    ```

2.  Restaura los paquetes y compila:
    ```bash
    dotnet restore
    dotnet build
    ```

3.  Ejecuta el servidor:
    ```bash
    dotnet run
    ```

El backend iniciará en: **`http://localhost:5052`**

---

## 🔗 4. Conexión con Frontend (Angular)

El backend ya está configurado (CORS) para aceptar peticiones desde `http://localhost:4200`.

Para que su Angular se conecte, asegúrense de que los servicios apunten a:
`apiUrl = 'http://localhost:5052/api'`

### Endpoints Principales:
*   **Auth**:
    *   `POST /api/auth/login`
    *   `POST /api/auth/register`
*   **Productos**:
    *   `GET /api/products` (Público)
*   **Pedidos**:
    *   `GET /api/orders` (Requiere Token)
    *   `POST /api/orders` (Requiere Token)

---

## 📚 Documentación de la API (Swagger)

Una vez corriendo el backend, pueden ver y probar todos los endpoints visualmente en:

👉 **[http://localhost:5052/swagger](http://localhost:5052/swagger)**

---

## 🐛 Solución de Problemas Comunes

*   **Error de Conexión a BD:** Verifiquen que `appsettings.json` tenga los datos correctos y que tengan internet (la BD está en la nube).
*   **Puerto Ocupado:** Si el 5052 está ocupado, .NET intentará usar otro puerto. Revisen la consola al iniciar.

