# Google Takeout Navigator (Guía rapida)

Este proyecto crea un `index.html` que te permite explorar y previsualizar los archivos de este repositorio (incluido un MBOX grande) desde el navegador.

## Funcionalidades

Resuelve el problema de navegar un Google Takeout grande sin instalar software adicional. En una sola página te permite:

- Explorar un arbol de archivos con búsqueda.
- Previsualizar imágenes, audio, video, PDF y HTML.
- Indexar y paginar correos en MBOX, con búsqueda global.
- Descargar adjuntos desde los correos.

## Requisitos

- Un navegador moderno (Chrome, Firefox, Edge).
- Los archivos deben estar en el mismo directorio donde está `index.html`.

## Como usarlo (paso a paso)

1. Abre `index.html` con doble clic.
2. En la columna izquierda (Library) veras el arbol de archivos.
3. Haz clic en un archivo para verlo en el panel **Preview**.

### Si abres un archivo MBOX (correo)

1. Haz clic en el archivo `.mbox` en el arbol.
2. En el panel de preview, usa el selector de archivo (botón de elegir archivo) y selecciona el mismo `.mbox`.
   - Esto es necesario por permisos del navegador para archivos grandes.
3. Espera a que termine el indexado (veras el contador de mensajes).
4. Usa:
   - **Page size** para cuantos correos ver por página.
   - **Page** o botones **Prev/Next** para navegar.
   - **Search all** para buscar por asunto/remitente/destinatario.
5. Al seleccionar un correo, debajo verás los adjuntos disponibles para descargar.

## Notas útiles

- Si ves errores de lectura, vuelve a seleccionar el archivo con el picker.
- En archivos muy grandes el indexado puede tardar varios minutos.
- Para PDF/HTML, la vista se ajusta al ancho del panel.

## Screenshots

![Vista previa MBOX](images/mbox-preview.png)
![Vista previa PDF](images/pdf-preview.png)

## Archivos importantes

- `index.html`: interfaz principal.
- `index-data.js`: índice de archivos del repositorio.
