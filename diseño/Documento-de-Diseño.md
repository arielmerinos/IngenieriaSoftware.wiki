# Diseño

## 📖 Introducción

Especificación del proyecto **Impulsa tu futuro**. Está dirigido a desarrolladores y se actualizará conforme avance el desarrollo. Incluye módulos, clases, diagramas y otros recursos esenciales para la implementación: 

---

## 🏗 Módulos Principales
Lista y descripción de los módulos clave del sistema, por ejemplo:


| Módulo | Descripción |
|--------|------------|
| **Autenticación** | Maneja el inicio de sesión, registro y permisos de los usuarios |
| **Gestión de Perfil** | Manejo de la infromación del usuario, intereses, certificaciones y portafolios de los usuarios. |
| **Gestión de Usuario** | Gestiona las relaciones entre usuarios (seguimiento, notificaciones, etc) |
| **Administración y moderación** | Revisión de contenido y control de usuarios|
| **Recomendaciones** | Recomendaciones en base al usuario |
| **Comentarios** | Seccion de los comentarios en las convocatorias|
| **Notificaciones** | Maneja las alertas de nuevas convocatorias, foros (comentarios, interacciones) y actualizaciones |
| **Publicado y gestión de las convocatorias** | Maneja la creación y edición  de las convocatorias |
| **Interfaz de Usuario** | Manejo de la capa de presentación y navegación del sistema. |
| **Buscador** | Manejo de las queries que hace el usuario incluye historial|


* Autenticación
	* Inicio de sesion 
	* Registro 
*  Gestión de Perfiles
	* Editar perfil 
		* Agregar intereses 
		* Agregar certificaciones 
		* Agregar portafolio 
		* Subir curriculum 
		* Convocatorias guardadas  
* Gestión de usuarios
	* Seguir perfiles
	* Notificar usuarios
        * Dar likes
* Administración y moderación
	* Revisión de contenido
	* Control de usuarios
* Recomendaciones 
	* Sugerir Convocatorias 
	* Actualizar Recomendaciones 
* Comentarios 
	* Comentario
		* Un usuario puede hacer una pregunta o comentar que busca equipo o ayuda para la convocatoria
	* Respuesta 
		* Un usuario puede responder un comentario 
* Notificaciones 
	* Convocatorias de interés 
	* Respuestas a comentarios 
	* Seguir a usuarios 

* Publicación y creación de convocatorias 
	* Lista de las convocatorias 
	* Creación de la convocatoria 
	* Editar Convocatoria 
* Buscador 
	* Filtra las convocatorias de acuerdo a las convocatorias 
	* Buscar por nombre 
---

## 📌 Clases y Responsabilidades
[Diagrama Completo](https://drive.google.com/file/d/1mVcJfhGMGQjFJUl_uRRuDOI8_QT1yg9v/view?usp=sharing)
![](https://github.com/JuanSosaCiencias/IngenieriaSoftware/blob/main/docs/diagrams/clases.png)


## 📊 Modelo de Entidad-Relación
[Diagrama Completo](https://drive.google.com/file/d/1mVcJfhGMGQjFJUl_uRRuDOI8_QT1yg9v/view?usp=sharing)
![](https://github.com/JuanSosaCiencias/IngenieriaSoftware/blob/main/docs/diagrams/entidadRelacion.png)


## 🗺 Planos de Página (Wireframes)

Todos los modelos de las páginas se encuentran 
en [Miro](https://miro.com/app/board/uXjVIbF8mzg=/?share_link_id=773260038740)

1. **Log in** 

**Elementos**: Campos de entrada (correo electrónico, contraseña), botones de acción (Iniciar Sesión, Registrarse).

![Login Wireframe](https://github.com/JuanSosaCiencias/IngenieriaSoftware/blob/main/docs/wireframes/login.png)

**Descripción**: Página para que los usuarios y organizaciones inicien sesión en la plataforma.

2. **Registro** 

**Elementos**: Campos de entrada (nombre, correo electrónico, contraseña, etc.), botón de acción (Registrarse).

**Descripción**: Página para la creación de cuentas de usuario y organización.

![Registro Wireframe](https://github.com/JuanSosaCiencias/IngenieriaSoftware/blob/main/docs/wireframes/registro.png)

3. **Catálogo**

**Elementos**: Barra de búsqueda, filtros, tarjetas informativas, botones de acción (Ver Convocatoria, Foro, Guardar).

**Descripción**: Visualización del catálogo de becas, cursos y concursos con opciones de filtrado y búsqueda.

![Oportunidades Wireframe](https://github.com/JuanSosaCiencias/IngenieriaSoftware/blob/main/docs/wireframes/oportunidades.png)

4. **Detalles de la convocatoria** 

**Elementos**: Información detallada de la convocatoria, botón para aplicar, sección de foro.

**Descripción**: Página con toda la información relevante de una convocatoria específica y opción para aplicar y sección de comentarios. 

![Convocatoria Wireframe](https://github.com/JuanSosaCiencias/IngenieriaSoftware/blob/main/docs/wireframes/convocatoria.png)


6. **Perfil del usuario(currículum)**

**Elementos**: Información del usuario, currículum, becas guardadas, opciones de edición.

**Descripción**: Visualización y edición del perfil del usuario, incluyendo su currículum y becas guardadas.

7. **Página de búsqueda** 

**Elementos**: Barra de búsqueda, filtros, resultados de búsqueda.

**Descripción**: Página para buscar convocatorias, perfiles y organizaciones.

![Oportunidades Wireframe](https://github.com/JuanSosaCiencias/IngenieriaSoftware/blob/main/docs/wireframes/oportunidades.png)

8. **Página de inicio** 

**Elementos**: Barra de navegación, banner principal, secciones destacadas (becas, cursos, concursos), pie de página.

**Descripción**: Página de bienvenida con acceso rápido a las secciones más importantes.

![Home Wireframe](https://github.com/JuanSosaCiencias/IngenieriaSoftware/blob/main/docs/wireframes/home.png)

## ⚒️API

Con la intención de clarificar la manera en que le frontend interactúa con el backend ideamos una lista general de las rutas que debería inlcuir nuestra API REST.


 * POST ``login``

***Entrada***
 - correo
 - contrasena

***Salida***
 - tokenDeSesion
---
* POST ``logout``

***Entrada***
- tokenDeSesion
---
* POST ``registro``

Crear cuenta.

***Entrada***
 - correo
 - contrasena

***Salida***
 - tokenSesion

---
* DELETE `registro`

Borrar cuenta.

***Entrada***
 - tokenSesion
 - correo
 - contrasena

* PATCH `perfil`

Actualizar detalles de cuenta, solo envias lo que necsesites cambiar.

***Entrada***
 - tokenSesion
 - idUsuario
 - datos (objeto Jason)

---
## Base de datos 

* GET `perfil`

Obtiene los datos del perfil de un usuario.

***Entrada***
 - tokenDeSesion
 - idUsuario

***Salida***
 - idUsuario
 - correo
 - acceso
 - primerNombre
 - segundoNombre
 - primerApellido
 - segundoApellido
 - fechaDeNacimiento
 - intereses
 - pais
 - maxGradoEstudios
 - certificaciones
 - actividades
 - proyectos
 - curriculum
 - portafolio
 - categorias
---
* GET `catalogo`

Obtiene el catalogo de convocvatorias que se le mostrará al usuario.

***Entrada***
 - tokenSesion

***Salida***
 - convocatorias

---

* GET `busquedas`

Obtiene las busquedas recientes del usuario.

***Entrada***
 - tokenSesion

***Salida***
 - busquedas
---
* GET `notificaciones`

Obtiene las notificaiones recientes del usuario.

***Entrada***
 - tokenSesion

***Salida***
 - notificaciones

---
* GET `siguiendo`

Obtiene las cuentas que un usuario sigue.

***Entrada***
 - tokenSesion
 - idUsuario

***Salida***
 - cuentasSeguidas

---
* GET `seguidores`

Obtiene a los usuarios que siguen a otro usuario.

***Entrada***
 - tokenSesion
 - idUsuario

***Salida***
 - seguidores

---
* GET `convocatoria`

Obtienen los datos particulares de una convocatoria.

***Entrada***
 - tokenSesion
 - idConvocatoria

***Salida***
 - nombre
 - fechaPublicacion
 - fechaInicio
 - fechaFinal
 - tipo
 - contenido
 - imagenes
 - comentarios
 - categorias
---
* GET `categorias`

Obtiene una lista de las categorias disponibles.

***Entrada***
 - tokenSesion

***Salida***

 - categorias
---
* GET `guardadas`

Obtiene las convocatorias guardadas por un usuario.

***Entrada***
 - tokenSesion

***Salida***
 - convocatoriasGuardadas
---
## Modificar cosas de la BD

* POST `correo`

Añade un correo al usuario.

***Entrada***
 - tokenSesion
 - contrasena
 - correoNuevo


---
* DELETE `correo`
Elimina un correo del usuario.

***Entrada***
 - tokenSesion
 - contrasena
 - correo

---
* POST `contrasena`

Modifica la contrasena del usuario.

***Entrada***
 - tokenSesion
 - viejaContrasena
 - nuevaContrasena

* POST `data`


---

Altera uno de los datos del usuario.

Modifica los datos del usuario

***Entrada***
 - tokenSesion
 - campos
 - datos

---
* POST `convocatoria`

Permite que un usuario publique una convocatoria.

***Entrada***
 - tokenSesion
 - nombre
 - contenido
 - imagenes
 - fechaInicio
 - fechaFinal
 - categorias

---

* DELETE `convocatoria`

Borra una convocatoria publicada por el usuario.

***Entrada***
 - tokenSesion
 - idConvocatoria

---
* POST `comentario`

Permite que el usuario comente una convocatoria

***Entrada***
 - tokenSesion
 - idConvocatoria
 - texto

---
* DELETE `comentario`

Permite al usuario borrar algun comentario quye haya hecho.

***Entrada***
 - tokenSesion
 - idComentario

---
* POST `seguir`

Permite que un usuario siga a otro.

***Entrada***
 - tokenSesion
 - idUsuario


---
* DELETE `seguir`

Permite que el usuario deje de seguir una cuenta.

***Entrada***
 - tokenSesion
 - idUsuario

---
* POST `guardadas`

Permite al usuario guardar una convocatoria.

***Entrada***
 - tokenSesion
 - idConvocatoria


---
* DELETE `guardadas`

Permite al usuario eliminar una convocatoria de sus convocatorias guardadas.

***Entrada***
 - tokenSesion
 - idConvocatoria






