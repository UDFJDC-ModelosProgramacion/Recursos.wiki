## **¿Qué aprenderá?**

Al finalizar este tutorial el estudiante estará en capacidad de configurar el entorno de trabajo para el curso en su propia máquina.


## **¿Qué necesita?**

Para realizar este taller Ud. debe:

1. Tener una conexión a internet

2. Un equipo con sistema operativo Windows 10 u 11

# ********

# **Software requerido**

Descargue los siguientes programas. Para la fecha de elaboración de este tutorial, estas son las versiones probadas.

|                    |             |                                                                  |
| ------------------ | ----------- | ---------------------------------------------------------------- |
| **Software**       | **Versión** | **URL de descarga**                                              |
| Git                | 2.45.2      | <https://git-scm.com/download/>                                  |
| Java JDK           | 21          | <https://www.oracle.com/co/java/technologies/downloads/#java21>  |
| Node.js            | 20.16.0 LTS | <https://nodejs.org/en/>                                         |
| Postman            | 11          | <https://www.postman.com/downloads/>                             |
| Visual Studio Code | 1.9.1       | <https://code.visualstudio.com/download>                         |
| Spring Tools       | 4.24.0      | <https://spring.io/tools>                                        |

# **Instalar Git**

Descargue e instale Git.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXcg9xObvKLRMfAFP1H2QuI9-gQWrttXw8F4RfU1eqGu3DnQUK7bN5DQYibLdmTa4oc0hptNK-XH10DsATlJ8zeOgMbJPr4VpkDdCwqkP6oipEeRJg9pv0rZRK59TodYQDDrg4OJursApNdLCFlCt-vz1Aqx?key=JkQ6TW3pwSPH_EuPvf3q-Q)

Siga los pasos por defecto del instalador. 

Cuando finalice, abra una nueva consola (Powershell o cmd) y ejecute los siguientes comandos:

    git config --global user.name "FirstName LastName"

    git config --global user.email “UniandesLogin@uniandes.edu.co"

Reemplace los valores “FirstName”, “LastName” y “UniandesLogin” por su nombre, apellido y login uniandes.

# **Instalar el JDK** 

Descargue e instale el JDK de Java de 64 bits para Windows. 

Recuerde que es necesario que la versión del JDK sea la 21. Si instala una versión diferente es posible que no pueda compilar los proyectos de la clase.  

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXeiMaP8WKM1jbbasr-r1qA4mWbHL0SOf4Dt9NPvpMzP8PUE_ifS1SYiaMYcSN_7vaBxImPBUZPxo9fKwWuceQqmNbnRIzcwI8PwofhnB4kZX9_MZbYJB9oeC3tnKV4sbiyBbrVFyrtd78RYnxzQk571YqmP?key=JkQ6TW3pwSPH_EuPvf3q-Q)

Siga los pasos por defecto del instalador.

# **Instalar Node.js**

Descargue e instale Node.js LTS (Long Term Support).

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXexrl227DBAfh1i8iHsSgMpC81HhaNP5hbIB2m_tIbnKhggwBTpwFmhblrPT1a-luYgTlHbcItAnNl95ktR_aVnRqXcuw7qY5dQhDSXsrYl7VRvHmEvYeclTrQR3KV4DVsq9GDPkM6h_545tYcgFgNKrxMd?key=JkQ6TW3pwSPH_EuPvf3q-Q)

Siga los pasos por defecto del instalador. Asegúrese de indicar en la instalación, que se agregue Node al PATH.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXc2nBETP6hAbarwcb9O3E25zhYrfbuPEnz7tt5AUboqn1Y6tSxHMvs6CV6eRON6TozECKKI6IElFjKUMOcA5MfMbD-iz9Tik-_2z1JiCWDgUgDgMc4FGqgAwg7_E_3qPFStzpvBFKOqRjtgkKieee7zrVHD?key=JkQ6TW3pwSPH_EuPvf3q-Q)

Para verificar que Node.js se haya instalado correctamente, abra una consola y ejecute el comando `node -v`. La salida del comando debe ser la versión instalada de Node.js. 

# **Instalar Postman**

Descargue e instale Postman.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfJVtxgwA_vygOXzQciDiFyqwx3vQNzWIk4Th8L6vKkCNVW0RW_LD0RwcPWyptyZ2YAJIXC0gFFmelYMjS2blldF7a8wOhsj5ecIvm2vPG4rhmwcz7miL7TPB3SZsUw1vQuV9ex9Elv_WyNSp6tiffOXamZ?key=JkQ6TW3pwSPH_EuPvf3q-Q)

Siga los pasos por defecto del instalador. Es recomendable hacer una cuenta de postman para publicar luego sus colecciones. Para eso habrá la aplicación y cree una cuenta nueva, preferiblemente con su correo uniandes.


# **Instalar newman y postman-combine-collections**

Desde una consola ejecute los siguientes comandos:

    npm install -g newman

    npm install -g postman-combine-collections

Al ejecutarlos, podrá ver un resultado similar a este:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXeVApAXgM6Or70SnvhMUPZX813Q5jJ-mbqajv7b0ugEFBr-NnfFAwcjN4jyOciwq_tvY6J2yvG12-Aj5mALA-7ka98lv9rJSrBLZ2_veeQs_vkd-Pkw2ilelws_cOEHGbCiEfKhMv-zdPJQTiK2YEnXje-g?key=JkQ6TW3pwSPH_EuPvf3q-Q)

Recuerde que puede cambiar los mensajes que salen, lo importante es que salga en algún momento en la consola el símbolo ‘+’ seguido del paquete que se quiso instalar.

Para asegurarse de que `newman` quedó correctamente instalado, desde la misma consola ejecute el comando `newman` y deberá obtener la salida que se muestra a continuación:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXeGj8K0Pe0NRuFvaZHHUYftcc7ocGb_gzXdtoiDEIJQtKXAfchX8UegJRX2j6WH95I9PhMLKok8VS52pDa_fMp_JKNFRbqT9Hv6nRqfUJniFuX8nVjYzU1QMs_mxlrDdbESGwWHD4tI6SqpA4kdwnnrkpuL?key=JkQ6TW3pwSPH_EuPvf3q-Q)

# **Instalar VS Code**

Para la elaboración del front de la aplicación se recomienda usar VS Code, el cual es un editor de texto poderoso que nos permite a través de extensiones, agilizar nuestra productividad a la hora de escribir código.

Descargue VS Code e instálelo.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdBUPtmn9J_If4jmml1UPBSocw_N2SEnlCHeef4_qnzdJzr8nX3_aSM-CXbkc6ozCU0KntNBtc2L9sXKmLyN3bMdP59b9Gp4AfjH9HDUAyU7H_91A1te4SA2uPwUwr_Rvx8CY_TTKHDFRw82gRjV4iitGo?key=JkQ6TW3pwSPH_EuPvf3q-Q)

Siga los pasos de instalación por defecto.

## **Instale Spring Boot Extension Pack**

Abra VSCode. En el menú de la parte izquierda seleccione el ícono Extensions y luego busque la extensión Spring Boot Extension Pack de VMware e instálela.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfvT6wlQXfrNQV3NS41Q5cYc6uf-n-U8_vPfBTphQFRUX6ulGp3uTHc5nVzUo0pJQ4ZMXb11mcDN3KdTvsJuGmfjYC8WH7V0gtNLwJacB3f37NnRdoZ5ojxnOmnunMIaqdbWr38yx1nw_imErcpr1lMh_lz?key=JkQ6TW3pwSPH_EuPvf3q-Q) 

\

## **Instale Extension Pack for Java**

Instale la extensión denominada Extension Pack for Java (de Microsoft). 

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXePqU1R3dgqmUuVHu6dtMrUTJoga3E_TPDikDmJr4I44lgBacEYOGljb77lVKFdoAzvPaKwNqBzy8BfWV7Pl8qa88zyZyXrawdLuAYArmeZeWh-AZNXkfi4_UsDhRUSEGRuZDedMxOxluwbTMmbD4SfPFcI?key=JkQ6TW3pwSPH_EuPvf3q-Q)


## **Instale Lombok**

Instale la extensión denominada Lombok Annotations Support for VS Code (de Microsoft).

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXcIgGOy9kFD72XUWMsvx4GMHppqVF5twGU0pGf7En6edGT_zTxQSQsqm9kFe7Wzyadht7VjtTAazOSSc27duwVTP7DM1OqIesIKM6q9QB6OQ2kPUr4V8ZhjpoIAN4ZKdz359PM_u4ANGz7atiMaiq5rlTeB?key=JkQ6TW3pwSPH_EuPvf3q-Q)


# **Instalar Angular CLI**

Abra una consola y ejecute el comando `npm install -g @angular/cli`. 

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXekGxWmDx_Qd1R4hqxUUW5oSbRetrfg5uupFSob_NCYcfWxrMMLhIb3A1l9Rwm2xlmgsH63ZJ250Hqt7lPICuPXUEGxho-cqUHTtfeJ6aavq6BJp-Y0O5N6YWwUx47EeDg5os3cSjrCEkOaUwcP7Cc7YUhG?key=JkQ6TW3pwSPH_EuPvf3q-Q)

Para verificar que Angular CLI quedó bien instalado, ejecute en una consola el comando `ng help`, el cual deberá entregar la siguiente salida:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXd5pkxDi2eSQVylGQ8bvuzusENApRPooEVy_hVMYLKEa_R6u9alUsefDyvR6Qv_l4Si70Pev4fGohq0BMfVxf4Xozn0pg76rPSC5SK4DlCx3jOx_QBxCYNY4rzCKmsxXBWHNtKZSpV4dfckL1ln2rmyh8I?key=JkQ6TW3pwSPH_EuPvf3q-Q)

Con esto terminaría el proceso de instalación de software en su propia máquina para el desarrollo del curso de Desarrollo de SW en Equipo. Cualquier duda no duden en contactar a su profesor.


# **Instalar Spring Tools**

Para el desarrollo del back también puede usar el IDE Spring Tools. Cuando descargue el archivo descomprímalo en un carpeta de su equipo. 

Luego vaya al sitio <https://projectlombok.org/download> y descarge la librería Lombok. Abra el archivo descargado.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdv3zDhgPKSlFrhglEkbJ1XAQZVb1LiLu4xxQafho90uQi_cUSi6jsI4-gVrwVcTMLy76IWRf0bNW72c4075AkXG_B08u98R2VEP-UR01l-ak-bhXdKOu8FjvEw-A_EibLiOXI1SSZvunTZIYyXm7mxEfQ?key=JkQ6TW3pwSPH_EuPvf3q-Q)

Cuando aparezca la anterior ventana, haga clic en el botón “Speficy location…”, busque la carpeta donde descomprimió Spring Tools y haga clic en “Install / Update”. 

Luego aparecerá esta ventana indicando que se ha instalado correctamente. 

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXcyowQtpEAc1JjNsrqKMds_bz3t048sjzJKTyaEYQ2xQ4FO-N3k05J-JP4Pu1tOADBmzs484p5-M3t6DrYVc4TNi9MDsYMUbChIx12lnwH8F21i3GkW0Ki6JPjNUOBbdHo0IMYOzA2rYfGwSoggZVmdgfI9?key=JkQ6TW3pwSPH_EuPvf3q-Q)
