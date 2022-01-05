Welcome to the registroVacunacion wiki!
# Descripción de la aplicación
El proyecto para desarrollarse trata sobre la creación e integración de un registro unificado para el proceso de vacunación que se está llevando a cabo en el país, la necesidad surge por el motivo de la falta de control sobre las personas que ya han sido vacunadas y las que necesitan ser vacunadas.  Para su desarrollo vamos a enfocar al sistema a que se permita la consulta de la información de vacunación de la persona, siendo estos datos si ya fue vacunado, cuando fue, cuál vacuna, la fecha de esta y cuando le toca la siguiente dosis. 
El sistema tiene como principal característica la posibilidad de registrar las dosis aplicadas a un paciente, así mismo indicar el centro, localidad y fecha donde fue aplicada la inyección, también registrar cual fue el profesional encargado del proceso de vacunación. El sistema brindará información al usuario sobre su lugar de vacunación. 

# Casos de uso
## Registrar aplicación de vacuna
Actores: Profesional de la salud
Descripción: El profesional de la salud registrará sus datos, datos del paciente, lugar, fecha, hora y número de la dosis aplicada (1 o 2) 
Flujo básico: 
> 1. El sistema carga la CI del profesional de la salud ingresada en el inicio de sesión. 
> 2. El Profesional de la salud ingresa la CI del paciente. 
> 3. El sistema muestra el formulario con la información del paciente.
> 4. El Profesional de la salud selecciona el tipo de vacuna. 
> 5. El sistema permite seleccionar cual dosis está siendo aplicada.
> 6. El Profesional de la salud selecciona la dosis correspondiente. 
> 7. El Profesional ingresa el lugar (Provincia, Cantón, ciudad, recinto y mesa) donde está siendo aplicada la vacuna. 
> 8. El sistema carga automáticamente la fecha en la que se hace el registro. 
> 9. El profesional de la salud presiona el botón Registrar. 
> 10. El sistema presenta una ventana de confirmación.  
> 11. El profesional de la salud confirma el Registro. 
> 12. El sistema guarda el registro y te devuelve a la pantalla de búsqueda.

Precondiciones:
El actor inició de sesión. 

Postcondición:
Registro ingresado al sistema. 

Flujos alternos:
> A. Usuario no encontrado.
>> En el paso 2 el sistema indica que no se encuentra el usuario o paciente y muestra una alerta indicando no que no se encontró.
> B. Cancelar confirmación. 
>> En el paso 10. El profesional no realiza la confirmación del registro, en cambio cancela la operación haciendo clic fuera de la ventana de confirmación. 

Escenarios:
> Exitosos:
>> Registro de vacunación del paciente ingresado.
>> Flujo normal
>> Registro de vacunación de una sola dosis.
>> Flujo normal + vacuna de una dosis.

> Fallidos:
>> Flujo básico + cancelar ingreso. 
