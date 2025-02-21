### ** PPTOCR ** ###

Clase adicional que permite la captura de la información del documento colombiano de Permiso por protección Temporal (PPT) en el anverso (para el reverso siga el siguiente enlace [ForeignBarcode](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/PPTMRZ) ).

Para poder implementar esta clase se debe tener instalado a una version  2.3.2.0 o superior (para saber cual versión actualmente esta implementado, siga el siguiente enlace [Instalacion](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/Instalacion)

Toma la información de los caracteres encontrados, organizándolos para entregar una clase llamada "PPTOCR".

Dicha clase contiene la información asociada al documento escaneado del anverso únicamente. Para el llamado de dicha clase, y poder leer, escribir o sobrescribir la información que contiene, se deber realizar de la siguiente manera:



```
#!java
//Se instancia el objeto dentro de la clase que desea implementar
private PPTOCR pptOCR = PPTOCR.Companion.getInstance();
```

```
#!Kotlin
//Se instancia el objeto dentro de la clase que desea implementar
private var pptOCR: PPTOCR = PPTOCR.getInstance()!!
```

#### Parámetros ####

## Parámetros PPTOCR ##

Parámetro           | Tipo          | Requerido     | Descripción
------------------- | ------------- | ------------- | -------------  
 number             | String        | SI            | Número de identificación del ciudadano
 apellidos          | String        | SI            | Apellidos del ciudadano
 nombres            | String        | SI            | Nombres del ciudadano
 fechaNacimiento    | String        | SI            | Fecha de nacimiento del ciudadano (Formato YYYY-MM-DD)
 fechaExpedicion    | String        | SI            | Fecha de expedición del documento (Formato YYYY-MM-DD)
 fechaVencimiento   | String        | OPCIONAL      | Fecha de expedición del documento (Formato YYYY-MM-DD)
 sexo               | String        | SI            | Genero del ciudadano
 nacionalidad       | String        | SI            | Nacionalidad del ciudadano
 ocrState           | Integer       | SI            | Estado de lectura del documento (1= anverso, 2=Reverso, 3=Finalizado)
 

## Escritura ForeignOCR ##

```
#!java
//Escritura del objeto dentro de la clase que desea implementar
public PPTOCR( Integer number,                                                 
                          String apellidos,              
                          String nombres,                                           
                          String fechaNacimiento       
                          String fechaExpedicion                  
                          String fechaVencimiento, 
                          String sexo,  
                          String nacionalidad,
                          Integer ocrState)   

//También se puede escribir o sobrescribir un valor de la siguiente forma (ya sea total o individual)

        pptOCR = PPTOCR.Companion.getInstance();

        pptOCR.setNumber(0);         
        pptOCR.setApellidos("apellidos");              
        pptOCR.setNombres("nombres");                       
        pptOCR.setFechaNacimiento("fechaNacimiento");  
        pptOCR.setFechaExpedicion("fechaExpedicion");  
        pptOCR.setFechaElaboracion("fechaElaboracion");  
        pptOCR.setSexo("sexo");                                     
        pptOCR.setNacionalidad("Nacionalidad");
        pptOCR.setOcrState(3)";
                                                      
```

```
#!Kotlin

//Escritura del objeto dentro de la clase que desea implementar
      fun PPTOCR(  number : Int?, 
                         apellidos String?
                         nombres String?,                                           
                         fechaNacimiento:  String?,        
                         fechaExpedicion:  String?,                   
                         fechaVencimiento:  String? ,                 
                         sexo: String?,                                    
                         nacionalidad  String?,                   
                         ocrState  Int?,                                                          
 )   

//También se puede escribir o sobrescribir un valor de la siguiente forma (ya sea total o individual)

        pptOCR = PPTOCR.getInstance()!!

        pptOCR.number(0)  
        pptOCR.apellidos("apellidos") 
        pptOCR.nombres("nombres")                   
        pptOCR.fechaNacimiento("fechaNacimiento")  
        pptOCR.fechaExpedicion("fechaExpedicion")  
        pptOCR.fechaVencimiento("fechaVencimiento")  
        pptOCR.sexo("sexo")                                      
        pptOCR.nacionalidad("nacionalidad")
        pptOCR.ocrState(3)
                       
```
## Lectura ColombianOCR ##

```
#!java

//Lectura del objeto dentro de la clase que desea implementar (ya sea total o individual)

        pptOCR = PPTOCR.Companion.getInstance();

        String number = pptOCR.getNumber();      
        String apellidos = pptOCR.getApellidos();     
        String nombres= pptOCR.getNombres();              
        String fechaNacimiento = pptOCR.getFechaNacimiento();  
        String fechaExpedicion = pptOCR.getFechaExpedicion();  
        String fechaVencimiento = pptOCR.getFechaVencimiento();  
        String sexo= pptOCR.getSexo();                                      
        String nacionalidad = pptOCR.getNacionalidad();
        int ocrState = pptOCR.getOcrState();
                 
                                          
```

```
#!Kotlin

//Lectura del objeto dentro de la clase que desea implementar (ya sea total o individual)

         pptOCR : PPTOCR = PPTOCR.getInstance()!!

         val cedula : String? = pptOCR.cedula           
         val apellidos String? = pptOCR.apellidos                  
         val nombres String? = pptOCR.nombres                                              
         val fechaNacimiento:  String? = pptOCR.fechaNacimiento   
         val fechaExpedicion:  String? = pptOCR.fechaExpedicion                  
         val fechaVencimiento:  String? = pptOCR.fechaVencimiento                 
         val sexo: String?  = pptOCR.sexo                                 
         val nacionalidad  String? = pptOCR.nacionalidad                  
         val ocrState  Int? = pptOCR.ocrState                

                           
```
[volver a documentos](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/Documentos)