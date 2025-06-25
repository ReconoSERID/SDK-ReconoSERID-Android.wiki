###  Configuración del Sonido  ###

El sistema permite controlar los sonidos de accesibilidad mediante un parámetro en los Intents:

```
*// Para activar los sonidos
intent.putExtra(IntentExtras.SOUND, true)

*// Para desactivar los sonidos
intent.putExtra(IntentExtras.SOUND, false)
```

###  Actividades Compatibles  ###

Este parámetro puede enviarse a las siguientes actividades:

#### 1. BiometricReaderActivity ####

```
 Intent(context, BiometricReaderActivity::class.java).apply {
     putExtra(IntentExtras.SOUND, true)
     startActivity(this)
 }

```

#### 2. BlackBoxActivity ####

```
 Intent(context, BlackBoxActivity::class.java).apply {
     putExtra(IntentExtras.SOUND, false) // Ejemplo desactivado
     startActivity(this)
 }

```

#### 3. DocumentAdActivity ####

```
 Intent(context, DocumentAdActivity::class.java).apply {
     putExtra(IntentExtras.SOUND, true)
     addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)
     startActivity(this)
 }
```

.El valor por defecto es false (sonidos NO activados)

