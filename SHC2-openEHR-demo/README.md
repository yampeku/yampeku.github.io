# SHC2 openEHR · demo estática

Demo navegable de **SMART Health Cards vNext (SHC2) con datos openEHR nativos**:
una tarjeta firmada se muestra como QR, se escanea en el navegador y se
presenta la composición openEHR reconstruida. **Sin FHIR.**

Esta carpeta es una **exportación estática** del proyecto
`SHC2-openEHR`. Las tarjetas y sus lecturas se precalcularon con el lector
Python; la página no ejecuta ningún servidor.

## Publicar en GitHub Pages

### Como repositorio propio

1. Crea un repositorio público, por ejemplo `SHC2-openEHR-demo`.
2. Sube el contenido de esta carpeta a la raíz del repositorio.
3. En **Settings → Pages → Build and deployment**, elige
   **Deploy from a branch**, rama `main` y carpeta `/ (root)`.
4. La URL será `https://<usuario>.github.io/SHC2-openEHR-demo/`; si el
   repositorio se llama `<usuario>.github.io`, será
   `https://<usuario>.github.io/`.

### Dentro de `<usuario>.github.io`

También funciona como subcarpeta del repositorio de usuario:

1. Copia la carpeta `SHC2-openEHR-demo/` completa a la raíz de
   `<usuario>.github.io`.
2. Configura Pages con **Deploy from a branch → `main` / `(root)`**.
3. La URL será `https://<usuario>.github.io/SHC2-openEHR-demo/`.

Los paths de `index.html` son relativos (`vendor/…`, `demo/cards.json`), así
que no hay que cambiar nada al mover la carpeta. Coloca además un `.nojekyll`
en la **raíz del repositorio** para desactivar Jekyll en todo el sitio; el
`.nojekyll` de esta carpeta solo afecta a su propio contenido y no es
suficiente para el sitio completo.

No hace falta GitHub Actions ni Python en Pages.

## Qué hay aquí

| Ruta | Contenido |
|---|---|
| `index.html` | La página en modo estático (`STATIC_MODE = true`) |
| `demo/cards.json` | Las 5 tarjetas y el resultado precalculado del lector |
| `vendor/qrcode.js` | qrcode-generator 1.4.4 (MIT) |
| `vendor/jsQR.js` | jsQR 1.4.0 (Apache-2.0) |
| `vendor/NOTICE.md` | Procedencia y licencias de las librerías QR |

Las tarjetas nativas usan Brotli-11 + diccionario OPT. Esta demo no necesita el
CLI `brotli`: las lecturas están precalculadas y el navegador solo muestra el
resultado.

## Qué se puede hacer

- Seleccionar una de las cinco tarjetas demo.
- Ver el QR real y sus parámetros (versión, tamaño, dígitos).
- Escanear el QR del canvas con jsQR.
- Usar la cámara (GitHub Pages sirve por HTTPS) o subir una imagen.
- Pulsar «Leer sin QR» para mostrar el resultado precalculado.
- Abrir la página con un fragmento `#shc2:/…` y leer la tarjeta automáticamente.

La demo estática **solo lee las cinco tarjetas incluidas**: compara el texto o
los bytes con `demo/cards.json`. Una tarjeta desconocida se rechaza con un
aviso. Para leer tarjetas arbitrarias de verdad hay que ejecutar el servidor
local del proyecto principal (`python src/qr_server.py`), que usa el lector
Python completo.

## Regenerar

Desde el proyecto principal:

```powershell
python tools/export_static_demo.py --out ..\SHC2-openEHR-demo --force
```

El export construye las tarjetas con el lector real, así que requiere Python y
Node.js (ML-DSA-65 y los fixtures hash-listed). No copies a esta carpeta
claves, OPT, bundles ni datos reales.

## Datos y licencias

- Las cinco tarjetas son **sintéticas**; no contienen datos de pacientes.
- No se distribuye la OPT de CatSalut ni el bundle de plantilla. Los
  identificadores de plantilla que aparecen en las tarjetas son metadatos de la
  demo.
- `qrcode-generator` es MIT (Kazuhiko Arase) y `jsQR` es Apache-2.0 (cozmo).
  «QR Code» es marca registrada de DENSO WAVE.
- Este repositorio es una demo de laboratorio, no un producto clínico.
