# **Interfaces del SDK** #

## **Documentos a escanear** ##

Las interfaces que posee el SDK para la lectura del documento y del rostro, re pueden realizar ya sea en JAVA o en KOTLIN.

Se debe tener en cuenta, que el SDK realiza el reconocimiento de rostro vivo, en el cual al activar la cámara (preferiblemente frontal) se le pide al usuario que realice los gestos sugeridos por el algoritmo, esto con el objetivo que sea un rostro vivo y no una imagen estática. Al detectar el rostro, el SDK indica que fue exitoso arrojando el path (dirección donde se encuentra la imagen del rostro detectado).

Así mismo que para la lectura de documentos, el SDK habilita la cámara trasera ya sea para leer anversos, reversos y barcode. Al detectar el documento, el SDK indica que fue exitoso arrojando el path (dirección donde se encuentra la imagen del documento detectado) junto con el OCR del respectivo documento, mientras que para la lectura del barcode, el SDK indica que tipo de barcode es y junto con la información respectiva del barcode. 

Para mayor información puede consultar los siguientes enlaces:

## **Métodos** ##
* [Biometría Facial](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/UI-Biometría-Facial)
* [Documentos](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/UI-Documentos-Anverso-y-Reverso)
* [Barcode](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/UI-Documentos-Barcode)
* [Marca Blanca](Marca%20Blanca)
* [Parametrizar Vistas](Parametrizar%20Vistas)

[volver](https://github.com/ReconoSERID/SDK-ReconoSerId-Android/wiki)
