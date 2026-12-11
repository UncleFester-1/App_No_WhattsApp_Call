# Simulador de Llamada de WhatsApp (PWA)

Aplicación web progresiva (**PWA**) desarrollada en HTML, CSS y JavaScript puro que simula una llamada de voz de WhatsApp en vivo con interfaz en modo oscuro, gestión de perfiles, cronómetro configurable y un **Detector de Perfil** a partir de capturas de pantalla.

---

## ¿Qué versión usar? (Solo HTML vs. Paquete PWA completo)

Este proyecto puede utilizarse de dos formas según lo que necesites:

| Característica | Solo archivo HTML (`llamada_whatsapp_pwa-v4.html`) | Paquete PWA completo (`index.html` + archivos PWA) |
| :--- | :---: | :---: |
| Abrir con doble clic sin servidor | Sí | Sí (abriendo `index.html`) |
| Reloj infinito, perfiles y Detector de Perfil | Sí | Sí |
| Imagen inicial integrada (respaldo) | Sí | Sí |
| Instalable como app en celular o PC | No | Sí |
| Modo pantalla completa sin barra del navegador | No | Sí (`standalone`) |
| Caché offline vía Service Worker | No | Sí |

### Cuándo usar solo el archivo HTML
* **Pruebas rápidas o uso ocasional en PC:** Si solo quieres abrir la simulación con doble clic en tu navegador (`file://`) sin configurar servidores ni subir archivos.
* **Portabilidad máxima:** Si necesitas llevar o compartir un único archivo autocontenido (incluye respaldo de la imagen inicial, el reloj, los perfiles en `localStorage`, la pantalla de llamada finalizada y el Detector de Perfil).
* **Sin necesidad de instalación:** Si no te importa ver la barra de direcciones del navegador.

### Cuándo usar el paquete PWA completo
* **Instalación en celular (Android / iOS) o escritorio:** Si quieres instalarla en la pantalla de inicio con su propio ícono y abrirla como una app nativa.
* **Máximo realismo visual:** Al instalarse como PWA se ejecuta en modo `standalone` (sin barra de direcciones ni pestañas del navegador).
* **Publicación en GitHub Pages o hosting HTTPS:** Cuando vas a alojar el proyecto en la web o en `localhost` para aprovechar el caché offline del Service Worker (`sw.js`) y las actualizaciones automáticas.

---

## Características principales

* **Interfaz realista de llamada en curso:** Pantalla de llamada de WhatsApp en modo oscuro con ondas animadas en el avatar, encabezado de cifrado de extremo a extremo y controles interactivos (altavoz, micrófono con cambio de estado, cámara y colgar).
* **Cronómetro infinito y configurable:** Avanza de forma indefinida usando el reloj del sistema para no perder precisión al cambiar de pestaña o bloquear la pantalla. Desde el menú de tres puntos (`⋮`) puedes fijar horas, minutos y segundos o usar atajos rápidos (`00:00`, `15 min`, `30 min`, `45 min` y `1 hora`).
* **Pantalla real de llamada finalizada:** Al colgar, el temporizador se detiene, desaparecen las ondas, el avatar se atenúa y se muestra **"Llamada finalizada"** junto con la duración total y los botones de **Opciones** y **Volver a llamar**.
* **Gestión de perfiles de WhatsApp:** Crea, selecciona, edita y elimina perfiles con nombre y foto propia (guardados localmente en `localStorage`). También puedes editar el nombre directamente tocándolo en la pantalla principal.
* **Detector de Perfil desde captura de pantalla:**
  * Sube, arrastra o pega (`Ctrl+V`) una captura de un perfil de WhatsApp.
  * Ubica automáticamente el círculo de la foto con recorte interactivo (arrastrable y redimensionable).
  * Lee el nombre completo mediante OCR en el navegador (**Tesseract.js**) cubriendo el 100% del ancho horizontal, con deslizador de alto de zona de texto y edición manual antes de guardarlo.

---

## Estructura del paquete PWA completo

```text
├── index.html          # Aplicación completa (interfaz, estilos y lógica)
├── manifest.json       # Configuración de la PWA (nombre, colores e íconos)
├── sw.js               # Service Worker para caché y funcionamiento offline
├── icon-192.png        # Ícono PWA 192x192
├── icon-512.png        # Ícono PWA 512x512
└── pacho cortes.jpg    # Imagen del perfil inicial por defecto
