# Base de Datos
Para esta etapa del proyecto inicial, el sistema _"Portfolio Inteligente"_ gestiona usuarios con dos tipos de roles: **administrador** y **estándar**, por esto el modelo de base de datos se puede represetnar con una sola entidad. Esta tabla tiene el objetivo de almacenar los datos de todas las personas registradas en el sistema. 

![Diagrama_de_Clases_Ev3-Página-1 drawio](https://github.com/user-attachments/assets/2459c20b-b201-484c-81a8-b472d5c6d179)

## Modelo Relacional
### Justificación de la normalización:
* Todos los atributos son atómicos (1FN).
* Cada atributo depende funcionalmente de la clave primaria (2FN).
* No existen dependencias transitivas (3FN).
### Observacones: 
* El campo email debe ser único para evitar que 2 o más usuarios se registren con el mismo correo electrónico.
* El campo rol no se encuentra en una tabla aparte, ya que solo admite dos valores fijos: 'admin' y 'estandar'. Para forzar esto, se usa una restricción CHECK.
