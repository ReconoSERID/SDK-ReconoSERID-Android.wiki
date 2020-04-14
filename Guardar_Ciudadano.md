### **Guardar Ciudadano** ###

Método para guardar la información del registro de un ciudadano.

```
#!java

public void guardarCiudadano(@NotNull CiudadanoIn guardarCiudadanoIn, @NotNull CallbackSaveResident listener)
```

Recibe 

#### Parámetros ####

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 CiudadanoIn        | Object        | SI            | Identificador único de convenio
 CallbackSaveResident  | Callback   | SI            | Retorna un GuardarCiudadano y RespuestaTransaccion


#### Parámetros CiudadanoIn  ####

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 guidCiu            | String        | SI            | Identificador del ciudadano
 guidConv           | String        | SI            | Identificador único de convenio
 tipoDoc            | String        |               | Tipo de documento
 numDoc             | String        |               | Número del documento
 email              | String        |               | Correo electrónico del cliente
 codPais            | String        |               | Código del país
 celular            | String        |               | Número de teléfono móvil
 datosAdi           | String        |               |Datos adicionales


```
#!java

 public CiudadanoIn(String guidCiu,   //Identificador del ciudadano
                    String guidConv, //Identificación única de convenio
                    String tipoDoc,  //Tipo de documento
                    String numDoc,  //Número del documento
                    String email,   //Correo electrónico del cliente
                    String codPais, //Código del país 
                    String celular,  //Número de teléfono móvil
                    String datosAdi) //Datos adicionales
```
 y devuleve una clase GuardarCiudadno

## Parámetros GuardarCiudadno ##

Parámetro           | Tipo          |  Descripción
------------------- | ------------- | ------------- 
 guidCiu            | String        |  Identificador único del ciudadano 
 primerNombre       | String        |  Primer nombre del ciudadano
 segundoNombre      | String        |  Segundo nombre del ciudadano   
 primerApellido     | String        |  Primer apellido del ciudadano   
 segundoApellido    | String        |  Segundo apellido del ciudadano
 vivo               | boolean       |  Indica si está vivo el ciudadano
 estadoDoc          | String        |  Estado del documento
 fechaExp           | String        |  Fecha de expedición del documento
 fechaNac           | String        |  Fecha de nacimiento del ciudadano 
 localizacion       | String        |  Usuario que guardó la información
 respuestaTransaccion| Object       |  Respuesta de la transacción

```
#!java

public GuardarCiudadano(String guidCiu,      //Identificador único del ciudadano 
                        String primerNombre,  //Primer nombre del ciudadano
                        String segundoNombre, //Segundo nombre del ciudadano
                        String primerApellido, //Primer apellido del ciudadano
                        String segundoApellido, //Segundo apellido del ciudadano
                        boolean vivo, //Indica si está vivo el ciudadano
                        String estadoDoc, //Estado del documento
                        String fechaExp, //Fecha de expedición del documento
                        String fechaNac, //Fecha de nacimiento del ciudadano
                        String localizacion, //Usuario que guardó la información
                        RespuestaTransaccion respuestaTransaccion) //Respuesta de la transacción
```

ej:
```
#!java

 CiudadanoIn ciudadano = new CiudadanoIn();
        ciudadano.setGuidConv(GuidConv); //Identificación única de convenio
        ciudadano.setGuidCiu(GuidCiu); //Identificador del ciudadano
        ciudadano.setTipoDoc(TipoDoc); //Tipo de documento
        ciudadano.setNumDoc(NumDoc); //Número del documento
        ciudadano.setEmail(Email); //Correo electrónico del cliente
        ciudadano.setCodPais(CodPais); //Código del país 
        ciudadano.setCelular(Celular); //Número de teléfono móvil
        ciudadano.setDatosAdi(DatosAdi); //Datos adicionales

        ServicesOlimpia.getInstance().guardarCiudadano(ciudadano, new OlimpiaInterface.CallbackSaveResident() {
            @Override
            public void onSuccess(GuardarCiudadano saveResident) {
                //
            }

            @Override
            public void onError(RespuestaTransaccion transactionResponse) {
                //
            }
        });
```

[volver a servicios](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/Servicios)