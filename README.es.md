# Ágora — Academic AI Copilot

[Read in English](README.md)

**Ágora** es una aplicación web progresiva (PWA) para escritorio y dispositivos móviles diseñada para organizar la carga académica de Google Classroom y ofrecer acompañamiento de estudio guiado mediante IA bajo un enfoque socrático, evitando entregar respuestas directas listas para copiar.

- **Demostración en línea:** [https://agora-app-leox.onrender.com](https://agora-app-leox.onrender.com)  
  *(Haz clic en **Modo de Prueba / Demo** en la pantalla inicial para explorar de inmediato un semestre universitario de muestra sin iniciar sesión con una cuenta de Google).*

---

## Problema que busca resolver

En el entorno universitario, las entregas, rúbricas e instrucciones suelen quedar dispersas en múltiples cursos de Google Classroom y dentro de archivos PDF o Word adjuntos. Al mismo tiempo, el uso directo de chats genéricos de inteligencia artificial suele devolver tareas resueltas de principio a fin, fomentando la copia en lugar de la comprensión metodológica.

Ágora aborda ambos problemas en un mismo entorno:
1. Centraliza cursos, fechas límite y materiales de Google Classroom y Google Drive, extrayendo los requerimientos operativos directamente desde los documentos adjuntos.
2. Vincula cada tarea con **Ignis**, un tutor asistido por IA configurado mediante reglas de sistema para diagnosticar dudas puntuales, explicar alternativas de solución y guiar el razonamiento paso a paso sin resolver el ejercicio final por el estudiante.

---

## Funcionalidades principales verificadas

- **Integración con Google Classroom y Google Drive:**
  - Sincroniza cursos activos y aprovisionados, fechas de entrega, estados oficiales (`PENDIENTE`, `ENTREGADA`, `DEVUELTA`, `CALIFICADA`) y avisos mediante Google Classroom API v1, Google Drive API v3 y alertas de Gmail.
  - Incorpora de forma determinista el parámetro `?authuser={email}` en enlaces hacia Classroom, Drive y Docs para evitar errores de permisos cuando el navegador tiene varias cuentas abiertas.
- **Clasificación de tareas y extracción de consignas:**
  - Clasifica las actividades por prioridad y carga de trabajo (Principal, Secundarias, Diarias, Especiales/Devueltas, Rescate/Vencidas y Abiertas) con conversión exacta de zonas horarias UTC a hora local.
  - Sanitiza el texto extraído de archivos PDF, DOCX y Google Docs (uniendo palabras cortadas por guiones y saltos de línea duros) y extrae las acciones clave mediante un flujo con IA respaldado por un extractor heurístico determinista sin conexión.
- **Tutoría asistida por IA (*Ignis*) y Simulador de Examen (*Sócrates*):**
  - Espacio de trabajo dual con visor de documento a la izquierda y chat con respuestas en tiempo real vía Server-Sent Events (`/api/copilot/ask`) a la derecha.
  - Reglas pedagógicas anti-copia que impiden entregar el código o cálculo definitivo, presentando entre 2 y 3 rutas de solución explicadas y ejercicios análogos de práctica.
  - Catálogo de 24 perfiles metodológicos por área disciplinar (cálculo, sistemas embebidos, algoritmos, termodinámica, estadística, redacción académica, etc.) y simulador de evaluación oral (`/api/socrates/exam`) en modalidad teórica, práctica o híbrida.
- **Generación de materiales de estudio y deduplicación en Drive:**
  - Genera resúmenes temáticos por asignatura (`/api/notes/{course_name}/study-summary`) y tres documentos editables en formato Word (`.docx`): guía docente y rúbricas, instructivo procedimental de examen paso a paso y apuntes didácticos por unidad (`/api/notes/{course_name}/docx/{doc_type}`).
  - Sube apuntes del estudiante a la carpeta `Ágora - Apuntes / [Materia]` en Google Drive aplicando deduplicación por hash SHA-256, con listado y eliminación individual de archivos.
- **Integración con múltiples proveedores de IA:**
  - Cliente asíncrono compatible con endpoints OpenAI para Google Gemini, Groq, OpenRouter y OpenAI.
- **Experiencia en escritorio y móvil (PWA):**
  - Interfaz adaptable a escritorio y teléfono con temas oscuro (*Selene*) y claro (*Helios*), seguimiento semanal de constancia y planificador diario de carga académica (*Benjamin Franklin*).
  - Temporizador de estudio basado en marcas de tiempo (Pomodoro 25/5, Regla 52/17, Ultradiano 90/20, Arranque 5 min) con alertas sonoras sintetizadas por Web Audio API, Service Worker y notificaciones Web Push en segundo plano (VAPID RFC 8291/8292).
- **Modo Demo sin cuenta de Google:**
  - El endpoint `/auth/demo` inicia una sesión aislada de muestra con seis asignaturas de ingeniería, tareas en distintos estados, avisos y generación de guías `.docx` sin solicitar credenciales personales.

---

## Capturas de pantalla reales

| Centro de Misiones y Línea de Tiempo (Escritorio) | Espacio de Trabajo Dual Ignis (Documento + Tutor) |
| :---: | :---: |
| ![Centro de Misiones](docs/screenshots/01-mission-center-desktop.png) | ![Espacio Ignis](docs/screenshots/02-ignis-dual-workspace.png) |

| Planificador Diario de Carga (Benjamin Franklin) | Simulador de Parciales y Descarga `.docx` (Sócrates) |
| :---: | :---: |
| ![Planificador Franklin](docs/screenshots/03-franklin-workload-planner.png) | ![Simulador Sócrates](docs/screenshots/04-socrates-exam-simulator.png) |

<p align="center">
  <img src="docs/screenshots/05-mobile-pwa-view.png" alt="Vista Móvil PWA" width="320" />
  <br />
  <em>Vista móvil responsiva (390x844) con barra inferior de navegación y tarjetas de entrega</em>
</p>

---

## Tecnologías utilizadas

- **Backend:** Python 3.10+, FastAPI, Uvicorn
- **APIs y clientes de IA:** `openai` (`AsyncOpenAI` para Gemini, Groq, OpenRouter y OpenAI), `google-api-python-client`, `google-auth-oauthlib`
- **Procesamiento documental:** `pypdf`, `python-docx`, `fonttools`
- **Persistencia y tareas en segundo plano:** SQLite (`sqlite3`), `pywebpush` / `py_vapid` (Web Push), tareas asíncronas con `asyncio`
- **Frontend:** HTML5 (plantilla Jinja2), Tailwind CSS, JavaScript Vanilla, Service Worker + Web App Manifest
- **Pruebas:** `unittest` de Python + `TestClient` de FastAPI

---

## Arquitectura general

```text
classroom-copilot/
├── main.py                      # Rutas FastAPI, OAuth2, sesión Demo, streaming SSE y endpoints Push
├── services/
│   ├── classroom_service.py     # Sincronización Classroom/Drive/Gmail, sanitización PDF/DOCX y consignas
│   ├── ai_service.py            # Cliente multi-IA, prompts anti-copia y 24 perfiles metodológicos
│   ├── notes_service.py         # Deduplicación SHA-256, resúmenes temáticos y generación de .docx
│   ├── mock_data_service.py     # Conjunto de datos universitarios por etapas para el Modo Demo
│   ├── push_service.py          # Gestión de claves VAPID y envío cifrado Web Push (RFC 8291)
│   └── background_sync.py       # Sincronización periódica, recordatorios 24h/2h y alarmas de foco
├── db/
│   └── database.py              # Esquema SQLite para estados, sesiones OAuth, suscripciones y alarmas
├── templates/
│   └── index.html               # Interfaz principal responsiva para escritorio y móvil
├── service-worker.js            # Caché PWA y manejo interactivo de notificaciones y alarmas
└── test_brother_classroom.py    # Suite de 21 pruebas automatizadas unitarias y de endpoints
```

---

## Instalación y ejecución local

### 1. Clonar el repositorio

```bash
git clone https://github.com/roymc2010-debug/classroom-copilot.git
cd classroom-copilot
```

### 2. Crear entorno virtual e instalar dependencias

```powershell
# Windows (PowerShell)
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

```bash
# Linux / macOS
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 3. Configurar variables de entorno

Copia `.env.example` a `.env` y completa las claves necesarias. Para explorar la interfaz en **Modo Demo** no se requieren credenciales de Google OAuth; únicamente necesitas configurar al menos una clave de proveedor de IA si deseas respuestas en vivo del tutor Ignis o Sócrates.

```env
# Claves de API de proveedores LLM (configura al menos una para tutoría en vivo)
GEMINI_API_KEY=tu_api_key_gemini
GROQ_API_KEY=tu_api_key_groq
OPENROUTER_API_KEY=tu_api_key_openrouter
OPENAI_API_KEY=tu_api_key_openai

# Google OAuth 2.0 (requerido solo para sincronización real con Classroom y Drive)
GOOGLE_CLIENT_ID=tu_client_id.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=tu_client_secret
GOOGLE_REDIRECT_URI=http://localhost:8000/auth/callback
```

### 4. Iniciar el servidor

```bash
uvicorn main:app --host 127.0.0.1 --port 8000
```

Abre `http://127.0.0.1:8000` en tu navegador y selecciona **Modo de Prueba (Demo)** o inicia sesión con un cliente OAuth configurado.

---

## Ejecución de pruebas automatizadas

El proyecto cuenta con una suite de **21 pruebas unitarias y de integración** en `test_brother_classroom.py` que verifican filtrado de cursos, fallbacks de la API de Classroom, carga no bloqueante de metadatos de adjuntos, inyección de `?authuser`, extracción de consignas, manejo de zonas horarias UTC, deduplicación SHA-256, generación de archivos `.docx`, inyección de pautas en Sócrates, Modo Demo y programación de alarmas Web Push:

```bash
python -m unittest test_brother_classroom.py
```

Las 21 pruebas se ejecutan localmente con mocks y documentos en memoria sin requerir credenciales personales de Google ni consumo de APIs externas.

---

## Estado actual y limitaciones conocidas

Este proyecto es un **prototipo académico y de portafolio** desarrollado de manera iterativa con apoyo de herramientas de inteligencia artificial. Al evaluarlo, conviene considerar las siguientes limitaciones actuales:

- **Permisos y modo de prueba de Google OAuth:** La sincronización real solicita permisos de lectura en Classroom/Gmail (`classroom.*.readonly`, `gmail.readonly`, `drive.readonly`) y `drive.file` para gestionar la carpeta `Ágora - Apuntes`. Mientras el cliente OAuth no pase por verificación pública de Google, el inicio de sesión real está limitado a cuentas de prueba autorizadas; por ello se incluye el **Modo Demo** (`/auth/demo`) de acceso libre sin credenciales.
- **Alcance del Modo Demo:** En Modo Demo funcionan de extremo a extremo la línea de tiempo, filtros, avisos, planificador, temporizador y descarga de guías `.docx`, mientras que los enlaces hacia archivos externos de Google Drive son marcadores simulados y las respuestas en vivo del chat dependen de la cuota activa en el servidor (además de posibles arranques en frío de ~30–50 segundos en el plan gratuito de Render).
- **Claves de API en servidor:** Aunque el panel de Ajustes incluye campos para guardar claves en `localStorage`, el endpoint `/api/copilot/ask` utiliza actualmente las claves configuradas en las variables de entorno del servidor (`.env`).
- **Almacenamiento de sesiones:** Las sesiones OAuth y cachés locales se persisten en archivos locales JSON/SQLite excluidos mediante `.gitignore`; el prototipo no está endurecido como servicio comercial multiusuario en producción.

---

## Licencia

Todavía no se ha concedido una licencia abierta sobre este repositorio (todos los derechos reservados por defecto salvo autorización expresa del autor). El código fuente es público para consulta técnica y evaluación de portafolio.
