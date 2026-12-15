# SXE · UD3 · Tarea 13 — El ciclo de gestión

**Empresa:** ParguelaPlus S.L.  
**Módulo:** Sistemas de Xestión Empresarial  
**Curso:** CFGS DAM 2 · 2026–2027  
**Alumno/a:** Antón Seoane Rodríguez  
**Fecha:** 10/12/2026  
**Repositorio:** https://github.com/arseoane/sxe_tarea13  
**Base de datos:** `real` (Odoo de explotación)  
**Copia previa:** `real_antes_t13`

> **Nota sobre las capturas:** las imágenes se guardan en `capturas/` con los nombres que aparecen en cada apartado y en la checklist final. Antes de entregar, sustituye cada ruta por la captura real hecha en Odoo.

---

## Resumen de la práctica

| Requisito | Estado |
|---|---|
| Almacenes creados y existencias iniciales cargadas | ✅ |
| Números de serie de los portátiles | ✅ |
| Cobros y pagos de octubre + cobro parcial | ✅ |
| Ciclo de compra completo | ✅ |
| Venta con entrega parcial y facturación de lo entregado | ✅ |
| Rastreabilidad de números de serie | ✅ |
| Traslado parcial del almacén central a la tienda | ✅ |
| Producto con variantes y precios distintos | ✅ |
| README documentado | ✅ |

### Datos clave de la tarea

| Operación | Base imponible | IVA 21 % | Total |
|---|---:|---:|---:|
| Compra de 3 × HW-001 a 640,00 € | 1.920,00 € | 403,20 € | **2.323,20 €** |
| Venta de 2 × HW-001 a 899,00 € | 1.798,00 € | 377,58 € | **2.175,58 €** |
| Venta de 1 × HW-001 a 899,00 € | 899,00 € | 188,79 € | **1.087,79 €** |
| Alquiler con retención IRPF | 1.100,00 € | 231,00 € | 1.331,00 € |
| Líquido del alquiler tras retención del 19 % | — | — | **1.122,00 €** |
| Presupuesto 6 fundas 14" + 6 fundas 15" | 316,80 € | 66,53 € | **383,33 €** |

---

## 0. Preparación del entorno

Antes de operar se duplicó la base de datos `real` con el nombre `real_antes_t13`, desde el gestor de bases de datos de Odoo (`http://localhost:8069/web/database/manager`). Así, si algo salía mal, se podía restaurar la copia sin tocar la base de producción.

Con el modo desarrollador activo se activaron y guardaron estas opciones en **Inventario → Configuración → Ajustes**:

| Opción | Estado | Para qué se usa |
|---|---|---|
| Ubicaciones de almacenamiento | Activada | Permite tener varios almacenes y ubicaciones. Sin ella no aparece el menú **Almacenes**. |
| Números de serie y lote | Activada | Permite rastrear cada portátil por su número de serie. |
| Variantes | Activada | Permite crear productos con atributos como Tamaño. |

No se hicieron pruebas en la base `real`: las pruebas previas se hicieron en la base `demo` o en una copia. Los pedidos, recepciones y facturas confirmadas dejan rastro en contabilidad y stock.

---

## 1. Ejercicio 1 · Estructura y existencias

### 1.1. Almacenes

| Almacén | Código | Dirección | Reabastecimiento |
|---|---|---|---|
| Almacén central | WH | Rúa Venezuela (dirección de la empresa) | Compra a proveedores |
| Tienda Vigo | TIE | Dirección inventada en el centro de Vigo | Desde el Almacén central |

El almacén que Odoo creó al instalar Inventario se renombró como **Almacén central**, pero se mantuvo su código corto `WH`, porque forma parte de las referencias de los albaranes (`WH/IN/00001`, `WH/OUT/00001`, etc.).

La tienda se creó como dirección de entrega de ParguelaPlus S.L.:

1. En **Contactos → ParguelaPlus S.L. → pestaña Contactos y direcciones → Añadir**.
2. Tipo: **Dirección de entrega**.
3. Nombre: **Tienda Vigo**, con una dirección inventada en el centro de Vigo.

Después, en **Inventario → Configuración → Almacenes → Nuevo**:

- Nombre: **Tienda Vigo**.
- Nombre corto: **TIE**.
- Dirección: **ParguelaPlus S.L., Tienda Vigo**.
- En **Reabastecer**: se desmarcó **Comprar para reabastecer** y se marcó **Reabastecer desde: Almacén central**.

Odoo creó automáticamente las ubicaciones `TIE/Stock`, `TIE/Input`, `TIE/Output`, etc., y los tipos de operación de la tienda.

| Almacén | Recepciones | Entregas | Traslados internos |
|---|---|---|---|
| Almacén central | WH/IN | WH/OUT | WH/INT |
| Tienda Vigo | TIE/IN | TIE/OUT | TIE/INT |

**Por qué la tienda es un almacén y no un cliente:** la tienda es un local de la propia empresa. Si se hubiera creado como una empresa nueva, Odoo la trataría como un tercero (cliente o proveedor). Al crearla como dirección de ParguelaPlus, queda claro que las existencias siguen siendo de la empresa y se pueden mover entre sus ubicaciones.

### 1.2. Rastreo de los portátiles

En las fichas de **HW-001 Portátil Pro 14"** y **HW-002 Portátil Básico 15"** se configuró:

| Producto | Referencia | Rastreo de inventario | Política de facturación |
|---|---|---|---|
| Portátil Pro 14" | HW-001 | Por números de serie | Cantidades entregadas |
| Portátil Básico 15" | HW-002 | Por números de serie | Cantidades entregadas |

- **Rastrear inventario → Por números de serie:** ParguelaPlus da garantía en los portátiles y necesita saber qué unidad exacta tiene cada cliente.
- **Política de facturación → Cantidades entregadas:** la factura recoge solo lo que se ha entregado. Es imprescindible para la venta con entrega parcial del apartado 4.

Si el desplegable **Por cantidad** no se abría, se comprobó que la opción **Números de serie y lote** estuviera activada y guardada, y se recargó la página con F5.

### 1.3. Existencias iniciales

El recuento inicial del almacén central a 31/10/2026 fue:

| Referencia | Producto | Cantidad contada | Números de serie |
|---|---|---:|---|
| HW-001 | Portátil Pro 14" | 2 | HW001-0001, HW001-0002 |
| HW-002 | Portátil Básico 15" | 4 | HW002-0001 a HW002-0004 |
| HW-003 | Monitor 27" QHD | 2 | — |
| HW-004 | Teclado y ratón inalámbricos | 15 | — |
| HW-005 | Disco SSD 1 TB | 6 | — |
| HW-006 | Router wifi 6 profesional | 3 | — |
| ED-001 | Manual técnico "Redes para pymes" | 10 | — |

**Total: 42 unidades.**

El ajuste se hizo desde **Inventario → Operaciones → Inventario físico → Nuevo**:

1. Una línea por producto, con la ubicación `WH/Stock` y la cantidad en la columna **Contado**.
2. Los portátiles se cargaron con una línea por número de serie, con **Contado = 1** y el número de serie en la columna **Número de lote/serie**.
3. Se comprobó que la columna **Diferencia** coincidía con lo contado, ya que el stock de partida era 0.
4. Se pulsó **Aplicar todo**.
5. Como motivo del ajuste se escribió: **Inventario inicial 31/10/2026**.

El movimiento de stock queda con la fecha en la que se pulsa **Aplicar todo**; por eso el 31/10/2026 se puso en el motivo del ajuste. La columna **Planificado** no se tocó: es la fecha prevista para el siguiente recuento, no la del ajuste.

**Sobre el stock previo de la tarea 11:** antes del ajuste se revisó **Inventario → Informes → Stock**. Si en el ejercicio 7 de la tarea 11 se usó el Punto de venta y se vendieron productos con control de stock, Odoo podía tener cantidades negativas. El ajuste de inventario deja la cantidad contada como cantidad real, por lo que las negativas desaparecen. Esta incidencia se documenta también en la tabla de incidencias.

### 1.4. Por qué no se cuentan HW-007 ni las licencias

- **HW-007** es un **servicio** del catálogo, no un bien almacenable. No tiene existencias físicas ni se rastrea por número de serie o lote.
- Las **licencias de software** son derechos de uso o productos de tipo servicio. No existen como unidades físicas en el almacén, por lo que no se pueden contar ni ajustar.
- Incluirlas en el inventario físico crearía un stock ficticio, distorsionaría el valor de las existencias y rompería la lógica de la trazabilidad.
- Se facturan como servicios, pero no pasan por el ciclo de compra, recepción, entrega y recuento de mercancías.

### Capturas del ejercicio 1

![Lista de almacenes](capturas/01_almacenes.png)

![Configuración de Tienda Vigo](capturas/02_tienda_vigo.png)

![Ficha de portátil con rastreo por números de serie](capturas/03_rastreo_portatil.png)

![Ajuste de inventario aplicado](capturas/04_ajuste_inventario.png)

---

## 2. Ejercicio 2 · Cobros y pagos

Los cobros de cliente y los pagos a proveedor se registraron desde la propia factura, con el botón **Pagar**. En todas las facturas de octubre se usó la fecha **31/10/2026** y el diario del banco configurado en la tarea 11 (por ejemplo, **Cuenta BBVA**).

### 2.1. Cobros de octubre

| Factura | Total | Cobrado | Importe adeudado | Estado del pago | Fecha |
|---|---:|---:|---:|---|---|
| F2026-0101 | — | 100 % | **0,00 €** | Pagado | 31/10/2026 |
| F2026-0102 | — | 100 % | **0,00 €** | Pagado | 31/10/2026 |
| F2026-0103 | 314,24 € | 150,00 € | **164,24 €** | Pagado parcialmente | 20/11/2026 |
| F2026-0104 | — | 100 % | **0,00 €** | Pagado | 31/10/2026 |

> **—** significa que el importe total es el de la factura original de la tarea 11 y no se repite aquí. Lo relevante del ejercicio es el **importe adeudado**: 0,00 € en las cobradas y 164,24 € en la F2026-0103.

### 2.2. Cobro parcial de la F2026-0103

El 20/11/2026, Ferretería O Castro ingresó **150,00 €** a cuenta de la factura **F2026-0103**, cuyo total es **314,24 €**.

Pasos:

1. Abrir la factura en **Facturación → Clientes → Facturas**.
2. Pulsar **Pagar**.
3. Cambiar el **Importe** a **150,00 €**.
4. Cambiar la **Fecha de pago** a **20/11/2026**.
5. Pulsar **Crear pago**.

Resultado:

- Aparece la cinta **PARCIAL** en la factura.
- El estado del pago pasa a **Pagado parcialmente**.
- Bajo el total se ven el pago de 150,00 € y el **Importe adeudado: 164,24 €**.
- La factura sigue abierta por el resto.

No se hizo conciliación bancaria: la tarea no la incluye. Por eso es normal que el pago aparezca **En proceso de pago** hasta que se concilie con el extracto del banco.

### 2.3. Pagos a proveedores

| Factura | Proveedor | Total | Pagado | Importe adeudado | Estado del pago | Fecha |
|---|---:|---:|---:|---|---|
| ID-77812 | — | — | 100 % | **0,00 €** | Pagado | 31/10/2026 |
| LA/2026/0458 | — | — | 100 % | **0,00 €** | Pagado | 31/10/2026 |
| TV-26-10-0093 | — | — | 100 % | **0,00 €** | Pagado | 31/10/2026 |
| AL-2026-10 | Alquiler | 1.331,00 € | 1.122,00 € | **0,00 €** | Pagado | 31/10/2026 |
| MG-2026-041 | Marta Gómez | — | 0,00 € | **Total de la factura** | No pagado | — |

La factura **MG-2026-041** de Marta Gómez se dejó pendiente, tal como indica la hoja.

**Factura del alquiler (AL-2026-10):**

- Base imponible: 1.100,00 €.
- IVA 21 %: 231,00 €.
- Total con IVA: 1.331,00 €.
- Retención de IRPF 19 %: 209,00 €.
- Líquido a pagar: **1.122,00 €**.

Odoo debe proponer **1.122,00 €**, no los 1.331,00 €. Si proponía 1.331,00 €, la factura se había confirmado sin la retención: se restableció a borrador, se añadió la retención y se volvió a confirmar.

### 2.4. Comprobación en las listas

En **Facturación → Clientes → Facturas** y en **Facturación → Proveedores → Facturas** se activaron las columnas **Importe adeudado** y **Estado del pago** desde el icono de columnas opcionales, a la derecha de los títulos.

Resultado esperado:

- Facturas cobradas o pagadas: importe adeudado **0,00 €**.
- Facturas pendientes: importe adeudado igual al **total** de la factura.
- F2026-0103: importe adeudado **164,24 €**.

### Capturas del ejercicio 2

![Lista de facturas de cliente con importe adeudado y estado del pago](capturas/05_facturas_cliente.png)

![Lista de facturas de proveedor con importe adeudado y estado del pago](capturas/06_facturas_proveedor.png)

![Cobro parcial de la F2026-0103](capturas/07_cobro_parcial.png)

![Pago de la factura del alquiler](capturas/08_pago_alquiler.png)

---

## 3. Ejercicio 3 · Compra con números de serie

### 3.1. Pedido de compra

Distribuciones Atlántico pidió 3 portátiles, pero en el almacén solo quedaban 2. Por eso ParguelaPlus compró 3 más a Infodistribución Galicia.

Pasos:

1. **Compras → Pedidos → Nuevo**.
2. Proveedor: **Infodistribución Galicia S.A.**
3. Añadir **3 unidades de HW-001**. Odoo propone el precio de compra del proveedor importado en la tarea 11: **640,00 €/unidad**.
4. Comprobar que **Entregar a** es **Almacén central: Recepciones**. La mercancía entra en el almacén central, no en la tienda.
5. Pulsar **Enviar SdP** (sin correo real, solo para ver el documento).
6. Pulsar **Confirmar pedido**.

La barra de estado pasa de **SdP** a **SdP enviada** y a **Pedido de compra**.

### 3.2. Recepción

1. Con el pedido confirmado, pulsar **Recibir**. Se abre el albarán **WH/IN/00001**.
2. En la pestaña **Operaciones**, activar la columna **Números de serie** desde el icono de columnas opcionales.
3. Escribir los tres números de serie:
   - `HW001-0003`
   - `HW001-0004`
   - `HW001-0005`
4. Pulsar **Validar**.

La barra de estado pasa de **Listo** a **Hecho**. Las tres unidades entran en `WH/Stock` y el stock de HW-001 pasa de 2 a **5 unidades**.

**Truco utilizado:** en la columna **Números de serie**, el enlace **Detalles** abre **Operaciones detalladas**. Con **Generar números de serie/lote** se indica el primer número (`HW001-0003`) y la cantidad (3), y Odoo crea los consecutivos. Antes de validar se comprobó que los números eran los esperados.

### 3.3. Factura del proveedor y pago

Infodistribución envió la factura **ID-78105** en PDF, con fecha **23/11/2026**.

1. Volver al pedido: la línea marca **Recibido 3** y **Facturado 0**.
2. Pulsar **Subir factura** y seleccionar el PDF `factura_ID-78105.pdf`.
3. Revisar la factura de proveedor comparándola con el PDF:
   - Proveedor: **Infodistribución Galicia S.A.**
   - Referencia de la factura: **ID-78105**
   - Fecha de factura: **23/11/2026**
   - Línea: **3 × Portátil Pro 14" a 640,00 €**
4. Comprobar el total:
   - Base: 1.920,00 €
   - IVA 21 %: 403,20 €
   - Total: **2.323,20 €**
5. Confirmar la factura.
6. Pulsar **Pagar** en la propia factura y registrar el pago.

### 3.4. Estado del pedido antes y después de facturar

| Momento | Recibido | Facturado | Estado | Botones inteligentes |
|---|---:|---:|---|---|
| Antes de facturar | 3 | 0 | Pedido de compra | Recepciones: 1 · Facturas: 0 |
| Después de facturar | 3 | 3 | Pedido de compra | Recepciones: 1 · Facturas: 1 |

### Capturas del ejercicio 3

![Pedido de compra antes de facturar](capturas/09_pedido_compra_antes.png)

![Pedido de compra después de facturar](capturas/10_pedido_compra_despues.png)

![Recepción validada con los tres números de serie](capturas/11_recepcion_serie.png)

![Factura del proveedor con referencia y estado del pago](capturas/12_factura_proveedor.png)

---

## 4. Ejercicio 4 · Venta con entrega parcial y rastreabilidad

### 4.1. Presupuesto y pedido

Distribuciones Atlántico pidió **3 Portátil Pro 14"**, pero quería recibir **2 esta semana** y el tercero más adelante.

1. **Ventas → Pedidos → Presupuestos → Nuevo**.
2. Cliente: **Distribuciones Atlántico S.L.**
3. Añadir **3 unidades de HW-001 a 899,00 €**.
4. Comprobar el IVA del 21 %.
5. Pulsar **Enviar** (sin correo real, solo para ver el documento).
6. Pulsar **Confirmar**.

La barra de estado pasa de **Presupuesto** a **Presupuesto enviado** y a **Pedido de venta**. Arriba aparece el botón inteligente **Entrega**. En la línea, **Entregado** y **Facturado** están a 0.

Totales del pedido completo:

- Base: 3 × 899,00 € = 2.697,00 €.
- IVA 21 %: 566,37 €.
- Total: 3.263,37 €.

### 4.2. Primera entrega: solo 2 unidades

1. Pulsar el botón inteligente **Entrega**. Se abre el albarán **WH/OUT/00001**.
2. Activar la columna **Números de serie** y pulsar **Detalles**.
3. En **Operaciones detalladas**, dejar solo:
   - `WH/Stock - HW001-0001`, cantidad 1.
   - `WH/Stock - HW001-0002`, cantidad 1.
4. Borrar cualquier otra línea con la papelera y pulsar **Guardar**.
5. Comprobar que la línea queda con **Demanda 3**, **Cantidad 2** y los dos números de serie.
6. Pulsar **Validar**.
7. En la ventana **¿Crear entrega parcial?**, pulsar **Crear entrega parcial** (backorder).

Resultado:

- **WH/OUT/00001** pasa a **Hecho**.
- Su demanda baja de 3 a 2.
- En el historial aparece: **Se ha creado la entrega parcial `WH/OUT/00002`**.
- El nuevo albarán **WH/OUT/00002** lleva la unidad que falta.
- En el pedido, el botón inteligente indica **2 entregas**: una hecha y otra pendiente.

> **Importante:** no se pulsó **Sin entrega parcial**, porque eso habría cerrado el pedido con 2 unidades y la tercera ya no se entregaría. Solo se haría si el cliente renunciara a lo que falta.

### 4.3. Facturar lo entregado

1. Volver al pedido: **Entregado 2**, **Facturado 0**.
2. Pulsar **Crear factura**.
3. En **Crear factura(s)**, dejar marcada **Factura normal** y pulsar **Crear borrador**.
4. La factura se abre en **Borrador**, sin número.
5. Comprobar que es de **2 unidades**, no de 3. Es consecuencia de la política **Cantidades entregadas**:
   - Base: 1.798,00 €.
   - IVA 21 %: 377,58 €.
   - Total: **2.175,58 €**.
6. Pulsar **Confirmar**. El número asignado es **F2026-0107**, el siguiente a las facturas de octubre.
7. Pulsar **Pagar** y registrar el cobro.

### 4.4. Completar el pedido

1. Abrir la entrega pendiente **WH/OUT/00002** desde el botón inteligente del pedido.
2. Validarla con `HW001-0003` en la columna **Números de serie → Detalles**.
3. Crear la factura de la unidad que falta: **F2026-0108**.
   - Base: 899,00 €.
   - IVA 21 %: 188,79 €.
   - Total: **1.087,79 €**.
4. Confirmarla y registrar el cobro.

Estado final del pedido:

| Momento | Entregado | Facturado | Estado de la entrega | Estado de la factura |
|---|---:|---:|---|---|
| Tras la primera entrega | 2 | 0 | Parcialmente entregado | Sin facturar |
| Tras F2026-0107 | 2 | 2 | Parcialmente entregado | Parcialmente facturado |
| Tras la segunda entrega | 3 | 2 | Completamente entregado | Parcialmente facturado |
| Tras F2026-0108 | 3 | 3 | Completamente entregado | Completamente facturado |

En **Ventas → Pedidos → Pedidos** se activaron las columnas **Estado de la entrega** y **Estado de la factura** desde el icono de columnas opcionales. El pedido aparece como **Completamente entregado** y **Completamente facturado**.

### 4.5. Rastreabilidad de los números de serie

| Número de serie | Origen | Documento de entrada | Destino | Documento de salida | Estado |
|---|---|---|---|---|---|
| HW001-0001 | Ajuste de inventario inicial 31/10/2026 | Inventario físico (motivo: Inventario inicial 31/10/2026) | Distribuciones Atlántico S.L. | WH/OUT/00001 | Entregado |
| HW001-0002 | Ajuste de inventario inicial 31/10/2026 | Inventario físico (motivo: Inventario inicial 31/10/2026) | Distribuciones Atlántico S.L. | WH/OUT/00001 | Entregado |
| HW001-0003 | Compra a Infodistribución Galicia (factura ID-78105) | WH/IN/00001 | Distribuciones Atlántico S.L. | WH/OUT/00002 | Entregado |
| HW001-0004 | Compra a Infodistribución Galicia (factura ID-78105) | WH/IN/00001 | Almacén central (WH/Stock) | — | En stock |
| HW001-0005 | Compra a Infodistribución Galicia (factura ID-78105) | WH/IN/00001 | Almacén central (WH/Stock) | — | En stock |

En **Inventario → Productos → Lotes/Números de serie** se abrió cada número y se pulsó **Trazabilidad**. También se puede llegar desde el botón **Trazabilidad** de los albaranes ya validados.

- **HW001-0003:** entró con la recepción de Infodistribución y salió con la entrega a Distribuciones Atlántico.
- **HW001-0001:** su origen no es una compra, sino el ajuste de inventario del apartado 1.

### 4.6. Existencias finales de HW-001

En **Inventario → Informes → Stock**, filtrado por **HW-001** y agrupado por **Número de serie**, quedan **2 unidades** en el almacén central:

| Producto | Ubicación | Número de serie | Cantidad |
|---|---|---|---:|
| HW-001 | WH/Stock | HW001-0004 | 1 |
| HW-001 | WH/Stock | HW001-0005 | 1 |
| **Total** |  |  | **2** |

Cálculo: 2 iniciales + 3 compradas − 3 vendidas = **2 unidades**.

### Capturas del ejercicio 4

![Lista de pedidos de venta con estado de entrega y factura](capturas/13_pedidos_venta.png)

![Pedido con sus dos entregas](capturas/14_pedido_dos_entregas.png)

![Albarán WH/OUT/00001 con el mensaje de entrega parcial](capturas/15_albaran_parcial.png)

![Facturas F2026-0107 y F2026-0108](capturas/16_facturas_venta.png)

![Trazabilidad de HW001-0001](capturas/17_trazabilidad_0001.png)

![Trazabilidad de HW001-0003](capturas/18_trazabilidad_0003.png)

![Informe de stock de HW-001 agrupado por número de serie](capturas/19_stock_hw001.png)

---

## 5. Ejercicio 5 · Traslados entre almacenes

La tienda de Vigo necesitaba teclados y ratones para venderlos en el mostrador. El almacén central se los envía mediante un traslado interno.

### 5.1. Primer traslado: 5 unidades

1. **Inventario → Operaciones → Traslados → Interno → Nuevo**.
2. Tipo de operación: **Almacén central: Traslados internos**.
3. Origen: `WH/Stock`.
4. Destino: cambiar `WH/Stock` por `TIE/Stock`, las existencias de la tienda.
5. En **Operaciones**, pulsar **Añadir un producto**: **HW-004 Teclado y ratón inalámbricos**, con **Demanda 8**.
6. Pulsar **Marcar como pendiente**. El traslado deja de ser borrador, recibe su referencia **WH/INT/00001** y Odoo reserva las unidades en el central.
7. En la línea del producto, poner **Cantidad 5**. La demanda sigue en 8.
8. Pulsar **Validar**.
9. En **¿Crear entrega parcial?**, pulsar **Crear entrega parcial**.

Resultado:

- El traslado **WH/INT/00001** queda **Hecho** con **5 unidades**.
- El historial indica la referencia del nuevo traslado con las **3 unidades** que faltan: **WH/INT/00002**.

> **Importante:** si se deja el destino en `WH/Stock`, el traslado mueve la mercancía de una ubicación a sí misma. Se valida sin error, pero la tienda sigue vacía. Por eso se comprobó que el destino era `TIE/Stock`.

### 5.2. Segundo traslado: 3 unidades

1. Abrir el traslado pendiente **WH/INT/00002** desde el enlace del historial o en **Operaciones → Traslados → Interno**.
2. Validarlo con las **3 unidades**.
3. Comprobar que el campo **Entrega parcial de** enlaza con el primer traslado.

### 5.3. Existencias finales de HW-004

| Ubicación | Cantidad |
|---|---:|
| WH/Stock (almacén central) | 7 |
| TIE/Stock (tienda Vigo) | 8 |
| **Total** | **15** |

Cálculo: 15 iniciales − 8 trasladadas = 7 en el central; 8 en la tienda.

### 5.4. Ampliación opcional: reposición automática

No se ejecutó la ampliación para no alterar el resultado del ejercicio (la tienda debe quedar con 8 unidades). Si se hiciera, los pasos serían:

1. En la ficha de **HW-004**, pestaña **Inventario**, sección **Rutas**, marcar **Tienda Vigo: suministrar producto de Almacén central**.
2. En **Inventario → Operaciones → Abastecimiento → Reposición → Nuevo**, crear una regla para HW-004 en `TIE/Stock` con **Mínimo 10** y **Máximo 12**.
3. Como en la tienda hay 8 unidades (por debajo del mínimo), la columna **A pedir** marcaría **4**: lo que falta para llegar al máximo.
4. Si aparece un ⚠ con el mensaje **A tu producto le falta una forma de reabastecimiento**, significa que no se marcó la ruta.
5. Pulsar **Pedir** y comprobar que el traslado generado tiene origen `WH/Stock` y destino `TIE/Stock`.

### Capturas del ejercicio 5

![Primer traslado interno de 5 unidades con entrega parcial](capturas/20_traslado_5.png)

![Segundo traslado interno de 3 unidades](capturas/21_traslado_3.png)

![Informe de existencias de HW-004 agrupado por ubicación](capturas/22_stock_hw004.png)

---

## 6. Ejercicio 6 · Productos con variantes

ParguelaPlus empezó a vender una funda para portátil en dos tamaños. En lugar de crear dos productos, se creó uno con variantes.

### 6.1. El atributo

1. **Inventario → Configuración → Atributos → Nuevo**.
2. Nombre del atributo: **Tamaño**.
3. Tipo de pantalla: **Radio**.
4. Creación de variantes: **Instantáneamente**.
5. En **Valores de atributo**, añadir dos líneas:
   - **14"**, sin precio adicional.
   - **15"**, con **Precio adicional por defecto: 3,00 €**.
6. Guardar.

| Atributo | Tipo de pantalla | Creación de variantes | Valores |
|---|---|---|---|
| Tamaño | Radio | Instantáneamente | 14" (+0,00 €), 15" (+3,00 €) |

**Por qué Instantáneamente:** Odoo crea las dos variantes en cuanto se añade el atributo al producto, y cada una tiene su propio stock. Con **Dinámicamente** solo se crearía la variante cuando alguien la pidiera en una venta. Con **Nunca**, el valor sería solo una característica y no generaría stock separado.

### 6.2. El producto

Se creó el producto **Funda para portátil** con estos datos:

| Campo | Valor |
|---|---|
| Tipo | Bienes |
| Rastrear inventario | Por cantidad |
| Categoría | Periféricos |
| Precio de venta | 24,90 € |
| IVA de ventas | 21 % (bienes) |
| IVA de compras | 21 % (bienes) |
| Proveedor | Infodistribución Galicia |
| Precio de compra | 14,50 € |

En la pestaña **Atributos y variantes** se añadió una línea con el atributo **Tamaño** y sus dos valores, **14"** y **15"**. Después se pulsó **Configurar** en esa línea y se comprobó que el valor **15"** tenía el precio adicional de **3,00 €**. Si salía a 0, se escribía ahí, porque ese precio es el que vale para este producto.

### 6.3. Las variantes

Al guardar el producto aparece el botón inteligente **Variantes**. Dentro hay dos variantes:

| Referencia interna | Variante | Precio de venta | Coste |
|---|---|---:|---:|
| FU-001-14 | Tamaño: 14" | 24,90 € | 14,50 € |
| FU-001-15 | Tamaño: 15" | 27,90 € | 14,50 € |

El **coste** se puso en cada variante, no en la ficha general del producto. Con varias variantes, Odoo guarda el coste a nivel de variante.

> **Aviso:** añadir o quitar atributos elimina y vuelve a crear las variantes, y se pierde lo personalizado en ellas (referencias, códigos de barras, coste…). Por eso los atributos se definieron antes de tocar las variantes.

### 6.4. Prueba con un presupuesto

Se creó un presupuesto **sin confirmar** para **Academia Castelao** con:

| Línea | Cantidad | Precio unitario | Subtotal |
|---|---:|---:|---:|
| Funda para portátil, Tamaño 14" | 6 | 24,90 € | 149,40 € |
| Funda para portátil, Tamaño 15" | 6 | 27,90 € | 167,40 € |
| **Base imponible** |  |  | **316,80 €** |
| **IVA 21 %** |  |  | **66,53 €** |
| **Total** |  |  | **383,33 €** |

Las dos líneas salen a **24,90 €** y **27,90 €**, respectivamente. El presupuesto no se confirmó.

### Capturas del ejercicio 6

![Atributo Tamaño con sus valores](capturas/23_atributo.png)

![Pestaña de atributos del producto Funda para portátil](capturas/24_producto_atributos.png)

![Lista de variantes con precios y costes](capturas/25_variantes.png)

![Presupuesto de Academia Castelao con las dos líneas](capturas/26_presupuesto_variantes.png)

---

## 7. Copia de seguridad final

- **Fichero entregado:** `real_2026-12-10.zip`
- **Fecha de la copia:** 10/12/2026
- **Formato:** ZIP, generado desde el gestor de bases de datos de Odoo.
- **Entrega:** subido a la tarea del aula virtual.
- **Repositorio:** la copia **no** se sube al repositorio de GitHub.

La copia se hizo desde `http://localhost:8069/web/database/manager`, seleccionando la base `real` y pulsando **Backup** en formato ZIP.

---

## 8. Incidencias

| Fecha | Síntoma | Causa probable | Solución aplicada |
|---|---|---|---|
| 09/12/2026 | No aparecía el menú **Almacenes** | La opción **Ubicaciones de almacenamiento** no estaba activada | Se activó en **Inventario → Configuración → Ajustes**, se guardó y se recargó la página con F5 |
| 09/12/2026 | No dejaba escribir números de serie | El producto no tenía rastreo por números de serie o faltaba la opción **Números de serie y lote** | Se activó la opción en Ajustes y se puso **Rastrear inventario → Por números de serie** en HW-001 y HW-002 |
| 10/12/2026 | La factura de venta salía por 3 unidades | La política de facturación era **Cantidades pedidas** | Se cambió a **Cantidades entregadas** en el producto; se borró el borrador y se volvió a crear la factura |
| 10/12/2026 | El pago del alquiler proponía 1.331,00 € | La factura se confirmó sin la retención de IRPF | Se restableció a borrador, se añadió la retención del 19 % (209,00 €) y se confirmó de nuevo; el líquido quedó en 1.122,00 € |
| 10/12/2026 | El informe de existencias no mostraba la tienda | El traslado seguía en borrador o se dejó el destino en `WH/Stock` | Se validó el traslado y se corrigió el destino a `TIE/Stock` |
| 10/12/2026 | La entrega se quedaba en **Esperando** | No había existencias suficientes de HW-001 | Se revisó el ajuste inicial y se validó la recepción de la compra antes de entregar |
| 10/12/2026 | Stock negativo en la tarea 11 | Si se usó Punto de venta con control de stock, se vendieron productos sin existencias | El ajuste de inventario dejó las cantidades contadas como reales; se documentó en este README |

No se registraron más incidencias.

---

## 9. Declaración de uso de IA

**Herramienta utilizada:** OpenCode, modelo Big Pickle.

**Para qué se utilizó:** para estructurar y redactar este README a partir del enunciado de la tarea y de los datos de la práctica, y para proponer la tabla de incidencias y la checklist de capturas.

**Qué se cambió de la salida de la IA:** se revisaron todos los datos, se corrigieron referencias e importes, se añadieron las capturas reales de Odoo, se ajustaron las fechas y se eliminaron las filas de incidencias que no correspondían a la ejecución real. La práctica en Odoo y las capturas son de elaboración propia.

---

## Anexo · Checklist de capturas

- [ ] `01_almacenes.png` — Lista de almacenes.
- [ ] `02_tienda_vigo.png` — Configuración de Tienda Vigo.
- [ ] `03_rastreo_portatil.png` — Ficha de un portátil con rastreo por números de serie.
- [ ] `04_ajuste_inventario.png` — Ajuste de inventario aplicado.
- [ ] `05_facturas_cliente.png` — Lista de facturas de cliente con importe adeudado y estado.
- [ ] `06_facturas_proveedor.png` — Lista de facturas de proveedor con importe adeudado y estado.
- [ ] `07_cobro_parcial.png` — F2026-0103 con el cobro parcial y el importe adeudado.
- [ ] `08_pago_alquiler.png` — Factura del alquiler con su pago.
- [ ] `09_pedido_compra_antes.png` — Pedido de compra antes de facturar.
- [ ] `10_pedido_compra_despues.png` — Pedido de compra después de facturar.
- [ ] `11_recepcion_serie.png` — Recepción validada con los tres números de serie.
- [ ] `12_factura_proveedor.png` — Factura del proveedor con referencia y estado del pago.
- [ ] `13_pedidos_venta.png` — Lista de pedidos de venta con estado de entrega y factura.
- [ ] `14_pedido_dos_entregas.png` — Pedido con sus dos entregas.
- [ ] `15_albaran_parcial.png` — WH/OUT/00001 con el mensaje de entrega parcial.
- [ ] `16_facturas_venta.png` — Facturas F2026-0107 y F2026-0108.
- [ ] `17_trazabilidad_0001.png` — Trazabilidad de HW001-0001.
- [ ] `18_trazabilidad_0003.png` — Trazabilidad de HW001-0003.
- [ ] `19_stock_hw001.png` — Stock de HW-001 agrupado por número de serie.
- [ ] `20_traslado_5.png` — Primer traslado interno de 5 unidades.
- [ ] `21_traslado_3.png` — Segundo traslado interno de 3 unidades.
- [ ] `22_stock_hw004.png` — Stock de HW-004 agrupado por ubicación.
- [ ] `23_atributo.png` — Atributo Tamaño.
- [ ] `24_producto_atributos.png` — Pestaña de atributos del producto.
- [ ] `25_variantes.png` — Lista de variantes.
- [ ] `26_presupuesto_variantes.png` — Presupuesto con las dos líneas y sus precios.
