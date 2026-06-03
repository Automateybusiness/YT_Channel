# Guion para Grabación de Pantalla — Video #06 (Español)
# "Cómo automaticé toda mi gestión de clientes con Make + Notion (números reales)"
# Cliente ficticio: Laura Mendoza | laura@ejemplo.com | Identidad de Marca | $2,500 | Inicio: 15 de junio

---

## CHECKLIST DE PREPARACIÓN PREVIA

- [ ] Cuenta de Make.com iniciada sesión (plan gratuito o Core)
- [ ] Cuenta de Notion iniciada sesión con base de datos "Clientes" lista
- [ ] Cuenta de Typeform con formulario de intake creado (o Google Forms)
- [ ] Gmail conectado a Make
- [ ] Base de datos "Clientes" en Notion con estas propiedades: Nombre (Título), Email (Email), Tipo de Proyecto (Select), Presupuesto (Number), Fecha de Inicio (Date), Estado (Select: Activo / Completado), Link del Portal (URL)
- [ ] Plantilla de base de datos creada en Notion (layout del portal de cliente)
- [ ] Todas las pestañas del navegador abiertas: Make, Notion, Typeform, Gmail
- [ ] Resolución de pantalla: 1920×1080 | Zoom del navegador: 110% para legibilidad
- [ ] Resaltador de cursor ACTIVADO

---

## ESCENA 1 — GANCHO (Grabar al final, cuando el sistema completo esté listo)

**Qué mostrar:**
- Escenario completo de Make corriendo en vivo (los 4 módulos conectados)
- Presionar "Run once" con datos de Laura Mendoza pre-cargados en Typeform
- Ver la ejecución: módulos se vuelven verdes en secuencia
- Corte inmediato a Notion — perfil de Laura Mendoza ya apareció
- Resaltar: Nombre, Email, Tipo de Proyecto, Presupuesto, Fecha de Inicio — todos llenos
- Mostrar la sub-página de workspace creada dentro de su registro

**Momento visual clave:** La cascada de palomitas verdes en Make, luego el corte inmediato a Notion con el perfil nuevo visible.

---

## ESCENA 2 — AUTOMATIZACIÓN 1: Formulario → Perfil en Notion

### Paso 1: Crear el Escenario en Make

**URL:** make.com → Dashboard
- [ ] Clic en "Create a new scenario" (botón azul, arriba a la derecha)
- [ ] Clic en el círculo "+" del centro para agregar el primer módulo
- [ ] Buscar: "Typeform"
- [ ] Seleccionar: **Typeform → Watch Responses**

**Mostrar en pantalla:**
- El canvas del escenario vacío
- La barra de búsqueda de módulos
- Typeform apareciendo en los resultados

### Paso 2: Configurar el Trigger de Typeform

- [ ] Clic en "Add" para conectar cuenta de Typeform
- [ ] Autenticarse con Typeform (mostrar el flujo OAuth brevemente)
- [ ] Form ID: seleccionar tu formulario de contacto desde el dropdown (ej. "Formulario de Intake de Nuevos Clientes")
- [ ] Dejar el campo "Limit" en el valor por defecto

**Mostrar en pantalla:**
- El panel de configuración del módulo Typeform
- El dropdown del formulario con tu formulario seleccionado

### Paso 3: Agregar Módulo de Notion — Crear Item en Base de Datos

- [ ] Clic en el ícono "+" a la derecha del módulo de Typeform
- [ ] Buscar: "Notion"
- [ ] Seleccionar: **Notion → Create a Database Item**
- [ ] Conectar cuenta de Notion (OAuth)
- [ ] Database ID: seleccionar "Clientes" desde el dropdown

**Mapeo de Campos (mostrar cada uno con claridad):**

| Variable de Make | Propiedad de Notion | Tipo |
|---|---|---|
| `{{1.answers[0].text}}` (P1: Nombre completo) | Nombre | Título |
| `{{1.answers[1].email}}` (P2: Email) | Email | Email |
| `{{1.answers[2].choice.label}}` (P3: Tipo de Proyecto) | Tipo de Proyecto | Select |
| `{{1.answers[3].number}}` (P4: Presupuesto) | Presupuesto | Number |
| `{{1.answers[4].date}}` (P5: Fecha de Inicio) | Fecha de Inicio | Date |
| "Activo" (texto estático) | Estado | Select |

**Mostrar en pantalla:**
- La interfaz de mapeo con cada campo siendo configurado
- Zoom en el selector de variables — mostrar las variables de respuesta de Typeform

### Paso 4: Agregar Módulo de Notion — Crear Página (Workspace del Cliente)

- [ ] Clic en "+" después del módulo de Notion anterior
- [ ] Seleccionar: **Notion → Create a Page**
- [ ] Tipo de parent: Database item
- [ ] Parent ID: mapear `{{2.id}}` (el ID del item recién creado)
- [ ] Título: mapear `{{1.answers[0].text}}` + " — Workspace"
- [ ] Ícono: pegar un emoji relevante (ej. 📁)

**Mostrar en pantalla:**
- La configuración del módulo Create a Page
- El Parent ID siendo mapeado desde la salida del módulo anterior

### Paso 5: Probar con Laura Mendoza

- [ ] Clic en "Run once"
- [ ] Enviar Typeform con: Nombre: Laura Mendoza | Email: laura@ejemplo.com | Tipo de Proyecto: Identidad de Marca | Presupuesto: 2500 | Fecha de Inicio: 2024-06-15
- [ ] Ver ejecución en Make — todos los módulos en verde
- [ ] Cambiar a Notion — mostrar a Laura Mendoza en la base de datos de Clientes
- [ ] Entrar a su registro — mostrar todas las propiedades llenas
- [ ] Entrar a su página de Workspace — mostrar que existe y está vacía (lista para usar)

---

## ESCENA 3 — AUTOMATIZACIÓN 2: Correo de Bienvenida Personalizado

### Paso 1: Agregar Módulo de Gmail al Escenario Existente

- [ ] En el mismo escenario, clic en "+" después del último módulo de Notion
- [ ] Buscar: "Gmail"
- [ ] Seleccionar: **Gmail → Send an Email**
- [ ] Conectar cuenta de Gmail

### Paso 2: Configurar el Correo

**Campos a configurar (mostrar cada uno con claridad):**

| Campo | Valor |
|---|---|
| Para | `{{1.answers[1].email}}` |
| Asunto | `Bienvenida al equipo, {{1.answers[0].text}}!` |
| Tipo de contenido | HTML |
| Cuerpo | (ver plantilla abajo) |

**Plantilla del cuerpo del correo (pegar en el campo Body):**

```
Hola {{1.answers[0].text}},

¡Bienvenida! Estoy emocionado de trabajar contigo en tu proyecto de {{1.answers[2].choice.label}}.

Aquí está el resumen de lo que confirmamos:

Proyecto: {{1.answers[2].choice.label}}
Presupuesto: ${{1.answers[3].number}}
Fecha de Inicio: {{1.answers[4].date}}

Tu portal de proyecto ya está activo:
[LINK DEL PORTAL — mapear {{3.url}} del módulo Notion Create Page]

Tu próximo paso es revisar el portal y confirmar que los detalles del proyecto se ven correctos. Te contactaré en menos de 24 horas con el plan detallado de inicio.

¡Nos vemos pronto!

[Tu Nombre]
[Tu Negocio]
```

**Mostrar en pantalla:**
- El campo Body con las variables resaltadas
- Zoom en el campo "Para" siendo mapeado
- El asunto con la variable dinámica del nombre

### Paso 3: Probar

- [ ] Ejecutar el escenario nuevamente con los datos de Laura Mendoza
- [ ] Cambiar a Gmail (o bandeja de prueba) — mostrar el correo recibido
- [ ] Hacer zoom en: asunto personalizado, tipo de proyecto, presupuesto, fecha de inicio, link del portal

---

## ESCENA 4 — AUTOMATIZACIÓN 3: Portal de Cliente (Configuración de Plantilla en Notion)

### Paso 1: Crear la Plantilla del Portal en Notion

- [ ] Abrir Notion → base de datos de Clientes
- [ ] Clic en la flecha del dropdown junto a "+ New" → "New template"
- [ ] Nombrar la plantilla: "Portal de Cliente"
- [ ] Construir la estructura de la plantilla:

**Secciones a mostrar siendo creadas:**

```
# [Nombre del Cliente] — Portal de Proyecto

## Resumen del Proyecto
[Descripción breve del proyecto — llenar al inicio]
Estado: Activo | Fecha de Inicio: [fecha] | Fecha Objetivo de Cierre: [fecha]

## Entregables
☐ Entregable 1
☐ Entregable 2
☐ Entregable 3

## Cronograma
| Fase | Inicio | Fin | Estado |
|------|--------|-----|--------|
| Descubrimiento | | | |
| Diseño | | | |
| Entrega | | | |

## Bitácora de Comunicación
[Fecha — nota — acción a tomar]

## Archivos y Recursos
[Arrastra archivos aquí o pega links]
```

- [ ] Guardar la plantilla
- [ ] Mostrar cómo configurarla como plantilla predeterminada para nuevos registros

**Mostrar en pantalla:**
- El editor de plantillas en Notion
- Cada sección siendo escrita
- El toggle de "Establecer como predeterminada"

### Paso 2: Compartir el Portal

- [ ] Abrir el registro de Laura Mendoza → entrar a su página de Workspace
- [ ] Aplicar la plantilla del portal (o mostrarla ya aplicada si está configurada como predeterminada)
- [ ] Clic en "Share" (arriba a la derecha)
- [ ] Activar "Share to web"
- [ ] Clic en "Copy link"
- [ ] Pegar ese link en el campo Body del módulo de correo en Make (donde está el placeholder del link del portal)

**Mostrar en pantalla:**
- El menú de Share
- El toggle de "Share to web" siendo activado
- El link siendo copiado
- Volver a Make y pegar el link

---

## ESCENA 5 — AUTOMATIZACIÓN 4: Cierre, Archivo y Reporte de Proyecto

### Paso 1: Crear un Nuevo Escenario en Make

- [ ] Dashboard de Make → "Create a new scenario"
- [ ] Primer módulo: **Notion → Watch Database Items**
- [ ] Base de datos: Clientes
- [ ] Filtro: Estado = "Completado" (usar la opción de filtro en el módulo)

**Mostrar en pantalla:**
- El trigger de Notion siendo configurado
- La configuración del filtro — propiedad Estado, igual a, "Completado"

### Paso 2: Archivar el Registro del Cliente

- [ ] "+" → **Notion → Update a Page**
- [ ] Page ID: mapear `{{1.id}}` desde el trigger de Notion
- [ ] Agregar actualización de propiedad: "Archivado" → true (o actualizar Estado a "Archivado")

**Alternativa (mostrar cualquiera de las dos):**
- Actualizar una propiedad llamada "Fecha de Archivo" con la fecha de hoy usando `{{now}}`
- Esto los saca de la vista del dashboard activo

**Mostrar en pantalla:**
- El módulo Update a Page
- La propiedad siendo actualizada
- Cómo la vista del dashboard activo ahora excluye los registros Completados (mostrar un filtro en la base de datos de Notion)

### Paso 3: Generar el Reporte del Proyecto (Google Docs)

- [ ] "+" → **Google Docs → Create a Document from Template**
- [ ] Plantilla: seleccionar tu plantilla de reporte de proyecto desde Google Drive
- [ ] Mapear las variables:

| Variable de la Plantilla | Mapeo en Make |
|---|---|
| `{{nombre_cliente}}` | `{{1.properties.Nombre.title[0].plain_text}}` |
| `{{tipo_proyecto}}` | `{{1.properties.Tipo de Proyecto.select.name}}` |
| `{{fecha_inicio}}` | `{{1.properties.Fecha de Inicio.date.start}}` |
| `{{fecha_cierre}}` | `{{formatDate(now; "YYYY-MM-DD")}}` |
| `{{presupuesto}}` | `{{1.properties.Presupuesto.number}}` |

**Mostrar en pantalla:**
- El módulo de Google Docs
- El mapeo de variables de la plantilla
- Vista previa de cómo se ve la plantilla del reporte en Google Drive

### Paso 4: Enviar Correo de Notificación

- [ ] "+" → **Gmail → Send an Email**
- [ ] Para: tu propio correo de negocio
- [ ] Asunto: `Proyecto cerrado: {{1.properties.Nombre.title[0].plain_text}}`
- [ ] Cuerpo: "El proyecto de [Nombre del Cliente] fue marcado como completado y archivado. Ver reporte: [link al Google Doc generado]"
- [ ] Mapear la URL del Google Doc desde el módulo anterior

**Mostrar en pantalla:**
- El módulo final de Gmail
- El correo de notificación siendo configurado

### Paso 5: Probar Automatización 4

- [ ] En Notion, cambiar el Estado de un cliente de prueba a "Completado"
- [ ] Volver a Make, clic en "Run once"
- [ ] Ver el escenario ejecutarse
- [ ] Mostrar: registro del cliente actualizado en Notion, Google Doc generado, correo recibido

---

## ESCENA FINAL — Vista General del Dashboard

- [ ] Ir al dashboard principal de Make → pestaña "Scenarios"
- [ ] Mostrar todos los escenarios listados:
  - ✅ Intake de Cliente → Perfil en Notion + Correo
  - ✅ Cierre de Proyecto → Archivo + Reporte
- [ ] Mostrar cada escenario con indicador verde "Active" y marca de tiempo de última ejecución

**Lo que decir en cámara (ya está en Voz.md):** Cuatro escenarios. Activos. Silenciosos. Trabajando.

---

## NOTAS TÉCNICAS PARA LA GRABACIÓN

- Resolución: 1920×1080
- Zoom del navegador: 110% (Make), 100% (Notion)
- Ocultar la barra de marcadores para una apariencia limpia
- Usar la herramienta de spotlight del cursor al configurar los módulos
- Mover el mouse despacio sobre los menús desplegables — dejar tiempo para leer las opciones
- Al mapear variables, pausar 2–3 segundos en cada campo mapeado para que sea legible
- Grabar el correo llegando en tiempo real si es posible (agrega autenticidad)
- Para la escena del gancho: grabar después de que todo esté construido. Usar ejecución real, no datos cacheados.
