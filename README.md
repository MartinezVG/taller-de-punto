# Taller de punto

Editor de gráficos de colorwork (Fair Isle / jacquard) con vista previa 3D de un chaleco o suéter.

- Pinta punto por punto en una cuadrícula dividida en delantero, espalda y manga.
- El diseño aparece al instante sobre la prenda en 3D, que se puede girar.
- Estilos: escote (V, redondo, cerrado, cuadrado), sisa, silueta, delantero abierto y mangas cortas o largas.
- Tamaño y tensión en centímetros, paleta de lanas editable, espejo, relleno, gotero, deshacer.
- Se puede instalar en el celular ("Agregar a pantalla de inicio") y funciona sin internet.

Los diseños se guardan en el navegador de cada persona (localStorage).

## Publicar

Es un sitio estático: basta con activar GitHub Pages (Settings › Pages › Deploy from a branch › `main` / root).
Al cambiar archivos, sube el número de `CACHE` en `sw.js` para que los celulares descarguen la versión nueva.

Usa [three.js](https://threejs.org) r128 (licencia MIT, en `vendor/`).
