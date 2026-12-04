# CSM Consulta · caso de estudio

**Juan Pablo Mesa · Customer Success**

CSM Consulta es un asistente para que cualquier persona del equipo de Customer Success pregunte por un cliente en lenguaje natural y reciba una respuesta exacta, con la fecha y la fuente de cada dato. Corre sobre Claude Code y lee la base de datos de [CSM Center](https://github.com/juanpablomesa15-svg/csm-center-caso-de-estudio), la plataforma de Customer Success que construí en mi rol actual en una empresa SaaS de identidad digital en Latinoamérica. Lo lancé en octubre de 2026 y desde entonces lo usa todo el equipo.

> **Sobre este repositorio.** Es un caso de estudio. No contiene el código, los datos ni la configuración de mi empleador: el texto explica el problema, las decisiones y lo que medí. La consulta que aparece en el video y en las imágenes es una **recreación con un cliente ficticio**.

▶ **[Video: cómo funciona por dentro (1:44)](video/csm-consulta-por-dentro.mp4)**

🛠 **[La parte técnica: arquitectura, herramientas y cómo trabajé con agentes de IA](TECNICO.md)**

![Una consulta, recreada con un cliente ficticio](docs/consulta.png)

---

## Logros en números

- **Lo usa todo el equipo de Customer Success:** 360 preguntas en la primera semana.
- **Mediana de 0,5 minutos por respuesta** (percentil 90: 3,4 minutos).
- **262 reglas en 10 temas aprendidas de errores reales**; eran 196 el día del lanzamiento.
- **La ficha completa de una cuenta en unos 2 segundos**, con las consultas en paralelo.
- **Instalación con un solo comando, sin GitHub.** Una regla nueva le llega a todo el equipo en su siguiente pregunta.
- **0 de 189 tablas legibles sin sesión**, verificado tabla por tabla antes de repartir la llave pública.
- **Funcionó también como auditor:** una sola pregunta de un CSM destapó una mora falsa que afectaba a 53 cuentas y 229 tickets atribuidos a la cuenta equivocada.
- **Cuatro diseños medidos con la misma pregunta real** antes de elegir el definitivo, de 3 a 13,5 minutos por respuesta.

## El problema

Al principio, solo yo podía preguntarle a la IA por un cliente y recibir una respuesta en la que se pudiera confiar. Sin esa base, una respuesta sale rápida y convincente, pero con errores difíciles de ver: un consumo en cero porque el cliente factura con otro identificador, un correo viejo que aparecía como reciente, un contacto que ya no trabaja en la cuenta.

La diferencia no estaba en el modelo. Estaba en tres cosas que yo tenía y el resto del equipo no:

1. **La evidencia completa** de cada cuenta: consumo, facturas, Health Score, contrato, correos, tickets y reuniones, ya anclados a la cuenta correcta.
2. **Un método que obliga a verificar:** ningún dato sin su fuente y su fecha.
3. **Reglas escritas a partir de errores reales:** cada vez que una respuesta salía mal, quedaba escrito por qué y cómo evitarlo.

Como todo eso ya estaba escrito, se podía empaquetar.

## Qué construí

Un repositorio con tres piezas que cada persona abre con Claude Code:

| Pieza | Qué hace |
|---|---|
| **Método** | Instrucciones paso a paso para el agente: identidad del cliente → expediente → números → evidencia con cita → cruzar y responder. Empieza siempre por la ficha de la cuenta. |
| **Reglas** | 262 reglas en 10 temas (consumo, contratos, evidencia y fuentes, finanzas, retención, Health Score, identidad, método, producto, soporte y fraude). Cada una dice cuándo aplica, qué hacer y el caso real que la originó. Empezó con 196 el día del lanzamiento. |
| **Herramienta de consulta** | Un script en Python que lee la base con el login de Google de cada persona. En unos dos segundos arma la ficha completa de una cuenta, con las consultas en paralelo. |

![Un repositorio, tres piezas](docs/piezas.png)

### La ficha de una cuenta

Un solo comando reúne lo que antes había que buscar en varias pantallas:

- todos los identificadores de la cuenta, incluidas las cuentas secundarias que facturan bajo otra;
- consumo de 13 meses, total y por identificador;
- MRR, facturas abiertas y comportamiento de pago;
- Health Score con su lectura, contrato vigente y la ventana de renovación;
- lo que dijo el cliente, **con la cita literal** y su fecha;
- un resumen del expediente y las entradas recientes de su línea de tiempo.

Si una de las consultas internas falla, la ficha lo dice en una lista de avisos en lugar de devolver un vacío que parezca un cero.

## Cómo responde

- **Modo rápido, por defecto.** La ficha más una búsqueda en toda la evidencia de la cuenta. La regla más importante de este modo: **no afirmar la ausencia de algo que no revisó.** Si no miró los tickets viejos, lo dice y ofrece el análisis profundo.
- **Análisis profundo, solo si se pide.** Suma la historia completa de tickets y documentos del data lake de la compañía, en paralelo con la ficha. Toma de 8 a 10 minutos.

La decisión salió de medir cuatro variantes con la misma pregunta real:

| Variante | Tiempo | Resultado |
|---|---|---|
| Solo el data lake de la compañía | 3 min | Buena historia de tickets, pero sin correos, sin tendencia y sin plan |
| El método, sin el data lake | 8,5 min | Muy precisa: citas, tendencia por cuenta y tres errores de datos detectados |
| Las dos en serie | 13,5 min | La más completa, con un error de interpretación al promediar dos cuentas |
| Ficha + búsqueda + data lake en paralelo | ~9 min | Tendencia correcta, pero perdió parte de la historia de tickets |

Ninguna fuente tenía todo: la base del CSM Center aporta los correos, las transcripciones completas, la facturación y las reglas; el data lake aporta la historia completa de tickets y documentos. Por eso el modo rápido usa lo propio y el profundo suma lo demás.

## Cada error se vuelve una regla

Los usuarios no tienen un botón para reportar: corrigen al agente en el chat, como lo harían con un colega. El agente registra cada corrección en una línea, yo la reviso y, si es una lección de método, entra como regla con su caso.

![Cada error se vuelve una regla](docs/aprende.png)

Las reglas les llegan solas a todos:

- El repositorio se sincroniza **al abrir cada sesión y en cada pregunta**, en silencio y en cerca de un segundo.
- Quien no usa GitHub lo instala con **un solo comando** de PowerShell: instala lo que falte, inicia sesión con Google y baja el paquete desde un almacenamiento privado que solo entrega con sesión. Las actualizaciones verifican la huella del paquete antes de aplicarlo.
- Los usuarios no pueden publicar cambios: subir al repositorio está bloqueado en su configuración.

## Seguridad y privacidad

- **Solo lectura, con la identidad de cada persona.** La herramienta usa el login de Google de quien pregunta y una llave pública. Nunca una llave de servicio: lo que cada persona ve lo decide la base con permisos por fila.
- **Antes de repartir la llave pública verifiqué tabla por tabla** que ninguna se pudiera leer sin sesión.
- **Una sola escritura:** guardar el borrador de un plan de intervención, que la base solo acepta del dueño de la cuenta.
- **La medición no guarda el texto de las preguntas.** Registra el comando, la duración, los avisos y las correcciones.

## Medido sin pedirle nada al equipo

Cada comando, cada pregunta y cada corrección quedan registrados, y cada lunes llega un resumen por Telegram.

| Primera semana | |
|---|---|
| Preguntas respondidas | 360 |
| Mediana por respuesta | 0,5 min |
| Percentil 90 | 3,4 min |
| Respuestas de más de 6 min | 5% |

Dos lecciones de la medición:

- **Un reporte que dice "nadie lo usó" hay que verificarlo.** Dos resúmenes semanales dijeron que nadie había usado el asistente en semanas con 338 y 170 preguntas reales: la consulta leía un máximo de 1.000 eventos ordenados del más viejo al más nuevo y se quedaba sin ver la semana del reporte.
- **Un instalador se prueba también en el camino de instalar.** El primer instalador se probó en una máquina que ya tenía todo, y tenía cuatro defectos que solo salían al instalar algo o al iniciar sesión por primera vez. Salieron uno por uno con las primeras instalaciones reales.

## Cómo se construyó

| Fecha | Qué salió |
|---|---|
| Oct 2026 · semana 1 | Repositorio, método, 196 reglas destiladas de mis notas y la herramienta de consulta |
| Oct 2026 · semana 1 | Instalación de un solo comando, sin GitHub |
| Oct 2026 · semana 2 | Borradores de planes de intervención desde la consulta |
| Oct-nov 2026 | Reglas nuevas desde las correcciones del equipo: 262 al cierre |

Lo construí con **Claude Code como copiloto**. Yo definí el método y las reglas a partir de los errores que fui encontrando, validé cada número contra su fuente y decidí qué salía; Claude Code escribió buena parte del código y documentó cada decisión. Cómo está armado el harness (instrucciones, skill, reglas, hooks, permisos y distribución) está en [TECNICO.md](TECNICO.md).

**Stack:** Claude Code (skills y hooks) · Python · Postgres / Supabase con permisos por fila · login con Google · PowerShell · Git · Telegram.

## Qué haría distinto

- Probar el instalador desde una máquina limpia antes de repartirlo.
- Medir la precisión de las respuestas con un banco de preguntas fijo, no solo con las correcciones.
- Llevar la historia completa de tickets a la base propia para depender menos del análisis profundo.

## Contenido del repositorio

| Ruta | Qué es |
|---|---|
| `TECNICO.md` | La parte técnica: cómo está armado el harness, la herramienta de consulta, los hooks, la distribución y el ciclo de aprendizaje |
| `video/csm-consulta-por-dentro.mp4` | El video |
| `video/escenas.html` | Las escenas del video: una página que se dibuja cuadro a cuadro |
| `video/guion.json`, `video/voz.py` | El guion y la narración (voz sintética multilingüe, edge-tts) |
| `video/render.cjs` | Render cuadro a cuadro con Playwright y ffmpeg |
| `docs/` | Imágenes de este README |

El cliente, las cifras de la cuenta y las citas que aparecen en la consulta son **ficticios**. Las cifras de uso y de reglas son las reales del proyecto.
