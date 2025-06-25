### ** Configuración del Sonido ** ###

El sistema permite controlar los sonidos de accesibilidad mediante un parámetro en los Intents:

```
*// Para activar los sonidos
intent.putExtra(IntentExtras.SOUND, true)

*// Para desactivar los sonidos
intent.putExtra(IntentExtras.SOUND, false)
```

### ** Actividades Compatibles ** ###

Este parámetro puede enviarse a las siguientes actividades:

#### 1. BiometricReaderActivity ####

```
 Intent(context, BiometricReaderActivity::class.java).apply {
     putExtra(IntentExtras.SOUND, true)
     startActivity(this)
 }

```

