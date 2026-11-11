# Instrucciones para trabajar con los resúmenes

- Cuando el usuario pida comentar, explicar o analizar una imagen de un resumen, escribir el comentario en el archivo `.md` correspondiente, inmediatamente después de la imagen. No dejar el contenido solamente en el chat.
- Mantener las imágenes en sintaxis Markdown compatible con GitHub: `![descripción](<../Imágenes/archivo.png>)`.
- Colocar cada imagen en una línea propia, con una línea en blanco antes y después. No pegar dos imágenes ni texto a continuación del enlace en la misma línea.
- Dentro de listas, usar espacios (cuatro por nivel) para alinear la imagen con el contenido del elemento; no usar tabulaciones.
- Usar como texto alternativo una descripción breve y significativa cuando se agreguen imágenes nuevas.
- Conservar las imágenes dentro de `Imágenes/` y los apuntes dentro de `Resumen/` para que las rutas relativas funcionen tanto localmente como en GitHub.
- Cuando se mencione una página del apunte, enlazarla directamente con el formato `[p. N](<../Teoría Merged.pdf#page=N>)` desde los archivos de `Resumen/`.
- Mantener una jerarquía Markdown consistente: un único título `#` con el nombre del resumen, secciones `##` y subsecciones `###`.
- Usar `**negrita**` para conceptos y términos importantes; reservar los encabezados para organizar el contenido y no emplearlos como simple énfasis.
