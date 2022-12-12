# Descripción
El proyecto final de esta asignatura es un trabajo grupal que tiene temática libre. En esta página iré describiendo las distintas aportaciones que he realizado a lo largo de las clases de laboratorio.

El repositorio del proyecto original esta al final de esta página para ver una explicación más detallada.

Tras hacer un poco de "Brainstorm", se nos ocurrió salirnos de los robots comunes de ruedas que se ven tanto a la hora de hacer cualquier proyecto educativo y se nos ocurrió la idea de realizar un robot que simulase un movimiento de una serpiente. Tras buscar información en internet, comprobamos que mejor que simular el movimiento de una serpiente que repta por el suelo nos resultaría más fácil simular el movimiento de los gusanos al levantar su cuerpo del suelo para arrastrarse hacia adelante.

Lo siguiente sería diseñar un prototipo inicial en papel que describiese el movimiento de una manera abstracta y que se pudiese desarrollar más adelante. Así desarrollamos un primer prototipo que tendría nodos del cuerpo que se unirían unos a otros mediante servos que les dotarian de la rotación necesaria para moverse.

A continuación dividiriamos la idea principal en dos partes:
- La creación de las piezas que después se imprimirian en 3D
- El desarrollo del algoritmo que movería el conjunto de los nodos

A pesar de que todos los integrantes del grupo estuvimos presentes en todos los progresos de ambas partes, yo me centre más en el desarrollo del algortimo.

# Algoritmo de movimiento

El algoritmo que usaremos en el robot esta creado en C, en el lenguaje de programación que proporciona Arduino ya que esta placa será la que usaremos para manejar los servos. El algortimo se encarga de sincronizar los servos para que al doblar las articulaciones del robot, se generen huecos sobre la superficie del suelo y así desplazarse lentamente hacia adelante. Para conseguirlo hemos seguido varios pasos

## Referencias

Lo primero será establecer un punto de partida para todos los servos. Eso lo vemos en el programa calibrate, que lleva todos los servos al punto de partida inicial para que el robot se pueda montar facilmente y estén todos los servos inicialmente en el mismo sitio. Una vez calibrados, pondremos un límite superior y uno inferior. Dejaremos un rango de acción al servo de 135 grados, que será lo justo para que el robot haga bien la curva. El servo será capaz de subir hasta 45 grados mientras que podrá descender hasta menos 90 grados desde la posición inicial.

## Algoritmo

Una vez definido, podemos dividir el algoritmo en casos para conseguir una máquina de estados para cada servo en individual. Cada servo tendrá tres estados, el primero lo subirá de 0 a 45 grados, el segundo lo llevará de 45 grados a menos 90 y el tercero le llevará de menos 90 a 0 de nuevo. Después añadiremos un último estado en el que el servo se queda quieto.

Una vez definida la máquina de estados simplemente definiremos cuando hay que cambiar cada estado y el movimmiento de los servos en cada estado. Para cambiar de estado nos fijaremos en el servo justamente anterior, así cuando el primer servo cambie de estado, el segundo servo cambiará al estado que justo acaba de dejar el primero de ellos. Así nos aseguramos que solo haya un servo en cada estado y no se sobreponen unos encima de otros.

## Problemas encontrados

Tras hacer las primeras pruebas, comprobamos que los diseños estaban bien encaminados pero tenían algunos errores leves. Al no disponer de tiempo para volver a imprimir las piezas, tuvimos que añadir elementos extra para lograr la sostenibilidad esperada.

También nos encontramos con que al hacer pruebas con los servos, uno de ellos dejo de funcionar y tuvimos que adaptar nuestro algoritmo de cinco a cuatro servos.

Al intentar realizar los cambios, encontramos que a pesar de que el algoritmo era funcional, también era difícilmente expandible así que decidimos cambiar las variables que teníamos a arrays de variables y a modificar los servos de manera iterativa para que así el código fuese facilmente expandible en caso de añadir nuevos nodos en un futuro.

# Colaboradores
Github del proyecto : [SnakeRobot](https://github.com/Blancasr/Mecatronica-Proyecto)

[Víctor de la Torre Rosa](https://github.com/vdelatorre2019)

[Blanca Soria Rubio](https://github.com/Blancasr)