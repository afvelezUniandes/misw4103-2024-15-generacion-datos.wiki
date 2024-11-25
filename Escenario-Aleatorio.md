La estrategia utilizada para estos escenarios es la generación de datos aleatorios utilizando la biblioteca Faker.js. Al ser aleatorios los datos permite tener datos diferentes para cada ejecución de las pruebas, aumentando la cobertura y la probabilidad de encontrar errores.

## Casos de Prueba

| Id | Funcionalidad | Caso de Prueba | Descripción del Caso 
|---|---------------|----------------|---------------------
| E001 | Gestión de Posts | Crear post con título aleatorio | Validar la creación de un post con título y descripción aleatorios 
| E002 | Gestión de Posts | Validar límite de caracteres en título | Verificar el manejo de errores cuando el título excede 255 caracteres 
| E003 | Gestión de Posts | Crear post con caracteres especiales | Validar la creación de posts con caracteres especiales en el título 
| E004 | Gestión de Posts | Crear y editar post | Comprobar la funcionalidad de edición de posts publicados 
| E005 | Gestión de Posts | Programar publicación de post | Verificar la programación de publicación de posts 
| E006 | Gestión de Posts | Crear post como borrador | Validar la creación de posts en estado borrador  
| E007 | Gestión de Posts | Crear post con título corto | Verificar la creación de posts con títulos de una sola palabra  
| E008 | Gestión de Posts | Crear post con título numérico | Comprobar la creación de posts con títulos numéricos  
| E009 | Gestión de Posts | Crear y eliminar post | Validar el proceso de eliminación de posts  
| E010 | Gestión de Posts | Crear post con título en otro idioma | Verificar el manejo de caracteres en diferentes idiomas 
| E011 | Gestión de Posts | Verificar historial de cambios | Comprobar la funcionalidad de historial de posts
| E012 | Gestión de Posts | Verificar preview de post | Validar la vista previa antes de publicar
| E013 | Gestión de Posts | Despublicar post | Comprobar el proceso de despublicación de posts
| E014 | Gestión de Posts | Crear Post con contenido con titulo y contenido con emojis |  | 
| E015 | Gestión de Posts | Crear Post y agregar etiquetas | Verificar la creación de post y la agregación de etiquetas | 
| E016 | Gestión de Posts | Crear Post y asignar una URL|  Verificar la creación de post y la asignación de URL| 
| E017 | Gestión de Posts | Crear post y asignar un autor secundario | Verificar la creación de post y la asignación de autor secundario | 
| E018 | Gestión de Posts | Crear post y agregar un HTML |  Verificar la creación de post y la agregación de HTML| 
| E019 | Gestión de Posts | Crear un post y agregar un markDown | Verificar la creación de post y la agregación de markDown| 
| E020 | Gestión de Posts | Crear post y agregar un divider en el contenido | Verificar la creación de post y la agregación de un divider | 
| E021 | Gestión de Páginas | Crear página con título y descripción aleatoria | Validar la creación de una página utilizando datos aleatorios
| E022 | Gestión de Páginas | Crear página con título HTML | Verificar el manejo de contenido HTML en el título 
| E023 | Gestión de Páginas | Crear página y programar publicación | Comprobar la funcionalidad de programación de publicación 
| E024 | Gestión de Páginas | Crear página con contenido extenso | Validar la creación de páginas con contenido largo
| E025 | Gestión de Páginas | Validar límite de caracteres en título | Verificar el manejo de errores con títulos extensos 
| E026 | Gestión de Páginas | Despublicar página | Comprobar el proceso de despublicación de páginas
| E027 | Gestión de Páginas | Crear página como borrador | Validar la creación de páginas en estado borrador
| E028 | Gestión de Páginas | Crear una página con contenido con titulo y contenido con emojis | Verificar la creación de una página con titulo y contenido con emojis  | 
| E029 | Gestión de Páginas | Crear página y agregar etiquetas | Verificar la creación de una página y la agregación de etiquetas | 
| E030 | Gestión de Posts | Crear página y asignar una URL | Verificar la creación de una página y la asignación de una URL  | 


