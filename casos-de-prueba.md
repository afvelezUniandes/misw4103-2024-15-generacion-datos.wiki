# Estrategias de generación de datos

## Escenarios de prueba con datos a-priori

La estrategia utilizada para estos escenarios es el uso de datos a-priori almacenados en un archivo JSON (posts-data.json). Este enfoque permite tener un conjunto predefinido de datos de prueba consistentes y controlados para cada escenario.

## Casos de Prueba

| Id | Funcionalidad | Caso de Prueba | Descripción del Caso | Estrategia | Responsable |
|---|---------------|----------------|---------------------|------------|-------------|
| E0001 | Gestión de Posts | Crear post básico | Validar la creación de un post con título y contenido básico ("Lorem ipsum dolor sit amet") | Datos a-priori (posts-data.json) | Paula Sandoval |
| E0002 | Gestión de Posts | Validar error de título largo | Verificar el manejo de errores con un título que excede 255 caracteres | Datos a-priori (posts-data.json) | Paula Sandoval |
| E0003 | Gestión de Posts | Crear post con caracteres especiales | Validar la creación de un post con caracteres especiales (!@#$%^&*()) en el título | Datos a-priori (posts-data.json) | Paula Sandoval |
| E0004 | Gestión de Posts | Crear post como borrador | Verificar la creación y persistencia de un post en estado borrador | Datos a-priori (posts-data.json) | Paula Sandoval |
| E0005 | Gestión de Posts | Crear post con título corto | Validar la creación de un post con título de una sola palabra ("Lorem") | Datos a-priori (posts-data.json) | Paula Sandoval |
| E0006 | Gestión de Posts | Crear post con título numérico | Comprobar la creación de un post con números en el título ("12345 Lorem ipsum") | Datos a-priori (posts-data.json) | Paula Sandoval |
| E0007 | Gestión de Posts | Crear post con título en otro idioma | Verificar la creación de un post con caracteres en chino ("你好") | Datos a-priori (posts-data.json) | Paula Sandoval |
| E0008 | Gestión de Posts | Programar publicación de post | Validar la programación de publicación para una fecha específica (2024-12-31) | Datos a-priori (posts-data.json) | Paula Sandoval |
| E0009 | Gestión de Posts | Crear y editar post | Comprobar la edición de un post cambiando su título original por uno nuevo | Datos a-priori (posts-data.json) | Paula Sandoval |
| E0010 | Gestión de Posts | Crear y eliminar post | Validar el proceso de eliminación de un post publicado | Datos a-priori (posts-data.json) | Paula Sandoval |


## Escenario aleatorio

La estrategia utilizada para estos escenarios es la generación de datos aleatorios utilizando la biblioteca Faker.js. Al ser aleatorios los datos permite tener datos diferentes para cada ejecución de las pruebas, aumentando la cobertura y la probabilidad de encontrar errores.

## Casos de Prueba

| Id | Funcionalidad | Caso de Prueba | Descripción del Caso | Estrategia | Responsable |
|---|---------------|----------------|---------------------|------------|-------------|
| E0001 | Gestión de Posts | Crear post con título aleatorio | Validar la creación de un post con título y descripción aleatorios | Datos aleatorios (Faker.js) | Paula Sandoval |
| E0002 | Gestión de Posts | Validar límite de caracteres en título | Verificar el manejo de errores cuando el título excede 255 caracteres | Datos aleatorios (Faker.js) | Paula Sandoval |
| E0003 | Gestión de Posts | Crear post con caracteres especiales | Validar la creación de posts con caracteres especiales en el título | Datos aleatorios (Faker.js) | Paula Sandoval |
| E0004 | Gestión de Posts | Crear y editar post | Comprobar la funcionalidad de edición de posts publicados | Datos aleatorios (Faker.js) | Paula Sandoval |
| E0005 | Gestión de Posts | Programar publicación de post | Verificar la programación de publicación de posts | Datos aleatorios (Faker.js) | Paula Sandoval |
| E0006 | Gestión de Posts | Crear post como borrador | Validar la creación de posts en estado borrador | Datos aleatorios (Faker.js) | Paula Sandoval |
| E0007 | Gestión de Posts | Crear post con título corto | Verificar la creación de posts con títulos de una sola palabra | Datos aleatorios (Faker.js) | Paula Sandoval |
| E0008 | Gestión de Posts | Crear post con título numérico | Comprobar la creación de posts con títulos numéricos | Datos aleatorios (Faker.js) | Paula Sandoval |
| E0009 | Gestión de Posts | Crear y eliminar post | Validar el proceso de eliminación de posts | Datos aleatorios (Faker.js) | Paula Sandoval |
| E0010 | Gestión de Posts | Crear post con título en otro idioma | Verificar el manejo de caracteres en diferentes idiomas | Datos aleatorios (Faker.js) | Paula Sandoval |
| E0011 | Gestión de Posts | Verificar historial de cambios | Comprobar la funcionalidad de historial de posts | Datos aleatorios (Faker.js) | Paula Sandoval |
| E0012 | Gestión de Posts | Verificar preview de post | Validar la vista previa antes de publicar | Datos aleatorios (Faker.js) | Paula Sandoval |
| E0013 | Gestión de Posts | Despublicar post | Comprobar el proceso de despublicación de posts | Datos aleatorios (Faker.js) | Paula Sandoval |
| E0014 | Gestión de Páginas | Crear página con título y descripción aleatoria | Validar la creación de una página utilizando datos aleatorios | Datos aleatorios (Faker.js) | Paula Sandoval |
| E0015 | Gestión de Páginas | Crear página con título HTML | Verificar el manejo de contenido HTML en el título | Datos aleatorios (Faker.js) | Paula Sandoval |
| E0016 | Gestión de Páginas | Crear página y programar publicación | Comprobar la funcionalidad de programación de publicación | Datos aleatorios (Faker.js) | Paula Sandoval |
| E0017 | Gestión de Páginas | Crear página con contenido extenso | Validar la creación de páginas con contenido largo | Datos aleatorios (Faker.js) | Paula Sandoval |
| E0018 | Gestión de Páginas | Validar límite de caracteres en título | Verificar el manejo de errores con títulos extensos | Datos aleatorios (Faker.js) | Paula Sandoval |
| E0019 | Gestión de Páginas | Despublicar página | Comprobar el proceso de despublicación de páginas | Datos aleatorios (Faker.js) | Paula Sandoval |
| E0020 | Gestión de Páginas | Crear página como borrador | Validar la creación de páginas en estado borrador | Datos aleatorios (Faker.js) | Paula Sandoval |

