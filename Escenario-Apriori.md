La estrategia utilizada para estos escenarios es el uso de datos a-priori almacenados en un archivo JSON (posts-data.json). Este enfoque permite tener un conjunto predefinido de datos de prueba consistentes y controlados para cada escenario.

## Casos de Prueba

| Id | Funcionalidad | Caso de Prueba | Descripción del Caso | Estrategia 
|---|---------------|----------------|---------------------|------------
| E001 | Gestión de Posts | Crear post básico | Validar la creación de un post con título y contenido básico ("Lorem ipsum dolor sit amet") | Datos a-priori
| E002 | Gestión de Posts | Validar error de título largo | Verificar el manejo de errores con un título que excede 255 caracteres | Datos a-priori
| E003 | Gestión de Posts | Crear post con caracteres especiales | Validar la creación de un post con caracteres especiales (!@#$%^&*()) en el título | Datos a-priori
| E004 | Gestión de Posts | Crear post como borrador | Verificar la creación y persistencia de un post en estado borrador | Datos a-priori 
| E005 | Gestión de Posts | Crear post con título corto | Validar la creación de un post con título de una sola palabra ("Lorem") | Datos a-priori
| E006 | Gestión de Posts | Crear post con título numérico | Comprobar la creación de un post con números en el título ("12345 Lorem ipsum") | Datos a-priori
| E007 | Gestión de Posts | Crear post con título en otro idioma | Verificar la creación de un post con caracteres en chino ("你好") | Datos a-priori
| E008 | Gestión de Posts | Programar publicación de post | Validar la programación de publicación para una fecha específica (2024-12-31) | Datos a-priori
| E009 | Gestión de Posts | Crear y editar post | Comprobar la edición de un post cambiando su título original por uno nuevo | Datos a-priori
| E010 | Gestión de Posts | Crear y eliminar post | Validar el proceso de eliminación de un post publicado | Datos a-priori
| E011 | | | | |
| E012 | | | | |
| E013 | | | | |
| E014 | | | | |
| E015 | | | | |
| E016 | | | | |
| E017 | | | | |
| E018 | | | | |
| E019 | | | | |
| E020 | | | | |
| E021 | | | | |
| E022 | | | | |
| E023 | | | | |
| E024 | | | | |
| E025 | | | | |
| E026 | | | | |
| E027 | | | | |
| E028 | | | | |
| E029 | | | | |
| E030 | | | | |
