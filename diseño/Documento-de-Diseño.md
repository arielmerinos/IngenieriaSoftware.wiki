# Diseño

## 📖 Introducción

Especificación del proyecto **Impulsa tu futuro**. Está dirigido a desarrolladores y se actualizará conforme avance el desarrollo. Incluye módulos, clases, diagramas y otros recursos esenciales para la implementación: 

---

## 🏗 Módulos Principales
Lista y descripción de los módulos clave del sistema, por ejemplo:


| Módulo | Descripción |
|--------|------------|
| **Autenticación** | Maneja el inicio de sesión, registro y permisos de los usuarios |
| **Gestión de Perfiles y Usuarios** | Manejo de la infromación del usuario, intereses, certificaciones y portafolios de los usuarios. También gestiona las relaciones entre usuarios (seguimiento, notificaciones, etc) |
| **Recomendaciones** | Implementación de la búsqueda y el sistema de recomendaciones |
| **Comentarios** | Seccion de los comentarios en las convocatorias|
| **Notificaciones** | Maneja las alertas de nuevas convocatorias, foros (comentarios, interacciones) y actualizaciones |
| **Publicado y gestión de las convocatorias** | Maneja la creación y edición  de las convocatorias |
| **Interfaz de Usuario** | Manejo de la capa de presentación y navegación del sistema. |

* **Autenticación**
	* Inicio de sesion 
	* Registro 
*  Gestión de Perfiles y usuarios 
	* Editar perfil 
		* Agregar intereses 
		* Agregar certificaciones 
		* Agregar portafolio 
		* Subir curriculum 
		* Convocatorias guardadas 
	* Seguir perfiles 
* Recomendaciones 
	* Sugerir Convocatorias 
		* Tomas las categorías que generalmente el usuario pone en el buscador y también toma en cuenta los intereses y el país del usuario 
	* Actualizar Recomendaciones 
		* Se actualiza conforme al historial y las categorías de las becas guardadas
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
Describe las clases principales dentro de cada módulo usando UML. 


## 📊 Modelo de Entidad-Relación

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






