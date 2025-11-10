```sql
CREATE TABLE Categorias (
    IDCategoria INT PRIMARY KEY,
    NombreCategoria VARCHAR(15),
    Descripcion VARCHAR(4000)
);

CREATE TABLE Proveedores (
    IDProveedor INT PRIMARY KEY,
    NombreEmpresa VARCHAR(40),
    NombreContacto VARCHAR(30),
    PuestoContacto VARCHAR(30),
    Direccion VARCHAR(60),
    Ciudad VARCHAR(15),
    Region VARCHAR(15),
    CodPostal VARCHAR(10),
    Pais VARCHAR(15),
    Telefono VARCHAR(24),
    Fax VARCHAR(24),
    Web VARCHAR(4000)
);

CREATE TABLE Productos (
    IDProducto INT PRIMARY KEY,
    NombreProducto VARCHAR(40),
    IDProveedor INT,
    IDCategoria INT,
    CantidadPorUnidad VARCHAR(20),
    PrecioUnitario DECIMAL(19,4),
    UnidadesEnStock SMALLINT,
    UnidadesPedidas SMALLINT,
    NivelNuevoPedido SMALLINT,
    Discontinuado SMALLINT,
    FOREIGN KEY (IDProveedor) REFERENCES Proveedores(IDProveedor),
    FOREIGN KEY (IDCategoria) REFERENCES Categorias(IDCategoria)
);

CREATE TABLE Region (
    IDRegion INT PRIMARY KEY,
    RegionDescription CHAR(50)
);

CREATE TABLE Territorios (
    IDTerritorio VARCHAR(20) PRIMARY KEY,
    Descripcion CHAR(50),
    IDRegion INT,
    FOREIGN KEY (IDRegion) REFERENCES Region(IDRegion)
);

CREATE TABLE Empleados (
    IDEmpleado INT PRIMARY KEY,
    Apellido VARCHAR(20),
    Nombre VARCHAR(10),
    Puesto VARCHAR(30),
    Tratamiento VARCHAR(25),
    FechaNacimiento DATE,
    FechaContratacion DATE,
    Direccion VARCHAR(60),
    Ciudad VARCHAR(15),
    Region VARCHAR(15),
    CodPostal VARCHAR(10),
    Pais VARCHAR(15),
    TelefonoCasa VARCHAR(24),
    Extension VARCHAR(4),
    Nota VARCHAR(4000),
    JefeID INT,
    RutaFoto VARCHAR(255),
    FOREIGN KEY (JefeID) REFERENCES Empleados(IDEmpleado)
);

CREATE TABLE EmpleadoTerritorios (
    IDEmpleado INT,
    IDTerritorio VARCHAR(20),
    PRIMARY KEY (IDEmpleado, IDTerritorio),
    FOREIGN KEY (IDEmpleado) REFERENCES Empleados(IDEmpleado),
    FOREIGN KEY (IDTerritorio) REFERENCES Territorios(IDTerritorio)
);

CREATE TABLE Transportistas (
    IDTransportista INT PRIMARY KEY,
    NombreEmpresa VARCHAR(40),
    Telefono VARCHAR(24)
);

CREATE TABLE Clientes (
    IDCliente CHAR(5) PRIMARY KEY,
    NombreEmpresa VARCHAR(40),
    NombreContacto VARCHAR(30),
    PuestoContacto VARCHAR(30),
    Direccion VARCHAR(60),
    Ciudad VARCHAR(15),
    Region VARCHAR(15),
    CodPostal VARCHAR(10),
    Pais VARCHAR(15),
    Telefono VARCHAR(24),
    Fax VARCHAR(24)
);

CREATE TABLE Pedidos (
    IDPedido INT PRIMARY KEY,
    IDCliente CHAR(5),
    IDEmpleado INT,
    FechaPedido DATETIME,
    FechaRequerida DATETIME,
    FechaEnvio DATETIME,
    Flete DECIMAL(19,4),
    DireccionEnvio VARCHAR(60),
    CiudadEnvio VARCHAR(15),
    RegionEnvio VARCHAR(15),
    CodPostalEnvio VARCHAR(10),
    PaisEnvio VARCHAR(15),
    IDTransportista INT,
    FOREIGN KEY (IDCliente) REFERENCES Clientes(IDCliente),
    FOREIGN KEY (IDEmpleado) REFERENCES Empleados(IDEmpleado),
    FOREIGN KEY (IDTransportista) REFERENCES Transportistas(IDTransportista)
);

CREATE TABLE DetallesPedido (
    IDPedido INT,
    IDProducto INT,
    PrecioUnitario DECIMAL(19,4),
    Cantidad SMALLINT,
    Descuento DECIMAL(4,3),
    PRIMARY KEY (IDPedido, IDProducto),
    FOREIGN KEY (IDPedido) REFERENCES Pedidos(IDPedido),
    FOREIGN KEY (IDProducto) REFERENCES Productos(IDProducto)
);

CREATE TABLE ClienteDemografia (
    IDTipoCliente CHAR(10) PRIMARY KEY,
    DescCliente VARCHAR(4000)
);

CREATE TABLE ClienteClienteDemo (
    IDCliente CHAR(5),
    IDTipoCliente CHAR(10),
    PRIMARY KEY (IDCliente, IDTipoCliente),
    FOREIGN KEY (IDCliente) REFERENCES Clientes(IDCliente),
    FOREIGN KEY (IDTipoCliente) REFERENCES ClienteDemografia(IDTipoCliente)
);
```
