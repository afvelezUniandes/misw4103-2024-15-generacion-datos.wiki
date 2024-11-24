La estrategia utilizada para estos escenarios es la generación de datos aleatorios utilizando la api de moockaroo. Al ser aleatorios los datos permite tener datos diferentes para cada ejecución de las pruebas, aumentando la cobertura y la probabilidad de encontrar errores.

## Casos de Prueba

| Id | Funcionalidad | Caso de Prueba | Descripción del Caso 
|---|---------------|----------------|---------------------
| E001 | Gestión de Posts | Crear post básico | Validar la creación de un post con título y contenido básico
| E002 | Gestión de Posts | Crear post como borrador | Verificar la creación y persistencia de un post en estado borrador 
| E003 | Gestión de Posts | Programar publicación de post | Validar la programación de publicación para una fecha específica
| E004 | Gestión de Posts | Crear y editar post | Comprobar la edición de un post cambiando su título original por uno nuevo 
| E005 | Gestión de Posts | Crear y eliminar post | Validar el proceso de eliminación de un post publicado
| E006 | Gestión de Posts | Crear post y agregar etiquetas| Validar el proceso de agregar etiquetas a un nuevo post
| E007 | Gestión de Posts | Crear post y agregar URL | Validar el proceso de cambiar la url del post a publicar
| E008 | Gestión de Posts | Crear post y agregar autor secundario | Validar que se pueda añadir un autor secundario
| E009 | Gestión de Posts | Crear post y agregar HTML| Validar que permita agregar elementos HTML al contenido
| E010 | Gestión de Posts | Crear post y agregar markdown| Validar que permita agregar elementos markdown al contenido
| E011 | Gestión de Páginas | Crear página con título y descripción| Validar la creación de una página con título y contenido básico
| E012 | Gestión de Páginas | Crear página y programar su publicación| Validar la programación de publicación para una fecha específica
| E013 | Gestión de Páginas | Crear página debe mostrar mensaje si no he guardado | Validar que muestre mensaje de validación en caso de que se navegue a otra página sin que se haya guardado los cambios
| E014 | Gestión de Páginas | Des-publicar una página publicada | Validar que el sistema des-publique la página
| E015 | Gestión de Páginas | Crear página como borrador y verificar su estado | Validar que el sistema permita guardar una página como borrador
| E016 | Gestión de Páginas | Crear página y agregar etiqueta | Validar que al crear la página se puedan agregar etiquetas
| E017 | Gestión de Páginas | Crear página y asignar url | Validar que al crear la página se le pueda asignar una url diferente
| E018 | Gestión de Páginas | Crear página y asignar un autor | Validar que al crear la página se pueda añadir un autor secundario
| E019 | Gestión de Páginas | Crear página y agregar HTML | Validar que permita agregar elementos HTML al contenido
| E020 | Gestión de Páginas | Crear página y agregar markdown | validar que permita agregar elementos markdown al contenido
| E021 | Gestión de Miembros | Crear nuevo miembro con usuario e email| validar que permita la creación de nuevos miembros
| E022 | Gestión de Miembros | Crear nuevo miembro solo con email | validar que se permita la creación de un nuevo miembro solo con el email
| E023 | Gestión de Miembros | Crear nuevo miembro solo con nombre | el sistema no debe permitir la creación del nuevo miembro solo con el nombre
| E024 | Gestión de Miembros | Crear un nuevo miembro con email erroneo | validar que el sistema no permita crear el nuevo miembro
| E025 | Gestión de Miembros | Editar un miembro | Validar que el sistema permita editar el nombre de un miembro creado 
| E026 | Gestión de Miembros | Editar un miembro con email erroneo | validar que el sistema no permita modificar el miembro si el correo esta errado
| E027 | Gestión de Miembros | Eliminar un miembro | Validar que el sistma elimine correctamente un miembro creado
| E028 | Gestión de Miembros | Crear Miembro con el newsletter desactivado | validar que se pueda crear correctamente el miembro si se desactiva el newsletter
| E029 | Gestión de Miembros | Crear link de autenticacion | validar que se pueda generar un link para autenticarse como ese usuario
| E030 | Gestión de Miembros | Debe desloguearse de todos los lugares | validar que el sistema permita desloguar un usuario de forma remota
