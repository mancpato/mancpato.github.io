---
layout: page
title: BasicRNA
permalink: /ia/suiterna/basicrna/
---

<img src="{{ site.baseurl }}/assets/images/ia/basicrna/portada.png" alt="Ocho de las veintidós páginas de BasicRNA: una neurona con su recta separadora, la red 2→4→1 con sus deslizadores, la misma red con una activación por neurona, la animación de un paso de retropropagación, la convolución con un filtro 3×3, la retropropagación en una CNN, una neurona recurrente leyendo una tira de píxeles y la retropropagación en el tiempo." width="700">

**BasicRNA** son veintidós páginas sueltas para las primeras clases sobre redes neuronales, una idea por página. Cada una es un archivo HTML único, sin dependencias y sin compilación: se abre con doble clic y dibuja con canvas 2D. Las veintidós comprueban sus cuentas antes de dibujar. Van en cinco bloques: redes (RNA), convolucionales (CNN), recurrentes (RNN), atención (ATTN) y transformer (TRANSF). El orden importa: cada página deja una pregunta que contesta la siguiente.

Las del primer bloque (RNA, páginas 1 a 4) son deliberadamente pobres en perillas. La frontera de ese bloque no es
que aquí no se entrene, sino que aquí no se configura. Las tres primeras
páginas no entrenan: el alumno mueve los parámetros a mano, uno a la vez, y ve
qué le pasa a la frontera. La cuarta entrena exponiendo un solo
hiperparámetro, la tasa de aprendizaje, que es el único cuyo efecto la
animación vuelve visible. Momento, tamaño de lote, épocas e inicialización se
quedan en TalleRNA. Si se abrieran aquí, la cuarta página ya sería TalleRNA.

- `RNA/1-Perceptron.html` — los tres parámetros del perceptrón: dos pesos giran la
  recta, el sesgo la desplaza.

  <img src="{{ site.baseurl }}/assets/images/ia/basicrna/1-Perceptron.png" alt="Perceptrón simple con dos pesos y un sesgo editables, mostrando la recta separadora sobre el conjunto de puntos." width="400">

- `RNA/2-EditParam.html` — red 2→4→1, diecisiete parámetros, disco contra anillo:
  la intuición ya no alcanza, y ese es el punto.

  <img src="{{ site.baseurl }}/assets/images/ia/basicrna/2-EditParam.png" alt="Red 2→4→1 con diecisiete deslizadores editables, clasificando un disco dentro de un anillo." width="400">

- `RNA/3-EditActivFun.html` — una función de activación por neurona, elegida con
  clic sobre el nodo entre seis.

  <img src="{{ site.baseurl }}/assets/images/ia/basicrna/3-EditActivFun.png" alt="Red 2→4→1 con una función de activación distinta asignada a cada neurona, elegida con clic sobre el nodo." width="400">

- `RNA/4-Backprop.html` — quién acomoda los diecisiete: un paso de retropropagación
  animado, con botones de ×10 y ×100.

  <img src="{{ site.baseurl }}/assets/images/ia/basicrna/4-Backprop.png" alt="Animación de un paso de retropropagación sobre la red 2→4→1, con botones para repetirlo ×10 y ×100." width="400">

Las cuatro del primer bloque comparten el mismo diagrama, los mismos doscientos puntos
partidos en 160 de entrenamiento y 40 de prueba, y el mismo sorteo con semilla,
para que todo el grupo abra el mismo tablero.

**Convolucionales (CNN), páginas 5 y 6.** Un filtro 3×3 que recorre la imagen (`CNN/5-Convolucion.html`, con la red ya entrenada) y la retropropagación que entrena ese filtro (`CNN/6-BackpropCNN.html`).

**Recurrentes (RNN), páginas 7 a 13.** Una neurona que recuerda u olvida (7), la recurrencia leyendo una tira de píxeles (8), su retropropagación en el tiempo (9), varias neuronas recurrentes y el lazo como matriz (10 y 11) y la celda LSTM con el camino del gradiente por la memoria (12 y 13).

**Atención (ATTN), páginas 14 a 19.** Consultar en lugar de guardar (14), consulta, clave y valor (15), posición (16), autoatención (17), varias cabezas (18) y cómo se entrena la atención (19).

**Transformer (TRANSF), páginas 20 a 22.** Del símbolo al vector (20), tres matrices desde el mismo vector (21) y la conexión residual con la normalización (22).

El README del repositorio tiene la lista completa, con una frase por página.

El repositorio se encuentra en [github.com/mancpato/BasicRNA](https://github.com/mancpato/BasicRNA).

{% include volver-seccion.html url="/ia/suiterna/" %}
