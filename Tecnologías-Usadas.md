El proyecto fue realizado con Node.js (v.18.17.0), el framework Nest.js (v.10.1.2) y utilizando el lenguaje Typescript (v.5.0.4). Para el alojamiento de los datos y archivos se emplearon Firebase (concretamente, Firestore como base de datos y Datastorage para almacenar audios, vídeos, documentos e imágenes) y su librería para Nestjs Firebase SDK (v9.17.1 para Firebase y v.11.5.0 para Firebase-Admin). 

También se usó como plataforma para alojar vídeos Vimeo, a través de su API (v.2.3.1). 

Para las compras de los cursos e ebooks, se utilizó el servicio de Stripe (v.13.4.0). 

Por último, se usó Postman (v.10.16.0) para realizar solicitudes de prueba a los endpoints que se implemementaron y las colecciones fueron exportadas a la carpeta llamada postman_docs.