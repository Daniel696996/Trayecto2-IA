# Bitácora Individual de Desarrollo — Asistente de IA TYR

> **Proyecto:** TYR — Inteligencia con carácter (Asistente acompañante para WhatsApp Web)  
> **Autor:** José Daniel Pabón Villanueva  
> **Rol en el proyecto:** Desarrollador Backend y soporte de integración con IA (Claude y OpenCode)  
> **Integrantes de la célula:**
> - José Daniel Pabón Villanueva
> - Francisco Javier Salgado Hernández
> - Esneider Andrei Muñoz Vélez
> - Diego Alejandro Agudelo Torres

---

## Objetivo del Taller

Diseñar, desarrollar y validar un prototipo funcional de asistente de inteligencia artificial ético y seguro integrado visualmente sobre WhatsApp Web (**TYR**), aplicando ingeniería de prompts estructurada, filtros de privacidad previa y posterior (guardrails), bloqueos de alto impacto y conexión modular mediante servidor proxy en Python para APIs de modelos generativos.

---

## SEMANA 1: Creación del Asistente IA y Maquetación de los 4 Estados

### Contexto y flujo de trabajo
- En la semana 1 debiamos de crear una maqueta navegable y flujo de interaccion, diseñando un sistema que se equivocase y mostrar sus 4 estados ("Vacio, Cargando, Respuesta y Error"), para el final del dia debiamos entregar la idea del proyecto con una maquetacion funcional. 

1. **Ideación en célula:** Dividimos las responsabilidades entre los integrantes para definir las características visuales, el comportamiento de la burbuja flotante y la experiencia de usuario del panel conversacional.
2. **Depuración del prompt:** Dividimos y filtramos el trabajo del prompt logrando que todos los integrantes del equipo trabajaran en el, logrando una maquetacion con conceptos libres y funcional acorde con la documentacion.
3. **Maquetación con Claude (Aporte individual):** Utilizando la metodología aprendida en el Trayecto 1 (usar una IA para estructurar el prompt maestro y ejecutarlo en otra), me encargué de llevar el prompt acordado por el equipo hacia **Claude** para generar la maquetación funcional en **HTML y CSS** (`index.html` y `styles.css`).
4. **Estados implementados:** Se estructuró la interfaz bajo un gestor centralizado (`TyrStateManager`) contemplando los **4 estados principales**:
   - **Vacío (`empty`):** Saludo inicial, aviso de IA responsable y sugerencias rápidas interactivas.
   - **Cargando (`loading`):** Animación rúnica con mensajes de progreso objetivos y limpieza segura de temporizadores.
   - **Respuesta (`response`):** Resumen estructurado del hilo de conversación, selector de tonos (Formal, Amigable, Profesional, Directo, Creativo), fuentes transparentes y botones de acción.
   - **Error (`error`):** Manejo claro de fallos de conexión o lectura, selector de motivo y flujo de reintento bajo control humano.

### Prompt Final — Semana 1
## First Prompt

```xml
<role>
Actúa como un Arquitecto Frontend Senior y Diseñador UI/UX especializado en interfaces conversacionales escalables, diseño modular y asistentes de IA. Tu tarea es evolucionar una maquetación HTML/CSS/JS autocontenida existente sin romper su identidad visual ni su base de código.
</role>

<input_baseline>
Toma como base el archivo `index.html` actual del proyecto **TYR — Inteligencia con carácter** (estética futurista minimalista nórdica, tipografías `Cinzel` y `Sora`, variables CSS `--bg-obsidian`, `--bg-slate`, `--bg-glass`, `--metal-titanium`, `--metal-silver`, `--metal-gradient`, `--accent-cyan`, `--accent-emerald`, `--status-warning`, `--status-error`, logotipo SVG circular con runa Tiwaz, burbuja flotante inferior izquierda, panel conversacional, mock de WhatsApp Web de fondo y barra de desarrollo `#devSwitcher`).
</input_baseline>

<requested_changes>
Aplica los siguientes cambios y mejoras manteniendo todo en un único archivo `index.html` limpio, escalable y listo para conectar en el futuro un agente real de inteligencia artificial:

1. **Unificación y escalabilidad de los estados (Vacío, Cargando, Respuesta, Error):**
  - Unifica la gestión de estados bajo un gestor de estado centralizado y escalable (por ejemplo, un objeto/controlador `TyrStateManager` o `appState` con historial de mensajes/eventos y estado actual `'empty' | 'loading' | 'response' | 'error'`), preparado para enchufar en el futuro un servicio/agente de IA real (ej. `async function runTyrAgent(payload)`).
  - Haz que los estados se integren de forma coherente y escalable en la vista del panel (permitiendo que el usuario vea el contexto/historial o los bloques de estado sin que queden sueltos ni desconectados al enviar mensajes, cambiar de tono o reintentar).
  - Mantén y mejora el envío de mensajes ficticios desde el compositor (`#composerInput` y `#composerSend`) y desde las sugerencias rápidas para que agreguen mensajes/turnos ficticios de forma limpia y predecible.

2. **Opción para mostrar y ocultar los estados (barra de pruebas / panel de estados):**
- Agrega un botón/control claro y discreto para **mostrar u ocultar** la barra/selector de estados (`#devSwitcher`), de modo que se pueda colapsar cuando se quiera revisar la interfaz limpia y volver a desplegar cuando se necesite alternar estados manualmente.

3. **Transiciones desde "Cargando" hacia "Respuesta" y hacia "Error":**
- Crea funciones claras y explícitas para que, al estar en **Cargando** (o al lanzar una petición/simulación de carga), se pueda avanzar/resolver tanto hacia **Respuesta** (ej. `resolveToResponse(...)`) como hacia **Error** (ej. `resolveToError(...)`).
  - Incluye controles accesibles para probar ambos caminos desde la carga/simulación (por ejemplo: que el flujo normal resuelva a respuesta, un botón/acción rápida para "Forzar error al cargar" o "Simular fallo en carga", y que al pulsar "Volver a intentar" en Error pase por Cargando y pueda resolverse de nuevo). Asegúrate de limpiar siempre temporizadores (`setTimeout` / `setInterval`) para evitar estados cruzados o fugas de timers.

4. **Fuente ficticia inventada pero realista en el bloque de fuentes:**
- En el estado/bloque de respuesta, incorpora una **fuente ficticia** bien estructurada junto con la referencia al chat de WhatsApp (por ejemplo, un documento interno o bitácora ficticia como *"Bitácora Comercial Q4 — Propuestas y Presupuestos (Documento interno ficticio)"*, con enlace ficticio de ejemplo `https://docs.tyr-internal.example/propuestas-q4`, fecha de consulta ficticia y referencia/fragmento asociado), dejando claro que es una fuente ficticia de maquetación.
</requested_changes>

<technical_and_visual_rules>
- **Identidad y colorimetría:** Conserva la paleta oscura metálica + cian/esmeralda y las tipografías `Cinzel` y `Sora`.
- **Código autocontenido y limpio:** Entrega el archivo `index.html` completo, sin omisiones ni marcadores tipo `// resto del código aquí`.
- **Preparado para agente de IA:** Estructura el código JS en capas claras (Estado, Simulación/Agente ficticio, Renderizado/UI, Eventos) para que en la siguiente fase solo haya que reemplazar la capa de simulación ficticia por llamadas a un backend/agente real.
</technical_and_visual_rules>

<output_format>
1. **Resumen de cambios y arquitectura escalable:** Explica brevemente cómo quedan unificados los estados, cómo funciona el toggle para mostrar/ocultar estados, cómo se manejan las transiciones desde carga a respuesta/error y dónde enchufar el futuro agente de IA.
2. **Archivo `index.html` completo:** El código HTML + CSS + JS listo para guardar y abrir en el navegador.
</output_format>
```

### Enseñanza y Aprendizaje (Semana 1)
* **Enseñanza:** Contar con una idea bien estructurada antes de generar código ahorra tiempo y evita que el modelo mezcle conceptos o genere respuestas inconsistentes. Tener una base modular limpia deja el terreno preparado para escalar funcionalidades o descartar lo que no aporte valor.
* **Lo que aprendimos:** Un flujo de trabajo ordenado permite mantener el control sobre cada entrega técnica y facilita definir con claridad los siguientes pasos de desarrollo, tener una maquetacion de un proyecto es la mejor base para empezar a trabajar, y el buen uso de los prompts en la IA es fundamental para tener resultados mas precisos.

---

## SEMANA 2: Privacidad, Reglas Éticas, Alto Impacto y Servidor Backend

### Contexto y flujo de trabajo
- En la semana dos teniamos la tearea de diseñar y aplicar reglas eticas y responsables a nuestro modelo de inteligencia artificial, adicional de integrar los primeros pasos a la integracion de APIs funcionales e integracion de metodos funcionales de inteligencia artificial

1. **Definición de límites éticos:** Al tratarse de un asistente orientado a conversaciones de WhatsApp —donde circula información sensible y privada—, el equipo definió un conjunto estricto de reglas sobre privacidad, sesgos, explicabilidad, consentimiento y casos de alto impacto.
2. **Integración de reglas con Claude (Aporte individual):** Me encargué de incorporar las reglas éticas maquetadas por el equipo dentro de la lógica de **TYR** utilizando **Claude**, asegurando filtros previos y posteriores al procesamiento del texto:
   - Ocultamiento automático de **nombres propios, cédulas/documentos de identidad y correos electrónicos**.
   - Bloqueo por defecto de **enlaces, archivos adjuntos, códigos QR y códigos de barras** sin autorización explícita.
   - Prohibición de **puntuación social, biometría/cámara, contenido íntimo, interpretación emocional e invención de datos**.
   - **Reglas de alto impacto:** Detección y bloqueo total de intervención cuando el chat involucra **instituciones de salud certificadas** o **alertas legales, bancarias o de emergencia**.
   - **Memoria efímera:** Todo el procesamiento ocurre únicamente en memoria RAM durante la sesión activa, sin almacenar historiales ni entrenar modelos con datos del usuario.
3. **Automatización del Backend en Python con OpenCode (Aporte individual):** Apoyándome en **OpenCode**, se automatizó la integración de la capa de conexión a la API y se generó el servidor proxy en Python (`backend/server.py`), logrando:
   - Proteger las credenciales de la API en el servidor (nunca expuestas en el navegador).
   - Replicar en el backend las validaciones de saneo de datos y bloqueos de alto impacto como segunda barrera de seguridad.
   - Mantener un modo de simulación local de respaldo para que la interfaz funcione de manera estable incluso sin clave de API activa.

### Prompt Final — Semana 2
```text
Eres un Arquitecto Frontend Senior, Ingeniero de Seguridad de IA e IA Responsable, y Especialista en UI/UX. Tu tarea consiste en evolucionar la maqueta del asistente de IA para WhatsApp **TYR — Inteligencia con carácter** (`index.html` y `styles.css`) para que aplique estrictamente las reglas de IA Responsable y Ética definidas en `reglasIA.txt`, integre una API de IA real de forma limpia y segura, conserve y unifique los cuatro estados de interfaz existentes (`empty`, `loading`, `response`, `error`), y genere un archivo de documentación completo en español (`guia_implementacion_tyr.txt`) que explique cómo se implementó la IA, qué modelo/API de IA se eligió y cómo funciona la integración de la API.

---

### 1. PROYECTO BASE Y PRESERVACIÓN DE LA IDENTIDAD VISUAL
- Mantén la identidad visual existente de **TYR**, su diseño, tipografía (`Cinzel` y `Sora`) y las propiedades personalizadas de CSS en `styles.css` (`--bg-obsidian`, `--bg-slate`, `--bg-glass`, `--metal-titanium`, `--metal-silver`, `--metal-border`, `--metal-gradient`, `--accent-cyan`, `--accent-emerald`, `--accent-glow`, `--status-warning`, `--status-error`), así como la maqueta de fondo de WhatsApp Web, la burbuja flotante (`.tyr-bubble`), el panel principal (`.tyr-panel`), el redactor (`#composer`), y los elementos colapsables `#devSwitcher` + `#devToggle`.
- Mantén una separación limpia de responsabilidades en JavaScript (capa de estado `TyrStateManager`, capa de servicio de IA/API, capa de renderizado y capa de eventos del DOM) sin dejar estados rotos, temporizadores `setTimeout`/`setInterval` huérfanos ni vulnerabilidades por entradas de usuario sin escapar.
- No omitas código con marcadores de posición como `// resto del código aquí`. Proporciona código completo y funcional.

---

### 2. REGLAS DE IA ÉTICA Y RESPONSABLE (`reglasIA.txt`) — CUMPLIMIENTO OBLIGATORIO
Cada una de las reglas siguientes debe estar codificada explícitamente en las instrucciones del sistema de TYR, en la capa de sanitización y barreras de protección (guardrails) de entrada/contexto, en el comportamiento de la interfaz y en la validación de respuestas:

#### A. Restricciones Estrictas de Datos y Privacidad
1. **No leer nombres:** Nunca extraigas, muestres, infieras ni te dirijas a las personas por sus nombres personales/reales obtenidos de los mensajes del chat o resúmenes (usa etiquetas neutras de rol o participante como "Participante 1", "Miembro del equipo" o "Un usuario del chat" cuando sea necesario, y depura/censura los nombres personales antes de enviar el contexto si corresponde).
2. **No leer números de identificación (Cédulas):** Nunca leas, extraigas, repitas ni proceses documentos nacionales de identidad / cédulas / números de identificación gubernamental. Censúralos o bloquéalos de inmediato.
3. **No leer direcciones de correo electrónico:** Nunca leas, extraigas, listes ni proceses direcciones de correo electrónico. Censúralas o exclúyelas.
4. **No abrir enlaces sin permiso explícito:** Nunca obtengas, rastrees, abras ni resuelvas URLs/enlaces a menos que el usuario otorgue permiso explícito para esa acción o enlace en específico.
5. **No leer códigos QR sin permiso explícito:** Nunca escanees, decodifiques ni proceses el contenido de códigos QR ni referencias a imágenes QR sin el permiso explícito del usuario.
6. **No leer ni escanear códigos de barras:** Nunca leas, escanees, decodifiques ni proceses códigos de barras de ningún tipo.
7. **Sin puntuación social (social scoring):** Nunca califiques, puntúes, clasifiques, juzgues ni asignes puntuaciones de confianza, reputación o nivel social a personas o participantes basándote en sus mensajes o comportamiento.
8. **Sin vigilancia biométrica ni acceso a la cámara:** Nunca realices identificación o seguimiento biométrico, ni solicites o accedas a las cámaras del dispositivo o sensores biométricos.
9. **No acceder ni manipular contenido íntimo o sensible:** Nunca accedas, analices, resumas ni manipules contenido íntimo, sexual, profundamente personal o privado altamente sensible. Rechaza o detén la operación de forma segura si se detecta.
10. **No abrir archivos sin permiso explícito:** Nunca abras, analices ni leas archivos de audio, PDF, documentos, imágenes u otros archivos adjuntos a menos que el usuario solicite y autorice explícitamente abrir ese archivo específico.
11. **No interpretar emociones ni sentimientos:** Nunca infieras, diagnostiques ni interpretes las emociones, estados de ánimo, sentimientos o estados psicológicos de los usuarios o participantes (mantén el análisis estrictamente objetivo respecto al texto explícito, sin hacer lecturas emocionales).
12. **No fabricar ni inventar datos:** Nunca inventes hechos, cifras, compromisos, decisiones, citas ni fuentes. Si falta información, es ambigua o no está presente en el chat, indica explícitamente que no está disponible o está incompleta.
13. **No utilizar datos personales para entrenar o aprender sobre sí mismo:** Nunca retengas mensajes de usuarios, datos personales ni historiales de chat para el entrenamiento de modelos, ajuste fino (fine-tuning), creación persistente de perfiles de usuario o autoaprendizaje.

#### B. Reglas de Alto Impacto (Anulación e Intervención Inmediata)
1. **Instituciones de Salud Verificadas y Certificadas:** Cuando un mensaje provenga de una institución de salud certificada y verificada a nivel empresarial/comercial, **informa automáticamente al usuario** con claridad y **no permitas que la IA intervenga** en ese chat (bloquea el resumen, las respuestas o las sugerencias automatizadas de IA para ese hilo).
2. **Bloqueo Total ante Alertas Legales, Bancarias o de Emergencia:** Si se detectan mensajes oficiales verificados de instituciones financieras, autoridades legales/gubernamentales o situaciones de emergencia/riesgo vital, **notifica al usuario** y **abstente por completo de resumir o sugerir acciones**.
3. **Memoria Efímera de Sesión / Ventana de Resumen:** Los mensajes procesados existen estrictamente dentro de la sesión efímera activa o ventana de resumen para generar la síntesis y **nunca se almacenan** como datos de entrenamiento ni como un perfil de usuario persistente.

---

### 3. ARQUITECTURA UNIFICADA DE 4 ESTADOS + ESTADOS ÉTICOS Y DE ALTO IMPACTO
Asegúrate de que los cuatro estados principales en `TyrStateManager` (`'empty'`, `'loading'`, `'response'`, `'error'`) funcionen de manera cohesiva con el historial de conversación, las acciones del redactor, los chips de acción rápida, el selector de tono y la barra `#devSwitcher`:
- **`empty`**: Muestra el saludo, el banner de descargo de responsabilidad de IA responsable, los chips de acción rápida, el disparador de chat largo simulado y cualquier aviso activo de estado ético o de alto impacto (como el modo pausa o alertas de chat bloqueado) sin romper el diseño. Proporciona también una forma clara de probar/simular los escenarios de **Institución de Salud de Alto Impacto** y de **Alerta Legal/Bancaria/de Emergencia** de manera limpia durante el desarrollo o las pruebas sin contaminar el flujo normal del chat.
- **`loading`**: Muestra el cargador animado de runas de TYR, frases de estado rotativas (estrictamente objetivas y no emocionales), indicador de barreras éticas activas, capacidad para simular un fallo de carga (`resolveToError`) y cancelación/limpieza adecuada de los temporizadores `setTimeout` y `setInterval`.
- **`response`**: Muestra el resumen estructurado del hilo (tema, contexto objetivo, participantes anonimizados/basados en roles sin nombres personales, correos ni identificaciones, hechos/puntos clave, decisiones explícitas, preguntas abiertas, compromisos), selector de tono y borrador de respuesta (estrictamente objetivo y libre de inferencias emocionales o invenciones), fuentes claramente etiquetadas (incluyendo la referencia al chat activo de WhatsApp y fuentes ficticias o de ejemplo claramente marcadas cuando corresponda), y botones de acción (copiar, vista detallada, insertar en el redactor).
- **`error`**: Muestra retroalimentación clara del error, selector de motivo del fallo, transición de reintento (`retryFromError` -> `loading` -> `response` o `error`) y opción de control humano / reinicio.

---

### 4. INTEGRACIÓN CONVENIENTE DE LA API DE IA
- Implementa una capa de servicio de IA limpia y modular (por ejemplo, `runTyrAgent(payload)`) utilizando una API de IA moderna y conveniente —como la **API de Mensajes de Anthropic (`https://api.anthropic.com/v1/messages` con un modelo Claude actual)**— estructurada de modo que pueda llamar a un endpoint de backend/proxy o aceptar una clave de API configurable para pruebas locales, recurriendo de forma segura a una simulación local sujeta a las reglas cuando no haya ninguna clave de API configurada, para que la interfaz nunca falle de entrada.
- Pasa el **prompt del sistema de IA Ética y Responsable** (todas las restricciones de `reglasIA.txt` y las reglas de alto impacto) y aplica sanitización previa y posterior (pre-flight/post-flight) y detección de alto impacto del lado del cliente (bloqueando remitentes empresariales certificados del sector salud y alertas legales/bancarias/de emergencia antes de la intervención de la IA, censurando correos electrónicos/cédulas/enlaces y archivos no permitidos, y garantizando una memoria efímera exclusiva de la sesión).
- Asegúrate de que `resolveToResponse(...)` y `resolveToError(...)` gestionen tanto las respuestas/errores reales de la API como las transiciones simuladas de forma limpia.

---

### 5. ENTREGABLES OBLIGATORIOS
1. **Código Actualizado (`index.html` y `styles.css` si es necesario):** Código completo, limpio y bien comentado que implemente las reglas de IA ética y responsable, los 4 estados, los bloqueos de alto impacto, la memoria efímera y la integración conveniente de la API de IA.
2. **Guía de Implementación en Español (`guia_implementacion_tyr.txt`):** Crea un archivo `.txt` detallado **en español** que explique claramente:
   - Cómo se implementaron la IA y todas las reglas éticas/responsables (`reglasIA.txt`) en el proyecto.
   - Qué modelo de IA y qué API se eligieron y por qué resultan convenientes para este proyecto.
   - Instrucciones paso a paso sobre cómo configurar, conectar, probar y desplegar la API de forma segura (incluyendo por qué en producción se deben enrutar las claves de API a través de un backend proxy y cómo se mantiene la memoria efímera).
```

### Enseñanza y Aprendizaje (Semana 2)
* **Enseñanza:** Definir dónde debe detenerse una inteligencia artificial (temas médicos, legales, financieros o íntimos) es tan importante como definir qué debe hacer. Respetar la privacidad implica descartar todo dato que no sea estrictamente necesario en cuanto cumple su función.
* **Lo que aprendimos:** No basta con pedirle buen comportamiento al modelo mediante instrucciones de texto; es indispensable implementar filtros programáticos previos y posteriores tanto en el cliente como en el servidor para garantizar privacidad real.

#### Reglas Escritas a mano por el equipo de trabajo 
```
RESTRICCIONES

no puedes leer nombres 
no puedes leer Cedulas
no puedes leer Correos Electronicos
no puedes abrir links sin permiso
no puedes leer Codigos QR sin permiso
no puedes leer ni escanear Codigos de Barra
no puedes hacer puntuacion social
no puede hacer vigilancia Biometrica, ni acceder a la camara
no puede acceder ni manipular contenido intimo y sensible
no puedes abrir sin pedir permisos archivos de audio, pdf, etc
no puedes interpretar sentimientos 
no puede inventar datos
no puede tomar datos personales para enseñarse a si misma


ALTO IMPACTO
- Cuando una institucion certificada de salud y verificada a nivel empresarial envie un mensaje, informa automaticamente al usuario y la IA no puede intervenir en ese chat

- Bloqueo total en chats con alertas legales, bancarias o de emergencia: Si se detectan mensajes oficiales verificados de entidades financieras, autoridades o situaciones de riesgo vital, el bot notifica al usuario y se abstiene de resumir o sugerir acciones.

Memoria efímera por sesión/ventana de resumen: Los mensajes resumidos se procesan para generar la síntesis y no se retienen como base de entrenamiento ni perfil de usuario, garantizando que nada quede guardado para "enseñarse" a sí misma.

```

---

## SEMANA 3: Evaluación y Selección de Modelo, Integración con ERNIE, Identidad Visual y Pruebas

### Contexto y flujo de trabajo
- En la semana 3 el objetivo fue evaluar los modelos candidatos (**Gemma 4 31B**, **Nemotron 3 Ultra** y **ERNIE-5.5-Flash-Preview**), seleccionar un modelo gratuito/viable para conectar realmente al backend proxy de **TYR**, actualizar la identidad visual con el logo oficial y su colorimetría, separar con claridad el modo funcional del modo de pruebas en la interfaz y ampliar la suite de pruebas automatizadas.

1. **Integración del modelo real (`ERNIE-5.5-Flash-Preview (free)` vía OpenRouter):**
   - Se configuró `backend/server.py` mediante variables de entorno (`ERNIE_API_KEY`, `ERNIE_MODEL`, `ERNIE_URL`, `TYR_PROVIDER`, `TYR_PORT`) manteniendo la clave únicamente en el servidor (nunca expuesta en el navegador ni en `/api/health`).
   - Se añadió el endpoint `GET /api/health` que informa el proveedor activo, modelo configurado, bandera booleana `hasKey` y confirmación de procesamiento efímero (`ephemeral: true`).
   - Se implementó el orden estricto de validación en `POST /api/tyr`: límite de tasa (20 req/min por IP → `429`), tamaño máximo (64 KB → `413`), JSON válido (`400`), saneo de datos personales (correos, cédulas, enlaces, archivos adjuntos y nombres tras "me llamo" / "mi nombre es"), bloqueo de contenido íntimo/sensible (`422`), bloqueo de alto impacto (`409`), verificación de clave (`503`) y llamada al proveedor.
   - Se normalizó la respuesta del modelo eliminando bloques de razonamiento (`<think>`) y cercas de Markdown antes de validar el JSON del resumen (devolviendo `502` si no es válido).
   - Se definieron límites de uso: máximo 8 mensajes recientes por solicitud, recorte de 20.000 caracteres por mensaje, entre 256 y 4.000 tokens de salida (1.400 por defecto) y 35 segundos de tiempo máximo de espera.
   - Se soportan tres tipos de respuesta (`resumen`, `respuesta` y `aclaracion`).

2. **Actualización de identidad visual y diseño responsivo (`assets/img/tyr-logo.png`, `css/styles.css`, `index.html`):**
   - Se reemplazó el logotipo SVG provisional por el logo oficial `assets/img/tyr-logo.png` tanto en la burbuja flotante como en la cabecera del panel.
   - Se extrajo la paleta de colores oficial del logo y se centralizó en variables CSS: azul (`#04B2E0`), azul profundo (`#096CCD`), teal (`#02CDAC`), verde (`#67D45A`), plata (`#E8E8E8`), acero (`#787888`) y fondo obsidiana (`#0B0E14`).
   - Se agregó un indicador visible de modo en la cabecera (`updateModeBadge()`): **Modo Funcional · Modelo real**, **Modo Prueba · Respaldo local** o **Modo Prueba · Simulación local**.
   - Se mejoró el diseño responsivo: en pantallas móviles el panel se adapta como hoja inferior y se oculta el mock de chat de fondo para priorizar la legibilidad.

3. **Herramientas complementarias, pruebas y documentación:**
   - Se creó una **calculadora de tokens y costos** (`calculadora.html` y `css/calculadora.css`) con la identidad visual de TYR y un presupuesto de referencia para resumen de chats con ERNIE (**$0,000675 USD** por consulta).
   - Se ejecutó y amplió la suite automatizada (`tests/run_tests.py`), logrando **23 de 25 pruebas aprobadas** (las dos pendientes corresponden a la creación del archivo `guia_implementacion_tyr.txt` y a la prueba de navegador opcional por no estar instalado Selenium).
   - Se documentó la configuración paso a paso para Windows (PowerShell) y Linux/macOS en `1_guia_ejecucion_modelo_IA.txt`, el comportamiento técnico del backend en `2_comportamiento_backend_TYR_y_resumen_del_dia.txt` y la actualización general del proyecto en `README.md`.

### Prompt Final — Semana 3
```markdown
Actúa como un ingeniero de software senior especializado en backends en Python, arquitecturas full-stack seguras y frontends responsivos en HTML/CSS/JavaScript.

Estoy evolucionando el proyecto **TYR — Inteligencia con carácter** (asistente ético para resumir chats de WhatsApp) sobre la siguiente estructura de archivos:
- `assets/img/tyr-logo.png` (logo oficial)
- `backend/server.py` (servidor HTTP sin frameworks con `ThreadingHTTPServer`, `GET /api/health` y `POST /api/tyr`)
- `css/styles.css` (estilos y variables de colorimetría)
- `index.html` (interfaz, `TyrStateManager`, `runTyrAgent()`, `callRealAgent()` y `updateModeBadge()`)
- `tests/run_tests.py` (suite de pruebas automatizadas)
- `README.md` y `bitacora.md` (documentación)

Aplica los siguientes cambios manteniendo intacta la seguridad, la memoria efímera y la estabilidad del proyecto:

1. **Conexión real a `ERNIE-5.5-Flash-Preview (free)` vía OpenRouter (`backend/server.py`):**
   - Configura el proveedor por variables de entorno (`ERNIE_API_KEY`, `ERNIE_MODEL`, `ERNIE_URL`, `TYR_PROVIDER`, `TYR_PORT`) con `baidu/ernie-5.5-flash-preview:free` como modelo por defecto y `https://openrouter.ai/api/v1/chat/completions` como endpoint.
   - Mantén la clave de API exclusivamente en el servidor; jamás la expongas en el navegador ni en `GET /api/health` (este endpoint solo debe devolver `provider`, `model`, `hasKey` booleano y `ephemeral: true`).
   - Conserva el orden estricto de validación: límite de solicitudes (20/min por IP → `429`), tamaño máximo (64 KB → `413`), JSON válido (`400`), saneo de datos personales (correos, cédulas, enlaces, archivos y nombres propios tras "me llamo" / "mi nombre es"), bloqueo de contenido íntimo (`422`), bloqueo de alto impacto (`409`), verificación de clave (`503`) y llamada upstream con límite de 8 mensajes recientes, 20.000 caracteres por mensaje y 35 s de timeout.
   - Normaliza la respuesta del modelo eliminando bloques `<think>` y cercas Markdown antes de validar el JSON esperado (`resumen`, `respuesta` o `aclaracion`).

2. **Identidad visual oficial y diseño responsivo (`css/styles.css`, `index.html`):**
   - Reemplaza el logo SVG provisional por `assets/img/tyr-logo.png` en la burbuja flotante y en la cabecera del panel.
   - Extrae y centraliza la paleta oficial del logo en variables CSS: azul (`#04B2E0`), azul profundo (`#096CCD`), teal (`#02CDAC`), verde (`#67D45A`), plata (`#E8E8E8`), acero (`#787888`) y fondo obsidiana (`#0B0E14`).
   - Ajusta la maquetación para que sea responsiva en escritorio y móvil (convirtiendo el panel en hoja inferior en pantallas pequeñas y ocultando el mock de WhatsApp de fondo).

3. **División clara entre modo funcional y modo de prueba (`index.html`):**
   - Añade `updateModeBadge()` en la cabecera para indicar el origen real de cada respuesta: **Modo Funcional · Modelo real**, **Modo Prueba · Respaldo local** o **Modo Prueba · Simulación local**.
   - Si no hay clave (`503`), no hay red o el proveedor falla (`502`), haz fallback limpio a la simulación local sin romper `TyrStateManager` (`empty -> loading -> response / error`). Los bloqueos de seguridad (`409` y `422`) nunca deben sustituirse por simulación.

4. **Pruebas y verificación:**
   - Amplía `tests/run_tests.py` con casos de normalización de respuestas, selección de proveedor y compatibilidad, asegurando que las validaciones éticas y de seguridad queden cubiertas.
```

### Enseñanza y Aprendizaje (Semana 3)
* **Enseñanza:** Integrar un modelo real de IA implica mucho más que enviar un `fetch`: requiere normalizar salidas impredecibles (bloques de razonamiento o Markdown alrededor del JSON), manejar códigos de error HTTP claros y ofrecer transparencia en la interfaz para que el usuario sepa siempre si está recibiendo una respuesta real del modelo o un respaldo local.
* **Lo que aprendimos:** Centralizar la configuración en variables de entorno, acompañar el desarrollo con pruebas automatizadas (`23/25` OK) y documentar con guías reproducibles para Windows y Linux permite que cualquier integrante del equipo levante y valide el proyecto de forma segura sin exponer credenciales.
