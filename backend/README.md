# RestorAPP Backend (.NET 8)

Backend Service for RestorAPP, built with .NET 8 Web API and PostgreSQL.

## 🚀 Getting Started

### Prerequisites
- .NET 8 SDK
- PostgreSQL (running independently)

### Configuration
Update `appsettings.json` with your DB credentials if needed (currently configured for `complements-angular`).

### Running the App
```bash
cd backend
dotnet restore
dotnet run
```
The server will start at `http://localhost:5052`.

## 📚 API Documentation (Swagger)
Visit `http://localhost:5052/swagger` to view and test the API endpoints.

### Key Endpoints
- **POST** `/api/auth/register` - Create account
- **POST** `/api/auth/login` - Get JWT Token
- **GET** `/api/products` - List active products
- **POST** `/api/orders` - Create order (Authenticated)

## 👤 Default Admin User
- **Email:** `admin@restorapp.com`
- **Password:** `admin123`

## 📦 Database
Migrations are managed via EF Core.
- `dotnet ef migrations add <Name>`
- `dotnet ef database update`
