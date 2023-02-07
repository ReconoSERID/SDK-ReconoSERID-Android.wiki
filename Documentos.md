# **Documentos** #

## **Documentos a escanear** ##

Singleton desde donde puedes obtener la información de los documentos escaneados. Todos las clases están habilitadas para procesos de lectura (get o read), escritura (set o write) y parcealizardo (@Parcelize).

Para solicitar una clase debes de llamar la instancia de la siguiente forma:  

```
#!java
//Se instancia el objeto dentro de la clase que desea implementar
private exampleDocument ExampleDocument = ExampleDocument.Companion.getInstance();
```

```
#!Kotlin
//Se instancia el objeto dentro de la clase que desea implementar
private val exampleDocument : ExampleDocument = ExampleDocument.getInstance()!!
```


## **Clases** ##

* [**ColombianOCR**](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/ColombianOCR)

* [**ColombianCitizenBarcode**](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/ColombianCitizenBarcode) 

* [**ColombianCCD**](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/ColombianCCD) 

## **Tipo de documento** ##

Obtener el tipo de documento y su respectiva cara (Anverso o Reverso) puede ser opcional, es decir no es tan relevante al momento de consumir un servicio adicional (ver [**Servicios**](https://github.com/ReconoSERID/SDK-ReconoSerId-Android/wiki/Servicios)) o consultar la data del documento a escanear, pero puede ayudarnos a saber que tipo de documento fue escaneado.

Singleton desde donde puedes obtener la información de los documentos escaneados. Todos las clases están habilitadas para procesos de lectura (get o read), escritura (set o write) y parcealizardo (@Parcelize).

Para solicitar una clase debes de llamar la instancia de la siguiente forma:  

```
#!java
//Se instancia el objeto dentro de la clase que desea implementar
private exampleDocument ExampleDocument = ExampleDocument.Companion.getInstance();
```

```
#!Kotlin
//Se instancia el objeto dentro de la clase que desea implementar
private val exampleDocument : ExampleDocument = ExampleDocument.getInstance()!!
```


