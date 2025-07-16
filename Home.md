# **ReconoSERID SDK** # 
```diff
+ Nuevas Mejoras...
+ **ReconoSERID SDK**  
```

- [Marca Blanca](Marca%20Blanca)
- [Parametrizar Vistas](Parametrizar%20Vistas)
- [Accesibilidad Audio](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/Accesibilidad-%E2%80%90-Audio)

Es una librería de ReconoSERID desde donde vas a poder llamar servicios como consultar convenio, enviar OTP, verificar OTP y otros que se explicaran mas adelante.

Se ha desarrollado una app desde donde puedes ver el funcionamiento de estos servicios.

<img width="1677" height="2384" alt="image" src="https://github.com/user-attachments/assets/fc389c64-59ac-427f-bcaf-cd1429780016" />



## **Requerimientos** ##
```diff
+ minSdkVersion 22
+ Soporte java versión 8
+ version Actual 2.3.0.2
```
![](https://bitbucket-assetroot.s3.amazonaws.com/repository/xXjoGMq/2113925585-java8.PNG?AWSAccessKeyId=AKIA6KOSE3BNJRRFUUX6&Expires=1586798035&Signature=D1SK``````YUGTowbM1LC94heWkx9GB8U%3D)

* Permiso Internet
* Permiso Camera
* Permiso Teléfono
* Inicializar el SDK en Application

```diff
- minSdkVersion 26
- Soporte java versión 8
- Nueva version SDK Android 
- Nueva Version 3.0.0
```
   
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



