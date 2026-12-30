# Bases de datos de ejemplo


<span class="mi_h3">Revisiones</span>

| Revisión | Fecha      | Descripción                             |
|----------|------------|-----------------------------------------|
| 1.0      | 12-11-2026 | Adaptación de los materiales a markdown |
| 1.1      | 30-12-2026 | Corrección de errores |


## 1. Ejemplo MySQL

A continuación tienes los scripts para replicar la BD de ejemplo `MySQL` que se está utilizando en los apuntes de bases de datos relacionales:

<span class="mi_h3">Tablas</span>

```sql
DROP TABLE IF EXISTS plantas;

CREATE TABLE plantas (
  id_planta int NOT NULL AUTO_INCREMENT,
  nombre_comun VARCHAR(255) NOT NULL,
  nombre_cientifico VARCHAR(255) NOT NULL,
  stock INTEGER, 
  precio DOUBLE,
  PRIMARY KEY (id_planta )
) ENGINE=InnoDB;


INSERT INTO plantas (id_planta, nombre_comun, nombre_cientifico, stock, precio) VALUES (1, "Aloe Arborescens", "Aloe barbadensis miller", 20, 5.8);
INSERT INTO plantas (id_planta, nombre_comun, nombre_cientifico, stock, precio) VALUES (2, "Helecho de Boston", "Nephrolepis exaltata", 16, 8.6);
INSERT INTO plantas (id_planta, nombre_comun, nombre_cientifico, stock, precio) VALUES (3, "Naranjo", "Citrus sinensis", 8, 15.6);
INSERT INTO plantas (id_planta, nombre_comun, nombre_cientifico, stock, precio) VALUES (4, "Girasol", "Helianthus annuus", 17, 4.6);
INSERT INTO plantas (id_planta, nombre_comun, nombre_cientifico, stock, precio) VALUES (5, "Palmera", "Arecaceae", 0, 50.5);
```


```sql
DROP TABLE IF EXISTS jardines;

CREATE TABLE jardines (
  id_jardin int NOT NULL AUTO_INCREMENT,
  nombre VARCHAR(100) NOT NULL,
  ciudad VARCHAR(100) NOT NULL,
  PRIMARY KEY (id_jardin )
) ENGINE=InnoDB;


INSERT INTO jardines (id_jardin, nombre, ciudad) VALUES (1, "Apolo", "Castellón");
INSERT INTO jardines (id_jardin, nombre, ciudad) VALUES (2, "Atenea", "Valencia");
INSERT INTO jardines (id_jardin, nombre, ciudad) VALUES (3, "Iris", "Alicante");
```

```sql
DROP TABLE IF EXISTS jardines_plantas;

CREATE TABLE jardines_plantas (
  id_jardin int NOT NULL,
  id_planta int NOT NULL,
  cantidad int,
  PRIMARY KEY (id_jardin,id_planta)
) ENGINE=InnoDB;

INSERT INTO jardines_plantas (id_jardin, id_planta, cantidad) VALUES (1, 1, 3);
INSERT INTO jardines_plantas (id_jardin, id_planta, cantidad) VALUES (1, 2, 5);
INSERT INTO jardines_plantas (id_jardin, id_planta, cantidad) VALUES (1, 3, 7);
INSERT INTO jardines_plantas (id_jardin, id_planta, cantidad) VALUES (2, 1, 4);
INSERT INTO jardines_plantas (id_jardin, id_planta, cantidad) VALUES (2, 2, 3);
INSERT INTO jardines_plantas (id_jardin, id_planta, cantidad) VALUES (3, 3, 6);
INSERT INTO jardines_plantas (id_jardin, id_planta, cantidad) VALUES (3, 4, 2);
```

<span class="mi_h3">Funciones y procedimientos almacenados</span>

Función que devuelve el valor total en € del stock de una planta (stock × precio).

```sql
DROP FUNCTION IF EXISTS fn_total_valor_planta;

DELIMITER //

CREATE FUNCTION fn_total_valor_planta(p_id_planta INT)
    RETURNS DOUBLE
    DETERMINISTIC
BEGIN
  DECLARE total DOUBLE;
  SET total = (
    SELECT stock * precio 
    FROM plantas
    WHERE id_planta = p_id_planta);
RETURN total;
END; //

DELIMITER ;
```

Procedimiento que devuelve un listado con las plantas y cantidades que hay en un jardín determinado.

```sql
DROP PROCEDURE IF EXISTS sp_listar_plantas_por_jardin;

DELIMITER //

CREATE PROCEDURE sp_listar_plantas_por_jardin(IN p_id_jardin INT)
BEGIN
  SELECT j.nombre AS jardin,
         p.nombre_comun AS planta,
         jp.cantidad
  FROM jardines_plantas jp
  JOIN jardines j ON jp.id_jardin = j.id_jardin
  JOIN plantas p ON jp.id_planta = p.id_planta
  WHERE j.id_jardin = p_id_jardin;
END; //

DELIMITER ;
```


Procedimiento que inserta una planta en un jardín (en la tabla jardines_plantas). El procedimiento recibe el `id_jardin`, el `id_planta` y una `cantidad`. Si la relación ya existe, actualizará la cantidad (sumando) y si no existe, insertará una nueva fila.

```sql
DROP PROCEDURE IF EXISTS sp_agregar_planta_a_jardin;

DELIMITER //

CREATE PROCEDURE sp_agregar_planta_a_jardin(
    IN p_id_jardin INT,
    IN p_id_planta INT,
    IN p_cantidad INT
)
BEGIN
    -- Verificar si la relación jardín-planta ya existe
    IF EXISTS (
        SELECT 1 FROM jardines_plantas
        WHERE id_jardin = p_id_jardin AND id_planta = p_id_planta
    ) THEN
        -- Si existe, actualiza la cantidad
        UPDATE jardines_plantas
        SET cantidad = cantidad + p_cantidad
        WHERE id_jardin = p_id_jardin AND id_planta = p_id_planta;

        SELECT CONCAT('Cantidad actualizada. Nueva cantidad: ', cantidad)
        AS mensaje
        FROM jardines_plantas
        WHERE id_jardin = p_id_jardin AND id_planta = p_id_planta;

    ELSE
        -- Si no existe, inserta una nueva relación
        INSERT INTO jardines_plantas (id_jardin, id_planta, cantidad)
        VALUES (p_id_jardin, p_id_planta, p_cantidad);

        SELECT 'Nueva planta agregada al jardín.' AS mensaje;
    END IF;
END; //

DELIMITER ;
```


Procedimiento que cambia el precio a una planta.

```sql
DROP PROCEDURE IF EXISTS sp_cambiar_precio;

DELIMITER //
CREATE PROCEDURE sp_cambiar_precio(
    IN p_id_planta INT, 
    IN p_nuevo_precio DOUBLE
)
BEGIN
    UPDATE plantas 
    SET precio = p_nuevo_precio 
    WHERE id_planta = p_id_planta;
END; //
DELIMITER ;
```

<span class="mi_h3">Copia de la BD completa</span>

Si prefieres importar la BD directamente en tu servidor puedes descargar una copia en el siguiente enlace: [florabotanica_dump.mysql](recursos/florabotanica_dump.mysql){:florabotanica_dump.mysql}


<span class="mi_h3">Comandos útiles</span>

**Consultar las bases de datos existentes en el servidor**

```sql
mysql> SHOW DATABASES;
```

**Crear una base de datos llamada `florabotanica`**

```sql
mysql> CREATE DATABASE florabotanica;
```

**Eliminar una base de datos llamada `florabotanica`**

```sql
mysql> DROP DATABASE florabotanica;
```

**Seleccionar la base de datos con la que se quiere trabajar**

```sql
mysql> USE florabotanica;
```

**Consultar las tablas existentes en la BD**

```sql
mysql> show tables;
```

**Consultar funciones y procedimientos almacenados en la BD**

```sql
mysql> SELECT ROUTINE_TYPE, ROUTINE_NAME FROM information_schema.ROUTINES WHERE ROUTINE_SCHEMA = DATABASE();
```

**Listar todos los datos de la tabla `plantas`**

```sql
mysql> SELECT * FROM plantas;
```

**Desconecta del servidor MySQL**

```sql
mysql> EXIT;
```




## 2. Ejemplo MongoDB

A continuación tienes los scripts para replicar la BD de ejemplo `MongoDB` que se está utilizando en los apuntes de bases de datos documentales:

<span class="mi_h3">Colecciones</span>

```js
// Crear y seleccionar la base de datos
use florabotanica

// Insertar documentos (si la colección no existe, se crea automáticamente)
db.plantas.insertMany([
  {id_planta: 1, nombre_comun: "Aloe", nombre_cientifico: "Aloe vera", stock: 30, precio: 2.5, categoria: "suculenta", foto: "aloe.jpg"},
  {id_planta: 2, nombre_comun: "Pino", nombre_cientifico: "Pinus sylvestris", stock: 50, precio: 20.5, categoria: "arbol", foto: "pino.jpg"},
  {id_planta: 3, nombre_comun: "Cactus", nombre_cientifico: "Cactaceae", stock: 120, precio: 1.25, categoria: "suculenta", foto: "cactus.jpg"},
  {id_planta: 4, nombre_comun: "Lavanda", nombre_cientifico: "Lavandula", stock: 50, precio: 1.25, categoria: "flor", foto: "lavanda.jpg"},
  {id_planta: 5, nombre_comun: "Rosal", nombre_cientifico: "Rosa", stock: 120, precio: 1.25, categoria: "flor", foto: "rosal.jpg"},
  {id_planta: 6, nombre_comun: "Olivo", nombre_cientifico: "Olea europaea", stock: 800, precio: 1.25, categoria: "arbol", foto: "olivo.jpg"}
])


db.facturas.insertMany([
  {id_factura: 1, fecha: "2025-11-28", id_planta: 1, precio: 13, cantidad: 3},
  {id_factura: 1, fecha: "2025-11-28", id_planta: 3, precio: 7, cantidad: 2},
  {id_factura: 1, fecha: "2025-11-28", id_planta: 5, precio: 5, cantidad: 1},
  {id_factura: 2, fecha: "2025-11-28", id_planta: 2, precio: 35, cantidad: 1},
  {id_factura: 2, fecha: "2025-11-28", id_planta: 4, precio: 9, cantidad: 2},
  {id_factura: 3, fecha: "2025-11-29", id_planta: 1, precio: 13, cantidad: 1},
  {id_factura: 3, fecha: "2025-11-29", id_planta: 3, precio: 7, cantidad: 3},
  {id_factura: 4, fecha: "2025-11-29", id_planta: 2, precio: 35, cantidad: 2},
  {id_factura: 4, fecha: "2025-11-29", id_planta: 5, precio: 5, cantidad: 4}  
])
```


<span class="mi_h3">Copia de la BD completa</span>

Si prefieres importar la BD directamente en tu servidor puedes descargar una copia en el siguiente enlace: [florabotanica_dump.mongo](recursos/florabotanica_dump.mongo){:florabotanica_dump.mongo}




<span class="mi_h3">Comandos útiles</span>


**Consultar las bases de datos existentes en el servidor**

```javascript
admin> show dbs
```

**Crear y seleccionar la BD (MongoDB crea la base de datos cuando se insertan datos por primera vez)**

```javascript
admin> use florabotanica
```

**Consultar las colecciones existentes en la BD `florabotanica`**

```javascript
florabotanica> show collections
```


**Listar documentos de la colección `plantas`**

```javascript
florabotanica> db.plantas.find().pretty()
```

**Contar documentos de la colección `plantas`**

```javascript
florabotanica> db.plantas.countDocuments()
```

**Filtrar por `nombre_comun`**

```javascript
florabotanica> db.plantas.find({ nombre_comun: "Lavanda" }).pretty()
```

**Actualizar un documento (por ejemplo, cambiar el stock de Lavanda)**

```javascript
florabotanica> db.plantas.updateOne(
        { nombre_comun: "Lavanda" },
        { $set: { stock: 10 } }
)
```

**Eliminar un documento (por ejemplo, Olivo)**

```javascript
florabotanica> db.plantas.deleteOne({ nombre_comun: "Olivo" })
```


**Desconectar del servidor**

```javascript
florabotanica> exit
```



---
<span class="mi_h3">Autoría</span>

<span class="mi_autoria">
Obra realizada por Begoña Paterna Lluch. Publicada bajo licencia [Creative Commons Atribución/Reconocimiento-CompartirIgual 4.0 Internacional](https://creativecommons.org/licenses/by-sa/4.0/)
</span>
---