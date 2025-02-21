### ** ForeignBarcode ** ###

Clase adicional que permite la captura de la información del barcode del documento colombiano de cédula de extranjería (CE) en el reverso (para el anverso siga el siguiente enlace  [ForeignOCR](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/ForeignOCR).

Para poder implementar esta clase se debe tener instalado a una version  2.0.1-beta1 o superior (para saber cual versión actualmente esta implementado, siga el siguiente enlace: [Instalacion](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/Instalacion). 

Toma la información de los caracteres encontrados en el barcode, organizándolos para entregar una clase llamada "ForeignBarcode".

Dicha clase contiene la información asociada al barcode escaneado. Para el llamado de dicha clase, y poder leer, escribir o sobrescribir la información que contiene, se deber realizar de la siguiente manera:



```
#!java
//Se instancia el objeto dentro de la clase que desea implementar
private ForeignBarcode foreignBarcode = ForeignBarcode.Companion.getInstance();
```

```
#!Kotlin
//Se instancia el objeto dentro de la clase que desea implementar
private val foreignBarcode : ForeignBarcode = ColombianCitizenBarcode.getInstance()!!
```

return "ForeignBarcode { " +
                "\n" + "numero='" + number + '\''.toString() +
                "\n" + "tipo='" + tipo + '\''.toString() +
                "\n" + "nombres='" + nombres + '\''.toString() +
                "\n" + "fechaExpedicion='" + fechaExpedicion + '\''.toString() +
                "\n" + "fechaNacimiento='" + fechaNacimiento + '\''.toString() +
                "\n" + "fechaVencimiento='" + fechaVencimiento + '\''.toString() +
                "\n" + "sexo='" + sexo + '\''.toString() +
                "\n" + "rh='" + rh + '\''.toString() +
                "\n" + "nacionalidad='" + nacionalidad + '\''.toString() +
                "\n" + "typeDocument='" + typeDocument + '\''.toString() +
                "\n" + "primerNombre='" + primerNombre + '\''.toString() +
                "\n" + "segundoNombre='" + segundoNombre + '\''.toString() +
                "\n" + "primerApellido='" + primerApellido + '\''.toString() +
                "\n" + "segundoApellido='" + segundoApellido + '\''.toString() +
                '}'.toString()
    }

#### Parámetros ####

## Parámetros ForeignBarcode ##

Parámetro           | Tipo          | Requerido     | Descripción
------------------- | ------------- | ------------- | -------------  
 numero             | String        | SI            | Número de identificación del ciudadano
 tipo               | String        | OPCIONAL      | Tipo de documento de CE (VISITANTE, MIGRANTE o RESIDENTE)
 nombres            | String        | SI            | Nombres y Apellidos del ciudadano
 fechaNacimiento    | String        | SI            | Fecha de nacimiento del ciudadano (Formato YYYY-MM-DD)
 fechaExpedicion    | String        | SI            | Fecha de expedición del documento (Formato YYYY-MM-DD)
 fechaVencimiento   | String        | OPCIONAL      | Fecha de expedición del documento (Formato YYYY-MM-DD)
 sexo               | String        | SI            | Genero del ciudadano
 rh                 | String        | SI            | RH del ciudadano
 nacionalidad       | String        | OPCIONAL      | Nacionalidad del ciudadano
 typeDocument       | String        | OPCIONAL      | Tipo de documento de CE (VISITANTE, MIGRANTE o RESIDENTE)
 primerNombre       | String        | SI            | Primer nombre del ciudadano
 segundoNombre      | String        | SI            | Segundo nombre del ciudadano
 primerApellido     | String        | SI            | Primer apellido del ciudadano 
 segundoApellido    | String        | SI            | Segundo apellido del ciudadano

 

## Escritura ForeignBarcode ##

```
#!java
//Escritura del objeto dentro de la clase que desea implementar
public ForeignBarcode(String numero,  
                          String tipo,
                          String nombres,     
                          String fechaNacimiento,
                          String fechaExpedicion,
                          String fechaVencimiento,    
                          String sexo,       
                          String rh,                  
                          String nacionalidad,                  
                          String typeDocument, 
                          String primerNombre,                   
                          String segundoNombre, 
                          String primerApellido,               
                          String segundoApellido,       
                        
)      

//También se puede escribir o sobrescribir un valor de la siguiente forma (ya sea total o individual)

        foreignBarcode = ForeignBarcode.Companion.getInstance();

        foreignBarcode.setCedula("numero");  
        foreignBarcode.setTipo("tipo"); 
        foreignBarcode.setNombres("nombres"); 
        foreignBarcode.setFechaNacimiento("fechaNacimiento");
        foreignBarcode.setFechaNacimiento("fechaExpedicion");
        foreignBarcode.setFechaVencimiento("fechaVencimiento");
        foreignBarcode.setPrimerApellido("primerApellido)";
        foreignBarcode.setSegundoApellido("segundoApellido)";
        foreignBarcode.setPrimerNombre("primerNombre)";
        foreignBarcode.setSegundoNombre("segundoNombre)";
        
        foreignBarcode.setRh("rh");  
        foreignBarcode.setFechaNacimiento("fechaNacimiento");
        foreignBarcode.setSexo("sexo");  

                                           
```

```
#!Kotlin

//Escritura del objeto dentro de la clase que desea implementar
      fun ColombianOCR(  primerApellido String?,                                           
                         segundoApellido String?,
                         primerNombre String?,                                           
                         segundoNombre String?
                         cedula : String?,               
                         rh:  String?,                         
                         sexo: String?)                      

//También se puede escribir o sobrescribir un valor de la siguiente forma (ya sea total o individual)

        colombianCitizenBarcode = ColombianCitizenBarcode.getInstance()!! 

        colombianCitizenBarcode.primerApellido("primerApellido")
        colombianCitizenBarcode.segundoApellido("segundoApellido")
        colombianCitizenBarcode.primerNombre("primerNombre")
        colombianCitizenBarcode.segundoNombre("segundoNombre")
        colombianCitizenBarcode.cedula("cedula")  
        colombianCitizenBarcode.rh("rh")                          
        colombianCitizenBarcode.fechaNacimiento("fechaNacimiento") 
        colombianCitizenBarcode.sexo("sexo")  
                           
```
## Lectura ColombianOCR ##

```
#!java

//Lectura del objeto dentro de la clase que desea implementar (ya sea total o individual)

        colombianCitizenBarcode = ColombianCitizenBarcode.Companion.getInstance();

        String primerApellido= colombianCitizenBarcode.getPrimerApellido();
        String segundoApellido = colombianCitizenBarcode.getSegundoApellido();
        String primerNombre= colombianCitizenBarcode.getPrimerNombre();
        String segundoNombre = colombianCitizenBarcode.getSegundoNombre();
        String cedula = colombianCitizenBarcode.getCedula();      
        String rh = colombianCitizenBarcode.getRh();                     
        String fechaNacimiento = colombianCitizenBarcode.getFechaNacimiento();   
        String sexo= colombianCitizenBarcode.getSexo();

                                           
```

```
#!Kotlin

//Lectura del objeto dentro de la clase que desea implementar (ya sea total o individual)

        colombianCitizenBarcode = ColombianCitizenBarcode.Companion.getInstance();

         val cedula : String? = colombianOCR.cedula                
         val fechaNacimiento:  String? = colombianOCR.fechaNacimiento   
         val fechaExpedicion:  String? = colombianOCR.fechaExpedicion                  
         val fechaElaboracion:  String? = colombianOCR.sexo                 
         val sexo: String?  = colombianOCR.sexo                  
         val genderString String? = colombianOCR.genderNumber                 
         val genderNumber  String? = colombianOCR.ocrState                  
         val ocrState  Integer? = colombianOCR.ocrState                
         val documentType  Integer? = colombianOCR.documentType                  
         val names String? = colombianOCR.names                                          
         val lastNames String? = colombianOCR.lastNames
                           
```

[volver a documentos](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/Documentos)