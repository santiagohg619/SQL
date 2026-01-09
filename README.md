# 🚀 SQL for Data Engineering: El Manual Maestro
Este repositorio contiene una guía exhaustiva de SQL, desde fundamentos hasta técnicas avanzadas de optimización y modelado de datos, diseñada para preparar entrevistas técnicas y servir como referencia rápida en el desarrollo de pipelines de datos.

# 🏗️ 1. DDL (Data Definition Language) - Definición de Estructuras
Comandos para crear y modificar el esquema de la base de datos.

# Crear y Modificar
CREATE TABLE: Crea una nueva tabla definiendo tipos de datos y restricciones.
CREATE TABLE empleados (
    id INT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    salario DECIMAL(10, 2),
    departamento_id INT,
    fecha_contratacion DATE DEFAULT CURRENT_DATE
);

# ALTER TABLE: Modifica la estructura de una tabla existente.
ALTER TABLE empleados ADD COLUMN email VARCHAR(255);
ALTER TABLE empleados MODIFY COLUMN salario FLOAT; -- Cambia el tipo de dato

# DROP TABLE: Elimina la tabla y todos sus datos permanentemente.
DROP TABLE empleados;

# TRUNCATE TABLE: Borra todos los registros de una tabla pero mantiene la estructura. Es mucho más rápido que DELETE porque no genera logs individuales por fila.
TRUNCATE TABLE logs_temporales;

# 📊 2. DQL (Data Query Language) - Consultas de Datos
El lenguaje para extraer información y realizar análisis.

# Comandos Base
SELECT / DISTINCT: Selecciona columnas. DISTINCT elimina duplicados.
WHERE: Filtra registros según condiciones (=, <>, >, LIKE, IN, BETWEEN).
GROUP BY: Agrupa filas que tienen los mismos valores en columnas específicas.
HAVING: Filtra grupos creados por GROUP BY (no se puede usar WHERE con funciones de agregación).
ORDER BY: Ordena el resultado (ASC por defecto, DESC para descendente).

# Funciones de Agregación
SELECT 
    departamento_id, 
    COUNT(*) as total_empleados,
    AVG(salario) as promedio_salarial,
    MAX(salario) as salario_maximo
FROM empleados
GROUP BY departamento_id
HAVING AVG(salario) > 5000;

# 3. Joins y Combinaciones
Crucial para trabajar con bases de datos relacionales y modelos estrella.

INNER JOIN: Devuelve filas cuando hay una coincidencia en ambas tablas.
LEFT JOIN: Todas las filas de la tabla izquierda y las coincidencias de la derecha. Si no hay coincidencia, devuelve NULL. (Clave para detectar datos huérfanos).
RIGHT JOIN: Todas las de la derecha y coincidencias de la izquierda.
FULL OUTER JOIN: Devuelve todos los registros de ambas tablas cuando hay coincidencia en una de ellas.
CROSS JOIN: Crea un producto cartesiano (todas las combinaciones posibles).
SELF JOIN: Unir una tabla consigo misma (ej. jerarquía de empleados/jefes).

SELECT e.nombre, d.nombre_depto
FROM empleados e
LEFT JOIN departamentos d ON e.departamento_id = d.id;

# 4. DML (Data Manipulation Language) - Gestión de Datos
Comandos para insertar, actualizar y borrar información.

INSERT INTO: Agrega nuevos registros.
UPDATE: Modifica datos existentes (siempre usar con WHERE).
DELETE: Elimina registros específicos.
MERGE (UPSERT): Operación crítica en Ingeniería de Datos. Actualiza si existe, inserta si no.
MERGE INTO warehouse.dim_clientes target
USING staging.clientes source
ON (target.id = source.id)
WHEN MATCHED THEN
    UPDATE SET target.nombre = source.nombre
WHEN NOT MATCHED THEN
    INSERT (id, nombre) VALUES (source.id, source.nombre);

# 🚀 5. SQL Avanzado para Data Engineering
CTEs (Common Table Expressions)
Mejoran la legibilidad y permiten crear tablas temporales en la consulta.

WITH ventas_2023 AS (
    SELECT cliente_id, SUM(monto) as total
    FROM fact_ventas
    WHERE fecha >= '2023-01-01'
    GROUP BY cliente_id
)
SELECT * FROM ventas_2023 WHERE total > 10000;

# Funciones de Ventana (Window Functions)
Cálculos sobre un conjunto de filas sin agruparlas en una sola.

ROW_NUMBER(): Número secuencial (útil para eliminar duplicados).
RANK() / DENSE_RANK(): Clasificaciones.
LAG() / LEAD(): Acceder a la fila anterior o siguiente (análisis de series temporales).

SELECT 
    fecha, 
    monto,
    LAG(monto) OVER (ORDER BY fecha) as monto_dia_anterior
FROM ventas;

# 📐 6. Normalización y Modelado de Datos
Conceptos fundamentales para diseñar bases de datos eficientes.

# Las Formas Normales (Normalización)
El objetivo es eliminar la redundancia y proteger la integridad de los datos.

# 1NF (Primera Forma Normal):
Valores atómicos (un solo valor por celda).
No hay grupos repetidos (ej. no tener columnas "Telefono1", "Telefono2").

# 2NF (Segunda Forma Normal):
Cumple 1NF.
Todas las columnas que no son llave primaria deben depender de la llave primaria completa.

# 3NF (Tercera Forma Normal):
Cumple 2NF.
No hay dependencias transitivas (una columna no clave no puede depender de otra columna no clave).

# Modelado para Analítica (Desnormalización)
Modelo en Estrella (Star Schema): Una tabla de Hechos (Fact) central rodeada de tablas de Dimensiones (Dim). Optimizado para lectura rápida.

SCD (Slowly Changing Dimensions): Estrategias para manejar cambios en dimensiones (Ej: Tipo 2 mantiene el historial mediante filas con fechas de inicio y fin).

# ⚡ 7. Optimización y Rendimiento
Un Data Engineer debe escribir SQL que sea escalable.

Índices: Usa índices en columnas de filtros (WHERE) y uniones (JOIN). Evita indexar columnas con baja cardinalidad (ej. Género).
Particionamiento: Divide tablas grandes físicamente (ej. por año_mes) para que el motor de SQL no escanee datos innecesarios.
SARGability: Evita usar funciones sobre las columnas en el WHERE.
❌ WHERE YEAR(fecha) = 2024
✅ WHERE fecha >= '2024-01-01' AND fecha < '2025-01-01'
EXPLAIN PLAN: Usa EXPLAIN antes de tu query para ver cómo el motor planea ejecutarla y detectar cuellos de botella (como "Full Table Scans").

