### **Finalizar Proceso** ###

Método para finalizar el proceso de un ciudadano que se encuentra en la base de datos.

```
#!java

public void onFinishProcess(@NotNull String idProceso, @NotNull CallbackFinishProcess listener)
```

```
#!Kotlin

fun onFinishProcess(idProceso : String, listener: CallbackFinishProcess)
```

Parametros de entrada 

#### Parámetros ####

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 idProceso          | String        | SI            | Id asociado al proceso a finalizar
 CallbackFinishProcess | Callback   | SI            | Retorna un Boolean y RespuestaTransaccion

Retorna GetCitizenProcessOut

#### Parámetros Boolean ####

Parámetro           | Tipo          |  Descripción
------------------- | ------------- | ------------- 
 esExitosa          | Boolean       | Boolean que me indica si el finalizado del proceso ha quedado bien
 RespuestaTransaccion| Object       | Objeto que describe si el servicio fue o no consultado

Ej:

```
#!java

        ServicesOlimpia.getInstance().finishProcess(idProceso, new OlimpiaInterface.CallbackFinishProcess() {
            @Override
            public void onSuccess(Boolean esExitosa) {
                // Implementación 
            }

            @Override
            public void onError(RespuestaTransaccion transactionResponse) {
                // Implementación 
            }
        });
```

```
#!Kotlin
      
            ServicesOlimpia.getInstance()
                .finishProcess(idProceso, object : CallbackFinishProcess {
                    override fun onSuccess(esExitosa: Boolean) {
                        // Implementación 
                    }

                    override fun onError(respuestaTransaccion: RespuestaTransaccion) {
                        // Implementación 
                    }
                })
```

[volver a servicios](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/Servicios)