# VIDEO #03 — Texto para Voz (ElevenLabs — Texto Limpio)
**Voz:** Antoni | ElevenLabs Turbo v2.5 | Velocidad: 0.92x
**Fonética:** Make.com → "Meik dot com" | Zapier → "Sei-pier" | ClickUp → "Klik-Ap"

---

¿Y si te dijera que en este momento, cada vez que alguien te manda un correo con un archivo adjunto, ese archivo se guarda automáticamente en la carpeta correcta de Google Drive — ordenado, etiquetado, listo — sin que vos hagas absolutamente nada?

Y eso es solo una de las dos automatizaciones que vamos a construir hoy.

En los próximos 20 minutos, vas a construir dos automatizaciones reales en Meik dot com — desde cero — aunque nunca hayas escuchado de esta herramienta en tu vida.

Al terminar este video, vas a tener un sistema funcionando que te va a ahorrar al menos 5 horas cada semana. Empecemos.

---

Antes de construir nada, déjame darte una explicación de 90 segundos sobre qué es Meik dot com exactamente — y por qué lo uso en lugar de Sei-pier.

Meik dot com es una plataforma de automatización visual. Conectás aplicaciones entre sí para que se comuniquen automáticamente — sin escribir una sola línea de código.

Ahora bien, probablemente hayas escuchado de Sei-pier — Zapier. Es la herramienta de automatización más popular del mercado. Pero hay un problema: Zapier te cobra por tarea. Cada vez que una automatización se ejecuta, consume una tarea de tu cuota. Si tenés 10 automatizaciones corriendo al día, llegás al límite del plan gratuito en una semana.

El plan gratuito de Meik dot com te da 1.000 operaciones por mes. Diez veces más margen para probar y crecer antes de pagar un centavo.

Pero no es solo el precio. Meik dot com es mucho más potente. En Zapier, tus automatizaciones son lineales — un disparador, una acción, fin. En Make, podés construir lógica con ramas, bucles, manejadores de errores, transformadores de datos — todo de manera visual, sobre un canvas que realmente tiene sentido.

Para freelancers y emprendedores que quieren automatización seria sin un precio desorbitado — Meik dot com es la respuesta. Y si usás mi link de la descripción, apoyás al canal sin que te cueste nada extra.

---

Muy bien, manos a la obra. Entrá a Meik dot com — el link está en la descripción — y hacé clic en "Get started free."

Registrate con tu cuenta de Google o con tu email. Tarda como 30 segundos.

Bienvenido a tu dashboard de Make. A la izquierda tenés la navegación principal. "Scenarios" es donde van a vivir todas tus automatizaciones. "Templates" es una biblioteca de flujos pre-construidos que podés clonar. "Connections" es donde autorizás las aplicaciones que querés conectar.

Hacé clic en "Scenarios" — esta va a ser tu base de operaciones.

Por ahora está vacío. Al terminar este video, vas a tener dos escenarios acá. Hacé clic en el botón azul "Create a new scenario."

Este es el editor de escenarios. Este canvas en blanco es donde vas a construir. Ves ese círculo con el signo de interrogación en el centro — ese es tu punto de partida. Está esperando un disparador.

Toda automatización en Make empieza con un disparador — algo que ocurre y pone todo en marcha. Después vendrán los módulos — que son las acciones que siguen. Déjame mostrarte la biblioteca de aplicaciones.

Al hacer clic aparece la lista completa de apps que Meik dot com puede conectar. Más de 1.500 aplicaciones. Buscá cualquier cosa — Gmail, Slack, Notion, Stripe, Klik-Ap, Google Sheets — si la usás, probablemente Make la conecta.

Vamos a usar Gmail en un momento. Por ahora, presioná Escape y configuremos la primera automatización.

---

Automatización número uno: cada vez que recibas un correo con un archivo adjunto en Gmail, Meik dot com va a guardar ese archivo automáticamente en una carpeta específica de Google Drive. Parece simple, pero te ahorra una cantidad ridícula de tiempo.

Vamos a construirlo. Hacé clic en el círculo central del canvas.

Buscá Gmail.

Vas a ver la lista de disparadores y acciones de Gmail. Queremos "Watch Emails" — eso significa que Make va a revisar tu bandeja de entrada en intervalos regulares.

Make te va a pedir que conectes tu cuenta de Gmail. Hacé clic en "Add" e iniciá sesión con Google. Va a aparecer una pantalla de permisos — Make necesita acceso para leer tus correos. Aprobalo.

Una vez conectado, vas a ver la configuración del módulo. En "Folder" seleccioná "INBOX." En "Criteria" seleccioná "All mail." En "Maximum number of results" escribí 1 — así procesa de a un correo por vez.

Ahora necesitamos filtrar solo los correos que tienen archivos adjuntos. Buscá la opción "Has attachments" y ponela en sí. Así Make no se dispara con cada correo de tu bandeja — solo con los que realmente traen archivos.

Hacé clic en OK para guardar. Ahora el módulo de Gmail aparece en el canvas. Necesitamos agregar el siguiente paso — la subida a Drive.

Pasá el cursor sobre el módulo de Gmail hasta que aparezca el ícono de "+" a la derecha. Hacé clic para agregar el siguiente módulo.

Buscá Google Drive.

En la lista de acciones, seleccioná "Upload a File." Este módulo toma un archivo y lo envía a tu Drive.

Conectá tu cuenta de Google Drive de la misma manera — autorizá Make, hacé clic en Permitir.

Para el campo "File Name," hacé clic adentro. A la izquierda aparece el panel de mapeo de datos con todos los campos que vienen del módulo de Gmail. Expandí "Attachments" y seleccioná "Name" — así el archivo conserva su nombre original.

Para el campo "Data" — que es el contenido real del archivo — seleccioná "Attachments" y luego "Data" del mismo panel.

Para la carpeta de destino, hacé clic en el selector de carpetas y navegá a donde querés que se guarden los adjuntos. Seleccioná tu carpeta o creala ahí mismo.

Hacé clic en OK. Tu canvas ahora muestra dos módulos conectados. Esta es tu primera automatización.

Antes de activarla, probemos. Hacé clic en "Run once" en la parte inferior izquierda del editor.

Make está revisando tu bandeja de Gmail en este momento para encontrar el correo más reciente con un adjunto. Fijate cómo los módulos se van poniendo en verde a medida que los datos fluyen.

Los dos en verde — eso es éxito. Hacé clic en el módulo de Gmail para ver los datos que encontró.

Podés ver exactamente qué correo capturó, el nombre del adjunto, el remitente, la fecha. Ahora hacé clic en el módulo de Drive.

El módulo de Drive muestra que el archivo fue subido con éxito. Vamos a verificarlo directamente en Google Drive.

Ahí está. Ese archivo ya está en tu Google Drive, guardado automáticamente sin ningún esfuerzo manual de tu parte.

Ahora activalo. Buscá el interruptor en la parte inferior izquierda de la pantalla — por defecto está en OFF. Hacé clic para activar el escenario.

A partir de ahora, cada 15 minutos, Meik dot com va a revisar tu Gmail, va a encontrar los correos nuevos con adjuntos, y los va a guardar en Drive. Automáticamente. En silencio. Mientras vos te enfocás en lo que realmente importa.

---

Pausa rápida. Si querés saltarte el tiempo de configuración y arrancar hoy mismo con 10 automatizaciones corriendo en tu negocio, armé un pack de 10 plantillas para Meik dot com — pre-construidas, probadas, listas para importar con un solo clic. Onboarding de clientes, captura de leads, repurposing de contenido, seguimiento de facturas — todo en un solo pack. Son 47 dólares y el link está en la descripción. Ahora — automatización número dos.

---

Automatización número dos: un pipeline de captura de leads. Cuando alguien completa tu formulario de contacto, Meik dot com va a crear simultáneamente una tarea en Klik-Ap para que hagas el seguimiento, y le va a enviar al cliente potencial un email de bienvenida. Sin ingresar datos manualmente. Sin perder leads.

Para esta automatización, vamos a usar el disparador de webhook propio de Meik dot com. Un webhook es básicamente una dirección web a la que tu herramienta de formularios puede enviar datos en el momento en que alguien hace una consulta.

Creá un nuevo escenario. Hacé clic en el círculo central para agregar un disparador.

Buscá "Webhooks" y seleccioná la app de Webhooks. Elegí "Custom webhook" como tipo de disparador.

Hacé clic en "Add" para crear el webhook. Ponele el nombre "Formulario de contacto" y hacé clic en Save.

Make te genera una URL única. Copiala — la vas a pegar en tu herramienta de formularios. Puede ser Typeform, Tally, el formulario de contacto de tu sitio web, o cualquier otra.

Para el test, voy a simular una consulta. Abrí una nueva pestaña y usá Hoppscotch — una herramienta gratuita online — para enviar un POST de prueba con estos datos: nombre, email y mensaje.

Envialo. Make está escuchando en esa URL y va a capturar los datos que lleguen.

Make recibió los datos de prueba y mapeó los tres campos: nombre, email y mensaje. Ya sabe la estructura. Agreguemos las acciones.

Primera acción: tarea en Klik-Ap. Buscá ClickUp.

Seleccioná "Create a Task." Conectá tu cuenta de Klik-Ap — autorizá Make, hacé clic en Permitir.

En la configuración de la tarea, primero seleccioná tu workspace de Klik-Ap. Después tu space. Y luego la lista. Yo tengo una lista llamada "Nuevos Leads" — seleccioná la tuya, o creala en Klik-Ap ahora mismo.

Para el nombre de la tarea, hacé clic en el campo y mapeá datos del webhook. Escribí "Seguimiento: " y después seleccioná el campo "name" del webhook. La tarea va a quedar como "Seguimiento: Carlos Mendez."

En la descripción, mapeá el email y el mensaje del formulario. Así tenés todo el contexto dentro de la tarea.

Para la fecha de vencimiento, vamos a setearla automáticamente para mañana. En el campo de fecha, ingresá la fórmula de formato de fecha con la función de agregar un día a la fecha actual.

Hacé clic en OK. Ahora agreguemos la segunda acción — el email de bienvenida. Acá es donde Meik dot com te sorprende.

Paso crítico: hacé clic en el "+" del módulo de Webhooks — no del de Klik-Ap. Esto crea una rama paralela. Las dos acciones van a ejecutarse al mismo tiempo desde el mismo disparador.

Seleccioná Gmail y después "Send an Email."

En el campo "To," mapeá el email que vino del webhook — así el correo va directamente a quien completó el formulario.

Para el asunto, escribí algo cálido: "Recibimos tu consulta — te contactamos pronto."

Para el cuerpo del correo, escribí un mensaje breve y personalizado. Empezá con "Hola" y mapeá el campo name para que lo salude por su nombre.

Hacé clic en OK. Mirá tu canvas. Un disparador — el webhook — con dos acciones en paralelo. Eso es automatización de verdad.

Probemos todo junto. Hacé clic en "Run once" y enviá otro test desde Hoppscotch.

Los tres en verde. Verifiquemos. Abrí Klik-Ap.

La tarea está ahí — nombre, email, mensaje, fecha de vencimiento ya configurada para mañana. Sin tipear. Sin copiar y pegar. Ahora revisá la carpeta de enviados de Gmail.

El email de bienvenida salió automáticamente. El lead recibe una respuesta en el segundo en que envía el formulario, aunque vos estés durmiendo. Eso es lo que hace la automatización por tu negocio.

De vuelta en Make, activá este escenario.

Ahora tenés dos automatizaciones corriendo las 24 horas, los 7 días de la semana, manejando tareas que antes te consumían el tiempo.

---

Hagamos un repaso de lo que construiste hoy. Automatización uno: Gmail a Google Drive — cada adjunto que llega a tu bandeja se guarda y organiza automáticamente. Automatización dos: formulario a Klik-Ap y Gmail — cada lead nuevo tiene una tarea en tu gestor de proyectos y un email de bienvenida, de forma instantánea y automática.

Y todo esto lo hiciste con el plan gratuito de Meik dot com. Si querés ir más lejos, los planes pagos arrancan en 9 dólares al mes y desbloquean más operaciones, más escenarios y revisiones más frecuentes. Usá el link de la descripción para empezar.

Ahora, si querés saltarte el tiempo de construcción y tener 10 automatizaciones profesionales en tu negocio sin tener que armarlas desde cero — agarrá el pack de plantillas. Incluye automatizaciones para onboarding de clientes, gestión de leads, repurposing de contenido, seguimiento de facturas y más. Son los flujos que yo mismo uso. 47 dólares, pago único, descarga inmediata, importás a Make con un clic. El link está en la descripción.

Si este video te fue útil, suscribite — publicamos un tutorial de automatización nuevo cada semana. Activá la campanita para no perderte el video de la próxima semana, donde hacemos una comparación cabeza a cabeza de las tres herramientas de gestión de proyectos más grandes del mercado: Notion versus Klik-Ap versus Monday dot com. ¿Cuál vale realmente la pena? Lo analizamos por completo.

Dejame un comentario diciéndome cuál de estas automatizaciones vas a construir primero — leo todos y cada uno. Nos vemos la semana que viene.
