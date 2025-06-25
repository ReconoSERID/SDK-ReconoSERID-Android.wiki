### TextUiCustomization ###

En la clase TextUiCustomization, el parámetro text permite modificar el texto de la vista a la que pertenece.

```

data class TextUiCustomization(  
    var textColor: ColorTheme? = null,  
    var textSize: Float? = null,  
    var text: String? = null,  
) : Serializable

```