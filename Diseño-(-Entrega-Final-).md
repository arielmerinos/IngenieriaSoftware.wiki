# 📖 Introducción

Diseño del proyecto Impulsa tu futuro para la clase de ingeniería de Software. 

## Índice

- [🏗 Módulos Principales](#-módulos-principales)
- [📌 Clases y Responsabilidades](#-clases-y-responsabilidades)
- [📊 Modelo de Entidad-Relación](#-modelo-de-entidad-relación)
- [🗺 Planos de Página (wireframe)](#-planos-de-página-wireframe)
- [Base de datos](#base-de-datos)


---

## 🏗 Módulos Principales

Lista y descripción de los módulos clave del sistema, por ejemplo:


| Módulo | Descripción |
|--------|------------|
| **Autenticación** | Maneja el inicio de sesión, registro y permisos de los usuarios |
| **Gestión de Perfil** | Maneja la información del usuario, intereses, certificaciones y portafolios de los usuarios. |
| **Oportunidades** | Gestiona la creación de convocatorias, muestra todas las oportunidades disponibles y se puede ver la información detallada de cada una de ellas.  Además se pueden editar, guardar, eliminar y comentar. 
| **Notificaciones** | Maneja las alertas de nuevas convocatorias, foros (comentarios, interacciones) y actualizaciones |
| **Buscador** | Manejo de los filtros y búsqueda por palabras  que hace el usuario incluye historial|
| **Comentarios** | Sección de los comentarios en las convocatorias|
| **Publicado y gestión de las convocatorias** | Maneja la creación, administración y vista de las Organizaciones|

* Autenticación
	* Inicio de sesión 
	* Registro 
*  Gestión de Perfil
	* Editar perfil
		* Agregar información de contacto
            * Email, teléfono 
        * Agregar pequeña biografía (Acerca de) 
        * Editar datos personales 
            * Nombre 
            * Fecha de nacimiento
		* Convocatorias guardadas  
* Oportunidades 
    * Crear convocatoria 
    * Barra de búsqueda 
    * Feed de oportunidades 
        * Tarjeta de Oportunidades 
        * Vista de detalle de Oportunidades 
            * Agregar comentarios    
        * Editar oportunidades 
        * Guardar Oportunidades 
* Notificaciones 
	* Convocatorias de interés 
	*  Comentarios en convocatoria publicada
	* Seguir a organizaciones 
* Buscador 
	* Filtra las convocatorias de acuerdo a las convocatorias 
	* Buscar por nombre 
* Organizaciones 
    * Crear organización 
    * Editar datos de organización 
    * Editar Administradores de la organización 
    * Seguir organización 
---
## Modificaciones en el diseño original  

### Gestión de usuarios 

En esta versión decidimos que solo sea posible seguir a organizaciones. Ya que al permitir seguir usuarios la plataforma tendría un sentido más de red social y sería incluir otros distintos módulos. 

### Administración y moderación 

Es posible administrar los permisos de los usuarios de en las convocatorias, aunque en un futuro se podrían incluir más cosas como; administrar los permisos para comentar, solicitar permiso antes de publicar una convocatoria o eliminarla. 

### Recomendaciones 

Por cuestiones de tiempo todavía no es posible tener recomendaciones automáticas en base al historial de búsquedas de los usuarios. Sin embargo, es posible filtrar la búsqueda de convocatorias y con esto los usuarios pueden buscar convocatorias en base a sus intereses. 


## 📌 Clases y Responsabilidades
![Diagrama Completo](https://github.com/arielmerinos/IngenieriaSoftware/blob/develop/docs/diagrams/nuevoDiagramClases/classesFull.png)

![](https://github.com/arielmerinos/IngenieriaSoftware/blob/develop/docs/diagrams/nuevoDiagramClases/classes1.png)
![](https://github.com/arielmerinos/IngenieriaSoftware/blob/develop/docs/diagrams/nuevoDiagramClases/classes2.png)
![](https://github.com/arielmerinos/IngenieriaSoftware/blob/develop/docs/diagrams/nuevoDiagramClases/classes3.png)
![](https://github.com/arielmerinos/IngenieriaSoftware/blob/develop/docs/diagrams/nuevoDiagramClases/classes4.png)



## 📊 Modelo de Entidad-Relación
![](https://github.com/arielmerinos/IngenieriaSoftware/blob/main/docs/diagrams/ER.png)


## 🗺 Planos de Página (wireframe)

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

3. **Catálogo de Oportunidades**

**Elementos**: Barra de búsqueda, filtros, tarjetas informativas, botones de acción (Ver Convocatoria, Foro, Guardar).

**Descripción**: Visualización del catálogo de becas, cursos y concursos con opciones de filtrado y búsqueda.

![Oportunidades Wireframe](https://github.com/JuanSosaCiencias/IngenieriaSoftware/blob/main/docs/wireframes/oportunidades.png)

4. **Detalles de la convocatoria** 

**Elementos**: Información detallada de la convocatoria, botón para aplicar, sección de foro.

**Descripción**: Página con toda la información relevante de una convocatoria específica y opción para aplicar y sección de comentarios. 

![Convocatoria Wireframe](https://github.com/JuanSosaCiencias/IngenieriaSoftware/blob/main/docs/wireframes/convocatoria.png)


6. **Perfil del usuario**

**Elementos**: Información del usuario, bio, becas guardadas, opciones de edición.

**Descripción**: Visualización y edición del perfil del usuario, incluyendo su currículum y becas guardadas.

![Perfil Wireframe](https://github.com/JuanSosaCiencias/IngenieriaSoftware/blob/main/docs/wireframes/Perfil.png)

7. **Página de búsqueda** 

**Elementos**: Barra de búsqueda, filtros, resultados de búsqueda.

**Descripción**: Página para buscar convocatorias, perfiles y organizaciones.

![Oportunidades Wireframe](https://github.com/JuanSosaCiencias/IngenieriaSoftware/blob/main/docs/wireframes/oportunidades.png)

8. **Página de inicio** 

**Elementos**: Barra de navegación, banner principal, secciones destacadas (becas, cursos, concursos), pie de página.

**Descripción**: Página de bienvenida con acceso rápido a las secciones más importantes.

![Home Wireframe](https://github.com/JuanSosaCiencias/IngenieriaSoftware/blob/main/docs/wireframes/home.png)

9. **Catalogo Organizaciones**

**Elementos**: Barra de navegación, botón para crear organización.

**Descripción**: Aquí se encuentran todas las organizaciones que han sido creadas. 
![Perfil Wireframe](https://github.com/JuanSosaCiencias/IngenieriaSoftware/blob/main/docs/wireframes/Organizacion.png)

## Base de datos 

Para la base datos utilizamos un modelo ORM en el framework de Django. Los objetos principales están especificados como modelos al igual que en el diagrama de clases y relaciones. 

Modelos: 
* `category`: clase general para ponerle características a las oportunidades. 
    * `country`: país para el que la beca esta disponible  
    * `type`: Beca, Concurso, Hackaton, Maestría 
    * `interest`: Sector o carrera a la que va dirigida la beca. 
* `follow`: guarda la relación de seguimiento
* `organization`: organización 
* `user_data`: datos del usuario
* `saved_organizations`: organizaciones guardadas de un usuario 
* `scholarship`: oportunidad 

* Las notificaciones, y la autenticación se modelaron usando librerías de Django. 




