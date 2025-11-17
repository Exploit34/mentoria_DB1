## Ejercicio 2: Base de Datos para un Cine

1. Crear la tabla Peliculas

    Crea una tabla llamada Peliculas con:

        - id INT PK AI
        - titulo VARCHAR(100)
        - duracion_min INT
        - clasificacion ENUM('A','B','B15','C')
        - fecha_estreno DATE

2. Crear la tabla Salas

    Crea la tabla Salas con:

        - id INT PK AI
        - nombre VARCHAR(50)
        - capacidad INT NOT NULL CHECK(capacidad > 0)

3. Crear tabla Funciones

    Crea la tabla Funciones con:

        - id INT PK AI
        - pelicula_id INT FK → Peliculas(id)
        - sala_id INT FK → Salas(id)
        - hora_funcion TIME
        - precio DECIMAL(6,2)

4. Agregar columna a Peliculas

    Agrega la columna:
    
        - idioma VARCHAR(30)

5. Modificar el tipo de un campo

    Modifica el campo precio de la tabla Funciones para que sea:

        - precio DECIMAL(8,2)

6. Eliminar una columna
    - Elimina la columna fecha_estreno de la tabla Peliculas.

7. Crear tabla Empleados

    Crea una tabla Empleados con:

        - id INT PK AI
        - nombre VARCHAR(80)
        - puesto VARCHAR(40)
        - salario DECIMAL(10,2) CHECK(salario >= 1000)

8. Crear un índice
    - Crea un índice sobre el campo titulo de la tabla Peliculas.

9. Crear una vista

    Crea una vista vista_funciones_completas que muestre:

        - título de la película
        - nombre de la sala
        - hora de función
        - precio

10. Eliminar una tabla
    - Elimina la tabla Salas completamente.