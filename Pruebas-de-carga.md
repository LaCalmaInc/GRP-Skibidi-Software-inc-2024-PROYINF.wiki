- Prueba 1: Operacion GET a la pagina de login
  - Se harán 100 solicitudes en 30 segundos al endpoint del login para que retorne el html de este recurso (código 200).
  - Se espera que el tiempo de respuesta sea menor a un segundo.

- Prueba 2: Operacion GET al buscador de visualización
  - Se harán 50 solicitudes en 1 segundos al endpoint del visualizador para que retorne las coincidencias encontradas de este recurso (código 200).
  - Se espera que el tiempo de respuesta sea menor a un segundo.

- Prueba 3: Operación POST al recurso de carga de archivos
  - Se harán 100 solicitudes en 1 segundo al endpoint de la carga de archivos dicom, se espera que responda con error (código 402) ya que por seguridad no se encuentra configurado para que se puedan hacer peticiones POST anónimas.
  - Se espera que el tiempo de respuesta sea menor a un segundo.

La prueba realizada fue la numero 1, este es su grafico de de tiempo de respuesta promedio:

![grafico](https://github.com/user-attachments/assets/6a6900a2-5745-4ba4-b551-ffba593205db)

Como se puede ver, durante toda la prueba el endpoint respondió en un tiempo menor a 5 milisegundos, por lo cual alcanza el resultado esperado.

Cabe destacar que se probó con una mayor cantidad de solicitudes, el numero máximo de solicitudes donde el endpoint se comporta de manera correcta es 1000, para el orden de 10000 solicitudes empiezan a existir retrasos en las respuestas.

El archivo se encuentra en el Git de la aplicación con nombre "testing.jmx"

![image](https://github.com/user-attachments/assets/9dfd3206-7945-416b-86e1-f02589be3e8b)
