# 🌐 Ecosistema Apex — Centro de Descargas y Catálogo (`apex-downloads`)

> **Fuente única de verdad** del catálogo **"Conoce nuestras apps"**, portal web de descarga y distribución de instaladores del Ecosistema Apex.

---

## 1. Enlaces Oficiales (GitHub Pages — rama `main`, carpeta `/docs`)

- **Catálogo JSON (fuente única para apps nativas y web):**
  `https://milo3155-svg.github.io/apex-downloads/apps.json`
- **Catálogo Web ("Conoce nuestras apps" / fallback offline):**
  `https://milo3155-svg.github.io/apex-downloads/apps.html`
- **Portal directo de descarga Apex VIP (QR y enlaces actuales):**
  `https://milo3155-svg.github.io/apex-downloads/` (`docs/index.html`)
- **Base de íconos/assets:**
  `https://milo3155-svg.github.io/apex-downloads/assets/`

---

## 2. Estatus Actual del Catálogo (`docs/apps.json`)

| ID en catálogo | App | Estado en `apps.json` | Versión en `apps.json` | Plataforma | Integración en app cliente |
|---|---|---|---|---|---|
| `apex-vip` | **Apex VIP** | `coming_soon` *(en producción existe `v1.1.3` en release `apex-vip-latest`)* | `null` | Android | Integrado en `media-app` rama **`uat`** (`EcosystemAppsScreen` + botón **Compartir** catálogo) |
| `apex-tv` | **Apex TV** | `coming_soon` *(builds en release `apex-tv-latest`)* | `null` | Android y Windows | Pendiente de confirmar / integrar |
| `apex-boveda` | **Apex Bóveda** | `available` | `1.3.2` | Android 6+ | Descarga activa (`local-explorer-app/releases/latest`) |

> **Nota operativa:** Dentro de `Apex VIP`, su propia tarjeta siempre aparece como **"Instalada"** (sin botón de descarga) porque coincide con el ID `apex-vip`. Cuando quieras que `Apex VIP` aparezca como descargable desde las demás apps y en la web, solo actualiza `status`, `version` y `downloadUrl` en `docs/apps.json`.

---

## 3. Reglas de Integración del Catálogo Central

1. **Sin datos hardcodeados en las apps cliente:** ninguna app debe hardcodear nombres, descripciones, versiones, íconos ni links de descarga; todo se lee de `docs/apps.json`.
2. **Identidad propia (`id`):** cada app declara su ID (`apex-vip`, `apex-tv`, `apex-boveda`) y muestra su propia tarjeta con estado **"Instalada"** sin botón de descarga.
3. **Enlaces externos:** descargas (`downloadUrl`), demos (`demoUrl`) y WhatsApp (`support`) siempre se abren en el navegador o app externa.
4. **Fallback sin conexión:** si falla la lectura de `apps.json`, se ofrece abrir `apps.html` en el navegador externo.
5. **Edición centralizada:** cualquier cambio del catálogo (estados, textos, versiones, videos demo o links) se realiza únicamente en `docs/apps.json`, reflejándose automáticamente en `docs/apps.html` y en todas las apps conectadas.

---

## 4. Releases Centralizados en este Repositorio

- **`apex-vip-latest`:** `Apex-VIP-Android.apk` (publicado automáticamente desde `milo3155-svg/media-app` rama `main`).
- **`apex-tv-latest`:** `Apex-TV-Android.apk` y `Apex-TV-Windows.zip` (independiente de `apex-vip-latest`).

---

## 5. Bitácora de Cambios del Catálogo

- **2026-12-23 (`0949767`):** `docs/apps.html` migrado para renderizar dinámicamente desde `docs/apps.json`.
- **2026-12-23 (`b0a1416`):** Creación/actualización del catálogo central `docs/apps.json` (`schemaVersion: 1`).
- **2026-12-23 (`4256bb7`):** Habilitada descarga directa de **Apex Bóveda v1.3.2** en el catálogo.
- **2026-12-22 (`ecc0ddc` – `bba272f`):** Creación de `docs/apps.html` y carga de logos oficiales optimizados (`apex-vip-icon.png`, `apex-tv-icon.jpg`, `apex-boveda-icon.jpg`).
- **2026-12-22 (`c279ef5`):** Migración del portal de descarga `docs/index.html` a GitHub Pages de `apex-downloads`.

---

## 6. Próximos Pasos del Ecosistema

- [ ] Activar `apex-vip` (`status: "available"`, `version: "1.1.3"`, `downloadUrl`) en `docs/apps.json` cuando decidas abrirlo al público desde el catálogo.
- [ ] Activar `apex-tv` en `docs/apps.json` cuando esté listo para distribución pública.
- [ ] Agregar videos cortos de demostración (`demoUrl`, YouTube *No listado*) por cada app.
- [ ] Promover la integración nativa de **"Conoce nuestras apps"** en `media-app` de `uat` a `main` tras pruebas.