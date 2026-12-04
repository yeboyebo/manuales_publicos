# Plan: ampliación de producción — máquinas, turnos y panel de ocupación

Fecha: 2026-12-04 · Estado: análisis y diseño propuesto, pendiente de decisiones (ver final)

## Pregunta inicial

> Ampliar el módulo de producción para registrar tipos de máquina asociados a tipos de tarea, máquinas y su
> capacidad, horarios y turnos de trabajadores, de forma que haya un panel de planificación de ocupación de
> máquinas en función de las órdenes de producción y los productos a producir. Base: legacy `principal3` +
> `produccion4`, contexto `comandos/produccion` de Olula y la Excel de un cliente (`Planificació.Producció.xlsx`,
> en catalán). Tiene que ser genérico.

## Respuesta corta

Olula ya tiene casi todo el andamiaje: la máquina existe (es el **centro de coste**), los tiempos por
operación y artículo existen (`pr_costestarea`: preparación + tiempo por unidad), hay calendario laboral y
las columnas de planificación de `pr_tareas` (`fechainicioprev`, `fechafinprev`, `codcentro`,
`tiempoprevisto`…) están en la BD. **Lo que falta es lo que convierte eso en un plan:**

1. Saber qué tipos de máquina hacen cada tipo de tarea (hoy solo se deduce de los tiempos).
2. Capacidad y disponibilidad por máquina (hoy el calendario es único para toda la planta).
3. Turnos con nombre, con franjas, asignables a máquinas y trabajadores (hoy un horario es "mañana + tarde").
4. Un motor que rellene las previsiones de `pr_tareas` (el FIFO de Eneboo está documentado, pero nada lo
   llama y Olula nunca escribe esos campos), comandos para moverlas a mano, y una consulta de ocupación.
5. El panel (Gantt por máquina + mapa de carga), que no existe ni en legacy ni en Olula.

La Excel del cliente cabe en este modelo si los tiempos de tarea se pueden expresar **por ciclo**
(un ciclo de prensa saca N piezas), que es como piensa cualquier planta con moldes, troqueles o lotes de horno.

---

## 1. Lo que hay hoy

### Legacy (principal3 + colaboracion/procesos + produccion3/4)

- `pr_tiposcentrocoste` → `pr_centroscoste`: familia de máquinas → máquina/puesto. Sin capacidad, coste,
  horario ni estado. El terminal de planta filtra tareas por el centro del PC.
- `pr_costestarea` (tipo de centro × `pr_tipostareapro` × artículo opcional): `costeinicial` y `costeunidad`,
  **en minutos** pese al nombre. Permite máquinas alternativas: varios tipos de centro por operación y varios
  centros por tipo.
- `pr_horarios` (jornada partida) y `pr_calendario` (un día por fila, global de empresa; festivos = día sin horas).
- Planificador FIFO en `flprodppa3.qs` (motor en memoria): carga las tareas de cada lote, monta precedencias
  con `pr_secuencias` y con los consumos entre lotes, y coloca cada tarea en el centro candidato que la
  termina antes, avanzando sobre el calendario. Escribe `fechainicioprev/fechafinprev/codcentro/tiempoprevisto`
  y genera un Gantt HTML. **En principal3 nadie lo llama** (solo el módulo antiguo `principal`). Sin
  prioridades ni fecha de entrega, calendario global y un desajuste de unidades (minutos vs segundos vs ms).
- `produccion4` no toca planificación: cambia `lotesstock` por `lotes`, movimientos por tramo y reservas.
- Trabajadores: solo fichaje por tarea (`pr_tareastrabajador`); ni turno, ni coste, ni vínculo con máquinas.

### Olula (`comandos/produccion`, `consultas/produccion`, frontend `packages/contextos/src/produccion`)

- Maestros CRUD migrados: sección, trabajador (con secciones), tipo de centro, centro, horario, calendario
  (`generar`, `cambiar_dia`), tipo de tarea, tiempo de tarea (`pr_costestarea`), tipo de proceso (tareas +
  secuencias), fabricación de artículo (ruta + componentes por tarea), config.
- Motor de procesos real: orden PTE → LANZADA → EN CURSO → TERMINADA; tareas OFF → PTE → EN CURSO ⇄ EN PAUSA
  → TERMINADA; tramos, consumos y producciones en `movistock`.
- `TareaProduccion` **no** lleva `codcentro` ni las previsiones (no están en `CAMPOS_TAREA`); se quedan a 0/vacío.
  `tiempo_pte_en_curso/terminada` del tipo de proceso no se usan.
- `informe_tareas` agrupa previsto/real por centro, pero el previsto siempre está vacío.
- Ninguna consulta de carga ni pantalla de planificación. `doc/migracion_eneboo/PRODUCCION.md` dejó el
  planificador fuera del alcance inicial (fase F10 de `principal3.md`).
- `rrhh` tiene registro de jornada (fichaje real) y empleados, pero **ni turnos ni vínculo con
  `pr_trabajadores`**.

## 2. Lo que enseña la Excel del cliente

Es una planta de **moldeo de goma por compresión con dos prensas (V47 y V58)**. Hojas:

| Hoja | Qué es | Concepto genérico |
|---|---|---|
| `Dades.REF` | Por referencia: máquinas válidas (`V47/V58`), **cavitats** (piezas por prensada), material (mezcla EPDM/NBR/CR…), gramos por pieza, **premsades/dia** | Ruta de un artículo: máquinas candidatas + rendimiento por ciclo + consumo de material (escandallo) |
| `Programacio.lineal` | Una fila por orden: comanda, cantidad → prensadas = cantidad/cavidades → días = prensadas/prensadas-día → kg de MP; máquina usada, inicio, fin, prioridad, estado, fecha de entrega | Orden de producción + su tarea planificada en una máquina |
| `Planificació Setmanal` | Vista lunes-viernes por máquina: referencia, material, cantidad, kg/día, inicio/fin y **diagnóstico de conflictos** (regla "1 orden/máquina/día") + necesidades de goma por día | **El panel de ocupación** que se quiere |
| `Magatzem MP`, `COMANDES MP` | Stock de mezcla, necesidad semanal desde la programación, kg a pedir, 12 semanas | Necesidades de material derivadas del plan → compras |
| `Producció rendibilitat` | Histórico semanal por máquina y día: prensadas reales, horas, PVP, coste MP, **coste máquina/hora (30–40 €)**, margen | Tiempos reales (ya existen vía tramos) + coste hora de máquina |
| `Forecast` | Simulación de un pedido anual: horas, días, coste y margen | Simulación "qué pasa si" sobre el plan |

Datos: 2 máquinas, ~41 referencias, ~15 materiales, ~70 órdenes. Unidades implícitas: jornada de 8 h,
~12–14 prensadas/hora, meses de 22 días.

Observaciones para hablar con el cliente:
- Los nombres de material no son homogéneos (`EPDM-70`, `EPDM-70 N`, `epdm-70`, `EP-80 N P`): en Olula serán
  artículos (componentes), no texto.
- Algunas referencias tienen gramos distintos según la máquina (nota "47 g a V58, 58 g a V47"): el rendimiento
  y el consumo pueden depender de la máquina concreta, no solo del tipo.
- En `Planificació Setmanal`, la tabla "Necessitats de goma" usa como criterio la columna B en vez de la A,
  así que el patrón `*0*` casa con todo y **todas las mezclas muestran 109,6 kg/día**. Su necesidad semanal
  actual es incorrecta.
- El molde (cavidades) es en realidad un **útil**: si hay un solo molde de una referencia, no puede estar en las
  dos prensas a la vez. La Excel no lo controla; lo dejamos como fase opcional.

## 3. Modelo propuesto (genérico)

Glosario: *màquina* → centro de coste (máquina); *premsada* → ciclo; *cavitats/figures* → unidades por ciclo;
*MP* → componente; *comanda* → pedido de cliente; *programat/FAB* → estado de la orden.

### 3.1 Tipo de máquina ↔ tipo de tarea (nuevo)

Tabla `pr_tipostareacentro` (`idtipotarea`, `codtipocentro`, `preferente`). Agregado: lista dentro de
`TipoCentroCoste` (`anadir_tipo_tarea`, `quitar_tipo_tarea`), que es quien "sabe hacer" algo.

- Responde "¿qué máquinas pueden hacer un *prensado*?" sin tener que dar de alta tiempos para cada artículo.
- `pr_costestarea` sigue siendo el detalle de tiempos (por tarea del proceso y artículo). Regla de
  candidatos del motor: centros cuyo tipo tiene fila en `pr_costestarea` para la tarea; si no hay ninguna, los
  de los tipos asociados al tipo de tarea, con el tiempo medio del tipo de tarea.

### 3.2 Máquina: capacidad y disponibilidad (ampliar `CentroCoste`)

Campos nuevos en `pr_centroscoste`:
- `activo` (bool), `idseccion` (opcional: dónde está).
- `capacidad` (entero, defecto 1): tareas simultáneas. 1 = una prensa; >1 = un horno o una línea con N puestos.
- `eficiencia` (% , defecto 100): el tiempo teórico se divide por ella.
- `costehora` (€/h, opcional): para el coste previsto y la rentabilidad (la Excel usa 30 y 40 €/h).
- `operarios` (decimal, defecto 0): operarios necesarios mientras trabaja (0 = desatendida). Solo para la
  comprobación de personal (3.4), no condiciona el plan en la primera versión.
- `codturno` (opcional): patrón de turnos de la máquina (3.3). Sin turno, usa el calendario general.

Tabla nueva `pr_indisponibilidadescentro` (`codcentro`, `desde`, `hasta`, `motivo`): mantenimiento, averías,
cambios de molde largos. Resta capacidad en esas franjas.

### 3.3 Turnos y calendario (generalizar `Horario`)

Hoy un horario es una jornada con dos tramos. Para turnos (mañana/tarde/noche, fines de semana, rotaciones)
hace falta:

- `pr_turnos` (`codturno`, `descripcion`) con `pr_franjasturno` (`codturno`, `diasemana`, `horainicio`,
  `horafin`; una franja puede cruzar medianoche). Un turno es un patrón semanal.
- `pr_calendario` sigue siendo **el calendario de la planta** (días laborables y festivos). La capacidad de una
  máquina un día = franjas de su turno ese día de la semana, solo si el día es laborable en el calendario, menos
  indisponibilidades. Así no se duplican festivos por máquina.
- Los `pr_horarios` actuales se conservan (el calendario y el terminal los usan). Se puede crear un turno
  equivalente a cada horario para no obligar a nadie a migrar.

### 3.4 Trabajadores y turnos

- `pr_turnostrabajador` (`idtrabajador`, `codturno`, `desde`, `hasta`): qué turno hace cada trabajador en cada
  periodo (cubre las rotaciones semanales).
- `pr_ausenciastrabajador` (`idtrabajador`, `desde`, `hasta`, `motivo`) — o, mejor, leerlas de rrhh si llega a
  modelarlas (hoy no lo hace). Nunca importando rrhh: por repo propio o por eventos (`doc/contextos.md`).
- Opcional: `pr_centrostrabajador` (qué máquinas sabe manejar).
- Uso: la consulta de ocupación compara, por turno y día, **operarios necesarios** (suma de `operarios` de las
  máquinas con tareas planificadas) con **operarios disponibles**, y avisa. Planificar con el personal como
  restricción dura se deja para más adelante.

### 3.5 Rendimiento por ciclo (ampliar `pr_costestarea`)

Columnas opcionales: `unidadesciclo` (cavidades) y `tiempociclo` (min). Si están informadas, la duración es
`costeinicial + ceil(cantidad / unidadesciclo) × tiempociclo`; si no, `costeinicial + costeunidad × cantidad`
como hasta ahora. Y `codcentro` opcional para el tiempo de una máquina concreta (prioridad: centro > tipo de
centro; artículo > genérico).

En la Excel: A20325 → 80 cavidades, 90 prensadas/día de 8 h ⇒ `tiempociclo` ≈ 5,3 min.

### 3.6 Orden y tarea planificadas

- `OrdenProduccion`: añadir `prioridad` (entero). `fecha_entrega` ya existe.
- `TareaProduccion`: incorporar al agregado y a `CAMPOS_TAREA` `centro_id`, `inicio_previsto`,
  `fin_previsto`, `tiempo_previsto` (las columnas ya existen) y una columna nueva `fijada` (bool: el motor no la
  mueve). Unidades: minutos en el dominio; las columnas legacy en su formato.
- Al lanzar la orden, rellenar `tiempo_previsto` de cada tarea con la mejor estimación (así el informe de
  tareas empieza a tener "previsto" aunque no se planifique).

### 3.7 Motor de planificación

Módulo nuevo `comandos/produccion/planificacion/` con una función de dominio **pura** (entrada: tareas,
precedencias, centros con su capacidad por franja, tiempos; salida: asignaciones), probada en memoria con
escenarios.

Algoritmo (evolución del FIFO legacy, sin sus fallos):
1. Tareas a planificar: las de órdenes LANZADAS / EN CURSO en estado OFF o PTE, no fijadas, en el horizonte.
   Las EN CURSO y las fijadas ocupan su hueco y no se mueven.
2. Orden de colocación: `prioridad` de la orden, después `fecha_entrega`, después fecha de la orden (FIFO
   como desempate). Configurable más adelante (plugin) si un cliente necesita otra regla.
3. Cada tarea, cuando sus predecesoras (`pr_secuencias`) estén colocadas: para cada centro candidato (3.1),
   calcular la duración (3.5 / eficiencia) y el primer hueco donde quepa a partir del fin de predecesoras,
   **respetando capacidad finita** (huecos, no solo "fecha libre" al final de la cola), saltando franjas sin
   turno, festivos e indisponibilidades. Elegir el que acaba antes (desempate: tipo `preferente`).
4. Resultado: centro, inicio y fin previstos por tarea, más **avisos**: sin centro candidato, sin tiempo, fin
   posterior a la fecha de entrega, horizonte excedido.

Comandos (regla `produccion.planificacion`):
- `produccion.planificacion.planificar` (órdenes concretas o todo el horizonte) → evento
  `produccion.planificacion.calculada` con las tareas cambiadas.
- `produccion.tarea.planificar` (asignación manual: centro y/o inicio; la deja fijada) y
  `produccion.tarea.liberar` (quita la fijación). Es lo que dispara arrastrar en el panel.
- Replanificación automática: **no** en la primera versión; el panel muestra "plan desactualizado" cuando
  hay eventos posteriores (`orden.lanzada`, `tarea.terminada`, cambios de calendario o máquina).

### 3.8 Consultas

`consultas/produccion/planificacion/`:
- `ocupacion(desde, hasta, centros?, granularidad=dia|semana)`: por centro y periodo, minutos disponibles,
  minutos planificados, % ocupación, minutos sin planificar de tareas pendientes (carga "en cola").
- `gantt(desde, hasta, centros?)`: tareas planificadas con orden, artículo, cantidad, estado, prioridad,
  fecha de entrega, fijada, y las franjas no disponibles de cada centro.
- `conflictos(desde, hasta)`: solapes (más tareas que capacidad), retrasos sobre la fecha de entrega,
  tareas sin centro, falta de operarios por turno.
- Fase posterior: `necesidades_material(desde, hasta, granularidad)`: consumos de componentes según la fecha
  prevista de la tarea que los consume (`articuloscomp.idtipotareapro`) frente a stock y pendiente de recibir.
  Es la hoja `Magatzem MP` y alimenta el plugin de previsión de compras (`PLAN_prevision_compras.md`).

### 3.9 Frontend (quimera, `contextos/src/produccion`)

- Maestros: pestañas nuevas en tipo de centro (tipos de tarea), centro (capacidad, turno, coste,
  indisponibilidades), turnos (franjas), trabajador (turnos por periodo); campos de ciclo en tiempos de tarea;
  prioridad en la orden.
- **Panel de planificación**:
  - Gantt: filas = máquinas, columnas = días/horas, barras = tareas (color por estado u orden, borde rojo si
    retrasa la entrega), zonas grises = sin turno/indisponible. Arrastrar → `produccion.tarea.planificar`.
  - Mapa de ocupación: máquina × día/semana con % de carga (la vista semanal de la Excel, generalizada).
  - Lista lateral de tareas sin planificar y de conflictos; botón "Planificar".
- Componente Gantt: valorar uno genérico en `@olula/componentes` (puede servir a proyectos/CRM).

## 4. Fases

| Fase | Contenido | Valor que entrega |
|---|---|---|
| **F0** | Previsiones en `TareaProduccion`/`CAMPOS_TAREA`; `tiempo_previsto` al lanzar; normalizar unidades a minutos | El informe de tareas muestra previsto vs real |
| **F1** | Tipo de centro ↔ tipo de tarea; ampliar centro (activo, capacidad, eficiencia, coste hora, operarios); prioridad en orden; ciclo en tiempos | Maestros completos para planificar |
| **F2** | Turnos con franjas, turno de máquina, indisponibilidades; capacidad diaria por máquina | Saber cuánto puede trabajar cada máquina |
| **F3** | Motor (dominio puro + escenarios), `planificar`, `tarea.planificar`/`liberar` | Plan automático y ajuste manual |
| **F4** | Consultas `ocupacion`, `gantt`, `conflictos` + panel en quimera | El panel pedido |
| **F5** | Turnos de trabajador, ausencias, comprobación de operarios | Avisos de personal |
| **F6** (opcional) | Necesidades de material por semana; utillajes/moldes como recurso secundario; rentabilidad con coste hora; simulación | Lo que la Excel hace además |

Cada fase sigue las plantillas (`doc/plantilla/`, `_plantilla/modulo/`), migraciones idempotentes en
`migraciones/produccion/000N.*.sql`, dependencias de test en `apps/olula/test/_dependencias/produccion/`.

## 5. Migración de los datos del cliente

- Máquinas: tipo de centro "Prensa"; centros V47 y V58 (capacidad 1, coste hora 30/40, turno de 8 h L-V).
- Tipo de tarea "Prensado"; tipo de proceso "Moldeo" con una tarea; los artículos de `Dades.REF` con esa ruta.
- Tiempos (`pr_costestarea`): uno por referencia, con `unidadesciclo` = cavidades y `tiempociclo` =
  480 / prensadas-día; por máquina cuando difiera.
- Mezclas como artículos componentes; consumo por pieza = gramos/1000 kg en `articuloscomp`, asignado a la
  tarea de prensado.
- Órdenes pendientes de `Programacio.lineal` (las sin terminar) → órdenes con fecha de entrega, prioridad y,
  si ya tienen máquina e inicio, tarea fijada. El histórico de `Producció rendibilitat` no se migra.

## 6. Decisiones pendientes

1. **Granularidad del plan.** El motor propuesto es continuo (minutos). La Excel trabaja por días con la regla
   "1 orden/máquina/día". ¿Basta con el continuo (y un tiempo de preparación por cambio) o hace falta un modo
   "por días enteros"?
2. **Personal: aviso o restricción.** Propuesta: aviso (F5). ¿Algún cliente necesita que el plan no ponga a
   trabajar una máquina sin operario disponible?
3. **Turnos de trabajadores en producción o en rrhh.** Propuesta: en producción (`pr_trabajadores` no está
   ligado a empleados de rrhh). ¿Queremos ligar trabajador ↔ empleado ya y llevar los turnos a rrhh?
4. **Replanificación**: manual con aviso de "plan desactualizado" (propuesta) o automática por eventos.
5. **Moldes/utillajes** como recurso: ¿entra en el alcance de este cliente o se queda en F6?
6. **Necesidades de material**: ¿se integra con el plugin de previsión de compras o va como consulta propia?
7. **¿Plugin o parte del contexto?** Propuesta: módulos nuevos del contexto `produccion` (los maestros son
   inocuos para quien no los use) y dejar el criterio de orden del motor como único punto intercambiable.
