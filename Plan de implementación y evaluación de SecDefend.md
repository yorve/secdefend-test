SecDefend será una sección de SecNotes para aprender seguridad defensiva en español, desde cero y con práctica, combinando tutoriales breves, recursos claros y casos guiados. La propuesta del piloto es lanzar **un caso jugable gratuito de 10–15 minutos** apoyado por un micro-tutorial integrado y recursos mínimos, comprobar si una persona principiante puede resolverlo por sí sola y usar esa evidencia para decidir si conviene producir más laboratorios y guías. El plan va desde la idea hasta la evaluación; no presupone compras, publicación ni cambios en el resto del blog.

# Idea inicial

**Público principal:** estudiantes y personas que recién comienzan en ciberseguridad y nunca han investigado una alerta. Pueden usar un navegador y leer una tabla, pero no necesitan saber qué es un SOC, conocer jerga de redes, instalar una máquina virtual ni pagar una suscripción.

**Promesa:** «Investiga tu primera alerta y llévate un miniinforme que puedas explicar». La portada responde tres preguntas: qué voy a hacer, cuánto toma y qué me llevo. Botón principal: **Investigar el primer caso**. Incluir un aviso breve visible indicando que todos los datos son 100 % ficticios y tienen fines exclusivamente educativos y defensivos.

**Cuatro piezas, una ruta de aprendizaje:**

- **Laboratorios:** casos cortos de detección, investigación y hardening. Cada caso tiene datos ficticios, un micro-tutorial opcional integrado, pistas, una decisión y solución explicada.

- **Tutoriales y guías breves:** explicaciones paso a paso en lenguaje simple (por ejemplo, cómo leer un registro de inicio de sesión o qué revisar ante un acceso sospechoso), diseñadas para consultarse antes o durante un laboratorio sin abrumar con teoría.

- **Noticias para aprender:** una nota de SecNews reutilizada por semana como máximo, con fuente original y tres partes: qué pasó, qué habría visto un defensor y cómo practicarlo. Se publica solo si lleva a un recurso o tutorial útil.

- **Recursos:** glosario en lenguaje llano, plantilla de línea de tiempo y formato de informe, enlazados justo donde se usan. Empezar con lo mínimo necesario para el Caso 01 y ampliar según las dudas reales.

**Fuera de alcance del piloto:** dominio independiente, cuentas, certificados, máquinas remotas, plataforma de pago propia, anuncios, alertas reales y publicación automática de noticias. El contenido base, los tutoriales y las soluciones serán gratuitos.

# Primer laboratorio

**Caso 01: ¿Fue realmente Camila?** Camila no reconoce un inicio de sesión. En una tabla de cinco filas hay tres intentos fallidos y uno exitoso para su cuenta desde el mismo origen, más un inicio de otra cuenta que sirve de distractor. Se entrega una tabla ficticia con hora, cuenta, origen en formato legible para principiantes (por ejemplo, IP junto a ubicación aproximada o dispositivo) y resultado, sin credenciales ni datos reales.

Antes de la tabla se incluye un **micro-tutorial desplegable de 1 minuto** («¿Primera vez leyendo un registro? Qué mirar en 3 pasos») para que alguien completamente nuevo no dependa de salir a otra página para entender las columnas.

1. **Observa:** identifica los registros de Camila, ordénalos y compara el origen. Pista opcional: fíjate en la cuenta antes de sacar conclusiones.

2. **Decide y explica (en un solo paso):** elige entre *actividad normal*, *compromiso confirmado* o *actividad sospechosa pendiente de confirmación*, y completa tres campos breves con texto guía (*placeholders*): qué observé, qué concluyo y qué verificaría después. Así se evita pedir una doble justificación y se reduce la fricción en móvil. Al terminar, mostrar la solución, la explicación de los distractores y la opción de copiar su miniinforme.

3. **Cierra:** invita a responder tres preguntas breves de retroalimentación o a dejar su correo (mediante una herramienta externa definida) para recibir el siguiente caso. Ambas opciones son voluntarias y aparecen después del resultado, acompañadas del enlace al tutorial relacionado y a la ficha descargable del caso.

**Solución esperada:** la secuencia justifica investigar, pero no identifica a quién estaba detrás del acceso. Un siguiente paso válido es confirmar con Camila por un canal confiable y revisar el dispositivo usado, las sesiones activas o los eventos de verificación en dos pasos (MFA). El glosario y las pistas deben presentar estas ideas en lenguaje cotidiano para que el principiante no quede bloqueado por falta de vocabulario técnico. El intento exitoso no equivale por sí solo a un compromiso confirmado.

# Implementación por fases

| Fase | Trabajo | Entregable y criterio de salida |
| - | - | - |
| 0 · Diseñar (semana 1) | Confirmar nomenclatura definitiva (`SecDefend` vs. `SecDef` y `SecNotes` vs. `SecNote`). Escribir guion, micro-tutorial de 1 minuto, cinco registros legibles para novatos, opciones de respuesta, dos pistas, glosario mínimo y rúbrica. Elegir una guía/tutorial y una noticia existente para enlazar, y definir la herramienta externa para formularios y suscripción. | Prototipo en texto/papel que se pueda recorrer de principio a fin sin explicar de viva voz los pasos. |
| 1 · Construir (semana 2) | Preparar una rama de prueba en SecNotes. Definir integración visual y de navegación (enlace en el menú principal, cabecera o *breadcrumb* propio para diferenciar `/secdefend/` del blog). Construir portada, caso estático y micro-tutorial desplegable con Jekyll, HTML, CSS y JavaScript sencillo, incluyendo controles de teclado, aviso educativo, copia local del informe y enlace a la herramienta de suscripción/feedback. | Vista previa móvil y escritorio. La tabla, el micro-tutorial y las instrucciones siguen siendo legibles sin JavaScript; el ejercicio interactivo funciona con JavaScript. |
| 2 · Probar (semana 3) | Invitar personalmente a cinco principiantes, procurando incluir al menos a dos personas sin formación en TI ni informática para evitar sesgo técnico o de cortesía. Observar primero sin enseñar, anotar bloqueos y aplicar la rúbrica antes de mostrar la solución. | Cinco sesiones o un registro explícito de cuántas faltan. Corregir problemas repetidos y cualquier bloqueo crítico antes de publicar. |
| 3 · Publicar y atraer (semana 4) | Publicar bajo la ruta `/secdefend/` (o la ruta definitiva elegida en Fase 0) tras revisar. Enlazar desde el menú de SecNotes, SecNews y una guía de defensa. Probar una publicación en LinkedIn con un fragmento del caso y enlaces etiquetados. | Enlaces comprobados, eventos de analítica verificados, primera tanda de datos y revisión de qué canal trae personas que empiezan el caso. |
| 4 · Evaluar continuidad (28 días tras publicar) | Revisar el recorrido, las dudas, el costo, el uso de tutoriales/recursos y el interés en la ficha o kit. Priorizar un solo cambio o caso nuevo. | Decisión por escrito: continuar, iterar o pausar, con el dato que respalda la decisión. |

**Responsabilidad:** Yonathan define el alcance y revisa el contenido defensivo; quien implemente y revise trabajará en una rama y entregará una vista previa antes de publicar. La revisión de salida cubre navegación con teclado, lectura en móvil, integración con el menú de SecNotes, micro-tutorial y pistas, flujo unificado de decisión e informe copiable, aviso educativo, ausencia de datos reales, enlaces a fuentes, herramienta externa de suscripción y verificación de los eventos de medición. Para revertir, dejar el lanzamiento en un cambio separado del resto del blog.

# Difusión y operación

**Gancho de lanzamiento:** «Camila dice que no inició sesión. Ves tres intentos fallidos y uno exitoso. ¿Cerrarías la alerta o seguirías investigando?». Mostrar una imagen legible con parte de la evidencia y un único enlace al caso. Probar primero con tu entorno de estudios y LinkedIn; ampliar solo si llegan personas que inician o terminan el ejercicio. No hace falta abrir todas las redes ni producir vídeos desde el día uno.

**Cadencia propuesta después del piloto:** un laboratorio nuevo (con su micro-tutorial y recursos asociados) cada dos a cuatro semanas y, como máximo, una noticia didáctica o guía breve a la semana. La IA ayuda con borradores y simplificación; la revisión humana verifica fechas, alcance, fuente original y utilidad real para principiantes. Si la cadencia no cabe en el tiempo disponible, bajar frecuencia antes que recortar la revisión.

# Evaluación y criterios de decisión

**Aprendizaje, piloto de cinco personas.** Incluir perfiles variados y al menos dos personas ajenas a TI. Dar a todas la misma instrucción: «Investiga y explica qué pasó». Antes de revelar la solución, revisar tres criterios, un punto por cada uno: (1) identifica la secuencia relevante; (2) separa lo sospechoso de lo confirmado; (3) propone una comprobación razonable (valorando el criterio práctico aunque no use jerga técnica como «MFA»). Registrar por sesión: código anónimo, perfil (TI / no TI), completó sí/no, minutos, puntos de rúbrica, si usó el micro-tutorial o las pistas y dónde se atascó. Puede usar las ayudas del producto, pero no recibir la respuesta de quien observa. Preguntas finales: «¿Qué te confundió?», «¿Qué aprendiste?» y «¿Harías otro caso o tutorial? ¿Sobre qué?».

**Uso público.** Documentar qué herramienta de analítica usa SecNotes y configurar solo acciones agregables respetando la privacidad: visita a la portada, apertura del micro-tutorial, inicio de caso, uso de pista, entrega del informe y clic en «próximo caso» o recurso descargable. Usar el identificador del caso y etiquetas de campaña, nunca el texto del informe ni el correo en Analytics. Mantener el informe en el navegador; cualquier suscripción voluntaria o encuesta se gestiona mediante una herramienta externa elegida antes de la Fase 1. Calcular inicio sobre visitas medibles y finalización sobre inicios medibles con la misma unidad (por ejemplo, sesiones únicas en el período). Registrar cuántas sesiones hay antes de interpretar porcentajes y considerar un posible subregistro por bloqueadores de rastreadores, habituales en audiencias técnicas.

| Decisión | Regla propuesta |
| - | - |
| Continuar tras el piloto | Al menos 4 de 5 terminan en 15 minutos y cumplen los tres criterios con las ayudas disponibles (micro-tutorial, glosario y pistas); ningún bloqueo crítico. Construir el Caso 02 de hardening. |
| Iterar | Solo 2 o 3 de 5 cumplen, o dos personas tropiezan en el mismo paso. Corregir el principal bloqueo y repetir con gente nueva. |
| Pausar el lanzamiento | 0 o 1 de 5 cumple, hay un problema de privacidad o el flujo no se puede usar sin ayuda. Resolverlo antes de atraer más gente. |
| Decidir tras la publicación | Si hay menos de 20 inicios medibles, tratarlo como falta de alcance (considerando además el subregistro por bloqueadores), no como rechazo. A partir de 20, usar 60 % de finalización como referencia interna: por debajo, revisar el punto de abandono; por encima, explorar un segundo caso si el aprendizaje se mantiene y cabe en el presupuesto. |

Estas metas sirven para decidir qué probar después; cinco personas permiten detectar problemas de diseño, no estimar cómo reaccionará todo el público. Si llegan lectores pero pocos inician, ajustar el gancho o la portada. Si empiezan pero no completan, ajustar el laboratorio o el micro-tutorial. Si completan sin aprender a justificar, mejorar las pistas, el glosario y la devolución.

# Autosostenibilidad

**Piloto con el sitio actual y sin nuevos costos fijos.** Separar cada mes el gasto efectivo en API, dominio si se compra, cobros de plataforma si hay ventas, y horas de trabajo. Los US$5 informados se anotan según el comprobante: si eran saldo prepago, el costo de cada edición es el consumo real, no la recarga completa. El dominio del blog es una decisión separada y no bloquea el piloto.

**Primer recurso e interés comercial (alineados por tema):**
- **En el Caso 01 (investigación):** ofrecer una ficha gratuita alineada con el ejercicio (por ejemplo, un *checklist* de verificación ante accesos sospechosos y plantilla de miniinforme) para medir qué recursos prácticos valoran más los principiantes.
- **En el Caso 02 (hardening):** mostrar una ficha gratuita de hardening y medir interés en un kit ampliado antes de producirlo. El kit incluiría plantillas editables, evidencias de ejemplo e informes resueltos; los laboratorios, tutoriales y soluciones básicas seguirían abiertos. Precio de prueba propuesto: **$4.990 CLP**, sin asumir ventas ni comisiones. No abrir una tienda en el sitio ni cobrar hasta definir precio final, entrega y plataforma externa.

**Punto de equilibrio mensual:** ingresos netos del kit ≥ dominio anual dividido por 12 + consumo real de API + otros costos fijos. Ingreso neto = cobros menos comisiones, devoluciones e impuestos aplicables. Medir también horas por caso: cubrir gastos de caja no significa todavía que el trabajo se pague solo. Para llamar al proyecto autosostenible en caja, pedir tres meses seguidos cubriendo los costos; si no se alcanza, reducir frecuencia y gasto antes de añadir suscripciones.

# Primeros pasos

- [ ] Confirmar la nomenclatura definitiva (`SecDefend` vs. `SecDef` y `SecNotes` vs. `SecNote`) y la ruta en el sitio.

- [ ] Validar el alcance del piloto: un caso jugable, un micro-tutorial integrado, una guía/noticia didáctica y dos recursos base (glosario y plantilla de informe).

- [ ] Elegir la herramienta externa para capturar respuestas breves y suscripciones al «siguiente caso», y documentar la analítica activa en SecNotes.

- [ ] Escribir los cinco registros ficticios en formato legible para principiantes, el micro-tutorial de 1 minuto, la pregunta unificada de decisión/informe y la rúbrica.

- [ ] Probar el caso en texto con una persona sin experiencia previa en alertas que no haya visto la solución.

- [ ] Convertirlo en una vista previa navegable integrada en SecNotes y probarlo con cinco principiantes (incluyendo al menos dos personas ajenas a TI).

- [ ] Aplicar la regla de decisión antes de publicar, pagar un dominio aparte o construir un kit ampliado.
