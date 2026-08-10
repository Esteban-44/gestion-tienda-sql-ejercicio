# Base de datos - Gestión de Tienda

Ejercicio de bases de datos relacionales desarrollado como práctica académica, aplicando los fundamentos de SQL: creación de tablas, relaciones, restricciones, consultas y manipulación de datos.

## Descripción

Simula la base de datos de una tienda de productos (frutas y verduras), con el registro de **clientes**, **empleados**, **proveedores** y **productos**, y sus respectivas relaciones.

## Estructura de la base de datos

- **Clientes**: información de contacto y total de compras realizadas.
- **Empleados**: cargo, contacto y salario.
- **Proveedores**: información de contacto de cada proveedor.
- **Productos**: precio, fechas de expedición y vencimiento, stock, y relación con su proveedor (llave foránea `IdProveedor`).

## Conceptos aplicados

- Creación de tablas con llaves primarias (`PRIMARY KEY`) y foráneas (`FOREIGN KEY`).
- Restricciones de integridad: `CHECK` y `UNIQUE`.
- Inserción, actualización y eliminación de registros (`INSERT`, `UPDATE`, `DELETE`).
- Consultas con filtros (`WHERE`, `BETWEEN`, `IS NULL`, `AND`/`OR`/`NOT`).
- Los tres tipos de `JOIN`: `INNER JOIN`, `LEFT JOIN` y `RIGHT JOIN`.
- Subconsultas (por ejemplo, empleados con salario por encima del promedio).
- Lógica condicional con `CASE` (clasificación de clientes en Premium, Frecuente o Nuevo según sus compras).
- Funciones de agregación (`COUNT`, `AVG`) junto con `GROUP BY` y `HAVING`.
- Detección de registros duplicados (correos repetidos entre clientes).
- Funciones de texto (`UPPER`, `LOWER`, `TRIM`) y manejo de valores nulos con `COALESCE`.

## Ejemplos de consultas destacadas

**Clasificar clientes según su nivel de compra:**
```sql
SELECT IdCliente, ComprasTotales,
  CASE
    WHEN ComprasTotales > 10 THEN 'Premium'
    WHEN ComprasTotales BETWEEN 5 AND 10 THEN 'Frecuente'
    ELSE 'Nuevo'
  END AS NivelCliente
FROM Clientes;
```

**Encontrar correos duplicados entre clientes:**
```sql
SELECT Correo, COUNT(*) AS Repeticiones
FROM Clientes
GROUP BY Correo
HAVING COUNT(*) > 1;
```

**Empleados con salario por encima del promedio:**
```sql
SELECT IdEmpleado, Nombre, Salario
FROM Empleados
WHERE Salario > (SELECT AVG(Salario) FROM Empleados);
```

## Nota

Este es un ejercicio de práctica y aprendizaje, desarrollado como parte de la formación en bases de datos durante la carrera de Ingeniería de Software.
