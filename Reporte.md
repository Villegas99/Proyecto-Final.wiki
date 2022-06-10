Proyecto Final
Descripción
Se diseño un juego en el que  se controle la posición de un objeto a través de un potenciómetro. El usuario podrá mover el objeto entre las dos líneas de un LCD con el objetivo de esquivar los obstáculos que presentan en el escenario.  
El juego tendrá una duración 1 minuto y 30 segundos; por cada segundo que transcurra del juego, el usuario gana 1 punto. En caso de chocar con un obstáculo se restara 1 punto, por cada 15 segundos de juego, el movimiento del escenario incrementa su velocidad. El factor multiplicativo con el que la velocidad del escenario se mueve, se muestra en la siguiente tabla:
![imagen](https://user-images.githubusercontent.com/57148339/172285718-40f48c80-5157-46d9-90a7-8ab9cd968380.png)

El factor multiplicativo de velocidad se usa para definir los puntos al jugador. Por ejemplo, para el tiempo de juego entre 15 y 29 segundos, los puntos al jugador por cada segundo son +2 y al chocar con un obstáculo son -2; del tiempo entre los 30 y 44 segundos, los puntos por cada segundo de
juego son +3 y al caer en un obstáculo son -3 y así sucesivamente.
Los puntos acumulados se mostraran al final del juego.
El potenciómetro para la manipulación del objeto en el juego, debe girar los 270o.
Al momento de comenzar el juego se reproduce una melodía, que aumentara su velocidad con el factor multiplicativo.

Material
LCD 16*2
Dos potenciómetros de 10k
Buzzer
Arduino Uno Atmega328p


Desarrollo
![imagen](https://user-images.githubusercontent.com/57148339/172295561-4d2a94df-c060-4291-84f5-d6f32caa46b0.png)

La primera que hicimos fue definir nuestros variables las cuales usaremos para controlar aspectos de nuestro juego; cabe recalcar nuestras variables en cuanto al diseño y coordenadas de los personajes; donde coorUp y coorDO donde ponemos las coordenadas donde se imprimirán los obstáculos; en Pattern1 ponemos el diseño de nuestros obstáculos los cuales serán fantasmas y Pattern2 ponemos el diseño de nuestro personaje el cual sera un tipo de pac-man el cual llamamos moon-man.

![imagen](https://user-images.githubusercontent.com/57148339/172299163-1fc03e7c-77f3-44ea-a335-2e1d35b76919.png)

Nuestro void CreateCustomCharacter es el que nos permitirá que se imprima nuestros diseños de personajes(fantasma y moon-man)

![imagen](https://user-images.githubusercontent.com/57148339/172299915-dd0e660e-fbc7-4a3a-b1d1-175c8c5983dc.png)

En el LCD_Init, hacemos que nuestro LCD inicialice nuestros diseños de personajes para no tener que llamar la función  CreateCustomCharacter cada vez que queramos imprimir nuestros personajes.

![imagen](https://user-images.githubusercontent.com/57148339/172966968-1157b3ad-76d2-4c8c-8fcf-9585af0fbd89.png)

Para esta practica usamos el Timer0; primero preguntamos si el GameStart es igual a 1; después tenemos nuestro código de para el sonido; para esto tenemos dos variables especificas: STimeCount y SBandera. Usando el código de la practica 4; prenderemos nuestro buzzer conectado en el pin B1, cuando STimeCount se igual que la frecuencia de la nota la cual se guarda en la variable "nota", y si la SBandera es 1; si ese SBandera es 2 apagaremos el buzzer. 

![imagen](https://user-images.githubusercontent.com/57148339/172967550-f77cfc6c-b66b-4f3f-b3bf-6b0a4bb270a6.png)

Para el movimiento utilizamos nuestras variables time_count y bandera, para la primera fase preguntamos si Seg es menor a 30 y time_count es menor 3000; esto para asegurarnos que lo haga los primero 30 segundos del juego. Para cuando la bandera esta en 0, primero 
Resultados.
Podemos observar los resultados en el siguiente link:
https://youtu.be/huG9ANS6aWQ  