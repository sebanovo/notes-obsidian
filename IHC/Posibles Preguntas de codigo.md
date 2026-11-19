# Preguntas de código — solo cambios posteriores al fork

**Proyecto:** UniBudget — Presupuesto Estudiantil  
**Base usada para separar lo original del fork:** `94d8254`  
**Rango analizado:** `94d8254..HEAD`  
**Último commit de referencia:** `58da013`

> El repo original fue hecho por otras personas. Todo lo que aparece aquí pertenece a archivos tocados o creados después del fork (`git diff 94d8254..HEAD`).  
> Si el docente toma una línea exacta, lo primero es identificar la función que la contiene; las líneas pueden moverse si se edita el archivo.  
> Los bloques de código muestran solo el nombre y los parámetros con el cuerpo vacío `{}`; no contienen la implementación.

---

## 1. Cómo responder si te dan archivo:línea

Usa siempre esta estructura de 20–30 segundos:

1. **Ubico la función:** “Esa línea está dentro de `nombreFuncion`, en `archivo.dart/js`.”
2. **Digo qué recibe:** parámetros, estado de la pantalla o `req/res`.
3. **Digo qué hace:** validar, transformar, consultar, guardar, mostrar.
4. **Digo qué devuelve o qué efecto tiene:** JSON, `setState`, navegación, fila en la base, SnackBar.
5. **Digo por qué está ahí:** regla de negocio, UX, seguridad o prueba.

Frase comodín si no recuerdas la línea exacta:

> “Esa línea pertenece al bloque que [valida / calcula / persiste / muestra] dentro de `X`. El flujo completo es: entra `A`, se hace `B`, y termina en `C`.”

No empieces leyendo código línea por línea. Primero di el nombre de la función y su responsabilidad.

---

## 2. Las preguntas más probables (prioridad alta)

| Archivo:línea aproximada | Función / bloque | Respuesta corta |
|---|---|---|
| `servidor/servidor.js:114` | `exigirSesion` | Middleware que lee el token Bearer, busca la sesión vigente en la base, adjunta `req.usuario` y corta con 401 si no hay sesión. |
| `servidor/servidor.js:199` | `POST /login` | Busca el usuario, compara la contraseña con bcrypt, crea un token aleatorio de 32 bytes con expiración de 7 días y lo devuelve. |
| `servidor/servidor.js:421` | `POST /movimientos` | Valida datos, controla el límite si es gasto, guarda movimiento + evento en una transacción y, si es recurrente, crea también la siguiente ocurrencia. |
| `servidor/servidor.js:547` | `POST /movimientos/:id/pagar` | Cambia de pendiente a pagado con un `updateMany` atómico; si es recurrente, genera la siguiente ocurrencia y registra el evento. |
| `servidor/servidor.js:623` | `PUT /movimientos/:id` | Edita concepto, monto, fecha y categoría; no cambia el tipo; impide cambiar el monto de un movimiento pagado mediante el `WHERE` del `updateMany`. |
| `servidor/servidor.js:749` | `controlarLimite` | Calcula el mes, lee el límite y lo ya gastado, y llama a la regla `puedeRegistrarGasto` antes de guardar un gasto. |
| `servidor/servidor.js:959` | `POST /metas/:id/asignar` | En una transacción valida que haya saldo disponible, incrementa lo reservado y crea el movimiento de asignación. |
| `servidor/servidor.js:1052` | `POST /metas/:id/transferir` | En una transacción descuenta del origen, incrementa el destino y crea dos registros de historial, salida y entrada. |
| `lib/pantallas/pantalla_nuevo_movimiento.dart:348` | `_verificarExcesoCategoria` | Compara el gasto nuevo contra el presupuesto de su categoría; si se pasa, devuelve el exceso para mostrar el aviso. |
| `lib/pantallas/pantalla_nuevo_movimiento.dart:504` | `_guardar` | Valida campos, muestra el aviso de límite, crea o edita el movimiento y maneja 422, sesión expirada y errores. |
| `lib/pantallas/pantalla_movimientos.dart:83` | `_cargarMovimientos` | Carga lista, límite, presupuestos por categoría y resumen de metas; ignora respuestas viejas y registra búsquedas sin resultados. |
| `lib/pantallas/pantalla_movimientos.dart:640` | `_totalesDe` | Suma ingresos y gastos de la lista visible según el chip activo (todos, pendientes, pagados o recurrentes). |
| `lib/pantallas/pantalla_movimientos.dart:730` | `_elementosLista` | Decide si muestra carga, estado vacío o la lista agrupada por Vencidos, Hoy, Próximos y Anteriores. |
| `lib/pantallas/pantalla_limite.dart:99` | `_editarPresupuesto` | Abre el diálogo de una categoría, guarda el nuevo presupuesto y recarga los datos. |
| `lib/pantallas/pantalla_detalle_meta.dart:78` | `_pedirMonto` | Muestra un diálogo para pedir un monto, valida que sea mayor a 0 y devuelve el `double` o `null`. |
| `lib/servicios/servicio_acceso.dart:21` | `llamar` | Construye la petición HTTP, elige GET/POST/PUT/DELETE, agrega token y convierte una caída de red en `ErrorAcceso`. |
| `lib/servicios/servicio_movimientos.dart:17` | `_pedir` | Exige token, hace la llamada autenticada y convierte un 401 en `SesionExpirada`. |
| `lib/servicios/analitica.dart:13` | `AnaliticaServicio.track` | Guarda eventos localmente en `SharedPreferences`; nunca interrumpe el flujo principal si falla. |
| `lib/configuracion/tema/app_tokens.dart:10` | `AppColors` | Define los colores semánticos oficiales del sistema de diseño; las pantallas no usan colores sueltos. |
| `lib/widgets/app_button.dart:9` | `AppButton` | Componente reutilizable con variantes primary/secondary, tamaños, iconos, estado de carga y área táctil mínima. |

---

## 3. Preguntas detalladas del backend

### 3.1. `servidor/servidor.js`

#### `fechaATexto` / `textoAFecha` — líneas 44 y 48

```js
function fechaATexto(fecha) {}
```

```js
function textoAFecha(texto) {}
```


**Qué preguntan:** “¿Por qué conviertes las fechas así?”

**Respuesta:**  
`fechaATexto` convierte un `Date` de la base a `AAAA-MM-DD` usando `toISOString().slice(0, 10)`. `textoAFecha` hace lo contrario: toma un texto `AAAA-MM-DD` y crea un `Date` a medianoche UTC. Se hace así para que una fecha de calendario no se corra un día por la zona horaria. No se usa la hora local para las fechas de movimientos; se fija UTC.

**Línea clave:** `new Date(`${texto}T00:00:00.000Z`)`.

---

#### `formatearMovimiento` — línea 52

```js
function formatearMovimiento(movimiento) {}
```


**Qué preguntan:** “¿Qué hace esta función?”

**Respuesta:**  
Transforma la fila cruda de Prisma en el JSON que consume Flutter. Convierte `monto` a número, `fecha` a texto, y agrega `recurrente` y `frecuencia` a partir de la relación con `Recurrencia`. No expone la fila completa de la base.

---

#### `formatearMeta` — línea 66

```js
function formatearMeta(meta) {}
```


**Respuesta:**  
Convierte una meta de Prisma al JSON de la app. Calcula `progreso` como `montoReservado / montoObjetivo`, limitado a 1 con `Math.min`. Si el objetivo es 0, devuelve progreso 0 para evitar división por cero.

---

#### `calcularResumenMetas` — línea 89

```js
function calcularResumenMetas(usuarioId, cliente = prisma) {}
```


**Qué hace:**  
Suma ingresos, suma gastos y suma lo reservado en metas del usuario. Luego llama a `calcularSaldos` para obtener:

- `total = ingresos - gastos`
- `reservado`
- `disponible = total - reservado`

**Por qué:**  
El saldo disponible no es simplemente “ingresos menos gastos”, porque parte de ese dinero ya está comprometido en metas. El resumen se usa en la pantalla de metas y en la tarjeta de movimientos.

---

#### `exigirSesion` — línea 114

```js
function exigirSesion(req, res, next) {}
```


**Qué preguntan:** “¿Cómo proteges las rutas?”

**Respuesta:**  
Es un middleware. Lee `Authorization`, quita el prefijo `Bearer `, busca una sesión cuyo token coincida y que no esté expirada (`expiraEn > ahora`). Si no hay token o no hay sesión, responde 401. Si existe, adjunta el usuario a `req.usuario`, el token a `req.token` y llama a `next()`.

**Detalle:** no es JWT; es un token opaco aleatorio guardado en la tabla `sesiones`. La ventaja es poder revocarlo borrando la fila.

---

#### `POST /registro` — línea 167

```js
app.post('/registro', async (req, res) => {})
```


**Flujo:**

1. Exige nombre, correo y contraseña.
2. Valida formato del correo.
3. Exige mínimo 6 caracteres.
4. Hashea con bcrypt (10 rondas).
5. Guarda el correo en minúsculas.
6. Si Prisma devuelve `P2002`, responde 409 “correo ya registrado”.

**Si preguntan por bcrypt:** no se guarda la contraseña; se guarda el hash. En login se compara con `bcrypt.compare`.

---

#### `POST /login` — línea 199

```js
app.post('/login', async (req, res) => {})
```


**Qué hace:**  
Busca el usuario por correo en minúsculas. Si no existe o `bcrypt.compare` falla, responde 401 con el mismo mensaje para no revelar si el correo existe. Si coincide, genera `crypto.randomBytes(32).toString('hex')`, crea una sesión que expira en 7 días y devuelve `{ token, nombre }`.

**Posible pregunta:** “¿Por qué no usas JWT?”  
Porque el token en base de datos permite invalidar sesiones de inmediato; no se necesita una clave secreta ni manejar expiración en el cliente. Para este alcance es más simple y revocable.

---

#### `DELETE /cuenta` — línea 234

```js
app.delete('/cuenta', async (req, res) => {})
```


**Qué hace:**  
Pide la contraseña, busca al usuario, la compara con bcrypt y, si es correcta, borra el usuario. Las relaciones tienen `onDelete: Cascade`, así que se eliminan sesiones, movimientos, metas, presupuestos, eventos, etc.

**Punto de seguridad:** no basta con estar autenticado; se pide la contraseña otra vez para una acción irreversible.

---

#### `GET /cuenta/exportar` — línea 252

```js
app.get('/cuenta/exportar', async (req, res) => {})
```


**Qué hace:**  
Arma un JSON con el usuario, movimientos, metas con sus movimientos, presupuestos por categoría y límites mensuales. Usa `Promise.all` para hacer las consultas en paralelo. Convierte `Decimal` a `Number` y fechas a texto para que el JSON sea limpio.

**Por qué:** es la parte de “salida honesta”: la persona puede llevarse sus datos antes de borrar la cuenta.

---

#### `POST /recuperar` — línea 335

```js
app.post('/recuperar', async (req, res) => {})
```


**Qué hace:**  
Verifica que el correo exista, genera un código de 6 dígitos, lo guarda con expiración de 15 minutos y lo devuelve en la respuesta. No se envía un correo real: el código se muestra en la app para el prototipo.

**Posible crítica:** en producción habría que enviar el código por correo y no devolverlo en el JSON. Es una decisión de alcance del prototipo.

---

#### `POST /cambiar-contrasena` — línea 358

```js
app.post('/cambiar-contrasena', async (req, res) => {})
```


**Qué hace:**  
Valida la nueva contraseña, busca una recuperación no usada, que no haya expirado y que pertenezca al correo. Hashea la nueva contraseña y, en una transacción, actualiza el usuario, marca el código como usado y borra todas las sesiones de ese usuario.

**Por qué la transacción:** si falla una parte, no queda un código usado con contraseña vieja o una contraseña nueva con sesiones viejas.

---

#### `registrarEvento` — línea 396

```js
function registrarEvento(tx, { usuarioId, tipo, movimientoId = null, monto = null, descripcion = null }) {}
```


**Qué hace:**  
Inserta un evento de historial dentro de la misma transacción que la acción principal. Recibe el cliente `tx` para no abrir otra transacción. Guarda tipo, movimiento, monto y descripción.

**Por qué:** el historial debe ser consistente con la acción. Si se guarda el movimiento pero falla el evento, el historial miente.

---

#### `GET /movimientos` — línea 403

```js
app.get('/movimientos', async (req, res) => {})
```


**Flujo:**  
Lee filtros de la query con `leerFiltros`, consulta todos los movimientos del usuario, los formatea, los filtra con `filtrarMovimientos` y calcula totales con `calcularTotales`. Los totales salen de la misma lista filtrada que se devuelve.

**Si preguntan por el orden:** `orderBy: [{ fecha: 'desc' }, { id: 'desc' }]`.

---

#### `POST /movimientos` — línea 421

```js
app.post('/movimientos', async (req, res) => {})
```


**Es una de las funciones más probables.**

**Validaciones:**

- concepto y fecha obligatorios;
- monto mayor a 0 y menor a 1e10;
- fecha con regex `AAAA-MM-DD`;
- tipo dentro de `TIPOS`;
- categoría dentro de `CATEGORIAS`;
- solo gastos pueden ser recurrentes;
- si es recurrente, frecuencia válida.

**Límite:**  
Si es gasto, llama a `controlarLimite`. Si no pasa, responde 422 con el mensaje; el frontend usa ese 422 para mostrar el bloqueo con “Cambiar monto” y “Subir límite”.

**Transacción:**  
Dentro de `prisma.$transaction`:

- Si no es recurrente: crea el movimiento y el evento (`gasto_registrado` o `ingreso_registrado`).
- Si es recurrente: crea la `Recurrencia`, el movimiento actual, el siguiente movimiento y el evento.

**Pregunta trampa:** “¿Por qué crea dos movimientos si es recurrente?”  
Porque el actual ya existe y el siguiente queda agendado. La recurrencia guarda la fecha de la próxima ocurrencia y el movimiento siguiente se crea para que la lista lo muestre.

---

#### `POST /movimientos/:id/pagar` — línea 547

```js
app.post('/movimientos/:id/pagar', async (req, res) => {})
```


**Qué hace:**

1. Valida que el id sea entero.
2. En una transacción hace `updateMany` con `where: { id, usuarioId, estado: 'pendiente' }`.
3. Si `count === 0`, no actualiza nada.
4. Si actualizó, busca el movimiento, registra el evento y, si es recurrente activo, genera la siguiente ocurrencia y actualiza `proximaFecha`.
5. Si no encontró el movimiento, 404; si ya estaba pagado, 409.

**Por qué `updateMany`:** permite que la condición “pendiente” viva en el `WHERE`. Si dos peticiones llegan a la vez, solo una actualiza. Es una protección atómica sin bloquear manualmente.

**Recurrencia:** usa `findFirst` para ver si ya existe un movimiento en la fecha siguiente y no duplicarlo; el esquema además tiene `@@unique([recurrenciaId, fecha])`.

---

#### `PUT /movimientos/:id` — línea 623

```js
app.put('/movimientos/:id', async (req, res) => {})
```


**Qué hace:**  
Valida datos, busca el movimiento por id y usuario, controla el límite si es gasto (excluyendo el propio movimiento) y actualiza con `updateMany`.

**La parte más importante:**

```js
where: {
  id,
  usuarioId,
  OR: [{ estado: 'pendiente' }, { monto: montoDecimal }],
}
```

Eso significa: actualiza si está pendiente, o si está pagado pero el monto es exactamente el mismo. Si el movimiento está pagado y se intenta cambiar el monto, no actualiza y responde 409.

**Por qué el tipo no se cambia:** el tipo es una decisión contable; permitir cambiarlo podría alterar límites e historial. El formulario deshabilita el selector de tipo en edición.

---

#### `DELETE /movimientos/:id` — línea 695

```js
app.delete('/movimientos/:id', async (req, res) => {})
```


**Qué hace:**  
Borra con `deleteMany` filtrando por id y usuario. Si no borró nada, responde 404. No borra movimientos de otro usuario.

**Por qué `deleteMany`:** el filtro de propiedad va en el `WHERE`; si el id existe pero es de otro usuario, no lo toca.

---

#### `primerDiaDelMes` — línea 712

```js
function primerDiaDelMes(mes) {}
```


**Qué hace:**  
Convierte `AAAA-MM` a `AAAA-MM-01`. Si no viene mes, usa el mes actual. Si el formato no es válido, devuelve `null`. El servidor usa la fecha con día 1 para guardar límites y presupuestos mensuales.

**Pregunta:** “¿Por qué no guardar solo el string?”  
Porque Prisma/Postgres usan `DATE`; guardar el día 1 da un valor estable y permite comparar rangos.

---

#### `leerLimite` — línea 722

```js
function leerLimite(usuarioId, mes) {}
```


**Qué hace:**  
Busca el límite mensual por la clave compuesta `usuarioId_mes`. Devuelve `null` si no existe y `Number` si existe.

---

#### `gastadoDelMes` — línea 730

```js
function gastadoDelMes(usuarioId, mes, idExcluido = 0) {}
```


**Qué hace:**  
Suma solo movimientos de tipo `gasto` del usuario en el rango `[primer día del mes, primer día del mes siguiente)`. Excluye opcionalmente un movimiento (`idExcluido`) para editar sin contar dos veces el monto anterior.

**Detalle:** un ingreso no cuenta para el límite. Ese es un requisito del producto.

---

#### `controlarLimite` — línea 749

```js
function controlarLimite(usuarioId, fecha, montoNuevo, idExcluido = 0) {}
```


**Qué hace:**

1. Toma el mes de la fecha (`fecha.slice(0, 8) + '01'`).
2. Lee el límite.
3. Suma lo gastado, excluyendo el movimiento editado si aplica.
4. Llama a `puedeRegistrarGasto({ limite, gastado, montoNuevo })`.

Devuelve `{ ok, error }`. Si no hay límite, la regla permite; si hay límite y el nuevo total lo supera, devuelve error.

---

#### `GET /limite` — línea 756

```js
app.get('/limite', async (req, res) => {})
```


**Qué hace:**  
Valida el mes, lee el límite y lo gastado, y responde `{ mes, limite, gastado, restante }` usando `calcularResumen`. Si no hay límite, `limite` y `restante` son `null`.

---

#### `PUT /limite` — línea 767

```js
app.put('/limite', async (req, res) => {})
```


**Qué hace:**  
Valida el mes y el monto; verifica que el nuevo límite no sea menor a lo ya gastado; hace `upsert` del límite y registra el evento `limite_definido` en la misma transacción. Devuelve el resumen.

**Pregunta:** “¿Por qué `upsert`?”  
Porque el límite es uno por usuario y mes: si existe se actualiza, si no se crea. La clave única `usuarioId_mes` lo garantiza.

---

#### `PUT /presupuestos-categoria` — línea 813

```js
app.put('/presupuestos-categoria', async (req, res) => {})
```


**Qué hace:**  
Valida mes, categoría y monto. Hace `upsert` con la clave `usuarioId_mes_categoria`. No registra evento de historial; el historial de límites es del límite general, no de cada categoría.

---

#### `GET /presupuestos-categoria` — línea 866

```js
app.get('/presupuestos-categoria', async (req, res) => {})
```


**Qué hace:**  
Trae los presupuestos del mes y agrupa los gastos por categoría con Prisma `groupBy`. Luego construye una fila por cada categoría del catálogo, tenga o no presupuesto, con:

- `categoria`
- `limite`
- `gastado`
- `restante`
- `proporcion`

**Por qué:** la UI necesita las cuatro categorías siempre, incluso las que no tienen límite, para mostrarlas como “Toca para definir un presupuesto”.

---

#### `GET /metas` — línea 921

```js
app.get('/metas', async (req, res) => {})
```


**Qué hace:**  
Lista las metas del usuario ordenadas por creación y calcula el resumen con `calcularResumenMetas`. Devuelve `{ metas, resumen }`.

---

#### `POST /metas` — línea 930

```js
app.post('/metas', async (req, res) => {})
```


**Qué hace:**  
Valida nombre, monto objetivo y fecha. Crea la meta con `montoReservado` por defecto en 0. Si ya existe una meta con el mismo nombre para el usuario, Prisma devuelve `P2002` y responde 409.

---

#### `POST /metas/:id/asignar` — línea 959

```js
app.post('/metas/:id/asignar', async (req, res) => {})
```


**Qué hace:**  
En una transacción:

1. Busca la meta por id y usuario.
2. Calcula el resumen (ingresos, gastos, reservado, disponible).
3. Valida que el monto no supere lo disponible.
4. Incrementa `montoReservado`.
5. Crea un `MovimientoMeta` de tipo `asignacion`.
6. Recalcula el resumen.

**Por qué transacción:** si falla la creación del movimiento o el incremento, no debe quedar la meta modificada sin historial.

---

#### `POST /metas/:id/retirar` — línea 1006

```js
app.post('/metas/:id/retirar', async (req, res) => {})
```


**Qué hace:**  
Similar a asignar, pero valida que el monto no supere lo reservado en esa meta, decrementa `montoReservado` y crea un movimiento de tipo `retiro`.

---

#### `POST /metas/:id/transferir` — línea 1052

```js
app.post('/metas/:id/transferir', async (req, res) => {})
```


**Qué hace:**  
Valida que origen y destino existan, sean del usuario y sean distintos. Valida que el monto no supere lo reservado en el origen. En una transacción:

- decrementa el origen;
- incrementa el destino;
- crea dos movimientos: `transferencia_salida` y `transferencia_entrada`;
- devuelve la meta origen, la destino y el resumen.

**Pregunta trampa:** “¿Por qué dos movimientos?”  
Porque el historial debe reflejar la salida y la entrada. Cada meta ve su propio movimiento.

---

#### `GET /metas/:id/movimientos` — línea 1132

```js
app.get('/metas/:id/movimientos', async (req, res) => {})
```


**Qué hace:**  
Verifica que la meta pertenezca al usuario y luego lista sus movimientos incluyendo el nombre de la meta relacionada. Devuelve los movimientos ordenados por fecha descendente.

---

#### `GET /historial` — línea 1155

```js
app.get('/historial', async (req, res) => {})
```


**Qué hace:**  
Valida el filtro (`todos`, `gastos`, `ingresos`, `pagos`, `limite`), consulta los últimos 50 eventos del usuario, los formatea y llama a `armarHistorial` para agruparlos por día.

**Por qué hay un `notIn` con `EVENTOS`:** separa los eventos de analítica de producto de los eventos visibles del historial. Los eventos internos de analítica no deben aparecer en la actividad del usuario.

---

#### Middleware de errores — línea 1184

```js
app.use((err, req, res, next) => {})
```


**Qué hace:**  
Captura errores no manejados, los imprime y responde 500 con un mensaje genérico. Evita filtrar detalles internos al cliente.

---

### 3.2. `servidor/metas.js`

#### `validarMontoMeta` — línea 7

```js
function validarMontoMeta(valor, etiqueta = 'monto') {}
```


**Qué hace:**  
Convierte el valor a número, exige `> 0` y `< 1e10`, y rechaza más de 2 decimales comparando contra `redondear`.

**Por qué:** el dinero se maneja con 2 decimales; no se permite un monto con centavos infinitos.

---

#### `validarNombreMeta` — línea 18

```js
function validarNombreMeta(nombre) {}
```


**Qué hace:**  
Recorta espacios, exige nombre no vacío y máximo 100 caracteres. Devuelve el nombre limpio.

---

#### `validarFechaMeta` — línea 27

```js
function validarFechaMeta(texto) {}
```


**Qué hace:**  
Valida el formato `AAAA-MM-DD`, construye la fecha en UTC y verifica que no sea `Invalid Date`.

---

#### `calcularSaldos` — línea 38

```js
function calcularSaldos({ ingresos, gastos, reservado }) {}
```


**Qué hace:**  
Calcula `total = ingresos - gastos`, redondea, y `disponible = total - reservado`. Es la regla central de las metas: el dinero reservado deja de estar disponible.

---

#### `validarAsignacion`, `validarRetiro`, `validarTransferencia` — líneas 48, 55 y 65

```js
function validarAsignacion({ disponible, monto }) {}
```

```js
function validarRetiro({ reservado, monto }) {}
```

```js
function validarTransferencia({ reservado, monto }) {}
```


**Qué hacen:**  
Comparan el monto contra el disponible o lo reservado, con una tolerancia de `0.001` para evitar errores de punto flotante. Devuelven `{ ok, error }` con mensajes que la UI muestra tal cual.

---

### 3.3. `servidor/presupuestos_reglas.js`

#### `calcularEstadoCategoria` — línea 15

```js
function calcularEstadoCategoria({ limite, gastado }) {}
```


**Qué hace:**  
Calcula el estado de una categoría:

- sin límite: `sin_limite`, restante y proporción `null`;
- excedido: gastado > límite;
- aviso: no excedido pero gastado >= 80 % del límite;
- normal: el resto.

Devuelve también `restante`, `proporcion`, `enAviso` y `excedido`.

**Pregunta:** “¿Por qué 80 %?”  
Es el umbral de aviso temprano definido para la interfaz; no bloquea, solo advierte.

---

#### `calcularConsumoPorCategorias` — línea 51

```js
function calcularConsumoPorCategorias({ movimientos, presupuestos, mes }) {}
```


**Qué hace:**  
Agrupa movimientos por categoría y mes. Solo cuenta `tipo === 'gasto'`, ignora ingresos, trabaja en centavos para evitar decimales y devuelve una fila por categoría.

---

#### `recalcularAlMoverGasto` — línea 89

```js
function recalcularAlMoverGasto({
  movimientos,
  movimientoId,
  nuevaCategoria,
  nuevaFecha,
  nuevoMonto,
}) {}
```


**Qué hace:**  
Simula el recálculo cuando un gasto cambia de categoría, fecha o monto. Devuelve una nueva lista con el movimiento modificado, sin mutar la original.

---

### 3.4. `servidor/recurrentes.js`

#### `sumarFrecuencia` — línea 3

```js
function sumarFrecuencia(fecha, frecuencia) {}
```


**Qué hace:**  
Suma una semana o un mes a una fecha.

**Detalle del mes:** guarda el día original, se mueve al día 1, avanza un mes y luego pone el mínimo entre el día original y el último día del nuevo mes. Así, un gasto del 31 de enero no se convierte en 3 de marzo; se ajusta al 28/29 de febrero.

**Por qué usa UTC:** para que el cálculo no cambie por la zona horaria del servidor.

---

### 3.5. `servidor/analitica.js`

#### `validarEvento` — línea 27

```js
function validarEvento(evento, propiedades) {}
```


**Qué hace:**  
Valida que el evento exista en el catálogo `EVENTOS`, que las propiedades sean un objeto (no arreglo, no `null`) y que las claves coincidan exactamente con las esperadas. También valida valores permitidos.

**Por qué:** evita guardar datos arbitrarios o personales en la tabla de analítica. Es una lista blanca.

#### `fechaBolivia` — línea 15

```js
function fechaBolivia(fecha = new Date()) {}
```


**Qué hace:**  
Formatea una fecha en zona `America/La_Paz` para mostrarla o registrar métricas con la hora local boliviana.

---

### 3.6. `servidor/historial.js`

#### `claveDelDia` — línea 13

```js
function claveDelDia(fecha) {}
```


**Qué hace:**  
Genera `AAAA-MM-DD` en hora local para agrupar eventos del mismo día.

#### `diferenciaEnDias` — línea 20

```js
function diferenciaEnDias(desde, hasta) {}
```


**Qué hace:**  
Compara dos fechas normalizadas a medianoche y devuelve la diferencia en días. Se usa para decidir si el grupo es “Hoy”, “Ayer” o una fecha.

#### `tituloDelDia` — línea 28

```js
function tituloDelDia(fecha, hoy) {}
```


**Qué hace:**  
Devuelve `Hoy`, `Ayer` o `12 de octubre` según la diferencia con la fecha de referencia.

#### `horaTexto` — línea 36

```js
function horaTexto(fecha) {}
```


**Qué hace:**  
Formatea la hora como `HH:mm`.

#### `pasaFiltro` — línea 43

```js
function pasaFiltro(tipo, filtro) {}
```


**Qué hace:**  
Aplica el filtro del chip: todos, gastos, ingresos, pagos o límite. Cada filtro deja pasar solo su tipo de evento.

#### `armarHistorial` — línea 55

```js
function armarHistorial(eventos, filtro = 'todos', hoy = new Date()) {}
```


**Qué hace:**  
Filtra, ordena de más reciente a más antiguo y agrupa los eventos por día. Devuelve una lista de grupos con título y eventos. Es una función pura: recibe `hoy` como parámetro para poder probarla sin depender del reloj.

---

### 3.7. Prisma y base de datos

#### `schema.prisma` — modelos principales

**Qué preguntan:** “¿Dónde está la integridad?”

**Respuesta:**  
En el esquema están las relaciones y restricciones:

- `Usuario.correo` es `@unique`.
- `Sesion.token` es `@unique`; al borrar usuario, `onDelete: Cascade`.
- `Movimiento` tiene `@@unique([recurrenciaId, fecha])` para no duplicar ocurrencias.
- `LimiteMensual` tiene `@@unique([usuarioId, mes])`.
- `PresupuestoCategoria` tiene `@@unique([usuarioId, mes, categoria])`.
- `MetaAhorro` tiene `@@unique([usuarioId, nombre])`.
- `Evento` tiene un índice por usuario y fecha descendente.

**Pregunta:** “¿Por qué no todo se valida solo en el backend?”  
Porque la base también debe impedir duplicados aunque dos peticiones lleguen a la vez. Las validaciones de negocio están en JS y las restricciones de integridad en el esquema.

---

#### `env.js` y `conexion.js`

**Qué hacen:**  
`env.js` lee el `.env` de la raíz, arma la URL de PostgreSQL y exporta el puerto. `conexion.js` crea una sola instancia de `PrismaClient` y la reutiliza en desarrollo para no abrir múltiples conexiones.

**Pregunta:** “¿Por qué guardar la instancia en `globalThis`?”  
Para evitar que el hot reload de Node cree un cliente nuevo en cada recarga y agote las conexiones.

---

## 4. Preguntas detalladas del frontend

### 4.1. `lib/pantallas/pantalla_movimientos.dart`

#### `_verificarSesion` — línea 61

```dart
_verificarSesion() {}
```


**Qué hace:**  
Llama a `ServicioAcceso.obtenerNombreSesion`. Si no hay sesión, redirige a login. Si hay, guarda el nombre y carga los movimientos. Si la red falla, también manda a login porque no puede validar la sesión.

#### `_cargarMovimientos` — línea 83

```dart
await _cargarMovimientos() {}
```


**Qué hace:**  
Hace varias cargas:

1. `ServicioMovimientos.listar(_filtros)`.
2. `ServicioLimite.leer()`.
3. `ServicioLimite.leerPorCategoria()`.
4. `ServicioMetas.listar()` para el resumen, pero si falla no rompe la pantalla.

**Detalle clave:** usa `_peticion` como contador. Cada carga incrementa el número y, al volver, solo aplica el `setState` si sigue siendo la petición actual. Así una búsqueda lenta no pisa el resultado de una búsqueda más nueva.

**Analítica:** si la lista queda vacía y hay filtros, registra `busqueda_sin_resultados` con `origen: texto` o `filtros`.

#### `_alEscribir` — línea 125

```dart
void _alEscribir(String texto) {}
```


**Qué hace:**  
Cancela el `Timer` anterior y programa la búsqueda 400 ms después de la última tecla. Evita hacer una petición por cada carácter.

#### `_abrirFiltros` — línea 134

```dart
Future<void> _abrirFiltros() {}
```


**Qué hace:**  
Sincroniza el texto del buscador con `_filtros`, abre la hoja de filtros y, si el usuario aplica, reemplaza los filtros y recarga.

#### `_quitarFiltro` — línea 145

```dart
Future<void> _quitarFiltro(ClaveFiltro clave) {}
```


**Qué hace:**  
Si se quita el filtro de búsqueda, limpia el controlador. Luego reconstruye `_filtros` sin esa clave y recarga.

#### `_quitarTodos` — línea 154

```dart
Future<void> _quitarTodos() {}
```


**Qué hace:**  
Cancela el debounce, limpia el buscador, vuelve a `FiltrosMovimientos.vacio` y recarga.

#### `_abrirMisDatos` — línea 176

```dart
Future<void> _abrirMisDatos() {}
```


**Qué hace:**  
Abre `Mis datos` con `Navigator.pushNamed`. Si la pantalla devuelve `'solicitar_eliminar'`, lanza la eliminación de cuenta.

#### `_pedirConfirmacion` — línea 204

```dart
Future<bool> _pedirConfirmacion({ required String titulo, required String mensaje, required String textoConfirmar, bool esPeligro = false, }) {}
```


**Qué hace:**  
Muestra un `AlertDialog` reutilizable con título, mensaje, botón cancelar y botón de confirmación. Devuelve `false` si se cierra tocando fuera (`null` se normaliza a `false`).

**Por qué:** acciones destructivas y de cierre de sesión necesitan confirmación explícita. Es una decisión de UX/ética.

#### `_marcarComoPagado` — línea 252

```dart
Future<void> _marcarComoPagado(Movimiento movimiento) {}
```


**Qué hace:**  
Pide confirmación, llama a `ServicioMovimientos.marcarComoPagado`, muestra SnackBar y recarga. Maneja sesión expirada, error de red y `StateError` del modelo.

**Detalle:** el texto cambia según el tipo: “Marcar como pagado” para gasto y “Marcar como cobrado” para ingreso.

#### `_eliminar` — línea 281

```dart
Future<void> _eliminar(Movimiento movimiento) {}
```


**Qué hace:**  
Pide confirmación, llama a `ServicioMovimientos.eliminar`, muestra “Movimiento eliminado” y recarga. Maneja sesión expirada y error.

#### `_cerrarSesion` — línea 306

```dart
Future<void> _cerrarSesion() {}
```


**Qué hace:**  
Pide confirmación, llama a `ServicioAcceso.cerrarSesion` y navega a inicio eliminando el historial de rutas. El servicio borra el token incluso si el servidor no responde.

#### `_eliminarCuenta` — línea 319

```dart
Future<void> _eliminarCuenta() {}
```


**Qué hace:**  
Registra el evento `cuenta_eliminacion_iniciada`, pide la contraseña con el diálogo, llama a `ServicioCuenta.eliminar`, registra `cuenta_eliminada` y navega a login. Si falla, muestra el error.

#### `_visibles` — línea 627

```dart
List<Movimiento> get _visibles {}
```


**Qué hace:**  
Filtra la lista en memoria según el chip seleccionado: todos, pendientes, pagados o recurrentes. No vuelve a consultar al servidor; es una vista local.

#### `_totalesDe` — línea 640

```dart
TotalesMovimientos _totalesDe(List<Movimiento> movimientos) {}
```


**Qué hace:**  
Suma ingresos y gastos de la lista visible y devuelve un `TotalesMovimientos`. Es importante que sume lo visible, no todo el servidor, porque el usuario puede estar viendo solo pendientes o pagados.

#### `_lineaTotales` — línea 694

```dart
Widget _lineaTotales() {}
```


**Qué hace:**  
Muestra cantidad de movimientos, ingresos y gastos. Usa plural correcto (`1 movimiento` / `N movimientos`) y `formatearBs`.

#### `_elementosLista` — línea 730

```dart
List<Widget> _elementosLista() {}
```


**Qué hace:**  
Es el corazón visual de la lista:

- Si está cargando, devuelve un spinner.
- Si no hay movimientos y hay filtros, muestra “Ningún movimiento coincide” y “Quitar filtros”.
- Si no hay movimientos sin filtros, muestra un mensaje distinto según el chip.
- Si hay movimientos, los agrupa en `Vencidos`, `Hoy`, `Próximos`, `Anteriores`; los próximos se ordenan ascendente y el resto descendente.

#### `_tarjetaLimite` — línea 922

```dart
Widget _tarjetaLimite(ResumenLimite r) {}
```


**Qué hace:**  
Muestra el gasto del mes, la barra de progreso y el restante. Si el restante es negativo, muestra “Te pasaste por…”. Si hay categorías excedidas, agrega una línea de atención por cada una.

#### `_tarjeta` — línea 982

```dart
Widget _tarjeta(Movimiento m) {}
```


**Qué hace:**  
Construye la tarjeta de un movimiento: concepto, monto, tipo, categoría, fecha, recurrencia, estado, botones de editar/eliminar y botón de pagar/cobrar si sigue pendiente.

**Colores:** ingreso en verde, gasto en rojo; pagado en verde, pendiente en amarillo.

#### `_DialogoConfirmarEliminar` — línea 1102

```dart
class _DialogoConfirmarEliminar {}
```


**Qué hace:**  
Es un diálogo con estado propio porque necesita validar la contraseña y mostrar el error sin cerrar. Si el campo está vacío, muestra “Escribe tu contraseña”; si no, devuelve el texto al llamador.

**Detalle de ciclo de vida:** el `TextEditingController` se crea en `initState` y se libera en `dispose`. Es importante no usar el controlador después de cerrar el diálogo.

#### `_CabeceraFijaDelegate` — línea 1276

```dart
class _CabeceraFijaDelegate {}
```


**Qué hace:**  
Implementa `SliverPersistentHeaderDelegate` para que la barra de búsqueda y chips queden fija mientras la lista hace scroll. `minExtent` y `maxExtent` son iguales para que no colapse. `shouldRebuild` compara el hijo y la altura para evitar reconstrucciones innecesarias.

---

### 4.2. `lib/pantallas/pantalla_nuevo_movimiento.dart`

#### `initState` — línea 67

```dart
void initState() {}
```


**Qué hace:**  
Si recibe un `movimiento`, entra en modo edición y copia sus datos a los controladores. Si no, inicializa la fecha en hoy. Guarda una “foto inicial” de todos los campos para detectar cambios, registra analítica de inicio y carga el resumen del límite.

**Pregunta:** “¿Por qué guarda una foto inicial?”  
Para saber si hay cambios sin guardar y mostrar el diálogo de descarte al salir.

#### `_salir` — línea 126

```dart
void _salir([Object? resultado]) {}
```


**Qué hace:**  
Evita salir dos veces con `_saliendo`, marca `_salidaPermitida`, y usa `WidgetsBinding.addPostFrameCallback` para hacer `Navigator.pop` después del frame actual. Así no se llama a `pop` mientras el diálogo/botón todavía se está construyendo.

#### `_confirmarSalida` — línea 136

```dart
Future<bool> _confirmarSalida() {}
```


**Qué hace:**  
Si ya se permite salir o no hay cambios, devuelve `true`. Si hay cambios, muestra “¿Descartar los cambios?” con “Seguir editando” y “Descartar”. Devuelve `true` solo si se confirma.

#### `_elegirFecha` — línea 177

```dart
Future<void> _elegirFecha() {}
```


**Qué hace:**  
Abre `showDatePicker`, actualiza `_fecha`, el texto visible, limpia el bloqueo y el error de fecha, y recarga el resumen por si cambió de mes.

#### `_cargarResumen` — línea 196

```dart
_cargarResumen() {}
```


**Qué hace:**  
Pide el resumen del límite para el mes de la fecha seleccionada y también los presupuestos por categoría. Si falla la carga de presupuestos, sigue con el resumen general. Si falla la sesión, no expulsa en ese momento; se valida al guardar. Si falla la red, permite seguir editando.

#### `_cambiarMonto` — línea 221

```dart
void _cambiarMonto() {}
```


**Qué hace:**  
Si el campo ya tiene foco, pide mostrar el teclado; si no, le da foco. Luego selecciona todo el texto del monto para que el usuario pueda reemplazarlo rápido.

#### `_subirLimite` — línea 235

```dart
Future<void> _subirLimite() {}
```


**Qué hace:**  
Abre la pantalla de límite, espera a volver, limpia `_bloqueoLimite` y recarga el resumen. Es una de las dos salidas del bloqueo 422.

#### `_avisoBloqueo` — línea 243

```dart
Widget _avisoBloqueo(String mensaje) {}
```


**Qué hace:**  
Muestra el mensaje de error del servidor y dos acciones: “Cambiar monto” y “Subir límite”. Es la interfaz del bloqueo cuando el backend responde 422.

#### `_avisoLimite` — línea 298

```dart
Widget? _avisoLimite() {}
```


**Qué hace:**  
Muestra cuánto queda y cuánto quedaría con el gasto actual. Solo aplica si:

- es gasto,
- el monto no está bloqueado,
- hay resumen,
- hay límite definido.

Al editar, descuenta el monto anterior solo si el movimiento original es del mismo mes. Usa `avisoGasto` del modelo.

#### `_verificarExcesoCategoria` — línea 348

```dart
Map<String, dynamic>? _verificarExcesoCategoria(double montoNuevo) {}
```


**Qué hace:**  
Es la validación local antes de guardar:

1. Solo aplica a gastos con categoría.
2. Busca el presupuesto de esa categoría.
3. Si no hay presupuesto o no tiene límite, no bloquea.
4. Si está editando un gasto de la misma categoría, descuenta el monto previo.
5. Suma el monto nuevo y, si supera el límite, devuelve un mapa con presupuesto, exceso y texto de categoría.

**Por qué existe:** para avisar antes de llamar al servidor, sin esperar el 422. El servidor vuelve a validar por seguridad.

#### `_pedirConfirmacionSuperacionLimite` — línea 387

```dart
Future<bool> _pedirConfirmacionSuperacionLimite({ required String categoriaTexto, required String categoriaName, required double exceso, }) {}
```


**Qué hace:**  
Registra `aviso_limite_mostrado`, muestra un diálogo no descartable explicando el exceso y dos opciones simétricas: “Seguir editando” o “Confirmar gasto”. Registra el evento confirmado o cancelado según la respuesta.

#### `_guardar` — línea 504

```dart
Future<void> _guardar() {}
```


**Qué hace:**

1. Toma concepto y monto.
2. Valida categoría, concepto, monto y fecha; muestra todos los errores a la vez.
3. Registra un motivo de error para analítica (`concepto_vacio`, `monto_vacio`, `monto_invalido`, `categoria_vacia`, etc.).
4. Si es gasto con presupuesto, verifica exceso y pide confirmación.
5. Llama a `editar` o `crear` según el modo.
6. Muestra SnackBar con “Cambios guardados”, “Gasto recurrente guardado” o “Movimiento guardado”.
7. Navega hacia atrás con `true` para que la lista recargue.
8. Maneja 422 mostrando `_bloqueoLimite`, error de red con SnackBar, sesión expirada con login y `StateError` del modelo.

**Pregunta:** “¿Por qué valida en el cliente y en el servidor?”  
El cliente da feedback inmediato y evita viajes innecesarios; el servidor protege la integridad ante llamadas directas o datos manipulados.

#### `_selector` — línea 617

```dart
Widget _selector<T>(String titulo, Map<T, String> opciones, T? valor, ValueChanged<T>? alCambiar, {String? error}) {}
```


**Qué hace:**  
Construye un grupo de `ChoiceChip` genérico. Si `alCambiar` es `null`, los chips quedan deshabilitados (por ejemplo, el tipo en modo edición). Recibe título, opciones, valor actual, callback y error opcional.

#### `PopScope` — línea 680

**Qué hace:**  
Intercepta el botón atrás. Si no se permite salir, llama a `_confirmarSalida`; si el usuario descarta, ejecuta `_salir`. Evita perder datos sin aviso.

---

### 4.3. `lib/pantallas/pantalla_limite.dart`

#### `_navegarMes` — línea 58

```dart
void _navegarMes(int delta) {}
```


**Qué hace:**  
Suma o resta un mes. Si el mes baja de 1, pasa a diciembre del año anterior; si sube de 12, pasa a enero del siguiente. Actualiza el texto y recarga límite y categorías.

#### `_cargarLimite` — línea 76

```dart
_cargarLimite() {}
```


**Qué hace:**  
Lee el resumen general y los presupuestos por categoría del mes seleccionado. Si hay límite, lo pone en el campo. Si la sesión expiró, va a login; si hay error de red, muestra SnackBar.

#### `_editarPresupuesto` — línea 99

```dart
Future<void> _editarPresupuesto(PresupuestoCategoria item) {}
```


**Qué hace:**  
Abre un diálogo con el monto actual de la categoría. Al guardar llama a `ServicioLimite.guardarPorCategoria`, registra analítica y recarga. Si el monto es inválido, el servicio lanza y el diálogo muestra el error sin cerrarse.

**Pregunta:** “¿Por qué el controlador no se libera inmediatamente?”  
Porque el diálogo puede seguir animándose después de devolver el resultado; liberarlo antes provoca “TextEditingController used after being disposed”. En esta pantalla se dejó vivir con el diálogo y se evita el uso después del cierre.

#### `_guardar` — línea 189

```dart
Future<void> _guardar() {}
```


**Qué hace:**  
Valida el texto con `validarMontoLimite`. Si es válido, llama a `ServicioLimite.guardar`, registra el evento `limite_guardado`, guarda `_guardado` para mostrar la confirmación y maneja sesión expirada, error de red y `StateError`.

#### `_confirmacion` — línea 217

```dart
Widget _confirmacion(ResumenLimite r) {}
```


**Qué hace:**  
Muestra un recuadro verde con el texto de `textoConfirmacionLimite`: límite guardado, mes y cuánto queda.

#### `_comoFunciona` — línea 243

```dart
Widget _comoFunciona() {}
```


**Qué hace:**  
Explica las reglas del límite antes de que el usuario las descubra con un bloqueo: solo gastos, no se puede bajar de lo ya gastado, y un gasto que lo supera no se guarda.

#### `_navegarMes` / `_selectorMes` / `_etiquetaMes` — líneas 58, 294 y 320

```dart
void _navegarMes(int delta) {}
```

```dart
Widget _selectorMes() {}
```

```dart
String _etiquetaMes(String mesAnio) {}
```


**Qué hacen:**  
`_selectorMes` muestra flechas y el mes; `_etiquetaMes` convierte `2026-11` en `Noviembre 2026`; `_navegarMes` maneja el cambio y la recarga.

#### `_tarjetaCategoria` — línea 344

```dart
Widget _tarjetaCategoria(PresupuestoCategoria item) {}
```


**Qué hace:**  
Muestra icono, nombre, barra de progreso, gastado, porcentaje y estado textual. El texto cambia según:

- sin límite: “Toca para definir un presupuesto”;
- excedido: “Excedido por…”;
- aviso: “Quedan… Estás cerca del límite”;
- normal: “Quedan…”.

---

### 4.4. `lib/pantallas/pantalla_detalle_meta.dart`

#### `_cargar` — línea 45

```dart
_cargar() {}
```


**Qué hace:**  
Lista las metas, busca la meta actual por id (si no está, usa la que recibió por constructor) y carga su historial. Luego actualiza meta, lista, resumen e historial. Maneja sesión expirada y error de red.

#### `_pedirMonto` — línea 78

```dart
Future<double?> _pedirMonto({ required String titulo, required String pista, }) {}
```


**Qué hace:**  
Abre un diálogo con campo “Monto (Bs)”. Valida con `double.tryParse` después de cambiar coma por punto. Si no es número o es <= 0, muestra “Escribe un monto mayor a 0” y no cierra. Si es válido, devuelve el monto.

**Pregunta:** “¿Por qué no se libera el controlador?”  
Por la misma razón de ciclo de vida del diálogo: liberarlo en el momento en que `showDialog` retorna puede provocar un uso después de `dispose` durante la animación de cierre. Es un controlador local y el costo es mínimo.

#### `_pedirTransferencia` — línea 153

```dart
Future<_DatosTransferencia?> _pedirTransferencia(List<MetaAhorro> destinos,) {}
```


**Qué hace:**  
Muestra un diálogo con un `DropdownButton` de metas destino y un campo de monto. Valida monto y destino. Devuelve un objeto `_DatosTransferencia` con destino y monto, o `null` si se cancela.

#### `_operar` — línea 264

```dart
Future<void> _operar(Future<ResultadoMeta> Function() accion, String mensaje,) {}
```


**Qué hace:**  
Envuelve una operación de meta: activa `_operando`, ejecuta la acción, muestra SnackBar, recarga y maneja sesión/error. Se usa para asignar, retirar y transferir, evitando duplicar el mismo `try/catch`.

#### `_asignar`, `_retirar`, `_transferir` — líneas 284, 300 y 316

```dart
Future<void> _asignar() {}
```

```dart
Future<void> _retirar() {}
```

```dart
Future<void> _transferir() {}
```


**Qué hacen:**  
Piden el monto (o los datos de transferencia), llaman al servicio correspondiente, registran analítica y muestran el mensaje de éxito. Si no hay otra meta para transferir, muestran “Necesitas al menos otra meta para transferir”.

#### `_itemHistorial` — línea 534

```dart
Widget _itemHistorial(MovimientoMeta movimiento) {}
```


**Qué hace:**  
Decide si el movimiento de meta es entrada o salida. Asignación y transferencia de entrada son positivas; retiro y transferencia de salida son negativas. Cambia icono, color y signo.

---

### 4.5. `lib/pantallas/pantalla_metas.dart`

#### `_cargar` — línea 32

```dart
_cargar() {}
```


**Qué hace:**  
Pide las metas y el resumen. Mientras carga muestra spinner; si falla, guarda el mensaje y muestra “Reintentar”; si expira la sesión, va a login.

#### `_abrirNuevaMeta` — línea 58

```dart
Future<void> _abrirNuevaMeta() {}
```


**Qué hace:**  
Abre el formulario de nueva meta. Si vuelve `true`, recarga la lista. Usa `Navigator.push` con `MaterialPageRoute` porque el formulario es específico de esta pantalla.

#### `_abrirDetalle` — línea 66

```dart
Future<void> _abrirDetalle(MetaAhorro meta) {}
```


**Qué hace:**  
Abre el detalle de una meta y, al volver, recarga siempre para reflejar asignaciones, retiros o transferencias.

---

### 4.6. `lib/pantallas/pantalla_mis_datos.dart`

#### `_cargarDatos` — línea 34

```dart
_cargarDatos() {}
```


**Qué hace:**  
Llama a `ServicioCuenta.exportar`. Guarda el JSON en `_datos`. Maneja sesión expirada, error de acceso y cualquier otro error con mensajes distintos. Es la pantalla de transparencia.

#### `_descargarJson` — línea 65

```dart
Future<void> _descargarJson() {}
```


**Qué hace:**  
Convierte `_datos` a JSON con indentación, lo copia al portapapeles con `Clipboard.setData`, registra el evento `datos_descargados` y muestra un SnackBar. Si falla, muestra “No se pudo generar la descarga”. No envía los datos a ningún servidor extra.

---

### 4.7. `lib/pantallas/pantalla_historial.dart`

#### `_cargar` — línea 32

```dart
_cargar() {}
```


**Qué hace:**  
Pide los grupos al servicio con el filtro actual. Mientras carga muestra spinner. Si expira la sesión, va a login; si hay error, muestra SnackBar.

#### `_cambiarFiltro` — línea 58

```dart
Future<void> _cambiarFiltro(FiltroHistorial nuevo) {}
```


**Qué hace:**  
Si el filtro es el mismo, no hace nada. Si cambia, actualiza el chip y recarga.

#### `_mensajeError` — línea 51

```dart
String _mensajeError(Exception e) {}
```


**Qué hace:**  
Si el error es una excepción genérica sin mensaje útil, muestra “No se pudo cargar el historial”; si tiene texto, lo muestra.

#### `_estiloDeTipo` — línea 293

```dart
_EstiloEvento _estiloDeTipo(TipoEvento tipo) {}
```


**Qué hace:**  
Devuelve icono, colores y una función que arma la frase según el tipo de evento: gasto, ingreso, pago o límite. Si la descripción está vacía, usa una frase genérica.

---

### 4.8. `lib/pantallas/pantalla_analitica.dart`

#### `_cargarDatos` — línea 23

```dart
_cargarDatos() {}
```


**Qué hace:**  
Llama a `AnaliticaServicio.obtenerResumen` y guarda el mapa. Mientras tanto muestra spinner. No consulta al servidor; lee los eventos locales de `SharedPreferences`.

#### `build` — línea 33

```dart
Widget build(BuildContext context) {}
```


**Qué hace:**  
Lee del mapa los embudos (`movimientos`, `metas`, `limites`), aviso de límite, errores, búsquedas y últimos eventos con valores por defecto, para que la pantalla no falle si falta una clave.

#### `_tarjetaEmbudo` — línea 166

```dart
Widget _tarjetaEmbudo({ required String titulo, required String pasoInicio, required String pasoExito, required String tasaConversion, required String tasaCaida, String? detalleExtra, required IconData icono, }) {}
```


**Qué hace:**  
Muestra un embudo con iniciados, guardados, caída, conversión y detalle extra opcional.

#### `_tarjetaAviso` — línea 260

```dart
Widget _tarjetaAviso(Map<String, dynamic> aviso) {}
```


**Qué hace:**  
Muestra mostrados, cancelados, confirmados y tasa de disuasión del aviso de límite.

#### `_tarjetaFriccion` — línea 309

```dart
Widget _tarjetaFriccion(Map<String, dynamic> errores, int busquedasSinRes) {}
```


**Qué hace:**  
Muestra búsquedas sin resultado y errores de formulario agrupados por motivo; si no hay errores, dice “Sin errores registrados”.

#### `_motivoLegible` — línea 357

```dart
String _motivoLegible(String motivo) {}
```


**Qué hace:**  
Traduce códigos técnicos (`monto_vacio`, `concepto_vacio`, etc.) a texto legible. Si no coincide, devuelve el código original.

#### `_filaEvento` — línea 369

```dart
Widget _filaEvento(dynamic ev) {}
```


**Qué hace:**  
Muestra un evento reciente con icono de éxito o inicio, nombre, tipo y fecha.

---

### 4.9. `lib/pantallas/pantalla_login.dart`

#### `_iniciarSesion` — línea 31

```dart
Future<void> _iniciarSesion() {}
```


**Qué hace:**  
Valida correo y contraseña no vacíos, llama a `ServicioAcceso.iniciarSesion` y navega a movimientos borrando el historial. Si falla, muestra el mensaje del servidor. Mientras carga, muestra spinner.

#### `build` y `alCambiar` — líneas 60 y 94/105

```dart
Widget build(BuildContext context) {}
```

```dart
void alCambiar(String? valor) {}
```


**Qué hace:**  
Los `alCambiar` limpian el error del campo en cuanto el usuario escribe, para que el error no quede pegado mientras corrige.

---

### 4.10. `lib/pantallas/pantalla_registro.dart`

#### `_registrar` — línea 38

```dart
Future<void> _registrar() {}
```


**Qué hace:**  
Valida nombre, correo, contraseña y confirmación. Correo con `validarCorreo`; contraseña mínimo 6; confirmación solo si la contraseña ya es válida. Si todo pasa, registra, muestra SnackBar y vuelve a login.

**Detalle:** `ModalRoute.withName(Rutas.inicio)` conserva la pantalla de inicio en el historial, para que atrás no vuelva al registro.

---

### 4.11. `lib/pantallas/pantalla_recuperar.dart`

#### `_pedirCodigo` — línea 38

```dart
Future<void> _pedirCodigo() {}
```


**Qué hace:**  
Valida correo no vacío, pide un código al servicio y guarda `_codigoRecibido`. Si hay error, lo muestra. El código se muestra en pantalla porque no hay envío real de correo.

#### `_cambiarCorreo` — línea 59

```dart
void _cambiarCorreo() {}
```


**Qué hace:**  
Vuelve al paso 1 sin borrar el correo escrito, para corregir un correo mal ingresado.

#### `_cambiarContrasena` — línea 67

```dart
Future<void> _cambiarContrasena() {}
```


**Qué hace:**  
Valida código y nueva contraseña (mínimo 6), llama a `cambiarContrasena`, muestra confirmación y vuelve a login. Maneja error del servidor.

---

### 4.12. `lib/pantallas/pantalla_arranque.dart`

#### `_decidirDestino` — línea 25

```dart
_decidirDestino() {}
```


**Qué hace:**  
Intenta obtener el nombre de la sesión guardada. Si hay sesión, va a movimientos; si no, a inicio. Si hay error de conexión, no asume que la sesión no vale: muestra “No se pudo conectar con el servidor” y un botón “Reintentar”.

**Por qué:** evita expulsar al usuario por un problema temporal de red.

---

### 4.13. `lib/pantallas/pantalla_nueva_meta.dart`

#### `_elegirFecha` — línea 48

```dart
Future<void> _elegirFecha() {}
```


**Qué hace:**  
Abre el calendario con la fecha objetivo actual, permite elegir y actualiza `_fecha` y el texto visible.

#### `_guardar` — línea 63

```dart
Future<void> _guardar() {}
```


**Qué hace:**  
Valida nombre y monto. El monto acepta coma o punto. Si es inválido, muestra “El monto debe ser mayor a 0”. Si todo está bien, crea la meta, registra analítica, muestra “Meta creada” y vuelve con `true`.

---

## 5. Modelos: preguntas frecuentes

### `lib/modelos/movimiento.dart`

#### `Movimiento.desdeJson` — línea 68

```dart
factory Movimiento.desdeJson(Map<String, dynamic> json) {}
```


**Qué hace:**  
Parsea id, concepto, monto, fecha, tipo, categoría, estado, recurrencia y frecuencia. Usa valores por defecto (`gasto`, `otros`, `pendiente`) para compatibilidad. Convierte `num` a `double` y parsea la fecha.

#### `marcarComoPagado` — línea 108

```dart
Movimiento marcarComoPagado() {}
```


**Qué hace:**  
Devuelve un nuevo `Movimiento` con estado `pagado`. Si ya estaba pagado, lanza `StateError` con un mensaje distinto para ingreso (“ya está cobrado”) y gasto (“ya está pagado”). No muta el original.

#### `editar` — línea 137

```dart
Movimiento editar({ required String concepto, required double monto, required DateTime fecha, CategoriaMovimiento? categoria, }) {}
```


**Qué hace:**  
Devuelve un nuevo movimiento con concepto, monto, fecha y categoría. Si el movimiento está pagado y el monto cambia (tolerancia 0.005), lanza `StateError`. El tipo nunca cambia.

#### `formatearFecha` / `fechaParaServidor` — líneas 164 y 171

```dart
static String formatearFecha(DateTime f) {}
```

```dart
static String fechaParaServidor(DateTime f) {}
```


**Qué hacen:**  
`formatearFecha` devuelve `DD/MM/AAAA` para la UI. `fechaParaServidor` devuelve `AAAA-MM-DD` para la API. Son formatos distintos a propósito.

---

### `lib/modelos/limite.dart`

#### `validarMontoLimite` — línea 9

```dart
String? validarMontoLimite(String valor) {}
```


**Qué hace:**  
Normaliza coma a punto, recorta espacios y valida:

1. no vacío;
2. número positivo;
3. máximo 2 decimales.

Devuelve el mensaje de error o `null`. Se usa tanto en UI como en el servicio.

#### `formatearBs` — línea 23

```dart
String formatearBs(double monto) {}
```


**Qué hace:**  
Formatea `Bs 1234.5` como `Bs 1.234,50` (o `Bs 1234,50` según implementación actual; revisar si se usa separador de miles). Lo importante: dos decimales y coma decimal.

#### `nombreMes` — línea 42

```dart
String nombreMes(String mes) {}
```


**Qué hace:**  
Convierte `2026-11` en `noviembre` usando el índice del mes. No valida el año; el formato se valida antes.

#### `textoConfirmacionLimite` — línea 46

```dart
String textoConfirmacionLimite(ResumenLimite r) {}
```


**Qué hace:**  
Arma “Límite guardado: Bs X para noviembre · Te quedan Bs Y”. Asume que el resumen tiene límite, mes y restante no nulos; por eso solo se llama después de guardar.

#### `avisoGasto` — línea 59

```dart
AvisoGasto avisoGasto(ResumenLimite r, double? monto, { double montoAnterior = 0, }) {}
```


**Qué hace:**  
Calcula cuánto quedaría después del gasto. Si el gasto supera el disponible, devuelve `seExcede: true` y el exceso. Si no, `false` y el restante. Trabaja en centavos para evitar decimales.

#### `ResumenLimite` — línea 82

```dart
class ResumenLimite {}
```


**Qué hace:**  
Modelo del resumen mensual. `tieneLimite` indica si hay límite; `proporcion` calcula gastado/límite entre 0 y 1; `enAviso` marca cuando se pasa del 80 %.

---

### `lib/modelos/presupuesto_categoria.dart`

#### `PresupuestoCategoria.desdeJson` — línea 25

```dart
factory PresupuestoCategoria.desdeJson(Map<String, dynamic> json) {}
```


**Qué hace:**  
Parsea categoría, límite, gastado, restante y proporción. Los campos numéricos opcionales se convierten con `(json[...] as num?)?.toDouble()`.

#### `estado` / `excedido` / `enAviso` — líneas 35, 38 y 41

```dart
EstadoPresupuesto get estado {}
```

```dart
bool get excedido {}
```

```dart
bool get enAviso {}
```


**Qué hacen:**  
Definen el estado de la categoría:

- `sinLimite` si no hay límite o es 0;
- `excedido` si gastado > límite;
- `aviso` si gastado >= 80 % y no excedido;
- `normal` en el resto.

#### `progresoBarra` — línea 59

```dart
double get progresoBarra {}
```


**Qué hace:**  
Calcula gastado/límite, lo limita a 1 y evita NaN o valores negativos.

#### `porcentajeTexto` — línea 67

```dart
String get porcentajeTexto {}
```


**Qué hace:**  
Usa `proporcion` si viene del servidor; si no, calcula gastado/límite. Redondea a entero y agrega `%`.

#### `icono` / `nombreLegible` — líneas 78 y 83

```dart
IconData get icono {}
```

```dart
String get nombreLegible {}
```


**Qué hacen:**  
Mapean categoría a icono y a nombre con mayúscula inicial.

---

### `lib/modelos/meta_ahorro.dart`

#### `MetaAhorro.restante` — línea 32

```dart
double get restante {}
```


**Qué hace:**  
Calcula `montoObjetivo - montoReservado`; si da negativo, devuelve 0. No permite mostrar un restante negativo.

#### `ResumenMetas` — línea 43

```dart
class ResumenMetas {}
```


**Qué hace:**  
Modelo con `total`, `reservado` y `disponible`, y sus textos formateados en Bs.

#### `MovimientoMeta` — línea 67

```dart
class MovimientoMeta {}
```


**Qué hace:**  
Modelo del historial de una meta. `tipoTexto` traduce `asignacion`, `retiro`, `transferencia_salida` y `transferencia_entrada`; `fechaTexto` formatea fecha y hora local.

---

### `lib/modelos/filtros.dart`

#### `validar` — línea 64

```dart
String? validar() {}
```


**Qué hace:**  
Si el periodo es rango, exige desde y hasta. Si desde es posterior a hasta, devuelve `mensajeRangoInvertido`. Si no hay periodo rango, no valida fechas.

#### `toQuery` — línea 73

```dart
Map<String, String> toQuery() {}
```


**Qué hace:**  
Convierte los filtros a parámetros de URL. Incluye búsqueda, tipo, categoría, estado, periodo y, si es rango, desde/hasta en `AAAA-MM-DD`.

#### `activos` / `_textoPeriodo` — líneas 96 y 114

```dart
List<FiltroActivo> get activos {}
```

```dart
String _textoPeriodo() {}
```


**Qué hacen:**  
Generan los chips de filtros activos con etiquetas legibles. `_textoPeriodo` traduce `esteMes`, `mesAnterior` y `rango`, incluyendo las fechas del rango si existen.

---

### `lib/modelos/evento.dart` y `correo.dart`

#### `TipoEvento.desdeTexto` — línea 17

```dart
static TipoEvento desdeTexto(String texto) {}
```


**Qué hace:**  
Busca el tipo de evento por su nombre de servidor (`gasto_registrado`, etc.). Si no existe, lanza `ArgumentError`.

#### `Evento.desdeJson` — línea 63

```dart
factory Evento.desdeJson(Map<String, dynamic> json) {}
```


**Qué hace:**  
Parsea id, tipo, monto opcional, descripción, movimiento, hora y fecha. Usa cadena vacía si faltan descripción u hora.

#### `validarCorreo` — `correo.dart:5`

```dart
String? validarCorreo(String valor) {}
```


**Qué hace:**  
Valida con una expresión regular simple que haya texto antes de `@`, un dominio y un punto. No pretende ser una validación RFC completa; es una validación de formato para UX.

---

## 6. Servicios: preguntas frecuentes

### `lib/servicios/servicio_acceso.dart`

#### `llamar` — línea 21

```dart
static Future<http.Response> llamar(String metodo, String ruta, { Map<String, dynamic>? datos, String? token, }) {}
```


**Qué hace:**  
Arma la URL con `Servidor.urlBase`, agrega `Content-Type: application/json` y `Authorization` si hay token. Según el método usa `http.get`, `http.post`, `http.put` o `http.delete`. Si hay `SocketException`, lanza `ErrorAcceso('No se pudo conectar con el servidor')`.

**Pregunta:** “¿Por qué no usas un cliente inyectable?”  
En esta versión se usó `http` directo por simplicidad. Las pruebas de servicios levantan un servidor HTTP local para probar el flujo real.

#### `leer` — línea 62

```dart
static Map<String, dynamic> leer(http.Response respuesta) {}
```


**Qué hace:**  
Decodifica el JSON. Si el status es >= 400, lanza `ErrorAcceso` con el `error` del servidor y el código HTTP. Si no, devuelve el mapa. El código es importante porque 422 se usa para el bloqueo de límite.

#### `iniciarSesion` — línea 88

```dart
static Future<void> iniciarSesion(String correo, String contrasena) {}
```


**Qué hace:**  
Llama a `/login`, lee la respuesta y guarda el token en `SharedPreferences` bajo la clave `token`.

#### `obtenerNombreSesion` — línea 101

```dart
static Future<String?> obtenerNombreSesion() {}
```


**Qué hace:**  
Si no hay token, devuelve `null`. Si hay, llama a `/perfil`. Si responde 401, borra el token y devuelve `null`. Si responde bien, devuelve el nombre.

#### `cerrarSesion` — línea 117

```dart
static Future<void> cerrarSesion() {}
```


**Qué hace:**  
Si hay token, intenta llamar a `/logout`. Si falla por red, ignora el error y borra el token local igual. La sesión local se cierra aunque el servidor no responda.

#### `pedirCodigo` / `cambiarContrasena` — líneas 136 y 145

```dart
static Future<String> pedirCodigo(String correo) {}
```

```dart
static Future<void> cambiarContrasena(String correo, String codigo, String nueva,) {}
```


**Qué hacen:**  
Llaman a `/recuperar` y `/cambiar-contrasena`. Devuelven el código o ejecutan el cambio. No guardan estado local.

---

### `lib/servicios/servicio_movimientos.dart`

#### `_pedir` — línea 17

```dart
static Future<Map<String, dynamic>> _pedir(String metodo, String ruta, { Map<String, dynamic>? datos, }) {}
```


**Qué hace:**  
Obtiene el token. Si no existe, lanza `SesionExpirada`. Hace la llamada autenticada. Si el status es 401, lanza `SesionExpirada`; si no, devuelve `ServicioAcceso.leer`.

#### `listar` — línea 36

```dart
static Future<ResultadoListado> listar([ FiltrosMovimientos filtros = FiltrosMovimientos.vacio, ]) {}
```


**Qué hace:**  
Convierte los filtros a query, llama a `/movimientos`, parsea cada movimiento y los totales. Devuelve `ResultadoListado`.

#### `crear` — línea 53

```dart
static Future<Movimiento> crear(String concepto, double monto, DateTime fecha, TipoMovimiento tipo, CategoriaMovimiento categoria, { bool recurrente = false, FrecuenciaRecurrencia? frecuencia, }) {}
```


**Qué hace:**  
Envía concepto, monto, fecha, tipo, categoría, recurrencia y frecuencia. Parsea y devuelve el movimiento creado. El servidor decide si crea una ocurrencia siguiente.

#### `marcarComoPagado` — línea 79

```dart
static Future<Movimiento> marcarComoPagado(Movimiento movimiento) {}
```


**Qué hace:**  
Primero llama al método del modelo `movimiento.marcarComoPagado()` para validar la transición; luego hace `POST /movimientos/:id/pagar`. Si el modelo lanza `StateError`, no llega al servidor.

#### `editar` — línea 87

```dart
static Future<Movimiento> editar(Movimiento original, String concepto, double monto, DateTime fecha, CategoriaMovimiento categoria,) {}
```


**Qué hace:**  
Llama a `original.editar(...)` para validar la regla del monto y luego hace `PUT /movimientos/:id`. Devuelve el movimiento actualizado.

#### `eliminar` — línea 113

```dart
static Future<void> eliminar(Movimiento movimiento) {}
```


**Qué hace:**  
Hace `DELETE /movimientos/:id`. No necesita cuerpo; el id va en la URL.

---

### `lib/servicios/servicio_limite.dart`

#### `leer` — línea 27

```dart
static Future<ResumenLimite> leer([String? mes]) {}
```


**Qué hace:**  
Hace GET `/limite` o `/limite?mes=...` y parsea `ResumenLimite`.

#### `guardar` — línea 36

```dart
static Future<ResumenLimite> guardar(String texto) {}
```


**Qué hace:**  
Primero valida el texto con `validarMontoLimite`; si hay error, lanza `StateError`. Luego hace PUT `/limite` con `{ monto: leerLimite(texto) }` y devuelve el resumen.

#### `leerPorCategoria` — línea 44

```dart
static Future<List<PresupuestoCategoria>> leerPorCategoria([ String? mes, ]) {}
```


**Qué hace:**  
Hace GET `/presupuestos-categoria` con el mes opcional y parsea una lista de `PresupuestoCategoria`.

#### `guardarPorCategoria` — línea 60

```dart
static Future<void> guardarPorCategoria({ required String categoria, required String montoTexto, String? mes, }) {}
```


**Qué hace:**  
Valida el monto, lo convierte a `double` y hace PUT `/presupuestos-categoria` con categoría, monto y mes. No devuelve datos; la pantalla recarga.

---

### `lib/servicios/servicio_metas.dart`

#### `_pedir` — línea 7

```dart
static Future<Map<String, dynamic>> _pedir(String metodo, String ruta, { Map<String, dynamic>? datos, }) {}
```


**Qué hace:**  
Igual patrón que movimientos: token obligatorio, 401 -> `SesionExpirada`, lectura de JSON.

#### `listar` — línea 25

```dart
static Future<ResultadoMetas> listar() {}
```


**Qué hace:**  
GET `/metas`, parsea metas y resumen. Devuelve `ResultadoMetas`.

#### `crear` / `asignar` / `retirar` / `transferir` — líneas 36, 56, 68 y 80

```dart
static Future<ResultadoMeta> crear(String nombre, double montoObjetivo, DateTime fechaObjetivo,) {}
```

```dart
static Future<ResultadoMeta> asignar(int id, double monto) {}
```

```dart
static Future<ResultadoMeta> retirar(int id, double monto) {}
```

```dart
static Future<ResultadoMeta> transferir(int id, int metaDestinoId, double monto) {}
```


**Qué hacen:**  
Llaman a los endpoints de metas y devuelven `ResultadoMeta` (meta + resumen). `transferir` envía `metaDestinoId` y monto.

#### `historial` — línea 96

```dart
static Future<List<MovimientoMeta>> historial(int id) {}
```


**Qué hace:**  
GET `/metas/:id/movimientos` y parsea `MovimientoMeta`.

---

### `lib/servicios/servicio_cuenta.dart`

#### `exportar` — línea 5

```dart
static Future<Map<String, dynamic>> exportar() {}
```


**Qué hace:**  
Exige token; si no hay, lanza `SesionExpirada`. Llama a `/cuenta/exportar`. Si 401, lanza `SesionExpirada`; si no, devuelve el mapa exportado.

#### `eliminar` — línea 19

```dart
static Future<void> eliminar(String contrasena) {}
```


**Qué hace:**  
Exige token, hace DELETE `/cuenta` con la contraseña, valida 401 y limpia la sesión local.

---

### `lib/servicios/servicio_historial.dart`

#### `_pedir` — línea 7

```dart
static Future<Map<String, dynamic>> _pedir(String ruta) {}
```


**Qué hace:**  
Exige token, llama a la ruta, convierte 401 en `SesionExpirada` y devuelve JSON.

#### `listar` — línea 17

```dart
static Future<List<GrupoDia>> listar({ FiltroHistorial filtro = FiltroHistorial.todos, }) {}
```


**Qué hace:**  
Agrega el filtro a la query y parsea los grupos de `GrupoDia`.

---

### `lib/servicios/analitica.dart`

#### `track` — línea 13

```dart
static Future<void> track(String evento, Map<String, dynamic> props) {}
```


**Qué hace:**  
Convierte props con enums a string, crea un registro `{evento, props, fecha}`, imprime en debug y agrega el evento a una lista en `SharedPreferences`. Todo el bloque de persistencia está en `try/catch`: si falla, solo imprime y no interrumpe la app.

**Por qué local:** no se envían datos personales al servidor para métricas de interacción; se guardan en el dispositivo para la pantalla de analítica.

#### `obtenerResumen` — línea 52

```dart
static Future<Map<String, dynamic>> obtenerResumen() {}
```


**Qué hace:**  
Lee la lista de eventos, cuenta los tipos principales, calcula:

- conversión = guardados / iniciados * 100;
- caída = (iniciados - guardados) / iniciados * 100;
- disuasión = cancelados / mostrados * 100;
- errores por motivo;
- búsquedas sin resultado;
- últimos 20 eventos en orden inverso.

Devuelve un mapa con todos los embudos y métricas.

#### `reiniciar` — línea 204

```dart
static Future<void> reiniciar() {}
```


**Qué hace:**  
Borra la clave de eventos de `SharedPreferences`; se usa para pruebas o para reiniciar métricas.

---

### `lib/servicios/servicio_analitica.dart`

#### `track` — línea 3

```dart
static Future<void> track(String evento, Map<String, dynamic> propiedades,) {}
```


**Qué hace:**  
Envía un evento al backend (`POST /analitica/eventos`) con token. Todo está en `try/catch`; si no hay sesión o falla la red, retorna sin romper la app. Es independiente de `AnaliticaServicio`, que guarda localmente.

**Pregunta:** “¿Por qué hay dos servicios de analítica?”  
Uno es local para la pantalla de métricas del prototipo; el otro envía eventos al backend. Tienen propósitos distintos y ambos fallan en silencio.

---

## 7. Widgets y sistema de diseño

### `lib/configuracion/tema/app_tokens.dart`

**Qué contiene:**  
`AppColors`, `AppTypography`, `AppSpacing`, `AppRadius` y `AppSizes`. Los nombres son semánticos (`primary`, `textSecondary`, `statusExceeded`, etc.) y coinciden con Figma.

**Pregunta:** “¿Qué ventaja tiene?”  
Evita colores y tamaños mágicos dispersos; cambia un token y se actualiza toda la app; además permite auditar contraste y consistencia.

### `lib/widgets/app_button.dart`

**Qué hace:**  
Componente único de botón con:

- variantes `primary` y `secondary`;
- tamaños `medium` (48 dp) y `large` (54 dp);
- icono inicial y final;
- estado de carga;
- deshabilitado cuando `onPressed` es null;
- borde y colores según variante.

**Pregunta:** “¿Por qué no usar ElevatedButton directamente?”  
Para centralizar accesibilidad, altura táctil, colores y estados. Si se cambia el diseño, se cambia un solo componente.

### `lib/widgets/campo_texto.dart`

**Qué hace:**  
Wrapper de `TextField` con etiqueta, icono, error, contraseña, solo lectura, foco y borde según estado. Si es contraseña, muestra botón para alternar visibilidad. Usa tokens para colores y radios.

### `lib/widgets/boton_pildora.dart`

**Qué hace:**  
Botón con forma de píldora usado en las pantallas migradas. Recibe texto, icono, si es relleno y callback. Internamente usa `AppButton` o el estilo de píldora según la variante.

### `lib/widgets/hoja_filtros.dart`

#### `mostrarHojaFiltros` — línea 8

```dart
Future<FiltrosMovimientos?> mostrarHojaFiltros(BuildContext context, FiltrosMovimientos actual,) {}
```


**Qué hace:**  
Abre un `showModalBottomSheet` con `_HojaFiltros` y devuelve los filtros elegidos o `null` si se cancela.

#### `_aplicar` — línea 53

```dart
void _aplicar() {}
```


**Qué hace:**  
Arma los filtros y los valida. Si hay error (rango incompleto o invertido), lo muestra; si no, cierra la hoja devolviendo los filtros.

#### `_limpiar` — línea 63

```dart
void _limpiar() {}
```


**Qué hace:**  
Limpia tipo, categoría, estado, periodo, fechas y error.

#### `_elegirFecha` — línea 75

```dart
Future<void> _elegirFecha({required bool esDesde}) {}
```


**Qué hace:**  
Abre `showDatePicker` para “Desde” o “Hasta”, usa la fecha actual si no hay una, y actualiza el estado. Si se cancela, no cambia nada.

#### `_grupo` — línea 88

```dart
Widget _grupo<T>(String titulo, Map<T, String> opciones, T? valor, ValueChanged<T?> alCambiar) {}
```


**Qué hace:**  
Construye un grupo de `ChoiceChip` a partir de un mapa de opciones; `null` significa “sin filtro”. Marca el elegido y deshabilita si el callback es null.

#### `_botonMasFiltros` — línea 141

```dart
Widget _botonMasFiltros() {}
```


**Qué hace:**  
Muestra u oculta Tipo y Estado. Si están plegados, indica cuántos filtros activos hay.

### `lib/widgets/resumen_metas_card.dart`

**Qué hace:**  
Muestra total, reservado y disponible en Bs. Se reutiliza en metas y detalle de meta.

### `lib/widgets/fondo_decorativo.dart`

**Qué hace:**  
Pinta curvas decorativas con un `CustomPainter`. No afecta la interacción; es solo fondo. `shouldRepaint` devuelve `false` porque el dibujo no cambia con el estado.

### `lib/widgets/mensajes.dart`

**Qué hace:**  
`mostrarMensaje` oculta el SnackBar actual y muestra uno nuevo con el texto y el estilo de error o éxito. Evita que se apilen varios SnackBars.

---

## 8. Preguntas menos comunes o “trampa”

### “¿Por qué usas `updateMany` y no `update`?”

Porque `updateMany` permite poner condiciones de negocio en el `WHERE` y saber cuántas filas se actualizaron. En pagar, evita actualizar dos veces un movimiento ya pagado. En editar, permite la regla “pagado solo si el monto no cambia”.

### “¿Por qué usas transacciones?”

Porque una acción de negocio toca más de una tabla: movimiento + evento, recurrencia + dos movimientos, meta + movimiento de meta, transferencia + dos movimientos. Si una parte falla, no debe quedar un estado inconsistente.

### “¿Por qué no usas `findUnique` para verificar propiedad?”

Porque `findUnique` solo busca por id; no puede combinar `id` y `usuarioId` salvo que exista una clave compuesta. Se usa `findFirst` con ambos campos, o `updateMany`/`deleteMany` con `where` que incluye `usuarioId`.

### “¿Por qué el backend valida el límite si el frontend ya avisa?”

Porque el frontend puede estar desactualizado, se puede llamar a la API directamente o dos pestañas pueden competir. El servidor es la fuente de verdad. El aviso del frontend es UX; la validación del backend es integridad.

### “¿Por qué el aviso por categoría se hace en el cliente y no solo en el servidor?”

Porque el servidor solo devuelve 422 al guardar; el cliente necesita avisar antes y explicar el exceso. El cliente consulta los presupuestos por categoría y calcula el exceso; el servidor vuelve a validar el límite general al guardar.

### “¿Por qué hay dos tipos de límite?”

El límite mensual general controla el total del mes. El presupuesto por categoría controla una categoría. El primero bloquea el guardado con 422; el segundo se usa para el aviso preventivo por categoría. Son reglas distintas.

### “¿Por qué `_peticion` en movimientos?”

Porque el buscador puede disparar varias peticiones. Si la primera tarda más que la segunda, no debe sobrescribir la lista más nueva. El contador permite descartar respuestas viejas.

### “¿Por qué `Timer` de 400 ms?”

Para no consultar en cada tecla. Es un debounce: espera a que la persona deje de escribir y luego busca. Mejora rendimiento y reduce carga del servidor.

### “¿Por qué usas `mounted` después de un `await`?”

Porque la pantalla puede haberse cerrado mientras la petición estaba en vuelo. Llamar a `setState` o `Navigator` después de eso lanza error. `mounted` verifica que el estado siga en el árbol.

### “¿Por qué `unawaited`?”

Para indicar que una llamada asíncrona se lanza sin esperar el resultado, por ejemplo analítica o eliminación de cuenta desde un menú. No se necesita bloquear la UI; `unawaited` deja explícita la intención.

### “¿Por qué `PopScope`?”

Para interceptar el botón atrás del sistema y mostrar el diálogo de cambios sin guardar. Sin eso, el usuario podría perder datos por un gesto accidental.

### “¿Por qué no hay un `dispose` del controlador en el diálogo de monto?”

Porque el controlador se crea para un diálogo que puede seguir animándose después de devolver el resultado. Liberarlo inmediatamente producía “TextEditingController used after being disposed”. Se dejó vivo con el diálogo; es un costo pequeño frente al crash.

### “¿Por qué el token no es JWT?”

Porque se guarda una sesión en base de datos y se puede revocar de inmediato. Un JWT firmado no se revoca fácilmente sin una lista negra. Para este alcance, un token opaco es más simple y seguro de invalidar.

### “¿Por qué el historial usa 50 eventos?”

Para limitar la respuesta y no cargar años de actividad en una sola pantalla. El historial es una vista reciente; si se necesita más, se puede paginar.

### “¿Por qué `armarHistorial` recibe `hoy`?”

Para que sea una función pura y testeable. Si tomara `new Date()` internamente, los tests dependerían del día real y serían frágiles.

### “¿Por qué las fechas se guardan como `DATE` y no `TIMESTAMP`?”

Porque un movimiento es de un día, no de una hora exacta. Guardar solo fecha evita problemas de zona horaria y hace que los rangos mensuales sean claros.

### “¿Por qué `sumarFrecuencia` usa UTC?”

Porque el servidor puede estar en otra zona horaria. Usar UTC evita que un movimiento del día 1 se convierta en el último día del mes anterior por un desfase.

### “¿Por qué el registro devuelve 409 y no 400?”

409 Conflict es el código correcto para un recurso que ya existe (correo duplicado). 400 sería un formato inválido. El frontend muestra el mensaje del servidor.

### “¿Qué pasa si el usuario borra su cuenta?”

Se borra el usuario y, por `onDelete: Cascade`, sus sesiones, movimientos, metas, presupuestos, eventos y recuperaciones. Antes puede exportar sus datos en JSON. La contraseña se pide otra vez.

### “¿Qué pasa si se cae la red al cerrar sesión?”

`cerrarSesion` captura `ErrorAcceso` y borra el token local igual. La persona no queda atrapada en una sesión que no puede cerrar.

### “¿Qué pasa si se cae la red al abrir la app?”

`PantallaArranque` no asume que no hay sesión: muestra “No se pudo conectar” y permite reintentar. Es una decisión de UX para no expulsar por un fallo temporal.

### “¿Qué pasa si el servidor responde 422 al guardar un gasto?”

El frontend no muestra un SnackBar genérico: guarda el mensaje en `_bloqueoLimite` y muestra un recuadro con “Cambiar monto” y “Subir límite”. El 422 se trata distinto de un error normal.

### “¿Qué pasa si el usuario intenta editar un movimiento pagado?”

El monto está bloqueado en la UI y, si se fuerza la petición, el backend rechaza el cambio con 409. La regla está en el modelo, en el formulario y en el `WHERE` del servidor; tres capas.

### “¿Por qué la app usa `SharedPreferences` para el token?”

Porque es un prototipo y se necesita persistencia simple entre sesiones. En producción se evaluaría `flutter_secure_storage` para proteger mejor el token.

---

## 9. Preguntas sobre pruebas (post-fork)

### `test/helpers/fake_api_server.dart`

#### `FakeApiServer` — línea 37

```dart
class FakeApiServer {}
```


**Qué hace:**  
Levanta un `HttpServer` local en un puerto aleatorio, inyecta `API_BASE_URL` en `dotenv` y responde JSON según un `handler` configurable. Permite probar servicios y pantallas sin backend real.

#### `_procesar` — línea 54

```dart
Future<void> _procesar(HttpRequest request) {}
```


**Qué hace:**  
Lee el cuerpo, construye un `ApiRequest`, llama al handler y escribe la respuesta JSON. Si el handler falla, responde 500. Captura errores de conexión para que el cierre del servidor no rompa el test.

#### `esperarHasta` — línea 84

```dart
Future<void> esperarHasta(WidgetTester tester, bool Function() condicion, { int intentos = 60 }) {}
```


**Qué hace:**  
Avanza el test con `runAsync` y `pump` hasta que una condición se cumpla o se agoten los intentos. Se usa porque las peticiones HTTP reales necesitan tiempo real y `pumpAndSettle` puede quedarse esperando un spinner.

### `test/servicios_test.dart`

**Qué prueba:**  
Todos los servicios contra un servidor falso: login, token, perfil, movimientos, límites, metas, historial, cuenta y analítica. También prueba errores 401, 500, falta de conexión y validaciones.

### `test/pantalla_nuevo_movimiento_test.dart`

**Qué prueba:**  
Validaciones del formulario, aviso por categoría, confirmación/cancelación, gasto, ingreso, recurrencia, edición, monto bloqueado, 422, error 500, sesión expirada y cambios sin guardar.

### `test/pantalla_movimientos_test.dart`

**Qué prueba:**  
Lista, agrupación, chips, búsqueda, filtros, pago, eliminación, edición, navegación, cierre de sesión, eliminación de cuenta, estados vacíos y errores.

### `test/pantalla_limite_test.dart`

**Qué prueba:**  
Estados de categorías, guardado general, validación, edición de categoría, navegación de meses, límite nulo, error de red y sesión expirada.

### `test/pantalla_detalle_meta_test.dart`

**Qué prueba:**  
Asignar, retirar, transferir, validaciones de monto, falta de metas destino, errores, recarga y sesión expirada.

### `test/pantallas_secundarias_test.dart`

**Qué prueba:**  
Historial, Mis datos, Metas y Analítica: render, filtros, descarga, reintentos, sesión y estados vacíos.

### `test/modelos_extra_test.dart`

**Qué prueba:**  
Parseo de JSON, valores por defecto, transiciones de estado, edición, filtros, presupuestos, metas y eventos.

---

## 10. Plan de defensa si te preguntan algo que no sabes

1. **No inventes.** Di: “Esa línea no la recuerdo de memoria; déjeme ubicar la función.”
2. **Lee el nombre de la función y los parámetros.** Eso ya te dice el 60 %.
3. **Busca el `return` o el `await` principal.** Ahí está el efecto.
4. **Explica el flujo de negocio, no la sintaxis.** “Esto valida que…”, “esto guarda…”, “esto recarga…”.
5. **Si es una línea de UI:** di qué widget es, qué texto muestra y de qué estado depende.
6. **Si es una línea de test:** di qué caso cubre y qué se espera (`expect`).
7. **Si es una línea original del fork:** aclara: “Esta parte viene del repo base; el cambio del fork se integra en `X`.”

---

## 11. Frases cortas para memorizar

- `exigirSesion`: “Token válido o 401”.
- `POST /movimientos`: “Valida, controla límite, transacción, evento y recurrencia”.
- `POST /pagar`: “Pendiente -> pagado, atómico, siguiente ocurrencia”.
- `PUT /movimientos`: “Pagado solo puede cambiar si el monto es igual”.
- `controlarLimite`: “Mes + límite + gastado -> puede registrar”.
- `POST /metas/asignar`: “Disponible -> reservado, con historial”.
- `transferir`: “Dos metas, dos movimientos, una transacción”.
- `_verificarExcesoCategoria`: “Presupuesto de categoría + gasto nuevo = exceso”.
- `_guardar` (movimiento): “Valida, avisa, crea/edita, navega”.
- `_cargarMovimientos`: “Lista, límite, categorías y metas; descarta respuestas viejas”.
- `_totalesDe`: “Suma lo visible, no todo el servidor”.
- `_elementosLista`: “Carga, vacío o grupos por fecha”.
- `_editarPresupuesto`: “Diálogo de categoría, guarda y recarga”.
- `_pedirMonto`: “Diálogo de monto, valida > 0”.
- `llamar`: “HTTP + token + error de red”.
- `_pedir` (servicios): “Token obligatorio; 401 = sesión expirada”.
- `AnaliticaServicio.track`: “Evento local, falla en silencio”.
- `AppColors`: “Tokens semánticos, cero colores sueltos”.
- `AppButton`: “Un botón, variantes y accesibilidad”.

---

## 12. Anexo: commits y archivos que más conviene repasar

**Backend:**

- `servidor/servidor.js`
- `servidor/metas.js`
- `servidor/presupuestos_reglas.js`
- `servidor/recurrentes.js`
- `servidor/analitica.js`
- `servidor/historial.js`
- `servidor/prisma/schema.prisma`
- `servidor/env.js`
- `servidor/conexion.js`

**Flutter:**

- `lib/pantallas/pantalla_movimientos.dart`
- `lib/pantallas/pantalla_nuevo_movimiento.dart`
- `lib/pantallas/pantalla_limite.dart`
- `lib/pantallas/pantalla_detalle_meta.dart`
- `lib/pantallas/pantalla_metas.dart`
- `lib/pantallas/pantalla_mis_datos.dart`
- `lib/pantallas/pantalla_historial.dart`
- `lib/pantallas/pantalla_analitica.dart`
- `lib/pantallas/pantalla_login.dart`
- `lib/pantallas/pantalla_registro.dart`
- `lib/pantallas/pantalla_recuperar.dart`
- `lib/pantallas/pantalla_arranque.dart`
- `lib/pantallas/pantalla_nueva_meta.dart`
- `lib/modelos/movimiento.dart`
- `lib/modelos/limite.dart`
- `lib/modelos/filtros.dart`
- `lib/modelos/meta_ahorro.dart`
- `lib/modelos/presupuesto_categoria.dart`
- `lib/servicios/servicio_acceso.dart`
- `lib/servicios/servicio_movimientos.dart`
- `lib/servicios/servicio_limite.dart`
- `lib/servicios/servicio_metas.dart`
- `lib/servicios/servicio_cuenta.dart`
- `lib/servicios/analitica.dart`
- `lib/configuracion/tema/app_tokens.dart`
- `lib/widgets/app_button.dart`
- `lib/widgets/campo_texto.dart`
- `lib/widgets/hoja_filtros.dart`

**Pruebas:**

- `test/servicios_test.dart`
- `test/pantalla_nuevo_movimiento_test.dart`
- `test/pantalla_movimientos_test.dart`
- `test/pantalla_limite_test.dart`
- `test/pantalla_detalle_meta_test.dart`
- `test/pantallas_secundarias_test.dart`
- `test/pantallas_inicio_test.dart`
- `test/hoja_filtros_test.dart`
- `test/modelos_extra_test.dart`
- `test/helpers/fake_api_server.dart`

---

## 13. Última recomendación

Si el docente te da una línea y no sabes qué es, no intentes adivinar la sintaxis. Di:

> “Esa línea está dentro de la función `X`, que se encarga de `Y`. Recibe `A`, hace `B` y produce `C`. Si quiere, le explico el flujo completo desde que el usuario toca el botón hasta que se guarda en la base.”

Eso demuestra que entiendes el sistema, aunque no memorices cada línea.
