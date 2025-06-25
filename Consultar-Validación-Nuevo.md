```

+ Nueva Consultar Validacion - SDK 3.1.0

```
###Documentación para getConsultValidation (Android)###

**Método**

```

fun getConsultValidation(
    consultValidationIn: ConsultValidationIn,
    listener: CallbackConsultValidation
)
```

## Estructura de Entrada (ConsultValidationIn) ##

Parámetro JSON           | Nombre Kotlin          |  Tipo   |  Requerido   | Descripción  | Valor por defecto
------------------- | ------------- | ------------- | -------------  | -------------  | ------------- 
 clave/Clave       | clave | String?           | Sí   | Clave de consulta | ""
 CallbackConsultValidation | Callback           | SI            | Retorna un ConsultValidationOut y RespuestaTransaccion

