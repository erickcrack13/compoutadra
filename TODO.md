# TODO: Cambiar Banner Principal a Video

## Tareas Pendientes
- [x] Reemplazar la imagen del banner principal con un video en index.html
- [x] Actualizar estilos CSS para el video en lugar de la imagen
- [x] Verificar que el video se cargue correctamente y funcione en autoplay, muted y loop

## Información Recopilada
- El banner principal está en la sección hero de index.html, actualmente usando una imagen (banner_principal.jpg).
- Videos disponibles: imagen prese/computadoras.mp4 (relevante para tecnología).
- Usuario confirmó autoplay, así que se implementará con autoplay, muted, loop y playsinline.

## Plan Detallado
1. Editar index.html: Cambiar el elemento <img> por <video> en .presentation-image.
2. Ajustar CSS: Aplicar estilos similares al video (width, max-height, object-fit, etc.).
3. Pruebas: Asegurarse de que el video se reproduzca automáticamente sin sonido.

## Archivos Dependientes
- index.html (principal)
- index.css (si es necesario, pero estilos están inline en index.html)
