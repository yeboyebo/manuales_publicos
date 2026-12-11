# Hacer una visita o tarea

---

Al pulsar una tarea (en Hoy, la Agenda, las tareas atrasadas, la ficha de un cliente o el detalle de un trato) se abre su pantalla. Desde ella se **inicia** la visita, se **completa** la tarea o se **edita**, y al terminar se pueden crear un presupuesto o un pedido y cerrar el trato.

Arriba aparecen siempre el **cliente**/**contacto**, el **tipo**, la **fecha** y la **hora** de la tarea y, si está en curso, desde qué hora.

## Tarea pendiente

![Tarea pendiente](./img/tarea_pendiente.png)

<!-- CAPTURA tarea_pendiente.png: una visita pendiente (ivanespinosa), con título, nota y los botones "Iniciar visita" y "Editar". -->

Se ven el título y la nota de la tarea, y estos botones:

| Botón               | Qué hace                                                                     |
| ------------------- | ---------------------------------------------------------------------------- |
| **Iniciar visita**  | Solo en las visitas. Ver [Iniciar una visita](#iniciar-una-visita).          |
| **Completar tarea** | En llamadas, emails y WhatsApp. Pasa directamente a [Finalizar](#finalizar). |
| **Editar**          | Ver [Editar la tarea](#editar-la-tarea).                                     |

## Editar la tarea

![Editar tarea](./img/tarea_editar.png)

<!-- CAPTURA tarea_editar.png: el formulario de edición de una tarea pendiente. -->

Mientras la tarea está pendiente (y, si es una visita, no se ha iniciado), **Editar** permite cambiar el **título**, el **tipo**, la **fecha** y la **hora**, el **motivo**, el **producto** y la **nota**. Es la forma de, por ejemplo, pasar una visita a otro día. Si el motivo de la tarea se ha desactivado después, sigue apareciendo con la indicación "(inactivo)" para no perderlo (ver [Motivos de tarea](./motivos.md#dar-de-baja-un-motivo)).

**Guardar cambios** guarda la tarea (y actualiza el evento en Google Calendar si el comercial lo tiene sincronizado). **Cancelar**, o el botón **Volver** de arriba, descarta los cambios.

Para editar una visita ya iniciada, primero hay que [anular el inicio](#anular-el-inicio).

## Iniciar una visita

**Iniciar visita** registra la **hora de inicio** y la **ubicación** del comercial en ese momento (si el navegador da permiso para usarla), y la visita pasa a **En curso**.

- Solo puede iniciar la visita el **comercial al que está asignada**; un supervisor que está viendo la agenda de otro agente no puede iniciarla por él.
- Cada comercial solo puede tener **una tarea en curso**, sea una visita o una tarea creada con **Contactar** desde una [campaña](./campanias.md#contactar-a-un-cliente). Si intenta iniciar otra, se le avisa de cuál tiene sin finalizar.
- Si una tarea iniciada no se finaliza el mismo día, se da por finalizada automáticamente al día siguiente. Si es una tarea de una campaña comercial, ese cierre automático **no** pasa al cliente a **Trabajados**: sigue en Recomendados para volver a contactarlo.

Las tareas creadas con **Contactar** desde una campaña (llamada, email, WhatsApp o visita) no se inician aquí: se crean ya **en curso**.

## Visita en curso

![Visita en curso](./img/tarea_en_curso.png)

<!-- CAPTURA tarea_en_curso.png: una visita en curso, con el mapa de la ubicación de inicio, el interlocutor y la nota. -->

Mientras la visita está en curso se ve:

- un **mapa** con la ubicación registrada al iniciarla;
- **Interlocutor**: la persona con la que se ha hablado, a elegir entre los contactos del cliente (opcional);
- **Nota**: lo que se quiera anotar de la visita, escrita o **dictada** con el micrófono (hasta 1.000 caracteres).

El interlocutor y la nota se guardan al finalizar la visita.

Una llamada, un email o un WhatsApp en curso (creados con **Contactar** desde una campaña) se ven igual, con **Finalizar** para completarlos.

### Anular el inicio

**Anular inicio** (con confirmación) devuelve la visita a pendiente, como si no se hubiera iniciado; sirve cuando se ha iniciado por error. Se borran la hora y la ubicación de inicio, y la nota y el interlocutor que no se hubieran guardado.

## Finalizar

![Finalizar visita](./img/tarea_finalizar.png)

<!-- CAPTURA tarea_finalizar.png: la pantalla "Finalizar visita" con hora de fin, interlocutor, nota, siguiente paso y "Generar siguiente tarea". -->

**Finalizar** (en una visita en curso) o **Completar tarea** (en el resto) abre el cierre de la tarea:

| Campo                       | Qué es                                                                                                                                        |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| **Hora de fin**             | Obligatoria. Por defecto, la hora actual.                                                                                                     |
| **Interlocutor** y **Nota** | Como en la visita en curso.                                                                                                                   |
| **Siguiente paso**          | Solo si la tarea tiene trato: **Ninguno**, **Enviar presupuesto** o **Crear pedido**.                                                         |
| **¿El cliente está interesado?** | Solo en la tarea de una [campaña comercial](./campanias.md#resultado-de-cada-cliente) creada con **Contactar**: **Interesado** o **No interesado**. Obligatorio, salvo si el siguiente paso es Enviar presupuesto o Crear pedido. |
| **Generar siguiente tarea** | Al terminar, abre una nueva tarea para el mismo cliente (y el mismo trato si sigue abierto). En un trato sin cliente, la nueva tarea es del mismo trato, siempre que siga abierto. No aparece si el siguiente paso es Crear pedido. |

**Guardar y cerrar** completa la tarea y registra la ubicación de fin. **Volver** regresa a la visita en curso sin completarla.

### Presupuesto o pedido

Si se ha elegido **Enviar presupuesto** o **Crear pedido**, se abre una ventana para crearlo:

- **Cliente**: solo si el trato no tiene cliente. En un presupuesto se puede marcar como **cliente no registrado** e indicar su nombre y, opcionalmente, su dirección.
- **Dirección de envío**: si el cliente tiene varias; si solo tiene una, ya viene elegida.
- **Origen de salida**: solo si la dirección de envío es de Canarias.
- **Evento**: obligatorio; por defecto, **venta regular**.

Si el trato ya tenía ese presupuesto o pedido, no se vuelve a crear. **Cancelar** cierra la ventana sin crear el documento (la tarea ya está completada).

Si el ERP no acepta el documento, no se crea y la ventana sigue abierta con el aviso **"No se ha podido crear el pedido"** (o el presupuesto) y el motivo que da el ERP; por ejemplo, en un cliente de la UE, si su NIF no está validado en el servicio europeo **VIES** de acuerdo con su régimen de IVA, o si no se ha podido consultar VIES. Se puede corregir lo que indique (en el ERP) y volver a intentarlo, o **Cancelar**.

Crear el pedido **gana el trato**.

### Cerrar el trato

![Cerrar el trato](./img/tarea_cerrar_trato.png)

<!-- CAPTURA tarea_cerrar_trato.png: la pregunta "Era la última tarea pendiente del trato… ¿Cómo ha terminado?" con los botones. -->

Si la tarea era la **última pendiente** de un trato abierto, se pregunta **cómo ha terminado el trato** (salvo en las tareas de una campaña comercial: su trato se cierra solo al completar la tarea a mano, según lo indicado en **¿El cliente está interesado?**, y el cliente pasa a **Trabajados** de la campaña):

- **Perdido**: hay que elegir la **causa de la pérdida** y pulsar **Marcar perdido**.
- **Ganado**, **Aprobar presupuesto** o **Crear pedido**: el botón depende del tipo de trato, con las mismas reglas que en el detalle del trato:
  - si el tipo de trato no exige pedido, es una tarea única o el trato ya tiene pedido, el botón es **Ganado**;
  - si exige pedido y el trato tiene presupuesto (sin pedido), **Aprobar presupuesto** (lo convierte en pedido y gana el trato; un presupuesto sin líneas no se puede aprobar);
  - si exige pedido y no hay presupuesto ni pedido, **Crear pedido** (abre la ventana del pedido);
  - en los tratos de **farma**, ganar lleva al detalle del trato para completar los datos de la licencia.
- **Dejar el trato abierto**: no cambia el trato.

## Al terminar

Cuando todo termina, la aplicación lleva a:

1. una **nueva tarea** para el mismo cliente, si se marcó **Generar siguiente tarea**;
2. si no, el **presupuesto o pedido** recién creado;
3. si no, la **Agenda**.

Si se abre una tarea ya completada, se indica "Esta tarea ya está completada".

[Volver al Índice](./index.md)
