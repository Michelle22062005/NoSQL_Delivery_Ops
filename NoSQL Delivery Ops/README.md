# Crudzaso Delivery Ops (CDO) — MongoDB NoSQL

Módulo de gestión de pedidos para un marketplace de productos y servicios digitales, implementado en MongoDB.

---

## Estructura del repositorio

```
crudactivity-nosql-cdo/
  README.md
  diagram/
    collection-diagram.png
  data/
    customers.json
    sellers.json
    categories.json
    products.json
    orders.json
    payments.json
    order_status_history.json
```

---

## Colecciones

| Colección | Documentos mínimos | Rol |
|---|---|---|
| `customers` | 5 | Compradores del marketplace |
| `sellers` | 3 | Vendedores / proveedores |
| `categories` | 5 | Clasificación de productos |
| `products` | 10 | Productos y servicios digitales |
| `orders` | 8 | Pedidos con ítems embebidos |
| `payments` | 10 | Pagos referenciados (con reintentos) |
| `order_status_history` | 14 | Auditoría de cambios de estado |

---

## Decisiones de modelado (Embedding vs Referencing)

### Order → items → **Full Embedding**

Los ítems de un pedido se almacenan directamente dentro del documento `order`.

**Justificación:**
- **Patrón de lectura:** Un pedido casi siempre se lee con sus ítems (vista de detalle, factura, resumen). Embeberlos evita un `$lookup` en cada lectura.
- **Atomicidad:** Al crear un pedido con sus ítems en una sola operación, se garantiza consistencia sin necesidad de transacciones multi-documento.
- **Snapshot de precio:** Se guarda `unit_price` en el ítem para preservar el histórico; aunque el producto cambie de precio, el pedido refleja el valor real al momento de la compra. Esta es una práctica de negocio estándar (duplicación controlada).
- **Crecimiento del documento:** Un pedido típico tiene entre 1 y 10 ítems, por lo que el riesgo de superar el límite de 16 MB de BSON es nulo.

---

### Order → payments → **Full Referencing**

Los pagos se almacenan en la colección `payments` con un campo `order_id`.

**Justificación:**
- **Patrón de escritura:** Los pagos se crean en momentos distintos al pedido (reintentos, confirmación asíncrona de pasarela). Embeberlos implicaría actualizar el array con `$push` en cada intento, generando contención de escritura.
- **Crecimiento del documento:** Un pedido puede tener N reintentos de pago fallidos. Si se embebiesen, el documento crecería de forma impredecible.
- **Consistencia:** Una regla de negocio crítica es que solo puede existir un pago con `status: APPROVED` por pedido. Validar esta restricción es más eficiente con un índice unique sobre `{order_id, status}` en la colección separada.
- **Aggregations:** El uso de `$lookup` desde `payments` hacia `orders` permite generar reportes financieros independientemente del estado del pedido.

---

### Order → status_history → **Full Referencing**

El historial de cambios de estado se almacena en la colección `order_status_history`.

**Justificación:**
- **Crecimiento del documento:** Un pedido puede pasar por todos los estados múltiples veces (por ejemplo, reintentos). El historial puede crecer indefinidamente, lo cual es incompatible con embedding.
- **Patrón de lectura:** El historial de auditoría es una consulta ocasional (no se necesita en cada lectura del pedido). Separarlo evita cargar datos innecesarios en el 90% de las operaciones.
- **Separación de responsabilidades:** La auditoría es un dominio distinto al operativo. Tenerla en su propia colección facilita acceso diferenciado (roles, permisos, retención de datos).

---

### Product → seller → **Referencing con snapshot parcial**

El producto guarda `seller_id` como referencia, pero en el ítem del pedido se puede incluir un snapshot del nombre del producto al momento de la compra.

**Justificación:**
- **Consistencia:** Un vendedor puede actualizar su información (nombre, email). Si los productos embebieran al vendedor completo, habría que actualizar N documentos ante cada cambio (escrituras en cascada costosas).
- **Performance:** Las consultas de producto por vendedor se hacen mediante el índice `{seller_id, is_active}`, sin necesidad de desnormalizar.
- **Duplicación:** Solo se desnormalizan campos que no cambian frecuentemente, como `seller_name` en reportes de ingresos.

---

### Product → category → **Referencing**

El producto almacena `category_id` como referencia a la colección `categories`.

**Justificación:**
- **Escritura:** Las categorías son mantenidas por administradores y cambian raramente. Pero si se embebieran, renombrar una categoría requeriría actualizar todos los productos.
- **Lectura:** En la mayoría de las consultas se filtra por `category_id` (índice) y no se necesita el documento completo de la categoría.
- **Normalización controlada:** Solo cuando se necesita el nombre de la categoría en un reporte se usa `$lookup`, lo cual es poco frecuente.

---

### Order → customer → **Referencing con snapshot mínimo**

El pedido guarda `customer_id` como referencia. En ningún caso se embebe el documento completo del cliente.

**Justificación:**
- **Consistencia:** Un cliente puede actualizar su dirección, email o nombre. Si estuviera embebido en cada pedido, los datos quedarían desactualizados.
- **Performance:** La consulta más común es "pedidos de un cliente" usando el índice `{customer_id, created_at}`, lo que no requiere desnormalización.
- **GDPR / privacidad:** Al tener los datos personales del cliente en una sola colección, el derecho al olvido se implementa borrando un solo documento, sin tener que buscar en miles de pedidos.

---

## Índices

### 1. `idx_orders_customer_date` — `{ customer_id: 1, created_at: -1 }`
- **Consulta que optimiza:** "Pedidos de un customer por rango de fecha" (A3).
- **Razón:** `customer_id` como primer campo filtra al cliente; `created_at` descendente ordena cronológicamente sin sort en memoria.
- **Compound:** El orden importa — primero se filtra (equality), luego se ordena (range/sort).

### 2. `idx_orders_status_fulfillment` — `{ status: 1, "fulfillment.status": 1 }`
- **Consulta que optimiza:** "Pedidos PAID con fulfillment PENDING" (A4) y la aggregation de inconsistencias (B7).
- **Razón:** Ambos campos son de alta selectividad en combinación. Sin este índice, cada consulta operativa haría un collection scan completo.

### 3. `idx_products_seller_active` — `{ seller_id: 1, is_active: 1 }`
- **Consulta que optimiza:** Productos activos por seller (A2) y el `$lookup` en aggregation de ingresos por seller (B4).
- **Razón:** `seller_id` es el filtro principal; `is_active` reduce el resultado a productos vigentes.

### 4. `idx_products_category_price` — `{ category_id: 1, price: 1 }`
- **Consulta que optimiza:** Productos activos por categoría ordenados por precio (A1).
- **Razón:** El índice cubre tanto el filtro como el sort, eliminando la necesidad de una etapa adicional de ordenamiento.

### 5. `idx_payments_order_status` — `{ order_id: 1, status: 1 }`
- **Consulta que optimiza:** Verificación de pagos aprobados por pedido (B7) y el `$lookup` en reportes financieros (B4).
- **Razón:** Permite validar en O(log n) si un pedido tiene exactamente un pago APPROVED.

### 6. `idx_history_order_date` — `{ order_id: 1, changed_at: 1 }`
- **Consulta que optimiza:** Recuperar el historial cronológico de un pedido.
- **Razón:** Compound con `changed_at` ascendente permite paginar el historial sin sort adicional.

### 7. `idx_products_text` — Text index en `name` y `description`
- **Consulta que optimiza:** Búsqueda de productos por texto libre (A5).
- **Razón:** Sin text index, la búsqueda requeriría regex en toda la colección (O(n)). El text index tokeniza y permite búsquedas en O(log n) con relevancia.

---

## Investigación

### ¿Qué es una migración en MongoDB?

Una **migración en MongoDB** es el proceso controlado de modificar la estructura de los documentos o el esquema de una colección en respuesta a cambios en los requisitos del sistema. A diferencia de las bases de datos relacionales, MongoDB no impone un esquema rígido, lo que ofrece flexibilidad pero también requiere disciplina en la gestión de cambios.

**Tipos de migración:**

**Cambios de estructura:** Implica agregar, eliminar o renombrar campos en los documentos existentes. Por ejemplo, si se decide dividir el campo `name` del cliente en `first_name` y `last_name`, se debe ejecutar un script que itere sobre todos los documentos de la colección `customers` y aplique la transformación.

**Backfills:** Son actualizaciones masivas que rellenan datos faltantes en documentos existentes. Por ejemplo, si se agrega el campo `is_active` a `products` y los documentos anteriores no lo tienen, un backfill establece el valor por defecto (`true`) en todos los registros anteriores. Se realizan con `db.collection.updateMany({}, { $set: { campo: valor } })`.

**Renombrado de campos:** MongoDB ofrece el operador `$rename` para renombrar campos en documentos existentes sin necesidad de reescribir el documento completo. Ejemplo: `db.products.updateMany({}, { $rename: { "price": "base_price" } })`.

**Evolución de documentos:** En sistemas en producción, es común que coexistan documentos con diferentes versiones de esquema. La práctica recomendada es agregar un campo `schema_version` a los documentos para identificar su versión y aplicar transformaciones de forma selectiva.

---

### ¿Qué es un seed?

Un **seed** (semilla) es un conjunto de datos predefinidos que se insertan en la base de datos para garantizar un estado inicial conocido y reproducible. Existen dos tipos principales:

**Datos iniciales (bootstrap data):** Son datos necesarios para que la aplicación funcione desde el primer momento. Por ejemplo, las categorías del marketplace, los roles de usuario, o la configuración del sistema. Sin estos datos, la aplicación no es funcional.

**Datos de prueba (test fixtures):** Son datos diseñados para validar el comportamiento del sistema en escenarios específicos. Incluyen casos límite, datos con estados variados (pagos fallidos, pedidos cancelados, clientes inactivos), y suficiente volumen para probar el rendimiento de las consultas.

**Reproducibilidad de entornos:** El seed permite que todos los miembros del equipo trabajen con los mismos datos de base, eliminando la frase "en mi máquina funciona". Al ejecutar el script de seed, cualquier desarrollador puede partir desde el mismo estado conocido.

---

### Buenas prácticas de migraciones y seeds

**Versionado:** Cada migración debe tener un identificador único (número secuencial o timestamp). Herramientas como `migrate-mongo` permiten llevar un registro de qué migraciones se han aplicado, evitando ejecuciones duplicadas. El archivo de migración debe indicar claramente qué cambio realiza y cómo revertirlo (`up` y `down`).

**Entornos reproducibles:** El seed y las migraciones deben ejecutarse en el mismo orden en todos los entornos (desarrollo, staging, producción). El archivo `setup.mongodb.js` de este proyecto combina la limpieza del entorno, la creación de índices y la definición de validadores, garantizando que cualquier clon del repositorio pueda levantar el sistema en minutos.

**Evitar inconsistencias:** Antes de ejecutar una migración en producción se recomienda: (1) hacer un backup completo, (2) ejecutar la migración en staging con datos reales, (3) medir el tiempo de ejecución para estimar la ventana de mantenimiento, y (4) tener un script de rollback listo. En MongoDB, las migraciones que afectan a millones de documentos deben hacerse en lotes usando `cursor` con `limit` y `skip` para evitar bloquear el servidor.

**Gestión de cambios en equipos:** En equipos de desarrollo, las migraciones deben tratarse como código: revisadas en pull requests, testeadas en CI/CD y documentadas en el changelog. Nunca se deben aplicar manualmente en producción sin pasar por el pipeline de despliegue. Una práctica útil es el **backward compatibility**: diseñar el código para que funcione tanto con el esquema viejo como con el nuevo durante el período de transición, permitiendo un despliegue sin tiempo de inactividad.

---

## Cómo usar este proyecto

### 1. Importar los datos en MongoDB Compass

1. Abrir MongoDB Compass y conectarse al servidor local.
2. Seleccionar la base de datos `cdo` (o crearla).
3. Para cada colección, usar **Add Data > Import File** y seleccionar el archivo `.json` correspondiente de la carpeta `data/`.

### 2. Ejecutar el script de configuración

En MongoDB Compass, abrir el **MongoDB Shell** (panel inferior) y ejecutar:

```js
load("ruta/al/proyecto/scripts/setup.mongodb.js")
```

O desde la terminal:

```bash
mongosh delivery_ops scripts/setup.mongodb.js
```

### 3. Ejecutar las consultas

Abrir `queries/queries.mongodb.js` en el MongoDB Shell y ejecutar las consultas individualmente o por bloque.
