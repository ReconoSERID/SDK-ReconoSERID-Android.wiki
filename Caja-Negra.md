### Descripción ###

BlackBoxActivity es una actividad que funciona como un **flujo cerrado** con todas las vistas pre-renderizadas, diseñada para operaciones biométricas seguras y de alto rendimiento. Controla completamente su entorno de ejecución para garantizar consistencia en las validaciones.

### Características Clave ###

* **Entorno controlado:** Todas las vistas están precargadas

* **Flujo autónomo:** No depende de otras actividades

* **Alto rendimiento:** Optimizado para procesos biométricos

* **Modo seguro:** Previene interferencias externas

### Parámetros de Configuración ###

Parámetro           | Tipo          |  Default    |  Descripción
------------------- | ------------- | ------------- | -------------
 IntentExtras.PREVIEW           | Boolean | Variable        | Habilita vista previa biométrica
IntentExtras.RECOMMENDATIONS_TUTORIAL| Boolean | Variable           | Muestra tutorial de recomendaciones
IntentExtras.RESULT           | Boolean | Variable        | Muestra resultados del proceso
IntentExtras.TIME_OUT_BIOMETRIC| Long | Variable           | Tiempo máximo en milisegundos (ms)
IntentExtras.RETRY_BIOMETRIC_NUMBER           | Int | Variable        | Número máximo de reintentos
IntentExtras.ATDP| Boolean | False           | Habilita modo ATDP
IntentExtras. RETOS           | Boolean | False        | Habilita modo de retos
IntentExtras. BLACK_BOX | Boolean | True           | **Activa el modo BlackBox** (flujo cerrado)
IntentExtras. SOUND           | Boolean | True        | Habilita sonidos del sistema
IntentExtras. UI_CUSTOMIZATION | Parcelable | Variable           | Personalización de interfaz