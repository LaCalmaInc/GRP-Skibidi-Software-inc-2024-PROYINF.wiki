- Prueba 1: Operacion GET a la pagina de login
  - Se haran 100 solicitudes en 30 segundos al endpoint del login para que retorne el html de este recurso (codigo 200).
  - Se espera que el tiempo de respuesta sea menor a un segundo.

- Prueba 2: Operacion GET a la pagina principal
  - Se haran 100 solicitudes en 30 segundos al endpoint de la pargina principal para que retorne el html de este recurso (codigo 200).
  - Se espera que el tiempo de respuesta sea menor a un segundo.

- Prueba 3: Operacion POST al recurso de carga de archivos
  - Se haran 100 solicitudes en 30 segundos al endpoint de la carga de archivos dicom, se espera que responda con subida exitosa (codigo 302).
  - Se espera que el tiempo de respuesta sea menor a un segundo.

La prueba realizada fue la numero 1, este es su grafico de de tiempo de respuesta promedio:

![grafico](https://github.com/user-attachments/assets/6a6900a2-5745-4ba4-b551-ffba593205db)

Como se puede ver, durante toda la prueba el endpoint respondio en un tiempo menor a 5 milisegundos, por lo cual alcanza el resultado esperado.

Cabe destacar que se probó con una mayor cantidad de solicitudes, el numero maximo de solicitudes donde el endpoint se comporta de manera correcta es 1000, para el orden de 10000 solicitudes empiezan a existir retrasos en las respuestas.
