# Pedro Luis González Tersek: CV y portafolio

Sitio personal de Pedro Luis González Tersek, QA Analyst en Santiago de Chile. Reúne su presentación, su biografía, su CV y una selección de su trabajo en calidad de software.

## Sitio publicado

| Página | Dirección |
| --- | --- |
| Inicio | https://pgonzalez19.github.io/CV-Pedro_Gonzalez/ |
| Biografía | https://pgonzalez19.github.io/CV-Pedro_Gonzalez/biografia.html |
| CV | https://pgonzalez19.github.io/CV-Pedro_Gonzalez/cv-desafio-final-PEDRO.html |
| Portafolio | https://pgonzalez19.github.io/CV-Pedro_Gonzalez/portafolio-PEDRO.html |

Perfil de LinkedIn: https://www.linkedin.com/in/pedro-luis-gonzalez-tersek-86684b97

## Estructura

```
index.html                   Inicio: presentación, lo que hago, cómo trabajo y contacto
biografia.html               Trayectoria de 2010 a hoy, formación e intereses
cv-desafio-final-PEDRO.html  CV completo, con versión de impresión para PDF
portafolio-PEDRO.html        Trabajo destacado en banca, retail, sector público e IA para QA
404.html                     Página para enlaces rotos
sitemap.xml                  Mapa del sitio para buscadores
assets/css/site.css          Estilos compartidos por todas las páginas
assets/img/                  Foto de perfil e icono del sitio
```

## Cómo está hecho

- HTML y CSS propios, sin frameworks ni scripts externos. La tipografía IBM Plex se carga desde Google Fonts, con respaldo en las fuentes del sistema.
- Adaptado a móvil, navegable con teclado (enlace para saltar al contenido y foco visible) y con contraste accesible.
- En el CV, el botón **Descargar en PDF** usa la impresión del navegador. La hoja de impresión deja una versión A4 en una columna, sobria y legible por sistemas ATS.
- Metadatos para buscadores y redes: `description`, Open Graph y `schema.org/Person`.
- El contenido del CV sigue el perfil de LinkedIn. Si cambias uno, actualiza el otro.

## Publicación con GitHub Pages

El sitio se publica desde la rama `main`, carpeta raíz. Para comprobarlo: **Settings > Pages > Build and deployment**, con **Source: Deploy from a branch** y **Branch: main / (root)**.

Cada merge a `main` publica los cambios en uno o dos minutos. El progreso se ve en la pestaña **Actions**, en el flujo "pages build and deployment".

## Cómo actualizarlo

1. Crea una rama nueva desde `main` y edita la página que corresponda.
2. Abre el archivo en el navegador y revisa la vista en móvil y la vista de impresión del CV.
3. Abre un pull request hacia `main` y, cuando esté revisado, haz el merge.
4. Si cambias el nombre del repositorio, actualiza las direcciones de esta tabla, las etiquetas `canonical` y `og:image` de cada página, `404.html` y `sitemap.xml`.
