# Voz — Video #06 (Español)
# ElevenLabs | Voz: Antoni | Turbo v2.5 | Velocidad: 0.92x
# Pegar cada párrafo como una generación separada para mejores resultados

---

Espera. Observa esto cinco segundos.

Un cliente acaba de llenar un formulario. Y sin que yo hiciera nada — su perfil ya está creado en Notion, un correo de bienvenida ya llegó a su bandeja, su portal de cliente está activo, y yo ya puedo empezar a trabajar.

Todo ese proceso — lo que antes me tomaba 45 minutos por cliente — ahora Make y Notion lo hacen en unos 11 segundos.

En este video te voy a mostrar exactamente cómo construí este sistema. Cuatro automatizaciones. Configuración real. Números reales. Y al final, vas a poder copiarlo para tu propio flujo de clientes — aunque nunca hayas usado Make o Notion antes.

Vamos a entrarle.

---

Aquí está la verdad incómoda de manejar un negocio freelance o una agencia pequeña: el trabajo en sí quizás ocupa el 60% de tu tiempo. ¿El otro 40%? Administración.

Cada vez que entra un nuevo cliente, tienes que crear su carpeta, mandar el correo de bienvenida, configurar su tablero de proyecto, agregarlo al CRM, coordinar la llamada inicial — y la mitad de las veces, algo se olvida o se hace diferente cada vez.

Yo estaba gastando entre 8 y 12 horas al mes solo en administración de clientes. Con apenas cinco clientes. Eso no escala. Eso no es sostenible.

Y si cobras $50 la hora — que es honestamente el piso para la mayoría de freelancers — eso son entre $400 y $600 al mes en tiempo facturable que estás quemando en tareas repetitivas.

Así que decidí resolverlo. Y te voy a mostrar exactamente qué construí — y los números reales del otro lado.

---

Antes de entrar en detalle, aquí está el panorama completo.

Automatización uno: un cliente llena tu formulario de contacto. Make lo detecta al instante y construye todo su perfil en Notion. Sin copiar y pegar. Sin entrada manual.

Automatización dos: en el momento en que ese perfil de Notion se crea, Make envía automáticamente un correo de bienvenida personalizado — con el nombre del cliente, los detalles del proyecto, y sus próximos pasos.

Automatización tres: Notion genera automáticamente un portal compartido para el cliente — una página dedicada donde puede ver el avance de su proyecto en tiempo real.

Automatización cuatro: cuando el proyecto cierra, Make archiva todo — archivos, notas, comunicaciones — y genera un reporte de proyecto que puedes enviar o guardar.

Todo esto corre en el plan gratuito de Make para las primeras 1,000 operaciones al mes, y el plan gratuito de Notion maneja toda la base de datos. Costo del stack al empezar: cero dólares.

Cuando escalas con el plan pago de Make y Notion Plus, estás hablando de unos $17 al mes en total. Al final del video te explico el ROI — porque los números son bastante absurdos.

---

Muy bien, vamos a construir esto. Abre Make punto com y crea un nuevo escenario.

El trigger va a ser la herramienta de formularios que uses. Yo uso Typeform aquí, pero funciona exactamente igual con Google Forms, Jotform o Tally. Misma lógica, diferente conexión.

Conecta tu cuenta de Typeform, selecciona tu formulario de intake, y configura el trigger para detectar nuevas respuestas. Make ya está escuchando. Cualquier envío nuevo dispara el escenario al instante.

Ahora agrega un módulo de Notion. Busca Notion y selecciona "Create a Database Item."

Conecta tu cuenta de Notion y apunta hacia tu base de datos de Clientes. Aquí viene la parte clave: el mapeo de campos.

Mapeas cada respuesta del formulario a la propiedad correspondiente en Notion. Nombre, correo, tipo de proyecto, presupuesto, fecha de inicio — toda la información fluye directamente del formulario al campo correcto. Sin copiar. Nunca más.

Luego agrega otro módulo de Notion para crear una sub-página dentro de ese registro. Esta se convierte en el workspace personal del cliente — donde van a vivir sus notas de proyecto, entregables y comunicaciones.

Vamos a probarlo. Envío datos de prueba — Laura Mendoza, proyecto de identidad de marca, presupuesto de $2,500.

Y listo. Laura Mendoza ya está en Notion. Todos los campos llenos. Su página de workspace creada. En aproximadamente tres segundos.

---

La automatización dos se construye sobre lo que acabamos de configurar. Después de que Notion crea el perfil del cliente, Make dispara inmediatamente un correo de bienvenida personalizado — de forma automática.

Después de tus módulos de Notion, agrega un módulo de correo. Yo uso Gmail aquí, pero SendGrid, Mailgun o cualquier conexión SMTP funciona igual.

Mapea el campo "Para" al correo del cliente desde el formulario. Para el asunto, combinas texto fijo con una variable dinámica — "Bienvenida al equipo, Laura" — personalizado para cada cliente, automáticamente.

El cuerpo del correo es una plantilla con variables. Su nombre, el tipo de proyecto, la fecha de inicio, y el enlace al portal de cliente — que construimos en el siguiente paso. Make sustituye los valores reales para cada nuevo cliente.

La experiencia del cliente: llenan el formulario, y en menos de 60 segundos tienen un correo profesional y personalizado en su bandeja. Ese es el tipo de primera impresión que genera confianza antes de haber hablado una sola vez.

No más "te mando los detalles en un momento." No más copiar y pegar tu plantilla. Simplemente sucede.

---

Esta es mi parte favorita del sistema. Cuando se crea un nuevo registro en tu base de datos de Notion, Notion genera automáticamente un portal estructurado que el cliente puede ver e interactuar con.

Así se ve el portal desde adentro. Resumen del proyecto arriba, una lista de entregables, un cronograma, la bitácora de comunicación, y la sección de archivos. Todo lo que el cliente necesita para estar al tanto — sin tener que preguntarte nada.

Esto lo configuras una sola vez como plantilla de la base de datos de Notion. Cada vez que Make crea un nuevo registro de cliente, Notion aplica la plantilla automáticamente. Todos los portales quedan idénticos, consistentes y profesionales — sin importar qué cliente sea.

Para darle acceso al cliente, haces clic en Compartir y lo invitas directamente por correo — obtiene una cuenta gratuita de Notion — o activas "Share to web" para un enlace público de solo lectura que puede guardar en favoritos.

Y ese enlace del portal es exactamente lo que va en el correo de bienvenida de la Automatización Dos. El cliente recibe el correo, hace clic en el enlace, y ya está viendo su portal de proyecto en tiempo real.

De la entrega del formulario al portal de cliente activo y compartido: menos de 90 segundos. Antes eso me tomaba 40 minutos.

---

Pausa rápida. Si quieres saltarte la parte de construirlo tú mismo y simplemente tener todo el sistema listo para importar — el blueprint del escenario de Make, las plantillas de Notion, la secuencia de correos, y la guía de configuración paso a paso — lo empaqué todo junto.

Son $67, el enlace está en la descripción. Todo pre-construido, listo para conectar tus cuentas y arrancar. Bien — terminemos con la cuarta automatización.

---

La última automatización se activa cuando termina un proyecto. En Notion, cambias el estado del cliente a "Completado" — un clic — y Make se encarga del resto.

Crea un nuevo escenario en Make. El trigger es un módulo de Notion "Watch Database Items" — está monitoreando tu base de datos de Clientes para detectar cualquier registro donde el Estado cambie a "Completado."

La primera acción archiva la página del cliente — ya sea activando una propiedad de Notion que los saca de tu vista activa, o moviéndolos a una base de datos de Archivo separada. De cualquier forma, desaparecen de tu tablero de trabajo automáticamente.

Después, Make genera el reporte del proyecto. Usando una plantilla de Google Docs — o una plantilla de Notion — llena el nombre del cliente, tipo de proyecto, fechas, lista de entregables, y las notas del proyecto. Un documento limpio, cada vez.

Por último, Make te manda el reporte a tu propio correo como notificación de cierre. Tienes el registro. El cliente está archivado. El workspace está limpio. Y no hiciste nada manualmente.

Así se ve tu dashboard de Make cuando los cuatro están corriendo. Cuatro escenarios. Activos. Silenciosos. Trabajando en segundo plano mientras tú te enfocas en el trabajo real con tus clientes.

---

Hablemos de números. Porque aquí es donde se pone interesante.

Antes de este sistema, cada nuevo cliente me costaba unos 110 minutos de administración. Con cinco clientes al mes, son más de 8 horas — fácilmente 12 si algo salía mal.

Después de la automatización, todo el ciclo me toma aproximadamente dos minutos de atención por cliente. Y esos dos minutos son solo revisar que todo se vea bien.

A $50 la hora, eso son entre $400 y $600 de capacidad facturable que recuperas cada mes. El plan pago de Make cuesta $9 al mes. Notion Plus son $8 al mes. Stack total: $17.

Eso es un retorno de 23 a 35 veces tu inversión mensual. Cada mes. Con herramientas que probablemente ibas a usar de todas formas.

---

Ambas herramientas tienen planes gratuitos — puedes construir todo lo que te mostré hoy sin gastar un peso. Los links para registrarte en Make y Notion están en la descripción. Si usas mis links apoyas el canal sin costo adicional para ti — y con el link de Notion obtienes 50% de descuento el primer año del plan pago.

Empieza gratis. Construye el sistema. Escala cuando estés listo.

---

Y si quieres la versión completa lista para usar — los blueprints de escenarios de Make, las plantillas de base de datos de Notion, la secuencia de correos de bienvenida, y la guía de configuración paso a paso — todo está en el pack combo por $67.

Todo lo que uso con mis propios clientes, pre-construido y listo para importar. El link está en la descripción.

---

Si este video te ahorró aunque sea una hora de administración esta semana, dale suscribir. Cada semana publico un video nuevo sobre cómo automatizar las partes más lentas de un negocio freelance o de SaaS. Sistemas reales, configuraciones reales, números reales. Sin relleno.

---

La semana que viene: Zapier versus Make. Cara a cara. Voy a correr las mismas cinco automatizaciones en ambas plataformas — comparando precio, complejidad y rendimiento real — para que puedas elegir la herramienta correcta para tu stack sin malgastar dinero en la equivocada. Nos vemos ahí.
