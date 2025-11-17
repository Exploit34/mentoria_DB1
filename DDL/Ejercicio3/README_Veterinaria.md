## Ejercicio 3: Base de Datos para una Veterinaria

1. Crear tabla Mascotas

    Crea una tabla llamada Mascotas con:

        - id INT PK AI
        - nombre VARCHAR(50)
        - especie ENUM('perro','gato','ave','reptil','otro')
        - fecha_nacimiento DATE

2. Crear tabla Clientes

    Crea la tabla Clientes con:

        - id INT PK AI
        - nombre VARCHAR(80)
        - telefono VARCHAR(20)
3. Relación 1 a N

    Crea la tabla Consultas:

        - id INT PK AI
        - mascota_id INT FK → Mascotas(id)
        - cliente_id INT FK → Clientes(id)
        - fecha_consulta DATE
        - motivo TEXT

4. Agregar columna a Clientes
    
    Agrega:
    - email VARCHAR(80) UNIQUE

5. Modificar tipo de columna

    Modifica telefono para que sea:
    - telefono VARCHAR(15)

6. Eliminar una columna
    - Elimina la columna fecha_nacimiento de Mascotas.

7. Crear tabla Veterinarios

    Crea una tabla Veterinarios con:

        - id INT PK AI
        - nombre VARCHAR(80)
        - especialidad VARCHAR(50)
        - salario DECIMAL(8,2) CHECK(salario > 0)

8. Agregar llave foránea

    Agrega a Consultas una columna:

        - veterinario_id INT

    Y convierte este campo en FK → Veterinarios(id).

9. Crear una vista

    Crea una vista vista_consultas_detalle que muestre:

        - nombre de mascota
        - nombre de cliente
        - nombre del veterinario
        - motivo
        - fecha_consulta

10. Borrar tabla
    - Elimina completamente la tabla Veterinarios.