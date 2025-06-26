```diff

+ Nueva Consultar Validacion - SDK 3.1.0

```

###  Documentación para getConsultValidation (Android) ###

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
codigoCliente/CodigoCliente       | codigoCliente | String?           | Sí   | Código del cliente | ""
guidConv/GuidConv      | guidConv | String?           | No   | GUID del convenio | ""
procesoConvenioGuid/ProcesoConvenioGuid       | procesoConvenioGuid | String?           | No   | GUID del proceso de convenio | ""
usuario/Usuario       | usuario | String?           | Sí   | Usuario que realiza la consulta | ""

** Callback (CallbackConsultValidation) **

```

interface CallbackConsultValidation {
    fun onSuccess(response: ConsultValidationOut)
    fun onError(error: RespuestaTransaccion)
}
```

**Respuesta Exitosa (ConsultValidationOut)**

(Asumiendo estructura estándar)

* resultado: [Tipo de dato según respuesta] - Resultado de la validación

* respuestaTransaccion: RespuestaTransaccion - Estado de la operación


**Respuesta de Error (RespuestaTransaccion)**

* esExitosa: Boolean - false en caso de error

* errorEntransaccion: List<ErrorEntransaccion> - Detalles del error

**Ejemplo de Uso**

```

val consulta = ConsultValidationIn(
    clave = "CONSULTA_123",
    codigoCliente = "CLIENTE_X",
    usuario = "USER_001",
    guidConv = "conv-guid-456"
)

ServicesOlimpia.getInstance().getConsultValidation(consulta, object : CallbackConsultValidation {
    override fun onSuccess(response: ConsultValidationOut) {
        // Procesar resultado de validación
    }
    
    override fun onError(error: RespuestaTransaccion) {
        error.errorEntransaccion.firstOrNull()?.let {
            // Manejar error específico: it.codigo, it.descripcion
        } ?: run {
            // Manejar error genérico
        }
    }
})
```

### Notas Técnicas ###
1.**Campos Obligatorios:**

* Mínimo requerido: clave, codigoCliente y usuario
