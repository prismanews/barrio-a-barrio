# Subir las imágenes sociales PNG (paso manual de Óscar)

El conector de GitHub de Muse solo sube archivos de texto UTF-8, no binarios PNG. Las imágenes ya están generadas en local: `og-portada.png` y `og-urbanismo.png` (1200×630). Hasta subirlas, la web sigue usando las tarjetas SVG actuales en `og:image`; no se ha roto nada.

## Pantalla a pantalla
1. Descarga de Muse los dos archivos: `og-portada.png` y `og-urbanismo.png`.
2. Entra en https://github.com/prismanews/barrio-a-barrio
3. Pulsa **Add file** (arriba a la derecha, junto al botón verde Code) → **Upload files**.
4. Arrastra los dos PNG a la zona de subida. Deben quedar en la raíz del repositorio, no dentro de `tarjetas/`.
5. Abajo, en **Commit changes**, deja el mensaje que salga y pulsa el botón verde **Commit changes**.
6. Avisa a Muse: «PNG subidos». Entonces Muse cambia en `index.html` y `urbanismo.html` el `og:image` y `twitter:image` al PNG con `og:image:type` = `image/png`, `og:image:width` = `1200` y `og:image:height` = `630` (el comentario con la instrucción ya está en ambas páginas) y verifica la vista previa.

Comprobación tras subir: https://prismanews.github.io/barrio-a-barrio/og-portada.png y https://prismanews.github.io/barrio-a-barrio/og-urbanismo.png deben abrir la imagen.
