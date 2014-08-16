Este instructivo solo funciona para sistemas operativos GNU/Linux, dado que los diccionarios se generan mediante scripts escritos en Bash.

Se explicará como construir el diccionario corrector para OpenOffice.org/LibreOffice 3.x o superior y para los productos Mozilla (Firefox, Thunderbird y otros).

En ambos casos, debes tener una copia del repositorio del proyecto.

1. Si nunca obtuviste una copia del repositorio, debes ejecutar el comando ```git clone https://github.com/sbosio/rla-es.git```. Si ya posees una copia local del proyecto, debes posicionarte en el directorio del repositorio y ejecutar el comando ```git pull``` para actualizar a los últimos cambios.

2. Debes posicionarte desde el terminal en el directorio ```rla-es/ortograf/herramientas/```. Si acabas de clonar el repositorio, debes ejecutar el comando ```cd rla-es/ortograf/herramientas/```.

## Diccionario corrector para OpenOffice.org/LibreOffice 3.x o superior
Los pasos para generar el diccionario corrector para OpenOffice.org/LibreOffice 3.x o superior debes ejecutar el comando

```./make_dict.sh --localizacion=es_ES```

La localización ```es_ES``` indica que se va a generar el diccionario en español para España. Si deseas generar el diccionario para otra región, debes especificar la localización correspondiente. Por ejemplo, para generar el diccionario para Argentina, la localización es ```es_AR```.

Una vez finalizada la ejecución del script se habrá creado el archivo ```es_ES.oxt```. Este archivo es una extensión para ambas suites ofimáticas y puedes proceder a instalarla. Para más información sobre como instalar extensiones en LibreOffice, lee esta [página de ayuda](https://help.libreoffice.org/Common/Extension_Manager/es).
