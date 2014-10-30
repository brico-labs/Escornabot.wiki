# Configuración do código do Escornabot

O __código do programa está modularizado__ para soportar distintos tipos de
botoneiras, motores e outros extras. Antes de cargar o programa no
microcontrolador Arduino do teu Escornabot é preciso que configures os
módulos que vai utilizar o programa así como as súas capacidades.

Os módulos están ben separados de xeito que só se compilan os que o teu
Escornabot vai necesitar. Deste xeito, o preciado espazo de memoria que
dispón o chip do Arduino vai optimizado. Tamén permite escalar o
desenvolvemento dun xeito ordeado.

Pódense habilitar ou deshabilitar certas características dependendo da
construcción ou límites que se lle queran poñer. Lembra que __se cambias algún
compoñente de hardware ou o conexionado terás que revisar de novo a
configuración e [subir o novo _sketch_ compilado ao teu Escornabot][SUB01]__.

Para obter o código fonte, preparar a contorna para compilar o código e cargar
o programa ao Arduino do Escornabot, revisa 
_[Sketch Escornabot para Arduino][SKE01]_.

O arquivo onde se pode configurar o código é *__Configuration.h__*. Ábreo co
teu editor de textos preferido e revisa a configuración seguindo as seguintes
guías.


### Selección da maquinaria a usar

O Escornabot pode moverse gracias aos _engine_ que son as distintas

maquinarias que se poder utilizar. Por omisión, o código vén preparado para
funcionar coa maquinaria _EngineSteppers_.


#### EngineSteppers

-ToDo: incluir foto de Vacaloura con EngineSteppers-

-ToDo: activación e opcións-


#### EngineHBridge

-ToDo: incluir foto de Vacaloura con EngineHbridge-

-ToDo: activación e opcións-


### Selección da botoneira

#### ButtonSetDigital

-ToDo: incluir foto de Vacaloura con ButtonSetDigital-


#### ButtonSetAnalog

-ToDo: incluir foto de Vacaloura con ButtonSetAnalog-

#### ButtonSetBluetooth

-ToDo: incluir foto de Vacaloura con ButtonSetBluetooth -


### Uso da memoria EEPROM

Se queres que o Escornabot lembre o último programa executado logo dun
apagado tes que activar a opción do uso da memoria EEPROM.

```
// store configuration and program within internal EEPROM
#define USE_PERSISTENT_MEMORY true
```

Vén habilitada por omisión co que non terías que facer nada a non ser que
queras deshabilitar esta opción por calquera rara razón. Para facer isto
último substitúe onde pon _true_ por _false_.


### Cantidade de movementos a almacenar

O almacenamento dos movementos na memoria do Escornabot depende da
capacidade de memoria RAM do Arduino que leve. Se montas un Arduino con máis
memoria terás máis capacidade de almacenar movementos.

Para cambiar o límite de movementos modifica o número 100 por outro valor:

```
// memory capacity for program movements
#define MOVE_LIMIT 100
```

Podes variar este valor para obter máis movementos pero non podemos dicirche
onde está o límite con certeza porque depende de máis variables do programa.

Con todo, o valor por omisión de 100 movementos que propoñemos estará probado
nos Arduino cun mínimo de 2Kb (todos salvo LilyPad que ten 1Kb). Para os teus
cálculos, cada movemento ocupa un byte de memoria.

Ten en conta tamén a capacidade da memoria EEPROM do Arduino se queres que o
programa se garde entre apagados do Escornabot.


### Pausa despois de executar un movemento

Para marcar os pasos do programa pódese facer unha pequena pausa logo de cada
movemento e así deixar claro, especialmente cando se executa o mesmo movemento
seguido, que foron 2 ordes de movemento (pasos).

```
// milliseconds to pause after every movement
#define AFTER_MOVEMENT_PAUSE 300 
```

Por defecto vén configurado con 300 milisegundos de pausa. Pódese usar o valor 0
para que non se faga pausa.


### Tempo mínimo para a pulsación de botón

Para considerar un botón como pulsado é necesario que o fluxo de corrente estea
activo durante un pequeno intre. De non facelo así, prodúcese un efecto de moita
sensibilidade nas pulsacións do botón, mesmo as interferencias a nivel eléctrico
poderían facer que o botón fora activado sen ter sido pulsado.

```
// milliseconds after a button is considered as pressed
#define BUTTON_MIN_PRESSED 30
```

Por defecto vén configurado con 30 milisegundos. Non deberías ter que reconfigurar
esta opción se usas as botoneiras propostas.


### Zoador de tonos simples

Un zoador permite que o _Escornabot_ emita sons de tonos simples cando se producen 
[os distintos eventos][EVE01].

Para activalo é preciso configurar a variable _USE_BUZZER_ a _true_ (_false_ para
desactivar) e especificar coa variable _BUZZER_PIN_ a saída do Arduino ao que está
conectado físicamente.

```
// buzzer
#define USE_BUZZER true
#define BUZZER_PIN 10
```

Lembra que a saída Arduino para un zoador ten que ser de _[tipo PWM][PWM01]_, típicamente 
as saídas dixitais 3, 5, 6, 9, 10 e 11.



[SKE01]: sketch-arduino
[EVE01]: eventos-de-cambio-de-estado
[PWM01]: http://arduino.cc/en/pmwiki.php?n=Tutorial/SecretsOfArduinoPWM
[SUB01]: sketch-arduino