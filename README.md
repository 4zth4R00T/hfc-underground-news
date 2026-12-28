# HFC Underground, avisos

Lo que pongas en `posts` aparece en la app como aviso y queda guardado en el teléfono para leerlo sin conexión.

## Publicar

1. Crea un archivo en `posts` que empiece con la fecha: `2027-01-15-reunion.md`.
2. El primer título del archivo es el título del aviso.
3. Guarda los cambios en la rama `main`. La app los busca al abrirse, y cada 6 horas como máximo.

Se aceptan `.md` y `.html`. En HTML se muestran títulos, párrafos, listas, tablas, código, enlaces e imágenes. Los scripts y los estilos se ignoran.

## Varios idiomas

Agrega el idioma antes de la extensión: `2027-01-15-reunion.es.md`, `.en.md`, `.ru.md`. La app muestra el que eligió cada persona. Si falta, muestra otro.

## Imágenes

Van en `posts/img` y se escriben así: `![Cartel](img/cartel.png)`.

## Corregir o retirar

Si editas un archivo, el aviso se actualiza y vuelve a aparecer sin leer. Si lo borras, desaparece de los teléfonos la próxima vez que haya conexión.
