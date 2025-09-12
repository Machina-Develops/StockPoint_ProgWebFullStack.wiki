# 🗄️ Modelo de Datos y UML

## Modelo de datos (DER)
**Entidades principales**:  
- Producto  
- Movimiento  
- Usuario  
- Rol  
- Permiso  
- Rol_Permiso  

## Clases principales (UML)
- **Producto** → `updateInfoProducto`, `cambiarPrecio`, `obtenerStock`  
- **Movimiento** → `afectarStock`, `validarMovimiento`, `registrarMovimiento`, `mostrarMovimiento`  
- **Usuario** → `verificar_permiso`  
- **Rol** → `tiene_permiso`, `agregar_permiso`, `remover_permiso`  
