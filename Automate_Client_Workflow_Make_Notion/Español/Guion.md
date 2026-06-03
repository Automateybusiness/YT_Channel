# Guion — Video #06 (Español)
# "Cómo automaticé toda mi gestión de clientes con Make + Notion (números reales)"
# Duración: 18–20 min | Voz: Antoni | ElevenLabs Turbo v2.5 | Velocidad: 0.92x
# Español neutro latinoamericano — adaptación, no traducción literal

---

## SEGMENTO 1 — GANCHO (0:00–1:30)

[VISUAL: Grabación de pantalla — escenario de Make.com corriendo en tiempo real. El trigger se activa, los módulos se encienden uno a uno, palomitas verdes en cascada.]
[TEXTO EN PANTALLA: "MIRA ESTO CORRER EN TIEMPO REAL"]

[VOZ]
Espera. Observa esto cinco segundos.

[PANTALLA: Pausa en el escenario ejecutándose — módulos iluminándose en secuencia]

[VOZ]
Un cliente acaba de llenar un formulario. Y sin que yo hiciera nada — su perfil ya está creado en Notion, un correo de bienvenida ya llegó a su bandeja, su portal de cliente está activo, y yo ya puedo empezar a trabajar.

[TEXTO EN PANTALLA: "0 minutos de configuración manual. 0 clics de mi parte."]

[VISUAL: Zoom al workspace de Notion — el perfil del cliente aparece recién creado con todos los campos llenos]

[VOZ]
Todo ese proceso — lo que antes me tomaba 45 minutos por cliente — ahora Make y Notion lo hacen en unos 11 segundos.

[TEXTO EN PANTALLA: "45 min → 11 segundos"]

[VOZ]
En este video te voy a mostrar exactamente cómo construí este sistema. Cuatro automatizaciones. Configuración real. Números reales. Y al final, vas a poder copiarlo para tu propio flujo de clientes — aunque nunca hayas usado Make o Notion antes.

[BROLL: Cortes rápidos — dashboard de Make, base de datos de clientes en Notion, bandeja de entrada con el correo de bienvenida, pantalla de cierre de proyecto]

[VOZ]
Vamos a entrarle.

---

## SEGMENTO 2 — EL PROBLEMA (1:30–3:30)

[VISUAL: Pantalla dividida — calendario repleto de reuniones a la izquierda, lista de tareas administrativas manuales resaltadas en rojo a la derecha]

[VOZ]
Aquí está la verdad incómoda de manejar un negocio freelance o una agencia pequeña: el trabajo en sí quizás ocupa el 60% de tu tiempo. ¿El otro 40%? Administración.

[TEXTO EN PANTALLA: "El impuesto administrativo: ~40% de tu tiempo"]

[VOZ]
Cada vez que entra un nuevo cliente, tienes que crear su carpeta, mandar el correo de bienvenida, configurar su tablero de proyecto, agregarlo al CRM, coordinar la llamada inicial — y la mitad de las veces, algo se olvida o se hace diferente cada vez.

[VISUAL: Workspace de Notion desorganizado — páginas de clientes inconsistentes, campos faltantes, formatos diferentes]

[VOZ]
Yo estaba gastando entre 8 y 12 horas al mes solo en administración de clientes. Con apenas cinco clientes. Eso no escala. Eso no es sostenible.

[TEXTO EN PANTALLA: "8–12 hrs/mes en admin — con solo 5 clientes"]

[VOZ]
Y si cobras $50 la hora — que es honestamente el piso para la mayoría de freelancers — eso son entre $400 y $600 al mes en tiempo facturable que estás quemando en tareas repetitivas.

[TEXTO EN PANTALLA: "$400–$600/mes en horas facturables perdidas"]

[VOZ]
Así que decidí resolverlo. Y te voy a mostrar exactamente qué construí — y los números reales del otro lado.

---

## SEGMENTO 3 — VISTA GENERAL DEL SISTEMA (3:30–5:30)

[VISUAL: Diapositiva con diagrama limpio — cuatro cajas conectadas: Automatización 1, 2, 3, 4 con flechas entre ellas]
[TEXTO EN PANTALLA: "EL SISTEMA DE 4 AUTOMATIZACIONES"]

[VOZ]
Antes de entrar en detalle, aquí está el panorama completo.

[PANTALLA: El diagrama se anima — caja 1 se ilumina]

[VOZ]
Automatización uno: un cliente llena tu formulario de contacto. Make lo detecta al instante y construye todo su perfil en Notion. Sin copiar y pegar. Sin entrada manual.

[PANTALLA: Caja 2 se ilumina]

[VOZ]
Automatización dos: en el momento en que ese perfil de Notion se crea, Make envía automáticamente un correo de bienvenida personalizado — con el nombre del cliente, los detalles del proyecto, y sus próximos pasos.

[PANTALLA: Caja 3 se ilumina]

[VOZ]
Automatización tres: Notion genera automáticamente un portal compartido para el cliente — una página dedicada donde puede ver el avance de su proyecto en tiempo real.

[PANTALLA: Caja 4 se ilumina]

[VOZ]
Automatización cuatro: cuando el proyecto cierra, Make archiva todo — archivos, notas, comunicaciones — y genera un reporte de proyecto que puedes enviar o guardar.

[VISUAL: Dashboard de Make con los cuatro escenarios listados y activos]

[VOZ]
Todo esto corre en el plan gratuito de Make para las primeras 1,000 operaciones al mes, y el plan gratuito de Notion maneja toda la base de datos. Costo del stack al empezar: cero dólares.

[TEXTO EN PANTALLA: "Costo inicial: $0 | Escala a ~$17/mes con planes pagos"]

[VOZ]
Cuando escalas con el plan pago de Make y Notion Plus, estás hablando de unos $17 al mes en total. Al final del video te explico el ROI — porque los números son bastante absurdos.

---

## SEGMENTO 4 — AUTOMATIZACIÓN 1: Formulario → Perfil en Notion (5:30–8:30)

[VISUAL: Grabación de pantalla — Make.com, pantalla de creación de nuevo escenario]
[TEXTO EN PANTALLA: "AUTOMATIZACIÓN 1: Formulario → Perfil en Notion"]

[VOZ]
Muy bien, vamos a construir esto. Abre Make.com y crea un nuevo escenario.

[PANTALLA: Clic en "Create a new scenario" → barra de búsqueda → escribir "Typeform"]

[VOZ]
El trigger va a ser la herramienta de formularios que uses. Yo uso Typeform aquí, pero funciona exactamente igual con Google Forms, Jotform o Tally. Misma lógica, diferente conexión.

[PANTALLA: Seleccionar Typeform → "Watch Responses" → conectar cuenta → seleccionar el formulario de contacto]

[VOZ]
Conecta tu cuenta de Typeform, selecciona tu formulario de intake, y configura el trigger para detectar nuevas respuestas. Make ya está escuchando. Cualquier envío nuevo dispara el escenario al instante.

[PANTALLA: Clic en "+" → buscar "Notion" → seleccionar "Create a Database Item"]

[VOZ]
Ahora agrega un módulo de Notion. Busca Notion y selecciona "Create a Database Item."

[PANTALLA: Conectar cuenta de Notion → seleccionar la base de datos "Clientes"]

[VOZ]
Conecta tu cuenta de Notion y apunta hacia tu base de datos de Clientes. Aquí viene la parte clave: el mapeo de campos.

[PANTALLA: Interfaz de mapeo — lado izquierdo: respuestas de Typeform. Lado derecho: propiedades de Notion. Mapear: Respuesta 1 → "Nombre" (Título), Respuesta 2 → "Email", Respuesta 3 → "Tipo de Proyecto" (Select), Respuesta 4 → "Presupuesto" (Number), Respuesta 5 → "Fecha de Inicio" (Date)]

[VOZ]
Mapeas cada respuesta del formulario a la propiedad correspondiente en Notion. Nombre, correo, tipo de proyecto, presupuesto, fecha de inicio — toda la información fluye directamente del formulario al campo correcto. Sin copiar. Nunca más.

[TEXTO EN PANTALLA: "Configúralo una vez. Nunca más lo repites."]

[PANTALLA: Agregar segundo módulo de Notion → "Create a Page" → Parent: el item recién creado → Título: nombre del cliente]

[VOZ]
Luego agrega otro módulo de Notion para crear una sub-página dentro de ese registro. Esta se convierte en el workspace personal del cliente — donde van a vivir sus notas de proyecto, entregables y comunicaciones.

[PANTALLA: Clic en "Run once" → datos de prueba: Nombre: Laura Mendoza | Email: laura@ejemplo.com | Tipo de Proyecto: Identidad de Marca | Presupuesto: 2500 | Fecha de Inicio: 15 de junio]

[VOZ]
Vamos a probarlo. Envío datos de prueba — Laura Mendoza, proyecto de identidad de marca, presupuesto de $2,500.

[PANTALLA: El escenario corre — módulos se vuelven verdes uno a uno → corte a Notion donde el perfil de Laura Mendoza aparece]

[VOZ]
Y listo. Laura Mendoza ya está en Notion. Todos los campos llenos. Su página de workspace creada. En aproximadamente tres segundos.

[TEXTO EN PANTALLA: "3 segundos. Completamente automatizado."]

---

## SEGMENTO 5 — AUTOMATIZACIÓN 2: Correo de Bienvenida (8:30–11:00)

[VISUAL: Continuar en Make — misma pantalla, agregando módulos después de los de Notion]
[TEXTO EN PANTALLA: "AUTOMATIZACIÓN 2: Correo de Bienvenida Personalizado"]

[VOZ]
La automatización dos se construye sobre lo que acabamos de configurar. Después de que Notion crea el perfil del cliente, Make dispara inmediatamente un correo de bienvenida personalizado — de forma automática.

[PANTALLA: En el mismo escenario, clic en "+" después del último módulo de Notion → buscar "Gmail" → seleccionar "Send an Email"]

[VOZ]
Después de tus módulos de Notion, agrega un módulo de correo. Yo uso Gmail aquí, pero SendGrid, Mailgun o cualquier conexión SMTP funciona igual.

[PANTALLA: Configurar el módulo — campo "To": mapear el email de Typeform. Asunto: "Bienvenido/a al equipo, " + variable del nombre del cliente]

[VOZ]
Mapea el campo "Para" al correo del cliente desde el formulario. Para el asunto, combinas texto fijo con una variable dinámica — "Bienvenida al equipo, Laura" — personalizado para cada cliente, automáticamente.

[PANTALLA: Cuerpo del correo con variables resaltadas en amarillo: nombre del cliente, tipo de proyecto, fecha de inicio, link al portal]

[VOZ]
El cuerpo del correo es una plantilla con variables. Su nombre, el tipo de proyecto, la fecha de inicio, y el enlace al portal de cliente — que construimos en el siguiente paso. Make sustituye los valores reales para cada nuevo cliente.

[PANTALLA: Vista previa del correo — profesional, personalizado, con el nombre de Laura y los detalles de su proyecto]

[BROLL: Pantalla de celular — llega la notificación del correo, el usuario lo abre y ve el correo personalizado]

[VOZ]
La experiencia del cliente: llenan el formulario, y en menos de 60 segundos tienen un correo profesional y personalizado en su bandeja. Ese es el tipo de primera impresión que genera confianza antes de haber hablado una sola vez.

[TEXTO EN PANTALLA: "Formulario → correo de bienvenida en < 60 segundos"]

[VOZ]
No más "te mando los detalles en un momento." No más copiar y pegar tu plantilla. Simplemente sucede.

---

## SEGMENTO 6 — AUTOMATIZACIÓN 3: Portal de Cliente en Notion (11:00–13:30)

[VISUAL: Workspace de Notion — página de portal de cliente bien estructurada]
[TEXTO EN PANTALLA: "AUTOMATIZACIÓN 3: Portal de Cliente Generado Automáticamente"]

[VOZ]
Esta es mi parte favorita del sistema. Cuando se crea un nuevo registro en tu base de datos de Notion, Notion genera automáticamente un portal estructurado que el cliente puede ver e interactuar con.

[PANTALLA: Abrir Notion → base de datos de Clientes → entrar al registro de Laura Mendoza → mostrar el portal con secciones: Resumen del Proyecto, Entregables, Cronograma, Bitácora de Comunicación, Archivos]

[VOZ]
Así se ve el portal desde adentro. Resumen del proyecto arriba, una lista de entregables, un cronograma, la bitácora de comunicación, y la sección de archivos. Todo lo que el cliente necesita para estar al tanto — sin tener que preguntarte nada.

[PANTALLA: Menú de tres puntos en la base de datos → "Templates" → mostrar la plantilla de portal → explicar que se aplica automáticamente a cada nuevo registro]

[VOZ]
Esto lo configuras una sola vez como plantilla de la base de datos de Notion. Cada vez que Make crea un nuevo registro de cliente, Notion aplica la plantilla automáticamente. Todos los portales quedan idénticos, consistentes y profesionales — sin importar qué cliente sea.

[PANTALLA: Dentro de la página de portal de Laura → clic en "Share" → activar "Share to web" → copiar el enlace]

[VOZ]
Para darle acceso al cliente, haces clic en Compartir y lo invitas directamente por correo — obtiene una cuenta gratuita de Notion — o activas "Share to web" para un enlace público de solo lectura que puede guardar en favoritos.

[PANTALLA: Volver a Make → módulo del correo de bienvenida → pegar el enlace del portal en el cuerpo del correo]

[VOZ]
Y ese enlace del portal es exactamente lo que va en el correo de bienvenida de la Automatización Dos. El cliente recibe el correo, hace clic en el enlace, y ya está viendo su portal de proyecto en tiempo real.

[TEXTO EN PANTALLA: "Formulario → Perfil → Portal → Correo: todo en menos de 90 segundos"]

[VOZ]
De la entrega del formulario al portal de cliente activo y compartido: menos de 90 segundos. Antes eso me tomaba 40 minutos.

[TEXTO EN PANTALLA: "40 minutos → 90 segundos"]

---

## SEGMENTO 7 — CTA A MITAD DEL VIDEO (13:30–14:00)

[VISUAL: Imagen congelada del escenario de Make con todos los módulos conectados]
[TEXTO EN PANTALLA: "¿QUIERES EL SISTEMA LISTO PARA USAR?"]

[VOZ]
Pausa rápida. Si quieres saltarte la parte de construirlo tú mismo y simplemente tener todo el sistema listo para importar — el blueprint del escenario de Make, las plantillas de Notion, la secuencia de correos, y la guía de configuración paso a paso — lo empaqué todo junto.

[TEXTO EN PANTALLA: "Pack Make + Notion — $67 | Enlace en la descripción"]

[VOZ]
Son $67, el enlace está en la descripción. Todo pre-construido, listo para conectar tus cuentas y arrancar. Bien — terminemos con la cuarta automatización.

---

## SEGMENTO 8 — AUTOMATIZACIÓN 4: Cierre y Archivo de Proyecto (14:00–16:30)

[VISUAL: Grabación de pantalla — base de datos de Clientes en Notion, menú desplegable de estado en un registro]
[TEXTO EN PANTALLA: "AUTOMATIZACIÓN 4: Archivo Automático + Reporte de Proyecto"]

[VOZ]
La última automatización se activa cuando termina un proyecto. En Notion, cambias el estado del cliente a "Completado" — un clic — y Make se encarga del resto.

[PANTALLA: En Notion, clic en el campo de Estado en el registro de un cliente → cambiar de "Activo" a "Completado"]

[PANTALLA: En Make, crear nuevo escenario → trigger de Notion → "Watch Database Items" → base de datos: Clientes → filtro: Estado = "Completado"]

[VOZ]
Crea un nuevo escenario en Make. El trigger es un módulo de Notion "Watch Database Items" — está monitoreando tu base de datos de Clientes para detectar cualquier registro donde el Estado cambie a "Completado."

[PANTALLA: Agregar módulo → Notion → "Update a Page" → activar propiedad "Archivado" o actualizar el estado]

[VOZ]
La primera acción archiva la página del cliente — ya sea activando una propiedad de Notion que los saca de tu vista activa, o moviéndolos a una base de datos de Archivo separada. De cualquier forma, desaparecen de tu tablero de trabajo automáticamente.

[PANTALLA: Agregar módulo → Google Docs → "Create a Document from Template" → plantilla de reporte → mapear campos: Nombre del Cliente, Tipo de Proyecto, Fecha de Inicio, Fecha de Cierre, Entregables]

[VOZ]
Después, Make genera el reporte del proyecto. Usando una plantilla de Google Docs — o una plantilla de Notion — llena el nombre del cliente, tipo de proyecto, fechas, lista de entregables, y las notas del proyecto. Un documento limpio, cada vez.

[PANTALLA: Agregar módulo final → Gmail → "Send an Email" → Para: tu propio correo → Asunto: "Proyecto cerrado: [Nombre del Cliente]" → adjuntar o linkear el reporte generado]

[VOZ]
Por último, Make te manda el reporte a tu propio correo como notificación de cierre. Tienes el registro. El cliente está archivado. El workspace está limpio. Y no hiciste nada manualmente.

[TEXTO EN PANTALLA: "Cerrado. Archivado. Reportado. Automáticamente."]

[PANTALLA: Dashboard de Make con los cuatro escenarios — indicadores verdes, marcas de tiempo de última ejecución]

[VOZ]
Así se ve tu dashboard de Make cuando los cuatro están corriendo. Cuatro escenarios. Activos. Silenciosos. Trabajando en segundo plano mientras tú te enfocas en el trabajo real con tus clientes.

---

## SEGMENTO 9 — NÚMEROS REALES (16:30–17:30)

[VISUAL: Diapositiva limpia — tabla de dos columnas: Antes y Después]
[TEXTO EN PANTALLA: "NÚMEROS REALES — ANTES VS. DESPUÉS"]

[VOZ]
Hablemos de números. Porque aquí es donde se pone interesante.

[PANTALLA: La tabla aparece fila por fila]

[TEXTO EN PANTALLA:
"TAREA                        | ANTES     | DESPUÉS
Alta de nuevo cliente         | 45 min    | 90 seg
Correo de bienvenida          | 15 min    | Automático
Portal de cliente             | 30 min    | Automático
Cierre y archivo de proyecto  | 20 min    | Automático
─────────────────────────────────────────────────
Total por cliente             | ~110 min  | ~2 min
Admin mensual (5 clientes)    | 8–12 hrs  | < 30 min"]

[VOZ]
Antes de este sistema, cada nuevo cliente me costaba unos 110 minutos de administración. Con cinco clientes al mes, son más de 8 horas — fácilmente 12 si algo salía mal.

[VOZ]
Después de la automatización, todo el ciclo me toma aproximadamente dos minutos de atención por cliente. Y esos dos minutos son solo revisar que todo se vea bien.

[TEXTO EN PANTALLA: "Tiempo ahorrado: 8–12 horas/mes"]

[VOZ]
A $50 la hora, eso son entre $400 y $600 de capacidad facturable que recuperas cada mes. El plan pago de Make cuesta $9 al mes. Notion Plus son $8 al mes. Stack total: $17.

[TEXTO EN PANTALLA: "Costo del stack: $17/mes | Valor recuperado: $400–$600/mes | ROI: 23–35x"]

[VOZ]
Eso es un retorno de 23 a 35 veces tu inversión mensual. Cada mes. Con herramientas que probablemente ibas a usar de todas formas.

---

## SEGMENTO 10 — CTA AFILIADOS (17:30–18:00)

[VISUAL: Pantalla dividida — Make.com a la izquierda, Notion a la derecha]
[TEXTO EN PANTALLA: "EMPIEZA GRATIS — LINKS EN LA DESCRIPCIÓN"]

[VOZ]
Ambas herramientas tienen planes gratuitos — puedes construir todo lo que te mostré hoy sin gastar un peso. Los links para registrarte en Make y Notion están en la descripción. Si usas mis links apoyas el canal sin costo adicional para ti — y con el link de Notion obtienes 50% de descuento el primer año del plan pago.

[TEXTO EN PANTALLA: "Make.com — [LINK_AFILIADO_MAKE] | Notion — [LINK_AFILIADO_NOTION]"]

[VOZ]
Empieza gratis. Construye el sistema. Escala cuando estés listo.

---

## SEGMENTO 11 — CTA PRODUCTO (18:00–18:30)

[VISUAL: Mockup del producto — "Pack Make + Notion: Flujo de Clientes"]
[TEXTO EN PANTALLA: "PACK MAKE + NOTION — $67"]

[VOZ]
Y si quieres la versión completa lista para usar — los blueprints de escenarios de Make, las plantillas de base de datos de Notion, la secuencia de correos de bienvenida, y la guía de configuración paso a paso — todo está en el pack combo por $67.

[TEXTO EN PANTALLA: "Incluye: 4 blueprints de Make | 3 plantillas de Notion | Secuencia de correos | Guía de configuración"]

[VOZ]
Todo lo que uso con mis propios clientes, pre-construido y listo para importar. El link está en la descripción.

[TEXTO EN PANTALLA: "[LINK_PRODUCTO_COMBO]"]

---

## SEGMENTO 12 — CTA SUSCRIPCIÓN (18:30–19:00)

[VISUAL: Animación de suscripción al canal — ícono de campana]
[TEXTO EN PANTALLA: "VIDEO NUEVO CADA SEMANA"]

[VOZ]
Si este video te ahorró aunque sea una hora de administración esta semana, dale suscribir. Cada semana publico un video nuevo sobre cómo automatizar las partes más lentas de un negocio freelance o de SaaS. Sistemas reales, configuraciones reales, números reales. Sin relleno.

---

## SEGMENTO 13 — OUTRO: Teaser Video #07 (19:00–19:30)

[VISUAL: Miniatura o clip de vista previa del Video #07 — comparación Zapier vs. Make, logos lado a lado]
[TEXTO EN PANTALLA: "LA PRÓXIMA SEMANA → Zapier vs. Make: ¿Cuál deberías usar?"]

[VOZ]
La semana que viene: Zapier versus Make. Cara a cara. Voy a correr las mismas cinco automatizaciones en ambas plataformas — comparando precio, complejidad y rendimiento real — para que puedas elegir la herramienta correcta para tu stack sin malgastar dinero en la equivocada. Nos vemos ahí.

[VISUAL: Pantalla final — botón de suscripción, tarjeta del Video #05 a la izquierda, vista previa del Video #07 a la derecha]

---

*FIN DEL GUION — Video #06*
*Duración estimada: 18–20 minutos*
*Voz: Antoni | ElevenLabs Turbo v2.5 | Velocidad: 0.92x*
