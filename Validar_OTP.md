### **Validar OTP** ###

Método para realizar la validación de la OTP del servidor con la que
envió el ciudadano.

```
#!java

public void validarOTP(@NotNull String guidOTP, @NotNull String oTP, @NotNull CallbackValidateOTP listener)
```

Parametro de entrada 

## Parámetros ##

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 guidOTP            | String        | SI            | Es el identificador único de la OTP
 oTP                | String        | SI            | Es una cadena que contiene un código de verificación
 CallbackValidateOTP | Callback     | SI            | Retorna un ValidarOTP y RespuestaTransaccion

Recibe ValidarOTP

## Parámetros ValidarOTP ##

Parámetro           | Tipo          |  Descripción
------------------- | ------------- | ------------- 
 esValida           | boolean       |  Es la respuesta de la validación que se realizó con la OTP
 respuestaTransaccion| Object       |  Respuesta de la transacción


Ej:
```
#!java

ServicesOlimpia.getInstance().validarOTP(guidOTP, oTP, new OlimpiaInterface.CallbackValidateOTP() {
            @Override
            public void onSuccess(ValidarOTP validarOTP) {
                //
            }

            @Override
            public void onError(RespuestaTransaccion transactionResponse) {
                //
            }
        });
```
[volver a servicios](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/Servicios)