# Solicitud Proceso #

Método para realizar la solicitud de un proceso por medio del número de identificación.

## **Nombre de la función** ##

@POST//SolicitudProceso

## Parámetros ##

Parámetro      | Tipo          |  Requerido    |  Descripción
-------------- | ------------- | ------------- | -------------
 guidConv      | String        | SI            | Identificador único de convenio
 asesor        | String        | SI            | Nombre asociado al asesor
 sede          | String        | SI            | Código numérico asociado a la sede asesor
 codigoCliente | String        | SI            | Código numérico asociado al asesor
 infCandidato  | String        | SI            | Nombre asociado al asesor
 finalizado    | boolean       | SI            | Indicador que indica actividad en el proceso
 ciudadano     | Object        | SI            | Estructura del objeto ciudadano
 -tipoDoc      | String        | SI            | Tipo de documento asociado al proceso
 -numDoc       | String        | SI            | Número de documento asociado al proceso
 -email        | String        | SI            | Email asociado al proceso
 -celular      | String        | SI            | Celular de documento asociado al proceso
 estado        | int           | SI            | 1 para guardar ciudadano, 2 para validarbiometria

### **Response Obtenido** ###

Con esta método se obtiene los siguientes datos del asesor: 

## Code 200 ##

Objeto         | Tipo          |  Descripción
-------------- | ------------- | ------------- 
 procesoConvenioGuid | String  | Identificador único del proceso del convenio
 guidCiu      | String        | Identificador del ciudadano 
 estadoProceso | int           | Identificador numérico del estado del proceso
 respuestaTransaccion | Object | Estructura del  objeto respuestaTransaccion
 -esExitosa    | Boolean       | Bandera que indica si la consulta fue exitosa
 -errorEntransaccion | Array/String        | Array que indica que tipo de errores se pueden obtener
 --codigo      | String        | Código numérico asociado al error
 --descripcion | String        | Descripción asociado al error
 


# Cancelar Proceso #

Método para realizar la cancelación de un proceso.

## **Nombre de la función** ##

@POST/CancelarProceso 

## Parámetros ##

Parámetro      | Tipo          |  Requerido    |  Descripción
-------------- | ------------- | ------------- | -------------
 guidConv      | String        | SI            | Identificador único de cada asesor
 asesor        | String        | SI            | Nombre asociado al asesor
 motivo        | String        | SI            | Motivo por el cual desea cancelar el proceso


### **Response Obtenido** ###

Con esta método se obtiene la respuesta de la cancelación: 

## Code | 200 ##

Objeto         | Tipo          |  Descripción
-------------- | ------------- | ------------- 
 respuestaTransaccion | Object        | Estructura del  objeto respuestaTransaccion
 -esExitosa     | Boolean        | Bandera que indica si la cancelación fue exitosa
 -errorEntransaccion | Array/String        | Array que indica que tipo de errores se pueden obtener
 --codigo | String        | Código numérico asociado al error
 --descripcion | String       | Descripción asociado al error

# Consultar Estado Proceso #

Método para realizar la consulta de los estados de los procesos.

## **Nombre de la función** ##

@POST//ConsultarEstadoProceso

## Parámetros ##

Parámetro      | Tipo          |  Requerido    |  Descripción
-------------- | ------------- | ------------- | -------------
 guidConv      | String        | SI            | Identificador único de convenio
 asesor        | String        | SI            | Nombre asociado al asesor
 fechaInicial  | String        | SI            | Fecha inicial asociada al proceso
 fechaFinal    | String        | SI            | Fecha final asociada al proceso

### **Response Obtenido** ###

Con esta método se obtiene los siguientes datos del asesor: 

## Code | 200 ##

Objeto         | Tipo          |  Descripción
-------------- | ------------- | ------------- 
 estados       | Array/String  | Estructura del  objeto datosProceso
 values        | Array/Object  | Estructura del  objeto values
 -date         | String        | Fecha en la que se encuentra el proceso
 -dataY        | Array/Integer | Array que contiene ca cantidad de estados de un proceso
 respuestaTransaccion | Object        | Estructura del  objeto respuestaTransaccion
 -esExitosa    | Boolean       | Bandera que indica si la consulta fue exitosa
 -errorEntransaccion | Array/String        | Array que indica que tipo de errores se pueden obtener
 --codigo      | String        | Código numérico asociado al error
 --descripcion | String        | Descripción asociado al error