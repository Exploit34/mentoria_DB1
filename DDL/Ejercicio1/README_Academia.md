## Ejercicio 1: Base de Datos para una Academia

1. Agregar columna “telefono” a Estudiantes
    - Agregar una columna tipo VARCHAR(20) que acepte NULL.

2. Crear tabla Profesores

    Crear una tabla llamada Profesores con:

        - id_profesor PK
        - nombre VARCHAR(100) NOT NULL
        - especialidad VARCHAR(100)

3. Modificar tamaño de nombre_curso
    - Aumentar el tamaño de nombre_curso de 120 a 200 caracteres en la tabla Cursos.

4. Crear restricción UNIQUE
    - Hacer que el campo email de Estudiantes sea único.

5. Eliminar columna especialidad
    - Eliminar la columna especialidad de la tabla Profesores.

6. Crear tabla Aulas
    Crear tabla Aulas con:

        - id_aula PK
        - nombre_aula VARCHAR(50)
        - capacidad INT

7. Agregar FK a Cursos
    - Agregar a Cursos una columna id_profesor que sea FK hacia Profesores(id_profesor).

8. Renombrar la tabla Matriculas
    - Renombrar la tabla Matriculas a Inscripciones.

9. Cambiar nombre de columna duracion_horas a horas_totales, sobre la tabla Cursos.

10. Eliminar la tabla Aulas
    - Eliminar completamente la tabla.