# Mi día: cómo ponerla online

Son 4 partes. Hacé una por vez, con descansos entre medio. 🌿

---

## Parte A: Subir la app a GitHub (10 min)

1. Entrá a **github.com** y creá una cuenta (si no tenés).
2. Arriba a la derecha tocá **+**, después **New repository**.
   - Nombre: `mi-dia`
   - Marcá **Public**
   - Tocá **Create repository**
3. En la página nueva, tocá el link **"uploading an existing file"**.
4. Arrastrá **todos** los archivos de esta carpeta: `index.html`, `config.js`, `manifest.webmanifest`, `sw.js`, `LEEME.md` y la carpeta `icons`.
5. Tocá **Commit changes**.
6. Andá a **Settings**, después a **Pages** (en el menú de la izquierda).
   - En *Branch* elegí `main`, la carpeta `/ (root)` y tocá **Save**.
7. Esperá 1 o 2 minutos. Tu app va a estar en:
   `https://TU-USUARIO.github.io/mi-dia/`
   ✅ Si la abrís, se ve en **modo demo**, con eventos de ejemplo.

---

## Parte B: Darle permiso para leer tu Calendar (20 min)

1. Entrá a **console.cloud.google.com** con tu cuenta de Google.
2. Arriba, en el selector de proyectos, elegí **Proyecto nuevo**.
   - Nombre: `Mi dia`
   - Tocá **Crear**
3. Andá al menú **APIs y servicios** y después a **Biblioteca**. Buscá y **habilitá**:
   - `Google Calendar API`
   - `Google Drive API`
4. Andá a **Pantalla de consentimiento de OAuth** (también puede aparecer como *Google Auth Platform*).
   - Tipo: **Externo**
   - Nombre de la app: `Mi día`
   - Mail de asistencia y de contacto: tu mail
   - En **Público** (o *Usuarios de prueba*), agregá **tu mail** como usuario de prueba.
5. Andá a **Credenciales** (o *Clientes*), después a **Crear credenciales** y a **ID de cliente de OAuth**.
   - Tipo de aplicación: **Aplicación web**
   - **Orígenes autorizados de JavaScript**: `https://TU-USUARIO.github.io`
   - **URI de redireccionamiento autorizados**: `https://TU-USUARIO.github.io/mi-dia/` (⚠️ con la barra `/` al final)
   - Tocá **Crear**
6. Copiá el **ID de cliente**. Termina en `.apps.googleusercontent.com`.

---

## Parte C: Conectar (5 min)

1. En GitHub, abrí tu repo `mi-dia`, después el archivo `config.js` y tocá el lápiz ✏️.
2. Pegá tu ID entre las comillas:
   ```js
   clientId: "123456-abc.apps.googleusercontent.com"
   ```
3. Tocá **Commit changes** y esperá 1 minuto.
4. Abrí tu app y tocá **Conectar con Google**.
5. Google te va a avisar que **"Google no verificó esta app"**. Es normal, porque es tu propia app.
   - Tocá **Continuar** y aceptá los permisos.

✅ Listo: ya ves tu Calendar real.

---

## Parte D: Instalarla con su ícono

- **iPhone** (con Safari): tocá el botón Compartir y después **Agregar a inicio**.
- **Android** (con Chrome): tocá el menú ⋮ y después **Instalar app**.
- **Compu** (con Chrome): tocá el ícono de instalar en la barra de direcciones.

---

## Bueno saber

- **Qué puede hacer la app con tu Google:** solo **lee** tu Calendar (no puede cambiarlo). Tus marcas y tus fijos se guardan en una carpeta privada de tu Google Drive que solo esta app ve.
- **Sin internet** la app abre igual: te muestra lo último que vio, y lo que marques se sincroniza cuando vuelva la conexión.
- **Mientras la app esté en "modo prueba" en Google Cloud**, Google puede pedirte que vuelvas a conectarte cada tanto. Es un toque en **Conectar con Google**.
- **Si cambiás algo del código:** subí el archivo de nuevo y, en `sw.js`, cambiá `midia-v1` por `midia-v2` (y así cada vez) para que el celular baje la versión nueva.
