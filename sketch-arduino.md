# Sketch Escornabot para Arduino

## Requisitos

É necesario ter instalada a [contorna de desenvolvemento Arduino][ARD01]. 

As instruccións seguintes foron probadas en sistemas GNU/Linux, se usas
sistemas privativos procura cambiar canto antes a [Software Libre][SWL01].


## Descargar o código no teu ordenador

Podes descargar todo o proxecto e versións dende o repositorio Github ou, se
non eres desenvolvedor, tal vez prefiras unha versión en _formato .zip_ para
descargar e listo (recomendada para noveis).


### Sketch Arduino en formato zip

Descarga o pacote _tar.gz_ ou _Zip_ coa última versión  dispoñible dende [este
sitio][ZIP01].

Localiza no teu sistema o directorio 'sketchbook' onde a contorna Arduino
garda os _sketches_. A configuración por omisión faino en _~/sketchbook_ (no 
teu directorio de usuario).

Descomprime o arquivo Escornabot-X.Y.tar.gz e move o directorio 'Escornabot'
ao directorio 'sketches' do Arduino.

```
tar xzvf Escornabot-X.Y.tar.gz -C /tmp
mv /tmp/Escornabot-X.Y/Arduino ~/sketchbook/Escornabot
```


### Instalación dende Github

Esta opción de instalación é para os desenvolvedores e precisa de coñecementos
de _Git_. Mira a opción anterior se só queres por en marcha o teu
Escornabot.

Clona o repositorio nun directorio de traballo para o proxecto. Por exemplo en
`~/Projects/Escornabot`:

```
git clone http://github.com/brico-labs/Escornabot ~/Projects/Escornabot
```

Localiza no teu sistema o directorio 'sketchbook' onde a contorna Arduino
garda os _sketches_. A configuración por omisión faino en _~/sketchbook_ (no
teu directorio de usuario).

Crea unha ligazón simbólica de nome 'Escornabot' no directorio 'sketchbook'
que apunte ao directorio 'Arduino' do proxecto. Seguindo as rutas propostas:

```
ln -s "~/Projects/Escornabot/Arduino" "~/sketchbook/Escornabot"
```

Nota: se usas sistema privativo ou o sistema de arquivos non ten soporte para
ligazóns simbólicas terás que copiar o primeiro directorio 'Arduino' e
renomealo a 'Escornabot' dentro de 'sketchbook'.


## Compilación e carga no Arduino

Se tes seguido as instruccións, arranca o Arduino IDE (péchao primeiro se xa o 
tiñas aberto) e na opción de menú _File > Sketchbook_ aparecerá o -sketch
Escornabot_ que abrirá en solapas todos of ficheiros de código.

[![Apertura por sketchbook][SKE01]][FLI01]

Para **compilar** o código no Arduino:

 1. Asegúrate de que o tes conectado ao PC e escolle o porto de conexión en 
    **_Tools > Serial Port_**.
 2. Selecciona a placa Arduino que leva o teu Escornabot en **_Tools > Board_** 
    (probablemente _Arduino Pro Mini 5V ATmega328_).
 3. Compila o firmware en **_Sketch > Verify/Compile_**.
 4. Revisa as opcións hardware na solapa _Configuration.h_ coa axuda deste
    outro documento: [_Configuración do código do Escornabot_][CON01].
 5. Carga o firmware en **_File > Upload_**.

[![Compilación e carga en Arduino][SKE02]][FLI02]

**Importante**: Segundo como teñas configurado o teu hardware Escornabot 
(compoñentes e conexións), terás que revisar a configuración (punto 4.) 
antes de cargar o firmware no _Arduino_ do teu _Escornabot_.


[ZIP01]: https://github.com/brico-labs/Escornabot/releases
[ARD01]: http://www.arduino.cc/download
[SWL01]: http://gl.wikipedia.org/Software_Libre
[GIT01]: http://github.com/brico-labs/Escornabot
[SKE01]: https://farm8.staticflickr.com/7536/15043988164_e1ca5d4210_z.jpg
[FLI01]: https://www.flickr.com/photos/rafacouto/15043988164/
[SKE02]: https://farm8.staticflickr.com/7536/15478579458_15372b7d01_z.jpg
[FLI02]: https://www.flickr.com/photos/rafacouto/15478579458/
[CON01]: opcions-hardware-no-codigo
