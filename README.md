# Taller de punto

Editor de gráficos de colorwork (Fair Isle / jacquard) con vista previa 3D de chalecos y suéteres.
Funciona en el navegador del celular, se puede instalar ("Agregar a pantalla de inicio") y sirve sin internet.

**App:** https://martinezvg.github.io/taller-de-punto/

## Qué hace

- **Diseñar:** pinta punto por punto en el delantero, la espalda y la manga. Lápiz, relleno, gotero, espejo, «igual atrás», deshacer.
- **Ver en 3D:** el diseño aparece al instante sobre la prenda, que se puede girar.
- **Estilo:** sin mangas, manga corta o larga; escote en V, redondo, cerrado o cuadrado; sisa, silueta y delantero abierto.
- **Motivos:** biblioteca de rombos, copos, estrellas, corazones, árboles y cenefas, sueltos o repetidos a lo ancho.
- **De foto a gráfico:** convierte una imagen en puntos, con tu paleta o con los colores de la imagen. La imagen queda como una capa que se puede mover, agrandar desde las esquinas, voltear, recolorear o quitar, y se fija al dibujo cuando está lista.
- **Atajos en el computador:** Ctrl+Z deshace, Ctrl+Y o Ctrl+Shift+Z rehace (Cmd en Mac); las flechas mueven la imagen seleccionada y Supr la quita.
- **Modo tejer:** sigue el gráfico vuelta a vuelta, con las repeticiones agrupadas («repite estos 16 puntos × 5»), marcas de espalda y delantero, el elástico, los cierres y menguados de cada vuelta, y la dirección de lectura (en plano, las vueltas del revés van de izquierda a derecha).
- **Cuatro formas de tejer:** en redondo con puentes (lo tradicional en Fair Isle); en redondo y en plano desde la sisa; delantero y espalda por separado, cosidos al final; y desde el cuello hacia abajo (top-down), donde el gráfico se lee de arriba hacia abajo y los menguados pasan a ser aumentos. El cárdigan funciona en todas.
- **Silueta real:** la cintura entallada o la forma holgada se tejen con menguados y aumentos en los costados.
- **Hebras largas y colores:** marca en rojo los tramos que dejan hebras sueltas demasiado largas y las vueltas con más de 2 colores.
- **Lana:** estima metros, gramos y ovillos de cada color.
- **Proyectos:** guarda varios diseños en el navegador.
- **Compartir:** genera un enlace con el diseño dentro; quien lo abre recibe una copia.
- **Patrón en PDF:** materiales, montaje, elástico, cierres y menguados agrupados, mangas y terminación (puentes, hombros, cuello, sisas, tapetas y montaje de mangas, con los puntos a recoger calculados), más los gráficos de cada pieza.

Los diseños se guardan en el navegador de cada persona (localStorage); no hay servidor ni cuentas.

## Publicar cambios

Es un sitio estático servido con GitHub Pages desde `main` / raíz.
Al cambiar archivos, sube el número de `CACHE` en `sw.js` para que los celulares descarguen la versión nueva.

## Licencias de terceros

- [three.js](https://threejs.org) r128 — MIT (`vendor/THREE-LICENSE.txt`)
- [jsPDF](https://github.com/parallax/jsPDF) 2.5.1 — MIT (`vendor/JSPDF-LICENSE.txt`)
