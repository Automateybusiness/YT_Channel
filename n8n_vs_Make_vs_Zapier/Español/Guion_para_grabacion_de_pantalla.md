# Video #08 — Guion para Grabación de Pantalla (Español)
# Las tres plataformas demuestran LA MISMA automatización para comparación justa:
# Trigger de Formulario → Google Sheets (Agregar fila) → Slack (Enviar mensaje) → Gmail (Enviar email)

---

## PREPARACIÓN PREVIA A LA GRABACIÓN

Antes de grabar cualquier plataforma, prepara lo siguiente:

- [ ] Una hoja de Google Sheets llamada "Leads — Demo Video" con columnas: Nombre | Email | Empresa | Fecha
- [ ] Un workspace de Slack y un canal llamado #nuevos-leads
- [ ] Una cuenta de Gmail conectada y lista para usar
- [ ] Payload de prueba: { "nombre": "Alex Carter", "email": "alex@example.com", "empresa": "Carter Media" }
- [ ] Navegador: Chrome, zoom al 110%, sin marcadores personales visibles
- [ ] Resolución de pantalla: 1920x1080
- [ ] Grabar cada plataforma en una sesión separada — no cambiar entre pestañas durante la grabación

---

## PLATAFORMA 1 — N8N (En-ocho-en)

### Qué abrir:
- Dashboard de n8n cloud: https://app.n8n.cloud
- O instancia local: http://localhost:5678

### Qué construir:
**Nombre del workflow:** "Lead Capture Demo — Video #08"

### Pantallas a mostrar paso a paso:

1. **Dashboard** — Mostrar el canvas principal de n8n. Hacer clic en "New Workflow."
2. **Añadir nodo Webhook** — Buscar "Webhook" en el panel de nodos. Añadirlo. Establecer método POST. Copiar la URL de prueba. Resaltarla claramente para el espectador.
3. **Añadir nodo Google Sheets** — Buscar "Google Sheets." Añadirlo. Conectar OAuth. Seleccionar la hoja "Leads — Demo Video." Establecer operación "Append Row." Mapear campos manualmente:
   - Nombre → {{ $json.nombre }}
   - Email → {{ $json.email }}
   - Empresa → {{ $json.empresa }}
   - Fecha → {{ $now }}
   Hacer zoom al editor de expresiones — mostrar claramente la sintaxis {{ }}.
4. **Añadir nodo Slack** — Buscar "Slack." Conectar OAuth. Establecer Resource: Message. Canal: #nuevos-leads. Componer mensaje:
   "Nuevo lead: {{ $json.nombre }} de {{ $('Webhook').item.json.empresa }}"
   Hacer zoom a la expresión para mostrar cómo funciona la referencia de campos.
5. **Añadir nodo Gmail** — Buscar "Gmail." Conectar OAuth. Establecer operación Send. Completar:
   - Para: {{ $json.email }}
   - Asunto: "Bienvenido, {{ $json.nombre }}!"
   - Cuerpo: "Hola {{ $json.nombre }}, gracias por tu interés. Nos pondremos en contacto pronto."
6. **Ejecutar prueba** — Hacer clic en "Test Workflow." Enviar petición POST de prueba desde el navegador o Postman. Mostrar todos los nodos volviéndose verdes. Mostrar el panel de salida de cada nodo.
7. **Vista final** — Alejar zoom para mostrar el flujo completo con los 4 nodos conectados y en verde.

### Momentos clave para hacer zoom:
- [ ] El editor de expresiones al construir el mensaje de Slack
- [ ] Los 4 nodos en verde después de la prueba exitosa
- [ ] El panel de datos de salida mostrando valores reales de campos

---

## PLATAFORMA 2 — MAKE (Make punto com)

### Qué abrir:
- Dashboard de Make: https://make.com/en/login
- Iniciar sesión, ir a Scenarios

### Qué construir:
**Nombre del escenario:** "Lead Capture Demo — Video #08"

### Pantallas a mostrar paso a paso:

1. **Dashboard** — Mostrar la página de escenarios de Make. Hacer clic en "Create a new scenario."
2. **Añadir módulo Webhooks** — Hacer clic en la burbuja central "+". Buscar "Webhooks." Seleccionar "Custom Webhook." Hacer clic en "Add." Copiar la URL del webhook. Resaltarla.
3. **Determinar estructura** — Hacer clic en "Re-determine data structure." Enviar POST de prueba con el payload. Mostrar cómo Make analiza los campos automáticamente.
4. **Añadir módulo Google Sheets** — Hacer clic en "+" después de Webhooks. Buscar "Google Sheets." Seleccionar "Add a Row." Conectar cuenta de Google. Seleccionar la hoja "Leads — Demo Video." Mapear campos con el método de clic de Make:
   - Nombre: clic desde datos de Webhooks
   - Email: clic desde datos de Webhooks
   - Empresa: clic desde datos de Webhooks
   Hacer zoom al panel de mapeo visual.
5. **Añadir módulo Slack** — Hacer clic en "+" después de Google Sheets. Buscar "Slack." Seleccionar "Create a Message." Canal: #nuevos-leads. Componer mensaje haciendo clic en campos de datos de Webhooks. Mostrar el panel selector de campos.
6. **Añadir módulo Gmail** — Hacer clic en "+" después de Slack. Buscar "Gmail." Seleccionar "Send an Email." Completar:
   - Para: clic en campo email desde Webhooks
   - Asunto: componer con campo nombre
   - Contenido: componer mensaje personalizado
7. **Ejecutar escenario** — Hacer clic en "Run once." Enviar POST de prueba. Ver cómo los 4 módulos se iluminan en verde de izquierda a derecha. Mostrar el registro de ejecución.
8. **Vista final** — Mostrar el escenario circular completo con los 4 módulos conectados. Alejar a vista completa.

### Momentos clave para hacer zoom:
- [ ] El mapeo de campos por punto y clic (contrastar con expresiones de n8n)
- [ ] Los módulos iluminándose en verde en secuencia durante la prueba
- [ ] El registro de ejecución mostrando el flujo de datos

---

## PLATAFORMA 3 — ZAPIER (Sei-pier)

### Qué abrir:
- Dashboard de Zapier: https://zapier.com/app/dashboard

### Qué construir:
**Nombre del Zap:** "Lead Capture Demo — Video #08"

### Pantallas a mostrar paso a paso:

1. **Dashboard** — Mostrar el inicio de Zapier. Hacer clic en "Create Zap."
2. **Añadir Trigger: Webhooks by Zapier** — Buscar "Webhooks by Zapier." Seleccionar "Catch Hook." Hacer clic en "Continue." Copiar la URL del webhook. Resaltarla.
3. **Probar trigger** — Enviar POST de prueba con el payload. Mostrar cómo Zapier encuentra el registro de prueba y muestra los valores de campos. Resaltar cómo Zapier muestra datos reales en el menú desplegable.
4. **Añadir Acción 1: Google Sheets** — Hacer clic en "+" Add Step. Buscar "Google Sheets." Seleccionar "Create Spreadsheet Row." Conectar cuenta. Seleccionar hoja "Leads — Demo Video." Mapear campos:
   - Nombre: seleccionar desde dropdown de Webhooks
   - Email: seleccionar desde dropdown de Webhooks
   - Empresa: seleccionar desde dropdown de Webhooks
   Mostrar la UI limpia de dropdown — notar contraste con expresiones de n8n.
5. **Añadir Acción 2: Slack** — Hacer clic en "+" Add Step. Buscar "Slack." Seleccionar "Send Channel Message." Canal: #nuevos-leads. Construir mensaje haciendo clic en campos del trigger de Webhooks.
6. **Añadir Acción 3: Gmail** — Hacer clic en "+" Add Step. Buscar "Gmail." Seleccionar "Send Email." Completar campos usando datos del trigger de Webhooks.
7. **Probar cada paso** — Mostrar cómo Zapier prueba cada acción individualmente con marcas de verificación verdes.
8. **Publicar Zap** — Hacer clic en "Publish." Mostrar el estado del Zap cambiando a "On."
9. **Vista final** — Mostrar el Zap publicado con todos los pasos listados verticalmente con marcas de verificación.

### Momentos clave para hacer zoom:
- [ ] La UI estilo asistente paso a paso (notar lo guiado que es vs. las otras plataformas)
- [ ] El dropdown de campos mostrando valores reales de datos de prueba
- [ ] La prueba individual de cada paso (exclusivo de Zapier)
- [ ] La vista del Zap publicado con todos los pasos

---

## POST-GRABACIÓN: PANTALLA DE TABLA COMPARATIVA

- [ ] Mostrar la tabla comparativa como gráfico a pantalla completa (ver Guion.md Sección 3)
- [ ] Resaltar cada fila mientras se menciona en el audio
- [ ] Transición: disolución de tabla a presentador para recomendaciones finales

---

## NOTAS DE EDICIÓN

- Usar pantalla dividida al discutir diferencias entre plataformas (ej: expresiones de n8n vs. mapeo por clic de Make)
- Codificar con colores las etiquetas de cada plataforma: n8n = naranja, Make = morado, Zapier = naranja/rojo (usar colores de marca)
- Añadir contador de tiempo superpuesto al construir cada flujo para mostrar comparación de tiempo
- Tiempo objetivo de construcción n8n: ~12 min (acelerar para mostrar momentos clave)
- Tiempo objetivo de construcción Make: ~8 min
- Tiempo objetivo de construcción Zapier: ~6 min
- Segmentos de demo renderizados por plataforma: mantener cada uno en 3–3.5 minutos de tiempo en pantalla

---
*Fin del Guion para Grabación de Pantalla — Video #08 | Automate Your Business*
