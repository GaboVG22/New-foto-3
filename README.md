# Editor de Mantel Inteligente

Aplicación web local para:

1. Cargar una foto de una mesa con mantel.
2. Seleccionar con polígono el área del mantel.
3. Hacer desaparecer el mantel, rellenando y suavizando la superficie con tono parecido a la mesa.
4. Aplicar un nuevo material (tela, lino, plástico, vidrio o una textura propia).
5. Pegar una segunda imagen ajustándola automáticamente a un segundo polígono de 4 puntos.

## Cómo usar

- Descomprime el ZIP.
- Abre `index.html` en Chrome, Edge o Firefox.

## Flujo principal

### Opción A: quitar mantel y poner uno nuevo
1. Carga la **imagen de mesa con mantel**.
2. En modo **Polígono del mantel**, marca el contorno.
3. Pulsa **Cerrar polígono**.
4. Pulsa **Desaparecer mantel**.
5. Ajusta **Suavizado de superficie**, **relleno** e **iteraciones** si quieres refinar.
6. Carga una textura o usa un preset.
7. Pulsa **Aplicar nuevo mantel**.

### Opción B: pegar otra imagen sobre la mesa u otra zona
1. Carga o pega una **imagen para superponer**.
2. Cambia a **Polígono de pegado**.
3. Marca **4 puntos** en sentido horario o antihorario.
4. Pulsa **Cerrar polígono**.
5. Pulsa **Pegar imagen ajustada**.

## Consejos

- Para mejores resultados de reconstrucción, usa **Suavizado de superficie** entre 75% y 95%.
- Para el pegado, intenta que los 4 puntos correspondan a esquinas reales del área destino.
- También puedes usar **Ctrl+V** para pegar una imagen desde el portapapeles.

## Limitaciones

- El pegado automático está optimizado para polígonos de 4 puntos.
- El relleno de mesa es una reconstrucción visual aproximada; funciona mejor cuando alrededor del mantel se ve bastante superficie de mesa.


## Corrección de carga de imágenes

Esta versión corrige el problema en que algunas fotos no se mostraban en el canvas, especialmente en móviles. Ahora la aplicación:

- carga imágenes con `URL.createObjectURL`, más estable para archivos grandes;
- normaliza cada imagen en un canvas interno antes de mostrarla;
- muestra mensajes de error si el formato no es compatible;
- incluye el botón **Redibujar imagen** para reconstruir las vistas si el navegador deja una ventana en blanco.

Formatos recomendados: JPG, PNG y WEBP. Algunos archivos HEIC/HEIF pueden no abrirse directamente en el navegador.
