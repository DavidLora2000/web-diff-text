# DiffTextSimple

Comparador de textos online que funciona **100% en el navegador**. Sin servidores, sin registro, sin subir datos.

## ✨ Características

- **Comparación línea a línea** con resaltado de diferencias
- **Dos vistas** intercambiables:
  - 📊 **Unificada** — líneas eliminadas en rojo (`-`), añadidas en verde (`+`)
  - ↔️ **Lado a lado** — dos columnas sincronizadas
- **Botón para copiar** el diff unificado al portapapeles (sin números de línea)
- **Ignorar mayúsculas** y **espacios en blanco** (opcional)
- **Intercambiar** textos con un clic
- **Estadísticas** en vivo: líneas eliminadas, añadidas, modificadas y sin cambios
- **Contador de caracteres** por panel
- **Diseño responsive** (funciona en móvil)

## 🚀 Uso

1. Guarda el archivo `DiffTextSimple.html`
2. Ábrelo con cualquier navegador moderno (Chrome, Firefox, Edge, Safari)
3. Pega el **texto original** en el panel izquierdo
4. Pega el **texto modificado** en el panel derecho
5. Pulsa **⚡ Comparar**
6. Cambia entre vista unificada y lado a lado con el botón del encabezado
7. Copia el resultado con **📋 Copiar diff**

## 🔒 Privacidad

Todo el procesamiento ocurre **localmente** en tu navegador. Ningún texto se envía a ningún servidor.

## 🛠️ Tecnología

- HTML + CSS + JavaScript (vanilla)
- [jsdiff](https://github.com/kpdecker/jsdiff) v5.1.0 (cargado vía CDN)
- Sin dependencias de build, sin frameworks

## 📄 Licencia

Uso libre.

## 📜 Licencias de terceros

Este proyecto utiliza [jsdiff](https://github.com/kpdecker/jsdiff) v5.1.0,
disponible bajo la licencia BSD 3-Clause.
