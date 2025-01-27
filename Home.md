# **ReconoSERID SDK** #

Es una librería de ReconoSERID desde donde vas a poder llamar servicios como consultar convenio, enviar OTP, verificar OTP y otros que se explicaran mas adelante.
Se ha desarrollado una app desde puedes ver el funcionamiento de estos servicios.

## **Requerimientos** ##

* minSdkVersion 22
* Soporte java versión 8

![](https://bitbucket-assetroot.s3.amazonaws.com/repository/xXjoGMq/2113925585-java8.PNG?AWSAccessKeyId=AKIA6KOSE3BNJRRFUUX6&Expires=1586798035&Signature=D1SK``````YUGTowbM1LC94heWkx9GB8U%3D)

* Permiso Internet
* Permiso Camera
* Permiso Teléfono
* Inicializar el SDK en Application

   
```
#!Java

LibraryReconoSer.init(this, getApplicationContext(), "Identificador único de convenio", "Datos adicionales");
```

```
#!Kotlin

LibraryReconoSer.init(this, applicationContext, "Identificador único de convenio", "Datos adicionales")
```

![](https://bitbucket-assetroot.s3.amazonaws.com/repository/xXjoGMq/3266264550-initSdk.jpg?AWSAccessKeyId=AKIA6KOSE3BNJRRFUUX6&Expires=1586798035&Signature=O90pwmHLG%2BNBd0KmoEgLSnYdWgc%3D)

## **Instalación** ##

[Guia Instalación](https://github.com/ReconoSERID/SDK-ReconoSerId-Android/wiki/Instalacion)

## **Métodos** ##
* [Servicios](https://github.com/ReconoSERID/SDK-ReconoSerId-Android/wiki/Servicios)
* [UI](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/UI-‐‐-Interfaces-del-SDK)
* [Documentos](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/Documentos)

## **Errores** ##
* [Tabla de Errores](https://github.com/ReconoSERID/SDK-ReconoSerId-Android/wiki/Codigos_Error)

# Marca Blanca

Este apartado describe cómo customizar el SDK para ajustarse a la colorimetría y estilo visual de tu desarrollo. A través de las configuraciones disponibles, puedes adaptar las vistas y elementos visuales del SDK a los requerimientos específicos de tu aplicación.

## Puntos que se pueden customizar por vista:

### 1. Cambio de color de botones primarios y secundarios por vista:
Permite personalizar los colores de los botones, tanto primarios como secundarios, de acuerdo con la vista actual.

### 2. Cambio de logo por vista:
Permite sustituir el logo por una imagen personalizada en cada vista.

### 3. Cambio de color de texto en mensajes por vista:
Puedes personalizar el color del texto en los mensajes de las vistas.

### 4. Cambio de tamaño de letra de los textos por vista:
Se puede ajustar el tamaño de la tipografía de los textos en cada vista del SDK.

## Consideraciones a tener en cuenta:
- **No se permite el cambio del tipo de fuente**: El SDK usa fuentes predeterminadas y no permite modificarlas.
- **No se permite cambiar el fondo de la Vista de Cámara**: El fondo de la Vista de Cámara (tanto en documento como en facial) permanecerá blanco en todo momento.

## Implementación y ejemplo

La personalización de la interfaz de usuario se realiza mediante un objeto `UiCustomization`, el cual se pasa a través de un `Intent` cuando se inicia cualquiera de las actividades relevantes.

### Pasos para la implementación:

1. **Crear una instancia de `UiCustomization`:**  
   Define los cambios de personalización para cada vista del SDK utilizando las clases `UiCustomization`, `TextUiCustomization`, `ButtonUiCustomization`, etc.
   
2. **Enviar la personalización al Intent:**  
   Una vez configurada la personalización, se pasa al `Intent` correspondiente de cada actividad.

#### Ejemplo en Kotlin:
```kotlin
// Crear una instancia de UiCustomization
val customizationUi = UiCustomization(
    customLogo = R.drawable.custom_logo,
    documentScannerView = DocumentScannerView(
        titleCustomization = TextUiCustomization(textColor = R.color.colorPrimary, textSize = 16f),
        contentTextColor = TextUiCustomization(textColor = R.color.colorAccent),
        primaryButtonCustomization = ButtonUiCustomization(
            textSize = 14f,
            buttonTextColor = R.color.white,
            buttonBackgroundColor = R.color.buttonPrimary
        )
    ),
    documentTutorialView = DocumentTutorialView(
        titleCustomization = TextUiCustomization(textColor = R.color.colorPrimary, textSize = 18f),
        primaryButtonCustomization = ButtonUiCustomization(
            textSize = 16f,
            buttonTextColor = R.color.white,
            buttonBackgroundColor = R.color.buttonPrimary
        )
    ),
    // Agregar personalización para las demás vistas...
)

// Enviar la personalización a la actividad correspondiente
val intent = Intent(context, BlackBoxActivity::class.java)
intent.putExtra(UI_CUSTOMIZATION, customizationUi)
startActivity(intent)
```
#### Ejemplo en Java:
```java

// Crear una instancia de UiCustomization
UiCustomization customizationUi = new UiCustomization(
    R.drawable.custom_logo,
    new DocumentScannerView(
        new TextUiCustomization(R.color.colorPrimary, 16f),
        new TextUiCustomization(R.color.colorAccent),
        new ButtonUiCustomization(14f, R.color.white, R.color.buttonPrimary)
    ),
    new DocumentTutorialView(
        new TextUiCustomization(R.color.colorPrimary, 18f),
        new ButtonUiCustomization(16f, R.color.white, R.color.buttonPrimary)
    )
    // Agregar personalización para las demás vistas...
);

// Enviar la personalización a la actividad correspondiente
Intent intent = new Intent(context, BlackBoxActivity.class);
intent.putExtra(UI_CUSTOMIZATION, customizationUi);
startActivity(intent);
```
## Descripción de las clases y objetos utilizados en la implementación

### UiCustomization:
Es el objeto principal que contiene todas las personalizaciones visuales del SDK. Puede incluir personalizaciones para las vistas de escaneo de documentos, tutoriales, vista de biometría, entre otros.

### DocumentScannerView, DocumentTutorialView, etc.:
Estas son clases específicas para cada vista que se quiere customizar. En cada una de ellas, puedes modificar la apariencia del título, subtítulo, color del texto, y los botones.

### TextUiCustomization:
Permite personalizar los textos (color y tamaño) en cada vista.

### ButtonUiCustomization:
Permite modificar las características de los botones (tamaño de texto, color de fondo, color de texto).

## Clase UiCustomization y sus subclases:

## `UiCustomization`

La clase `UiCustomization` permite la personalización de diferentes vistas que forman parte de la interfaz de usuario, como el logo, el escáner de documentos, y las vistas de tutoriales y biometría.

```kotlin
data class UiCustomization(
    @DrawableRes val customLogo: Int? = null,
    val documentScannerView: DocumentScannerView? = null,
    var documentTutorialView: DocumentTutorialView? = null,
    val documentPreviewView: DocumentPreviewView? = null,
    val aTDPView: ATDPView? = null,
    var biometricTutorialView: BiometricTutorialView? = null,
    var biometricPreviewView: BiometricPreviewView? = null,
    var biometricReaderView: BiometricReaderView? = null,
) : Serializable
```

## `ButtonUiCustomization`

Clase utilizada para personalizar los botones en la interfaz de usuario.

```kotlin
data class ButtonUiCustomization(
    var textSize: Float? = null,
    @ColorRes var buttonTextColor: Int? = null,
    @ColorRes var buttonBackgroundColor: Int? = null,
) : Serializable
```

## `TextUiCustomization`

Clase utilizada para personalizar el texto en la interfaz de usuario.

```kotlin
data class TextUiCustomization(@ColorRes var textColor: Int? = null, var textSize: Float? = null) :
    Serializable
```
## `ATDPView`

La clase ATDPView permite personalizar aspectos del contenido del diálogo encargado de mostrar al usuario el consentimiento para el tratamiento de datos personales.

```kotlin
data class ATDPView(
    var titleCustomization: TextUiCustomization? = null,
    var subtitleCustomization: TextUiCustomization? = null,
    var contentText: TextUiCustomization? = null,
    var secondaryButtonCustomization: ButtonUiCustomization?,
    override var screenBackgroundColor: Int? = null,
    override var primaryButtonCustomization: ButtonUiCustomization?,
) : CommonUiCustomization()
```

## Propiedades

- **titleCustomization**: Personalización del título.
- **subtitleCustomization**: Personalización del subtítulo.
- **contentText**: Personalización del texto de contenido.
- **secondaryButtonCustomization**: Personalización del botón secundario.
- **screenBackgroundColor**: Color de fondo de la pantalla.
- **primaryButtonCustomization**: Personalización del botón principal.

## `BiometricReaderView`

Vista utilizada para personalizar el mensaje del lector biométrico.

```kotlin
data class BiometricReaderView(
    var messageCustomization: TextUiCustomization? = null,
) : Serializable
```
## Propiedades

- **messageCustomization**: Personalización del mensaje mostrado en el lector biométrico.

## `DocumentScannerView`
Clase que permite personalizar la vista del escáner de documentos.

```kotlin
data class DocumentScannerView(
    var titleCustomization: TextUiCustomization? = null,
    var contentTextColor: TextUiCustomization? = null,
    override var screenBackgroundColor: Int? = null,
    override var primaryButtonCustomization: ButtonUiCustomization? = null,
) : CommonUiCustomization()
```
# Propiedades

- **titleCustomization**: Personalización del título.
- **secondaryButtonCustomization**: Personalización del botón secundario.
- **screenBackgroundColor**: Color de fondo de la pantalla.
- **primaryButtonCustomization**: Personalización del botón primario.


