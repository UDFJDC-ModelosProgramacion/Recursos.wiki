# **Crear una nueva colección en Postman**

En Postman una colección es un conjunto de peticiones (u operaciones) que se realizan al API. Como decisión de diseño tendremos una colección por cada uno de los recursos del API. Para este tutorial tomaremos como referencia el recurso Author. 

Diríjase a la sección Collections que se encuentra en el menú de la izquierda. Allí debe dar clic en el símbolo + o en el botón New. 

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXc7m6JXN3MM_5Js5aSlL-glhLxWo1pxqD6BEbqnlpXgOssqP92p6o_btpOUrNo_VEf4YY5VcOicpb2BToiA4-48timv9ownFm1KHauGd1-V0RBtyfrgbq7nUl9vOfeBZRJ4QPRh-GNiCBQ3l9VhB7BQ66Od?key=47SYq7YEchlahx29XHVomg)


Allí se redirigirá a una pestaña la cual le permitirá elegir un nombre para la colección. Para este caso dejamos como nombre Author.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXcgtSTRs73Pktdq2c5UkIwfJWb4iFg34QDHgQDFiZVthkQPyNiPmrLzlZpCw74YjVQ0wlollr0kIw39eEMITx-3jzz-mFfFAu_xWYP3z-alPZ4qEBW4TvBfuj6EC0ns2hNuCBGz46CLT5acedvOPj2YAA?key=47SYq7YEchlahx29XHVomg)

## **Crear un autor**

A continuación documentamos las operaciones del API. Iniciamos con la operación para agregar un autor a la colección de autores. 

Seleccione la colección a la izquierda de la pantalla y haga clic derecho sobre el nombre de la colección y seleccione _add request._ La llamaremos “Crear un autor”

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfLiP3ZNwO4a1hrIVTy82Yr5AsBiFp3CGXyFD-gh7u976d7QMbaX1EsT64wWyQ1Z8lvDD3bcneTm2jswcRjgWYT75yd_81CXTHiVSmkQ-TQBKgt3pwFAnFS01zc_i57lTv4-xw5gs5C7ATBF8C15PQgfZI?key=47SYq7YEchlahx29XHVomg)

En los menu dropdown seleccionamos el tipo POST. En la URL dejamos el valor `{{baseURL}}/authors`.

 ![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXcWsK3-RyCz0bRiCx1KxR3afTg08ZlElvpZ_OKpxSr4vHXr4B_qrLC0Le5wcAh80XHNdtoOMBK_maa_nRRtwryZnzmW2tQi3jQS6yZwU7SRpVXRO3EJcJSg2Kk9PIoOwv8ldRFldLkCwdTZaUijWiNHzEM?key=47SYq7YEchlahx29XHVomg)


|                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Nota: `{{baseURL}}` es una variable la cual representa la URL base del servidor para nuestras peticiones. En esta API utilizaremos el valor http\://localhost:8080/api. Este valor lo elegimos porque la implementación del API se hará posteriormente en el framework Spring Boot el cual escucha peticiones en el puerto 8080 y tendremos una ruta base (api). Cuando se estén realizando pruebas, cuando se cambie de framework o cuando el API esté en producción, el contenido de la variable se puede modificar fácilmente para que apunte a un servidor específico. El valor de baseUrl lo tomaremos posteriormente de un _environment_ de Postman cuando implementemos las pruebas del API. |



Después vamos a la sección _Body_ para documentar la representación del recurso autor en formato JSON. 

Dentro de la sección _Body_ seleccionamos la opción _raw_ y allí seleccionamos el formato _JSON_. Después de eso agregamos el JSON con la representación del nuevo autor. Para este caso utilizaremos el siguiente JSON:



    {

        "birthDate": "1927-03-03T00:00:00-05:00",

        "description": "fue un escritor, guionista, editor y periodista colombiano. En 1982 recibió el Premio Nobel de Literatura.",

        "image": "https://commons.wikimedia.org/wiki/File:Gabriel_Garcia_Marquez.jpg",

        "name": "Gabriel José de la Concordia García Márquez"

    }

La operación deberá verse configurada de la siguiente manera:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdG93gyoq_ubwJ1nVFeCFhzXrawDDm71nidnI5u77KmcNb4r7Jr-QEwGXuLvTREsAyiPUnB90rn-olgmaBHFRb6WViJX6M0q4YWzeERpqMQ7NH0jU0UP6bp97ThsRQOBMR84q9bZtz0qFz6E_BeIciTf3dd?key=47SYq7YEchlahx29XHVomg)


Al final guardamos los cambios haciendo clic en el botón _Save_.

Ahora documentamos el ejemplo de respuesta de esa petición. Hacemos clic en los tres puntos de la petición y seleccionamos _Add example_. El nombre lo dejamos igual al nombre de la petición. Luego en _Body_ en la sección inferior colocaremos la respuesta que debe retornar el API después de crear un autor. El siguiente es un ejemplo de la respuesta esperada. Acá tenemos los mismos datos que enviamos al API junto con el id asignado por la base de datos. 

    {

        "id": 1,

        "birthDate": "1927-03-03T05:00:00.000+00:00",

        "name": "Gabriel José de la Concordia García Márquez",

        "description": "fue un escritor, guionista, editor y periodista colombiano. En 1982 recibió el Premio Nobel de Literatura.",

        "image": "https://commons.wikimedia.org/wiki/File:Gabriel_Garcia_Marquez.jpg"

    }

Definimos el _Status Code_ para la operación de creación el cual debe ser _201 Created_. Finalmente, hacemos clic en _Save_.


## **Obtener todos los autores** 

Agregamos un nueva operación a la colección haciendo clic derecho > Add request. El nombre será `Obtener todos los autores`. Es una petición de tipo GET y la URL es `{{baseUrl}}/authors`. 

Ahora agregamos un ejemplo de la respuesta esperada. Como decisión de diseño se ha optado por usar la representación detallada del recurso que incluye sus atributos básicos junto con las asociaciones con cardinalidad muchos que en este caso son books y prizes. 


    [

        {

            "id": 1,

            "birthDate": "1927-03-03",

            "name": "Gabriel José de la Concordia García Márquez",

            "description": "fue un escritor, guionista, editor y periodista colombiano. En 1982 recibió el Premio Nobel de Literatura.",

            "image": "https://commons.wikimedia.org/wiki/File:Gabriel_Garcia_Marquez.jpg",

            "books": [],

            "prizes": []

        }

    ]

Pegaremos esta opción de respuesta y seleccionaremos el tipo de respuesta como JSON. Adicionalmente, definiremos el _Status Code_ en _200 OK_. Solo quedaría guardar y ya estaría lista la petición junto con su ejemplo.


## **Obtener un autor**

Es una petición de tipo GET, el nombre es `Obtener un autor` y la URL es `{{baseUrl}}/authors/{{author_id_1}}`. Para no dejar un valor específico de un id en la petición usamos una variable denominada {{author\_id\_1}}. 

Ahora agregamos un ejemplo de la respuesta esperada. Como decisión de diseño también se ha definido que la respuesta sea la representación detallada del recurso.

Este es el el ejemplo de la respuesta:

    {

        "id": 1,

        "birthDate": "1927-03-03",

        "name": "Gabriel José de la Concordia García Márquez",

        "description": "fue un escritor, guionista, editor y periodista colombiano. En 1982 recibió el Premio Nobel de Literatura.",

        "image": "https://commons.wikimedia.org/wiki/File:Gabriel_Garcia_Marquez.jpg",

        "books": [],

        "prizes": []

    }

El código de estado será 200.


## **Obtener un autor que no existe**

Esta operación se documentará para que el usuario entienda cómo el API notifica un error que se produce al generar una petición sobre un recurso que no existe.

Es una petición de tipo GET, el nombre es `Obtener un autor que no existe` y la URL es {`{baseUrl}}/authors/0`. Por convención ese id no existe en la base de datos. 

Ahora agregamos un ejemplo de la respuesta esperada. 

    {

        "apierror": {

            "status": "NOT_FOUND",

            "timestamp": "21-02-2023 10:01:09",

            "message": "The author with the given id was not found"

        }

    }

Adicionalmente se debe colocar un _Status Code_ _404 Not Found._


## **Actualizar un autor**

Es una petición de tipo PUT, el nombre es `Editar un autor` y la URL es `{{baseUrl}}/authors/{{author_id_1}}`. Dentro de _Body_ en formato JSON incluiremos la información del autor con los valores que se van a modificar:

    {

        "birthDate": "1927-03-03T00:00:00-05:00",

        "description": "Fue un escritor, guionista, editor y periodista colombiano. En 1982 recibió el Premio Nobel de Literatura. Vivio gran parte de su vida en Mexico",

        "image": "https://commons.wikimedia.org/wiki/File:Gabriel_Garcia_Marquez.jpg",

        "name": "Gabriel José de la Concordia García Márquez"

    }

Como se observa el atributo que se modificó fue _description_. 

Crearemos ahora un ejemplo de respuesta por parte del servidor. En el cuerpo de la respuesta incluimos la representación básica del autor en formato JSON con los cambios aplicados. Definimos el _Status Code 200 OK._


    {

        "id": 1,

        "birthDate": "1927-03-03T05:00:00.000+00:00",

        "name": "Gabriel José de la Concordia García Márquez",

        "description": "Fue un escritor, guionista, editor y periodista colombiano. En 1982 recibió el Premio Nobel de Literatura. Vivio gran parte de su vida en Mexico",

        "image": "https://commons.wikimedia.org/wiki/File:Gabriel_Garcia_Marquez.jpg"

    }


## **Actualizar un autor que no existe**


Es una petición de tipo PUT, el nombre es `Editar un autor que no existe` y la URL es `{{baseUrl}}/authors/0`. Dentro de _Body_ en formato JSON incluiremos la información del autor con los valores que se van a modificar:

Como respuesta de ejemplo tendremos el siguiente JSON. 

    {

        "apierror": {

            "status": "NOT_FOUND",

            "timestamp": "21-02-2023 10:04:10",

            "message": "The author with the given id was not found"

        }

    }

Se definirá el _Status Code_ en el valor _404 Not Found_.


## **Borrar un autor**

Es una petición de tipo DELETE, el nombre es `Borrar un autor` y la URL es `{{baseUrl}}/authors/{{author_id_1}}`. 

En la respuesta de ejemplo solo esperamos que el API retorne el código _204 No Content._


## **Borrar un autor que no existe**

Es una petición de tipo DELETE, el nombre es `Borrar un autor que no existe `y la URL es `{{baseUrl}}/authors/0`. 

Como respuesta del servidor esperamos el siguiente mensaje en formato JSON:

    {

        "apierror": {

            "status": "NOT_FOUND",

            "timestamp": "21-02-2023 10:05:19",

            "message": "The author with the given id was not found"

        }

    }

Adicionalmente se configura un _Status Code 404 Not Found_.


# **Documentación de las asociaciones**

En la documentación del API no se deben tener en cuenta únicamente los recursos individuales sino también sus asociaciones. Para nuestro caso de estudio el recurso autor tiene una asociación con el recurso libro. Esto implica que crearemos una colección adicional para esa documentación, que la llamaremos AuthorBooks.

Las peticiones que incluiremos en esta colección son las siguientes:

- Agregar un libro a un autor

- Agregar un libro que no existe a un autor

- Obtener un libro de un autor

- Obtener un libro que no existe de un autor

- Obtener un libro que no está asociado a un autor

- Obtener los libros de un autor

- Asociar libros a un autor

- Asociar libros que no existen a un autor

- Borrar un libro a un autor

- Borrar un libro a un autor que no existe

- Borrar un libro que no existe a un autor


## **Agregar un libro a un autor**

Es una petición de tipo POST y la URL es:

`{{baseUrl}}/authors/{{author_id}}/books/{{book_id_1}}`. 

Las variables author\_id y book\_id\_1 representan los ids del autor y del libro respectivamente. 

Aunque esta es una petición de tipo POST no incluye un body. 

Se espera que en la respuesta el API retorne el libro al que se le agregado el autor. Esta será la documentación de la respuesta junto con el código 201 Created.


    {

        "id": 1,

        "name": "Historia de los hombres lobo 2",

        "isbn": "930330149-8",

        "image": "https://static.iris.net.co/arcadia/upload/images/2017/7/31/64899_1.jpg",

        "publishingDate": "2000-08-20",

        "description": "Jorge Fondebrider traza un mundo fantÃ¡stico con mapas de la geografÃ­a real y de sus mitologÃ­as, observando a los hombres lobo que han vivido en la imaginaciÃ³n de Europa y AmÃ©rica.",

        "editorial": {

            "id": 1,

            "name": "Norma"

        },

        "reviews": [],

        "authors": [

            {

                "id": 2,

                "birthDate": "1927-03-03",

                "name": "Gabriel José de la Concordia García Márquez",

                "description": "fue un escritor, guionista, editor y periodista colombiano. En 1982 recibió el Premio Nobel de Literatura.",

                "image": "https://commons.wikimedia.org/wiki/File:Gabriel_Garcia_Marquez.jpg"

            }

        ]

    }

 

## **Agregar un libro que no existe a un autor**

Es una petición de tipo POST  y la URL es:

    {{baseUrl}}/authors/{{author_id}}/books/0

Se espera que en la respuesta el API retorne el código 404 junto con el mensaje descriptivo del error.


    {

        "apierror": {

            "status": "NOT_FOUND",

            "timestamp": "21-02-2023 10:15:29",

            "message": "The book with the given id was not found"

        }

    }


## **Obtener un libro de un autor**

Es una petición de tipo GET  y la URL es:

    {{baseUrl}}/authors/{{author_id}}/books/{{book_id_1}}

Se espera que en la respuesta el API retorne el libro del autor junto con el código 200 Ok.


    {

        "id": 1,

        "name": "Historia de los hombres lobo 2",

        "isbn": "930330149-8",

        "image": "https://static.iris.net.co/arcadia/upload/images/2017/7/31/64899_1.jpg",

        "publishingDate": "2000-08-20",

        "description": "Jorge Fondebrider traza un mundo fantÃ¡stico con mapas de la geografÃ­a real y de sus mitologÃ­as, observando a los hombres lobo que han vivido en la imaginaciÃ³n de Europa y AmÃ©rica.",

        "editorial": {

            "id": 1,

            "name": "Norma"

        },

        "reviews": [],

        "authors": [

            {

                "id": 2,

                "birthDate": "1927-03-03",

                "name": "Gabriel José de la Concordia García Márquez",

                "description": "fue un escritor, guionista, editor y periodista colombiano. En 1982 recibió el Premio Nobel de Literatura.",

                "image": "https://commons.wikimedia.org/wiki/File:Gabriel_Garcia_Marquez.jpg"

            }

        ]

    }

 


## **Obtener un libro que no existe de un autor**

Es una petición de tipo GET  y la URL es:

     {{baseUrl}}/authors/{{author_id}}/books/0

Se espera que en la respuesta el API retorne el código 404 con un mensaje descriptivo del error.


    {

        "apierror": {

            "status": "NOT_FOUND",

            "timestamp": "21-02-2023 10:17:39",

            "message": "The book with the given id was not found"

        }

    }

 

## **Obtener un libro que no está asociado a un autor**

Es una petición de tipo GET  y la URL es:

    {{baseUrl}}/authors/{{author_id}}/books/{{book_id_2}}

Note que en este caso se asume que el libro con el id `{{book_id_2}}` existe en la base de datos pero no se le ha asociado a ningún autor. Por tanto se espera que en la respuesta el API retorne el código 412 con un mensaje descriptivo del error.



    {

        "apierror": {

            "status": "PRECONDITION_FAILED",

            "timestamp": "21-02-2023 10:19:03",

            "message": "The book is not associated to the author"

        }

    }

 


## **Obtener los libros de un autor**

Es una petición de tipo GET  y la URL es:

    {{baseUrl}}/authors/{{author_id}}/authors

Se espera que en la respuesta el API retorne el listado de los libros del autor junto con el código 200.


    [

        {

            "id": 1,

            "name": "Historia de los hombres lobo 2",

            "isbn": "930330149-8",

            "image": "https://static.iris.net.co/arcadia/upload/images/2017/7/31/64899_1.jpg",

            "publishingDate": "2000-08-20",

            "description": "Jorge Fondebrider traza un mundo fantÃ¡stico con mapas de la geografÃ­a real y de sus mitologÃ­as, observando a los hombres lobo que han vivido en la imaginaciÃ³n de Europa y AmÃ©rica.",

            "editorial": {

                "id": 1,

                "name": "Norma"

            },

            "reviews": [],

            "authors": [

                {

                    "id": 2,

                    "birthDate": "1927-03-03",

                    "name": "Gabriel José de la Concordia García Márquez",

                    "description": "fue un escritor, guionista, editor y periodista colombiano. En 1982 recibió el Premio Nobel de Literatura.",

                    "image": "https://commons.wikimedia.org/wiki/File:Gabriel_Garcia_Marquez.jpg"

                }

            ]

        }

    ]


## **Asociar libros a un autor**

Es una petición de tipo PUT  y la URL es:

    {{baseUrl}}/authors/{{author_id}}/books 

En el cuerpo de la petición se incluirá una lista con los nuevos libros que se agregarán al autor. 

Este es el ejemplo del body. 

    [

        {

            "description": "Jorge Fondebrider traza un mundo fantástico con mapas de la geografía real y de sus mitología, observando a los hombres lobo que han vivido en la imaginación de Europa y América.",

            "editorial": {

                "id": {{new_id_e}},

                "name": "Norma"

            },

            "id": {{new_id_b}},

            "image": "https://static.iris.net.co/arcadia/upload/images/2017/7/31/64899_1.jpg",

            "isbn": "930330149-8",

            "name": "Historia de los hombres lobo 2",

            "publishingDate": "2000-08-20T00:00:00-05:00"

        },

        {

            "description": "DescripciÃ³n para el libro 2",

            "editorial": {

                "id": {{new_id_e}},

                "name": "Norma"

            },

            "id": {{new_id_b2}},

            "image": "https://static.iris.net.co/arcadia/upload/images/2017/7/31/64899_1.jpg",

            "isbn": "930330149-2",

            "name": "Historia de los programadores",

            "publishingDate": "2003-08-20T00:00:00-05:00"

        }

    ]

Se espera que en la respuesta el API retorne el listado de libros junto con el código 200 Ok.


    [

        {

            "id": 1,

            "name": "Historia de los hombres lobo 2",

            "isbn": "930330149-8",

            "image": "https://static.iris.net.co/arcadia/upload/images/2017/7/31/64899_1.jpg",

            "publishingDate": "2000-08-20T05:00:00.000+00:00",

            "description": "Jorge Fondebrider traza un mundo fantÃƒÂ¡stico con mapas de la geografÃƒ­a real y de sus mitologÃƒ­as, observando a los hombres lobo que han vivido en la imaginaciÃƒÂ³n de Europa y AmÃƒÂ©rica.",

            "editorial": {

                "id": 1,

                "name": "Norma"

            },

            "reviews": [],

            "authors": []

        },

        {

            "id": 2,

            "name": "Historia de los programadores",

            "isbn": "930330149-2",

            "image": "https://static.iris.net.co/arcadia/upload/images/2017/7/31/64899_1.jpg",

            "publishingDate": "2003-08-20T05:00:00.000+00:00",

            "description": "DescripciÃ³n para el libro 2",

            "editorial": {

                "id": 1,

                "name": "Norma"

            },

            "reviews": [],

            "authors": []

        }

    ]

 
## **Asociar libros que no existen a un autor**

Es una petición de tipo PUT  y la URL es:

    {{baseUrl}}/authors/{{author_id}}/books

En el cuerpo de la petición se incluirá una lista con los nuevos libros que se agregarán al autor los cuales no deben existir. 

Este es el ejemplo del body. 

    [

        {

            "description": "Jorge Fondebrider traza un mundo fantastico con mapas de la geografia real y de sus mitologias, observando a los hombres lobo que han vivido en la imaginacion de Europa y America.",

            "id": 0,

            "image": "https://static.iris.net.co/arcadia/upload/images/2017/7/31/64899_1.jpg",

            "isbn": "930330149-8",

            "name": "Historia de los hombres lobo 2",

            "publishingdate": "2000-08-20T00:00:00-05:00"

        }

    ]

Se espera que en la respuesta el API retorne el código 404 junto con el mensaje de error.



    {

        "apierror": {

            "status": "NOT_FOUND",

            "timestamp": "21-02-2023 10:25:21",

            "message": "The book with the given id was not found"

        }

    }


## **Borrar un libro de un autor**

Es una petición de tipo DELETE  y la URL es:

    {{baseUrl}}/authors/{{author_id}}/books{{book_id_2}}

Se espera que en la respuesta el API retorne el código 204.


## **Borrar un libro a un autor que no existe**

Es una petición de tipo DELETE  y la URL es:

 `{{baseUrl}}/authors/0/artworks/{{artwork_id_2}}`. 

Se espera que en la respuesta el API retorne el código 404 junto con el mensaje de error.


## **Borrar una libro que no existe de un autor**

Es una petición de tipo DELETE  y la URL es:

    {{baseUrl}}/authors/{{author_id}}/books/0

Se espera que en la respuesta el API retorne el código 404 junto con el mensaje de error.


# **Exportar las colecciones**

Por defecto todas las colecciones quedan guardadas en el workspace del usuario, no obstante podemos guardarlas en el repositorio del proyecto. 

Para esto debemos exportarlas a una carpeta del proyecto. Entonces, seleccionamos la colección, le damos clic derecho > Export.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfPt98xZyQkYTcQb70W9kgfSH12zjVx-kF7dP8bJadqiYxMpIRJHHxMAbiPBx2IuTA9oaqK8Yw3yhiChYALGPH6ci_CmauBXXQVJlRw7S12Tppty7qlp_x_s7jYZrCIwOwaxngMemeanFaIVmXqUyDo08Q?key=47SYq7YEchlahx29XHVomg)

En la ventana que aparece seleccionamos la versión v2.1 y hacemos clic en el botón Export.

Allí buscamos la carpeta collections en nuestro proyecto y guardamos el archivo. Asegúrese de que el nombre del archivo no contiene ni espacios ni caracteres especiales. 
