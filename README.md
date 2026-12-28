# GymDS · Tracker 3DS (v2.0)

Aplicación web progresiva (**PWA**) en un solo archivo HTML diseñada para llevar el registro diario de entrenamientos de fuerza, hipertrofia, recomposición corporal y cardio en caminadora desde celular o tablet.

Todo el seguimiento funciona de forma local y rápida en el navegador mediante `localStorage`, con opciones de exportación manual (`CSV` / `JSON`) y sincronización opcional con el **Google Drive propio de cada usuario** mediante Google Apps Script.

---

## Funcionalidades principales

- **Rutina estructurada de 5 días (Lunes a Viernes):**
  - **Lunes:** Fuerza Pesada y Compuestos
  - **Martes:** Espalda y Brazos
  - **Miércoles:** Tren Inferior y Potencia
  - **Jueves:** Hombros, Pecho y Core
  - **Viernes:** Cadena Posterior, Acondicionamiento y Core
  - Permite agregar ejercicios personalizados desde la pantalla de inicio.
- **Calculadora visual de carga por equipo:**
  - **Barra y máquinas de discos:** Discos por lado de `25`, `20`, `15`, `10`, `5` y `2.5` kg (con selector de peso de barra: `20`, `15`, `10` o `0` kg).
  - **Torre de placas / polea:** Selección rápida con botones y ajuste fino (`-2.5`, `+2.5`, `+5` kg).
  - **Mancuernas:** Selector táctil por peso individual.
  - **Cardio (Caminadora):** Oculta el teclado de repeticiones, el campo de lastre y el RIR para mostrar controles dedicados de:
    - **Inclinación:** `12%`, `9%`, `6%`, `3%`
    - **Tiempo:** `5`, `10`, `15`, `20` min
    - **Velocidad:** `3` a `12 km/h`
- **Temporizador de descanso con sonido y vibración:**
  - Accesos rápidos de `60s`, `90s`, `120s` y `180s`.
  - Al llegar a `00:00` emite una secuencia de tonos audibles (Web Audio API) y vibración en dispositivos compatibles.
- **Diario corporal y nutrición:** Registro de peso en ayunas, cintura, minutos de cardio, cumplimiento de calorías/proteína y notas de recuperación.
- **Progreso e historial:** Gráficas interactivas (`Chart.js`) para peso máximo por ejercicio y evolución de peso corporal/cintura.
- **Respaldo y portabilidad:** Exportación a `.CSV` (series y diario), descarga/restauración de respaldo `.JSON` y envío directo a Google Drive.
- **Modo pantalla completa (PWA):** Compatible con `manifest.json` (`"display": "standalone"`) al anclarse a la pantalla de inicio desde Chrome en Android/tablet.

---

## Cómo compartir la app sin mezclar datos

Cada persona que abra el enlace de GitHub Pages guarda sus registros en el **`localStorage` de su propio navegador**, por lo que **nunca se cruzan los datos entre usuarios**.

Si otra persona quiere usar el botón **GUARDAR EN GOOGLE DRIVE** para respaldar sus entrenamientos en **su propio Drive**, debe configurar su propia URL de Google Apps Script siguiendo estos pasos (una sola vez):

### Paso 1: Crear el script en su cuenta de Google
1. Ir a [script.google.com](https://script.google.com/) con su propia cuenta de Google.
2. Hacer clic en **Nuevo proyecto**.
3. Borrar el contenido inicial y pegar este código:



```javascript
function doPost(e) {
  try {
    var data = JSON.parse(e.postData.contents);
    var folderName = 'GymDS Tracker - Respaldos';
    var folders = DriveApp.getFoldersByName(folderName);
    var folder = folders.hasNext() ? folders.next() : DriveApp.createFolder(folderName);

    var fileName = 'gymds_backup.json';
    var files = folder.getFilesByName(fileName);
    var content = JSON.stringify(data, null, 2);

    if (files.hasNext()) {
      var file = files.next();
      file.setContent(content);
    } else {
      folder.createFile(fileName, content, MimeType.PLAIN_TEXT);
    }

    return ContentService
      .createTextOutput(JSON.stringify({ ok: true }))
      .setMimeType(ContentService.MimeType.JSON);
  } catch (err) {
    return ContentService
      .createTextOutput(JSON.stringify({ ok: false, error: String(err) }))
      .setMimeType(ContentService.MimeType.JSON);
  }
}


```
1. Guardar el proyecto (icono de disquete o Ctrl + S).

Paso 2: Publicarlo como Aplicación Web
1. Hacer clic en Implementar → Nueva implementación.
2. En el icono de engranaje junto a Seleccionar tipo, elegir Aplicación web.
3. Configurar:
  - Ejecutar como: Yo
  - Quién tiene acceso: Cualquier persona
4. Hacer clic en Implementar, autorizar los permisos de acceso a Google Drive y copiar la URL generada (debe empezar por https://script.google.com/macros/s/ y terminar en /exec).

Paso 3: Conectar la URL en GymDS Tracker
1. Abrir la aplicación en el navegador del celular o tablet.
2. Tocar el botón RESPALDO / DRIVE en la pantalla de inicio.
3. Pegar la URL /exec propia en el campo URL de tu Drive (Google Apps Script /exec).
4. Pulsar GUARDAR URL (queda almacenada únicamente en ese dispositivo).
5. Listo: cada vez que se pulse GUARDAR EN GOOGLE DRIVE, los datos se guardarán en la carpeta GymDS Tracker - Respaldos dentro del Drive de esa persona.

Instalación en pantalla de inicio (Android / Tablet)
1. Abrir la URL publicada de GitHub Pages en Google Chrome.
2. Tocar el menú ⋮ → Añadir a la pantalla principal (o Instalar aplicación).
3. Para abrir en pantalla completa sin barra de direcciones, asegurarse de que manifest.json esté en la misma raíz que index.html y enlazado en el <head>.

Nota sobre almacenamiento y audio
  - Si se borran los datos del sitio en Chrome, se eliminarán los registros locales; conviene usar GUARDAR EN DRIVE o RESPALDO JSON periódicamente.
  - En tablets y celulares, los navegadores suelen requerir haber tocado la pantalla al menos una vez durante la sesión para permitir que suene la alarma del temporizador.

