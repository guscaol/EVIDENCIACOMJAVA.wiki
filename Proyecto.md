# Diagrama de flujo


https://github.com/guscaol/EVIDENCIACOMJAVA/blob/master/diagrama_flujo_cita.png

## Clases incluidas

El proyecto está contenido en un solo archivo principal App.java con clases internas.

## Clases principales:

App
Clase principal con el método main. Controla el flujo general del programa y el menú de opciones.

## Métodos:

main(String[] args): arranque de la aplicación.

ensureDbFiles(): valida y regenera los archivos CSV si no existen.

login(): controla acceso de administradores.

menuPrincipal(): muestra el menú con las operaciones del sistema.

### Doctor
Representa un doctor.

Variables: id, nombre, especialidad.

### Paciente
Representa un paciente.

Variables: id, nombre.

### Cita
Representa una cita médica.

Variables: id, fechaHora, motivo, doctorId, pacienteId.

### Admin
Representa un administrador.

Variables: id, nombre, password.# 