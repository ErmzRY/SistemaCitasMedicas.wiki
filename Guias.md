# Guías

## 1. Requisitos

Para ejecutar el proyecto se necesita:

* Java JDK 27 o compatible con la versión utilizada para compilar.
* IntelliJ IDEA para trabajar con el código fuente.
* Maven para construir el proyecto.

## 2. Configuración del proyecto

### Abrir el proyecto

1. Clonar o descargar el repositorio desde GitHub.
2. Abrir la carpeta `SistemaCitasMedicas` en IntelliJ IDEA.
3. Esperar a que IntelliJ IDEA reconozca el proyecto Maven.
4. Verificar que el proyecto utilice el JDK correspondiente.
5. Esperar a que Maven descargue y configure las dependencias.

### Configuración de Maven

El archivo `pom.xml` contiene la configuración del proyecto y utiliza Maven Shade Plugin para generar un JAR ejecutable.

La clase principal configurada para iniciar la aplicación es:

```text
com.sistemacitas.Principal
```

## 3. Ejecutar desde IntelliJ IDEA

Para ejecutar el sistema directamente desde IntelliJ IDEA:

1. Abrir la clase `Principal.java`.
2. Localizar el método `main`.
3. Presionar el botón ▶ junto al método `main`.
4. Seleccionar **Run 'Principal.main()'**.
5. La aplicación se iniciará en la consola.

Al iniciar el sistema se solicita el identificador y contraseña del administrador.

El administrador inicial utilizado para la aplicación es:

```text
Identificador: admin01
Contraseña: 12345
```

## 4. Estructura de datos

Al iniciar el sistema se prepara automáticamente la carpeta:

```text
db/
```

Dentro de esta carpeta se almacenan los archivos:

```text
doctores.csv
pacientes.csv
citas.csv
administradores.csv
```

Si los archivos no existen, el sistema puede crearlos automáticamente.

## 5. Generar el JAR ejecutable

El proyecto utiliza Maven Shade Plugin para generar un JAR ejecutable.

### Desde IntelliJ IDEA

1. Abrir el panel **Maven**.
2. Seleccionar el proyecto `SistemaCitasMedicas`.
3. Abrir **Lifecycle**.
4. Ejecutar `clean`.
5. Ejecutar `package`.

Si la construcción termina correctamente, Maven mostrará:

```text
BUILD SUCCESS
```

El archivo generado se encontrará en:

```text
target/SistemaCitasMedicas-1.0-SNAPSHOT.jar
```

## 6. Ejecutar el JAR

Desde una terminal ubicada en la carpeta principal del proyecto se puede ejecutar:

```text
java -jar target/SistemaCitasMedicas-1.0-SNAPSHOT.jar
```

En Windows, si el comando `java` no está configurado en el PATH, se puede utilizar directamente la ruta al ejecutable de Java.

Ejemplo:

```text
"C:\ruta\al\jdk\bin\java.exe" -jar "target\SistemaCitasMedicas-1.0-SNAPSHOT.jar"
```

## 7. Funcionamiento básico

Al ejecutar la aplicación:

1. Se prepara la carpeta de datos.
2. Se cargan los doctores.
3. Se cargan los pacientes.
4. Se cargan las citas.
5. Se cargan los administradores.
6. Se solicita el inicio de sesión.
7. Se muestra el menú principal.

Desde el menú se pueden registrar doctores, pacientes y citas, además de consultar información.

## 8. Crear un doctor

Seleccionar la opción correspondiente en el menú e introducir:

```text
Identificador
Nombre completo
Especialidad
```

El identificador debe ser único.

## 9. Crear un paciente

Seleccionar la opción correspondiente e introducir:

```text
Identificador
Nombre completo
```

El identificador debe ser único.
