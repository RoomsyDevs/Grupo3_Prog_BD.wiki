## 1. Clase Usuario
La clase Usuario representa a cualquier persona registrada en el sistema, ya sea con rol de administrador o estándar. 
### Atributos
* nombre: nombre del usuario.
* apellido: apellido del usuario.
* email: correo electrónico único del usuario.
* contraseña: string que representa la clave de acceso del usuario.
* rol: puede ser "admin" o "estandar".

### Sus métodos principales son:
* Esta clase se implementa con el decorador @dataclass, lo que permite que el constructor __init__() sea generado automáticamente.

## 2. Clase Administrador
La clase Administrador es una subclase de Usuario y representa a aquellos usuarios que tienen privilegios de administración. Hereda todos los atributos de Usuario pero fuerza el valor del rol a "admin" desde su constructor. El atributo rol no se pasa como parámetro, es directamente asignado.

![Diagrama_de_Clases_Ev3_1](https://github.com/user-attachments/assets/db37d9a0-d32b-4b56-b6c4-a34a5c2e8c35)

### Funciones externas asociadas: 
El sistema define una serie de funciones externas que operan sobre objetos de tipo Usuario o Administrador. Estas funciones no están dentro de la clase, pero interactúan directamente con ella:
* def registrar_usuario()
* def iniciar_sesion()
* def modificar_usuario(admin)
* def eliminar_usuario(admin)
* def mostrar_usuarios()

Estas funciones se encargan de realizar las operaciones básicas sobre la lista global de usuarios, implementando validaciones específicas, como evitar que administradores se modifiquen o eliminen a sí mismos.

### Almacenamiento temporal
Todos los usuarios se almacenan momentáneamente en una lista global llamada usuarios, definida en el módulo usuarios.py.
