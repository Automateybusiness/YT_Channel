# Video #08 — Guion (Español)
# "n8n vs Make vs Zapier: la comparativa honesta que nadie más te va a dar"
# Duración objetivo: 18–20 min
# Voz: Antoni | ElevenLabs Turbo v2.5 | Velocidad 0.92x
# Fonética: n8n = "En-ocho-en" | Zapier = "Sei-pier" | Make.com = "Make punto com"

---

## SECCIÓN 1 — GANCHO (0:00–1:30)

[VOZ]
Llevo dos años — y bastante más dinero del que quisiera admitir — probando En-ocho-en, Make punto com y Sei-pier en proyectos reales con clientes.
Y estoy cansado de los videos de comparativa que no hacen más que repetir lo que dice el marketing de cada herramienta.

Así que hoy te doy la versión honesta.
La que incluye decir en voz alta que Sei-pier es caro para lo que ofrece —
pero también que hay situaciones reales donde sigue siendo la única respuesta correcta.

Al terminar este video, vas a saber exactamente qué herramienta se adapta a TU situación.
No una respuesta genérica. La tuya.

[VISUAL]
Presentador IA en fondo de escritorio minimalista y limpio. Tono directo y seguro.

[TEXTO EN PANTALLA]
"2 años. 3 plataformas. La verdad sin filtros."

[BROLL]
Montaje rápido de 3 cortes: canvas de En-ocho-en → constructor de escenarios de Make → editor de Zaps de Sei-pier. 2 segundos cada uno.

---

## SECCIÓN 2 — POR QUÉ ESTA COMPARATIVA ES DISTINTA (1:30–3:00)

[VOZ]
Antes de entrar en las herramientas, déjame explicar por qué la mayoría de comparativas fallan.

Comparan funciones como si todos los usuarios tuvieran las mismas necesidades. Y no es así.
Un freelancer que construye automatizaciones para clientes tiene prioridades completamente distintas
a una startup con un equipo de operaciones de cinco personas.
Y un desarrollador que puede hacer self-hosting no tiene nada en común con un emprendedor
que simplemente quiere que las cosas funcionen sin tocar una terminal.

Entonces así es como lo vamos a hacer.
Voy a evaluar cada plataforma en cuatro criterios: precio, facilidad de uso, potencia real, y para quién está diseñada de verdad.
Después voy a demostrar exactamente la misma automatización en las tres —
para que veas la diferencia real en la experiencia de trabajo.
Y al final te doy una recomendación clara según tu perfil.

[VISUAL]
Gráfico tipo slide: cuatro criterios con íconos — Precio | Facilidad | Potencia | Para quién

[TEXTO EN PANTALLA]
"4 criterios. La misma demo. Recomendación clara."

---

## SECCIÓN 3 — RESUMEN DE CRITERIOS (3:00–4:30)

[VOZ]
Vamos con el marco comparativo.

En precio:
En-ocho-en es gratuito si haces self-hosting — pagas cero. Su versión cloud empieza en unos nueve dólares al mes.
Make punto com empieza en nueve dólares al mes y te da diez mil operaciones.
Sei-pier empieza en veinte dólares y se vuelve muy caro cuando escala.

En facilidad de uso:
Sei-pier gana en simplicidad pura — está diseñado para personas que nunca han tocado una automatización.
Make punto com tiene una curva de aprendizaje ligeramente mayor, pero sigue siendo muy visual e intuitivo.
En-ocho-en tiene la curva más pronunciada de los tres — pero si te manejas con APIs y lógica, el retorno es enorme.

En potencia:
En-ocho-en es el más poderoso. Es open source, puedes ejecutar JavaScript personalizado dentro de tus flujos,
conectarte a cualquier API y construir lógica de ramificación compleja.
Make punto com es genuinamente potente para la mayoría de casos de uso empresariales reales.
Sei-pier es el más limitado en lo que realmente puedes construir.

Para quién:
En-ocho-en — desarrolladores y power users técnicos.
Make punto com — freelancers y agencias pequeñas que gestionan automatizaciones para clientes.
Sei-pier — equipos no técnicos que necesitan confiabilidad por encima de todo.

[PANTALLA]
Mostrar la tabla comparativa como gráfico a pantalla completa:

| Criterio    | n8n              | Make        | Zapier              |
|-------------|------------------|-------------|---------------------|
| Precio      | Gratis (self-host)| $9/mes     | $20/mes             |
| Facilidad   | Media            | Alta        | Muy alta            |
| Potencia    | Muy alta         | Alta        | Media               |
| Mejor para  | Desarrolladores  | Freelancers | Equipos no técnicos |

[TEXTO EN PANTALLA]
"¿Cuál gana? Depende completamente de TI."

---

## SECCIÓN 4 — LA AUTOMATIZACIÓN DE DEMO (4:30–5:30)

[VOZ]
Esta es la automatización que voy a construir en las tres plataformas.
Es un flujo real que uso con clientes —
suficientemente simple para seguirlo, pero suficientemente complejo para mostrar diferencias reales.

Paso uno: un nuevo lead completa un formulario.
Paso dos: ese lead se agrega a una hoja de Google Sheets.
Paso tres: se envía un mensaje de Slack para notificar al equipo.
Paso cuatro: se envía un email de bienvenida personalizado por Gmail.

Cuatro pasos. La misma lógica. Tres plataformas. Empecemos.

[PANTALLA]
Mostrar diagrama limpio del flujo:
[Trigger: Formulario] → [Google Sheets: Agregar fila] → [Slack: Enviar mensaje] → [Gmail: Enviar email]

[TEXTO EN PANTALLA]
"La misma automatización. 3 plataformas. Tú decides."

---

## SECCIÓN 5 — EN-OCHO-EN EN PROFUNDIDAD (5:30–9:00)

[VOZ]
Empecemos con En-ocho-en.

En-ocho-en es open source. Puedes descargarlo, ejecutarlo en tu propio servidor y pagar cero.
O usar su versión cloud por unos nueve dólares al mes.
Para usuarios avanzados, hacer self-hosting en un VPS de cinco dólares en Hetzner es una opción real —
obtienes flujos ilimitados, ejecuciones ilimitadas, sin costos por tarea.

[PANTALLA]
Mostrar el dashboard de En-ocho-en. Hacer clic en el canvas del workflow.

[VOZ]
Este es el canvas de En-ocho-en. Editor basado en nodos — cada bloque es un nodo, conectado con flechas.
Voy a añadir primero un nodo Webhook. Este recibe los datos del formulario.

[PANTALLA]
Añadir nodo Webhook. Configurarlo. Mostrar la URL del webhook generada.

[VOZ]
Ahora un nodo de Google Sheets para escribir el lead en nuestra hoja de cálculo.
Observa que estoy mapeando los campos manualmente — nombre, email, empresa.
Esto requiere más trabajo que las otras dos plataformas.
Pero tienes control total sobre exactamente qué va dónde.

[PANTALLA]
Añadir nodo Google Sheets. Mostrar la interfaz de mapeo de campos con entrada manual.

[VOZ]
Ahora Slack. Aquí es donde En-ocho-en muestra su potencia.
Uso expresiones — llaves dobles — para construir un mensaje dinámico.
Puedo escribir "Nuevo lead:" y luego extraer el campo de nombre directamente desde los datos del webhook.
Este motor de expresiones es increíblemente flexible una vez que lo aprendes.

[PANTALLA]
Añadir nodo Slack. Abrir el editor de expresiones. Mostrar la referencia de variables con {{ $json.name }}.

[VOZ]
Y ahora Gmail para el email de bienvenida personalizado.
Mismo enfoque — referenciando el nombre y email del lead desde el nodo anterior.

[PANTALLA]
Añadir nodo Gmail. Componer email con campos dinámicos.

[VOZ]
Vamos a probarlo. Los cuatro nodos se volvieron verdes. Todo funcionó.

Eso me tomó unos doce minutos, y ya conozco bien En-ocho-en.
Para alguien que empieza, espera entre treinta y cuarenta y cinco minutos,
principalmente por las expresiones y las conexiones de OAuth.
La documentación es sólida, pero la herramienta asume cierta comodidad técnica.

¿El beneficio? Este flujo no me cuesta nada por ejecución. Cero costos por tarea.
Si quiero agregar un quinto paso, un décimo, cien ejecuciones diarias —
el costo se mantiene exactamente igual. Esa es la ventaja de En-ocho-en.

[TEXTO EN PANTALLA]
"n8n: Máxima potencia. Mínimo costo. Requiere comodidad técnica."

[BROLL]
Mostrar el foro de la comunidad de En-ocho-en. Mostrar la página de documentación.

---

## SECCIÓN 6 — MAKE EN PROFUNDIDAD (9:00–12:30)

[VOZ]
Ahora construyamos el mismo flujo en Make punto com — antes conocido como Integromat.

El plan gratuito de Make punto com te da mil operaciones al mes — suficiente para aprender y probar.
Su primer nivel de pago son nueve dólares al mes: diez mil operaciones, ejecuciones más frecuentes.
Para la mayoría de freelancers que trabajan con clientes, eso es más que suficiente.

[PANTALLA]
Mostrar el dashboard de Make. Hacer clic en "Create a new scenario."

[VOZ]
El canvas de Make punto com tiene una sensación diferente a En-ocho-en.
Es más pulido desde el primer momento.
Los módulos son circulares, las conexiones son fluidas,
y toda la interfaz simplemente se siente diseñada para ser usada por humanos.

Voy a agregar el primer módulo — Webhooks — para recibir los datos del formulario.
Ahora Google Sheets. Observa cómo Make punto com maneja el mapeo de campos.
En lugar de escribir expresiones, simplemente hago clic en el campo del paso anterior.
Nombre — clic. Email — clic. Empresa — clic.
Sin llaves. Sin sintaxis que recordar. Solo seleccionar.

[PANTALLA]
Añadir módulo Google Sheets. Mostrar el mapeo de datos por punto y clic.

[VOZ]
Aquí es donde Make punto com brilla para quienes no son desarrolladores.
Los datos son visuales. Puedo ver exactamente qué está fluyendo por cada conexión.
No hay nada opaco en el proceso.

Ahora Slack. Y Gmail. Y corremos el escenario.

[PANTALLA]
Añadir módulos Slack y Gmail. Hacer clic en "Run once." Mostrar todos los módulos en verde.

[VOZ]
Listo. Todo verde. Eso me tomó unos ocho minutos.
Alguien que nunca ha automatizado nada antes probablemente lo haga en quince o veinte minutos.
La interfaz te guía de verdad.

Mi opinión honesta sobre Make punto com: es el punto medio perfecto para freelancers.
No es tan barato como En-ocho-en en self-hosting — pero está muy lejos del precio de Sei-pier.
Y resuelve el noventa por ciento de los casos de uso de automatización empresarial real sin llegar a un límite.

Yo uso Make punto com para la mayoría de mi trabajo con clientes.
Si quieres probarlo, mi link de afiliado está en la descripción.

[TEXTO EN PANTALLA]
"Make: El punto medio perfecto para freelancers → [LINK_AFILIADO_MAKE]"

[BROLL]
Mostrar la galería de templates de Make. Mostrar la biblioteca de escenarios.

---

## SECCIÓN 7 — CTA A MITAD DEL VIDEO (12:30–13:00)

[VOZ]
Un momento — si este video te está ayudando a decidir qué herramienta usar,
dale like y suscríbete.
Publico contenido de automatización y herramientas de IA todas las semanas — sin patrocinios ni relleno, solo pruebas reales.

Y quédate hasta el final — voy a mostrarte algo que construí específicamente para usuarios de Make punto com
que te va a ahorrar horas de configuración.

[VISUAL]
Animación de suscripción superpuesta. Pausa breve.

[TEXTO EN PANTALLA]
"Like + Suscríbete → Contenido de automatización cada semana"

---

## SECCIÓN 8 — ZAPIER EN PROFUNDIDAD (13:00–16:00)

[VOZ]
Bien. Sei-pier. El que todo el mundo conoce.

Sei-pier existe desde 2011. Tiene más de seis mil integraciones de aplicaciones —
más que cualquier otra plataforma de automatización en el mercado.
Y es genuinamente la herramienta de automatización más fácil de usar. Sin discusión.

Pero también es la más cara cuando empiezas a hacer trabajo real.
Su plan gratuito: cinco Zaps, cien tareas al mes.
Primer plan de pago: veinte dólares al mes — y solo te da 750 tareas.
Compara eso con las diez mil operaciones de Make punto com por nueve dólares.
Los números no cuadran para usuarios que escalan.

[PANTALLA]
Mostrar el dashboard de Sei-pier. Hacer clic en "Create Zap."

[VOZ]
Voy a construir el mismo flujo. Observa cómo Sei-pier te guía en cada paso.

En cada punto valida tu conexión, te muestra datos de prueba
y te dice si algo está mal antes de que publiques.
Esto es genuinamente excelente si nunca has construido una automatización antes.

El mapeo de campos en Sei-pier es limpio — seleccionas los datos desde un menú desplegable
y te muestra los valores reales del registro de prueba.
Alguien que empieza entiende inmediatamente qué está pasando. No hay ambigüedad.

[PANTALLA]
Añadir trigger Webhook, acción Google Sheets, acción Slack, acción Gmail. Mostrar el asistente paso a paso.

[VOZ]
Probemos. Funcionó perfectamente. Eso me tomó unos seis minutos.
Sei-pier es el más rápido para configurar flujos simples.

¿Por qué entonces no lo recomiendo para freelancers y power users?

Porque el precio se deteriora rápido.
Una sola automatización que se ejecuta cincuenta veces al día
alcanza el límite del plan básico de Sei-pier en dos semanas.
Con Make punto com, el mismo uso funciona cómodamente durante meses.

Dicho esto — aquí es donde Sei-pier es la respuesta correcta:
si estás construyendo automatizaciones para un cliente corporativo grande
con departamento de cumplimiento, equipo de IT que no toca herramientas open source,
y cero tolerancia al riesgo técnico —
el soporte, los acuerdos de tiempo de actividad y el marketplace de Sei-pier no tienen rival.
El costo premium compra algo real en esos entornos.

[TEXTO EN PANTALLA]
"Zapier: Ideal para equipos corporativos. Caro para freelancers y power users."

[BROLL]
Mostrar la página de más de 6.000 integraciones de Sei-pier.

---

## SECCIÓN 9 — TABLA COMPARATIVA + RECOMENDACIONES FINALES (16:00–18:00)

[VOZ]
Resumamos todo.

[PANTALLA]
Mostrar la tabla comparativa completa. Destacar cada fila mientras se menciona.

[VOZ]
En precio: En-ocho-en gana si puedes hacer self-hosting. Make punto com gana en valor en la nube. Sei-pier es el más caro.

En facilidad de uso: Sei-pier es el más sencillo — sin discusión. Make punto com le sigue de cerca. En-ocho-en tiene una curva real de aprendizaje.

En potencia: En-ocho-en es el más capaz — puedes escribir JavaScript dentro de tus flujos. Make punto com maneja lógica empresarial compleja con solvencia. Sei-pier es el más limitado.

Ahora — mis recomendaciones por perfil.

Perfil uno: eres desarrollador, freelancer técnico, o alguien cómodo con APIs y línea de comandos.
Usa En-ocho-en. Haz self-hosting en un VPS barato. Ejecuta flujos ilimitados a un costo prácticamente cero.
La inversión inicial de configuración vale la pena.

Perfil dos: eres freelancer o agencia pequeña que construye automatizaciones para clientes.
Usa Make punto com. Es la plataforma que yo uso personalmente para la mayor parte de mi trabajo.
El equilibrio entre potencia, precio y usabilidad es el mejor del mercado ahora mismo.
Link en la descripción.

Perfil tres: eres un fundador no técnico, o parte de un equipo corporativo
donde la confiabilidad y la cobertura de apps importan más que el costo.
Usa Sei-pier. El gasto adicional se justifica por la reducción del riesgo operacional.

[TEXTO EN PANTALLA]
"Desarrollador → n8n | Freelancer → Make | Corporativo / No técnico → Zapier"

---

## SECCIÓN 10 — CTA AFILIADOS + PRODUCTO (18:00–19:00)

[VOZ]
Dos cosas antes de irte.

Una — si quieres probar Make punto com, mi link de afiliado está en la descripción.
No te cuesta nada extra y me ayuda a seguir con este canal.
Lo mismo para Sei-pier — el link también está si eso es lo tuyo.

[TEXTO EN PANTALLA]
"Prueba Make → [LINK_AFILIADO_MAKE]"
"Prueba Zapier → [LINK_AFILIADO_ZAPIER]"

[VOZ]
Dos — construí un pack de diez flujos de Make punto com listos para producción,
diseñados para freelancers.
Son automatizaciones que yo realmente uso en proyectos con clientes.
Captura automatizada de leads y entrada en CRM, secuencias de onboarding de clientes,
recordatorios de facturas, programación de contenido en redes sociales, y más.

Los diez están pre-construidos, listos para importar en Make punto com con un clic,
y vienen con instrucciones completas de configuración.

Cuarenta y siete dólares. Pago único. Sin suscripción.
El link está en la descripción.

[PANTALLA]
Mostrar preview del pack de flujos de Make — lista de los 10 templates.

[TEXTO EN PANTALLA]
"10 flujos Make listos para usar — $47 único → [LINK_PRODUCTO_TEMPLATES]"

---

## SECCIÓN 11 — SUSCRIPCIÓN + OUTRO (19:00–19:45)

[VOZ]
Si esta comparativa te ayudó a tomar la decisión correcta — suscríbete.
Hago contenido de automatización en profundidad cada semana.
Pruebas reales, flujos reales, sin relleno.

La próxima semana — Video número nueve — te muestro cómo construir un sistema completo de onboarding de clientes usando Make punto com.
Desde el primer formulario de contacto hasta el contrato firmado y la secuencia de bienvenida automatizada.
Completamente automatizado. Paso a paso.

Ese video te va a ahorrar horas cada semana.
Suscríbete para que no te lo pierdas.

Nos vemos en el siguiente.

[VISUAL]
Pantalla final con botón de suscripción, vista previa en miniatura del Video #09.
Logo del canal en la esquina.

[TEXTO EN PANTALLA]
"Siguiente: Sistema completo de onboarding de clientes en Make → Video #09"

[BROLL]
Clip breve de preview del escenario de Make del próximo Video #09.

---
*Fin del Guion — Video #08 | Automate Your Business*
