# ¿Te has perdido?
![](https://github.com/aigora/twE100_2122-te-has-perdido/blob/master/logo.png)

## Bienvenido
Te presentamos un juegos de laberintos muy intuitivo. Puedes elegir entre tres laberintos de distintos niveles de dificultad (fácil, medio, difícil) y jugar todas las veces que quieras.

## Objetivos iniciales
Nuestra idea para este trabajo era crear un juego simple y divertido, pero que también tuviese complejidad si el jugador la demandaba. Es por eso que decidimos hacer una interfaz muy minimalista, con unos controles muy simples, y que tuviera diferentes niveles de dificultad para que así el mismo juego se adaptase a la situación en la que el usuario decide jugarlo.

## Diagrama de flujo del programa
![](https://github.com/aigora/twE100_2122-te-has-perdido/blob/master/diagrama_de_flujo.png)

## Funcionamiento del programa
### Menú de inicio
Al iniciar el programa nos aparece en pantalla el menú principal del programa con cuatro opciones:

* (1)Iniciar sesión o registrarse, sin este paso no se podrá jugar.

* (2)Estadísticas de todos los jugadores. Siempre que juegues tus estadísticas quedarán reflejadas en este apartado.

* (3)Información. Aquí se refleja la información básica del laberinto, como los controles del juego.

* (0)Salir del juego.

![](https://github.com/aigora/twE100_2122-te-has-perdido/blob/master/Images/menu_inicio.png)

### Información sobre el laberinto
Si seleccionamos Información, nos aparece en pantalla toda la información sobre el uso del programa, y los principales controles para movernos por los laberintos. Además nos indica que podemos encontrarnos pistas a lo largo de los laberinto y que se indican con los caracteres '?' y '!'.

![](https://github.com/aigora/twE100_2122-te-has-perdido/blob/master/Images/informacion.png)

### Registrarse o iniciar sesión
Antes de empezar a jugar debes registrarte, para ello simplemente debes introducir un nombre y generar una contraseña. Después de generar la contraseña deberás iniciar sesión con la misma, para empezar a jugar y para volver a hacerlo después de completar un laberinto.

![](https://github.com/aigora/twE100_2122-te-has-perdido/blob/master/Images/registrarse_iniciarseion.png)

### Menú de laberintos
Una vez nos hemos registrado o iniciado sesión correctamente podremos acceder a los tres laberintos y elegir el que prefiramos. El nivel 1 será el fácil, el 2 el normal y el 3 el difícil.

![](https://github.com/aigora/twE100_2122-te-has-perdido/blob/master/Images/menu_laberintos.png)

### Encontraste la salida
Nos movemos por el laberinto pulsando las teclas w, a, s, d (minúsculas o mayúsculas), y si vemos una 'S' ahí se encuentra la salida. Vamos hacia ella, y a salir del laberinto nos aparece la indicación "Encontraste la salida!!" y el número de movimientos que hemos necesitado para salir del laberinto. 
Además el programa nos pregunta si queremos volver a jugar.

![](https://github.com/aigora/twE100_2122-te-has-perdido/blob/master/Images/encontraste_la_salida.png)

### Si desea volver a jugar
Una vez te rindes o encuentras la salida del laberinto, aparece un menú que te pregunta si quieres volver a jugar. Si decides volver a jugar, regresarás al menú de selección de laberintos, introduciendo otra vez tu contraseña.

![](https://github.com/aigora/twE100_2122-te-has-perdido/blob/master/Images/volver_a_jugar.png)

### Pistas
A medida que avanzamos dentro del laberinto nos encontraremos pistas que nos ayudaran a encontrar la salida, estando estas representadas por interrogaciones y exclamaciones. Las interrogaciones denotan que todavía estamos lejos de la salida, mientras que las exclamaciones están más próximas, lo cual es una pista en si. Cuando te cruces una pista aparecerá una notificación dando la información.

![](https://github.com/aigora/twE100_2122-te-has-perdido/blob/master/Images/pistas.png)

### Si nos rendimos
Si mientras estás dentro del laberinto decides rendirte, puedes escribir 0 para que así termine la partida. Después de esto aparecerá la opción de volver a jugar

![](https://github.com/aigora/twE100_2122-te-has-perdido/blob/master/Images/nos_rendimos.png)

### No volver a jugar
En el caso en el que al terminar decidas no volver a jugar, volverás al menú principal.

![](https://github.com/aigora/twE100_2122-te-has-perdido/blob/master/Images/no_volver_a_jugar.png)

### Estadísticas de los jugadores
En estadísticas nos aparecerá una lista con todos los jugadores y sus mejores resultados en cada uno de los laberintos, es decir, el menor número de movimientos en cada laberinto. Si no han jugado todavía a alguno de los laberintos el número de movimiento en ese laberinto es 10000.

![](https://github.com/aigora/twE100_2122-te-has-perdido/blob/master/Images/estadisticas.png)
