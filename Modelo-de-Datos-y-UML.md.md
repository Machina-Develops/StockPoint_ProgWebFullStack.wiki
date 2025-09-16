# Modelo de Datos y UML

## Modelo de datos (DER)

> Diagrama ER en **Mermaid** (se renderiza en GitHub).  
> Representa **Rol–Permiso (M:N)**, **Usuario–Rol (1:1)**, y **Movimiento** asociado a **Producto** y **Usuario**.

```mermaid
erDiagram
  ROL {
    int id_rol PK
    string nombre  "UNIQUE"
    string descripcion
  }

  PERMISO {
    int id_permiso PK
    string nombre_permiso  "UNIQUE"
  }

  ROL_PERMISO {
    int id_rol FK
    int id_permiso FK
  }

  USUARIO {
    int id_usuario PK
    string nombre_usuario  "UNIQUE"
    string email   "UNIQUE"
    string contrasena_hash
    bool activo
    datetime fecha_alta
    int id_rol FK
  }

  PRODUCTO {
    int id_producto PK
    string sku  "UNIQUE"
    string nombre
    decimal costo
    decimal precio_venta
    int stock_minimo
    bool activo
  }

  MOVIMIENTO {
    int id_movimiento PK
    datetime fecha_hora
    enum tipo  "Ingreso|Egreso|Ajuste"
    decimal cantidad
    string motivo
    int id_producto FK
    int id_usuario FK
  }

  ROL ||--o{ USUARIO : asigna
  ROL ||--o{ ROL_PERMISO : incluye
  PERMISO ||--o{ ROL_PERMISO : pertenece
  USUARIO ||--o{ MOVIMIENTO : realiza
  PRODUCTO ||--o{ MOVIMIENTO : afecta

