# Taller de punto

Editor de gráficos de colorwork (Fair Isle / jacquard) con vista previa 3D de chalecos y suéteres.
Funciona en el navegador del celular, se puede instalar ("Agregar a pantalla de inicio") y sirve sin internet.

**App:** https://martinezvg.github.io/taller-de-punto/

## Qué hace

- **Diseñar:** pinta punto por punto en el delantero, la espalda y la manga. Lápiz, relleno, gotero, espejo, «igual atrás», deshacer.
- **Ver en 3D:** el diseño aparece al instante sobre la prenda, que se puede girar.
- **Estilo:** sin mangas, manga corta o larga; escote en V, redondo, cerrado o cuadrado; sisa, silueta y delantero abierto.
- **Motivos:** biblioteca de rombos, copos, estrellas, corazones, árboles y cenefas, sueltos o repetidos a lo ancho.
- **De foto a gráfico:** convierte una imagen en puntos, con tu paleta o con los colores de la imagen.
- **Modo tejer:** sigue el gráfico vuelta a vuelta, leído de derecha a izquierda, con avisos de sisas, escote y aumentos de manga.
- **Hebras largas:** marca en rojo los tramos que dejan hebras sueltas más largas que el máximo que elijas.
- **Lana:** estima metros, gramos y ovillos de cada color.
- **Proyectos:** guarda varios diseños en el navegador.
- **Compartir:** genera un enlace con el diseño dentro; quien lo abre recibe una copia.
- **Patrón en PDF:** portada con medidas, lana e instrucciones, y gráficos del delantero, la espalda y la manga.

Los diseños se guardan en el navegador de cada persona (localStorage); no hay servidor ni cuentas.

## Publicar cambios

Es un sitio estático servido con GitHub Pages desde `main` / raíz.
Al cambiar archivos, sube el número de `CACHE` en `sw.js` para que los celulares descarguen la versión nueva.

## Licencias de terceros

- [three.js](https://threejs.org) r128 — MIT (`vendor/THREE-LICENSE.txt`)
- [jsPDF](https://github.com/parallax/jsPDF) 2.5.1 — MIT (`vendor/JSPDF-LICENSE.txt`)
