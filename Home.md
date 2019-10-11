# Experiencia Nº2 - Arduino paso 0

## Resumen
En la presente experiencia, se describen los pasos a seguir para la activación de un led y modificación de su ciclo de prendido y apagado mediante la utilización de una placa de Arduino y su respectiva programación, mediante la utilización de un ciclo "for" con la finalidad de retardar el ciclo durante un periodo dado.

## Metodología experimental
La experiencia da inicio con la explicación guiada por el profesor a cargo, donde se da a conocer la utilización del programa señalado (Arduino), para luego comenzar con el montaje, en donde se conecta la placa Arduino mediante el cable usb al computador y se arma una configuración basada en una protoboard, con un LED y una resistencia  conectados a la placa Arduino, como se muestra en la imagen (imagen 1), con la finalidad de únicamente encender el LED y comprobar las conexiones.

![](https://scontent-scl2-1.xx.fbcdn.net/v/t1.0-9/72480658_10221094503698548_6845621615724593152_n.jpg?_nc_cat=105&_nc_oc=AQmECCSISvBZdQiO9f_naX5Ys9tDED3WRomzt_CCVG1GwcGOQLSWPDcVKTX3U9K5Tcc&_nc_ht=scontent-scl2-1.xx&oh=60d26ae88e77ccdad6df03e18063360f&oe=5E2AA1FA)

Imagen 1.

Luego, con la implementación de un programa en la placa de Arduino, se genera un código, que tenga la capacidad de  encender y apagar el LED con un desfase seleccionado previamente y programado (en milisegundos) en el código inicial subido en la sección "code" dentro de una rama "secundaria" llamada "Primer código".

Una vez obtenida la operación de prendido y pagado del LED, se implementa ese programa dentro de un ciclo "for", con la finalidad de retratar y generar un desfase en el encendido y apagado de este mismo, de esta manera, el tiempo que demora en realizar la operación se hara cada vez mas pequeño o grande según se desee, y que para este caso se hará mas pequeño, dicho código con la inclusión del ciclo se encuentra dentro de la misma sección "code", pero esta dentro de la rama "master" llamada "Arduino".

A continuación se presenta el link del código y las modificaciones que sufrió 
https://github.com/fenarr18/Laboratorio-topicos---robotica/commit/bea97150946b3c64d85e3a591e8012432d971ade

Finalmente se implementa dentro del montaje experimental, específicamente en la protoboard, un potenciometro en conexión en serie, con la finalidad de disminuir y aumentar a la potencia lumínica que emitirá el LED como y cuando el usuario lo desee, entre el LED y la conexión dirigida a los terminales negativos de la protoboard, 

![](https://scontent-scl2-1.xx.fbcdn.net/v/t1.0-9/71758878_10221094451057232_8328555539634061312_n.jpg?_nc_cat=109&_nc_oc=AQmJxGx6AshlZM-ZcA5VmoMjYMBhxGHYCDAZ3MANdQ49e-9GiZ-dCcY3RmYM0MW8i80&_nc_ht=scontent-scl2-1.xx&oh=d94e8333ff01b81eef7c5a96dd144232&oe=5E1915CB)

Imagen 2.

A continuación se presenta esquemas eléctricos para cada uno de los circuitos descritos y trabajado en la experiencia. Donde la primera (imagen 3) corresponde al circuito donde se trabajo únicamente con la residencia y en el cual se conectó a tierra (GND) uno de las conexiones dirigidas al LED, y en serie su respectiva resistencia al pin 13, mientras que la segunda (imagen 4) corresponde a la segunda configuración, donde la conexión a tierra es la misma con la diferencia que entre las lineas se encuentra el potenciometro mencionado y una conexión en paralelo a la misma resistencia. 

![](https://scontent-scl2-1.xx.fbcdn.net/v/t1.0-9/73192119_10221095552964779_493168773654642688_n.jpg?_nc_cat=103&_nc_oc=AQmxH41TVKkdLg3XvEgcd0s86l6RCiGXibY81oDKm7wRn4bvucDEqs_syh9lMo0aQ7c&_nc_ht=scontent-scl2-1.xx&oh=d44f538177beea3bc814deacb5057c0d&oe=5E22B400)

Imagen 3

![](https://scontent-scl2-1.xx.fbcdn.net/v/t1.0-9/72289114_10221095549524693_8194738184190427136_n.jpg?_nc_cat=110&_nc_oc=AQkTfmCcTLMTcIJD-zuDmbu3d7iL9SX02d4TP2MS1IxUxnCYwgQ1IuyIdTpE1t3JPa8&_nc_ht=scontent-scl2-1.xx&oh=292113c42523d752469d2fb394855f29&oe=5E1AAAFB)

Imagen 4

## Preguntas planteadas
* ¿Qué es un LED?

Constituye un tipo especial de semiconductor, cuya principal característica es producir luz visible cuando la corriente eléctrica atraviesa el chip que lo polariza directamente.