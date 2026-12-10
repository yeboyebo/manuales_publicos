# Campañas

---

Una **campaña** es una acción comercial dirigida a un grupo de clientes del comercial, elegidos con un criterio: los que han dejado de comprar un producto, los que compran unos artículos pero no otros, o los que tienen más afinidad con un producto. Desde la campaña se contacta a cada cliente y se sigue cuántos se han trabajado, cuántos se han conseguido y cuánto se ha vendido.

Se abre con el botón **Campañas** de la barra inferior.

## Mis campañas

![Mis campañas](./img/campanias.png)

<!-- CAPTURA campanias.png: ivanespinosa, /ss/mis-campanias, con alguna campaña creada. -->

La lista de campañas del comercial, de la más reciente a la más antigua. Los supervisores pueden ver las de otro agente con el campo **Agente**.

Cada campaña muestra su nombre, su tipo, su fecha de creación y su número de clientes, y debajo:

- **Trabajados**: clientes contactados desde la campaña con la tarea ya finalizada (ver [Contactar a un cliente](#contactar-a-un-cliente)).
- **Conseguidos**: clientes con algún pedido de la campaña (ver [Resultados](#detalle-de-la-campaña)).
- Una barra con el porcentaje de clientes trabajados.

Al pulsar una campaña se abre su [detalle](#detalle-de-la-campaña). El botón **+ Nueva campaña** abre el alta.

## Nueva campaña

![Nueva campaña](./img/nueva_campania.png)

<!-- CAPTURA nueva_campania.png: /ss/mis-campanias/nueva con el tipo "Venta cruzada" y artículos añadidos. -->

Se abre con **+ Nueva campaña** o con la opción **Nueva campaña** del botón **+** de la barra inferior. Los supervisores pueden crearla para otro agente eligiéndolo en el campo **Agente**: la campaña y sus tratos serán de ese agente.

Primero se elige el **Tipo de campaña**; según el tipo, se piden unos datos u otros. Al cambiar de tipo se vacían los datos del tipo anterior (se conservan el nombre y la descripción).

### Clientes inactivos

Para recuperar clientes que han dejado de comprar un producto.

| Campo                | Qué es                                                                                                       |
| -------------------- | ------------------------------------------------------------------------------------------------------------ |
| **Días sin comprar** | Entran los clientes que han comprado alguna vez el producto, pero no en los últimos N días. Por defecto, 90. |
| **Producto**         | **Una subfamilia** o **Unos artículos**.                                                                     |

### Venta cruzada

Para ofrecer a quien ya compra unos artículos otros que no compra.

| Campo                            | Qué es                                                                                                                                                   |
| -------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Compras desde** / **Hasta**    | El periodo de compra que se tiene en cuenta. Por defecto, el último año.                                                                                 |
| **Compran estos artículos**      | Los artículos que deben haber comprado en ese periodo.                                                                                                   |
| **Deben haber comprado**         | **Alguno de ellos** o **Todos**.                                                                                                                         |
| **Y no compran estos artículos** | Obligatorio: los artículos que se les quieren vender. Los resultados y los clientes conseguidos se miden con los pedidos de estos artículos. |
| **Quedan fuera si compraron**    | **Alguno de ellos** o **Todos** los anteriores.                                                                                                          |

### Afinidad a un producto

Para captar a los clientes con más probabilidad de interesarse por un producto según el modelo de recomendación.

| Campo                   | Qué es                                                                                                                                                                                                                                                |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Afinidad mínima (%)** | Entran los clientes con al menos esta afinidad con el producto. Por defecto, 70 %. Ver [Afinidad](./mapa.md#afinidad).                                                                                                                                |
| **Producto**            | **Una subfamilia** o **Unos artículos**. Al buscar artículos solo aparecen los que tienen datos en el modelo de recomendación; algunos son un producto que agrupa varias medidas o tamaños, y en ese caso cuentan los pedidos de cualquiera de ellos. |

### Datos comunes

| Campo                      | Qué es                                    |
| -------------------------- | ----------------------------------------- |
| **Nombre**                 | Obligatorio, hasta 100 caracteres.        |
| **Descripción u objetivo** | Opcional: qué se pretende con la campaña. |

En todos los tipos solo entran **clientes del agente** (los suyos y aquellos en los que figura como uno de sus agentes) y nunca los marcados en el ERP como **excluidos de campañas**.

### Ver los clientes antes de crearla

**Ver clientes** muestra la lista de clientes que entrarían en la campaña (en las de afinidad, con su afinidad, de mayor a menor), con el aviso de que se creará un trato para cada uno:

- **Modificar filtros** (o el botón **Volver** de arriba) vuelve al formulario sin perder lo rellenado.
- **Crear campaña** la crea y abre su detalle.

No se puede crear una campaña sin clientes.

### Qué se crea

Al crear la campaña se da de alta, por cada cliente, un **trato interno de campaña** a nombre del agente de la campaña, **sin ninguna tarea**. Estos tratos solo sirven para seguir la campaña: no aparecen en la lista de [Tratos](./tratos.md), ni en la pantalla Hoy, ni en las fichas de cliente y contacto, ni en los contadores, en el Excel de tratos o en el informe de KPI del ERP. Al cliente se le trabaja desde la propia campaña con **Contactar** (ver abajo).

El tipo de trato que se usa para estos tratos se configura en el ERP, en **Facturación > Configuración**, pestaña **Smartsales**, campo **Tipo de trato interno de campañas comerciales** (un tipo sin tarea inicial). Si no está configurado, no se puede crear la campaña.

## Detalle de la campaña

![Detalle de la campaña](./img/campania.png)

<!-- CAPTURA campania.png: el detalle de una campaña, pestaña Recomendados, con las barras de trabajados y conseguidos. -->

Arriba aparecen el nombre, el tipo, la fecha de creación y la descripción.

**Criterios de la campaña** (plegado; se despliega al pulsarlo) muestra con qué datos se eligieron los clientes, con las mismas etiquetas que el alta: el tipo de campaña y, según el tipo, los días sin comprar, el periodo de compras o la afinidad mínima, y la subfamilia o los artículos (con su descripción y su código). En las de venta cruzada, también si deben haber comprado alguno o todos, y los artículos que no compran.

Debajo, dos barras:

- **Clientes trabajados**: clientes contactados con la tarea finalizada / total de clientes.
- **Clientes conseguidos**: clientes con algún pedido de la campaña / total de clientes.

Debajo, tres pestañas:

| Pestaña          | Qué muestra                                                                                                                                                                                                                                                                                                                                                                                                       |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Recomendados** | Los clientes **pendientes de trabajar**, de mayor a menor afinidad. Cada uno muestra su ciudad, la distancia desde donde está el comercial (si el navegador da la ubicación), sus ventas de 12 meses (o su última compra) y su afinidad. El agente de la campaña tiene en cada uno el botón **Contactar**.                                                                                                        |
| **Trabajados**   | Los clientes contactados con la tarea finalizada, cada uno con su resultado: **Conseguido**, **Interesado** o **No interesado** (ver [Resultado de cada cliente](#resultado-de-cada-cliente)), y, si lo tienen, el código de su pedido de la campaña. Los botones **Todos**, **Conseguidos**, **Interesados** y **No interesados**, con el número de clientes de cada uno, filtran la lista. El agente de la campaña puede crear o asociar el pedido de los que aún no lo tienen (ver [Pedido después del contacto](#pedido-después-del-contacto)). |
| **Resultados**   | El importe de los **pedidos de la campaña** en los productos de la campaña (la subfamilia o los artículos), en total y por cliente, de mayor a menor. Cuenta en cuanto se crea el pedido, sin esperar a que se facture. En las de venta cruzada se cuentan los pedidos de los artículos de **Y no compran estos artículos**, que son los que se quieren vender. |

Al pulsar el nombre de un cliente se abre su [ficha](./clientes.md#ficha-de-cliente).

### Qué pedidos cuentan

Solo cuentan los **pedidos de la campaña**: los creados desde la tarea de la campaña (al finalizarla, con **Siguiente paso: Crear pedido**), los que salen al aprobar el presupuesto enviado desde la tarea (**Siguiente paso: Enviar presupuesto**) y los creados o asociados después desde **Trabajados** (ver abajo). Un pedido del mismo cliente que llega por otra vía (otro comercial, la web, un pedido grabado en el ERP) no cuenta, aunque lleve los productos de la campaña. Como cada pedido pertenece a un solo trato, un pedido nunca cuenta en dos campañas.

Los pedidos cuentan durante **3 meses desde la creación de la campaña**; la pestaña Resultados muestra ese periodo ("Pedidos de la campaña del 1/12/2026 al 28/2/2027"). Los pedidos posteriores ya no suman, aunque la campaña se sigue viendo y se puede seguir contactando.

### Resultado de cada cliente

Cada cliente de **Trabajados** muestra una etiqueta:

- **Conseguido**: tiene un pedido de la campaña con algún artículo de la campaña. Tiene prioridad: un cliente que dijo que no estaba interesado y acaba comprando sale como conseguido.
- **Interesado**: al finalizar la tarea se indicó que estaba interesado o se le envió un presupuesto, o tiene un pedido de la campaña que todavía no lleva artículos de la campaña.
- **No interesado**: al finalizar la tarea se indicó que no estaba interesado. Si después se le crea un presupuesto, o se crea o se asocia su pedido, pasa a interesado.

En el ERP, el trato interno de campaña de un cliente interesado queda **Ganado** y el de uno no interesado, **Perdido** (sin causa de pérdida). Su fecha de cierre es la del contacto, aunque cambie después.

### Pedido después del contacto

Si después del contacto el cliente pide un presupuesto o compra (por ejemplo, llama días después de la llamada de la campaña), el agente de la campaña lo gestiona desde la pestaña **Trabajados**. Cada tarjeta tiene **un solo botón**:

| El cliente…                                   | Botón               |
| --------------------------------------------- | ------------------- |
| Tiene pedido vinculado                        | **Ver pedido**: abre el pedido. |
| No tiene pedido (agente de la campaña, dentro de su periodo), salvo con el presupuesto ya aprobado | **Acciones**: abre una ventana con las opciones de abajo. |
| No tiene pedido, pero sí presupuesto (ya aprobado, o lo ven otros usuarios, o terminado el periodo) | **Ver presupuesto**: abre el presupuesto. |

Las opciones de **Acciones** dependen del cliente:

| El cliente…                                         | Opciones                                                      |
| --------------------------------------------------- | ------------------------------------------------------------- |
| No tiene presupuesto                                | **Crear presupuesto** · **Crear pedido** · **Asociar pedido** |
| Tiene un presupuesto sin aprobar                    | **Ver presupuesto** · **Aprobar presupuesto**                 |

Como en un trato normal, si el cliente tiene presupuesto el pedido solo se genera al aprobarlo: no se puede crear ni asociar otro.

- **Crear presupuesto** y **Crear pedido**: abren la misma ventana que al finalizar la tarea (dirección de envío, origen de salida si es de Canarias y evento). El documento se crea vinculado a la campaña y se abre para añadir las líneas. Si el cliente estaba como **No interesado**, pasa a **Interesado**.
- **Aprobar presupuesto**: lo aprueba, como en la ficha del trato. Se genera el pedido, vinculado a la campaña, se envía a la PDA y el cliente pasa a tener **Ver pedido**. Como el pedido enviado ya no se puede editar, un presupuesto **sin líneas** no se puede aprobar: hay que añadírselas antes.
- **Asociar pedido**: elige un pedido ya hecho del cliente. Aparecen los posteriores al contacto, del periodo de la campaña y que no están vinculados a otro trato. Los que llevan algún artículo de la campaña salen primero y marcados ("con artículos de la campaña"). Si no hay ninguno, se indica y se ofrece **Crear pedido nuevo**.

Si el presupuesto se aprueba en el ERP, el pedido que genera puede quedar sin vincular al trato: en ese caso no cuenta en la campaña y, como el cliente ya tiene presupuesto, no se puede asociar desde aquí.

Un pedido cuenta como conseguido en cuanto lleva algún artículo de la campaña.

Igual que un pedido creado, un pedido asociado sin artículos de la campaña queda vinculado, pero no suma en los resultados: solo cuentan sus líneas con artículos de la campaña. Si se asocia un pedido equivocado, hay que quitarle el trato en el ERP para que el cliente vuelva a tener **Acciones**.

La tarjeta muestra también el código del pedido ("Pedido …") o, si aún no tiene pedido, el del presupuesto ("Presupuesto …", con "sin aprobar" si aún no lo está). Cada cliente tiene como mucho un pedido y un presupuesto por campaña.

### Contactar a un cliente

<!-- CAPTURA campania_contactar.png: el diálogo "Contactar a …" con las acciones Llamar, Email, WhatsApp y Visita. -->

**Contactar** (solo para el agente de la campaña) abre una ventana con las mismas acciones que la ficha del cliente: **Llamar**, **Email**, **WhatsApp** y **Visita**.

- Si el comercial **ya tiene una tarea en curso** (de cualquier tipo), se avisa y no se crea nada: hay que finalizarla antes. El botón **Ir a la tarea en curso** la abre.
- Al elegir una acción se crea una tarea de ese tipo **para ahora y ya en curso**, y se abre el teléfono, el correo o WhatsApp con los datos del cliente; después se muestra la pantalla de la tarea para finalizarla. Con **Visita** se abre directamente la pantalla de la visita.
- Si al cliente **le falta el dato** (teléfono para llamar o WhatsApp, e-mail para el correo), la acción aparece atenuada y, al pulsarla, se avisa: **Elegir otro** vuelve a las acciones y **Continuar igualmente** crea la tarea en curso y abre su pantalla, sin abrir nada fuera.

Al **finalizar la tarea** hay que indicar si el cliente está **Interesado** o **No interesado** (no se pide motivo), y el cliente pasa a **Trabajados** con ese resultado. Si el siguiente paso es **Enviar presupuesto** o **Crear pedido**, no se pregunta: el cliente está interesado. Si la tarea no se finaliza el mismo día, al día siguiente se da por finalizada automáticamente, pero el cliente **no** pasa a Trabajados: sigue en **Recomendados** para volver a contactarlo.

[Volver al Índice](./index.md)
