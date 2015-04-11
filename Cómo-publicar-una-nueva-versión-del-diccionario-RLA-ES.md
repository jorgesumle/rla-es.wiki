# Introducción #

La mayoría de este proceso sólo puede seguirse por miembros del proyecto con los permisos suficientes y cuentas en los sitios de extensiones de LibreOffice, OpenOffice y Mozilla. Por favor, para evitar duplicidades en esos sitios, no intentes llevar a cabo estos pasos por tu cuenta sin antes contactar con miembros de este proyecto y obtener respuesta nuestra en un plazo razonable.

# Lista de pasos para publicar una versión del diccionario RLA-ES para OpenOffice.org y LibreOffice #

* Se parte de una situación del diccionario en ortografia/palabras que se considera apta para publicar una nueva versión del diccionario.
* Descargar la última lista de sinónimos en http://openthes-es.berlios.de/ (este paso y los dos siguientes están en suspenso porque el sitio web citado ha desaparecido).
* Situar los archivos en sinonimos/palabras (o sinonimos, si no existe el directorio palabras).
* Ejecutar el script PHP sinonimos/herramientas/checkThesaurus.php en el directorio donde están los archivos de sinónimos recién descargados y extraídos. Este proceso elimina algunas inconsistencias de los archivos generados en la página oficial.
* Actualizar el número de versión y la fecha de descarga del fichero de sinónimos en los siguientes ficheros de la carpeta ortograf/docs: description.xml, package-description.txt, package-description_full.txt y README_base.txt.
* Actualizar el fichero changelog.txt en la misma carpeta con los cambios producidos más relevantes.
* Generar los OXT (OpenOffice.org versión 3) y ZIP (OO.org versión 2) de todas las variantes de idioma usando
ortograf/herramientas/make_dict.sh.
* Subir los archivos generados al área de ficheros del proyecto RLA-ES (tenemos que probar las funcionalidades de GitHub.com para este punto).
* Escribir en la [lista de localización de LibreOffice.org](https://wiki.documentfoundation.org/Development/Dictionaries, "updating dictionaries") anunciando la disponibilidad de los archivos (mejor en inglés y con CC a Andreas Timar).
* Escribir a la [lista L10n de OpenOffice.org](http://openoffice.apache.org/mailing-lists.html#localization-mailing-list-public) anunciando la disponibilidad de los archivos.
* Subir los OXT al [catálogo de extensiones de LibreOffice](http://extensions.libreoffice.org/extension-center/spanish-dictionaries).
* Subir los OXT al [catálogo de extensiones de OpenOffice.org](http://extensions.openoffice.org/en/search?query=Diccionario&sort_by=field_project_stats_year&sort_order=DESC).
