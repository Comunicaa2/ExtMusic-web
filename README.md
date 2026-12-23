# ExtMusic · web

Sitio web de [ExtMusic](https://github.com/Comunicaa2/ExtMusic), un reproductor de música libre para Android.
Es un sitio estático para GitHub Pages: HTML y CSS escritos a mano, sin dependencias y sin paso de construcción.

> Estado: **publicado** en <https://comunicaa2.github.io/ExtMusic-web/>.

## Estructura

```
index.html                  Página principal (español)
versiones.html              Versión actual, instalación, comprobación y historial
privacidad.html             Privacidad y seguridad (hechos comprobados en el código)
documentacion.html          Documentación de uso, solución de problemas y FAQ (textos literales de la app)
en/                         Versión en inglés: index.html, versions.html, privacy.html, docs.html
404.html                    Página de error bilingüe (GitHub Pages la sirve en cualquier ruta inexistente)
sitemap.xml, robots.txt     Para buscadores: las 8 páginas con sus alternativas de idioma
.nojekyll                   GitHub Pages sirve los archivos tal cual, sin Jekyll
assets/css/extmusic.css     Sistema de diseño «Datasheet»: tokens + componentes, claro y oscuro automático
assets/fonts/               Hanken Grotesk y JetBrains Mono (SIL OFL 1.1, subconjunto latino) + licencias
assets/img/icono.svg        Icono de la app; icono-32/192/512.png y apple-touch-icon.png derivados de él
assets/img/capturas/        Capturas reales de la app en WebP (360, 540 y 720 px de ancho; la del reproductor, también 460)
herramientas/actualizar_version.py   Regenera los datos de versión desde la última release (ver abajo)
```

## Reglas

- **Rutas siempre relativas** (`assets/...`). El sitio se publica en `https://comunicaa2.github.io/ExtMusic-web/`, no en la raíz de un dominio. **Única excepción: `404.html`**, que usa rutas absolutas `/ExtMusic-web/...` porque GitHub Pages la sirve en cualquier ruta (también dentro de `en/`).
- **Sin recursos externos.** Las fuentes y las imágenes se sirven desde el propio sitio, y no hay analíticas ni scripts de terceros.
- **Dos idiomas sincronizados.** Cada página en español tiene su equivalente en `en/` (index↔index, versiones↔versions, privacidad↔privacy, documentacion↔docs), enlazadas con el selector ES/EN y con `hreflang`. Cualquier dato que cambie (versión, tamaño, huella, permisos…) se cambia en los dos idiomas. Formato: «4,8 MB» y «25-11-2026» en español; «4.8 MB» y «2026-11-25» en inglés.
- **La app solo está en español.** En inglés, cada opción se cita con su nombre en español y la traducción entre paréntesis; las notas de versión en inglés son las oficiales de `fastlane/metadata/android/en-US/changelogs/` del repositorio de la app.
- **JavaScript mínimo y opcional.** Solo hay un script en línea (una línea) que cierra el menú móvil al elegir una sección; sin JavaScript todo funciona igual.
- **Cabecera, menú, script y pie son iguales en todas las páginas** (copiados a mano, sin paso de construcción). Si cambias uno, cambia todos; en cada página solo varía qué enlace lleva `aria-current="page"`.
- **Capturas reales y sin editar.** Se generan desde los PNG originales con ImageMagick:
  `magick captura.png -resize 720x -quality 82 -define webp:method=6 nombre-720.webp` (y lo mismo a 540 y 360; la captura principal, `reproductor`, tiene además una de 460 para móviles).
- **Solo datos verificables** (versión, tamaño, huella SHA-256, permisos…), sacados del repositorio de la app y de sus releases.

## Previsualizar

Abre `index.html` en el navegador. Como todas las rutas son relativas, se ve igual que publicado.

## Publicar

La web está publicada en <https://comunicaa2.github.io/ExtMusic-web/> desde la rama `main` con GitHub Pages (*Deploy from a branch → main / root*). Cada push a `main` la actualiza en uno o dos minutos.
Antes de subir, revisa los cambios; después, comprueba la web ya desplegada.

## Google Search Console

La propiedad `https://comunicaa2.github.io/ExtMusic-web/` está verificada con la etiqueta `google-site-verification` del `<head>` de `index.html`. **No la quites**: se perdería la verificación. El script de versión no la toca.
El `robots.txt` de esta carpeta no está en la raíz del dominio, así que Google no lo usa para encontrar el sitemap: `sitemap.xml` se envía desde Search Console.

## Al publicar una versión nueva de la app (a mano)

**La web se actualiza solo a mano.** El workflow «Actualizar versión» se eliminó de este repo el 26-11-2026, así que publicar una release en `Comunicaa2/ExtMusic` no cambia la web. El mismo día se eliminaron también el aviso del repo de la app (`avisar-web.yml`) y su secreto.

**Para actualizar la web:**

1. En local, ejecuta `python3 herramientas/actualizar_version.py`.
2. Revisa los cambios con `git diff`.
3. Haz commit y push a `main`. GitHub Pages publica la web en uno o dos minutos.

**Regla:** la release debe tener **un único APK llamado exactamente `ExtMusic.apk`**. Si no, el script falla sin tocar la web.

**Qué se regenera.** Solo lo que está entre `<!-- auto:nombre -->` y `<!-- /auto:nombre -->`, en español y en `en/`:

- la cabecera de todas las páginas, incluida la 404;
- en Versiones, la Tabla 1 y una entrada nueva en el historial;
- en la portada, las novedades y las filas de versión, tamaño y SHA-256 de la Tabla 2;
- `softwareVersion` y `fileSize` del JSON-LD, y los `lastmod` del sitemap.

**De dónde salen los datos:**

- Notas en español: el texto de la release.
- Notas en inglés: `fastlane/metadata/android/en-US/changelogs/<versionCode>.txt` de esa etiqueta. Si no existe, se muestran las de español con el aviso «Release notes available in Spanish only».

**Qué NO se regenera.** La tabla de Funciones, la Documentación, la revisión de Privacidad, las capturas y el pie de la Figura 1 siguen diciendo «revisado en la versión 1.4.2». Se escribieron comprobando la app y hay que revisarlos a mano cuando una versión cambie algo de eso.

Para probar sin red: `--release-json release.json --changelog-en notas.txt --raiz copia/`.

**Para recuperar el workflow eliminado:** `git checkout 23f76a8 -- .github/workflows/actualizar-version.yml`, y después commit y push.

## Licencias

- Fuentes: SIL Open Font License 1.1 (ver `assets/fonts/OFL-*.txt`).
- Las portadas y fotos que aparecen en las capturas pertenecen a sus respectivos autores.
