# Proyecto

## Arquitectura general

El sistema está desarrollado utilizando programación orientada a objetos. Cada clase representa una parte específica del sistema y las responsabilidades se distribuyen entre las entidades, la lógica del sistema, el acceso y persistencia de información.

### Flujo general del sistema

```text
Inicio
  │
  ▼
Preparar carpeta DB
  │
  ▼
Cargar información
  │
  ├── Doctores
  ├── Pacientes
  ├── Citas
  └── Administradores
  │
  ▼
Inicio de sesión
  │
  ├── Credenciales incorrectas
  │          │
  │          └── Regresar al inicio de sesión
  │
  ▼
Menú principal
  │
  ├── Registrar doctor
  │
  ├── Registrar paciente
  │
  ├── Registrar cita
  │
  ├── Consultar información
  │
  └── Salir
  │
  ▼
Guardar información
  │
  ▼
Fin
```

## Clases principales

### `Principal`

Es la clase que contiene el método `main` y funciona como punto de entrada de la aplicación.

Sus principales responsabilidades son:

* Iniciar el sistema.
* Preparar la carpeta de datos.
* Cargar la información almacenada.
* Solicitar las credenciales del administrador.
* Mostrar el menú principal.
* Recibir los datos introducidos por el usuario.
* Coordinar las operaciones de registro y consulta.
* Manejar errores de entrada.

---

### `Doctor`

Representa a un médico registrado en el sistema.

Contiene:

* `idDoctor`: identificador único del doctor.
* `nombreCompleto`: nombre completo.
* `especialidad`: especialidad médica.

También proporciona métodos para obtener sus datos y una representación de la información mediante `toString()`.

---

### `Paciente`

Representa a un paciente registrado.

Contiene:

* `idPaciente`: identificador único del paciente.
* `nombreCompleto`: nombre completo.

La clase proporciona métodos para obtener sus datos y convertir la información a formato de texto para su almacenamiento.

---

### `Cita`

Representa una cita médica.

Contiene:

* `idCita`: identificador de la cita.
* `fechaHora`: fecha y hora de la cita.
* `motivo`: motivo de la consulta.
* `doctor`: doctor relacionado con la cita.
* `paciente`: paciente relacionado con la cita.

La clase utiliza objetos `Doctor` y `Paciente` para establecer la relación entre las entidades.

---

### `Administrador`

Representa a un usuario con acceso administrativo al sistema.

Contiene:

* `idAdministrador`: identificador del administrador.
* `contrasena`: contraseña de acceso.

La clase incluye el método `validarAcceso()`, utilizado para comprobar las credenciales introducidas durante el inicio de sesión.

---

### `SistemaCitas`

Es la clase encargada de administrar las colecciones principales del sistema.

Mantiene listas de:

* Doctores.
* Pacientes.
* Citas.
* Administradores.

Entre sus principales operaciones se encuentran:

* Agregar doctores.
* Agregar pacientes.
* Agregar citas.
* Agregar administradores.
* Buscar doctores.
* Buscar pacientes.
* Buscar citas.
* Validar administradores.
* Obtener las listas almacenadas.

---

### `GestorArchivos`

Es la clase responsable de la persistencia de información.

Utiliza archivos CSV almacenados dentro de la carpeta `db`.

Sus principales operaciones son:

* Crear la carpeta `db`.
* Guardar doctores.
* Cargar doctores.
* Guardar pacientes.
* Cargar pacientes.
* Guardar citas.
* Cargar citas.
* Guardar administradores.
* Cargar administradores.

También valida los registros durante la carga y muestra advertencias cuando encuentra información inválida o cuando no puede relacionar una cita con un doctor o paciente existente.

## Relación entre las clases

La relación principal entre las clases puede representarse de la siguiente manera:

```text
                 ┌─────────────────┐
                 │ SistemaCitas    │
                 └────────┬────────┘
                          │
          ┌───────────────┼────────────────┐
          │               │                │
          ▼               ▼                ▼
      ┌────────┐      ┌─────────┐      ┌────────┐
      │ Doctor │      │ Paciente│      │  Cita  │
      └────────┘      └─────────┘      └───┬────┘
                                            │
                                  ┌─────────┴─────────┐
                                  │                   │
                                  ▼                   ▼
                              Doctor              Paciente


      ┌──────────────────┐
      │ Administrador    │
      └──────────────────┘

      ┌──────────────────┐
      │ GestorArchivos   │
      └────────┬─────────┘
               │
               ▼
          Archivos CSV
               │
               ▼
              db/
```

## Persistencia

La información se almacena en archivos CSV:

```text
db/
├── doctores.csv
├── pacientes.csv
├── citas.csv
└── administradores.csv
```

La carpeta `db` y los archivos de datos son utilizados localmente por la aplicación y no se incluyen en el repositorio de GitHub.

## Validaciones

El sistema realiza diferentes validaciones antes de registrar información.

### Doctores

* El identificador no puede estar vacío.
* El identificador debe ser único.
* El nombre debe ser válido.
* La especialidad debe ser válida.

### Pacientes

* El identificador no puede estar vacío.
* El identificador debe ser único.
* El nombre debe ser válido.

### Citas

* El identificador no puede estar vacío.
* El identificador debe ser único.
* El doctor debe existir.
* El paciente debe existir.
* La fecha y hora deben tener un formato válido.
* La fecha y hora no pueden ser anteriores al momento actual.
* El motivo no puede estar vacío.

## Manejo de errores

El sistema utiliza excepciones para manejar situaciones como:

* Errores al crear la carpeta de datos.
* Errores al leer archivos.
* Errores al escribir archivos.
* Fechas u horas con formato incorrecto.
* Datos inválidos en archivos CSV.
* Registros relacionados con doctores o pacientes inexistentes.

Cuando se encuentra un error durante la carga de información, el sistema muestra una advertencia y continúa con el procesamiento de los demás registros cuando es posible.
