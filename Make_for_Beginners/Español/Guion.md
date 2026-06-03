# VIDEO #03 — Make.com para principiantes: crea tu primera automatización en 20 minutos
**Canal:** Automate Your Business (@AutomateYB)
**Duración:** 20–22 min
**Keyword principal:** make.com tutorial principiantes
**Voz:** Antoni | ElevenLabs Turbo v2.5 | Velocidad: 0.92x

---

## SECCIÓN 1 — HOOK (0:00–1:00)

[VISUAL: Grabación de pantalla — editor de escenarios de Make.com abierto, con una automatización corriendo. Se ven los círculos girando en verde y los datos fluyendo entre módulos en tiempo real.]

[VOZ]
¿Y si te dijera que en este momento, cada vez que alguien te manda un correo con un archivo adjunto, ese archivo se guarda automáticamente en la carpeta correcta de Google Drive — ordenado, etiquetado, listo — sin que tú hagas absolutamente nada?

[PANTALLA: Mostrar una bandeja de Gmail con un correo nuevo que tiene un PDF adjunto]

[VOZ]
Y eso es solo una de las dos automatizaciones que vamos a construir hoy.

[VISUAL: Corte a la segunda automatización corriendo — un formulario de contacto que dispara simultáneamente una tarea en ClickUp y el envío de un correo de bienvenida]

[VOZ]
En los próximos 20 minutos, vas a construir dos automatizaciones reales en Meik dot com — desde cero — aunque nunca hayas escuchado de esta herramienta en tu vida.

[TEXTO EN PANTALLA: "2 automatizaciones desde cero" + "Sin escribir código" + "Ahorra 5+ horas por semana"]

[VOZ]
Al terminar este video, vas a tener un sistema funcionando que te va a ahorrar al menos 5 horas cada semana. Empecemos.

[VISUAL: Tarjeta de título animada — "Make.com para principiantes: crea tu primera automatización en 20 minutos" — branding de AutomateYB]

---

## SECCIÓN 2 — QUÉ ES MAKE.COM Y POR QUÉ ES MEJOR QUE ZAPIER (1:00–3:00)

[VISUAL: Pantalla dividida — página principal de Make.com a la izquierda, página de Zapier a la derecha]

[VOZ]
Antes de construir nada, déjame darte una explicación de 90 segundos sobre qué es Meik dot com exactamente — y por qué lo uso en lugar de Sei-pier.

[PANTALLA: Navegar a make.com/pricing]

[VOZ]
Meik dot com es una plataforma de automatización visual. Conectás aplicaciones entre sí para que se comuniquen automáticamente — sin escribir una sola línea de código.

[BROLL: Animación de íconos de apps conectándose con líneas — Gmail, Google Drive, ClickUp, Slack, Notion, Stripe]

[VOZ]
Ahora bien, probablemente hayas escuchado de Sei-pier — Zapier. Es la herramienta de automatización más popular del mercado. Pero hay un problema: Zapier te cobra por tarea. Cada vez que una automatización se ejecuta, consume una tarea de tu cuota. Si tenés 10 automatizaciones corriendo al día, llegás al límite del plan gratuito en una semana.

[PANTALLA: Mostrar página de precios de Zapier — resaltar el plan gratuito: 100 tareas/mes]

[TEXTO EN PANTALLA: "Zapier gratis: 100 tareas/mes"]

[VOZ]
El plan gratuito de Meik dot com te da 1.000 operaciones por mes. Diez veces más margen para probar y crecer antes de pagar un centavo.

[PANTALLA: Mostrar página de precios de Make.com — resaltar el plan gratuito: 1,000 ops/mes]

[TEXTO EN PANTALLA: "Make.com gratis: 1.000 ops/mes — 10 veces más"]

[VOZ]
Pero no es solo el precio. Meik dot com es mucho más potente. En Zapier, tus automatizaciones son lineales — un disparador, una acción, fin. En Make, podés construir lógica con ramas, bucles, manejadores de errores, transformadores de datos — todo de manera visual, sobre un canvas que realmente tiene sentido.

[VISUAL: Mostrar un escenario complejo de Make con múltiples ramas y routers — contrastar con un zap simple de Zapier]

[VOZ]
Para freelancers y emprendedores que quieren automatización seria sin un precio desorbitado — Meik dot com es la respuesta. Y si usás mi link de la descripción, apoyás al canal sin que te cueste nada extra.

[TEXTO EN PANTALLA: "Make.com — Gratis para empezar — Link en la descripción"]

---

## SECCIÓN 3 — CREAR CUENTA Y EXPLORAR LA INTERFAZ (3:00–6:00)

[PANTALLA: Navegar a make.com — mostrar la página principal]

[VOZ]
Muy bien, manos a la obra. Entrá a Meik dot com — el link está en la descripción — y hacé clic en "Get started free."

[PANTALLA: Hacer clic en "Get started free" — mostrar el formulario de registro]

[VOZ]
Registrate con tu cuenta de Google o con tu email. Tarda como 30 segundos.

[PANTALLA: Mostrar el dashboard de Make.com después de iniciar sesión — resaltar la barra lateral izquierda]

[VOZ]
Bienvenido a tu dashboard de Make. A la izquierda tenés la navegación principal. "Scenarios" es donde van a vivir todas tus automatizaciones. "Templates" es una biblioteca de flujos pre-construidos que podés clonar. "Connections" es donde autorizás las aplicaciones que querés conectar.

[VISUAL: Mover el cursor lentamente por la barra lateral izquierda, deteniéndose en cada sección]

[VOZ]
Hacé clic en "Scenarios" — esta va a ser tu base de operaciones.

[PANTALLA: Hacer clic en Scenarios — mostrar la lista vacía de escenarios]

[VOZ]
Por ahora está vacío. Al terminar este video, vas a tener dos escenarios acá. Hacé clic en el botón azul "Create a new scenario."

[PANTALLA: Hacer clic en "Create a new scenario" — mostrar el editor de escenarios abriendo con un canvas vacío]

[VOZ]
Este es el editor de escenarios. Este canvas en blanco es donde vas a construir. Ves ese círculo con el signo de interrogación en el centro — ese es tu punto de partida. Está esperando un disparador.

[VISUAL: Resaltar el círculo central con un cursor y una anotación]

[VOZ]
Toda automatización en Make empieza con un disparador — algo que ocurre y pone todo en marcha. Después vendrán los módulos — que son las acciones que siguen. Déjame mostrarte la biblioteca de aplicaciones.

[PANTALLA: Hacer clic en el círculo central — mostrar el panel de búsqueda de apps deslizándose]

[VOZ]
Al hacer clic aparece la lista completa de apps que Meik dot com puede conectar. Más de 1.500 aplicaciones. Buscá cualquier cosa — Gmail, Slack, Notion, Stripe, Klik-Ap, Google Sheets — si la usás, probablemente Make la conecta.

[PANTALLA: Escribir "Gmail" en el buscador — mostrar Gmail apareciendo en los resultados]

[VOZ]
Vamos a usar Gmail en un momento. Por ahora, presioná Escape y configuremos la primera automatización.

[PANTALLA: Presionar Escape — volver al canvas vacío]

---

## SECCIÓN 4 — AUTOMATIZACIÓN 1: GMAIL → GOOGLE DRIVE (6:00–13:00)

[TEXTO EN PANTALLA: "Automatización #1: Guardar archivos adjuntos de Gmail en Google Drive automáticamente"]

[VOZ]
Automatización número uno: cada vez que recibas un correo con un archivo adjunto en Gmail, Meik dot com va a guardar ese archivo automáticamente en una carpeta específica de Google Drive. Parece simple, pero te ahorra una cantidad ridícula de tiempo.

[VISUAL: Diagrama limpio — ícono de Gmail → flecha → carpeta de Google Drive. Etiqueta: "Corre cada 15 minutos, los 7 días de la semana"]

[VOZ]
Vamos a construirlo. Hacé clic en el círculo central del canvas.

[PANTALLA: Hacer clic en el círculo central — panel de apps se abre]

[VOZ]
Buscá Gmail.

[PANTALLA: Escribir "Gmail" — hacer clic en el ícono de Gmail]

[VOZ]
Vas a ver la lista de disparadores y acciones de Gmail. Queremos "Watch Emails" — eso significa que Make va a revisar tu bandeja de entrada en intervalos regulares.

[PANTALLA: Scroll en la lista de módulos — hacer clic en "Watch Emails"]

[VOZ]
Make te va a pedir que conectes tu cuenta de Gmail. Hacé clic en "Add" e iniciá sesión con Google. Va a aparecer una pantalla de permisos — Make necesita acceso para leer tus correos. Aprobalo.

[PANTALLA: Modal de conexión — hacer clic en "Add" — pantalla de OAuth de Google — hacer clic en Permitir — volver a los ajustes del módulo]

[VOZ]
Una vez conectado, vas a ver la configuración del módulo. En "Folder" seleccioná "INBOX." En "Criteria" seleccioná "All mail." En "Maximum number of results" escribí 1 — así procesa de a un correo por vez.

[PANTALLA: Configurar el panel Watch Emails:
  - Folder: INBOX
  - Criteria: All mail
  - Maximum number of results: 1]

[TEXTO EN PANTALLA: Carpeta: INBOX | Criterio: Todos los correos | Máx resultados: 1]

[VOZ]
Ahora necesitamos filtrar solo los correos que tienen archivos adjuntos. Buscá la opción "Has attachments" y ponela en sí. Así Make no se dispara con cada correo de tu bandeja — solo con los que realmente traen archivos.

[PANTALLA: Activar la opción "Has attachments" en sí/true]

[TEXTO EN PANTALLA: Tiene adjuntos: Sí]

[VOZ]
Hacé clic en OK para guardar. Ahora el módulo de Gmail aparece en el canvas. Necesitamos agregar el siguiente paso — la subida a Drive.

[PANTALLA: Mostrar el módulo de Gmail en el canvas — pasar el cursor hasta que aparezca el botón "+" a su derecha]

[VOZ]
Pasá el cursor sobre el módulo de Gmail hasta que aparezca el ícono de "+" a la derecha. Hacé clic para agregar el siguiente módulo.

[PANTALLA: Hacer clic en "+" — se abre el panel de apps]

[VOZ]
Buscá Google Drive.

[PANTALLA: Escribir "Google Drive" — hacer clic en el ícono de Google Drive]

[VOZ]
En la lista de acciones, seleccioná "Upload a File." Este módulo toma un archivo y lo envía a tu Drive.

[PANTALLA: Hacer clic en "Upload a File"]

[VOZ]
Conectá tu cuenta de Google Drive de la misma manera — autorizá Make, hacé clic en Permitir.

[PANTALLA: Flujo de OAuth — hacer clic en Permitir — volver al panel de ajustes de Upload a File]

[VOZ]
Para el campo "File Name," hacé clic adentro. A la izquierda aparece el panel de mapeo de datos con todos los campos que vienen del módulo de Gmail. Expandí "Attachments" y seleccioná "Name" — así el archivo conserva su nombre original.

[PANTALLA: Hacer clic en File Name — panel de mapeo aparece a la izquierda — expandir Attachments — seleccionar Name]

[TEXTO EN PANTALLA: File Name → Attachments[].Name (desde Gmail)]

[VOZ]
Para el campo "Data" — que es el contenido real del archivo — seleccioná "Attachments" y luego "Data" del mismo panel.

[PANTALLA: Hacer clic en Data — seleccionar Attachments > Data del panel]

[TEXTO EN PANTALLA: Data → Attachments[].Data (desde Gmail)]

[VOZ]
Para la carpeta de destino, hacé clic en el selector de carpetas y navegá a donde querés que se guarden los adjuntos. Seleccioná tu carpeta "Adjuntos de Email" o creala ahí mismo.

[PANTALLA: Hacer clic en el selector de carpetas — navegar a la carpeta "Adjuntos de Email"]

[TEXTO EN PANTALLA: Carpeta destino: /Adjuntos de Email]

[VOZ]
Hacé clic en OK. Tu canvas ahora muestra dos módulos conectados. Esta es tu primera automatización.

[PANTALLA: Mostrar los dos módulos conectados en el canvas: "Gmail: Watch Emails" → "Google Drive: Upload a File"]

[VOZ]
Antes de activarla, probemos. Hacé clic en "Run once" en la parte inferior izquierda del editor.

[PANTALLA: Hacer clic en "Run once" — mostrar el indicador de progreso]

[VOZ]
Make está revisando tu bandeja de Gmail en este momento para encontrar el correo más reciente con un adjunto. Fijate cómo los módulos se van poniendo en verde a medida que los datos fluyen.

[PANTALLA: Ambos módulos se iluminan en verde — Gmail muestra "1 bundle" procesado — Drive muestra "1 bundle" procesado]

[VOZ]
Los dos en verde — eso es éxito. Hacé clic en el módulo de Gmail para ver los datos que encontró.

[PANTALLA: Hacer clic en la burbuja del módulo Gmail — mostrar el panel de detalle con metadatos del correo y datos del adjunto]

[VOZ]
Podés ver exactamente qué correo capturó, el nombre del adjunto, el remitente, la fecha. Ahora hacé clic en el módulo de Drive.

[PANTALLA: Hacer clic en la burbuja de Google Drive — mostrar los datos de salida: nombre del archivo, ID en Drive]

[VOZ]
El módulo de Drive muestra que el archivo fue subido con éxito. Vamos a verificarlo directamente en Google Drive.

[PANTALLA: Abrir nueva pestaña — ir a drive.google.com — navegar a la carpeta "Adjuntos de Email" — mostrar el archivo recién subido]

[VOZ]
Ahí está. Ese archivo ya está en tu Google Drive, guardado automáticamente sin ningún esfuerzo manual de tu parte. Volvamos a Make.

[PANTALLA: Volver al editor de escenarios de Make]

[VOZ]
Ahora activalo. Buscá el interruptor en la parte inferior izquierda de la pantalla — por defecto está en OFF. Hacé clic para activar el escenario.

[PANTALLA: Encontrar el interruptor ON/OFF — hacer clic — se pone azul/verde y muestra "ON"]

[TEXTO EN PANTALLA: Estado del escenario: ACTIVO — Corre cada 15 minutos]

[VOZ]
A partir de ahora, cada 15 minutos, Meik dot com va a revisar tu Gmail, va a encontrar los correos nuevos con adjuntos, y los va a guardar en Drive. Automáticamente. En silencio. Mientras vos te enfocás en lo que realmente importa.

[VISUAL: Animación sutil — ícono de reloj con "cada 15 min" y un bucle de automatización]

---

## SECCIÓN 5 — CTA A MITAD DEL VIDEO (13:00–13:30)

[VOZ]
Pausa rápida. Si querés saltarte el tiempo de configuración y arrancar hoy mismo con 10 automatizaciones corriendo en tu negocio, armé un pack de 10 plantillas para Meik dot com — pre-construidas, probadas, listas para importar con un solo clic. Onboarding de clientes, captura de leads, repurposing de contenido, seguimiento de facturas — todo en un solo pack. Son 47 dólares y el link está en la descripción. Ahora — automatización número dos.

[TEXTO EN PANTALLA: "10 plantillas de Make.com — $47 — Link en la descripción"]

---

## SECCIÓN 6 — AUTOMATIZACIÓN 2: FORMULARIO → CLICKUP + EMAIL DE BIENVENIDA (13:30–20:30)

[TEXTO EN PANTALLA: "Automatización #2: Formulario de contacto → Tarea en ClickUp + Email de bienvenida"]

[VOZ]
Automatización número dos: un pipeline de captura de leads. Cuando alguien completa tu formulario de contacto, Meik dot com va a crear simultáneamente una tarea en Klik-Ap para que hagas el seguimiento, y le va a enviar al cliente potencial un email de bienvenida. Sin ingresar datos manualmente. Sin perder leads.

[VISUAL: Diagrama — ícono de formulario → Make.com → dos flechas: una a ícono de tarea de ClickUp, otra a sobre de Gmail. Etiqueta: "Las dos ocurren al mismo tiempo."]

[VOZ]
Para esta automatización, vamos a usar el disparador de webhook propio de Meik dot com. Un webhook es básicamente una dirección web a la que tu herramienta de formularios puede enviar datos en el momento en que alguien hace una consulta.

[PANTALLA: Desde el dashboard de Make, hacer clic en "Create a new scenario" — canvas en blanco]

[VOZ]
Creá un nuevo escenario. Hacé clic en el círculo central para agregar un disparador.

[PANTALLA: Hacer clic en el círculo central — panel de apps se abre]

[VOZ]
Buscá "Webhooks" y seleccioná la app de Webhooks. Elegí "Custom webhook" como tipo de disparador.

[PANTALLA: Escribir "Webhooks" — hacer clic en el app de Webhooks — hacer clic en "Custom webhook"]

[VOZ]
Hacé clic en "Add" para crear el webhook. Ponele el nombre "Formulario de contacto" y hacé clic en Save.

[PANTALLA: Mostrar el diálogo de creación — escribir "Formulario de contacto" — hacer clic en Save]

[VOZ]
Make te genera una URL única. Copiala — la vas a pegar en tu herramienta de formularios. Puede ser Typeform, Tally, el formulario de contacto de tu sitio web, o cualquier otra.

[PANTALLA: Mostrar la URL del webhook generada — hacer clic en el botón Copiar]

[TEXTO EN PANTALLA: "Copiá esta URL — la vas a pegar en tu herramienta de formularios"]

[VOZ]
Para el test, voy a simular una consulta. Abrí una nueva pestaña y usá Hoppscotch — una herramienta gratuita online — para enviar un POST de prueba con estos datos: nombre, email y mensaje.

[PANTALLA: Nueva pestaña — hoppscotch.io — configurar POST con la URL del webhook — Body JSON con: name, email, message]

[TEXTO EN PANTALLA: Test: { "name": "Carlos Mendez", "email": "carlos@ejemplo.com", "message": "Hola, me interesa conocer tus servicios." }]

[VOZ]
Envialo. Make está escuchando en esa URL y va a capturar los datos que lleguen.

[PANTALLA: Volver a Make — el módulo de Webhooks muestra tilde verde y "Successfully determined"]

[VOZ]
Make recibió los datos de prueba y mapeó los tres campos: nombre, email y mensaje. Ya sabe la estructura. Agreguemos las acciones.

[PANTALLA: Pasar el cursor sobre el módulo de Webhooks — hacer clic en "+" en su borde derecho]

[VOZ]
Primera acción: tarea en Klik-Ap. Buscá ClickUp.

[PANTALLA: Panel de apps — escribir "ClickUp" — hacer clic en el ícono de ClickUp]

[VOZ]
Seleccioná "Create a Task." Conectá tu cuenta de Klik-Ap — autorizá Make, hacé clic en Permitir.

[PANTALLA: Hacer clic en "Create a Task" — flujo OAuth de ClickUp — hacer clic en Permitir — volver al panel de configuración]

[VOZ]
En la configuración de la tarea, primero seleccioná tu workspace de Klik-Ap. Después tu space. Y luego la lista. Yo tengo una lista llamada "Nuevos Leads" — seleccioná la tuya, o creá esta lista en Klik-Ap ahora mismo. Tarda diez segundos.

[PANTALLA: Configurar el módulo de ClickUp:
  - Workspace: [tu workspace]
  - Space: [tu space]
  - List: Nuevos Leads]

[TEXTO EN PANTALLA: ClickUp → Workspace → Space → Lista: "Nuevos Leads"]

[VOZ]
Para el nombre de la tarea, hacé clic en el campo y mapeá datos del webhook. Escribí "Seguimiento: " y después seleccioná el campo "name" del webhook. La tarea va a quedar como "Seguimiento: Carlos Mendez."

[PANTALLA: Hacer clic en el campo Name — escribir "Seguimiento: " — seleccionar del panel: webhook > name]

[TEXTO EN PANTALLA: Nombre de tarea: "Seguimiento: " + [webhook: name]]

[VOZ]
En la descripción, mapeá el email y el mensaje del formulario. Así tenés todo el contexto dentro de la tarea.

[PANTALLA: Hacer clic en el campo Description — mapear: email + mensaje del webhook]

[VOZ]
Para la fecha de vencimiento, vamos a setearla automáticamente para mañana. En el campo de fecha, ingresá la fórmula: formatDate de addDays de now punto y coma 1. Esto calcula la fecha de mañana automáticamente cada vez que corre la automatización.

[PANTALLA: Hacer clic en el campo Due Date — ingresar la fórmula de fecha]

[TEXTO EN PANTALLA: Fecha vencimiento: formatDate(addDays(now; 1); "YYYY-MM-DD")]

[VOZ]
Hacé clic en OK. Ahora agreguemos la segunda acción — el email de bienvenida. Acá es donde Meik dot com te sorprende.

[PANTALLA: Volver al canvas — pasar el cursor sobre el MÓDULO DE WEBHOOKS (NO sobre el de ClickUp) — hacer clic en su "+" para crear una rama paralela]

[VOZ]
Paso crítico: hacé clic en el "+" del módulo de Webhooks — no del de Klik-Ap. Esto crea una rama paralela. Las dos acciones van a ejecutarse al mismo tiempo desde el mismo disparador.

[VISUAL: Mostrar el canvas con la bifurcación — dos caminos saliendo del módulo Webhook: uno a ClickUp y uno abierto para Gmail]

[PANTALLA: Panel de apps — escribir "Gmail" — hacer clic en Gmail]

[VOZ]
Seleccioná "Send an Email."

[PANTALLA: Hacer clic en "Send an Email" — mostrar el panel de composición del email]

[VOZ]
En el campo "To," mapeá el email que vino del webhook — así el correo va directamente a quien completó el formulario.

[PANTALLA: Hacer clic en To — mapear: webhook > email]

[TEXTO EN PANTALLA: Para: [webhook: email]]

[VOZ]
Para el asunto, escribí algo cálido: "Recibimos tu consulta — te contactamos pronto."

[PANTALLA: Hacer clic en Subject — escribir el asunto]

[VOZ]
Para el cuerpo del correo, escribí un mensaje breve y personalizado. Empezá con "Hola" y mapeá el campo name para que lo salude por su nombre. Algo como: "Hola Carlos, muchas gracias por tu consulta. Recibí tu mensaje y me pongo en contacto dentro de las próximas 24 horas."

[PANTALLA: Hacer clic en Body — componer el email con el campo name mapeado al inicio]

[TEXTO EN PANTALLA: Cuerpo abre con: "Hola [webhook: name]," — luego el mensaje de bienvenida]

[VOZ]
Hacé clic en OK. Mirá tu canvas. Un disparador — el webhook — con dos acciones en paralelo. Eso es automatización de verdad.

[PANTALLA: Mostrar el escenario completo: Webhook → (rama 1) ClickUp: Create a Task + (rama 2) Gmail: Send an Email]

[VOZ]
Probemos todo junto. Hacé clic en "Run once" y enviá otro test desde Hoppscotch.

[PANTALLA: Hacer clic en "Run once" — enviar test — los tres módulos se iluminan en verde]

[VOZ]
Los tres en verde. Verifiquemos. Abrí Klik-Ap.

[PANTALLA: Nueva pestaña — abrir ClickUp — navegar a la lista Nuevos Leads — mostrar la tarea creada "Seguimiento: Carlos Mendez" con descripción y fecha de vencimiento]

[VOZ]
La tarea está ahí — nombre, email, mensaje, fecha de vencimiento ya configurada para mañana. Sin tipear. Sin copiar y pegar. Ahora revisá la carpeta de enviados de Gmail.

[PANTALLA: Nueva pestaña — Gmail — Enviados — mostrar el email de bienvenida enviado al email de prueba]

[VOZ]
El email de bienvenida salió automáticamente. El lead recibe una respuesta en el segundo en que envía el formulario, aunque vos estés durmiendo. Eso es lo que hace la automatización por tu negocio.

[VISUAL: Animación de texto: "Lead envía formulario → Tarea creada en ClickUp → Email de bienvenida enviado → Todo en menos de 3 segundos"]

[VOZ]
De vuelta en Make, activá este escenario.

[PANTALLA: Volver a Make — activar el escenario con el interruptor]

[TEXTO EN PANTALLA: Ambos escenarios: ACTIVOS]

[VOZ]
Ahora tenés dos automatizaciones corriendo las 24 horas, los 7 días de la semana, manejando tareas que antes te consumían el tiempo.

---

## SECCIÓN 7 — CTA, PRODUCTO, OUTRO (20:30–22:00)

[VISUAL: Pantalla mostrando el dashboard de Make.com con los dos escenarios listados como activos]

[VOZ]
Hagamos un repaso de lo que construiste hoy. Automatización uno: Gmail a Google Drive — cada adjunto que llega a tu bandeja se guarda y organiza automáticamente. Automatización dos: formulario a Klik-Ap y Gmail — cada lead nuevo tiene una tarea en tu gestor de proyectos y un email de bienvenida, de forma instantánea y automática.

[TEXTO EN PANTALLA: "Automatización 1: Adjuntos de Gmail → Google Drive (guarda cada 15 min)"
"Automatización 2: Formulario → Tarea ClickUp + Email (instantáneo)"]

[VOZ]
Y todo esto lo hiciste con el plan gratuito de Meik dot com. Si querés ir más lejos, los planes pagos arrancan en 9 dólares al mes y desbloquean más operaciones, más escenarios y revisiones más frecuentes. Usá el link de la descripción para empezar.

[TEXTO EN PANTALLA: "Make.com Plan Gratuito → Planes pagos desde $9/mes — Link en la descripción"]

[VOZ]
Ahora, si querés saltarte el tiempo de construcción y tener 10 automatizaciones profesionales en tu negocio sin tener que armarlas desde cero — agarrá el pack de plantillas. Incluye automatizaciones para onboarding de clientes, gestión de leads, repurposing de contenido, seguimiento de facturas y más. Son los flujos que yo mismo uso. 47 dólares, pago único, descarga inmediata, importás a Make con un clic. El link está en la descripción.

[TEXTO EN PANTALLA: "Pack de 10 plantillas Make.com — $47 — [LINK_PRODUCTO_TEMPLATES]"]

[VOZ]
Si este video te fue útil, suscribite — publicamos un tutorial de automatización nuevo cada semana. Activá la campanita para no perderte el video de la próxima semana, donde hacemos una comparación cabeza a cabeza de las tres herramientas de gestión de proyectos más grandes del mercado: Notion versus Klik-Ap versus Monday dot com. ¿Cuál vale realmente la pena? Lo analizamos por completo.

[VISUAL: Tarjeta de vista previa para el Video #04 — "Notion vs ClickUp vs Monday.com"]

[TEXTO EN PANTALLA: "La semana que viene: Notion vs ClickUp vs Monday.com"]

[VOZ]
Dejame un comentario diciéndome cuál de estas automatizaciones vas a construir primero — leo todos y cada uno. Nos vemos la semana que viene.

[VISUAL: Pantalla de outro — logo de AutomateYB, botón de suscripción, tarjetas de videos relacionados]

---
*Fin del Guion — Video #03*
*Duración estimada: ~21 minutos*
*Menciones de afiliado: Make.com ×2, ClickUp ×1*
*Menciones de producto: pack de plantillas $47 ×2*
*CTAs: Suscribir ×2, Comentar ×1*
