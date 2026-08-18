# Store Management Database

Relational database exercise developed as academic practice, applying SQL fundamentals: table creation, relationships, constraints, queries, and data manipulation.

## Description

Simulates the database of a produce store (fruits and vegetables), tracking **customers**, **employees**, **suppliers**, and **products**, along with their relationships.

## Database structure

- **Customers**: contact information and total purchases made.
- **Employees**: position, contact info, and salary.
- **Suppliers**: contact information for each supplier.
- **Products**: price, issue and expiration dates, stock, and relationship to its supplier (foreign key `IdProveedor`).

## Concepts applied

- Table creation with primary keys (`PRIMARY KEY`) and foreign keys (`FOREIGN KEY`).
- Integrity constraints: `CHECK` and `UNIQUE`.
- Record insertion, update, and deletion (`INSERT`, `UPDATE`, `DELETE`).
- Filtered queries (`WHERE`, `BETWEEN`, `IS NULL`, `AND`/`OR`/`NOT`).
- All three types of `JOIN`: `INNER JOIN`, `LEFT JOIN`, and `RIGHT JOIN`.
- Subqueries (e.g., employees earning above the average salary).
- Conditional logic with `CASE` (classifying customers into Premium, Frequent, or New based on their purchases).
- Aggregate functions (`COUNT`, `AVG`) together with `GROUP BY` and `HAVING`.
- Duplicate record detection (repeated emails among customers).
- Text functions (`UPPER`, `LOWER`, `TRIM`) and null value handling with `COALESCE`.

## Featured query examples

**Classify customers by purchase level:**
```sql
SELECT IdCliente, ComprasTotales,
  CASE
    WHEN ComprasTotales > 10 THEN 'Premium'
    WHEN ComprasTotales BETWEEN 5 AND 10 THEN 'Frequent'
    ELSE 'New'
  END AS CustomerLevel
FROM Clientes;
```

**Find duplicate emails among customers:**
```sql
SELECT Correo, COUNT(*) AS Occurrences
FROM Clientes
GROUP BY Correo
HAVING COUNT(*) > 1;
```

**Employees earning above the average salary:**
```sql
SELECT IdEmpleado, Nombre, Salario
FROM Empleados
WHERE Salario > (SELECT AVG(Salario) FROM Empleados);
```

## Note

This is a practice and learning exercise, developed as part of database coursework during a Software Engineering degree.
