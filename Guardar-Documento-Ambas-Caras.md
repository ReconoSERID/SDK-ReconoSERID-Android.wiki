```diff
+ Nuevo Guardar Documento Ambas Caras - SDK 3.1.0
```

### ** Guardar Documento Ambas Caras ** ###

Método para guardar la información del documento, donde se almacenan ambas caras del documento

```

#!swift

public func saveDocumentBothSides(request: DocumentRequest, completionHandler: @escaping (DocumentBothSidesResponse?, ErrorEntransaccion?) -> ())
```

#### Parámetros ####

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 DocumentRequest       | Object | SI            | Objeto que contiene los datos del almacenamiento del documento
 CallbackDocumentoAmbasCaras | Object           | SI            | Retorna un DocumentBothSidesResponse y ErrorEntransaccion


### Parámetros `DocumentRequest`

| **Parámetro**       | **Tipo** | **Requerido** | **Descripción**                                                                 |
|---------------------|----------|---------------|----------------------------------------------------------------------------------|
| `guidProcesoConvenio` | String   | **Sí**        | Identificador del proceso                                                       |
| `guidCiu`            | String   | **Sí**        | Identificador del ciudadano creado                                              |
| `anverso`            | Object   | **Sí**        | Información asociada al anverso del documento                                   |
| `reverso`            | Object   | **Sí**        | Información asociada al reverso del documento                                   |
| `datosAdi`           | String   | **Sí**        | Tipo de documento a almacenar (CC, CE, TI, etc.)                                |
| `usuario`            | String   | **Sí**        | Nombre del asesor que se entregó con las credenciales del convenio              |
| `trazabilidad`       | Object   | Opcional      | Trazabilidad del dispositivo que envía la información (opcional)                |
| `logsOcrbarcode`     | Object   | **Sí**        | Logs asociados al anverso, reverso y barcode del documento                      |


### Parámetros Anverso

| Parámetro | Tipo   | Requerido | Descripción                          |
|-----------|--------|-----------|--------------------------------------|
| formato   | String | SI        | Tipo de formato de imagen (JPG o PNG)|
| valor     | String | SI        | Datos biométricos Base64             |

### Parámetros Reverso

| Parámetro | Tipo   | Requerido | Descripción                          |
|-----------|--------|-----------|--------------------------------------|
| formato   | String | SI        | Tipo de formato de imagen (JPG o PNG)|
| valor     | String | SI        | Datos biométricos Base64             |

### Parámetros Trazabilidad

| Parámetro        | Tipo   | Requerido | Descripción                                        |
|------------------|--------|-----------|----------------------------------------------------|
| tiempo           | Int    | NO        | No aplica, enviar en '0'                          |
| ip               | String | NO        | Dirección IP pública, de la cual proviene la petición |
| resolución       | String | NO        | Resolución de la pantalla del dispositivo móvil   |
| navegador        | String | NO        | No aplica, enviar ""                              |
| versionNavegador | String | NO        | No aplica, enviar ""                              |
| device           | String | NO        | Enviar la palabra "iOS"                           |
| userAgent        | String | NO        | No aplica, enviar ""                              |

### Parámetros LogsOcrBarcode

| Parámetro         | Tipo   | Requerido | Descripción                                      |
|-------------------|--------|-----------|--------------------------------------------------|
| logOcrAnverso     | Object | SI        | Los asociados al OCR anverso del documento       |
| logOcrReverso     | Object | SI        | Los asociados al OCR reverso del documento       |
| logBarcodeReader  | Object | SI        | Los asociados al OCR barcode del documento       |

### Parámetros LogOcrItem (Anverso/Reverso)

| Parámetro           | Tipo   | Requerido | Descripción                               |
|---------------------|--------|-----------|-------------------------------------------|
| ciudadanoGuid       | String | SI        | Identificador del ciudadano               |
| numeroDocumento     | String | SI        | Tipo de documento a almacenar (CC, CE, TI, etc) |
| primerNombre        | String | SI        | Primer nombre del solicitante             |
| segundoNombre       | String | SI        | Segundo nombre del solicitante            |
| primerApellido      | String | SI        | Primer apellido del solicitante           |
| segundoApellido     | String | SI        | Segundo apellido del solicitante          |
| sexo                | String | SI        | Género del solicitante                    |
| rh                  | String | SI        | RH del solicitante                        |
| fechaNacimiento     | String | SI        | Fecha de nacimiento del solicitante       |
| fechaExpedicionDoc  | String | SI        | Fecha de expedición del documento         |
| idAnversoReverso    | Int    | SI        | ID del anverso-reverso del documento      |
| estadoOcr           | Int    | SI        | Estado del OCR del documento              |
| estadoBarcode       | Int    | SI        | Estado del barcode del documento          |


### Parámetros LogBarcodeReader

| Parámetro          | Tipo   | Requerido | Descripción                                                        |
|--------------------|--------|-----------|--------------------------------------------------------------------|
| id                 | Int    | SI        | Identificador del proceso                                          |
| ciudadanoId        | Int    | SI        | Identificador del proceso                                          |
| numeroDocumento    | String | SI        | Es el número de documento del solicitante                          |
| primerNombre       | String | SI        | Primer nombre del solicitante                                      |
| segundoNombre      | String | SI        | Segundo nombre del solicitante                                     |
| primerApellido     | String | SI        | Primer apellido del solicitante                                    |
| segundoApellido    | String | SI        | Segundo apellido del solicitante                                   |
| sexo               | String | SI        | Género del solicitante                                             |
| rh                 | String | SI        | RH del solicitante                                                 |
| fechaNacimiento    | String | SI        | Fecha de nacimiento del solicitante                                |
| fechaExpedicionDoc | String | SI        | Fecha de expedición del documento                                  |
| biometriaGuid      | String | SI        | Identificador único de biometría (se puede obtener del response)   |
| procesoConvenioId  | Int    | SI        | No aplica, enviar en '0'                                           |
| provider           | Int    | SI        | No aplica, enviar en '0'                                           |
| createdAt          | String | SI        | Fecha de creación del servicio (Formato YYYY-MM-DD)                |
| updateAt           | String | SI        | Fecha de actualización del servicio (Formato YYYY-MM-DD)           |


### Parámetros DocumentBothSidesResponse

| Parámetro   | Tipo   | Descripción                                                       |
|-------------|--------|-------------------------------------------------------------------|
| datos       | Object | Objeto con la información resumida del almacenamiento de documentos |
| guidBioAnv  | String | Identificador del documento Anverso                               |
| guidBioRev  | String | Identificador del documento Reverso                               |
| anvExitoso  | Bool   | Validación exitosa del Anverso                                    |
| revExitoso  | Bool   | Validación exitosa del Reverso                                    |
| anvMensaje  | String | Mensaje de la validación del Anverso                              |
| revMensaje  | String | Mensaje de la validación del Reverso                              |
| esExitosa   | Bool   | Campo para confirmar si fue exitosa o no                          |



### Parámetros Datos

| Parámetro  | Tipo     | Descripción                                                         |
|------------|----------|---------------------------------------------------------------------|
| Data       | Object   | Objeto que contiene la solicitud del ciudadano                      |
| OcrList    | [Object] | Información listada del OCR del documento                           |
| BarcodeList| [Object] | Información listada del Barcode del documento (si lo tiene)         |
| MrzList    | [Object] | Información listada del MRZ del documento (si lo tiene)             |


### Parámetros Data

| Parámetro           | Tipo    | Descripción                                                  |
|---------------------|---------|--------------------------------------------------------------|
| documentTypeDesc    | String  | Descripción del tipo de documento                           |
| documentType        | String  | Tipo de documento almacenado ( CC, CE, TI, etc)             |
| class               | String  | Clase de documento almacenado ( CC, CE, TI, etc)            |
| subTipo             | String  | Subtipo de documento almacenado                             |
| numeroDocumento     | String  | Número de documento almacenado del ciudadano               |
| primerNombre        | String  | Primer nombre del solicitante                              |
| segundoNombre       | String  | Segundo nombre del solicitante                             |
| primerApellido      | String  | Primer apellido del solicitante                            |
| segundoApellido     | String  | Segundo apellido del solicitante                           |
| nombreCompleto      | String  | Nombre completo del solicitante                            |
| sexo                | String  | Genero del solicitante                                     |
| rh                  | String  | RH del solicitante                                          |
| lugarNacimiento     | String  | Lugar de nacimiento del solicitante                        |
| isoCode             | String  | Código ISO del documento (si aplica)                       |
| mrzCode             | String  | Código MRZ del documento (si aplica)                       |
| edad                | Integer | Edad del solicitante                                       |
| país                | String  | País de referencia del número de teléfono del solicitante  |
| numeroPersonal      | String  | Número personal del solicitante                            |
| claveElector        | String  | Clave elector del solicitante (si aplica)                  |
| ocrNumber           | String  | Número del OCR del documento del solicitante (si aplica)   |
| codigoCic           | String  | Código del cliente asociado del ciudadano creado           |
| numeroEmision       | String  | Número de emisión de la solicitud                          |
| fechaDeRegistro     | String  | Fecha de registro de la emisión                            |
| fechaNacimiento     | String  | Fecha de nacimiento del solicitante                        |
| fechaExpedicionDoc  | String  | Fecha de expedición del documento                          |
| fechaExpiracionDoc  | String  | Fecha de expiración del documento (si aplica)              |


### Parámetros OcrList

| Parámetro    | Tipo   | Descripción                                      |
|--------------|--------|--------------------------------------------------|
| idType       | String | Tipo de documento almacenado ( CC, CE, TI, etc) |
| documentType | String | Descripción del tipo de documento               |
| valor        | String | Valor del OCR                                   |


### Parámetros BarcodeList

| Parámetro    | Tipo   | Descripción                                      |
|--------------|--------|--------------------------------------------------|
| idType       | String | Tipo de documento almacenado ( CC, CE, TI, etc) |
| documentType | String | Descripción del tipo de documento               |
| valor        | String | Valor del BarcodeList                           |


### Parámetros MrzList

| Parámetro    | Tipo   | Descripción                                      |
|--------------|--------|--------------------------------------------------|
| idType       | String | Tipo de documento almacenado ( CC, CE, TI, etc) |
| documentType | String | Descripción del tipo de documento               |
| valor        | String | Valor del MrzList                               |



### Parámetros ErrorEntransaccion

| Parámetro   | Tipo   | Requerido | Descripción                 |
|-------------|--------|-----------|-----------------------------|
| codigo      | String | SI        | Código del error            |
| descripcion | String | SI        | Descripción del error       |
| data        | Object | SI        | Datos en detalle del error  |



### Parámetros ErrorResponse (data)

| Parámetro | Tipo   | Requerido | Descripción               |
|----------|--------|-----------|---------------------------|
| Data     | String | SI        | Datos del error           |
| Code     | String | SI        | Código del error          |
| CodeName | Object | SI        | Nombre del código de error|



### Parámetros DataError (Data)

| Parámetro | Tipo   | Requerido | Descripción       |
|-----------|--------|-----------|-------------------|
| Mesage    | String | SI        | Mensaje del error |



**Ejemplo de implemetanción**

```

#!swift
        let anverso = Anverso(valor: "valor", formato: "formato")
        let reverso = Reverso(valor: "valor", formato: "formato")
        
	if let logsOcrBarcode = documentReaderViewController?.getLogOcrBarcode(biometricsGuid: guidBio) {
            let request = DocumentRequest(guidProcesoConvenio: "guidProcesoConvenio",
                                          guidCiu: "guidCiu",
                                          anverso: anverso,
                                          reverso: reverso,
                                          datosAdi: "datosAdi",
                                          usuario: "usuario",
                                          trazabilidad: nil,
                                          logsOcrbarcode: logsOcrBarcode)
          
            ServiciosOlimpia.sharedInstance.saveDocumentBothSides(request: request) { response, error in
                  //Implementación
            }
        }

```

[home](https://github.com/ReconoSERID/SDK-ReconoSerId-Android/wiki)


### **Documentación para getSaveDocumentSides** ###


**Descripción**


Método para guardar y procesar ambos lados (anverso y reverso) de un documento de identidad, con capacidad para manejar datos adicionales, trazabilidad y configuraciones especiales.


**Estructura de Entrada (SaveDocumentSidesIn)**

### Propiedades Principales

| Parámetro JSON                          | Nombre Kotlin         | Tipo      | Requerido | Descripción                          |
|----------------------------------------|------------------------|-----------|-----------|--------------------------------------|
| anverso/Anverso                         | `anverso`              | Anverso   | Sí        | Datos del frente del documento       |
| reverso/Reverso                         | `reverso`              | Reverso   | Sí        | Datos del dorso del documento        |
| guidProcesoConvenio/GuidProcesoConvenio| `guidProcesoConvenio`  | String    | Sí        | ID del proceso de convenio           |
| guidCiu/GuidCiu                         | `guidCiu`              | String    | Sí        | ID único del ciudadano               |
| usuario/Usuario                         | `usuario`              | String    | Sí        | Usuario que realiza la operación     |


### Propiedades Adicionales

| Parámetro JSON                                   | Nombre Kotlin             | Tipo             | Descripción                                    |
|--------------------------------------------------|----------------------------|------------------|------------------------------------------------|
| datosAdi/DatosAdi                                | `datosAdi`                 | String           | Datos adicionales en formato JSON              |
| trazabilidad/Trazabilidad                        | `trazabilidad`             | Trazabilidad     | Metadata del proceso                           |
| logsOcrbarcode/LogsOcrbarcode                    | `logsOcrbarcode`           | LogsOcrbarcode   | Resultados de OCR y códigos de barras          |
| configuracionEspecial/ConfiguracionEspecial      | `configuracionEspecial`    | List<String>     | Configuraciones especiales del proceso         |



**Callback (CallbackSaveDocumentSides)**

```

interface CallbackSaveDocumentSides {
    fun onSuccess(saveDocumentSidesOut: **SaveDocumentSidesOut**)
    fun onError(transactionResponse: **RespuestaTransaccion**)
}

```


**Respuesta Exitosa (SaveDocumentSidesOut)**

Contiene:

* Resultado del procesamiento del documento

* Estado de la transacción

* Datos validados


**Respuesta de Error (RespuestaTransaccion)**

* esExitosa: Boolean (false)

* errorEntransaccion: Lista de errores con:

   * codigo: Código del error

   * descripcion: Descripción detallada


**Ejemplo de Implementación**

```

val documentData = SaveDocumentSidesIn(
    anverso = Anverso(
        imagen = "base64...",
        tipoDoc = "CC",
        numeroDoc = "123456789"
    ),
    reverso = Reverso(
        imagen = "base64...",
        fechaExpedicion = "2020-01-15"
    ),
    guidProcesoConvenio = "proc-123",
    guidCiu = "user-456",
    usuario = "operador-01",
    trazabilidad = Trazabilidad(
        dispositivo = "Xiaomi Redmi Note 9",
        ip = "192.168.1.1"
    )
)

ServicesOlimpia.getInstance().getSaveDocumentSides(documentData,
    object : CallbackSaveDocumentSides {
        override fun onSuccess(response: SaveDocumentSidesOut) {
            // Continuar con flujo BlackBox si está activo
            if(blackBoxActivate) onConsultValidation()
        }
        
        override fun onError(error: RespuestaTransaccion) {
            showError("Error: ${error.errorEntransaccion.firstOrNull()?.descripcion}")
            blackBoxActivate = false
        }
    }
)

```

**Flujo Recomendado**

```

1.  Capturar imágenes del documento
    
2.  Crear objeto `SaveDocumentSidesIn`
    
3.  Validar con servicio
    
4.  Manejar respuesta:
    *   Éxito: Continuar flujo
        
    *   Error: Mostrar mensaje y reintentar

```


**Estructuras Relacionadas**


**Anverso**

```

*   Contiene datos del frente del documento:
    *   Imagen (Base64)
        
    *   Tipo documento
        
    *   Número documento
        
    *   Datos OCR

```

**Reverso**

```

*   Contiene datos del dorso:
    *   Imagen (Base64)
        
    *   Fecha expedición
        
    *   Datos adicionales

```

**Trazabilidad**

```

*   Metadata del proceso:
    *   Dispositivo
        
    *   Geolocalización
        
    *   Fecha/hora
        
    *   IP

```

**Notas Técnicas**

```

1.  **Formato de Imágenes**:
    *   Preferiblemente JPEG en Base64
        
    *   Resolución mínima recomendada: 800x600px

```




```diff
- Anterior - Guardar Documento Ambas Caras - SDK <3.0.3
```

### ** Guardar Documento Ambas Caras ** ###

Método para guardar la información del documento, donde se almacenan ambas caras del documento

```
#!java

public void onGetSaveDocumentSides(@NotNull SaveDocumentSidesIn saveDocumentSidesIn, @NotNull CallbackSaveDocumentSides listener)
```

```
#!Kotlin

fun onGetSaveDocumentSides(saveDocumentSidesIn : SaveDocumentSidesIn, listener: CallbackSaveDocumentSides)
```

Parametros de entrada 

#### Parámetros ####

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 saveDocumentSidesIn       | SaveDocumentSidesIn| SI            | Es una objeto que contiene los datos del almacenamiento del documento
 CallbackSaveDocumentSides | Callback           | SI            | Retorna un SaveDocumentSidesOut y RespuestaTransaccion


#### Parámetros SaveDocumentSidesIn ####

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 Anverso            | Objeto        | SI            | Información asociada al anverso del documento
 guidProcesoConvenio | String       | SI            | Identificador del proceso
 datosAdi           | String        | SI            | Tipo de documento a almacenar ( CC (en caso de la cédula amarilla y cédula digital), CE, TI, etc)
 guidCiu            | String        | SI            | Identificador del ciudadano creado
 Reverso            | Objeto        | SI            | Información asociada al reverso del documento
 usuario            | String        | SI            | Nombre del asesor que se entregó con las credenciales del convenio
 trazabilidad       | Objeto        | Opcional      | Trazabilidad del dispositivo que envía la información (se crea de forma automática) 
 LogsOcrbarcode     | Objeto        | SI            | Logs asociados al anverso, reverso y barcode del documento
 configuracionEspecial     | List (String)        | Opcional            | Solo se debe usar cuando la lectura del anverso, reverso o ambos haya fallado, solo se debe crear un array como se muestra en los ejemplos


### Parámetros Anverso ###

Parámetro           | Tipo          | Requerido     | Descripción
------------------- | ------------- | ------------- | -------------  
 formato            | String        | SI            | Tipo de formato de la imagen a enviar (JPG_B64 ó PNG_B64)
 valor              | String        | SI            | String en BASE64 que contiene la imagen a enviar Datos biométricos Base64 (Puede apoyarse en la clase  ImageUtils.getEncodedBase64FromFilePath(pathFront) para pasar la imagen a B64 )

### Parámetros Reverso ###

Parámetro           | Tipo          | Requerido     | Descripción
------------------- | ------------- | ------------- | -------------  
 formato            | String        | SI            | Tipo de formato de la imagen a enviar (JPG_B64 ó PNG_B64)
 valor              | String        | SI            | String en BASE64 que contiene la imagen a enviar Datos biométricos Base64 (Puede apoyarse en la clase  ImageUtils.getEncodedBase64FromFilePath(pathBack) para pasar la imagen a B64 )

### Parámetros Trazabilidad ###

Parámetro           | Tipo          | Requerido     | Descripción
------------------- | ------------- | ------------- | -------------  
 device             | String        | Opcional      | Enviar la palabra "Android"
 ip                 | String        | Opcional      | Dirección ip pública, de la cual proviene el la petición
 navegador          | String        | Opcional      | No aplica, enviar ""
 resolucion         | String        | Opcional      | Resolución de la pantalla del dispositivo móvil
 tiempo             | Integer       | Opcional      | No aplica, enviar en '0'
 userAgent          | String        | Opcional      | No aplica, enviar ""
 versionNavegador   | String        | Opcional      | No aplica, enviar ""


### Parámetros LogsOcrbarcode ###

Parámetro           | Tipo          | Requerido     | Descripción
------------------- | ------------- | ------------- | -------------  
 LogOcrAnverso      | String        | Si            | Los asociados al OCR anverso del documento
 LogOcrReverso      | String        | Si            | Los asociados al OCR reverso del documento
 LogBarcodeReader   | String        | Si            | Los asociados al OCR barcode del documento

Para poder implementar en esta clase los valores obtenidos al realizar un escaneo al documento (OCR & BARCODE) en las clases apropiadas para la implementación, se pueden encontrar en el siguiente enlace: [Documentos](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/Documentos) 

## Parámetros LogOcrAnverso ##

Parámetro           | Tipo          | Requerido     | Descripción
------------------- | ------------- | ------------- | -------------  
 ciudadanoGuid      | String        | Opcional      | Identificador del ciudadano
 numeroDocumento    | String        | SI            | Número del documento a almacenar
 primerNombre       | String        | SI            | Primer nombre del solicitante
 segundoNombre      | String        | Opcional      | Segundo nombre del solicitante
 primerApellido     | String        | SI            | Primer apellido del solicitante
 segundoApellido    | String        | Opcional      | Segundo apellido del solicitante
 sexo               | String        | SI            | Genero del solicitante
 rh                 | String        | Opcional      | RH del solicitante
 fechaNacimiento    | String        | Opcional      | Fecha de nacimiento del solicitante
 fechaExpedicionDoc | String        | Opcional      | Fecha de expedición del documento

## Parámetros LogOcrReverso ##

Parámetro           | Tipo          | Requerido     | Descripción
------------------- | ------------- | ------------- | -------------  
 ciudadanoGuid      | String        | Opcional      | Identificador del ciudadano
 numeroDocumento    | String        | SI            | Número del documento a almacenar
 primerNombre       | String        | SI            | Primer nombre del solicitante
 segundoNombre      | String        | Opcional      | Segundo nombre del solicitante
 primerApellido     | String        | SI            | Primer apellido del solicitante
 segundoApellido    | String        | Opcional      | Segundo apellido del solicitante
 sexo               | String        | SI            | Genero del solicitante
 rh                 | String        | Opcional      | RH del solicitante
 fechaNacimiento    | String        | Opcional      | Fecha de nacimiento del solicitante
 fechaExpedicionDoc | String        | Opcional      | Fecha de expedición del documento

## Parámetros LogBarcodeReader ##

Parámetro           | Tipo          | Requerido     | Descripción
------------------- | ------------- | ------------- | -------------  
 numeroDocumento    | String        | SI            | Número del documento a almacenar
 primerNombre       | String        | SI            | Primer nombre del solicitante
 segundoNombre      | String        | Opcional      | Segundo nombre del solicitante
 primerApellido     | String        | SI            | Primer apellido del solicitante
 segundoApellido    | String        | Opcional      | Segundo apellido del solicitante
 sexo               | String        | Opcional      | Genero del solicitante
 rh                 | String        | Opcional      | RH del solicitante
 fechaNacimiento    | String        | SI            | Fecha de nacimiento del solicitante
 fechaExpedicionDoc | String        | SI            | Fecha de expedición del documento
 
Los valores opcionales se les puede asignar más de una vez un valor de acuerdo al documento, por ejemplo hay fechas en documentos que solo están en el anverso o en el reverso, en ese caso se puede asignar el mismo valor (por ejemplo la fecha de expedición del documento) ya sea encontrado en el anverso, reverso o barcode a cada una de las respectivas clases (LogOcrAnverso, LogOcrReverso, LogBarcodeReader)

```
#!java

public SaveDocumentSidesIn( Anverso anverso,               //Información asociada al anverso del documento
                          String guidProcesoConvenio       //Identificador del proceso
                          String datosAdi                  //Tipo de documento a almacenar ( CC, CE, TI, etc)
                          String guidCiu,                  //Identificador del ciudadano creado  
                          Reverso reverso,                 //Información asociada al reverso del documento
                          String usuario,                  //Nombre del asesor que se entregó con las credenciales del convenio
                          Trazabilidad trazabilidad,       //Trazabilidad del dispositivo que envía la información (opcional) 
                          LogsOcrbarcode logsOcrbarcode)   //Logs asociados al anverso, reverso y barcode del documento 
                          // List<String> configuracionEspecial)   //Solo se usa cuando la lectura del documento ha fallado                              
```

```
#!Kotlin

fun RequestValidationIn( anverso : Anverso,                 //Información asociada al anverso del documento
                         guidProcesoConvenio : String,      //Identificador del proceso
                         datosAdi : String,                 //Tipo de documento a almacenar ( CC, CE, TI, etc)
                         guidCiu : String,                  //Identificador del ciudadano creado 
                         reverso : Reverso,                 //Información asociada al reverso del documento
                         usuario : String,                  //Nombre del asesor que se entregó con las credenciales del convenio
                         trazabilidad : Trazabilidad,       //Trazabilidad del dispositivo que envía la información (opcional) 
                         logsOcrbarcode : LogsOcrbarcode)   //Logs asociados al anverso, reverso y barcode del documento   
                         // configuracionEspecial : List<String>)   //Solo se usa cuando la lectura del documento ha fallado                              
```


y  devuelve:

Parámetro           | Tipo          |  Descripción
------------------- | ------------- | ------------- 
 SaveDocumentSidesOut  | Object     | Objeto que contiene la información de la consulta
 RespuestaTransaccion  | Object     | Objeto que describe si el servicio fue o no consultado


#### Parámetros SaveDocumentSidesOut ####

Parámetro           | Tipo          |  Descripción
------------------- | ------------- | ------------- 
 Datos              | Object        | Objeto que contiene la información resumida del almacenamiento de los documentos
 guidBioAnv         | String        | Identificador del documento Anverso
 guidBioRev         | String        | Identificador del documento Reverso
 anvExitoso         | Boolean       | Validación exitosa del Anverso
 revExitoso         | Boolean       | Validación exitosa del Reverso
 anvMensaje         | String        | Mensaje de la validación del Anverso
 revMensaje         | String        | Mensaje de la validación del Reverso
 RespuestaTransaccion | Object      | Objeto que describe si el servicio fue o no consultado

### Parámetros Datos ###

Parámetro           | Tipo          |  Descripción
------------------- | ------------- | ------------- 
 Data               | Object        | Objeto que contiene la solicitud del ciudadano 
 OcrList            | List<Object>  | Objeto que contiene una información listada del OCR del documento
 BarcodeList        | List<Object>  | Objeto que contiene una información listada del Barcode del documento (si lo tiene)
 MrzList            | List<Object>  | Objeto que contiene una información listada del MRZ del documento (si lo tiene)

### Parámetros Data ###

Parámetro           | Tipo          | Descripción
------------------- | ------------- | -----------
 documentTypeDesc   | String        | Descripción del tipo de documento
 documentType       | String        | Tipo de documento almacenado ( CC, CE, TI, etc)
 class              | String        | Clase de documento almacenado ( CC, CE, TI, etc)
 subTipo            | String        | Subtipo de documento almacenado
 numeroDocumento    | String        | Número de documento almacenado del ciudadano
 primerNombre       | String        | Primer nombre del solicitante
 segundoNombre      | String        | Segundo nombre del solicitante
 primerApellido     | String        | Primer apellido del solicitante 
 segundoApellido    | String        | Segundo apellido del solicitante
 nombreCompleto     | String        | Nombre completo del solicitante
 sexo               | String        | Genero del solicitante
 rh                 | String        | RH del solicitante
 lugarNacimiento    | String        | Lugar de nacimiento del solicitante
 isoCode            | String        | Código ISO del documento (sí aplica) 
 mrzCode            | String        | Código MRZ del documento (sí aplica) 
 edad               | Integer       | País de referencia del número de teléfono del solicitante
 país               | String        | Edad del solicitante
 numeroPersonal     | String        | Número personal del solicitante
 claveElector       | String        | Clave elector del solicitante (sí aplica)
 ocrNumber          | String        | Número del OCR del documento del solicitante (sí aplica)
 codigoCic          | String        | Código del cliente asociado del ciudadano creado 
 numeroEmision      | String        | Número de emisión del la solicitud
 fechaDeRegistro    | String        | Fecha de registro de la emisión
 fechaNacimiento    | String        | Fecha de nacimiento del solicitante
 fechaExpedicionDoc | String        | Fecha de expedición del documento
 fechaExpiracionDoc | String        | Fecha de expiración del documento (sí aplica)


### Parámetros OcrList ###

Parámetro           | Tipo          | Descripción
------------------- | ------------- | -----------
 idType             | String        | Tipo de documento almacenado ( CC, CE, TI, etc)
 descripcion        | String        | Descripción del tipo de documento
 valor              | String        | Valor del OCR

### Parámetros BarcodeList ###

Parámetro           | Tipo          | Descripción
------------------- | ------------- | -----------
 idType             | String        | Tipo de documento almacenado ( CC, CE, TI, etc)
 descripcion        | String        | Descripción del tipo de documento
 valor              | String        | Valor del BarcodeList

### Parámetros MrzList ###

Parámetro           | Tipo          | Descripción
------------------- | ------------- | -----------
 idType             | String        | Tipo de documento almacenado ( CC, CE, TI, etc)
 descripcion       | String        | Descripción del tipo de documento
 valor              | String        | Valor del MrzList


```
#!java

public RequestValidationOut( Datos datos,          //Objeto que contiene la información resumida del almacenamiento de los documentos
                             String guidBioAnv,    //Identificador del documento Anverso
                             String guidBioRev,    //Identificador del documento Reverso
                             String anvExitoso,    //Validación exitosa del Anverso
                             String revExitoso,    //Validación exitosa del Reverso
                             String anvMensaje,    //Mensaje de la validación del Anverso
                             String revMensaje,    //Mensaje de la validación del Reverso
                             RespuestaTransaccion respuestaTransaccion)  //Objeto que describe si el servicio fue o no consultado
```

```
#!Kotlin

fun RequestValidationOut(datos : Datos,          //Objeto que contiene la información resumida del almacenamiento de los documentos
                         guidBioAnv : String,    //Identificador del documento Anverso
                         guidBioRev : String,    //Identificador del documento Reverso
                         anvExitoso : String     //Validación exitosa del Anverso
                         revExitoso : String     //Validación exitosa del Reverso
                         anvMensaje : String,    //Mensaje de la validación del Anverso
                         revMensaje : String,    //Mensaje de la validación del Reverso
                         respuestaTransaccion : RespuestaTransaccion)  //Objeto que describe si el servicio fue o no consultado
```

Ej:
``` 
#!java
                          
        SaveDocumentSidesIn saveDocumentSidesIn = new SaveDocumentSidesIn();
        saveDocumentSidesIn.setAnverso(Anverso());                          //Información asociada al anverso del documento
        saveDocumentSidesIn.setGuidProcesoConvenio("guidProcesoConvenio");  //Identificador del proceso
        saveDocumentSidesIn.setDatosAdi("datosAdi");                        //Tipo de documento a almacenar ( CC, CE, TI, etc)
        saveDocumentSidesIn.setGuidCiu("guidCiu");                          //Identificador del ciudadano creado  
        saveDocumentSidesIn.setReverso(Reverso());                          //Información asociada al reverso del documento
        saveDocumentSidesIn.setUsuario("usuario");                          //Nombre del asesor que se entregó con las credenciales del convenio
        saveDocumentSidesIn.setTrazabilidad(Trazabilidad());                //Trazabilidad del dispositivo que envía la información (opcional)   
        saveDocumentSidesIn.setLogsOcrbarcode(LogsOcrbarcode());            //Logs asociados al anverso, reverso y barcode del documento 
        // saveDocumentSidesIn.setConfiguracionEspecial(Arrays.asList("ForzarLecturaMovil"));  //Solo se usa cuando la lectura del documento ha fallado     

       

        ServicesOlimpia.getInstance().getSaveDocumentSides(saveDocumentSidesIn, new OlimpiaInterface.CallbackSaveDocumentSides() {
            @Override
            public void onSuccess(SaveDocumentSidesOut saveDocumentSidesOut) {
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

    val saveDocumentSidesIn = SaveDocumentSidesIn()
        saveDocumentSidesIn.anverso(Anverso())                          //Información asociada al anverso del documento
        saveDocumentSidesIn.guidProcesoConvenio("guidProcesoConvenio")  //Identificador del proceso
        saveDocumentSidesIn.datosAdi("datosAdi")                        //Tipo de documento a almacenar ( CC, CE, TI, etc)
        saveDocumentSidesIn.guidCiu("guidCiu")                           //Identificador del ciudadano creado  
        saveDocumentSidesIn.reverso(Reverso())                          //Información asociada al reverso del documento
        saveDocumentSidesIn.usuario("usuario")                          //Nombre del asesor que se entregó con las credenciales del convenio
        saveDocumentSidesIn.trazabilidad(Trazabilidad())                //Trazabilidad del dispositivo que envía la información (opcional)   
        saveDocumentSidesIn.logsOcrbarcode(LogsOcrbarcode())            //Logs asociados al anverso, reverso y barcode del documento 
        // saveDocumentSidesIn.configuracionEspecial(listOf("ForzarLecturaMovil"))  //Solo se usa cuando la lectura del documento ha fallado                   
           
        ServicesOlimpia.getInstance()
                .getSaveDocumentSides(saveDocumentSidesIn, object : OlimpiaInterface.CallbackSaveDocumentSides {
                    override fun onSuccess(saveDocumentSidesOut: SaveDocumentSidesOut) {
                        // Implementación 
                    }

                    override fun onError(respuestaTransaccion: RespuestaTransaccion) {
                        // Implementación 
                    }
                })
```

[volver a servicios](https://github.com/ReconoSERID/SDK-ReconoSerId-Android/wiki/Servicios)