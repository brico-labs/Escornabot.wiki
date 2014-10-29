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
configuración e subir o novo _sketch_ compilado__ ao teu Escornabot.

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


[SKE01]: sketch-arduino