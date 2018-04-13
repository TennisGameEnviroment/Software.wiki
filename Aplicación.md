Desarrollo de aplicación:
Se utilizó la librería robot de Java la cual nos permite realizar operaciones en sistema como usar el teclado, definiendo determinadas condiciones. Ya que el juego funciona con teclado debíamos simular las entradas para cada uno de nuestros sensores. El joystick se configuró para realizar el movimiento del jugador. Es importante tener en cuenta que el funcionamiento del robot varía dependiendo de la aplicación. Al simularlo en un block de notas se puede notar que la función de apretar teclas: keyPress, presiona y suelta la tecla una vez que se ordena SÓLO presionar a la frecuencia que tengamos definida en el microprocesador. Sin embargo en el juego funciona distinto, ya que si se ordena presionar este no soltará la tecla hasta que hagamos keyRelease. 
Resulta conveniente que en los juegos funcione de esta forma ya que de otro modo el movimiento del jugador no se hubiese visto continuo sino discreto y además la mezcla de distintas teclas que hacen movimientos específicos del tenis como shot corto o lob largo o hacia los lados no hubiese sido posible.
El acelerómetro se configuró para responder a cambios cortos en tiempo para ángulos de 30 grados en el eje Y y 45 grados para el eje X.
Para poder jugar es necesario determinar primero que juego vamos a correr para realizar el mapeo correspondiente. En nuestro caso:
w- Joystick arriba
s- Joystick Abajo
a – Joystick izquierda
d – Joystick derecha
k + abajo – acelerómetro hacia izquierda
k + derecha + abajo – acelerómetro hacia derecha.
L – acelerómetro hacia arriba 

Para poder correr el juego desde processing se debe poner la ruta del juego en el process builder lo que nos permite ejecutar aplicaciones que podrían por optimización de recursos poner en segundo plano nuestro código. Ejemplo:
      //try{
      //ProcessBuilder pb = new ProcessBuilder("C:\\Users\\ana teresa\\Desktop\\virtualtennis\\virtualtennis.exe");
      //pb.start();
      //}catch(Exception e)
      //{System.out.print(e);}

El ambiente creado puede controlar y mezclar movimientos de los sensores para crear mayores efectos y controles. Pero debido a los recursos de la PC en la que fue probada nos tuvimos que conformar que un juego de 1999.
