# 📄 Documentación del Proyecto WebApiProductoBack  

## 1. Diagrama simple de la solución  

```mermaid
flowchart TD
    A[Controller] --> B[Service]
    B --> C[Repository]
    C --> D[DbContext]
    D --> E[(SQL Server)]
```

- **Controller**: recibe las peticiones HTTP y responde al cliente (Postman, Angular, React, etc.).  
- **Service**: contiene la lógica de negocio (validaciones, reglas).  
- **Repository**: se encarga del acceso a datos mediante Entity Framework Core.  
- **DbContext**: administra la conexión con la base de datos.  
- **SQL Server**: base de datos relacional donde se almacenan los productos.  

---

## 2. Decisiones técnicas  

- **ASP.NET Core 6**: framework para crear la API REST.  
- **Entity Framework Core**: ORM para manejar la base de datos SQL Server.  
- **Patrón Repository + Service**:  
  - Repositorio → acceso a datos.  
  - Servicio → lógica de negocio.  
  - Controlador → expone endpoints HTTP.  
- **Base de datos SQL Server**:  
  ```sql
  CREATE TABLE Productos (
      Id INT IDENTITY(1,1) PRIMARY KEY,
      NombreProducto NVARCHAR(100) NOT NULL,
      Stock INT NOT NULL
  );
  ```
- **EndPoints principales**:  
  - `GET /api/productos/listar` → Listar todos.  
  - `GET /api/productos/listar/{id}` → Buscar por ID.  
  - `GET /api/productos/buscar?nombre=xxx` → Buscar por nombre.  
  - `POST /api/productos/agregar` → Crear nuevo.  
  - `PUT /api/productos/actualizar/{id}` → Actualizar.  
  - `DELETE /api/productos/eliminar/{id}` → Eliminar.  

---

## 3. Guía de despliegue local  

### Requisitos previos  
- Instalar **Visual Studio 2022** o superior con workload de **ASP.NET y desarrollo web**.  
- Tener instalado **SQL Server** y **SQL Server Management Studio (SSMS)**.  
- Tener instalado **.NET 6 SDK**.  

### Configuración del proyecto  
1. Clonar el repositorio o descargar el código fuente.  
2. Crear la base de datos en SQL Server:  
   ```sql
   CREATE DATABASE ProductosDB;
   USE ProductosDB;

   CREATE TABLE Productos (
       Id INT IDENTITY(1,1) PRIMARY KEY,
       NombreProducto NVARCHAR(100) NOT NULL,
       Stock INT NOT NULL
   );

   INSERT INTO Productos (NombreProducto, Stock) VALUES
   ('Laptop Lenovo', 15),
   ('Mouse Inalámbrico', 50),
   ('Teclado Mecánico', 30),
   ('Monitor Samsung 24"', 20),
   ('Impresora HP LaserJet', 10);
   ```
3. Configurar la cadena de conexión en **appsettings.json**:  
   ```json
   "ConnectionStrings": {
     "DefaultConnection": "Server=localhost;Database=ProductosDB;User Id=sa;Password=tuPassword;TrustServerCertificate=True;"
   }
   ```
4. Restaurar dependencias:  
   ```bash
   dotnet restore
   ```
5. Ejecutar la aplicación:  
   ```bash
   dotnet run
   ```

### Probar con Postman  
- **Listar productos**  
  ```http
  GET https://localhost:5001/api/productos/listar
  ```
- **Buscar producto por ID**  
  ```http
  GET https://localhost:5001/api/productos/listar/1
  ```
- **Agregar producto**  
  ```http
  POST https://localhost:5001/api/productos/agregar
  Body (JSON):
  {
    "nombreProducto": "Tablet Samsung",
    "stock": 12
  }
  ```
