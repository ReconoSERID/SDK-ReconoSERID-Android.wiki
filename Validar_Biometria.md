### **Validar Biometria** ###

Método que valida la autenticidad de una biometría vs la que esta
guardada en la base de datos.

```
#!java

public void validarBiometria(@NotNull ValidarBiometriaIn validarBiometriaIn, @NotNull CallbackValidateBiometry listener)
```

Se recibe como parametros 


#### Parámetros ####

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 ValidarBiometriaIn | Object        | SI            | Datos a enviar
 CallbackValidateBiometry| Callback | SI            | Retorna un ValidarBiometria y RespuestaTransaccion


#### Parámetros ValidarBiometriaIn ####

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 guidCiudadano | String        | SI            | Identificador único del ciudadano
 idServicio    | Integer       | SI            | Id asociado al tipo de biometria a validar
 subTipo       | String        | SI            | Subtipo asociado al tipo de biometria a validar
 biometria     | String        | SI            | String en BASE64 que contiene la imagen a enviar
 formato       | String        | SI            | Tipo de formato de la imagen a enviar (JPG_B64 ó PNG_B64)

```
#!java

 public ValidarBiometriaIn(String guiCiudadano, //Es el identificador único del ciudadano
                           int idServicio,  //Identificador del servicio para la biometría requerida
                           String biometria,  //Es la biometría en base_64 
                           String formato)  //Es el formato en el cual está la biometría 
```

Y devuelve un ValidarBiometria

#### Parámetros ValidarBiometria  ####

Parámetro           | Tipo          |  Descripción
------------------- | ------------- | ------------- 
 esValido           | boolean       | Es la aceptación o no de la validación
 score              | String        | Es el puntaje máximo según la validación
 intentos      | Integer       | Cantidad de intentos realizados por el usuario
 RespuestaTransaccion| Object       | 

```
#!java

public ValidarBiometria(boolean esValido, //Es la aceptación o no de la validación
                        String score,  //Es el puntaje máximo según la validación
                        RespuestaTransaccion respuestaTransaccion)  //Respuesta de la transacción
```
ej:


```
#!java

 ValidarBiometriaIn data = new ValidarBiometriaIn();
        data.setGuiCiudadano(GuiCiudadano);
        data.setFormato("JPG_B64");
        data.setIdServicio(5);
        data.setBiometria(ImageUtils.convert64String(pathFace));

        ServicesOlimpia.getInstance().validarBiometria(data, new OlimpiaInterface.CallbackValidateBiometry() {
            @Override
            public void onSuccess(ValidarBiometria validateBiometry) {
                //
            }

            @Override
            public void onError(RespuestaTransaccion transactionResponse) {
                //
            }
        });
```

[volver a servicios](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/Servicios)