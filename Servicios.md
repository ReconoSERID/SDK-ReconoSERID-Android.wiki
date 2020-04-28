# **Servicios** #

## **LibraryReconoSer** ##


```
#!java

LibraryReconoSer.init(this, guidConv, datos);
```


Clase que inicializa el SDK, dagger y el singleton `ServicesOlimpia` desde se llamaran los servicios. Realizara un consultar convenio para poder guardar los servicios activos.


```
#!java

 public static void init(Application app, @NotNull String guidConv, @NotNull String datos) {
        sComponent = DaggerAppComponent.builder().appModule(new AppModule(app)).build();
        webService = ServicesOlimpia.getInstance();
        webService.initServer(guidConv, datos);
        context = app;
    }
```
## **ServicesOlimpia** ##

Singleton desde donde puedes llamar los servicios. Todos los metodos estan compuestos por un callback que te devolvera `onSuccess` y `onError`.

Para solicitar un servicio debes de llamar la instancia  `ServicesOlimpia.getInstance().nombre_del_convenio`


#### **onError** ####

Devuelve si la consulta no fue exitosa ya sea por los servicios de Olimpia o errores en la conexión.
Todo Objeto ``RespuestaTransaccion "EsExitosa" : false`` se devolvera en onError.

#### Parámetros RespuestaTransaccion  ####

Parámetro           | Tipo          |  Descripción
------------------- | ------------- | ------------- 
 esExitosa          | String        | Estado de respuesta
 errorTransaccion   | List         | Datos adicionales

#### Parámetros ErrorTransaccion  ####

Parámetro           | Tipo          |  Descripción
------------------- | ------------- | ------------- 
 codigo             | String        | Código de error
 descripcion        | String        | Descripción del error

#### **onSuccess** ####

Todo Objeto ``RespuestaTransaccion "EsExitosa" : true`` se devolvera en onSuccess. Y se devolvera un Objeto o un List<> segun el servicio.

## **Servicios** ##

* [**Consultar Convenio**](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/ConsultarConvenio)

* [**Enviar OTP**](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/EnviarOtp) 

* [**Validar OTP** ](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/Validar_OTP)

* [**Guardar Ciudadano**](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/Guardar_Ciudadano)

* [**Consultar Ciudadano**](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/Consultar_Ciudadno)

* [**Guardar Biometría**](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/Guardar_Biometria)

* [**Solicitar Preguntas Demograficas**](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/Solicitar_Preguntas)

* [**Validar Preguntas Demograficas**](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/Validar_Respuestas)

* [**Validar Biometría**](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/Validar_Biometria)

* [**Guardar Error Log**](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/Guardar_Error_log)

* [**Guardar Documento**](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/Guardar_Documento)

* [**Procesos**](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/Proceso)

