      

Este apartado describe cómo customizar el SDK para ajustar los textos de las vistas de Biometría y Documento A través de las configuraciones disponibles, puedes adaptar las vistas del SDK a los requerimientos específicos de tu aplicación.

# **Textos Vista Tutorial Biometría y Documento** #

## **Elementos que se pueden customizar:** 
1. Titulo
2. Subtitulo
3. Requerimiento de iluminación
4. Requerimiento de ubicación
5. Requerimiento de reflejos
6. Requerimiento de imagen clara
7. Requerimiento de accesorios
8. Texto del Botón principal
9. animación

## **Pasos para la implementación:**
1. importar el SDK
```swift
import ReconoSerSDK
```
2. al importar el SDK se tiene acceso a los métodos de `BiometricConfiguration` y `DocumentConfiguration` los cuales cuentan con el método encadenado `tutorialConfiguration` y este recibe un objeto de tipo `TutorialConfiguration`
```swift
BiometricConfiguration().tutorialConfiguration(tutorialConfiguration())
DocumentConfiguration().tutorialConfiguration(tutorialConfiguration())
```

**el objeto `TutorialConfiguration` recibe los siguientes parámetros:**

* title`:String?`
* subTitle`:String?`
* lightingRequirement`:String?`
* locationRequirement`:String?`
* higlightsRequirement`:String?`
* blurRequirement`:String?`
* accessoriesRequirement`:String?`
* permissionRequest`:String?`
* permissionGranted`:String?`
* buttonTitle`:String?`
* animation`:LottieAnimation?`

>Advertencia:
> 
> Los valores proporcionados en los parámetros pueden ser nil. En caso de que alguno de estos valores se pase como nil, se utilizará el valor por defecto establecido en el SDK.

## **Ejemplo:**
```swift
let tutConfig = TutorialConfiguration(
            title: "Titulo de Ejemplo",
            subTitle: "Subtitulo de Ejemplo",
            buttonTitle: "Boton de Ejemplo"
        )

BiometricConfiguration()
       .tutorialConfiguration(tutConfig)
```