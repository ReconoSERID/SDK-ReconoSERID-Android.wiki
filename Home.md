# **ReconoSERID SDK** # 
```diff
+ Nuevas Mejoras
+ **ReconoSERID SDK**  
```

- [Marca Blanca](Marca%20Blanca)
- [Parametrizar Vistas](Parametrizar%20Vistas)
- [Accesibilidad Audio](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/Accesibilidad-%E2%80%90-Audio)

Es una librería de OlimpiaIT desde donde vas a poder llamar del SDK en modo BlackBox (Caja negra), el SDK permite el transito de la información de manera segura (cifrada) por medio de activación parametrizacion canal seguro en el convenio.

Se ha desarrollado una app desde donde puedes ver el funcionamiento de estos servicios.

![](https://private-user-images.githubusercontent.com/59934546/467185114-fc389c64-59ac-427f-bcaf-cd1429780016.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NTI3MDIzODQsIm5iZiI6MTc1MjcwMjA4NCwicGF0aCI6Ii81OTkzNDU0Ni80NjcxODUxMTQtZmMzODljNjQtNTlhYy00MjdmLWJjYWYtY2QxNDI5NzgwMDE2LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTA3MTYlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwNzE2VDIxNDEyNFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWU5MWQ5N2VhOTI1MThhYjc2YTkyNzYzN2E4YTkyMmE3ZjM2YjA1Yzc1ZTE3Yjk1ZDU3NDkzYzllNThjNmRkMDcmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.sbe1ZY3xe1M2lauBMLhxglKP8bPrmAnCdgv9jkOtCfo)

## **Requerimientos** ##
```diff
+ minSdkVersion 26
+ Soporte java versión 8
+ Nueva version SDK Android 
+ version anterior 3.3.31
```
```diff
- minSdkVersion 26
- Soporte java versión 8
- Nueva version SDK Android 
- Nueva Version 3.3.7
```
```diff
- minSdkVersion 26
- Soporte java versión 8
- version anterior 3.2.6.8
```
```diff
- minSdkVersion 26
- Soporte java versión 8
- version anterior 3.2.6
```
```diff
- minSdkVersion 26
- Soporte java versión 8
- version anterior 3.2.5.20
```
```diff
- minSdkVersion 26
- Soporte java versión 8 
- version anterior 3.2.5.1
```

```diff
- minSdkVersion 26
- Soporte java versión 8
- version anterior 3.2.1
```

```diff
- minSdkVersion 26
- Soporte java versión 8
- version anterior 3.1.7.19
```


```diff
 - minSdkVersion 22
 - Soporte java versión 8
 - version anterior 2.3.0.2
```
![](https://bitbucket-assetroot.s3.amazonaws.com/repository/xXjoGMq/2113925585-java8.PNG?AWSAccessKeyId=AKIA6KOSE3BNJRRFUUX6&Expires=1586798035&Signature=D1SK``````YUGTowbM1LC94heWkx9GB8U%3D)

* Permiso Internet
* Permiso Camera
* Permiso Teléfono
* Inicializar el SDK en Application

```diff
+ Nueva Version 3.3.31
#!Java

LibraryReconoSer.init(this, getApplicationContext(), "Identificador único de convenio", "");
```
   
```diff
#!Java

LibraryReconoSer.init(this, getApplicationContext(), "Identificador único de convenio", "Datos adicionales");
```

```diff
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



