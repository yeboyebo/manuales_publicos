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
- **Conseguidos**: clientes con pedidos de productos de la campaña desde su creación (ver [Resultados](#detalle-de-la-campaña)).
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
| **Y no compran estos artículos** | Opcional: los artículos que se les quieren vender. Si se indican, los resultados y los clientes conseguidos se miden con los pedidos de estos artículos. |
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
- **Clientes conseguidos**: clientes con pedidos de productos de la campaña desde su creación / total de clientes.

Debajo, tres pestañas:

| Pestaña          | Qué muestra                                                                                                                                                                                                                                                                                                                                                                                                       |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Recomendados** | Los clientes **pendientes de trabajar**, de mayor a menor afinidad. Cada uno muestra su ciudad, la distancia desde donde está el comercial (si el navegador da la ubicación), sus ventas de 12 meses (o su última compra) y su afinidad. El agente de la campaña tiene en cada uno el botón **Contactar**.                                                                                                        |
| **Trabajados**   | Los clientes contactados con la tarea finalizada.                                                                                                                                                                                                                                                                                                                                                                                      |
| **Resultados**   | El importe de los **pedidos** de los clientes de la campaña **desde su fecha de creación** en los productos de la campaña (la subfamilia o los artículos), en total y por cliente, de mayor a menor. Cuenta en cuanto se crea el pedido, sin esperar a que se facture. En las de venta cruzada con **Y no compran estos artículos**, se cuentan los pedidos de esos artículos, que son los que se quieren vender. |

Al pulsar el nombre de un cliente se abre su [ficha](./clientes.md#ficha-de-cliente).

### Contactar a un cliente

<!-- CAPTURA campania_contactar.png: el diálogo "Contactar a …" con las acciones Llamar, Email, WhatsApp y Visita. -->

**Contactar** (solo para el agente de la campaña) abre una ventana con las mismas acciones que la ficha del cliente: **Llamar**, **Email**, **WhatsApp** y **Visita**.

- Si el comercial **ya tiene una tarea en curso** (de cualquier tipo), se avisa y no se crea nada: hay que finalizarla antes. El botón **Ir a la tarea en curso** la abre.
- Al elegir una acción se crea una tarea de ese tipo **para ahora y ya en curso**, y se abre el teléfono, el correo o WhatsApp con los datos del cliente; después se muestra la pantalla de la tarea para finalizarla. Con **Visita** se abre directamente la pantalla de la visita.
- Si al cliente **le falta el dato** (teléfono para llamar o WhatsApp, e-mail para el correo), la acción aparece atenuada y, al pulsarla, se avisa: **Elegir otro** vuelve a las acciones y **Continuar igualmente** crea la tarea en curso y abre su pantalla, sin abrir nada fuera.

Al **finalizar la tarea**, el cliente pasa a **Trabajados**: no se pregunta cómo ha terminado el trato, porque se cierra solo. Si la tarea no se finaliza el mismo día, al día siguiente se da por finalizada automáticamente, pero el cliente **no** pasa a Trabajados: sigue en **Recomendados** para volver a contactarlo.

[Volver al Índice](./index.md)
