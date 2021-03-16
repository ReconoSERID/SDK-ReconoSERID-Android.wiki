### **Consult Citizen** ###

Method to validate the status of a citizen, to determine what stage he/she is in, and what services he/she has completed.
stage he/she is in, and what services he/she has completed.

```
#!java

public void consultCitizen(@NotNull String guidCitizen, @NotNull CallbackConsultResident listener)
```

Input parameters 

#### Parameters ####

Parameter | Type | Required | Description
------------------- | ------------- | ------------- | -------------
 guidCitizen | String | SI | SI is the unique identifier of the citizen.
 CallbackConsultResident | Callback | Callback | YES | Returns a CitizenQuery and TransactionResponse

Return QueryCitizen

#### QueryCitizen Parameters ####

Parameter | Type | Description
------------------- | ------------- | ------------- 
 citizen | Object | The object that describes the citizen and the fields he/she has already filled in.
 status | List | List of the status object with the services tested in the system.
 responseTransaction | Object | Response of the transaction

```
#!java

public ConsultCitizen(Citizen citizen, //It is the object that describes the citizen and the fields that he/she has already filled out.
                          List<StatusCitizen> status, //It is a list of the status object with the services it tested in the system.
                          ResponseTransaction responseTransaction response) //Transaction response
```

## Parameters Citizen ## Parameter

Parameter | Type | Description
------------------- | ------------- | ------------- 
 GuidCiu | String | Service Id
 GuidConv | String | Unique Agreement Id
 DocumentType | String | Document Type  
 NumDoc | String | Document Number
 Email | String | Customer's email address
 CodPais | String | Country code
 Cell Phone | String | Mobile Phone Number
 DatosAdi | String | Additional data


```
#!java

public Citizen(String guidCiu, //Citizen identifier
                 String guidConv, //Unique identification of the agreement
                 String typeDoc, //Document type
                 String numDoc, //Document number
                 String email, //Customer email address
                 String codCountry, //Country code 
                 String cellphone, //Mobile phone number
                 String datosAdi) //Additional data
```


## Parameters StatusCitizen ## Parameter | Type | Description

Parameter | Type | Description
------------------- | ------------- | ------------- 
 service | String | is the name of the service
 boolean | Validation to know if the citizen used it.


```
#!java

public StatusCitizen(String service, boolean finished)
```

 
e.g.


```
#!java

ServicesOlimpia.getInstance().consultCitizen(GuidCitizen, new OlimpiaInterface.CallbackConsultResident() {
            @Override
            public void onSuccess(ConsultCitizen consultResident) {
                //
            }

            @Override
            public void onError(TransactionResponse transactionResponse) {
              //                
            }
        });
```

### **Consultar Ciudadano por Documento** ###

Método para devolver el guidCiudadano, enviando el documento

```
##Java

public void getSearchForDocument(@NotNull SearchForDocument searchId, @NotNull OlimpiaInterface.CallbackSearchForDocument listener)
```

Parámetros de entrada 

#### Parámetros ####

Parámetro | Tipo | Requerido | Descripción
------------------- | ------------- | ------------- | -------------
 searchId | SearchForDocument | SI | Objeto donde están los datos a enviar
 CallbackSearchForDocument| Callback | SI | Retorna un RespondSearchDocument y RespuestaTransaccion

#### SearchForDocument ####

Parámetro | Tipo | Requerido | Descripción
------------------- | ------------- | ------------- | -------------
 convenioGuid | String | SI | Convenio que se está utilizando
 numeroDocumento | String | SI | número del documento de la persona a consultar

Retorna RespondSearchDocument

#### Parámetros RespondSearchDocument ####

Parámetro | Tipo | Descripción
------------------- | ------------- | ------------- 
 guidCiudadano | Objeto | Es el guidCiudadano asociado al ciudadano
 respuestaTransaccion| Objeto | Respuesta de la transacción

```
 
y
```
#Java

ServicesOlimpia.getInstance().getSearchForDocument(idDocument, new OlimpiaInterface.CallbackSearchForDocument() {

            @Override
            public void onSuccess(RespondSearchDocument respondSearchDocument) {
                
            }

            @Override
            public void onError(RespuestaTransaccion transactionResponse) {
               
            }
        });
```

[volver a servicios](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/Services)