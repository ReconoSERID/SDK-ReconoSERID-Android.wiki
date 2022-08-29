### ** Consultar Validacion ** ###

Método para consultar una solicitud de validación

```
#!java

public void onGetConsultValidation(@NotNull ConsultValidationIn consultValidationIn, @NotNull CallbackConsultValidation listener)
```

```
#!Kotlin

fun onGetConsultValidation(consultValidationIn : ConsultValidationIn, listener: CallbackConsultValidation)
```

Parametros de entrada 

#### Parámetros ####

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 consultValidationIn       | ConsultValidationIn| SI            | Es una objeto que contiene los datos de la consulta de la validación
 CallbackConsultValidation | Callback           | SI            | Retorna un ConsultValidationOut y RespuestaTransaccion


## Parámetros ConsultValidationIn ##

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 clave              | String        | SI            | Clave del asesor que se entregó con las credenciales del convenio
 codigoCliente      | String        | Opcional      | Se recomienda que vaya vacío
 guidConv           | String        | SI            | Identificador del convenio 
 procesoConvenioGuid| String        | SI            | Identificador del proceso convenio 
 usuario            | String        | SI            | Nombre del asesor que se entregó con las credenciales del convenio


```
#!java

public ConsultValidationIn( String clave,    
                            String codigoCliente,
                            String guidConv,
                            String procesoConvenioGuid,                             
                            String usuario) 
                                   
```

```
#!Kotlin

fun ConsultValidationIn( clave : String,         
                         codigoCliente : String,
                         guidConv : String,
                         procesoConvenioGuid : String,                   
                         usuario : String)
                              
```


y  devuelve:

Parámetro           | Tipo          |  Descripción
------------------- | ------------- | ------------- 
 ConsultValidationOut    | Object        | Objeto que contiene la información de la consulta
 RespuestaTransaccion| Object       | Objeto que describe si el servicio fue o no consultado


#### Parámetros ConsultValidationOut ####

Parámetro           | Tipo          |  Descripción
------------------- | ------------- | ------------- 
 code               | Integer       | Código asociado a la consulta del servicio
 codeName           | String        | Descripción asociada a la consulta del servicio
 data               | Object        | Objeto que contiene la solicitud del ciudadano
 DataError          | Object        | Objeto que describe si el servicio fue o no consultado correctamente

#### Parámetros Data ####

Parámetro           | Tipo          |  Descripción
------------------- | ------------- | ------------- 
 estadoProceso      | Integer       | Devuelve 1- si es enrolamiento y 2 – si es validación 
 guidCiudadano      | String        | Devuelve el ciudadano creado
 procesoConvenioGuid| String        | Identificador del proceso
 url                | String        | Ruta de para la validación

```
#!java

public ConsultValidationOut( int code,        //Código asociado a la consulta del servicio
                             String codeName, //Descripción asociada a la consulta del servicio
                             Data data)       //Objeto que contiene la consulta de validación del ciudadano
                             DataError dataError)  //Objeto que describe si el servicio fue o no consultado correctamente
```

```
#!Kotlin

fun ConsultValidationOut(code: Integer,    //Código asociado a la consulta del servicio
                         codeName: String, //Descripción asociada a la consulta de validación del servicio
                         data: Data)       //Objeto que contiene la solicitud del ciudadano
                         dataError: DataError)  //Objeto que describe si el servicio fue o no consultado correctamente
```

Ej:
```
#!java


#!java

un ConsultValidationIn( clave : String,         
                         codigoCliente : String,
                         guidConv : String,
                         procesoConvenioGuid : String,                   
                         usuario : String)
                          
ConsultValidationIn consultValidationIn = new RequestValidationIn();
        consultValidationIn.setClave("clave"); 
        requestValidationIn.setCodigoCliente("");  //Se recomienda que vaya vacío
        requestValidationIn.setGuidConv("guidConv"); 
        requestValidationIn.setProcesoConvenioGuid("procesoConvenioGuid");  
        requestValidationIn.setUsuario("usuario");
       

        ServicesOlimpia.getInstance().getConsultValidation(consultValidationIn, new OlimpiaInterface.CallbackConsultValidation() {
            @Override
            public void onSuccess(ConsultValidationOut consultValidationOut) {
               //Implementación
            }

            @Override
            public void onError(RespuestaTransaccion transactionResponse) {
                //Implementación
            }
        });
```

```
#!Kotlin

    val consultValidationIn = ConsultValidationIn()
        consultValidationIn.clave("clave")    
        consultValidationIn.codigoCliente("")           //Se recomienda que vaya vacío
        consultValidationIn.guidConv("guidConv")    
        consultValidationIn.procesoConvenioGuid("procesoConvenioGuid")     
        consultValidationIn.usuario("usuario")                   
           
        ServicesOlimpia.getInstance()
                .getRequestValidation(consultValidationIn, object : CallbackConsultValidation {
                    override fun onSuccess(consultValidationOut: ConsultValidationOut) {
                        // Implementación 
                    }

                    override fun onError(respuestaTransaccion: RespuestaTransaccion) {
                        // Implementación 
                    }
                })
```

[volver a servicios](https://github.com/ReconoSERID/SDK-ReconoSerId-Android/wiki/Servicios)