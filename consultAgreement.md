### **Consult Agreement ** ###

Method to check if the client's agreement is active according to the supplied id.
```
#!java

public void consultarConvenio(@NotNull String guidConv, @NotNull String datos, @NotNull CallbackConsultAgreement callbackOlimpia)
```
It receives as parameters a String guidConv, String data, CallbackConsultAgreement listener.

## Parameters ## Parameter

Parameter | Type | Required | Description
------------------- | ------------- | ------------- | -------------
 guidConv | String | YES | Unique convention identifier
 data | String | SI | Additional data
 CallbackConsultAgreement | Callback | SI | Returns a List<ServicesConv> and ResponseTransaction.

Response: 

## Parameters ServicesConv## Parameter | Type | Description

Parameter | Type | Description
------------------- | ------------- | ------------- 
 idService | int | Service Id
 serviceName | String | ServiceName | Service Name
 typeService | String | Type of service   
 subType | String | String | Service subtype   
 captureLevel | int | CaptureLevel | CaptureLevel
 methodCapture | int | Identifies capture form
 continueProcess | bool | If continued when validating
 retries | int | Number of times it can be attempted
 waitRetries | int | Waiting time between retries  

```
#!java

ServicesOlimpia.getInstance().consultarConvenio(guidConv, datos, new OlimpiaInterface.CallbackConsultAgreement() {

                    @Override
                    public void onSuccess(boolean estado, List<ServiciosConv> serviciosConv) {
                        // Implementación
                    }

                    @Override
                    public void onError(boolean estado, RespuestaTransaccion transactionResponse) {
                         // Implementación

                    }
                }
        );
```