# IA-based-mpv-config

Configuración optimizada de **mpv** enfocada en alta calidad visual para anime y contenido 2D/3D, integrada con **uosc** y escalado mediante shaders GLSL.

## 🚀 Características
- **Renderizador moderno:** `gpu-next` con la API Vulkan (`winvk`).
- **Escalado por IA / GLSL Shaders:** FSRCNNX, CAS (Contrast Adaptive Sharpening) y SSimSuperRes.
- **Interfaz mejorada:** Control fluido e intuitivo mediante `uosc`.
- **Salida de audio:** Configuración limpia mediante WASAPI para menor latencia.

## 📦 Instalación

1. Clona este repositorio dentro de tu directorio de configuración de mpv:
   - **Windows (Portable):** Extrae los archivos en la carpeta `portable_config` junto al ejecutable `mpv.exe`.
   - **Windows (Instalado):** `%APPDATA%\mpv\`
2. Asegúrate de tener los shaders ubicados en la carpeta `shaders/`.
3. Abre mpv y pulsa `Shift + I` para verificar las estadísticas de renderizado.

## 🛠️ Requisitos
- GPU dedicada compatible con Vulkan y shaders GLSL pesados.
- Controladores gráficos actualizados.

## 📜 Créditos
- [uosc](https://github.com/tomasklaen/uosc) por la interfaz minimalista.
- Creadores de los shaders GLSL (FSRCNNX, CAS, SSimSuperRes).
