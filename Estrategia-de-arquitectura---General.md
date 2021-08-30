# Objetivo
Permitir el escalamiento de la aplicación. cumpliendo con los requerimientos del usuario, utilizando lenguajes de programación actuales y técnicas acordes con las exigencias establecidas brindando un software de calidad y funcional.
# Descripción 
El presente documento detalla la estrategia de arquitectura planteada por el equipo A-TEAM para la ejecución del proyecto de mejoramiento de la aplicación Iconic. Se describen los nuevos requerimientos de la nueva solución en detalle, así como el plan a seguir para su desarrollo. Se plantea la forma de llevar el control de las actividades a desarrollar en las próximas semanas.
# Estructura del Documento 
## 1. Información del equipo de desarollo
| **Proyecto** | Tutorial Canciones ||
|-|-|-|
| **Grupo** | Grupo 32 (A-TEAM) |
| **Integrantes** | **Nombre** | **Rol** |
|1| Anderson Luis Cáceres | Representante PO, Desarrollador | 
|2| Félix Edilson Acero | Arquitecto, Desarrollador |
|3| Miguel Angel Niño | Scrum Master. Desarrrollador |
|4| Luis Alfredo Leon | Backend. Desarrollador|
## 2. Contexto del problema.
Ionic es una aplicación para organizar y buscar música de forma fácil y rápida. 
Existe una versión inicial de la aplicación con algunas funcionalidades básicas: 
- Crear usuario 
- Crear álbumes 
- Crear canciones 
- Asociar una canción a un álbum 
  
Se desea optimizar diferentes funcionalidades de Ionic para crear un MVP que permita atraer posibles inversionistas, se plantan las siguientes funcionalidades: 
  
- Optimizar la experiencia de usuario 
- Compartir álbumes y canciones con amigos 
- Comentar álbumes y canciones 
- Notificar sobre un comentario recibido 
- Calificar comentarios, canciones o álbumes 
- Seleccionar canciones favoritas 
- Buscar álbumes o canciones por algún parámetro 
  
Se desea realizar las mejoras de la aplicación generando una arquitectura con requerimientos y tiempos de entrega validados por el cliente. 

## 3. Requerimientos

| **Código** | Nombre | Descripción |
|-|-|-|
|AT-01|Crear footer.|Como usuario, quiero visualizar un footer donde se vea la información del Acerca de, una nota con el copyright y el año en que se hizo la última actualización.|
|AT-02|Mejorar aspecto visual de la página.|Como usuario, quiero visualizar la aplicación con temática de los años “70s”, colores y formatos de letra representativos, para poder darle un estilo personalizado a la aplicación.|
|AT-03|Compartir álbum.|Como usuario quiero compartir el álbum seleccionado actualmente con uno o múltiples usuarios, para enviar un álbum a una o varias personas.|
|AT-04|Recibir álbum(es).|Como usuario quiero recibir un álbum que me haya sido compartido, para poder ver un álbum que me hayan compartido en mi sección de álbumes.|
|AT-05|Notificar cuando se recibe un álbum o canción compartida.|Como usuario quiero notificar cuando se recibe un álbum o canción compartida para asegurar su recepción.|
|AT-06|Compartir canción.|Como usuario quiero compartir la canción seleccionada actualmente con uno o múltiples usuarios, para enviar una canción a una o varias personas.|
|AT-07|Recibir canción(es).|Como usuario registrado quiero ver las canciones que se me comparten para poder dar mi valoración y mi comentario.|
|AT-08|Comentar álbum.|Como usuario registrado quiero poder comentar los álbumes para poder mi opinión acerca de los mismos.|
|AT-09|Comentar canción.|Como usuario registrado quiero poder comentar las canciones para poder mi opinión acerca de las mismas.|
|AT-10|Responder a comentario.|Como usuario registrado quiero poder responder a comentarios de álbumes y canciones para poder mi opinión acerca de estos.|
|AT-11|Visualizar comentarios.|Como usuario registrado quiero poder ver los comentarios de albumes y canciones para visualizar los comentarios de los otros usuarios.|
|AT-12|Notificar comentario sobre canción compartida.|Como usuario registrado quiero ser notificado de los comentarios en los álbumes y canciones que he compartido con otros usuarios para estar enterado y poder visualizarlo|
|AT-13|Notificar comentario sobre álbum compartido.|Como usuario quisiera recibir una notificación sobre un comentario a un álbum compartido para conocer las reacciones que los demás usuarios tienen ante mis álbumes.|
|AT-14|Notificar respuesta a comentario.|Como usuario quisiera recibir una notificación sobre una respuesta a uno de mis comentarios para conocer las reacciones de los demás usuarios ante mis comentarios.|
|AT-15|Calificar comentario.|Como usuario, quisiera calificar los comentarios de los otros usuarios para que los demás usuarios conozcan sobre percepción que tengo respecto a lo que comenta.|
|AT-16|Visualizar calificación en comentario.|Como usuario quisiera visualizar la calificación promedio de los comentarios para conocer la opinión en general de los usuarios respecto a los comentarios.|
|AT-17|Visualizar calificación en usuario.|Como usuario quisiera visualizar la calificación promedio sobre mis comentarios, para conocer la percepción en general que los otros usuarios tienen sobre lo que comento.|
|AT-18|Marcar canción favorita.|Como usuario quisiera marcar una canción como favorita para que los demás usuarios sobre la aplicación conozcan más sobre mis gustos.|
|AT-19|Visualizar listado de canciones personales favoritas.|Como usuario registrado quiero ver el listado de mis canciones favoritas ordenadas por mi calificación para así visualizar mis preferencias.|
|AT-20|Visualizar listado de canciones general ordenado por calificación|Cómo usuario quiero ver el listado general de canciones, ordenadas por calificación, para apreciar las canciones favoritas de todos.|
|AT-21|Filtrar álbumes personales.|Como usuario quiero filtrar mis álbumes personales para poder ver los que son de mi interés.|
|AT-22|Filtrar canciones personales.|Cómo usuario quiero filtrar mis canciones personales para visualizar las que son de mi interés.|
|AT-25|Mejorar aspecto visual del Login|Como usuario quiero ver un login acorde a los colores definidos de la aplicación, distribuida en dos secciones, para poder dar una imagen llamativa a los usuarios.|
|AT-26|Visualizar notificaciones|Como usuario, quisiera poder visualizar mis notificaciones para estar atento a lo que ocurra en la plataforma.| 

## 4. Planificación
[User Story Map](User-Story-Map)
## 5. Estategia de arquitectura
### Vista funcional:
![](https://user-images.githubusercontent.com/78182559/131233919-98125dcb-7a5a-4f4b-8019-d880b62812bb.png)
### Vista funcional:
![](https://user-images.githubusercontent.com/78182559/131233938-d53314c9-640b-4ea8-a0ad-5f4781b4ab40.png)
### Vista de información:
Pendiente...
### Vista de despliegue: 
![](https://user-images.githubusercontent.com/78182559/131234001-990e97ae-860f-42b8-a9f4-2ad893cdf6b0.png)
## 6. Control de cambios
Este espacio se dejará para registrar los cambios que sufran el planteamiento inicial.

# Estimación de velocidad

[Estimacion de velocidad.xlsx](https://github.com/MISW-4102-ProcesosDeDesarrolloAgil/MISW4201-202114-Grupo32/files/7072639/Estimacion.de.velocidad.xlsx)

# Identificacion de Riesgos
[Identificación de riesgos.xlsx](https://github.com/MISW-4102-ProcesosDeDesarrolloAgil/MISW4201-202114-Grupo32/files/7072644/Identificacion.de.riestos.xlsx)

# Backlog Jira

[Backlog producto Jira](https://procesos-agiles-test.atlassian.net/jira/software/projects/ATGRUPO32/boards/24/backlog)

# Grabacion Planning Poker

[Plannig Poker](https://drive.google.com/drive/folders/1V1aoo9RZ2PF-Glfk_eCErfnRf1HlRIX7?usp=sharing)