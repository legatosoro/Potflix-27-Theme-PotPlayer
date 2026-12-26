<div align="center">

<a href="README.md">English</a> · <a href="README.es.md">Español</a>

<br />

<img src="assets/banner/potflix-banner.png" alt="Banner de POTFLIX 27" width="100%" />

# POTFLIX 27

**Un skin oscuro con acentos rojos para PotPlayer, inspirado en el minimalismo de los reproductores de streaming.**

<p>
  <a href="#vista-previa">Vista previa</a> ·
  <a href="#instalación">Instalación</a> ·
  <a href="#personalización">Personalización</a> ·
  <a href="#cambios">Cambios</a> ·
  <a href="#créditos">Créditos</a>
</p>

<p>
  <img src="https://img.shields.io/badge/version-27-e50914?style=for-the-badge" alt="Versión 27" />
  <img src="https://img.shields.io/badge/downloads-TODO-141414?style=for-the-badge" alt="Descargas TODO" />
  <img src="https://img.shields.io/badge/stars-TODO-141414?style=for-the-badge" alt="Estrellas TODO" />
  <img src="https://img.shields.io/badge/issues-TODO-141414?style=for-the-badge" alt="Issues TODO" />
</p>

</div>

---

**POTFLIX 27** es un tema (`.dsf`) para **PotPlayer**, desarrollado como un fork de **DRK 25** e inspirado en la apariencia del reproductor de Netflix.

> **Aviso:** Este proyecto es un tema independiente inspirado en la interfaz del reproductor de Netflix. **No** está afiliado, respaldado ni patrocinado por Netflix. No se utiliza el logo oficial de Netflix en este tema ni en el repositorio.

### Características destacadas

- **Esquinas redondeadas** que se adaptan automáticamente al color de acento de Windows.
- **Barras de progreso rojas** y selectores de resalte activos para facilitar la navegación visual.
- **Tipografía personalizada** alineada con una interfaz moderna y limpia.
- **Acceso rápido** para activar/desactivar subtítulos o cambiar el idioma de audio con un clic, y clic derecho para opciones avanzadas.
- **Controles inferiores integrados** en una sola barra centrada.
- **Selector de calidad para enlaces web** (URLs).
- **Animaciones suaves de zoom** al pasar el cursor sobre los íconos.
- **Modo de música y audio dedicado**, con controles completos en modo ventana y título de pista en pantalla completa.
- **Mejor nitidez de íconos**, optimizada para pantallas QHD.
- **Menús y panel de control oscuros** con selector resaltado en rojo.

---

## Vista previa

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/screenshots/home.png" alt="Pantalla inicial con el logo POTFLIX" />
      <br />
      <sub><strong>Inicio / Portada</strong> — Vista mínima en reposo con controles inferiores</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/screenshots/video-mode.png" alt="Modo de reproducción de video" />
      <br />
      <sub><strong>Modo video</strong> — Barra de progreso roja, controles centrados y accesos rápidos</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/screenshots/music-mode.png" alt="Modo de música y audio" />
      <br />
      <sub><strong>Modo música</strong> — Interfaz dedicada para audio con visualizador y controles</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/screenshots/context-menu.png" alt="Menú contextual con clic derecho" />
      <br />
      <sub><strong>Menú contextual</strong> — Fondo oscuro con elemento activo resaltado en rojo</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/screenshots/control-panel.png" alt="Panel de control con ecualizador" />
      <br />
      <sub><strong>Panel de control</strong> — Ecualizador con controles rojos y pestaña activa resaltada</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/screenshots/stream-menu.png" alt="Menú de calidad y pistas de audio para enlaces web" />
      <br />
      <sub><strong>Menús / Selector de stream</strong> — Selección de calidad de video y audio en enlaces web</sub>
    </td>
  </tr>
</table>

---

## Instalación

1. Descarga **`theme/potflix-27.dsf`** (o el paquete de lanzamiento cuando esté publicado: `TODO:`).
2. Copia `potflix-27.dsf` en la carpeta `Skins` de PotPlayer:
   ```text
   C:\Program Files\DAUM\PotPlayer\Skins
   ```
   *(Si PotPlayer está instalado en otra ruta o en modo portátil, usa su propia carpeta `Skins`.)*
3. Abre **PotPlayer**, haz clic derecho sobre la ventana y ve a **Temas / Skins** → selecciona **`potflix-27.dsf`**.
4. *(Opcional)* Para establecer la imagen de fondo en reposo, sigue los pasos en [Personalización](#personalización).

---

## Personalización

### Fondo / Logo en reposo

El repositorio incluye una imagen opcional de fondo en `assets/wallpaper/potflix-27.png` (1920×1080).

1. Ve a la carpeta `Logos` de PotPlayer (por defecto):
   ```text
   C:\Program Files\DAUM\PotPlayer\Logos
   ```
2. Borra cualquier logo anterior dentro de esa carpeta *(opcional)*.
3. Copia `assets/wallpaper/potflix-27.png` en esa misma carpeta.
4. Abre **PotPlayer**, pulsa **`F5`** para abrir **Preferencias**, ve a **General → Logo** y selecciona **`potflix-27.png`** como fondo predeterminado.

### Color de acento del borde

El skin no incluye presets de color editables dentro del archivo `.dsf`. Sin embargo, sus esquinas redondeadas **se adaptan automáticamente al color de acento de Windows** (configurable desde la personalización de Windows).

---

## Cambios

Actualizaciones recientes registradas para **POTFLIX 27**:

- **2026-12-26:** Se redujo el tamaño de los botones y la barra de progreso en video y audio para mejorar el escalado; se reconstruyó desde cero la interfaz de música y audio (corrigiendo errores de múltiples resoluciones, completando los botones en modo ventana y mostrando el título en pantalla completa); se mejoró la nitidez de íconos para QHD; y se actualizaron los menús, submenús y panel de control a fondo oscuro con selector rojo.
- **2026-11-15:** Se añadió el selector de calidad para enlaces web (URLs); se rediseñaron botones para acercarlos más al estilo streaming; se añadieron animaciones suaves de zoom al pasar el cursor; y se corrigió el ocultamiento automático de los marcadores circulares de la línea de tiempo.

Consulta el historial completo en **[CHANGELOG.md](CHANGELOG.md)**.

---

## Créditos

- **Autor:** `TODO:`
- **Skin base:** Fork de **DRK 25** (autor original y permiso de redistribución desconocidos; ver [CREDITS.md](CREDITS.md))
- **DeviantArt:** `TODO:`
- **Licencia:** Sin archivo `LICENSE` por el momento (`TODO:`) debido a que se desconoce el autor original y los términos de redistribución de **DRK 25**.

Consulta **[CREDITS.md](CREDITS.md)** para más detalles y **[CONTRIBUTING.md](CONTRIBUTING.md)** si quieres reportar un error o sugerir mejoras.
