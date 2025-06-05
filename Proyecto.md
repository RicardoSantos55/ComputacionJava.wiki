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
![1](https://github.com/user-attachments/assets/3ec989ca-4735-4421-8bce-4da7c5681bcc)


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
