# ☀️ Mi día

**Una agenda personal que muestra solo lo que tengo que hacer hoy.** Se conecta a Google Calendar y Google Tasks, y su fondo cambia con el cielo de la hora real.

👉 **App en vivo:** [1fleuur.github.io/mi-dia](https://1fleuur.github.io/mi-dia/) (sin conectar tu cuenta, abre en modo demo)

<p align="center">
  <img src="docs/dia.png" width="260" alt="Vista del día al atardecer">
  <img src="docs/semana.png" width="260" alt="Vista de la semana de noche">
  <img src="docs/anotar.png" width="260" alt="Anotar algo rápido">
</p>

## El problema

Probé Notion, Google Calendar y listas de tareas, y siempre terminaba abandonándolos. Me pasaban dos cosas:

- Cargar las cosas daba fiaca, así que dejaba de anotar.
- El Calendar lleno de avisos diarios hacía que dejara de prestarles atención, incluso a los importantes.

**Mi día** lo resuelve así:

- No tenés que cargar nada nuevo: lee lo que ya está en tu Calendar.
- Los hábitos diarios viven en la app, sin llenar el Calendar de avisos.
- Marcar algo como hecho es un solo toque.

## Qué hace

- **Vista del día**: una línea de tiempo con tus eventos, tus tareas y tus hábitos fijos, con un marcador de "ahora".
- **✓ / ✕**: marcás si hiciste algo o no. Las tareas también se completan en Google Tasks.
- **Quedó pendiente**: eventos sueltos de ayer que no marcaste y tareas vencidas. Ignora los eventos que se repiten.
- **Anotar rápido (+)**: con hora se crea como evento en Calendar; sin hora, como tarea en Google Tasks.
- **Vista de la semana**: los 7 días de un vistazo, con un indicador de cuán cargado está cada uno. Los domingos abre sola, para planificar.
- **Tu semana**: seguimiento de running y CrossFit, día por día.
- **Detalle de eventos**: muestra la descripción que tiene el evento en el Calendar.
- **Cielo dinámico**: amanecer, mañana, tarde, atardecer y noche con estrellas, según la hora real.
- **Funciona sin conexión** y se instala en el celular como una app.

## Cómo está hecha

| | |
|---|---|
| **Frontend** | HTML, CSS y JavaScript puros, sin frameworks ni librerías. |
| **App instalable (PWA)** | Web App Manifest y un Service Worker que guarda la app para usarla sin conexión. |
| **Inicio de sesión** | OAuth 2.0 de Google con redirección. La sesión se renueva sola y recuerda la cuenta (`login_hint`). |
| **APIs** | Google Calendar API (leer y crear eventos), Google Tasks API (leer, crear y completar tareas), Google Drive API (`appDataFolder`). |
| **Datos** | Lo que marcás y tus hábitos fijos se guardan en una carpeta privada de tu Google Drive, así se sincronizan entre el celu y la compu. También hay una copia local para usarla sin conexión. |
| **Hosting** | GitHub Pages. |

Algunas decisiones de diseño:

- **Sin backend.** Todo pasa entre el navegador y Google, así que no hay servidor ni base de datos que mantener, y los datos son de quien usa la app.
- **Seguridad.** El texto que viene de Calendar (títulos y descripciones con HTML) se convierte a texto plano antes de mostrarse, para que nada se ejecute como código.
- **Accesibilidad.** Botones de al menos 44 px, `aria-*` en los controles y respeto por `prefers-reduced-motion`.

## Usarla con tu propia cuenta

Seguí la guía paso a paso en [LEEME.md](LEEME.md). Necesitás crear un proyecto en Google Cloud, habilitar las APIs de Calendar, Tasks y Drive, y pegar tu ID de cliente en `config.js`.

## Estructura

```
index.html            la app completa (interfaz y lógica)
config.js             tu ID de cliente de Google
manifest.webmanifest  datos para instalarla como app
sw.js                 modo sin conexión
icons/                íconos de la app
docs/                 capturas para este README
```

---

Hecha por [@1Fleuur](https://github.com/1Fleuur), estudiante de Ingeniería en Sistemas en la FIUBA. 💜
