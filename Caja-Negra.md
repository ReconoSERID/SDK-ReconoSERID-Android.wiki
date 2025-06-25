### Descripción ###

BlackBoxActivity es una actividad que funciona como un **flujo cerrado** con todas las vistas pre-renderizadas, diseñada para operaciones biométricas seguras y de alto rendimiento. Controla completamente su entorno de ejecución para garantizar consistencia en las validaciones.

### Características Clave ###

**Entorno controlado:** Todas las vistas están precargadas

**Flujo autónomo:** No depende de otras actividades

**Alto rendimiento:** Optimizado para procesos biométricos

**Modo seguro:** Previene interferencias externas

### Parámetros de Configuración ###

Parámetro           | Tipo          |  Requerido    |  Descripción
------------------- | ------------- | ------------- | -------------
 searchId           | SearchForDocument | SI        | Objeto donde estan los datos a enviar
 CallbackSearchForDocument| Callback | SI           | Retorna un RespondSearchDocument y RespuestaTransaccion