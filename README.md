<div align="center">

### Team Tier contributors
* Jose Daniel Pabon Villanueva
* Francisco Javier Salgado Hernandez
* Diego Alejandro Agudelo Torres
* Esnaider Andrey Muñoz Velez
---
# ⚔️ TYR

<img src="./assets/img/tyr-logo.png" alt="Logo oficial de TYR" width="180">

### Inteligencia con carácter

**Asistente de inteligencia artificial para una experiencia de mensajería inteligente.**

<!-- Badges de tecnologías -->
<p>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git">
  <img src="https://img.shields.io/badge/GitHub%20Pages-222222?style=for-the-badge&logo=githubpages&logoColor=white" alt="GitHub Pages">
</p>

<!-- Badges de herramientas de IA -->
<p>
  <img src="https://img.shields.io/badge/IA-7C3AED?style=for-the-badge" alt="IA">
  <img src="https://img.shields.io/badge/ChatGPT-74AA9C?style=for-the-badge&logo=openai&logoColor=white" alt="ChatGPT">
  <img src="https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini">
  <img src="https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Claude">
  <img src="https://img.shields.io/badge/OpenCode-111111?style=for-the-badge" alt="OpenCode">
</p>

</div>

---

## 📌 Descripción

TYR es un prototipo de asistente de inteligencia artificial diseñado para optimizar la experiencia de mensajería. Busca facilitar la comprensión de conversaciones, identificar información relevante y generar sugerencias de respuesta bajo principios de inteligencia artificial ética y responsable, procesamiento efímero y control humano.

## 🎯 Objetivo del proyecto

Diseñar, desarrollar y validar un prototipo funcional de asistente de inteligencia artificial ético y seguro integrado visualmente sobre WhatsApp Web (**TYR**), aplicando ingeniería de prompts estructurada, filtros de privacidad previa y posterior (guardrails), bloqueos de alto impacto y conexión modular mediante servidor proxy en Python.

## 🧰 Tecnologías y herramientas

### Lenguajes y tecnologías
- **HTML5:** estructura de la interfaz.
- **CSS3:** estilos y presentación visual.
- **Python:** servidor proxy y lógica de respaldo/validación en el backend.

### Herramientas de inteligencia artificial
- **ChatGPT:** apoyo en la generación y revisión de ideas.
- **Gemini:** apoyo en la investigación, exploración de soluciones y estructuración de prompts.
- **Claude:** apoyo en el desarrollo de la maquetación (Semana 1) e integración de reglas éticas y flujo de IA (Semana 2).
- **OpenCode:** apoyo en la automatización del código del backend en Python (Semana 2).

### Herramientas y plataformas
- **Git:** control de versiones.
- **GitHub Pages:** publicación y alojamiento del proyecto.

## ✨ Características principales

- 💬 Interfaz conversacional en formato burbuja flotante y panel acompañante.
- 🧠 Simulación de respuestas de inteligencia artificial y preparación para integración de API.
- 📝 Resumen de conversaciones.
- 📌 Identificación de decisiones y compromisos.
- 💡 Sugerencias de respuestas.
- 🎭 Personalización del tono (Formal, Amigable, Profesional, Directo, Creativo).
- 🕒 Historial de conversación efímero durante la sesión.
- ⚙️ Gestión centralizada de estados (`TyrStateManager`).
- 🛠️ Panel de pruebas para desarrolladores (`#devSwitcher` + `#devToggle`).
- ⚠️ Manejo de errores, reintentos, pausa humana y bloqueos de alto impacto.

## 📁 Estructura del proyecto

```text
Trayecto2-IA/
├── assets/
│   └── img/
│       └── tyr-logo.png       # Logo oficial del proyecto
├── backend/
│   └── __pycache__/ 
│       └── server.cpython-314.pyc 
│   └── server.py              # Servidor proxy en Python
├── css/
│   └── styles.css             # Estilos de la interfaz
├── tests/
│   └── run_tests.py           # Pruebas del proyecto
├── .gitignore                 # Archivos excluidos de Git (Python y claves)
├── bitacora.md                # Documentación del proceso
├── index.html                 # Estructura de la aplicación
└── README.md                  # Documentación general
```

## 🎨 Diseño y experiencia de usuario

### Identidad visual
TYR utiliza una identidad visual inspirada en la mitología nórdica (Týr) fusionada con una estética futurista y minimalista, usando **Cinzel** para el logotipo/título y **Sora** para la interfaz, junto con un símbolo geométrico basado en la **T** y la runa **Tiwaz**.

### Paleta de colores
La paleta se extrajo del logo oficial y se centralizó en variables CSS.

| Color | Código HEX | Aplicación |
|---|---|---|
| Obsidiana | `#0B0E14` | Fondo base oscuro |
| Pizarra | `#131822` | Superficies y contenedores |
| Titanio / Plata metálica | `#8E9BAE` / `#E2E8F0` | Detalles metálicos, textos y bordes |
| Cian eléctrico | `#00F0FF` | Acento principal y runa activa |
| Verde esmeralda | `#00E676` | Estado disponible y confirmaciones |
| Ámbar / Rojo de estado | `#FFB020` / `#FF4D4D` | Avisos, pausa, bloqueo y errores |

### Tipografía
**Cinzel** (logotipo y títulos) y **Sora** (textos y controles de la interfaz), con soporte de carga web y fallback limpio.

### Estados de la interfaz

| Estado | Identificador | Descripción |
|---|---|---|
| Inicial | `empty` | Saludo, aviso de IA responsable, sugerencias rápidas y simulación de chat largo. |
| Cargando | `loading` | Animación rúnica, mensajes de progreso objetivos, simulación de fallo y limpieza de timers. |
| Respuesta | `response` | Resumen estructurado, selector de tono, fuentes transparentes y acciones rápidas. |
| Error | `error` | Feedback del error, motivo del fallo, reintentos y control humano/reinicio. |

## 🏗️ Arquitectura y funcionamiento

### Componentes principales

| Componente | Responsabilidad |
|---|---|
| `TyrStateManager` | Gestión centralizada de estados, historial efímero, pausa y bloqueos. |
| `runTyrAgent()` | Capa de servicio para simulación local y conexión a API/proxy. |
| `render()` | Renderizado de estados y componentes de la interfaz. |
| `escapeHtml()` | Escape de caracteres HTML para prevenir inyección/XSS. |
| `backend/server.py` | Servidor proxy en Python con saneo y bloqueos de respaldo. |
| Event Listeners | Gestión de interacciones del usuario, barra de pruebas y atajos. |

### Flujo de funcionamiento
El flujo parte desde la interfaz de TYR hacia `TyrStateManager`, aplica saneo y controles éticos previos, pasa por el estado de carga con limpieza de temporizadores y resuelve hacia respuesta (con resumen, tono y fuentes) o error (con reintentos y control humano), manteniendo los datos en memoria efímera durante la sesión.

### Decisiones técnicas
Se separaron la gestión de estados, los filtros éticos y la capa de comunicación/simulación para mantener el código modular, evitar fugas de temporizadores, proteger las claves en el servidor y permitir pruebas sin depender de una conexión externa activa.

## 🛡️ Inteligencia artificial ética y responsable

El proyecto contempla los siguientes aspectos:

- **Privacidad y protección de datos:** ocultamiento de nombres propios, cédulas/documentos y correos; sin lectura de QR, códigos de barras ni archivos sin permiso explícito.
- **Prevención de sesgos y puntuación social:** sin puntuaciones sociales, rankings ni juicios sobre personas.
- **Transparencia y explicabilidad:** aviso visible de IA, indicación de fuentes y trazabilidad de guardrails.
- **Consentimiento y control humano:** permisos explícitos para enlaces/archivos/QR, modo pausa y control humano.
- **Gestión de la memoria:** memoria efímera por sesión, sin persistencia ni entrenamiento con datos del usuario.
- **Tratamiento de situaciones de alto impacto:** bloqueo ante instituciones de salud certificadas y alertas legales, bancarias o de emergencia.
- **Supervisión humana:** validación y control del usuario antes de confiar o enviar respuestas.

## 🤖 Evaluación de modelos de inteligencia artificial

### Modelos evaluados
- Gemma 4 31B.
- Nemotron 3 Ultra.
- ERNIE-5.5-Flash-Preview.

### Criterios de evaluación

| Criterio | Descripción | Ponderación |
|---|---|---|
| Por definir | Por definir | Por definir |

### Matriz comparativa

| Modelo | Puntuación | Observaciones |
|---|---:|---|
| Gemma 4 31B | Pendiente | Pendiente |
| Nemotron 3 Ultra | Pendiente | Pendiente |
| ERNIE-5.5-Flash-Preview | Pendiente | Pendiente |

### Modelo seleccionado

**ERNIE-5.5-Flash-Preview**

#### Justificación de la selección
Pendiente de documentar.

## 🚀 Instalación y ejecución

### Requisitos previos
- Python 3.10 o superior.
- Navegador web moderno.
- Editor de código.
- Git.
- Una clave de API de OpenRouter (solo para el modo funcional).

### Pasos

1. **Clonar el repositorio:**

   ```bash
   git clone https://github.com/Daniel696996/Trayecto2-IA.git
   cd Trayecto2-IA
   ```

2. **Iniciar el backend con la clave** (reemplaza `TU_CLAVE`):

   Windows (PowerShell):
   ```powershell
   $env:ERNIE_API_KEY="TU_CLAVE"; python backend/server.py
   ```

   Linux / macOS:
   ```bash
   export ERNIE_API_KEY="TU_CLAVE"
   python3 backend/server.py
   ```

3. **Abrir la aplicación desde el servidor:** `http://127.0.0.1:8787/`.

   Si se abre `index.html` como archivo, la aplicación funciona en modo simulación local.

4. **Verificar la configuración:**

   ```bash
   code .
   ```

5. **Ejecutar la aplicación:**

   Abre `index.html` directamente en el navegador o utiliza la extensión Live Server de Visual Studio Code.

## 🧪 Pruebas y validaciones

Resultados de `tests/run_tests.py` al cierre de la Semana 3:

| Prueba | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|
| Transición entre los 4 estados (`empty`, `loading`, `response`, `error`) | Cambio visual limpio sin timers colgados | Validado en la maquetación y pruebas del prototipo | Completado |
| Saneo de datos sensibles y bloqueos de alto impacto | Ocultamiento de datos y bloqueo en casos críticos | Validado en las capas de ética y servidor proxy | Completado |

## 📊 Estado actual del proyecto

Actualmente, TYR funciona como un prototipo con respuestas simuladas.

### Funcionalidades implementadas

- [x] Diseño de la interfaz.
- [x] Gestión de estados.
- [x] Simulación de respuestas.
- [x] Historial durante la sesión.
- [x] Manejo de errores.

### Funcionalidades pendientes

- [ ] Integración con un modelo real de inteligencia artificial.
- [ ] Completar la documentación de las funcionalidades pendientes.
- [ ] Ampliar las pruebas y validaciones.

## ⚠️ Limitaciones del proyecto

- Las respuestas del asistente son simuladas.
- La integración con un modelo real de inteligencia artificial está pendiente.

## 🔮 Próximas mejoras

- Integrar un modelo real de inteligencia artificial.
- Completar la documentación técnica.
- Ampliar las pruebas y validaciones.
- Desarrollar las funcionalidades pendientes.

## 📅 Evolución del proyecto

### Semana 1 — Creación del Asistente IA y Maquetación de los 4 Estados
- **Objetivo:** Construir una maqueta navegable de TYR con identidad visual definida y flujo de interacción en sus 4 estados principales (`empty`, `loading`, `response` y `error`).
- **Actividades realizadas:** Organización en célula, depuración del prompt, maquetación en HTML/CSS con apoyo de Claude y estructuración de los 4 estados y controles de prueba.
- **Resultados obtenidos:** Prototipo visual y funcional de los 4 estados listo para iterar y escalar.

### Semana 2 — Privacidad, Reglas Éticas, Alto Impacto y Servidor Backend
- **Objetivo:** Incorporar las reglas de IA ética y responsable, los bloqueos de alto impacto, la memoria efímera y la base del servidor proxy en Python.
- **Actividades realizadas:** Definición de restricciones de privacidad y alto impacto, integración de filtros con Claude y automatización del servidor proxy en Python (`backend/server.py`) con OpenCode.
- **Resultados obtenidos:** Base ética y de backend integrada sobre la maquetación de TYR.

### Semana 3 — Evaluación y selección de modelos
- **Objetivo:** Evaluar los modelos candidatos (`Gemma 4 31B`, `Nemotron 3 Ultra` y `ERNIE-5.5-Flash-Preview`), seleccionar uno e integrarlo al prototipo a través del backend.
- **Actividades realizadas:** Revisión comparativa de los modelos propuestos, selección de `ERNIE-5.5-Flash-Preview` y preparación de la documentación y pruebas asociadas.
- **Resultados obtenidos:** Definición del modelo objetivo para la integración funcional y registro del avance en la documentación del proyecto.

## 👨‍💻 Equipo de desarrollo

### ⚔️ Team Tier

| Integrante | Rol | Responsabilidad | GitHub |
|---|---|---|---|
| José Daniel Pabón Villanueva | Backend | Desarrollo del backend y de la página con herramientas de IA. | [@Daniel696996](https://github.com/Daniel696996) |
| Francisco Javier Salgado Hernández | Frontend | Diseño de la colorimetría y del estilo del asistente de IA. | [@salgadofrancisco920](https://github.com/salgadofrancisco920) |
| Diego Alejandro Agudelo Torres | Unificación de prompts | Unificar los prompts y los ajustes de los demás integrantes. | [@alejo761-collab](https://github.com/alejo761-collab) |
| Esnaider Andrey Muñoz Velez | Documentador | Verificar que el trabajo cumpla con lo requerido en la documentación. | [@lumine909](https://github.com/lumine909) |

### 📧 Contacto de los integrantes
- **José Daniel Pabón Villanueva:** danielpabon899@gmail.com
- **Francisco Javier Salgado Hernández:** salgadofrancisco920@gmail.com
- **Diego Alejandro Agudelo Torres:** alejandroagudelo761@gmail.com
- **Esnaider Andrey Muñoz Vélez:** luminevelez@gmail.com

## 🏫 Contexto académico

- **Institución:** RIWI.
- **Clan:** TESLA.
- **Proyecto:** Trayecto 2 de Inteligencia Artificial.
- **Equipo:** Team Tier.
- **Año:** 2026.

## 📝 Conclusiones

Contar con una base modular desde la Semana 1 y sumar reglas éticas, memoria efímera y un servidor proxy en la Semana 2 permitió ordenar el desarrollo de TYR y proteger la privacidad antes de avanzar en etapas posteriores.

---

<div align="center">

<img src="./assets/img/tyr-logo.png" alt="Logo de TYR" width="80">

### ⚔️ TYR

**Inteligencia con carácter.**

Desarrollado con 💻, 🧠 y ⚡ por **Team Tier**.

*«Roma caerá, pero no caeremos con Roma.»*

**RIWI — 2026**

</div>