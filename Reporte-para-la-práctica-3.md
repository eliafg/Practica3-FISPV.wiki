# Introducción

El movimiento rotacional ocurre cuando una partícula (u objeto en este caso) se mueve con una trayectoria circular de tal forma que se pueda trazar una línea circular desde el objeto a un eje, llamado eje de rotación. Este movimiento tiene componentes angulares: desplazamiento, velocidad y aceleración, para este proyecto se manejará una función de posición de θ(_t_)= -1 -0.6 _t_ +0.25 _t²_ .

# Desarrollo

Para esta práctica, se definió una escena en GODOT y se adjuntaron a ella dos elementos clave, la rueda de la fortuna y un cuadro rojo, este último representará el movimiento dada por la función de posición θ(_t_). Además, se adjuntó el fondo para la escena y dos recuadros de texto, en los cuales se podrán leer los valores de _t_ y _θ_. 

![](https://i.imgur.com/Qc3ji2I.png)

Para la parte del código, se usó un acercamiento automático para la visualización de la trayectoria del cuadro rojo, es decir, de nula interacción con el usuario, ya que el cuadro comienza a moverse en cuanto se inicia el programa. Para poder incluir esto, se usó una técnica en Godot, la cual consiste en usar la función `_process(_delta)` para mandar a llamar a la función `rotacion(var a, var b)`, la cual es la encargada de mover nuestro objeto alrededor de la rueda de la fortuna.

Dentro de la función `rotacion(var a, var b)`, se suma 0.006 a t, la razón de por qué se suma tan poco es por la cantidad de veces que se invoca `_process(_delta)` depende de la cantidad de fotogramas con la que el proyecto sea ejecutado y visualizado en un monitor. En este caso, se cuenta con un monitor de 144Hz, por lo que 0.006 se acerca a 1 segundo tras ser sumado 144 veces. La función además necesita recibir 2 variables como parámetros, estos serían el objeto a desplazar y su eje de rotación (sobre lo que el objeto se desplazará), así que se envían la ruleta y el cuadro rojo respectivamente. La función redefine las coordenadas del cuadro rojo a partir de las de la ruleta y una suma en la que entra _θ_, este proceso se hace debido a que Godot se maneja en coordenadas rectangulares, por lo que se tiene que realizar la transformación de polares a rectangulares usando las ecuaciones _x = rcos(θ)_ y _y = rsin(θ)_ .

![](https://i.imgur.com/OWsCXwG.png)

# Conclusiones

El movimiento rotacional está presente en la naturaleza con una frecuencia bastante alta, por lo que estudiar su funcionamiento clave y entender más fenómenos físicos nos ayuda a plasmar mejor las ideas que uno quiera expresar y que además estas tengan una aproximación leal a la vida real, mostrando comportamientos físicos correctos y ofreciendo una experiencia divertida a partir de lo que se transmite.

[LINK PARA ACCEDER AL VÍDEO CON LA DEMOSTRACIÓN DEL PROGRAMA](https://www.youtube.com/watch?v=1yrA3Z_24H0)