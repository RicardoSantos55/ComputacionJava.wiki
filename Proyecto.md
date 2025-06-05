# Proyecto

## Diagrama de clases

- Usuario (abstracta)
  - Atributos: id, nombre, contraseña
  - Métodos: verificarLogin()

  - Heredan:
    - Administrador
    - Paciente

- Doctor
  - Atributos: id, nombre, especialidad

- Cita
  - Atributos: id, fechaHora, motivo, doctorId, pacienteId

- Archivo
  - Método estático: guardar()

- Main
  - Controlador principal del programa

## Diagrama de flujo

![](https://lh3.googleusercontent.com/keep-bbsk/AFgXFlKBhdddvPRppV2nk_pOjaFwRufDiNC0iGVxdSY003SgRejWfMqcJgnX0dM5oUi1CFI3w6SMwVyw2lJ_YTG-XFpykuZrmiWzkHFe-3Fv7_Tn_OTKIsdXaw=s512)
## Descripción de clases

**Main**  
Contiene el método `main()` y el flujo principal del sistema (login y menú).

**Administrador**  
Extiende de Usuario. Tiene acceso al sistema mediante login.

**Paciente**  
Extiende de Usuario. Puede ser vinculado a citas.

**Doctor**  
Contiene información de los médicos del sistema.

**Cita**  
Guarda la información de las citas médicas y sus relaciones.

**Archivo**  
Clase que permite guardar datos en archivos `.txt` (simulando una base de datos).
