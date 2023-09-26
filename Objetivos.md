# Objetivos / Alcance

###  1.  Diseñar e implementar la gestión de generadores de contenido (publishers) y suscriptores, incluyendo gestión de contraseñas, cambio y recuperación:

Se usó como base de datos Firebase, concretamente, el servicio de Firestore. Se implementaron métodos para registrar, modificar, recuperar clave de seguridad, contraseña, cambiar contraseña, iniciar sesión, refrescar sesión, cerrar sesión, consultar a todos los usuarios registrados o a uno en particular.

Por otro lado, también se implementaron métodos para la gestión de roles de usuario, estos pueden ser tres: Admin (administrador de la plataforma), Subscriber (usuarios que compran ebooks y cursos) y Publisher (usuarios que ofrecen sus ebooks y cursos a otros usuarios). Los métodos realizados son los siguientes: registrar, consultar, modificar roles, agregar un rol a la lista de roles de un usuario registrado y eliminar un rol de la lista de roles de un usuario registrado.

### 2. Implementar la creación de un curso con secciones y contenidos asociados a cada sección, nombre, descripción y listado de contenidos incluidos en audios, vídeos y documentos:

Los cursos se registran tanto en Firestore como en el servicio Datastorage también ofrecido por Firebase. Cada curso está estructurado en secciones, y cada sección contiene recursos digitales (vídeos, audios, ebooks) asociados a ella, además, las secciones pueden contener subsecciones, pero las subsecciones no pueden tener subsecciones, por lo que solo se manejan dos niveles. Para las secciones y subsecciones, se implementaron los siguientes métodos: crear, actualizar, consultar (por palabras clave, id, etiquetas o sin filtros), agregar recurso digital, activar/desactivar recurso digital de una sección o subsección.

Ahora, para los cursos, se implementaron los siguientes métodos: crear y subir curso, actualizar curso, agregar sección, consultar (por palabras clave, id, etiquetas o sin filtros) y comprar un curso.

### 3. Implementar la creación y publicación de ebooks:

Los ebooks son uno de los recursos digitales que ofrecen los generadores de contenido o publishers. Al igual que los cursos, se registran tanto en Firestore como en el servicio Datastorage. Los métodos desarrollados son los siguientes: subir y crear ebook, actualizar, consultar (por palabras clave, id o sin filtros) y comprar ebook. Además, se implementó un método que solo aplica a los ebooks en formato PDF que agrega un mensaje al final del contenido del mismo: 'This ebook was purchased on [FECHA ACTUAL] by: [NOMBRE DE USUARIO] and email: [EMAIL DE USUARIO] through AGA SOCIAL LLC'

### 4. Implementar la gestión de pagos por el contenido, registro, consultas, manejo de reclamos.

Para los pagos en la plataforma, se utiliza Stripe como API para manejar todo lo relacionado a pagos, tanto de cursos, como de ebooks.

Para el manejo de consultas y reclamos, se implementó un sistema de mensajería propio de la plataforma. Los métodos realizados para la mensajería son los siguientes: crear, actualizar estado de mensaje (destacado, archivado, borrador, leído, no leído, eliminado), crear, agregar o eliminar etiquetas personalizadas a un mensaje y consultar mensajes (leídos, no leídos, destacados, archivados, borradores, eliminados, recibidos, enviados, por palabras clave o sin filtro)

### 5. Implementar la carga de contenidos como audios, vídeos y documentos:

Los audios y vídeos se encapsularon en una misma entidad llamada Media, los documentos se refieren a los ebooks en formatos EPUB, PDF, DOCX, etc, además. también es posible subir imágenes con distintos fines, como puede ser la foto de perfil de un usuario o la portada de un curso/ebook. Todo esto es subido a Datastorage mediante una jerarquía de directorios definida, ésta varía dependiendo del tipo de archivo a subir.

En el caso de los vídeos, también existe la posibilidad de subir un vídeo desde la plataforma a Vimeo, siendo esto posible mediante su API o también pueden ser registrados aquellos vídeos ya existentes fuera de la plataforma y alojados en servicios como Youtube.

### 6.  Programar las pruebas End 2 End para cada método desarrollado:

Para las pruebas se hizo uso de las librerías supertest y jest, así como librerías propias de Node como @nestjs/testing. Las pruebas se encuentran en la carpeta llamada test, dentro de la misma, se encuentran las pruebas desarrolladas clasificadas en subcarpetas que tienen por nombre el de la entidad o servicio relacionado. Por ejemplo, las pruebas de ebooks se encuentran en la subcarpeta ebooks de test.

