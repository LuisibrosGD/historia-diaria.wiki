# 📖 Diccionario de Datos SQL

Este documento define la estructura de las tablas principales para la base de datos relacional del sistema p-banco.

### Tabla: `usuarios`
Almacena la información de los clientes registrados que pueden realizar transferencias.

| Campo | Tipo de Dato | Llave | Descripción |
| :--- | :--- | :---: | :--- |
| `id_usuario` | INT | PK | Identificador único autoincrementable. |
| `dni` | VARCHAR(8) | UNIQUE | Documento de identidad del cliente. |
| `saldo_actual` | DECIMAL(10,2)| - | Dinero disponible para transferir. |

> **Nota para Backend:** Las actualizaciones al `saldo_actual` deben manejarse con transacciones (ACID) desde FastAPI para evitar saldos negativos.