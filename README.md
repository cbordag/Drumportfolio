# Portafolio Baterista — Web Estática + Google Sheets

Misma arquitectura desacoplada que **Sala Casavia**:
- **Frontend:** `index.html` con Tailwind CSS (listo para GitHub Pages).
- **Base de datos:** Google Sheet con 4 pestañas (`Perfil`, `Videos`, `Fotos`, `Gear`).
- **Backend API:** `Code.gs` en Google Apps Script sirviendo JSON público.
- **Imágenes:** Carpeta local `img/` dentro del repositorio.

## Estructura del Repositorio

```text
/
├── index.html
├── Code.gs          # Copiar en Extensiones -> Apps Script de tu Google Sheet
├── README.md
└── img/             # Sube aquí tus fotos en .webp o .jpg (ej. hero-kit.webp, live-01.webp)
```

## Pasos de Despliegue

1. **Google Apps Script:**
   - Abre tu Google Sheet **Base de Datos Web - Portafolio Baterista**.
   - Ve a **Extensiones → Apps Script**, pega el contenido de `Code.gs` y guarda.
   - Haz clic en **Implementar → Nueva implementación → Aplicación web** (*Ejecutar como: Yo*, *Quién tiene acceso: Cualquier usuario*).
   - Copia la URL `/exec` generada.
2. **Conectar Frontend:**
   - En `index.html`, reemplaza `'PEGAR_AQUI_TU_URL_DE_APPS_SCRIPT'` en `API_URL` por tu URL `/exec`.
3. **Gestión de Fotos (`img/`):**
   - Sube tus fotos comprimidas (`.webp` o `.jpg`, ~1200–1600px de ancho) a la carpeta `img/` del repo.
   - En la pestaña `Fotos` del Sheet, escribe la ruta relativa en `Archivo_URL` (ejemplo: `img/hero-kit.webp`) y marca `Activo = TRUE`.
   - Para mostrar una foto cuadrada en el encabezado junto a tu bio, pon `Seccion = bio` en esa fila.
4. **Videos de YouTube:**
   - En la pestaña `Videos`, pega solo el ID del video de YouTube (los 11 caracteres después de `v=`) o la URL completa; el frontend extrae el ID automáticamente y carga una miniatura ligera hasta que el visitante hace clic para reproducir.
