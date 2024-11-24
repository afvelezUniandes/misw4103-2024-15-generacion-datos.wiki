# Estrategias de generación de datos

## [Escenarios de prueba con datos a-priori](Escenario-Apriori)



## Escenario aleatorio

La estrategia utilizada para estos escenarios es la generación de datos aleatorios utilizando la biblioteca Faker.js. Al ser aleatorios los datos permite tener datos diferentes para cada ejecución de las pruebas, aumentando la cobertura y la probabilidad de encontrar errores.

## Casos de Prueba

| Id | Funcionalidad | Caso de Prueba | Descripción del Caso | Estrategia 
|---|---------------|----------------|---------------------|------------
| E001 | Gestión de Posts | Crear post con título aleatorio | Validar la creación de un post con título y descripción aleatorios | Datos aleatorios
| E002 | Gestión de Posts | Validar límite de caracteres en título | Verificar el manejo de errores cuando el título excede 255 caracteres | Datos aleatorios
| E003 | Gestión de Posts | Crear post con caracteres especiales | Validar la creación de posts con caracteres especiales en el título | Datos aleatorios
| E004 | Gestión de Posts | Crear y editar post | Comprobar la funcionalidad de edición de posts publicados | Datos aleatorios | 
| E005 | Gestión de Posts | Programar publicación de post | Verificar la programación de publicación de posts | Datos aleatorios | 
| E006 | Gestión de Posts | Crear post como borrador | Validar la creación de posts en estado borrador | Datos aleatorios | 
| E007 | Gestión de Posts | Crear post con título corto | Verificar la creación de posts con títulos de una sola palabra | Datos aleatorios| 
| E008 | Gestión de Posts | Crear post con título numérico | Comprobar la creación de posts con títulos numéricos | Datos aleatorios  | 
| E009 | Gestión de Posts | Crear y eliminar post | Validar el proceso de eliminación de posts | Datos aleatorios | 
| E010 | Gestión de Posts | Crear post con título en otro idioma | Verificar el manejo de caracteres en diferentes idiomas | Datos aleatorios | 
| E011 | Gestión de Posts | Verificar historial de cambios | Comprobar la funcionalidad de historial de posts | Datos aleatorios | 
| E012 | Gestión de Posts | Verificar preview de post | Validar la vista previa antes de publicar | Datos aleatorios| 
| E013 | Gestión de Posts | Despublicar post | Comprobar el proceso de despublicación de posts | Datos aleatorios | 
| E014 | Gestión de Posts |  |  | | 
| E015 | Gestión de Posts |  |  | | 
| E016 | Gestión de Posts |  |  | | 
| E017 | Gestión de Posts |  |  | | 
| E018 | Gestión de Posts |  |  | | 
| E019 | Gestión de Posts |  |  | | 
| E020 | Gestión de Posts |  |  | | 
| E021 | Gestión de Páginas | Crear página con título y descripción aleatoria | Validar la creación de una página utilizando datos aleatorios | Datos aleatorios | 
| E022 | Gestión de Páginas | Crear página con título HTML | Verificar el manejo de contenido HTML en el título | Datos aleatorios |
| E023 | Gestión de Páginas | Crear página y programar publicación | Comprobar la funcionalidad de programación de publicación | Datos aleatorios | 
| E024 | Gestión de Páginas | Crear página con contenido extenso | Validar la creación de páginas con contenido largo | Datos aleatorios | 
| E025 | Gestión de Páginas | Validar límite de caracteres en título | Verificar el manejo de errores con títulos extensos | Datos aleatorios | 
| E026 | Gestión de Páginas | Despublicar página | Comprobar el proceso de despublicación de páginas | Datos aleatorios | 
| E027 | Gestión de Páginas | Crear página como borrador | Validar la creación de páginas en estado borrador | Datos aleatorios | 
| E028 | Gestión de Posts |  |  | | 
| E029 | Gestión de Posts |  |  | | 
| E030 | Gestión de Posts |  |  | | 


