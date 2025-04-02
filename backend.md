# **Clonar el proyecto** 

Desde una terminal clone el proyecto back con el siguiente comando:

    git clone <URL de su repositorio>

Para ejecutar el back puede usar VSCode o Spring Tools. Explicaremos el proceso para cada uno de ellos.

# **Ejecución desde VSCode**

Ingrese al directorio donde descargó su proyecto y ejecute el siguiente comando:

    code .

Con el comando “`code .`” se abrirá una instancia de VS Code en la carpeta contenedora del proyecto. 

Como siguiente paso debe asegurarse de que estas extensiones están instaladas en VS Code:

**Extensión Pack for Java** 

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdzAU_f-AukiUOfWUwSKAyW0zCTdKJjVsoPCMfOh-SkRE3TE96i1M9pQNY1R-NIpou1vP-a2itdCY-om6HJX8gQUnWoFsT3hUoiOUhHeCeUXsAj3S-3_aFpJwFXk-ZSaVN9zbm-AegmURh4XI_DWaWPztWz?key=bNOAxx4lZOSf3z56n6V3VA)

**Spring Boot Dashboard**

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXffkeh-ESgf2kMGFzZCbMHJJAZ8VD5KVuq6e3NXU-ycoatEQqzdtPOdk6chifE42cFAz-pdifJvBYyGz0tpakwwDDMSDT63YxJjMWkX84YAWllgjs7Xp72Ivuvvy3dXhPklpuD6UefxP8qqH9JpH_e2eug?key=bNOAxx4lZOSf3z56n6V3VA)

**Lombok Annotations Support**

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdgazVE0S343ehnfPxpNMeO3_Ud8t1IVYaJdc-jrickeYQSn0RiGDH1URU3igsBtehgaP9Z6DYfdZ7_tyTSNaQbLEaJIoJRZn2jjHjPfF41aEBfZRarq4dtTLToOUwoltIytwCpG8Ikj9ukI9AFZKqm78nb?key=bNOAxx4lZOSf3z56n6V3VA)


Luego vaya al Spring Boot Dashboard (en la parte inferior izquierda), seleccione su proyecto y haga clic en el botón Run. 

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXcLT-eb2ZITZ83yDX-bksfMAbcxHi7RFg3pGoX4uAFCFgSgpuiKkRdCV9Uq0bQLXX1qnlodXtd3N8fnUaYcL23WRPBxLGC0U2OLMMjyklOswsCNbCOTMZVvWuaxj1-5pOmIkdAhYwVskXTdAgO5LgaZZdmf?key=bNOAxx4lZOSf3z56n6V3VA)

Si todo está correcto deberá aparecer el siguiente mensaje en la consola de depuración:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdmklAZXlIVCNpLZCGjwm4Aot4PAxjxpZRa2XJSWkPYvnFywVElMYsKhARuxauTxFQioDA23eDXdYwoYLS16YjbRANSyV97GkllxMUCDjivqf15d7DOPghKacBouSqo7GdTRqZZpx4znb4hJvAUEH-Q70iB?key=bNOAxx4lZOSf3z56n6V3VA)

Lo anterior significa que el servidor local del back-end está funcionando y listo para recibir peticiones en el puerto 8080. 

# **Ejecución desde Spring Tools**

Abra Spring Tools. En el Package Explorer seleccione la opción Import projects…

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXcy8Dbd9HRUw2ckpioUxUCnV8GMOsoDgOysiIi-iT84Epy7so8fpKH8wAhcUq0qNrzkyNCb47H_x20rtwDPTODEXcESV5PcM2_Bl2AfwzC8zzNpL0XI9EXgoBOzVezbDT9w-48Hzh8-KuAkJHucdUoc-y6d?key=bNOAxx4lZOSf3z56n6V3VA)

En la siguiente ventana seleccione Git > Projects from Git (with smart import).

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdg6EHoHPGSl-sYjEwQYe6QsfMtf0TR23Tqorfuhkk_8amu2fPQkiTitkjdQjGABfWjNYQbzaf1oT05ajrzIxrk6GXF4AIYJnoWJCfZQYG_RTAaC6mkDthbIDR-EyMuSlO1u9oOwtDvk7W0tGAn3Pl7mGPp?key=bNOAxx4lZOSf3z56n6V3VA)

Seleccione “Existing local repository”.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfKo0N5QU6LzGb9W2MwL9FUIDm0rtmXnVzU9yeodVWsD64pnKgpl9miJ0r6e0Wj_2YDNqLx1diaq1iirkV4cxnf7DXB9QqNskLWULdqCufbjfDJl26e-uSVibAlcALv_-4QoZg4ikaQxsCiJBOtMkunwiem?key=bNOAxx4lZOSf3z56n6V3VA)

Luego haga clic en Add y busque la carpeta donde clonó el proyecto.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXe6a8xX23WrrDBeXhDfap8JvvN5G8I7TIBAKRLrCbTaCsYCtOrsq05rRoYGs31HpiTi3agdu67-bd6gE73oMeqC5U_aSjCNc2dmB2sphv6CYxZQUOEEnvfwrdFRLneWwsTrg5sDe_-Y961VIVeAcffL8xtq?key=bNOAxx4lZOSf3z56n6V3VA)

El asistente de importación detectará que hay un proyecto de Spring en la carpeta. 

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXcCmKu6jX7BuuUKp7MP5PKhw_peTNtkMAkXWAs8Kz_7m1wYQSVf6V3K5JAorrNZtcwf9XcObNsUapRxpIWyWtLSO9qCyKvZoO3PiycCkrlvIfWOq-8MpS3-xtVqSpp-5Yt6eIcDscc0YVka0eLoyVV3BL4?key=bNOAxx4lZOSf3z56n6V3VA)

Haga clic en el botón Finish. En el Package Explorer deberá aparecer el proyecto importado.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdgWarDqxHe4eGJ3wB90asYVMFt128E8t-Xk-6JPROX_q8oe2IkOmKM511YAunOXBZI5-CUK85EyK6NPfHK1ByUr9WzEriNxZc43lW6vr7cXKWXkEkle3Wdh0E-8gassmr0HKsBJwmrfeYgdrFY-JxgYpSp?key=bNOAxx4lZOSf3z56n6V3VA)

En la parte izquierda aparecerá la ventana Boot Dashboard. Despliegue la opción local y seleccione bookstore-back, clic derecho > (Re)start.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfNZ9_KBtQ6OmA_dmPMSDqIO-WrFm0gbHXR_8i1yfDe_Jkk1KZ2O7bKNdYqbboVgFQYv_yd5D7R_1AKmmPl7Ofzb11-TyxrnPXZ1Evau3wP66wI4CYXKvQxa_75EmyqXTkWGD6U9Hl4b53vLkLEXmuAFit1?key=bNOAxx4lZOSf3z56n6V3VA)

Si todo está bien deberá aparecer este mensaje en la consola del IDE.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdCbl4yFplFjvOMtAtmjAy6heOSoOVUBR82_PUTotRqdRRB4crSwTsTWSWnXjSeu7XREdoZ6MGmOqQjq0dUTBm9FDgttFcGwPDvGWcoBCfmVar0Pi3WkFiAfPoPcCddQK7OcH_XWWsujh_sTTfn0h9vKTZF?key=bNOAxx4lZOSf3z56n6V3VA)

# **Consultar estado del back**

Para verificar si el back quedó correctamente desplegado, desde un navegador abra la siguiente dirección:

    http://localhost:8080/api 

Esto debe mostrar la siguiente información:

 ![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXeSf7f2ZNJNrlwduHf2aV5ZZ7KToEWflqhvAlq_w1R6q5ZXWIFZ7qhRtki_bjQ1FAAJ234DuY0Nou0sTIF70hbdmpcZISE1mu5X6-Orlft4rgahC0x8BaPY7wttQA7a_dTLC13JpCwYvgvfQSrFWDyWL9Hz?key=bNOAxx4lZOSf3z56n6V3VA)
