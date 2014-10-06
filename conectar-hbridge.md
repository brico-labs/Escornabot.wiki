# Conectar os motores H-Bridge ao Arduino

## Pins no controlador dos motores

A _ponte 'H' ([H-Bridge][HBR01])_ usa 6 conexións de Arduino para o control de
2 motores sinxelos de corrente continua. As conexións marcadas no chip H-Bridge 
teñen as seguintes funcións:

| Pin | Función                                |
|:---:|:---------------------------------------|
| IN1 | Move o motor A cara diante             |
| IN2 | Move o motor A cara atrás              |
| EN1 | Regula a velocidade do motor A (PWM)   |
| IN3 | Move o motor B cara diante             |
| IN4 | Move o motor B cara atrás              |
| EN2 | Regula a velocidade do motor B (PWM)   |

[![Esquema de conexión no H-Bridge L293D][ESQ01]][FLI01]

## Pins no Arduino

No Arduino, as liñas 'IN' pódense conectar en calquera pin de saída. As liñas
'EN' débense conectar en pins de saída PWM (_Pulse Width Modulation_).

A localización dos pins PWM depende do modelo de Arduino (consultar nos
modelos da [páxina oficial][ARD01] concreto) ainda que típicamente son os pins
3, 5, 6, 9, 10 e 11.

Esta podería ser unha correspondencia de conexións válida (de feito é a que
seguimos no código cos valores predeterminados):

| Pin Arduino | Pin H-Bridge |
|:-----------:|:------------:|
|      6      |      IN1     |
|      7      |      IN2     |
|      8      |      IN3     |
|      9      |      IN4     |
|     10      |      EN1     |
|     11      |      EN2     |

<!--IMAGES-->
[ESQ01]: https://farm4.staticflickr.com/3848/14983105479_7e900d03e4_z.jpg

<!--LINKS-->
[FLI01]: https://flic.kr/p/oQ1kfP
[HBR01]: http://en.wikipedia.org/wiki/H_bridge
[ARD01]: http://arduino.cc/en/Main/Products
