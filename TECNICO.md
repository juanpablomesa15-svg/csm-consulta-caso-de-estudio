# CSM Consulta · la parte técnica

**Juan Pablo Mesa · Customer Success**

CSM Consulta no es una aplicación: es un *harness* para Claude Code. Le da al agente de cada CSM el contexto, las herramientas, los permisos y las reglas que necesita para responder sobre un cliente con la misma precisión con la que respondía yo. Este documento explica cómo está armado y por qué.

Como el resto del repositorio, no contiene código ni datos de mi empleador.

[← Volver al caso de estudio](README.md)

---

## Cómo está armado

```mermaid
flowchart LR
  U[CSM] --> CC[Claude Code<br/>en su computador]
  subgraph R[Repositorio del asistente]
    I[Instrucciones<br/>24 líneas]
    S[Skill del método]
    RG[10 archivos de reglas<br/>262 reglas]
    H[Herramienta de consulta<br/>Python]
    K[Hooks y permisos]
  end
  CC --> R
  H -->|login de Google<br/>llave pública| DB[(Base del CSM Center<br/>permisos por fila)]
  CC -->|solo si se pide| SA[Subagente] --> DL[Data lake<br/>de la compañía]
```

| Pieza | Qué es | Por qué así |
|---|---|---|
| Instrucciones del proyecto | 24 líneas: usar siempre el método, modo rápido por defecto, solo lectura, qué hacer si no hay sesión | Las mías tienen casi 500 KB. Lo que el agente lee en cada sesión tiene que ser corto: el detalle va en archivos que se cargan cuando el tema lo pide |
| Skill del método | Los pasos de una consulta: identidad del cliente → expediente → números → evidencia con cita → cruzar y responder | Empieza siempre por la ficha, para que ninguna respuesta salga solo de un conector |
| Reglas | 10 archivos por tema (consumo, contratos, finanzas, retención, Health Score, identidad, producto, soporte y fraude, evidencia, método). Cada regla dice cuándo aplica, qué hacer y el caso real que la originó | Sin el caso real, una regla se lee como una opinión y el agente no sabe cuándo aplicarla |
| Referencia | Cómo se calcula el Health Score, cómo se arma un plan de intervención, qué guarda cada tabla | Se consulta, no se carga siempre |
| Herramienta de consulta | Un script de Python de ~900 líneas, solo con la librería estándar | Nada que instalar además de Python |
| Hooks y permisos | Lo que debe pasar siempre, sin depender de que el agente lo recuerde | Ver más abajo |

## La herramienta de consulta

- **Login con Google desde la terminal.** Abre el navegador, recibe el código en un servidor local (flujo OAuth con PKCE), guarda la sesión y la renueva sola. Lee con la llave pública de la app: lo que cada persona ve lo decide la base con permisos por fila, nunca una llave de servicio.
- **`ficha <cliente>`.** Resuelve la identidad por nombre o por identificador, incluidas las cuentas secundarias que facturan bajo otra, y lanza las consultas **en paralelo (8 hilos)**. Arma la ficha completa en unos 2 segundos: consumo de 13 meses, MRR, facturas, comportamiento de pago, Health Score, contrato y ventana de renovación, señales del cliente con su cita, expediente y línea de tiempo.
- **Una consulta que falla no se convierte en un cero.** La ficha trae una lista de avisos con lo que no se pudo leer. Un vacío silencioso se lee como "el cliente no consume", que es justo el error que este asistente existe para evitar.
- **`buscar` y `pieza`.** Buscan fragmentos en toda la evidencia de la cuenta y traen el texto completo de una pieza, para citar con fecha y origen.
- **Una sola escritura.** Guardar el borrador de un plan de intervención, que la base solo acepta del dueño de la cuenta.

## Hooks: lo que no puede depender de la memoria del agente

| Evento | Qué hace |
|---|---|
| Al abrir la sesión | Baja las reglas nuevas. Si falla, avisa y sigue con la versión local |
| Al enviar cada pregunta | Registra el evento y vuelve a sincronizar, en silencio y en cerca de un segundo |
| Al terminar cada respuesta | Registra el evento, así la duración se mide sin pedirle nada al CSM |
| Permisos | Puede correr la herramienta de consulta y la CLI del data lake. **Subir cambios al repositorio está bloqueado** |

Con estos hooks, una regla que escribo hoy le llega a todo el equipo en la siguiente pregunta, y la medición existe aunque nadie se acuerde de reportar nada.

## Distribución

- **Con GitHub**, el hook de inicio hace `git pull`.
- **Sin GitHub**, un instalador de **un solo comando** de PowerShell instala Python, Git y Claude Code si faltan, inicia sesión con Google y baja el paquete desde un almacenamiento privado que solo lo entrega con sesión. El instalador público no trae nada interno.
- **Cada actualización verifica el SHA-256 del paquete** antes de aplicarla.
- **Publicar es parte de cerrar.** Una lección de método que no se sube y se publica no le llega a nadie. Al cerrar cualquier trabajo en la plataforma me pregunto si cambia el método del asistente.

## El ciclo de aprendizaje

```mermaid
flowchart LR
  A[El CSM corrige<br/>al agente en el chat] --> B[El agente registra<br/>la corrección]
  B --> C[La reviso]
  C -->|lección de método| D[Regla nueva<br/>con su caso]
  C -->|dato mal en la base| E[Corrección<br/>en la base]
  D --> F[Push y publicación]
  F --> G[Llega a todos<br/>en la siguiente pregunta]
  E --> G
```

No hay botón de "reportar": los CSMs corrigen al agente como lo harían con un colega. **196 reglas** al lanzamiento, **262** hoy.

El asistente también terminó funcionando como auditor. Un CSM preguntó por un cliente y su agente señaló cuatro datos raros. Los cuatro eran ciertos y tres no eran solo de esa cuenta: una mora falsa que afectaba el Health Score de 53 cuentas (facturas pagadas sin fecha de pago), 229 tickets atribuidos a la cuenta equivocada por coincidencia de nombre y 84 expedientes que nombraban como dueño a una persona que ya había salido.

## Dos modos, elegidos midiendo

Probé cuatro variantes con la misma pregunta real antes de decidir:

| Variante | Tiempo | Resultado |
|---|---|---|
| Solo el data lake de la compañía | 3 min | Buena historia de tickets; sin correos ni tendencia |
| El método con la base propia | 8,5 min | Citas exactas, tendencia y tres errores de datos detectados |
| Las dos en serie | 13,5 min | La más completa, con un error al promediar dos cuentas |
| Ficha + búsqueda + data lake en paralelo | ~9 min | Tendencia correcta; perdió parte de los tickets |

Por eso hay **un modo rápido por defecto** con la base propia y **un análisis profundo** que suma el data lake en paralelo, solo si se pide. El data lake se consulta siempre desde un subagente, para que miles de filas no llenen la conversación. La regla más importante del modo rápido: **no afirmar la ausencia de algo que no se revisó.**

## Medición

- Cada comando, pregunta, respuesta, corrección y análisis profundo queda registrado. **No se guarda el texto de las preguntas.**
- Cada lunes llega un resumen por Telegram.
- Primera semana: **360 preguntas**, mediana de **0,5 min** por respuesta, percentil 90 de **3,4 min**.
- Un error de la propia medición: el resumen leía un máximo de 1.000 eventos ordenados del más viejo al más nuevo y dijo dos veces que nadie había usado el asistente, con 338 y 170 preguntas reales en esas semanas.

## Seguridad

- **Antes de repartir la llave pública verifiqué tabla por tabla** que ninguna de las 189 se pudiera leer sin sesión.
- La herramienta nunca usa una llave de servicio. Cada persona lee con su propio login.
- La medición no guarda el texto de las preguntas y las respuestas no muestran credenciales ni datos personales de usuarios finales.

## Lo que no funcionó antes

Antes de CSM Consulta construí un agente **dentro de la aplicación**: un chat con diez herramientas en n8n, memoria de conversación y búsqueda semántica. Lo retiré por poca adopción y porque sus respuestas eran peores que las del data lake de la compañía.

Lo que sí se adoptó fue el método y las reglas corriendo en el Claude Code de cada persona. El agente ya era bueno; le faltaba contexto, herramientas confiables y una forma de aprender de cada error.

---

[← Volver al caso de estudio](README.md) · [CSM Center: la parte técnica y el método con agentes](https://github.com/juanpablomesa15-svg/csm-center-caso-de-estudio/blob/main/TECNICO.md)
