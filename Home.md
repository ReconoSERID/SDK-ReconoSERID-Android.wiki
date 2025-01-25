# **ReconoSERID SDK** #

Es una librería de ReconoSERID desde donde vas a poder llamar servicios como consultar convenio, enviar OTP, verificar OTP y otros que se explicaran mas adelante.
Se ha desarrollado una app desde puedes ver el funcionamiento de estos servicios.

## **Requerimientos** ##

* minSdkVersion 22
* Soporte java versión 8

![](https://bitbucket-assetroot.s3.amazonaws.com/repository/xXjoGMq/2113925585-java8.PNG?AWSAccessKeyId=AKIA6KOSE3BNJRRFUUX6&Expires=1586798035&Signature=D1SKYUGTowbM1LC94heWkx9GB8U%3D)

* Permiso Internet
* Permiso Camera
* Permiso Teléfono
* Inicializar el SDK en Application

   
```
#!Java

LibraryReconoSer.init(this, getApplicationContext(), "Identificador único de convenio", "Datos adicionales");
```

```
#!Kotlin

LibraryReconoSer.init(this, applicationContext, "Identificador único de convenio", "Datos adicionales")
```

![](https://bitbucket-assetroot.s3.amazonaws.com/repository/xXjoGMq/3266264550-initSdk.jpg?AWSAccessKeyId=AKIA6KOSE3BNJRRFUUX6&Expires=1586798035&Signature=O90pwmHLG%2BNBd0KmoEgLSnYdWgc%3D)

## **Instalación** ##

[Guia Instalación](https://github.com/ReconoSERID/SDK-ReconoSerId-Android/wiki/Instalacion)

## **Métodos** ##
* [Servicios](https://github.com/ReconoSERID/SDK-ReconoSerId-Android/wiki/Servicios)
* [UI](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/UI-‐‐-Interfaces-del-SDK)
* [Documentos](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/Documentos)

## **Errores** ##
* [Tabla de Errores](https://github.com/ReconoSERID/SDK-ReconoSerId-Android/wiki/Codigos_Error)

## **Marca Blanca** ##

En este apartado se podrá customizar el SDK de acuerdo a la colorimetría del desarrollo, los puntos que se pueden customizar son:

- Cambio de coló botone primario y secundario por vista
- Cambio de color de los botones primarios y secundario por vista
- Cambio de logo por vista
- Cambio de color de fondo (NO VISTA DE CAMARA, SE MANTIENE FONDO BLANCO)
- Cambio color de texto mensajes por vista
- Cambio tamaño de letra de los textos por vista

Consideraciones a tener en cuenta:
- No se permite cambio tipo de fuente
- No se permite cambio fondo de la VISTA DE CAMARA, se mantiene fondo blanco tanto en documento como en facial

Implementación y ejemplo:
```
#!Kotlin


```