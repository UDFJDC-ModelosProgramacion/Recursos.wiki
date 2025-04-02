# Tutorial Persistencia en Spring


## **¿Qué aprenderá?**

Al finalizar este tutorial el estudiante estará en capacidad de realizar la implementación de la persistencia de una entidad utilizando JPA y el framework Spring Boot.

## **¿Qué necesita?**

Para realizar este tutorial Ud. debe:

1. Tener el ambiente de desarrollo instalado.

2. Contar con el modelo de entidades.

# **Descripción de la aplicación que se va a construir**

El siguiente diagrama muestra el modelo conceptual del caso de estudio sobre el que se basa este tutorial.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdVyoxPyh000_glNEenJwtdEdMOJcl2l5k4481zaR0AUxFz8xBkYOsgh8-DLUje532uNsqiiIH9rw0yBu5eAFLWI64eO_6GXdJIpHM-IXCwROfXpZ9Evd0s7r978gQcdDHLHoolbPtxox0dA4Y3UGy_gMQ?key=taT7b6IIuaqtfWzFCTd4KQ)

El ejemplo ha sido creado para que tenga distintos tipos de relaciones entre los recursos. La siguiente tabla describe las relaciones. En paréntesis está el nombre del extremo de la relación que se convertirá en el atributo que se modela en Java. Por ejemplo, la clase `Book` tendrá un atributo llamado `reviews.`

|                      |                                                                                                                    |
| -------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Asociación           | Descripción                                                                                                        |
| Book - Review        | Un libro tiene un conjunto de revisiones (`reviews`)Una revisión le pertenece a un único libro (`book`)            |
| Book - Author        | Un libro puede tener varios autores (`authors`)Un autor puede haber escrito varios libros (`books`)                |
| Book -  Editorial    | Un libro es editado por una única editorial (`editorial`).Una editorial puede edita muchos libros (`books`)        |
| Author - Prize       | Un autor puede haber recibido muchos premios o ninguno (`prizes`)Un premio le pertenece a un único autor (author). |
| Prize - Organization | Un premio es otorgado por una única organización (`organization`)Una organización otorga un único premio (`prize`) |


# **Modelo de entidades**

El siguiente diagrama muestra la transformación del modelo conceptual al modelo de entidades. 

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfSofPK1kdWXGar-DK24yOWADSXAnzPWG6IfERTR7eYLvsLgNHrA-5XPJ_2XGjJoz6aq_JWH6fXPUFn1QJq7QSV9fJZIcPYn0GrGi80e7eOxtEaPyOpobt6OdxaXdng4BsCwz9a5z135Abc8WnpS9k78UtJ?key=taT7b6IIuaqtfWzFCTd4KQ)

Las decisiones de diseño que se toman son las siguientes:

1. Por cada clase del modelo conceptual se crea una clase que representa la entidad que va a persistir en la base de datos. 

2. A cada clase se le agrega el sufijo Entity

3. Todas las entidades heredan de `BaseEntity` (no se incluye esto en el modelo por claridad).

4. Para cada clase entidad, se toman todos los extremos opuestos de las relaciones que tiene con otras clases (clases destino de la relación). Cada extremo se anota de acuerdo con la cardinalidad de la asociación. 

Dependiendo del caso, en cada anotación también se debe incluir, entre otros:

1. El atributo correspondiente en la clase destino.

2. El modo de cargue de la asociación, es decir, si se hace en forma inmediata (EAGER) o en forma perezosa (LAZY).

3. Si la operación de persistencia se va a propagar a las clases relacionadas (Cascade).

# **Implementación clase BaseEntity** 

La clase `BaseEntity` es una clase abstracta que es una superclase de todas las clases de entidades del proyecto. La clase tiene la anotación `@Data` de la librería lombok sirve para autogenerar setters y getters de los atributos de la clase. La anotación `@MappedSuperclass` indica que esta es la clase de la cual las entidades van a heredar, además de omitir la creación de una tabla en la base de datos con esta clase. 

Tiene el atributo id de tipo Long que corresponde a la llave primaria. Este atributo contiene varias anotaciones:

- `@PodamExclude`: indica que no se generarán valores sobre este atributo cuando se utilice Podam.

- `@Id`: indica que el atributo es la llave primaria.

- `@GeneratedValue(strategy = GenerationType.IDENTITY)`: indica que el valor de este atributo será generado en la base de datos cada vez que se ingresa un registro. La estrategia es que el primer objeto ingresado tenga el id 1 y este se incremente en cada registro de la tabla.

El siguiente es el contenido completo de esa clase:

    package co.edu.udistital.mp.bookstore.entities;

    import javax.persistence.GeneratedValue;

    import javax.persistence.GenerationType;

    import javax.persistence.Id;

    import javax.persistence.MappedSuperclass;

    import lombok.Data;

    import uk.co.jemos.podam.common.PodamExclude;

    /**

     * Entidad genérica de la que heredan todas las entidades. Contiene la

     * referencia al atributo id

     *

     * @author ISIS2603

     */

    @Data

    @MappedSuperclass

    public abstract class BaseEntity {

    	@PodamExclude

    	@Id

    	@GeneratedValue(strategy = GenerationType.IDENTITY)

    	private Long id;

    }


# **Implementación de la clase BookEntity**

Ahora vamos a analizar la implementación de la clase `BookEntity`. Tenga en cuenta que si quiere replicar este ejercicio en VS Code debe crear un archivo denominado BookEntity.java el cual se ubica en la carpeta `entities` tal como se observa en la siguiente imagen:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXcY2i9JR51AFW5x5tE0GAWgS0ZT3sGsCgSOvK38f4F8uLPUf1wz6WYlj-Q7JRe6F4UXawbIH5u26EqCPNmXktjxxoI4OQA2_B8SMGgn3KBqw_rsCjWp7ZO9FTLOOvfEOwwS2oAz06dK_4wzOfNdRLieNmFe?key=taT7b6IIuaqtfWzFCTd4KQ)

Este es el contenido del archivo BookEntity.java:

    package co.edu.udistital.mp.bookstore.entities;

    import java.util.ArrayList;

    import java.util.Date;

    import java.util.List;

    import javax.persistence.CascadeType;

    import javax.persistence.Entity;

    import javax.persistence.ManyToMany;

    import javax.persistence.ManyToOne;

    import javax.persistence.OneToMany;

    import javax.persistence.Temporal;

    import javax.persistence.TemporalType;

    import lombok.Data;

    import uk.co.jemos.podam.common.PodamExclude;

    /**

     * Clase que representa un libro en la persistencia

     *

     */

    @Data

    @Entity

    public class BookEntity extends BaseEntity {

    	private String name;

    	private String isbn;

    	private String image;

    	@Temporal(TemporalType.DATE)

    	private Date publishingDate;

    	private String description;

    	@PodamExclude

    	@ManyToOne

    	private EditorialEntity editorial;

    	@PodamExclude

    	@OneToMany(mappedBy = "book", cascade = CascadeType.PERSIST, orphanRemoval = true)

    	private List<ReviewEntity> reviews = new ArrayList<>();

    	@PodamExclude

    	@ManyToMany

    	private List<AuthorEntity> authors = new ArrayList<>();

    }

Notamos que la clase está anotada con @Entity. Esto indica que la clase de Java se convertirá en una tabla en la base de datos. 

También tiene la anotación de Lombok @Data para facilitar la definición implícita de getters y setters para cada uno de los atributos de la clase. 

Cuenta con los siguientes atributos de tipo String: el nombre, el isbn, la imagen y la descripción.

Incluye un atributo `publishingDate` que es de tipo Date. Este atributo tiene la anotación @Temporal(TemporalType.DATE). Esta sirve para indicarle al ORM que la columna de la tabla en la base de datos almacenará solo la parte de la fecha. 

La clase tiene tres asociaciones con las clases `EditorialEntity, ReviewEntity `y` AuthorEntity. `

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXcnP71ICIs9TM0NGlBBN9umnwysWFLeKJ06AzJxdRxMSVKHFIqg4pWjFVAGIhTYDDHsWCoaUGbG8JYoXU59LvmOl7JAEGQtxJFKG1yE1uClZUbH1_d0wVK8XyevaASjS8VIEX6PubdwwIW40_t2oUToCZNa?key=taT7b6IIuaqtfWzFCTd4KQ)

Tomando como referencia el diagrama anterior podemos observar que los extremos opuestos de la asociación (del lado de la clase destino) tienen el nombre que se usará para denominar el atributo. En este caso los atributos serán denominados `editorial, reviews` y `authors`. 

Además de tener un tipo, cada uno de estos atributos deben tener una anotación que le permita a JPA crear adecuadamente las tablas. A continuación explicaremos esas anotaciones.

## **Asociación Book - Review** 

Esta es una relación de uno a muchos (OneToMany); es decir, un libro tiene muchos reviews. 

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfnNAMovu1k41z2eGeKYCFPcM6y0XE_B2t-KWK__hW50ORvnqUFKFIEcRuY4ZXkRA8x8qj9q5av53sUwO5R0BLOjWzkr13_9jATW2pb42ubAnUgdPGrDCd9Z6HQ_AHrcBYoVMwLZTG5C_-TOOV1WGJkJa_c?key=taT7b6IIuaqtfWzFCTd4KQ)

La clase `BookEntity `tendrá la siguiente definición del atributo `reviews`:

    …

    @OneToMany(mappedBy = "book", cascade = CascadeType.PERSIST, orphanRemoval = true)

    private List<ReviewEntity> reviews = new ArrayList<>();

    ...

Note que la anotación `@OneToMany` sobre `reviews `tiene varios atributos:

- `mappedBy = "book"` para indicar que esta relación que estamos definiendo se refiere a la misma que en la clase `ReviewEntity `está definida con el atributo "book". Con respecto a las tablas significa que es la tabla de reviews quien tiene la llave foránea del libro al que corresponde cada review.

- `cascade = CascadeType.PERSIST` significa que cuando se persista un libro con reviews asociadas se persistirán también las reviews. De igual forma, si un libro se elimina se deben eliminar todas sus reviews.

- `orphanRemoval = true `significa que no puede haber una review si no está asociada con un libro; es decir, una review no puede estar "huérfana".

Lo anterior implica que cuando se implemente la clase `ReviewEntity `deberá tener la siguiente definición del atributo `book`:

    …

    @ManyToOne

     private BookEntity book;

    ...


## **Asociación Book - Author**

Esta es una relación de muchos a muchos (ManyToMany); es decir, un libro tiene muchos autores. 

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdf2PXxpu-nPbbMQEDIWCjnTV4C2uustiumYj_912Qw0E8mBHO8Crg9WMq3Ryf661ly8nxDrkyoSWbCxed-XkAM5wxnai-Fa7iY8HiUs0JcvqTtEJTpTUKILscSTB2hpnqCCT53NCJuSRGnfAdvUW4mqJY?key=taT7b6IIuaqtfWzFCTd4KQ)

La clase `BookEntity `tendrá la siguiente definición del atributo `authors`:

    …

    @ManyToMany

    private List<AuthorEntity> authors = new ArrayList<>();

    ...

En este caso, como la cardinalidad de la asociación es “muchos” significa que el atributo será una colección, en este caso una lista. 

Lo anterior implica que cuando se implemente la clase `AuthorEntity `deberá tener la siguiente definición del atributo `books`:

    …

    @ManyToMany(mappedBy = "authors")

    private List<BookEntity> books = new ArrayList<>();

    ...

Tenga en cuenta que la clase que no tenga la anotación mappedBy será la dueña de la asociación. En este caso en la asociación Book - Author la dueña de la asociación es BookEntity. Esto es importante recordarlo cuando se haga la implementación de la lógica.  


## **Asociación Book - Editorial**

Esta es una relación de muchos a uno (ManyToOne); es decir, un libro tiene una única editorial. 

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdABy5rXXsaYKPAd7Q1_0FuGRsBK04B1-04BEwjLGR5Czz4vnd_q1oUj8Gb2EypzG0KzatMzvXIeXWv6Sbop3e0SdB8Nsm_pqqCCuKeFa633SOgSbrMUnIewtt3PRDzKgGwa_11FIYEs_JfhMA3W0wJhQOg?key=taT7b6IIuaqtfWzFCTd4KQ)

La clase `BookEntity `tendrá la siguiente definición del atributo `editorial`:

    ..

    @ManyToOne

    private EditorialEntity editorial;

    ..

Lo anterior implica que cuando se implemente la clase `EditorialEntity `deberá tener la siguiente definición del atributo `books`:

    ..

    @OneToMany(mappedBy = "editorial")

    private List<BookEntity> books = new ArrayList<>();

    ..


# **Definir la interfaz Java que implementa la persistencia**

Luego de haber implementado la entidad con las anotaciones necesarias, continuamos con la implementación de la interfaz Java encargada de la persistencia de la entidad. 

En el paquete `repositories` del proyecto encontramos toda la capa de persistencia. Cada entidad que se haya definido en el paquete `entities` debe tener una interfaz de persistencia asignada. Esa interfaz extiende de [`JpaRepository`](https://docs.spring.io/spring-data/jpa/docs/current/api/org/springframework/data/jpa/repository/JpaRepository.html), la cual incluye los métodos para las operaciones CRUD una entidad: Create, Retrieve, Update, Delete. 

Si quiere replicar el ejemplo, en la carpeta repositories agregue un nuevo archivo denominado BookRepository.java.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfRnC-NvU35sqpe6JVaYXOaiKSZqAKYTLQALr9fWmP6zNRSNwFiV6NF8wtjmVYOQW0heG4Es8P1JOcahewQ4h-No0R2N8CaLXnLmEt8cPFW1bPNq0JrGILkBXmVvh3MmAly8oqSYZLIEoHgI078hPqI4A3y?key=taT7b6IIuaqtfWzFCTd4KQ)

Revisemos el contenido del archivo BookRepository.java:

    package co.edu.udistital.mp.bookstore.repositories;

    import java.util.List;

    import org.springframework.data.jpa.repository.JpaRepository;

    import org.springframework.stereotype.Repository;

    import co.edu.udistital.mp.bookstore.entities.BookEntity;

    @Repository

    public interface BookRepository extends JpaRepository<BookEntity, Long> {

    	List<BookEntity> findByIsbn(String isbn);

    }

La interfaz está anotada con `@Repository`, lo que indica que será un repositorio, es decir, que encapsulará el comportamiento de almacenamiento, recuperación y búsqueda que emula una colección de objetos.

La interfaz extiende de `JpaRepository`. Esto permite que la clase tenga acceso a la API completa de `CrudRepository` y `PagingAndSortingRepository`. De este modo, se contará con las operaciones CRUD básicas (crear, obtener, actualizar y borrar) y también operaciones para paginación y ordenamiento.

En los parámetros de la interface genérica `JpaRepository` se agrega el tipo de la entidad (en este caso `BookEntity`) y el tipo de dato de la clave primaria (en este caso Long). 

Con lo anterior sería suficiente. No obstante, es posible que queramos hacer métodos específicos de búsqueda en nuestra base de datos, por ejemplo con la estructura `SELECT * FROM Tabla WHERE columna=parámetro`. En este caso debemos crear las definiciones de esos métodos en la interfaz. 

Como podemos observar en el ejemplo, se ha agregado la búsqueda de un libro a partir de su `isbn. `Este es un método adicional al método que trae la interface `JpaRepository` para buscar un libro por su llave primaria (findById). Para esto declaramos el método `findByIsbn` el cual es implementado automáticamente por la clase que implementa nuestra interface `BookRepository` y que es creada por el framework. Para que la implementación sea automática se usa el prefijo findBy y luego se agrega el nombre del atributo por el que se quiere hacer la búsqueda en notación Pascal Case. 

De este modo ya hemos implementado la entidad y la persistencia de esa entidad. Esto mismo debe hacerlo con todas las clases resultantes para su proyecto. 


# **Verificar la creación de las tablas en la base de datos**

Luego de implementar la persistencia y asegurarse de que el proyecto se haya ejecutado correctamente se debe verificar la creación de las tablas en la base de datos. 

Para esto ingrese en un navegador a la dirección <http://localhost:8080/api/h2-console> 

En la ventana que aparece a continuación se pedirán tres valores: **JDBC URL**, **User Name** y **Password**. La información para estos valores la puede consultar en el código fuente de su proyecto, en el archivo src/main/resources/application.properties. Para el caso del proyecto de ejemplo del curso, los valores son los siguientes: 

 

spring.datasource.url=**jdbc:h2:mem:bookstore** (este es el valor para JDBC URL) 

spring.datasource.username=**sa** (este es el valor para User Name) 

spring.datasource.password=**password** (este es el valor para password) 


![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXeqCNJaUSwuhIa_SK0Jm8cfzsava-twBeFUw3wH8dRg6bBeKl4uShPCaxLGYrNBJpZJt8KluTxNSZwRk1abgAuS-59dv52Ewdsz3s_smGALee0C6wD_B-QZeQM879kJ6BjAxEZHgIobWLhq5h1EgkhOLIo?key=taT7b6IIuaqtfWzFCTd4KQ)

 
Al ingresar, en la parte izquierda de la pantalla podrá observar las tablas de las entidades y las asociaciones que fueron creadas: 

 

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfJm774dtmNMH1JWWOGeZn0WMIfLkt-66Pvj7i7Lqe4Mg6F8tDEpo8CQPmfxbDhEEmTZ6ZBE5I4f47uapEKySDQ9rngbq-gJfsP-K_GTugIxw73PZTjCzILbdIcydY3hZDh8WI6VeZbt6yvcljSACY2E8PY?key=taT7b6IIuaqtfWzFCTd4KQ)

 

 

 
