**Repositorios:**
* Back: https://github.com/jansete/pantry_manager.back
* Web: https://github.com/jansete/pantry_manager.web

**Arquitectura y tecnologías:**

Proyecto desacoplado, crear una API REST de la que puedan consumir diferentes tipos de clientes, en nuestro caso será un cliente web.

Probar docker para intentar encapsular el entorno del proyecto y que sea similar para todos. No parece rápido.

**Back:**
* Node.js -> Versión 5.10.1
* Restify para crear una API Rest
* Buscar algo para testear la API
* Base de datos: Elegir una (Mysql, mongo, maria, coach, etc)

**Web:**
* HTML
* CSS (con o sin preprocesadores)
* ¿Aprovechar algún sistema de grids?
* JS

**Definición de funcionalidad (MVP):**

* Usuario: Login/Registro
* Usuario: Mostrar perfil con los datos del usuario registrado.
* Alimentos: Añadir/eliminar alimento (en un futuro quizás restringir)
* Recetas: Añadir/eliminar receta (en un futuro quizás restringir)
* Despensa: Añadir/eliminar alimentos del stock.
* Generar menú: A partir de unos criterios generar un menú de recetas.
* Generar lista de la compra: A partir de un menú y unos criterios (tener en cuenta despensa o no, etc) generar una lista de la compra.

**Pantallas (MVP):**
* Landing para iniciar sesión.
* Perfil de usuario.
* Listado de alimentos.
* Formulario de creación de alimento.
* Listado de recetas.
* Formulario de creación de recetas.
* Listado de productos en la despensa.
* Formulario de adición de productos a la despensa.
* Listado de menús.
* Formulario de criterios para generar un menú de recetas.
* Visualización del menú.
* Formulario de generación de lista de la compra.
* Visualización de lista de la compra.

**Funcionalidad futura / mejoras:**
* Usuario: Recuperar contraseña
* Usuario: Modificar datos de la cuenta
* Usuario: Preferencias
* Usuario: Roles
* Alimentos: Edición.
* Recetas: Edición.
* Despensa: Edición de stock.
* Menú: Guardar el menú generado como menú base para esos criterios y permitir editarlo con opción de volver al menú inicial.
* Lista de la compra: Guardar la lista generada como lista base para esos criterios y permitir editarla con opción de volver a la lista inicial. 
* Búsqueda: Alimentos/Recetas/Menús/Listas de la compra.
* Definir privacidad de tus contenidos.
* Compartir contenidos con otros usuarios.
* Alimentos/Recetas: Asociar un precio para que genere menús en base a un presupuesto.

**Definición de entidades:**
* Ingredientes/alimentos:
  * ID Alimento
  * Nombre
  * Categoría/s (opcional)
  * Descripción (opcional)
  * Foto (opcional)
  * Fecha creación
  * Fecha actualización
  * Autor (usuario)
* Recetas: 
  * ID Receta
  * Título
  * Dificultad
  * Categoría (opcional)
  * Número de personas.
  * Foto/s (opcional)
  * Descripción (opcional)
  * Alimentos y cantidad de ellos.
  * Fecha creación
  * Fecha actualización
  * Autor (usuario)
  * Otra tabla: Historial de recetas de usuarios
    * Receta usada por un usuario.
    * Fecha
* Despensa
  * ID Despensa
  * Alimentos, cantidad de ellos
  * Fecha creación
  * Fecha actualización
  * Propietario (usuario)
* Menú
  * ID Menú
  * Título
  * Receta y fecha de consumo de la receta.
  * Fecha creación
  * Fecha actualización
  * Autor (usuario)
* Lista de la compra
  * ID Lista de la compra
  * Título
  * Alimentos, cantidad de ellos
  * Fecha creación
  * Fecha actualización
  * Propietario (usuario)
* Usuarios
  * ID Usuario
  * Nombre de usuario
  * Correo
  * Contraseña
  * Fecha de creación
  * Fecha de última conexión
  * Activo
  * Otras preferencias (podría ser otra entidad)