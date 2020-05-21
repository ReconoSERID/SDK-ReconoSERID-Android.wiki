## Flujo Convenio tipo "0"

![](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/blob/master/updateflujo0.jpg)

Se debe llamar el servicio solicitarProceso:
* Si el guidCiudadano llega con ceros es por que no existe ese ciudadano por lo cual tienes que crearlo para poder tener su guidCiudadano y luego continuas con el enrolamiento según los servicios que tengas activos.
* Si el guidCiudadano llega es diferente de ceros es que ya existe ese ciudadano por lo cual puedes llamar los demás servicios, incluso el actualizar el ciudadano.

[solicitudProceso](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/Proceso)