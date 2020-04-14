### **Guardar Biometría** ###

Método para guardar la información biométrica de un ciudadano.

```
#!java

public void guardarBiometria(@NotNull GuardarBiometriaIn guardarBiometriaIn, @NotNull CallbackSaveBiometry listener)
```

Recibe como paramteros

## Parámetros ##

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 GuardarBiometriaIn | Object        | SI            | Object con parametros requeridos
 CallbackSaveBiometry| Callback     | SI            | Retorna un GuardarBiometria y RespuestaTransaccion


## Parámetros GuardarBiometriaIn ##

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 GuidCiu            | String        | SI            | Identificación único del ciudadano
 IdServicio         | int           | SI            | Id del servicio
 SubTipo            | String        | SI            | Diferencia el servicio
 valor              | String        | SI            | Datos biométricos Base64
 formato            | String        | SI            | Tipo de formato de imagen
 datosAdi           | String        | SI            | Datos adicionales
 usuario            | String        | SI            | Usuario que guarda información

```
#!java

public GuardarBiometriaIn(String guidCiu,    //Identificación único del ciudadano
                          String idServicio, //Id del servicio
                          String subTipo,    //Diferencia el servicio
                          String valor,      //Datos biométricos Base64
                          String formato,    //Tipo de formato de imagen
                          String datosAdi,   //Datos adicionales
                          String usuario)    //Usuario que guarda información
```

y devuelve la clase GuardarBiometria

#### Parámetros GuardarBiometria ####

Parámetro           | Tipo          |  Descripción
------------------- | ------------- | ------------- 
 guidBio            | String        | Identificador único de biometría
 RespuestaTransaccion | List        | Respuesta de la transacción

```
#!java

public GuardarBiometria(String guidBio, RespuestaTransaccion respuestaTransaccion)
```

ej:


```
#!java

GuardarBiometriaIn guardarBiometriaIn = new GuardarBiometriaIn();
        guardarBiometriaIn.setGuidCiu(guidCiu);
        guardarBiometriaIn.setIdServicio("5");
        guardarBiometriaIn.setSubTipo(subtipo);
        guardarBiometriaIn.setFormato("JPG_B64");
        guardarBiometriaIn.setDatosAdi("");
        guardarBiometriaIn.setUsuario("test");
        guardarBiometriaIn.setValor(ImageUtils.getEncodedBase64FromFilePath(stringExtra));

        ServicesOlimpia.getInstance().guardarBiometria(guardarBiometriaIn, new OlimpiaInterface.CallbackSaveBiometry() {
            @Override
            public void onSuccess(GuardarBiometria saveBiometry) {
                //
            }

            @Override
            public void onError(RespuestaTransaccion transactionResponse) {
                //
            }
        });
```
[volver a servicios](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/Servicios)