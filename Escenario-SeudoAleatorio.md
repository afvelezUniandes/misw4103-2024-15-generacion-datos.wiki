La estrategia utilizada para estos escenarios es la generación de datos aleatorios utilizando la api de moockaroo. Al ser aleatorios los datos permite tener datos diferentes para cada ejecución de las pruebas, aumentando la cobertura y la probabilidad de encontrar errores.

## Casos de Prueba

| Id | Funcionalidad | Caso de Prueba | Descripción del Caso 
|---|---------------|----------------|---------------------
| E001 | Gestión de Posts | Crear post básico | Validar la creación de un post con título y contenido básico
| E002 | Gestión de Posts | Validar error de título largo | Verificar el manejo de errores con un título que excede 255 caracteres 
| E003 | Gestión de Posts | Crear post con caracteres especiales | Validar la creación de un post con caracteres especiales en el título 
| E004 | Gestión de Posts | Crear post como borrador | Verificar la creación y persistencia de un post en estado borrador 
| E005 | Gestión de Posts | Crear post con título corto | Validar la creación de un post con título de una sola palabra 
| E006 | Gestión de Posts | Crear post con título numérico | Comprobar la creación de un post con números en el título 
| E007 | Gestión de Posts | Crear post con título en otro idioma | Verificar la creación de un post con caracteres en chino
| E008 | Gestión de Posts | Programar publicación de post | Validar la programación de publicación para una fecha específica
| E009 | Gestión de Posts | Crear y editar post | Comprobar la edición de un post cambiando su título original por uno nuevo 
| E010 | Gestión de Posts | Crear y eliminar post | Validar el proceso de eliminación de un post publicado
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
