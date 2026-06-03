# VIDEO #03 — Checklist de Grabación de Pantalla (Español)
**Make.com para principiantes: crea tu primera automatización en 20 minutos**

---

## PREPARACIÓN ANTES DE GRABAR

### Cuentas a crear / preparar (usar cuentas de prueba limpias — NO cuentas personales)
- [ ] Crear una cuenta Gmail nueva para demos: ej. automateyb.demo@gmail.com
- [ ] Crear Google Drive (misma cuenta Google que el Gmail de prueba)
- [ ] Crear cuenta de Make.com con el Gmail de prueba
- [ ] Crear cuenta de ClickUp (plan gratuito)
- [ ] Tener Hoppscotch listo para las pruebas de webhook: hoppscotch.io (gratuito, funciona en el navegador)
- [ ] Preparar un archivo PDF o imagen para usar como adjunto de correo de prueba

### Configuración del navegador
- [ ] Usar Chrome en un perfil limpio (sin barra de marcadores visible, sin extensiones visibles)
- [ ] Zoom al 100% o 110% para legibilidad
- [ ] Ocultar barra de marcadores: Ver → Mostrar barra de marcadores → DESACTIVAR
- [ ] Abrir pestañas de antemano: Make.com, Gmail, Google Drive, ClickUp, Hoppscotch
- [ ] Resolución mínima: 1920×1080

### Configuración de grabación
- [ ] Grabar en 1920×1080 (o 2560×1440 para exportar en 4K)
- [ ] Tasa de fotogramas: 60fps
- [ ] Cursor: usar cursor grande y visible (activar en accesibilidad del sistema o app Cursor Highlighter)
- [ ] Desactivar notificaciones: modo No Molestar activado
- [ ] Cerrar todas las apps y pestañas no relevantes antes de grabar

---

## SECCIÓN 1 — GRABACIÓN DEL HOOK (0:00–1:00)

### Toma 1: Escenario corriendo (pre-grabar, se mostrará primero en el video)
- [ ] En Make.com, tener el Escenario 1 (Gmail → Drive) ya construido y probado
- [ ] Hacer clic en "Run once" y grabar la ejecución: mostrar módulos iluminándose en verde, datos fluyendo
- [ ] Hacer zoom en el tilde verde y el indicador "1 bundle processed"
- [ ] Grabar lentamente — el editor puede acelerar o desacelerar en posproducción

### Toma 2: Bandeja de Gmail con correo con adjunto
- [ ] Enviarse un correo de prueba con un PDF adjunto al Gmail de demo
- [ ] Abrir Gmail y mostrar la bandeja con ese correo visible, sin leer
- [ ] Pasar el cursor sobre el correo para mostrar el ícono de adjunto

### Toma 3: Escenario 2 corriendo (pre-grabar)
- [ ] Tener el Escenario 2 (Webhook → ClickUp + Gmail) ya construido
- [ ] Dispararlo con un envío de prueba y grabar la ejecución
- [ ] Mostrar las dos ramas paralelas iluminándose en verde simultáneamente

---

## SECCIÓN 2 — MAKE.COM VS ZAPIER (1:00–3:00)

- [ ] Navegar a make.com — mostrar la página principal (cerrar sesión si es necesario para ver la página pública)
- [ ] Navegar a make.com/pricing — resaltar el plan gratuito: 1.000 ops/mes
- [ ] Abrir nueva pestaña — ir a zapier.com/pricing — resaltar el plan gratuito: 100 tareas/mes
- [ ] Volver a Make.com pricing — tener ambas pestañas para comparación lado a lado si se hace pantalla dividida

### Demo de complejidad de escenario Make
- [ ] Tener un escenario complejo pre-construido abierto (se puede buscar en Templates — "Marketing" o "E-commerce" para encontrar uno con múltiples ramas)
- [ ] Mostrarlo brevemente — no explicarlo, solo mostrar la complejidad visual para contrastar con el estilo lineal de Zapier

---

## SECCIÓN 3 — CREACIÓN DE CUENTA Y RECORRIDO DE INTERFAZ (3:00–6:00)

- [ ] Ir a la página principal de Make.com
- [ ] Hacer clic en "Get started free" — mostrar el formulario de registro
- [ ] Mostrar el dashboard de Make.com:
  - [ ] Barra lateral izquierda: Scenarios, Templates, Connections, Webhooks, Data Stores, Keys
  - [ ] Pasar el cursor lentamente sobre cada ítem
- [ ] Hacer clic en "Scenarios" en la barra lateral izquierda
- [ ] Mostrar la lista vacía de escenarios
- [ ] Hacer clic en el botón azul "Create a new scenario"
- [ ] Mostrar el canvas en blanco del escenario:
  - [ ] Apuntar el cursor al círculo "?" central
  - [ ] Hacer hover para mostrar el tooltip si existe
- [ ] Hacer clic en el círculo central — mostrar el panel de búsqueda de apps
- [ ] Escribir "Gmail" — mostrar Gmail apareciendo en los resultados
- [ ] Presionar Escape — volver al canvas vacío

---

## SECCIÓN 4 — AUTOMATIZACIÓN 1: GMAIL → GOOGLE DRIVE (6:00–13:00)

### Paso 1: Agregar disparador Gmail Watch Emails
- [ ] Hacer clic en el círculo central del canvas
- [ ] Panel de apps se abre — escribir "Gmail"
- [ ] Hacer clic en el ícono de Gmail
- [ ] De la lista de módulos, hacer scroll hasta "Watch Emails" y hacer clic
- [ ] Aparece el modal de conexión — hacer clic en "Add"
- [ ] Se abre la pantalla de OAuth de Google — iniciar sesión con el Gmail de demo — hacer clic en Permitir
- [ ] De vuelta en Make — panel de ajustes de Watch Emails:
  - [ ] Folder: seleccionar INBOX del dropdown
  - [ ] Criteria: All mail
  - [ ] Maximum number of results: escribir "1"
  - [ ] Has attachments: activar en Sí (puede estar en un filtro o campo dedicado)
- [ ] Hacer clic en OK
- [ ] Mostrar el módulo de Gmail en el canvas

### Paso 2: Agregar acción Google Drive Upload a File
- [ ] Pasar el cursor sobre el módulo de Gmail — aparece el pequeño ícono "+" a la derecha
- [ ] Hacer clic en "+"
- [ ] Panel de apps se abre — escribir "Google Drive"
- [ ] Hacer clic en el ícono de Google Drive
- [ ] De la lista de módulos, hacer clic en "Upload a File"
- [ ] Modal de conexión — hacer clic en "Add"
- [ ] OAuth de Google para Drive — hacer clic en Permitir
- [ ] Ajustes de Upload a File:
  - [ ] Hacer clic en el campo "File Name" — aparece el panel de mapeo a la izquierda
  - [ ] Expandir el nodo "Attachments" — hacer clic en "Name"
  - [ ] Mostrar la variable apareciendo en el campo File Name (aparece como una pastilla morada/azul: Attachments[].Name)
  - [ ] Hacer clic en el campo "Data" — mapear Attachments > Data
  - [ ] Hacer clic en el selector de carpetas — navegar a la carpeta "Adjuntos de Email" (crearla si no existe)
- [ ] Hacer clic en OK
- [ ] Mostrar el escenario de dos módulos en el canvas

### Paso 3: Probar el escenario
- [ ] Antes de correr: enviar un correo de prueba con un PDF adjunto al Gmail de demo desde otro correo
- [ ] Esperar a que llegue — confirmar que está en la bandeja
- [ ] En Make — hacer clic en "Run once" (botón inferior izquierdo)
- [ ] Mostrar la ejecución del escenario:
  - [ ] Módulo Gmail: girando → tilde verde → "1 bundle"
  - [ ] Módulo Drive: girando → tilde verde → "1 bundle"
- [ ] Hacer clic en la burbuja del módulo Gmail — mostrar el panel de inspección a la derecha:
  - [ ] Metadatos del correo: remitente, asunto, fecha
  - [ ] Detalles del adjunto: nombre, tamaño, tipo MIME
- [ ] Hacer clic en la burbuja del módulo Google Drive — mostrar:
  - [ ] Nombre del archivo
  - [ ] ID del archivo en Drive
  - [ ] ID de la carpeta

### Paso 4: Verificar en Google Drive
- [ ] Abrir nueva pestaña — ir a drive.google.com
- [ ] Navegar a la carpeta "Adjuntos de Email"
- [ ] Mostrar el archivo subido con su nombre original
- [ ] Opcional: hacer clic en el archivo para mostrar que se abre correctamente

### Paso 5: Activar el escenario
- [ ] Volver al editor de escenarios de Make
- [ ] Encontrar el interruptor ON/OFF en la parte inferior izquierda
- [ ] Hacer clic para activar — cambia de color (azul o verde) y muestra "ON"
- [ ] Opcional: mostrar los ajustes de programación (ícono de reloj) para confirmar que corre cada 15 minutos en el plan gratuito

---

## SECCIÓN 5 — CTA A MITAD DEL VIDEO (13:00–13:30)
- [ ] No se necesita nueva grabación de pantalla — usar el canvas del escenario como fondo
- [ ] Superponer la tarjeta de texto: "10 plantillas de Make.com — $47 — Link en la descripción"

---

## SECCIÓN 6 — AUTOMATIZACIÓN 2: FORMULARIO → CLICKUP + EMAIL (13:30–20:30)

### Paso 1: Crear nuevo escenario + disparador Webhook
- [ ] Desde el dashboard de Make, hacer clic en "Create a new scenario"
- [ ] Canvas en blanco — hacer clic en el círculo central
- [ ] Buscar "Webhooks" — hacer clic en la app de Webhooks
- [ ] Hacer clic en "Custom webhook" de la lista
- [ ] No se necesita conexión (los webhooks son nativos) — solo hacer clic en "Add" para crear uno
- [ ] Diálogo de nombre: escribir "Formulario de contacto" — hacer clic en Save
- [ ] Mostrar la URL del webhook generada — resaltarla — hacer clic en el botón Copiar

### Paso 2: Enviar datos de prueba al webhook
- [ ] Abrir nueva pestaña — ir a hoppscotch.io
- [ ] Seleccionar método POST
- [ ] Pegar la URL del webhook en la barra de URL
- [ ] Hacer clic en pestaña "Body" — seleccionar tipo de body JSON
- [ ] Escribir este payload de prueba:
  ```json
  {
    "name": "Carlos Mendez",
    "email": "carlos@ejemplo.com",
    "message": "Hola, me interesa conocer tus servicios. ¿Podemos hablar?"
  }
  ```
- [ ] Hacer clic en Send
- [ ] Hoppscotch muestra "200 OK" o "Accepted"

### Paso 3: Confirmar que Make recibió los datos de prueba
- [ ] Volver a la pestaña de Make
- [ ] El módulo de Webhooks ahora muestra "Successfully determined" con indicador verde
- [ ] Hacer clic en OK para cerrar la configuración del módulo

### Paso 4: Agregar ClickUp Create a Task
- [ ] Pasar el cursor sobre el módulo de Webhooks — hacer clic en "+" en su borde derecho
- [ ] Buscar "ClickUp" — hacer clic en la app de ClickUp
- [ ] Hacer clic en "Create a Task"
- [ ] Hacer clic en "Add" para conectar la cuenta de ClickUp — flujo OAuth — hacer clic en Permitir
- [ ] Ajustes de Create a Task:
  - [ ] Workspace: seleccionar tu workspace de ClickUp del dropdown
  - [ ] Space: seleccionar un space
  - [ ] List: seleccionar "Nuevos Leads" (crear esta lista en ClickUp primero si es necesario)
  - [ ] Campo Name: hacer clic adentro — el panel izquierdo muestra los campos del webhook
    - Escribir "Seguimiento: " primero (texto literal)
    - Luego hacer clic en "name" de los campos del webhook para insertar la variable
    - El resultado muestra: "Seguimiento: {{1.name}}" o similar
  - [ ] Campo Description: hacer clic adentro
    - Escribir "Email: " — mapear webhook > email
    - Presionar Enter para nueva línea
    - Escribir "Mensaje: " — mapear webhook > message
  - [ ] Campo Due Date: hacer clic adentro — cambiar a modo fórmula
    - Ingresar: formatDate(addDays(now; 1); "YYYY-MM-DD")
- [ ] Hacer clic en OK

### Paso 5: Agregar Gmail Send an Email (rama paralela)
- [ ] IMPORTANTE: Hacer clic en "+" en el MÓDULO DE WEBHOOKS — NO en el módulo de ClickUp
  - Esto crea una segunda rama desde el mismo disparador
- [ ] Panel de apps se abre — buscar "Gmail" — hacer clic en Gmail
- [ ] Hacer clic en "Send an Email"
- [ ] Gmail ya está conectado — no hace falta re-autenticar
- [ ] Ajustes de Send an Email:
  - [ ] To: hacer clic en el campo — mapear webhook > email
  - [ ] Subject: escribir "Recibimos tu consulta — te contactamos pronto"
  - [ ] Content type: Text o HTML (a elección)
  - [ ] Body: escribir el template de bienvenida con el campo name mapeado al inicio:
    ```
    Hola [mapear: webhook > name],

    Muchas gracias por tu consulta. Recibí tu mensaje y me pongo en contacto dentro de las próximas 24 horas.

    ¡Quedo a tu disposición!

    Saludos,
    [Tu Nombre]
    ```
- [ ] Hacer clic en OK

### Paso 6: Probar la Automatización 2 de punta a punta
- [ ] Mostrar el canvas completo: Webhook → (rama 1) ClickUp + (rama 2) Gmail
- [ ] Hacer clic en "Run once"
- [ ] Ir a Hoppscotch y enviar el payload de prueba nuevamente
- [ ] Volver a Make — ver los tres módulos iluminarse en verde
- [ ] Hacer clic en cada módulo para mostrar sus datos de salida
- [ ] Abrir nueva pestaña → ClickUp → lista Nuevos Leads → mostrar la tarea creada con nombre, descripción y fecha de vencimiento correctos
- [ ] Abrir nueva pestaña → Gmail → Enviados → mostrar el email de bienvenida saliente con destinatario y nombre correctos en el cuerpo

### Paso 7: Activar el Escenario 2
- [ ] Volver al editor de escenarios de Make
- [ ] Activar el interruptor en ON

### Toma final del dashboard
- [ ] Volver al dashboard / lista de Scenarios de Make
- [ ] Mostrar los dos escenarios listados como ACTIVOS (indicador verde de estado)
- [ ] Pasar el cursor sobre los dos para destacarlos

---

## SECCIÓN 7 — OUTRO (20:30–22:00)
- [ ] Mostrar el dashboard de Make con los dos escenarios activos como fondo
- [ ] No se necesitan interacciones nuevas — es una sección de voz en off
- [ ] Opcional: mostrar brevemente la página de destino del pack de plantillas cuando se menciona la oferta de $47
- [ ] Terminar con la pantalla de outro (agregar en posproducción)

---

## CHECKLIST POSPRODUCCIÓN
- [ ] Revisar el material grabado — confirmar que todos los pasos de mapeo se ven claramente (hacer zoom en la edición si es necesario)
- [ ] Agregar anotaciones de zoom en momentos clave: URL del webhook, campos de fórmula, el paso de bifurcación
- [ ] Agregar superposiciones de texto para todos los [TEXTO EN PANTALLA] del guion
- [ ] Agregar marcadores de capítulo que coincidan con los timestamps de la descripción
- [ ] Difuminar o reemplazar: cualquier dirección de correo real, nombres reales, IDs específicos de cuentas
- [ ] Agregar lower thirds para los links de afiliados cuando se mencionan en la voz en off
- [ ] Miniatura: diseñar usando el logo de Make.com + etiqueta "PRINCIPIANTES" + gráfico de flujo de automatización

---

## NOTAS PARA EL EDITOR
- El paso de bifurcación en la Sección 6 Paso 5 es el momento visual más complejo — considerar agregar una anotación con texto: "Hacé clic acá — NO en ClickUp" apuntando al botón "+" del módulo Webhooks
- El panel de mapeo de datos es clave — hacer zoom cada vez que se mapean variables para que los espectadores puedan ver claramente las pastillas de variables (moradas/azules)
- Para la fórmula en el campo Due Date — agregar un fotograma congelado o cámara lenta por 2 segundos para que los espectadores puedan leerla
- La toma final del canvas mostrando las dos ramas paralelas es el visual principal — quedarse en ella 3–4 segundos antes de la ejecución del test
