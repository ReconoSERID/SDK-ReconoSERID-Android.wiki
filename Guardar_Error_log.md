### **Guardar log de Error** ###

Método para guardar log de error de la aplicación.


```
#!java

public void guardarlogError(@NotNull GuardarLogErrorIn guardarLogErrorIn, @NotNull CallbackSaveLogError listener)
```

Se envia como paramtero GuardarLogErrorIn y CallbackSaveLogError

## Parámetros ##

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 GuardarLogErrorIn  | String        | SI            | Datos a enviar
 CallbackSaveLogError | Callback    | SI            | Retorna un GuardarLogError y List<ErrorEntransaccion>

#### Parámetros GuardarLogErrorIn ####

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 guidConv           | String        | SI            | Identificador único del convenio
 texto              | String        | SI            | Texto descriptivo del mensaje de error
 componente         | String        | SI            | Nombre del componente del error
 usuario            | String        | SI            | Usuario que utiliza la aplicación

```
#!java

public GuardarLogErrorIn(String guidConv, //Identificador único del convenio
                         String texto, //Texto descriptivo del mensaje de error
                         String componente, //Nombre del componente del error
                         String usuario) //Usuario que utiliza la aplicación
```

y recibe GuardarLogError

#### Parámetros GuardarLogError ####

Parámetro           | Tipo          |  Descripción
------------------- | ------------- | ------------- 
 esExitosa          | boolea        | Estado de respuesta
 ErrorEntransaccion  | List         | Respuesta de la transacción

```
#!java

public GuardarLogError(boolean esExitosa, 
                       List<ErrorEntransaccion> errorEntransaccion) //Respuesta de la transacción
```
ej:


```
#!java

ServicesOlimpia.getInstance().guardarlogError(guardarLogErrorIn, new OlimpiaInterface.CallbackSaveLogError() {
            @Override
            public void onSuccess(GuardarLogError saveLogError) {
                //
            }

            @Override
            public void onError(List<ErrorEntransaccion> transactionResponse) {
                //
            }
        });
```
[volver a servicios](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/Servicios)