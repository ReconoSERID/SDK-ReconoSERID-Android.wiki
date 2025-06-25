### Descripción ###

BlackBoxActivity es una actividad que funciona como un **flujo cerrado** con todas las vistas pre-renderizadas, diseñada para operaciones biométricas seguras y de alto rendimiento. Controla completamente su entorno de ejecución para garantizar consistencia en las validaciones.

### Características Clave ###

**Entorno controlado:** Todas las vistas están precargadas

**Flujo autónomo:** No depende de otras actividades

**Alto rendimiento:** Optimizado para procesos biométricos

**Modo seguro:** Previene interferencias externas

### Parámetros de Configuración ###

Parámetro           | Tipo          |  Default    |  Descripción
------------------- | ------------- | ------------- | -------------
 IntentExtras.PREVIEW           | Boolean | Varialbe        | Habilita vista previa biométrica
IntentExtras.RECOMMENDATIONS_TUTORIAL| Boolean | Varialbe           | Muestra tutorial de recomendaciones
IntentExtras.RESULT           | Boolean | Varialbe        | Habilita vista previa biométrica
IntentExtras.TIME_OUT_BIOMETRIC| Long | Varialbe           | Muestra tutorial de recomendaciones
IntentExtras.RETRY_BIOMETRIC_NUMBER           | Int | Varialbe        | Habilita vista previa biométrica
IntentExtras.ATDP| Boolean | False           | Muestra tutorial de recomendaciones
IntentExtras. RETOS           | Boolean | False        | Habilita vista previa biométrica
IntentExtras. BLACK_BOX | Boolean | True           | Muestra tutorial de recomendaciones
IntentExtras. SOUND           | Boolean | True        | Habilita vista previa biométrica
IntentExtras. UI_CUSTOMIZATION | Parcelable | Varialbe           | Muestra tutorial de recomendaciones