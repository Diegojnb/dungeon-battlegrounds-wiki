# Wiki Dungeon Battlegrounds

Sitio estático en español, publicado en GitHub Pages: https://diegojnb.github.io/dungeon-battlegrounds-wiki/

## Contenido
- `index.html` — portada, qué es, razas, héroes, novedades, testers y privacidad (borrador).
- `img/` — captura de expedición completada y logos de las 11 razas.

## Antes de publicar
1. Sustituir el botón de testers: en `index.html`, buscar `APUNTARSE A LA PRUEBA CERRADA`, poner el enlace de inscripción de Play Console en `href` y quitar la clase `apagado`.
2. Revisar la sección Privacidad cuando vídeo/pagos estén activos.

## Republicar
Subir los cambios a la rama `main` del repo `dungeon-battlegrounds-wiki`; Pages despliega desde `main` / `(root)`. Verificar la URL tras el despliegue.

## Bilingüe ES/EN
Ambas páginas tienen selector ES/EN en la navegación (sin recargar):
`?lang=en`/`?lang=es` manda; si no, la preferencia guardada en
localStorage; si no hay, el idioma del navegador. El compendio reutiliza
el diccionario EN del juego (`idioma423_en.gd`).
