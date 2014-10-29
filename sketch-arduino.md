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

Descarga o pacote _Zip_ coa última versión  dispoñible dende [este
sitio][ZIP01].

Localiza no teu sistema o directorio 'sketchbook' onde a contorna Arduino
garda os _sketches_. A configuración por omisión faino en -ToDo: buscar a ruta
por omisión ~/Arduino/sketchbook ?-

Descomprime o arquivo Escornabot-X.Y.zip e move o directorio 'Escornabot'
ao directorio 'sketches' do Arduino.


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
garda os _sketches_. A configuración por omisión faino en -ToDo: buscar a ruta
por omisión ~/Arduino/sketchbook ?-

Crea unha ligazón simbólica de nome 'Escornabot' no directorio 'sketchbook'
que apunte ao directorio 'Arduino' do proxecto. Seguindo as rutas propostas:

```
ln -s "~/Projects/Escornabot/Arduino" "~/Arduino/sketchbook/Escornabot"
```

Nota: se usas sistema privativo ou o sistema de arquivos non ten soporte para
ligazóns simbólicas terás que copiar o primeiro directorio 'Arduino' e
renomealo a 'Escornabot' dentro de 'sketchbook'.



[ZIP01]: #
[ARD01]: http://www.arduino.cc/download
[SWL01]: http://gl.wikipedia.org/Software_Libre
[GIT01]: http://github.com/brico-labs/Escornabot
