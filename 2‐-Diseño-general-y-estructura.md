# Planificador de Proyectos Empresariales
## Módulo: Iniciación a la Programación y Base de Datos
### Proyecto seleccionado por el Grupo 3: Portfolio Inteligente

### Diseño general y estructura
Para esta primera instancia, desarrollamos un sistema Portfolio Inteligente utilizando el lenguaje python. Presenta un enfoque modular y se basa en los principios de programación orientado a objetos. Está dividido en 3 módulos básicos:
* **main.py** --> que maneja el menú y la interacción general con el usuario
* **auth.py** --> contiene las funciones para validar el email, validar rol y validar contraseña.  Asegurando tambn que esos emails sean válidos y únicos.
* **usuarios.py** --> define las clases Usuario y Administrador, gestiona la lista global de usuarios y ofrece funciones para el registro, inicio de sesión, modificación, eliminación y visualización de usuarios.

_Además, incluimos un módulo adicional services y una carpeta tests con 2 archivos, pensados para futuras mejoras del sistema, aunque en esta primera instancia no han sido utilizadas._
