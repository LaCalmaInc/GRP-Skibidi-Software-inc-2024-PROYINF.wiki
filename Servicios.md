Para este proyecto, no se utilizo ninguna API pero proponemos la siguiente para cumplir con los objetivos propuestos: **API DICOMWeb**

¿Por que no implementamos la API?

Cuando descubrimos la API ya teníamos listo casi todo el proyecto, además de que se necesita una cuenta de microsoft azure (de paga) para usarla.

## Requisitos Previos

Para empezar, se debe tener instalados los siguientes paquetes de Python:
- `requests`: Para realizar solicitudes HTTP.
- `pydicom`: Para manipular archivos DICOM.

## Usos

- Esta API nos permite recuperar múltiples exámenes de un paciente dado su nombre o la id del estudio, para poder obtener todas las imágenes y también nos permite mostrar varias imágenes a la vez, para que el medico pueda observar la evolución del paciente con respecto al tiempo.
- DICOMWeb también entrega un fácil manejo de las bases de dato donde se encuentran los archivos DCM, permitiendo un sencillo almacenamiento en la BD del servidor que se esté utilizando con el método POST.
- Finalmente, esta API nos permite recuperar imágenes que cumplen con datos específicos del paciente al utilizar el método GET, permitiendo realizar una búsqueda por filtros como el RUT del paciente, maquinaria, fecha del examen, entre otros.

## Conclusión
Los usos descritos anteriormente son unas pocas solicitudes que se le pueden hacer a esta API, principalmente para ayudar con poder concretar lo solicitado por el cliente a través de las historias de usuarios entregadas para el proyecto.