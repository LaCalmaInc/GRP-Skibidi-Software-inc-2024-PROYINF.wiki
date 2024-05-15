# Framework, lenguaje y versiones

Para el proyecto usaremos el framework de Django en la versión 5.0.6.

Estaremos trabajando con python versiones entre la 3.11 y 3.12.1 esto porque Django no soporta versiones de python tan actualizadas como la 3.13.

# Para correr el codigo
  Tener python instalado
  Instalar django version 5.0.6.
  Escribir esto en linea de comandos de windows para descarga exacta: py -m pip install Django==5.0.6

  Luego de tener instalado Django, descargar la carpeta INF236 alojada en el branch main del github.
  Abrir el proyecto con su IDE favorito y abrir una terminal que tenga como ruta la carpeta main.
  
  ![image](https://github.com/LaCalmaInc/GRP-Analysis-Enjoyers-2024-PROYINF/assets/91389965/e97b0546-fcbd-4b86-8e45-5a63afc1da4c)


  Instalar la libreria pydicom: ``pip install pydicom``

  Instalar crispy forms: ``pip install django-crispy-forms``

  Instalar bootstrap: ``pip install crispy-bootstrap5``

  Instalar pillow: ``pip install Pillow``

  Instalar numpy: ``pip install numpy`` (aunque por el momento no se ocupa para nada)

Luego de tener todo instalado ejecutar el siguiente comando en la terminal:

``py manage.py runserver``


luego de ejecutar el comando si todo sale bien debiese aparecer este mensaje:

![image](https://github.com/LaCalmaInc/GRP-Analysis-Enjoyers-2024-PROYINF/assets/91389965/9300667a-f603-4713-9979-7473e0f415c5)

En donde en la dirección que nos da es donde se encuentra el servidor.

Las paginas desarrolladas hasta el momento son: 
- /session/cargar
- /session/ver

con solo la dirección tendremos el siguiente mensaje:

![image](https://github.com/LaCalmaInc/GRP-Analysis-Enjoyers-2024-PROYINF/assets/91389965/183f3920-214b-42ca-bad8-271969c4f3b2)

en el cual ahí mismo nos indica cuales son las urls a las que se pueden acceder.



