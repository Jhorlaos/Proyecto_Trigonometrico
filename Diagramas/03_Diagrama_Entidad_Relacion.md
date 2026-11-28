
# Diagrama Entidad-Relación - Base de Datos

Proyecto integrado: Calculadora Java, Python y SQLite.

Este diagrama representa las entidades, atributos, claves primarias (PK), claves foráneas (FK), restricciones y cardinalidades del sistema.

```mermaid
erDiagram
    %% Relaciones uno a muchos. Cada entidad hija tiene su propio id como PK.
    %% Motor transaccional requerido en MySQL/MariaDB: ENGINE=InnoDB.
    OPERACION ||..o{ CALCULO : registra
    OPERACION ||..o{ SERIE : genera
    SERIE ||..|{ PUNTO : contiene

    OPERACION {
        INT id PK "AUTO_INCREMENT PRIMARY KEY"
        VARCHAR(20) simbolo UK "NOT NULL UNIQUE"
        VARCHAR(50) nombre "NOT NULL"
        ENUM tipo "NOT NULL ('BASICA', 'TRIGONOMETRICA')"
        ENUM lenguaje "NOT NULL ('JAVA', 'PYTHON')"
        TINYINT aridad "NOT NULL CHECK (aridad IN (1, 2))"
    }

    CALCULO {
        INT id PK "AUTO_INCREMENT PRIMARY KEY"
        INT operacion_id FK "NOT NULL"
        DOUBLE operando_a "NOT NULL"
        DOUBLE operando_b "NULL si la aridad es 1"
        ENUM modo_angulo "NULL basica; ('grados', 'radianes') trig"
        DOUBLE resultado "NULL si exito es 0"
        TINYINT(1) exito "NOT NULL CHECK (exito IN (0, 1))"
        VARCHAR(255) mensaje_error "NULL si exito es 1"
        DATETIME creado_en "NOT NULL DEFAULT CURRENT_TIMESTAMP"
    }

    SERIE {
        INT id PK "AUTO_INCREMENT PRIMARY KEY"
        INT operacion_id FK "NOT NULL"
        VARCHAR(50) nombre "NOT NULL"
        DOUBLE x_min "NOT NULL"
        DOUBLE x_max "NOT NULL CHECK (x_min < x_max)"
        DOUBLE paso "NOT NULL CHECK (paso > 0)"
        ENUM modo_angulo "NOT NULL ('grados', 'radianes')"
        DATETIME creado_en "NOT NULL DEFAULT CURRENT_TIMESTAMP"
    }

    PUNTO {
        INT id PK "AUTO_INCREMENT PRIMARY KEY"
        INT serie_id FK "NOT NULL ON DELETE CASCADE"
        DOUBLE x "NOT NULL"
        DOUBLE y "NULL si la funcion no esta definida"
    }

    %% Reglas adicionales a implementar en el script SQL (MySQL / MariaDB):
    %% 1) CHECK combinado: tipo = 'BASICA' usa lenguaje = 'JAVA'; 'TRIGONOMETRICA' usa 'PYTHON'.
    %% 2) CHECK combinado: exito = 1 exige resultado IS NOT NULL y mensaje_error IS NULL.
    %%    exito = 0 exige resultado IS NULL y mensaje_error IS NOT NULL.
    %% 3) CHECK: x_min < x_max y paso > 0 (soportado nativamente en MariaDB >= 10.2 / MySQL >= 8.0).
    %% 4) FOREIGN KEY: operacion_id y serie_id deben existir (requiere ENGINE=InnoDB).
    %% 5) Aridad y modo de CALCULO dependen de OPERACION:
    %%    se validan en la aplicacion o mediante TRIGGERS BEFORE INSERT en MySQL.
    %% 6) Al menos un PUNTO por SERIE se asegura mediante transacciones (START TRANSACTION / COMMIT).
```
