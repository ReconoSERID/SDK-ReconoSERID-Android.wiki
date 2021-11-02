### **Validar Recibo** ###

Método para validar un recibo de domicilio para ciudadanos mexicanos, para determinar por medio de un código QR sí el ciudadano que se está registrando es la persona a quien pertenece el recibo de domicilio que se está escaneando por medio de la cámara del dispositivo.

Los valores que retornan son unos porcentajes de validación que indican sí el ciudadano es quien realmente se está identificando, además de indicar si hubo un error cuando se realiza la petición del servicio.


```

#!java

public void consultCitizen(@NotNull ValidateReceiptIn validateReceiptIn, @NotNull CallbackValidationReceipt listener
```

```
#!Kotlin

fun onValidationReceipt(validateReceiptIn : ValidateReceiptIn, listener: CallbackValidationReceipt)
```

Recibe como paramteros

## Parámetros ##

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 ValidateReceiptIn | Object        | SI            | Object con parametros requeridos
 CallbackValidationReceipt| Callback     | SI            | Retorna un ValidateReceiptOut y RespuestaTransaccion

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

