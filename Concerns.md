# Identificación de _atributos_

1. Performance: El cliente espera que la visualización, incluyendo todas las herramientas que se integrarán en el sistema, se pueda realizar sin demoras significativas. Nuestro diseño está implementado en el uso de microservicios (librerías) las cuales están diseñadas para cada tipo de herramienta contemplada en el software.
- Rendimiento: Tiempo de respuesta y capacidad del sistema para procesar imagenes de forma rápida.
- Escalabilidad: A medida que el software crezca y se integren mas usuarios y con esto mas datos, es fundamental que el sistema pueda gestionarlo sin que impacte el rendimiento.
- Disponibilidad: Incluye lo anteriormente señalado, una caída del sistema generará retrasos en entrega de información vital.
El diseño del software se basa en la implementación de microservicios en la que cada herramienta es independiente entre sí (existe un microservicio por cada herramienta) y además, por lo que requiere guardar una imagen dentro de una base de datos (en aspectos de tamaño), se decidió indexar cada imagen en una carpeta, cosa que solamente se guardase la ruta hacia la imagen en la base de datos (eliminando posibles trabajos de renderización).

2. El software debe garantizar que las imagenes y los datos médicos estén protegidos, durante el almacenamiento y transmisión. El cliente espera que se cumpla con los estándares de seguridad para manejar la sensibilidad de la información. Este concern impacta directamente en lo que es la seguridad: proteger el acceso a los datos y prevenir cualquier tipo de ataque exterior. Actualmente se cuenta con un solo loggin para controlar el flujo de usuarios en el sistema, aunque es necesario implementar planes de respaldo y recuperación, junto con auditorías para guardar ingresos dentro del sistema (y así identificar posibles intentos de acceso no autorizados).

3. "Necesidad de que el software no sea un ejecutable y pueda ejecutarse en diversas plataformas": El cliente necesita que el software pueda ejecutarse en diversas plataformas sin depender de un ejecutable. Nuestro diseño se basa en el uso de aplicaciones web desarrolladas con tecnologías estándar (HTML, CSS, JavaScript), lo que permite que el software se ejecute directamente en navegadores sin instalaciones adicionales. Además, la arquitectura REST implementada en el backend asegura una comunicación eficiente entre el frontend y el servidor, mientras que la ejecución en la nube garantiza que el software esté disponible desde cualquier dispositivo con conexión a internet.

# Trade-offs

_Rendimiento y Seguridad_ : Dado que se espera un sistema seguro, es necesario sacrificar parte del rendimiento para procesar estas nuevas capas. Desde el otro lado, preocuparnos mas por el rendimiento podría implicar menor seguridad. El riesgo erradica en la posibilidad de un ingreso no autorizado, se podrían exponer datos médicos y/o de pacientes.

