La estrategia utilizada para estos escenarios es el uso de datos a-priori almacenados en un archivo JSON (posts-data.json). Este enfoque permite tener un conjunto predefinido de datos de prueba consistentes y controlados para cada escenario.

## Casos de Prueba

| Id | Funcionalidad | Caso de Prueba | Descripción del Caso 
|---|---------------|----------------|---------------------
| E001 | Gestión de Posts | Crear post básico | Validar la creación de un post con título y contenido básico ("Lorem ipsum dolor sit amet") 
| E002 | Gestión de Posts | Validar error de título largo | Verificar el manejo de errores con un título que excede 255 caracteres
| E003 | Gestión de Posts | Crear post con caracteres especiales | Validar la creación de un post con caracteres especiales en el título
| E004 | Gestión de Posts | Crear post como borrador | Verificar la creación y persistencia de un post en estado borrador
| E005 | Gestión de Posts | Crear post con título corto | Validar la creación de un post con título de una sola palabra ("Lorem") 
| E006 | Gestión de Posts | Crear post con título numérico | Comprobar la creación de un post con números en el título ("12345 Lorem ipsum") 
| E007 | Gestión de Posts | Crear post con título en otro idioma | Verificar la creación de un post con caracteres en chino ("你好") 
| E008 | Gestión de Posts | Programar publicación de post | Validar la programación de publicación para una fecha específica (2024-12-31) 
| E009 | Gestión de Posts | Crear y editar post | Comprobar la edición de un post cambiando su título original por uno nuevo
| E010 | Gestión de Posts | Crear y eliminar post | Validar el proceso de eliminación de un post publicado
| E011 | Gestión de Posts | Crear post con titulo vacío y contenido vacío | Validar la creación de un post con título y contenido vacío| 
| E012 | Gestión de Posts | Crear post con titulo vacío y contenido con caracteres especiales | Validar la creación de un post con título y contenido con caracteres especiales| 
| E013 | Gestión de Posts | Crear post con titulo y contenido vacío | Validar la creación de un post con título pero contenido vacío| 
| E014 | Gestión de Posts | Crear post con titulo y contenido con emojis | Validar la creación de un post con título y contenido con emojis| 
| E015 | Gestión de Posts | Crear post con contenido con emojis | Validar la creación de un post con emojis en el contenido| 
| E016 | Gestión de Posts | Crear un post y agregar etiquetas | Verificar la creación de un post y la agregación de etiquetas| 
| E017 | Gestión de Posts | Crear un post y asignar una URL | Verificar la creación de un post y la asignación de URL| 
| E018 | Gestión de Posts | Crear un post y agregar un autor secundario | Verificar la creación de un post y la agregación de autor secundario| 
| E019 | Gestión de Posts | Crear un post y agregar un HTML | Verificar la creación de un post y la agregación de un HTML| 
| E020 | Gestión de Posts | Crear un post y agregar un markDown | Verificar la creación de un post y la agregación de un markdown| 
| E021 | Gestión de Páginas | Crear página con título y descripción| Verificar la creación de una página con título y descripción | 
| E022 | Gestión de Páginas | Crear página con título HTML y validar renderizado | Verificar la creación de una página con título HTML y validar el renderizado| 
| E023 | Gestión de Páginas | Crear página y programar publicación | Verificar la creación de una página programando la publicación | 
| E024 | Gestión de Páginas | Crear página con contenido extenso | Verificar la creación de una página con contenido extenso| 
| E025 | Gestión de Páginas | Validar mensajes de error cuando título excede 255 caracteres |  Validar los mensajes de error cuando el título tenga mas de 255 caracteres | 
| E026 | Gestión de Páginas | Des-publicar una página publicada |  Validar que cuando se baje la publicación de una página publicada sea exitosa| 
| E027 | Gestión de Páginas | Crear página como borrador y verificar su estado | Verificar la creación de una página como borrador y verificar el estado| 
| E028 | Gestión de Páginas | Crear una página con contenido con titulo y contenido con emojis  | Verificar la creación de una página con título y contenido con emojis | 
| E029 | Gestión de Páginas | Crear página y agregar etiquetas | Verificar la creación de una página y la adición de etiquetas| 
| E030 | Gestión de Páginas | Crear página y asignar una URL |Verificar la creación de una página y la asignación de URL | 
