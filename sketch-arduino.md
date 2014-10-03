
# Sketch Vacalourabot para Arduino

## Requisitos

É necesario ter instalada a [contorna de desenvolvemento Arduino][ARD01]. 

As instruccións seguintes foron probadas en sistemas GNU/Linux, se usas
sistemas privativos procura cambiar canto antes a [Software Libre][SWL01].


## Descargar o código no teu ordenador

Podes descargar todo o proxecto e versións dende o repositorio Github ou, se
non eres desenvolvedor, tal vez prefiras unha versión en _formato .zip_ para
descargar e listo (recomendada para noveis).


### Sketch Arduino en formato zip

Descarga o pacote _Zip_ coa última versión  dispoñible dende [este
sitio][ZIP01].

Localiza no teu sistema o directorio 'sketchbook' onde a contorna Arduino
garda os _sketches_. A configuración por omisión faino en -ToDo: buscar a ruta
por omisión ~/Arduino/sketchbook ?-

Descomprime o arquivo Vacalourabot-X.Y.zip e move o directorio 'Vacalourabot'
ao directorio 'sketches' do Arduino.


### Instalación dende Github

Esta opción de instalación é para os desenvolvedores e precisa de coñecementos
de _Git_. Mira a opción anterior se só queres por en marcha a túa
Vacalourabot.

Clona o repositorio nun directorio de traballo para o proxecto. Por exemplo en
`~/Projects/Vacalourabot`:

```
git clone http://github.com/brico-labs/Vacalourabot ~/Projects/Vacalourabot
```

Localiza no teu sistema o directorio 'sketchbook' onde a contorna Arduino
garda os _sketches_. A configuración por omisión faino en -ToDo: buscar a ruta
por omisión ~/Arduino/sketchbook ?-

Crea unha ligazón simbólica de nome 'Vacalourabot' no directorio 'sketchbook'
que apunte ao directorio 'Arduino' do proxecto. Seguindo as rutas propostas:

```
ln -s "~/Projects/Vacalourabot/Arduino" "~/Arduino/sketchbook/Vacalourabot"
```

Nota: se usas sistema privativo ou o sistema de arquivos non ten soporte para
ligazóns simbólicas terás que copiar o primeiro directorio 'Arduino' e
renomealo a 'Vacalourabot' dentro de 'sketchbook'.


## Configurar a túa Vacalourabot

O __código do programa está modularizado__ para soportar distintos tipos de
botoneiras, motores e outros extras. Antes de cargar o programa no
microcontrolador Arduino da túa Vacalourabot é preciso que configures os
módulos que vai utilizar o programa así como as súas capacidades.

Os módulos están ben separados de xeito que só se compilan os que a túa
Vacalourabot vai necesitar. Deste xeito, o preciado espazo de memoria que
dispón o chip do Arduino vai optimizado. Tamén permite escalar o
desenvolvemento dun xeito ordeado.

Pódense habilitar ou deshabilitar certas características dependendo da
construcción ou límites que se lle queran poñer. Lembra que __se cambias algún
compoñente de hardware ou o conexionado terás que revisar de novo a
configuración e subir o novo _sketch_ compilado__ á túa Vacalourabot.

O arquivo onde se pode configurar o código é *__Configuration.h__*. Ábreo co
teu editor de textos preferido e revisa a configuración seguindo as seguintes
guías.


### Selección da maquinaria a usar

A Vacalourabot pode moverse gracias aos _engine_ que son as distintas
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

### Outras opcións

#### Uso da memoria EEPROM

Se queres que a Vacalourabot lembre o último programa executado logo dun
apagado tes que activar a opción do uso da memoria EEPROM.

```
// store configuration and program within internal EEPROM
#define USE_PERSISTENT_MEMORY true
```

Vén habilitada por omisión co que non terías que facer nada a non ser que
queras deshabilitar esta opción por calquera rara razón. Para facer isto
último substitúe onde pon _true_ por _false_.


#### Cantidade de movementos a almacenar

O almacenamento dos movementos na memoria da Vacalourabot depende da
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
programa se garde entre apagados da Vacalourabot.


[ZIP01]: #
[ARD01]: http://www.arduino.cc/download
[SWL01]: http://gl.wikipedia.org/Software_Libre
[GIT01]: http://github.com/brico-labs/Vacalourabot
