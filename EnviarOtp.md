### **Enviar OTP ** ###

Método que solicita al servidor él envió de una OTP, para la validación de
un correo o número móvil.

```
#!java

public void enviarOTP(@NotNull String guidCiudadano, @NotNull DatosOTP datosOTP, @NotNull CallbackSendOTP listener)
```

Recibe 
## Parámetros ##

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 guidCiudadano      | String        | SI            | Es el identificador único del ciudadano
 datosOTP           | Object        | SI            | Es una objeto que contiene los datos de la OTP
 CallbackSendOTP    | Callback      | SI            | Retorna un EnviarOTP y RespuestaTransaccion

DatosOTP


Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 tipoOTP            | String        | SI            | Es el identificador puede ser "MAIL" o "SMS"
 mensaje            | String        | SI            | Mensaje que se le envía al usuario


Recibe  `EnviarOTP` que es un `RespuestaTransaccion`

Ej:
```
#!java

DatosOTP datosOTP = new DatosOTP("SMS", "mensaje");
        ServicesOlimpia.getInstance().enviarOTP(guidCiudadano, datosOTP , new OlimpiaInterface.CallbackSendOTP() {
            @Override
            public void onSuccess(EnviarOTP sendOTP) {
               //
            }

            @Override
            public void onError(RespuestaTransaccion transactionResponse) {
                //
            }
        });
```

[volver a servicios](https://github.com/ReconoSERID/SDK-ReconoSerId-Android/wiki/Servicios)