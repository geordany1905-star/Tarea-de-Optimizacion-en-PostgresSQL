# Tarea-de-Optimizacion-en-PostgresSQL

sql
-- Creación de tablas
CREATE TABLE clientes (
    id_cliente SERIAL PRIMARY KEY,
    nombre VARCHAR(100),
    email VARCHAR(150)
);

CREATE TABLE productos (
    id_producto SERIAL PRIMARY KEY,
    nombre_producto VARCHAR(100),
    precio DECIMAL(10,2)
);

CREATE TABLE compras (
    id_compra SERIAL PRIMARY KEY,
    id_cliente INT,
    id_producto INT,
    monto_total DECIMAL(10,2),
    fecha_compra TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Inserción masiva de datos de prueba
INSERT INTO clientes (nombre, email)
SELECT 'Cliente ' || i, 'cliente' || i || '@email.com'
FROM generate_series(1, 20000) AS i;

INSERT INTO productos (nombre_producto, precio)
SELECT 'Producto ' || i, (random() * 100 + 5)::DECIMAL(10,2)
FROM generate_series(1, 1000) AS i;

INSERT INTO compras (id_cliente, id_producto, monto_total)
SELECT 
    (random() * 19999 + 1)::INT,
    (random() * 999 + 1)::INT,
    (random() * 1000 + 10)::DECIMAL(10,2)
FROM generate_series(1, 500000) AS i;



sql
EXPLAIN ANALYZE 
SELECT * FROM compras 
WHERE id_cliente = 5420;

* *Tiempo de ejecución observado:* [REEMPLAZA_CON_TU_TIEMPO_1] ms

### Paso 2: Creación del Índice Requerido
sql
CREATE INDEX idx_compras_cliente 
ON compras (id_cliente);


### Paso 3: Consulta CON Índice
sql
EXPLAIN ANALYZE 
SELECT * FROM compras 
WHERE id_cliente = 5420;
