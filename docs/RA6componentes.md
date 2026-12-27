# RA6. Componentes

!!! info "RA6"
    Programa componentes de acceso a datos identificando las características que debe poseer un componente y utilizando herramientas de desarrollo.



<span class="mi_h3">Revisiones</span>

| Revisión | Fecha      | Descripción                                |
|----------|------------|--------------------------------------------|
| 1.0      | 25-07-2026 | Adaptación de los materiales a markdown    |
| 1.1      | 28-07-2026 | Ampliación con preguntas de autoevaluación |
| 1.2      | 04-12-2026 | Ampliación con ejemplo 5                   |
| 1.3      | 11-12-2026 | Ampliación con el apartado de MongoDB      |


## 1. Introducción

Spring es un framework de código abierto para crear aplicaciones en Java o Kotlin de forma más fácil, rápida y ordenada. Facilita el trabajo de crear objetos, conectar clases, preparar la base de datos y configurar servidores.

Spring se basa principalmente en:

- **Inversión de Control (IoC):** Se encarga de crear y gestionar los objetos de la aplicación.

- **Inyección de Dependencias (DI):** Coloca los objetos donde hacen falta automáticamente.


Además tiene tres pilares:

**1. Autoconfiguración (Spring Boot): prepara el proyecto por ti**

- Servidor web.

- Conexión a base de datos.

- Estructura de proyecto.

- Dependencias necesarias.


**2. Starters: paquetes listos para usar según lo que quieras hacer**

| Starter                        | Descripción                   |
|--------------------------------|-------------------------------|
| spring-boot-starter-web        | para rutas y controladores    |
| spring-boot-starter-thymeleaf  | para páginas HTML             |
| spring-boot-starter-jdbc       | para conexión a BD y consultas SQL                |
| spring-boot-starter-data-mongodb   | para conexión a BD y consultas MongoDB                |



**3. Anotaciones: indican qué hace cada clase**

Las anotaciones son etiquetas especiales que se colocan encima de clases, funciones o atributos para decirle a Spring cómo debe comportarse con ese código. Las anotaciones son, por tanto, la forma en la que Spring entiende la aplicación. Spring tiene muchísimas anotaciones, porque es un framework muy grande y sirve para muchos tipos de proyectos (web MVC, microservicios, seguridad, batch, mensajería, etc.).

En nuestro caso, como vamos a trabajar únicamente con Spring Boot, API REST, vistas HTML, Spring JDBC (consultas SQL) y Spring Data MongoDB, no es necesario aprender todas las anotaciones que ofrece Spring. Basta con conocer un conjunto reducido de anotaciones básicas, suficientes para desarrollar un backend completo y funcional.

En las siguientes tablas se recogen las anotaciones más importantes que utilizaremos (a medida que avancemos, irán apareciendo otras anotaciones adicionales que se introducirán solo cuando sean necesarias para la aplicación):

- Anotaciones de arranque de la app

| Anotación                | Dónde se usa           | Para qué sirve                          |
| ------------------------ | ---------------------- | --------------------------------------- |
| @SpringBootApplication | Clase principal        | Marca la clase de arranque de la aplicación Spring Boot y activa la auto-configuración y el escaneo de componentes |

> **Nota:** Empezaremos viendo @RestController de forma sencilla en el Ejemplo 1, después trabajaremos con vistas web HTML usando @Controller + Thymeleaf (apartados 3 y 4), y finalmente retomaremos todas estas anotaciones REST en el apartado 5 para construir una API REST real devolviendo JSON sobre MongoDB.

- Anotaciones API REST

| Anotación          | Dónde se usa | Para qué sirve |
| ------------------ |--------------|----------------|
| @RestController    | Clase            | Indica que la clase es un controlador REST y que los métodos devuelven directamente datos (normalmente JSON). |
| @RequestMapping    | Clase o método   | Define la ruta base o una ruta concreta para acceder a un recurso                    |
| @GetMapping        | Método           | Atiende peticiones HTTP **GET** (lectura de datos)                                   |
| @PostMapping       | Método           | Atiende peticiones HTTP **POST** (creación de datos)                                 |
| @PutMapping        | Método           | Atiende peticiones HTTP **PUT** (actualización de datos)                             |
| @DeleteMapping     | Método           | Atiende peticiones HTTP **DELETE** (eliminación de datos)                            |
| @RequestBody       | Parámetro        | Permite recibir datos enviados en el cuerpo de la petición (JSON)                    |
| @PathVariable      | Parámetro        | Permite recoger valores de la URL (por ejemplo, un identificador)                    |


- Anotaciones MVC (vistas)

| Anotación        | Dónde se usa | Para qué sirve |
| ---------------- |--------------|----------------|
| @Controller      | Clase        | Marca una clase como controlador MVC tradicional, devolviendo vistas (HTML con Thymeleaf)       |


- Anotaciones de lógica de negocio

| Anotación       | Dónde se usa | Para qué sirve |
| --------------- |--------------|----------------|
| @Service        | Clase            | Marca una clase como servicio, donde se implementa la lógica de negocio                  |
| @Autowired      | Atributo o constructor | Inyecta automáticamente una dependencia gestionada por Spring                      |



- Anotaciones de acceso a datos

| Anotación   | Dónde se usa | Para qué sirve |
| ----------- |--------------|----------------|
| @Repository | Clase o interfaz | Indica que la clase o interfaz se encarga del acceso a datos y de la gestión de excepciones de base de datos |



Los componentes principales de Spring Framework son:

| Componente      | Descripción                                                                             |
|-----------------|-----------------------------------------------------------------------------------------|
| Spring Core     | El núcleo del framework, encargado de la inyección de dependencias                      |
| Spring Boot     | Facilita la creación de aplicaciones basadas en Spring con una configuración mínima     |
| Spring MVC      | Permite el desarrollo de aplicaciones web utilizando el patrón Modelo-Vista-Controlador |
| Spring Data     | Simplifica el acceso a datos con soporte para JPA, MongoDB, Redis, entre otros          |
| Spring Security | Proporciona herramientas para implementar seguridad en aplicaciones                     |
| Spring Cloud    | Ayuda en la construcción de aplicaciones distribuidas y microservicios                  |
| Spring JDBC    | Acceso directo a bases de datos relacionales mediante SQL y JdbcClient                  |

 


## 2. Spring Boot

Para crear una aplicación se necesita crear el proyecto, desarrollar la aplicación y desplegarla en un servidor. **Spring Boot** simplifica las tareas de crear el proyecto y desplegar la aplicación ya que:

- Configura todo automáticamente.

- Trae un servidor web incorporado (permite crear aplicaciones que se ejecutan de forma independiente sin necesidad de un servidor web externo).

- Evita escribir XML.

- Permite arrancar una app con un botón.

- Usa starters (dependencias ya preparadas).

- Permite crear proyectos en segundos.


Para crear un proyecto **Spring Boot** Maven/Gradle con las dependencias necesarias tenemos dos opciones:

- Crear un proyecto Spring Boot utilizando la herramienta Spring Initializr desde la url [https://start.spring.io/](https://start.spring.io/) la cual genera un proyecto base con la estructura de una aplicación Spring Boot en un archivo .zip que podemos abrir directamente desde un IDE.

- Crear un proyecto Spring Boot utilizando un IDE que tenga instalados los plugins necesarios. En el caso de IntelliJ solamente es posible utilizar el plugin de Spring en la versión Ultimate.

Una vez creado el proyecto tendremos las configuraciones y dependencias en los archivos siguientes:

- **application.properties:** configuración de aspectos como las conexiones a base de datos o el puerto por donde acceder a nuestra aplicación.

- **pom.xml:** dependencias necesarias para que la aplicación funcione.


**Dependencia Spring Web**

- Se utiliza para desarrollar aplicaciones web, ya sea basadas en REST o tradicionales con HTML dinámico.

- Incluye un servidor web embebido (por defecto, Tomcat) para ejecutar la aplicación sin necesidad de configurarlo manualmente.

- Facilita el manejo de rutas HTTP (GET, POST, PUT, DELETE, etc.) y parámetros de solicitud a través de métodos en los controladores.

- Usa la biblioteca Jackson (incluida por defecto) para convertir automáticamente objetos Kotlin/Java a JSON y viceversa.

- Ofrece herramientas para manejar errores y excepciones de forma global mediante @ControllerAdvice o controladores personalizados.



**Pasos que sigue la ejecución de la aplicación**

- **Inicio de la aplicación:** Se ejecuta el método main, lo que inicia un servidor web embebido (por defecto, `Tomcat`) en el puerto 8080.

- **Solicitudes HTTP:**  Spring Boot permite funcionar a partir de rutas dinámicas y/o de archivos estáticos.

- **Respuesta:**  La aplicación procesa la solicitud y devuelve un resultado al navegador.




<span class="mis_ejemplos">Ejemplo 1: Aplicación Spring Boot con Spring Web</span>

A continuación se describen los pasos para crear una aplicación utilizando Spring Web.

<span class="mi_sombreado">**EJ1 - PASO 1: Crear el proyecto**</span>

Accedemos a Spring Initializr desde la url [https://start.spring.io/](https://start.spring.io/), indicamos el nombre de la aplicación y añadimos la dependencia **Spring Web** (el resto de opciones las podemos dejar como se ve en la imagen). Por último hacemos clic en el botón `GENERATE`. Esto hará que se cree el proyecto y se descargue en un archivo .zip.


<img class="con_borde" src="img/RA6/ej1-1.jpg" alt="ej1-1">


<span class="mi_sombreado">**EJ1 - PASO 2: Abrir el proyecto y ejecutarlo**</span>

Descomprimimos el archivo obtenido en el paso anterior y lo abrimos con IntelliJ. Vemos que, además de los archivos **application.properties** y **pom.xml** se ha creado automáticamente la clase **Plantas1Application** (con la anotación **@SpringBootApplication**) y la función de extensión **runApplication** que sirve para lanzar la aplicación.

<img class="con_borde" src="img/RA6/ej1-2.jpg" alt="ej1-2">


Antes de escribir una sola línea de código en nuestro controlador, vamos a ejecutar la aplicación tal y como viene por defecto. Abrimos el archivo `Plantas1Application.kt` y hacemos clic en el botón de reproducción (Run) de IntelliJ. Veremos por consola la salida de los mensajes de registro de Spring.

<img class="con_borde" src="img/RA6/ej1-3.jpg" alt="ej1-3">

> Si el puerto 8080 está ocupado aparecerá un mensaje diciendo que no se puede iniciar el servidor Tomcat. Puedes cambiar el puerto, por ejemplo al 8888, añadiendo la siguiente línea en el archivo `application.properties` (que se encuentra en la carpeta resources del proyecto):
    ```
    server.port=8888
    ```


Abrimos nuestro navegador web y accedemos a la dirección [http://localhost:8080](http://localhost:8080) pero vemos una pantalla de error genérica de Spring llamada "Whitelabel Error Page (404 Not Found)". Este error 404 significa que no hemos programado absolutamente nada para que nuestra aplicación responda en esa ruta raíz (/). El servidor está levantado, pero está "vacío" de contenido.


<img class="con_borde" src="img/RA6/ej1-4.jpg" alt="ej1-4">

!!! success "Prueba y analiza el ejemplo"
    Realiza los pasos 1 y 2 y verifica que el comportamiento de tu aplicación es el mismo que en el ejemplo.



Hemos comentado anteriormente que Spring Boot permite funcionar a partir de rutas dinámicas y de archivos estáticos. En los pasos siguientes añadiremos esas funcionalidades a nuestra aplicación


<span class="mi_sombreado">**EJ1 - PASO 3: Añadir una ruta dinámica a nuestra aplicación**</span>

Para que nuestra aplicación empiece a hacer algo útil, añadimos una función a la clase principal `Plantas1Application.kt`. Sustituimos su código por el siguiente:

```kotlin
package com.example.plantas1

import org.springframework.boot.autoconfigure.SpringBootApplication
import org.springframework.boot.runApplication

import org.springframework.web.bind.annotation.GetMapping
import org.springframework.web.bind.annotation.RequestParam
import org.springframework.web.bind.annotation.RestController

@SpringBootApplication
@RestController
class Plantas1Application{
    @GetMapping("/planta")
    fun infoPlanta(
        @RequestParam(value = "nombre", defaultValue = "Helecho") nombre: String
    ): String {
        return "¡Hola! Estás consultando información sobre la planta: $nombre."
    }
}

fun main(args: Array<String>) {
	runApplication<Plantas1Application>(*args)
}
```


**Explicación de los cambios realizados:**

* **@RestController**: se utiliza para que Spring reconozca la clase como un controlador que maneja solicitudes HTTP. Combina:
    * @Controller: Define la clase como un controlador web.
    * @ResponseBody: Indica que los métodos devolverán directamente el cuerpo de la respuesta (en este caso, texto plano en lugar de una vista HTML).

* **@GetMapping("/planta")**: Es una anotación de Spring que indica que este método debe manejar las solicitudes HTTP GET que lleguen a la URL `/planta`.
    * Enlaza la URL `/planta` con el método `infoPlanta`.
    * Cada vez que se acceda a la ruta [http://localhost:8080/planta](http://localhost:8080/planta) (asumiendo el puerto predeterminado 8080) en un navegador con un método GET, Spring ejecutará el método `infoPlanta`.

* **@RequestParam**: se usa para extraer un parámetro de la consulta (query parameter) enviado en la URL.
    * El método espera un parámetro de consulta llamado `nombre`.
    * Si el cliente no incluye `nombre` en la solicitud, el valor predeterminado será "Helecho", gracias a defaultValue = "Helecho".


<span class="mi_sombreado">**EJ1 - PASO 4: Volvemos a ejecutar la aplicación**</span>

Ejecutamos la aplicación para levantar el servidor y comprobamos el comportamiento del navegador con estas dos direcciones:


- Sin parámetros: [http://localhost:8080/planta](http://localhost:8080/planta)

<img class="con_borde" src="img/RA6/ej1-5.jpg" alt="ej1-5">


- Con parámetro personalizado: [http://localhost:8080/planta?nombre=Rosa](http://localhost:8080/planta?nombre=Rosa)

<img class="con_borde" src="img/RA6/ej1-6.jpg" alt="ej1-6">


Nuestra ruta dinámica `/planta` funciona correctamente porque la hemos mapeado de forma explícita mediante `@GetMapping("/planta")`. Pero la ruta raíz [http://localhost:8080](http://localhost:8080) sigue devolviendo la misma pantalla de error. Esto es lógico: hemos programado la ruta `/planta`, pero seguimos sin tener nada programado para la raíz `/`.


!!! success "Prueba y analiza el ejemplo"
    Realiza los pasos 3 y 4 y verifica que el comportamiento de tu aplicación es el mismo que en el ejemplo.





<span class="mi_sombreado">**EJ1 - PASO 5: Añadir una página de inicio HTML**</span>

Como hemos visto en los pasos anteriores, necesitamos que la dirección raíz [http://localhost:8080](http://localhost:8080)  muestre una pantalla de inicio amigable en lugar de un error de "página no encontrada". Para solucionar esto, nos apoyaremos en la carpeta de recursos estáticos de Spring Boot `src/main/resources/static/`. Cualquier archivo que guardemos en esta carpeta (imágenes, CSS, HTML sencillos) será servido directamente por el servidor web sin necesidad de escribir código Java o Kotlin adicional.

Una de las reglas automáticas de Spring Boot es que si guardas un archivo llamado exactamente `index.html` dentro de `static/`, el servidor lo utilizará de forma automática como la página de inicio para la ruta raíz `/`. Vamos a comprobarlo.

Crea el archivo `index.html` dentro de la carpeta `src/main/resources/static/` con el siguiente contenido:

```html
<!DOCTYPE HTML>
<html>
<head>
    <title>Portal de Plantas</title>
    <meta http-equiv="Content-Type" content="text/html; charset=UTF-8" />
</head>
<body>
<h1>Bienvenido al Portal de Plantas</h1>
<p>Explora de forma básica el catálogo introduciendo un nombre a continuación.</p>

<!-- Enlace directo que usa el valor por defecto -->
<a href="/planta">Ver planta por defecto (Helecho)</a>

<br><br>

<!-- Formulario que envía la petición GET al controlador -->
<form action="/planta" method="GET" id="plantForm">
    <div>
        <label for="plantField">Escribe el nombre de una planta:</label>
        <input type="text" name="nombre" id="plantField" placeholder="Ej. Rosa, Cactus...">
        <button type="submit">Consultar</button>
    </div>
</form>
</body>
</html>
```

Ahora, al acceder a [http://localhost:8080/](http://localhost:8080/), el navegador servirá la página de inicio siguiente: 

<img class="con_borde" src="img/RA6/ej1-7.jpg" alt="ej1-7">

Al rellenar el cuadro de texto y pulsar "Consultar", el formulario redirigirá automáticamente a `/planta?nombre=valor_introducido`. Devolviendo el mismo resultado que en el paso 4.


!!! success "Prueba y analiza el ejemplo"
    Realiza el paso 5 y verifica que el comportamiento de tu aplicación es el mismo que en el ejemplo.



<span class="mi_sombreado">**EJ1 - PASO 6: Mejorar el aspecto**</span>

Ahora vamos a darle a nuestra aplicación un aspecto más profesional utilizando `Bootstrap`. Podemos encontrar mucha documentación en internet sobre como utilizarlo. Por ejemplo en:

- [https://getbootstrap.com/docs/5.3/getting-started/introduction/](https://getbootstrap.com/docs/5.3/getting-started/introduction/)
- [https://www.w3schools.com/bootstrap5/](https://www.w3schools.com/bootstrap5/)


Hacemos algunos cambios en nuestro archivo `index.html` en `src/main/resources/static/` para que quede así:

```html
<!DOCTYPE HTML>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Portal de Plantas</title>
    <!-- CDN de Bootstrap -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body>

<!-- Contenedor principal para centrar y dar margen superior -->
<div class="container mt-5">

    <h1 class="mb-3">🌱 Portal de Plantas</h1>
    <p class="text-muted">Explora nuestro catálogo básico introduciendo el nombre de tu planta favorita.</p>

    <!-- Formulario con un ancho máximo sugerido para que no ocupe toda la pantalla -->
    <form action="/planta" method="GET" id="plantForm" class="mb-4" style="max-width: 400px;">
        <div class="mb-3">
            <label for="plantField" class="form-label">Escribe el nombre de la planta:</label>
            <input type="text" name="nombre" id="plantField" class="form-control" placeholder="Ej. Rosa, Cactus..." required>
        </div>
        <button type="submit" class="btn btn-success">Consultar</button>
    </form>

    <a href="/planta" class="link-secondary">Ver planta por defecto (Helecho)</a>

</div>

</body>
</html>
```




**Explicación de los cambios realizados:**

- `<div class="container mt-5">` Agrupa todo el contenido para que no quede pegado a los bordes de la pantalla.
- `class="form-control"` Cambia el cuadro de texto simple por un campo de texto con bordes suaves y que resalta al hacer clic.
- `class="btn btn-success"` Convierte el botón gris por defecto del navegador en un botón verde.
- `class="text-muted"` y `class="link-secondary"` Suavizan el color del texto secundario y del enlace para mejorar la jerarquía visual.


Y sustituimos el código del fichero `Plantas1Application.kt` por el siguiente:

```kotlin
package com.example.plantas1

import org.springframework.boot.autoconfigure.SpringBootApplication
import org.springframework.boot.runApplication
import org.springframework.web.bind.annotation.GetMapping
import org.springframework.web.bind.annotation.RequestParam
import org.springframework.web.bind.annotation.RestController
import org.springframework.http.MediaType // Necesario para especificar el tipo de retorno

@SpringBootApplication
@RestController
class Plantas1Application {

    // Especificamos que este método devuelve HTML para que el navegador lo renderice correctamente
    @GetMapping("/planta", produces = [MediaType.TEXT_HTML_VALUE])
    fun infoPlanta(
        @RequestParam(value = "nombre", defaultValue = "Helecho") nombre: String
    ): String {
        // Usamos una cadena multilínea de Kotlin para escribir HTML de forma limpia
        return """
            <!DOCTYPE HTML>
            <html lang="es">
            <head>
                <meta charset="UTF-8">
                <title>Detalle de Planta</title>
                <!-- CDN de Bootstrap para aplicar el diseño -->
                <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
            </head>
            <body class="bg-light">
                <div class="container mt-5">
                    
                    <!-- Alerta de Bootstrap para mostrar la información -->
                    <div class="alert alert-success shadow-sm" role="alert">
                        <h4 class="alert-heading">🌿 Consulta Realizada</h4>
                        <p class="mb-0">
                            ¡Hola! Estás consultando información sobre la planta: <strong>$nombre</strong>.
                        </p>
                    </div>
                    
                    <!-- Botón para regresar al index.html -->
                    <a href="/" class="btn btn-outline-secondary btn-sm mt-2">Volver al inicio</a>
                    
                </div>
            </body>
            </html>
        """.trimIndent()
    }
}

fun main(args: Array<String>) {
    runApplication<Plantas1Application>(*args)
}
```

**Explicación de los cambios realizados:**

- `produces = [MediaType.TEXT_HTML_VALUE]` Por defecto, un @RestController que devuelve un String lo envía como texto plano (text/plain). Al añadir este parámetro en @GetMapping, le indicamos a Spring que añada la cabecera HTTP Content-Type: text/html para que el navegador interprete las etiquetas HTML y cargue la hoja de estilos de Bootstrap.
- `Cadenas triples (""") de Kotlin` Permiten escribir código HTML estructurado en múltiples líneas sin tener que concatenar constantemente con símbolos +, facilitando mucho la legibilidad del código fuente de la clase.
- `Diseño minimalista` Se envuelve el mensaje en un componente alert `alert-success` y se incluye un pequeño botón para volver a la página principal (/), lo que permite navegar entre el formulario y el resultado de forma fluida.


> **Importante:** Escribir código HTML dentro de un @RestController sirve aquí para entender cómo funciona la cabecera Content-Type, pero en aplicaciones reales no se hace así. Para devolver HTML usaremos @Controller + Thymeleaf (apartado 3), y reservaremos @RestController para devolver datos puros en JSON (apartado 5).


Ahora el aspecto de nuestra aplicación es el que se muestra en las siguientes imágenes:

<img class="con_borde" src="img/RA6/ej1-8.jpg" alt="ej1-8">

<img class="con_borde" src="img/RA6/ej1-9.jpg" alt="ej1-9">


!!! success "Prueba y analiza el ejemplo"
    Realiza el paso 6 y verifica que el comportamiento de tu aplicación es el mismo que en el ejemplo.



!!! example "Autoevaluación"

    **Pregunta 1: Tras arrancar nuestra aplicación en IntelliJ, abrimos el navegador y accedemos a `http://localhost:8080/`. El navegador nos muestra la pantalla de error "Whitelabel Error Page" con un código de estado "404 Not Found". ¿Qué significa exactamente este comportamiento?**

    A) La aplicación ha fallado al compilarse o iniciarse debido a un error de sintaxis en el código de nuestra clase principal, por lo que el servidor web embebido se ha detenido de inmediato.
    
    B) El servidor web embebido Tomcat se ha iniciado con éxito, pero la dirección lógica `localhost` no está apuntando correctamente a nuestro propio ordenador.
    
    C) El servidor web embebido Tomcat está funcionando correctamente, pero el framework no encuentra en este momento ninguna regla o recurso estático que se encargue de responder a las peticiones en la dirección raíz (`/`).
    
    D) El navegador web ha bloqueado la conexión porque Spring Boot requiere obligatoriamente que se configure un puerto seguro cifrado (HTTPS) para poder servir páginas, incluso durante el desarrollo local.

    ??? quote "Solución"
    
        ❌ A) Si la aplicación hubiera fallado al compilar o iniciar, el servidor no estaría activo. En ese caso, el navegador mostraría un error de conexión genérico del sistema operativo ("Conexión rechazada" o "No se puede acceder a este sitio web"), en lugar de una pantalla estructurada de Spring Boot (Whitelabel Error Page).
        
        ❌ B) La dirección `localhost` (que se resuelve a la IP de bucle local `127.0.0.1`) es un estándar que siempre apunta al propio dispositivo físico del usuario. El hecho de que se devuelva una página de error de Spring demuestra que la conexión con el servidor local sí se ha establecido.
        
        ✅ C) El error 404 (Not Found) es una respuesta HTTP estructurada generada por el propio framework. Esto confirma que el servidor Tomcat se ha levantado con éxito, pero nos avisa de que aún no hemos mapeado ningún recurso (ni una vista HTML en la carpeta de recursos ni una ruta dinámica en un controlador) para responder a la ruta raíz `/` de nuestra aplicación.
        
        ❌ D) Durante la etapa de desarrollo local, Spring Boot se ejecuta perfectamente bajo el protocolo HTTP no cifrado y el puerto estándar 8080. No es necesario configurar certificados SSL (HTTPS) para levantar o depurar la aplicación en local de forma inicial.


    **Pregunta 2: Queremos modificar el puerto de red por defecto (8080) en el que se ejecuta nuestra aplicación de Spring Boot para utilizar el puerto 8888. ¿Cómo debemos realizar esta configuración?**

    A) Debemos buscar el archivo `pom.xml` y añadir una dependencia de Maven llamada `<port>8888</port>` dentro del bloque de dependencias principales.
    
    B) Debemos abrir el archivo `application.properties` (en `src/main/resources/`) y añadir la línea `server.port=8888`.
    
    C) Debemos modificar la función `main` en `Plantas1Application.kt` y pasarle el valor numérico `8888` como argumento al método `runApplication`.
    
    D) No es posible cambiar el puerto durante el desarrollo local; el puerto 8080 está configurado de forma inalterable en el servidor embebido Tomcat que incluye Spring Boot.

    ??? quote "Solución"
    
        ❌ A) El archivo `pom.xml` se utiliza de forma exclusiva para gestionar las dependencias de librerías del proyecto y coordinar su construcción con Maven, no para configurar propiedades dinámicas del servidor en tiempo de ejecución.
        
        ✅ B) El archivo `application.properties` es el archivo central de configuración de una aplicación Spring Boot. Al añadir la clave `server.port=8888`, el framework intercepta esta propiedad durante el inicio y ordena al servidor Tomcat embebido que escuche peticiones en el nuevo puerto asignado en lugar de usar el predeterminado (8080).
        
        ❌ C) La función `runApplication<Plantas1Application>(*args)` inicializa el contexto de la aplicación de Spring y le transmite los argumentos recibidos por consola, pero no expone de manera directa parámetros para la configuración de puertos en su llamada.
        
        ❌ D) El puerto del servidor web embebido es altamente configurable. Podemos modificar el puerto por motivos de seguridad o por pura necesidad técnica si otro programa (como una base de datos local o un contenedor Docker) ya está ocupando el puerto 8080 en nuestra máquina de desarrollo.



    **Pregunta 3: En el código del Paso 3 de la aplicación, el método `infoPlanta` declara el parámetro `@RequestParam(value = "nombre", defaultValue = "Helecho") nombre: String`. Si abrimos el navegador y accedemos a `http://localhost:8080/planta` (omitiendo por completo el parámetro de consulta en la URL), ¿cuál será el comportamiento de la aplicación?**
 
    A) El servidor lanzará una excepción de tipo `MissingServletRequestParameterException` y se mostrará un error de estado "400 Bad Request" en el navegador al no haber enviado un parámetro obligatorio.
    
    B) El programa se ejecutará correctamente y mostrará por pantalla el mensaje utilizando el valor por defecto: *"¡Hola! Estás consultando información sobre la planta: Helecho."*

    C) El parámetro se resolverá como un valor `null` en Kotlin, lo que provocará un error de ejecución de inmediato al intentar concatenar un objeto nulo en un tipo de dato no anulable (`String`).
    
    D) El servidor web Tomcat bloqueará la solicitud de forma automática por motivos de seguridad, ya que no se permiten peticiones HTTP GET que carezcan de parámetros en su URL.

    ??? quote "Solución"
     
        ❌ A) Por defecto, todos los parámetros anotados con `@RequestParam` son obligatorios. Sin embargo, al configurar la propiedad `defaultValue`, esta obligatoriedad se desactiva implícitamente, ya que el framework siempre dispone de un valor que asignar en caso de ausencia. No se producirá ningún error de tipo 400.
     
        ✅ B) El atributo `defaultValue` le indica a Spring Boot que, si el cliente no proporciona el parámetro `nombre` en la URL de su petición, debe asignar de forma automática el valor de texto `"Helecho"` a la variable. La aplicación se ejecuta con éxito y muestra el valor predeterminado.

        ❌ C) En Kotlin, la variable `nombre` se ha declarado de tipo `String` (tipo no anulable). Spring Boot garantiza la seguridad frente a nulos asignándole el valor configurado en el `defaultValue` en caso de que la URL no lo traiga. Si quisiéramos que fuera verdaderamente opcional y nulo, deberíamos declararlo como `String?` y prescindir del valor por defecto.
        
        ❌ D) El protocolo HTTP y el servidor Tomcat admiten perfectamente cualquier combinación de parámetros en peticiones GET (incluyendo peticiones limpias sin ningún parámetro). No existe ninguna restricción técnica ni de seguridad en el protocolo por este motivo.



    **Pregunta 4: En el código de nuestra clase principal `Plantas1Application` hemos utilizado la anotación `@RestController`. ¿Cuál es la diferencia principal entre utilizar `@RestController` y la anotación `@Controller` tradicional?**

    A) Con `@RestController`, los métodos de la clase devuelven directamente los datos en el cuerpo de la respuesta HTTP (como texto plano o JSON), mientras que con `@Controller` se espera devolver el nombre lógico de una vista HTML (como una plantilla de Thymeleaf).
    
    B) La anotación `@RestController` es de uso exclusivo para lenguajes de programación modernos como Kotlin, mientras que `@Controller` solo se puede emplear cuando programamos la aplicación en Java tradicional.
    
    C) `@RestController` permite que el servidor de aplicaciones Tomcat escuche peticiones en múltiples puertos de forma simultánea, mientras que `@Controller` limita la ejecución del servidor a un único puerto de red.
    
    D) No existe ninguna diferencia técnica real entre ambas; `@RestController` es simplemente una anotación antigua que ha quedado obsoleta con la llegada de las últimas versiones de Spring Boot.

    ??? quote "Solución"
    
        ✅ A) La anotación de conveniencia `@RestController` combina internamente `@Controller` y `@ResponseBody`. Esto significa que cualquier cadena de texto u objeto devuelto por sus funciones se escribirá directamente en el flujo de la respuesta HTTP (lo cual es idóneo para APIs REST). Por el contrario, un `@Controller` tradicional interpreta el texto devuelto como la ruta de un archivo de plantilla que debe renderizarse (como un archivo `.html`).
        
        ❌ B) Ambas anotaciones forman parte del núcleo del módulo Spring Web y son totalmente compatibles tanto en Java como en Kotlin. El comportamiento del framework es independiente del lenguaje de la JVM utilizado para escribir el código fuente.
        
        ❌ C) La configuración de los puertos de red es responsabilidad del servidor web embebido (Tomcat) y se define en el archivo `application.properties`. Ninguna anotación de controlador tiene la capacidad de influir sobre el socket del servidor a ese nivel.
        
        ❌ D) Ambas anotaciones están completamente vigentes y se utilizan a diario en entornos profesionales. La separación de conceptos es fundamental: se utiliza `@RestController` para endpoints que envían datos brutos (normalmente JSON) y `@Controller` clásico para servir interfaces de usuario completas con plantillas dinámicas.


    **Pregunta 5: Para crear la página de inicio, hemos guardado el archivo `index.html` en la ruta `src/main/resources/static/`. Si en esa misma carpeta guardamos un archivo de imagen llamado `logo.png`, ¿cuál será la dirección correcta para acceder a él desde el navegador?**

    A) Tendremos que crear obligatoriamente un controlador en Kotlin con la ruta `@GetMapping("/static/logo.png")` para que lea el archivo del disco y lo envíe.
    
    B) Deberemos acceder obligatoriamente mediante la ruta `http://localhost:8080/static/logo.png`, ya que el nombre de la carpeta contenedora debe aparecer en la URL.
    
    C) El archivo no se podrá mostrar porque la carpeta `static/` está programada para servir de forma exclusiva archivos que tengan la extensión `.html`.
    
    D) Podremos acceder a él de forma directa introduciendo en la barra del navegador la dirección `http://localhost:8080/logo.png`.

    ??? quote "Solución"
    
        ❌ A) Una de las grandes ventajas de la carpeta `static/` es que no requiere escribir código de controlador para servir archivos. Spring Boot se encarga de mapear y exponer el contenido de este directorio de manera automática en la raíz de la aplicación.
        
        ❌ B) Aunque en la estructura física del proyecto el archivo resida dentro de la carpeta `static`, de cara al exterior este directorio de recursos no se escribe en la URL de navegación, ya que Spring Boot mapea de forma transparente todo su contenido sobre el recurso raíz (`/`).
        
        ❌ C) La carpeta de recursos estáticos de Spring Boot admite cualquier tipo de recurso que el navegador sea capaz de interpretar o descargar (ficheros `.css`, scripts `.js`, imágenes de todo tipo, PDFs, fuentes tipográficas, etc.), no existiendo ninguna limitación a los documentos HTML.
        
        ✅ D) Todo archivo que se ubique dentro de la ruta física `src/main/resources/static/` se expone públicamente directo en la raíz del servidor. Por tanto, el archivo de imagen `logo.png` se servirá de inmediato al escribir su nombre justo detrás del host y del puerto configurado.



    **Pregunta 6: En el formulario HTML de nuestro archivo `index.html`, ¿qué elemento o atributo es el responsable directo de que Spring Boot sepa que el texto escrito por el usuario debe asignarse al parámetro `nombre` de nuestra función `infoPlanta`?**

    A) El atributo `id="plantField"` de la etiqueta `<input>`, que debe llamarse igual que la variable de Kotlin para que el framework realice la vinculación.
    
    B) El atributo `action="/planta"` de la etiqueta `<form>`, ya que es el encargado de enlazar de forma automática todos los campos del formulario con la base de datos.
    
    C) El atributo `name="nombre"` de la etiqueta `<input>`, cuyo valor debe coincidir exactamente con el nombre esperado por la anotación `@RequestParam` de nuestro controlador.
    
    D) El atributo `id="plantForm"` de la etiqueta `<form>`, que asocia de forma interna la estructura del formulario con nuestra clase controladora de Spring Boot.

    ??? quote "Solución"
    
        ❌ A) El atributo `id` se utiliza en desarrollo web exclusivamente para identificar de forma unívoca a un elemento concreto dentro de la estructura de la página (para aplicarle estilos CSS o manipularlo con Javascript), pero el navegador nunca lo envía al servidor al procesar el formulario.
        
        ❌ B) El atributo `action` de un formulario solo indica al navegador a qué dirección de red (URL) debe enviar los datos cuando el usuario pulse el botón de envío, pero no influye en cómo se etiquetan las variables individuales que viajan en la petición.
        
        ✅ C) Cuando un formulario se envía, el navegador web construye la petición HTTP emparejando la información en formato de "clave y valor" utilizando únicamente el atributo `name` de cada campo de entrada. Por este motivo, es imprescindible que el valor de `name` en el HTML coincida con el nombre que espera recibir nuestro método mediante `@RequestParam`.
        
        ❌ D) El identificador de la etiqueta `<form>` sirve para dar estilo u organizar la estructura de la página, pero el framework Spring Boot es completamente ajeno a este valor y no lo utiliza en ningún momento para vincular los parámetros de consulta.



    **Pregunta 7: En el archivo `Plantas1Application.kt` modificamos nuestro controlador dinámico para que devuelva un bloque de texto HTML. Para lograrlo, configuramos su anotación como `@GetMapping("/planta", produces = [MediaType.TEXT_HTML_VALUE])`. ¿Qué ocurriría si omitiéramos el parámetro `produces` y dejáramos la anotación simplemente como `@GetMapping("/planta")`?**

    A) El navegador web mostraría la página en "texto plano", es decir, veríamos literalmente escritas en la pantalla todas las etiquetas (como `<html>`, `<h1>`, etc.) en lugar de ver la página web interpretada y estilizada con Bootstrap.
    
    B) Se produciría un error de compilación en Kotlin porque el framework exige obligatoriamente declarar el tipo de medio de retorno para poder compilar textos que hagan uso de las comillas triples.
    
    C) El servidor web embebido Tomcat lanzaría un error interno del servidor de código 500 (Internal Server Error) debido a que no sabría con qué codificación de caracteres procesar la respuesta.
    
    D) No pasaría absolutamente nada; las versiones modernas de los navegadores web ignoran por completo este parámetro y detectan de manera inteligente que se trata de código HTML basándose en la primera etiqueta.

    ??? quote "Solución"
    
        ✅ A) Por defecto, un `@RestController` que retorna un objeto de tipo `String` envía la respuesta HTTP con la cabecera `Content-Type: text/plain`. Al añadir `produces = [MediaType.TEXT_HTML_VALUE]`, obligamos a Spring a enviar la cabecera `Content-Type: text/html`. Sin esta cabecera específica, el navegador interpreta que está recibiendo texto sin formato y nos muestra de forma literal las etiquetas HTML en pantalla en lugar de interpretarlas y pintarlas en su interfaz.
        
        ❌ B) El compilador de Kotlin es completamente independiente al comportamiento de la librería Spring Web. Compilará perfectamente la cadena de texto multilínea con o sin el parámetro en la anotación, ya que para Kotlin se trata de un método convencional que devuelve una variable de tipo `String`.
        
        ❌ C) El servidor Tomcat procesará la petición de forma adecuada y el controlador devolverá un código de estado HTTP exitoso (200 OK) con la cadena de texto correspondiente. No se producirá ningún fallo en el backend que deba catalogarse con un código de error de la familia 500.
        
        ❌ D) Aunque algunos navegadores web antiguos realizaban tareas de análisis de contenido para intentar adivinar el formato (*MIME sniffing*), las especificaciones de seguridad actuales de los navegadores modernos exigen respetar de forma estricta la cabecera de tipo enviada por el servidor para evitar la ejecución de código malicioso, por lo que el parámetro es totalmente necesario.


    **Pregunta 8: En el método `infoPlanta` de nuestro controlador dinámico, utilizamos las comillas triples (`"""`) al principio y al final del bloque HTML devuelto, seguido de la llamada a la función `.trimIndent()`. ¿Cuál es la finalidad de utilizar esta sintaxis en Kotlin?**

    A) Permite cifrar el código HTML en memoria antes de ser enviado por la red, protegiendo los datos de nuestra aplicación frente a posibles ataques de interceptación.
    
    B) Facilita la escritura de bloques de texto que ocupan varias líneas sin tener que usar molestos caracteres de escape (como `\"` o `\n`) ni concatenar líneas con el símbolo `+`, eliminando además la sangría común del editor de código.
    
    C) Obliga a Spring Boot a procesar el código HTML mediante el motor de plantillas Thymeleaf antes de entregarlo al cliente, haciendo que la carga de las vistas sea mucho más rápida.
    
    D) Es una sintaxis que requiere de forma obligatoria el framework Spring Boot para poder buscar de forma automática las clases de Bootstrap dentro de la cadena de texto de Kotlin.

    ??? quote "Solución"
    
        ❌ A) Las comillas triples de Kotlin no realizan ningún tipo de cifrado ni codificación de seguridad sobre la cadena de texto. Su uso es puramente estético y organizativo para facilitar la lectura del código fuente por parte del desarrollador.
        
        ✅ B) Las comillas triples (`"""`) habilitan lo que en Kotlin se conoce como "cadenas de texto en bruto" (*raw strings*). En ellas se pueden escribir comillas dobles y saltos de línea con total libertad sin necesidad de escaparlos. Por su parte, la función `.trimIndent()` detecta la sangría mínima común de todo el bloque escrito en nuestro IDE y la elimina, de modo que el código HTML se genera limpio y alineado a la izquierda.
        
        ❌ C) El motor de plantillas de Thymeleaf solo procesa archivos ubicados en el directorio `templates` a través de un controlador tradicional. Al estar utilizando un `@RestController`, el texto devuelto con las comillas triples se envía directo al cliente sin pasar por ningún motor de plantillas.
        
        ❌ D) Spring Boot y las clases de Bootstrap se comportan exactamente igual independientemente de cómo se construya la cadena de texto en Kotlin. El framework no analiza el contenido del texto para buscar clases de CSS ni requiere de esta sintaxis de forma exclusiva para funcionar.



## 3. Spring MVC y Thymeleaf

**Spring MVC** es el módulo de Spring orientado al desarrollo de aplicaciones web siguiendo el patrón **Modelo‑Vista‑Controlador (MVC)**, el cual organiza una aplicación en tres **componentes principales**:

* **Modelo**: Son los datos. Es responsable de:

    * Gestionar el estado de la aplicación.

    * Interactuar con la base de datos u otros servicios para obtener y procesar datos.

    * Proveer datos a la vista.

* **Vista**: Es lo que ve el usuario. Es responsable de:

    * Renderizar información en un formato adecuado, como HTML.

    * Mostrar al usuario los resultados de las acciones ejecutadas.

* **Controlador**: Actúa como intermediario entre el modelo y la vista. Es responsable de:

    * Procesar las solicitudes del usuario (peticiones HTTP).

    * Interactuar con el modelo para obtener o modificar datos.

    * Seleccionar y devolver la vista adecuada para responder al usuario.



Estos tres componentes trabajan de la siguiente forma:

1) El usuario interactúa con la **Vista** (interfaz). Envía un formulario o hace clic en un enlace.

2) La petición es enviada al **Controlador**.

3) El **Controlador** procesa la petición, interactúa con el **Modelo** si es necesario y selecciona la **Vista** que debe renderizar la respuesta.

4) La **Vista** presenta la respuesta al usuario.


![MCV1](img/RA6/MVC1.png)


Spring MVC forma parte del ecosistema Spring y se organiza siguiendo una arquitectura en capas en la que cada capa tiene una función concreta y se comunica únicamente con las capas adyacentes. Esta arquitectura encaja perfectamente con el patrón MVC (Model–View–Controller) y proporciona toda la infraestructura necesaria para manejar peticiones HTTP, invocar controladores y devolver vistas (HTML, JSON, etc.) lo que permite aplicaciones más mantenibles, escalables y fáciles de entender.

En la siguiente tabla se muestran las capas más habituales en una aplicación Spring con su equivalencia en Spring MVC, sus anotaciones más habituales y la función que realiza cada una de ellas:

**Anotaciones por capa y correspondencia Spring ↔ MVC**

| Capas Spring      | Capa MVC    | Anotaciones  | Función           |
|-------------------|-------------|--------------|-------------------|
| Controller (Web)                    | Controller  | `@Controller`<br>`@RestController`<br>`@RequestMapping`<br>`@GetMapping`<br> `@RequestParam` <br> `@PostMapping`<br>`@PutMapping`<br>`@DeleteMapping` | Recibe peticiones HTTP, gestiona rutas y parámetros, llama a la capa Service y devuelve una vista o una respuesta (JSON)<br>**No contiene lógica de negocio ni acceso a datos**                         |
| Model (Entidades)<br>Service (Negocio)<br>Repository (Persistencia) | Model | `@Entity`, `@Table`, `@Id`<br>`@Service`, `@Transactional`<br>`@Repository` | Contiene las clases que modelan la información del negocio, aplica reglas y validaciones y accede a la base de datos para realizar operaciones CRUD (manteniendo aislada la BD del resto de la aplicación)        |
| View (Representación HTML / JSON)               | View | *(sin anotaciones)* | Representa los datos al usuario:<br>• Archivo HTML con sintaxis específica para contenido dinámico si se utiliza Thymeleaf / JSP 	(Ubicación Thymeleaf: `src/main/resources/templates/`)<br>• Datos en formato JSON / XML en apps REST (si no se utiliza un motor de plantillas). En REST, el JSON actúa como la vista |


![MCV1](img/RA6/MVC2.png)


**Vistas con Thymeleaf**

Thymeleaf es un motor de plantillas que permite mezclar HTML con datos dinámicos proporcionados por el controlador en Spring MVC. Utiliza atributos especiales que comienzan con th: para manipular estos datos de forma dinámica. La siguiente tabla muestra los atributos Thymeleaf más comunes:

| **Atributo**    | **Descripción**                                                                                        | **Ejemplo**                                                                                           |
| --------------- | ------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------- |
| **`th:text`**   | Rellena el contenido de un elemento HTML con un valor dinámico.                                        | `<p th:text="${mensaje}">Texto por defecto</p>`                                                       |
| **`th:each`**   | Itera sobre una colección (lista, array, etc.) y genera un nuevo elemento HTML para cada item.         | `<ul><li th:each="planta : ${plantas}" th:text="${planta.nombre}">Nombre de la planta</li></ul>`      |
| **`th:if`**     | Muestra el contenido solo si la condición es verdadera.                                                | `<p th:if="${hayPlantas}">Hay plantas registradas</p>`                                                |
| **`th:unless`** | Muestra el contenido solo si la condición es falsa.                                                    | `<p th:unless="${hayPlantas}">No hay plantas registradas</p>`                                         |
| **`th:href`**   | Construye enlaces dinámicos para el atributo `href` de un enlace `<a>`.                                | `<a th:href="@{/planta/{id}(id=${planta.id})}">Ver detalles</a>`                                      |
| **`th:src`**    | Construye enlaces dinámicos para el atributo `src` de una imagen `<img>`.                              | `<img th:src="@{/imagenes/{nombreImagen}(nombreImagen=${planta.imagen})}" alt="Imagen de la planta">` |
| **`th:action`** | Define la URL a la que se enviará un formulario cuando se haga submit.              | `<form th:action="@{/planta/guardar}" method="post"><button type="submit">Guardar</button></form>`    |
| **`th:object`**   | Asocia un objeto del modelo con el formulario, permitiendo vincular automáticamente sus atributos. | `<form th:object="${planta}" th:action="@{/planta/guardar}" method="post">...</form>`                |
| **`th:value`**  | Rellena el valor de un campo de formulario (`input`, `textarea`, etc.) con un valor dinámico.          | `<input type="text" th:value="${planta.nombre}" />`                            |
| **`th:field`**  | Asocia un campo de formulario con un atributo del modelo de Spring, vincula los datos automáticamente. | `<input type="text" th:field="*{nombre}" />`                                     |




<span class="mis_ejemplos">Ejemplo 2: Aplicación utilizando Spring MVC y Thymeleaf</span>

A continuación se describen los pasos para crear una aplicación que es un CRUD sobre una colección de plantas almacenada en memoria y que tiene las siguientes vistas:

- Pantalla de bienvenida desde la que se accede al listado de plantas.
- Pantalla de listado con un botón para añadir plantas nuevas y el listado de plantas con botones para mostrar sus detalles, modificarlos o eliminarla.
- Formulario con campos para modificar la información de una planta o añadir una nueva.


<span class="mi_sombreado">**EJ2 - PASO 1: Crear el proyecto**</span>

Accedemos a Spring Initializr desde la url [https://start.spring.io/](https://start.spring.io/), indicamos el nombre de la aplicación `plantas` y, en este caso, además de la dependencia **Spring Web** necesitamos también **Thymeleaf** (el resto de opciones las podemos dejar como se ve en la imagen). Por último hacemos clic en el botón `GENERATE` para descargar nuestro nuevo proyecto.

Opcionalmente podemos añadir **Spring Boot DevTools** que nos ahorrará tiempo de desarrollo ya que:

- Reinicia automáticamente la aplicación cuando cambias código.

- Recarga las plantillas Thymeleaf sin reiniciar manualmente.

Para tener estas funciones activas, además de añadir la dependencia, hay que configurar IntelliJ para que compile al guardar. Esto se consigue activando las opciones siguientes:

- Build project automatically (Settings → Build, Execution, Deployment → Compiler)

- Allow auto-make to start even if developed application is currently running (Settings → Advanced Settings)

De esta forma, cuando realicemos un cambio en un archivo de código de nuestra aplicación, bastará con guardarlo y recargar el navegador (sin reiniciar la app) para ver los cambios inmediatamente.

<img class="con_borde" src="img/RA6/ej2-1.jpg" alt="ej2-1">

Descomprimimos el archivo obtenido en el paso anterior y lo abrimos con IntelliJ. Dejamos el archivo `PlantasApplication.kt` (clase principal) tal como está y añadimos los archivos de nuestra aplicación para que la estructura del proyecto quede como en la siguiente imagen:

<img class="con_borde" src="img/RA6/ej2-2.jpg" alt="ej2-2">


<span class="mi_sombreado">**EJ2 - PASO 2: Añadir modelo, repositorio, servicio y controlador**</span>

<span class="mi_h3">Modelo</span>

El **modelo** representa los datos de la aplicación. Creamos el archivo `Planta.kt` dentro de la carpeta `src/main/kotlin/com/example/plantas/model/` con el código siguiente:

```kotlin
package com.example.plantas.model

data class Planta(
    var id_planta: Int,
    var nombre: String,
    var tipo: String,
    var altura: Double,
    var foto: String
)
```

**Explicación del código:**

`data class` Es una clase especial de Kotlin diseñada específicamente para almacenar datos. Al usarla, Kotlin genera automáticamente de forma interna los métodos `getters`, `setters`, `toString()`, `equals()` y `copy()`, lo que nos ahorra escribir decenas de líneas de código repetitivo.

| Atributo | Tipo | Descripción                                             |
| :--- | :--- |:--------------------------------------------------------|
| `id_planta` | `Int` | Identificador único de cada planta (clave primaria).    |
| `nombre` | `String` | Nombre común de la planta.                              |
| `tipo` | `String` | Categoría o tipo de planta (ej. Flor, Suculenta).       |
| `altura` | `Double` | Altura máxima estimada en metros.                       |
| `foto` | `String` | Nombre del archivo de imagen asociado (ej. `rosa.jpg`). |



<span class="mi_h3">Repositorio</span>

El **repositorio** gestiona la lista mutable en memoria. Creamos el archivo `PlantaRepository.kt` dentro de la carpeta `src/main/kotlin/com/example/plantas/repository/` con el código siguiente:

```kotlin
package com.example.plantas.repository

import com.example.plantas.model.Planta
import org.springframework.stereotype.Repository

@Repository
class PlantaRepository {

    // La lista en memoria se traslada aquí y actúa como nuestra "Base de Datos" temporal
    private val plantas = mutableListOf(
        Planta(1, "Rosa", "Flor", 0.5, "rosa.jpg"),
        Planta(2, "Cactus", "Suculenta", 1.2, "cactus.jpg"),
        Planta(5, "Orquídea", "Flor", 0.3, "orquidea.jpg")
    )

    fun leerTodasPlantas(): MutableList<Planta> = plantas

    fun buscarPorID(id: Int): Planta? = plantas.find { it.id_planta == id }

    fun guardarPlanta(planta: Planta) {
        val index = plantas.indexOfFirst { it.id_planta == planta.id_planta }
        if (index != -1) {
            // Edición de planta existente
            plantas[index] = planta
        } else {
            // Creación de nueva planta (simulación de ID autoincremental)
            val nuevoId = (plantas.maxOfOrNull { it.id_planta } ?: 0) + 1
            plantas.add(planta.copy(id_planta = nuevoId))
        }
    }

    fun borrarPorId(id_planta: Int) {
        plantas.removeAll { it.id_planta == id_planta }
    }
}
```


**Explicación del código:**

`@Repository` Indica a Spring que esta clase se encarga del **acceso directo a los datos** (crear, leer, actualizar y borrar). Además, registra la clase en el contenedor de Spring para que pueda ser inyectada automáticamente donde se necesite.

| Elemento / Método       | Descripción                                                                                                                                   |
|:------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------|
| `private val plantas`   | Lista mutable (`mutableListOf`) que almacena las plantas en la memoria RAM del servidor, actuando temporalmente como nuestra base de datos.   |
| `leerTodasPlantas()`    | Recupera y devuelve la lista completa con todas las plantas almacenadas.                                                                      |
| `buscarPorID(id)`       | Busca en la lista y devuelve la planta que coincida con el ID proporcionado, o `null` si no encuentra ninguna.                                |
| `guardarPlanta(planta)`    | Comprueba si la planta ya existe buscando su ID. Si existe, la actualiza. Si no existe, calcula de forma automática un nuevo ID secuencial y la añade a la lista. |
| `borrarPorId(id_planta)` | Elimina de la lista (en memoria) la planta que coincida con el ID proporcionado       |


<span class="mi_h3">Servicio</span>

El **servicio** hace de intermediario entre el controlador y repositorio. Creamos el archivo `PlantaService.kt` dentro de la carpeta `src/main/kotlin/com/example/plantas/service/` con el código siguiente:

```kotlin
package com.example.plantas.service

import com.example.plantas.model.Planta
import com.example.plantas.repository.PlantaRepository
import org.springframework.stereotype.Service

@Service
class PlantaService(private val repository: PlantaRepository) {

    fun listar(): List<Planta> = repository.leerTodasPlantas()

    fun buscar(id: Int): Planta? = repository.buscarPorID(id)

    fun guardar(planta: Planta) = repository.guardarPlanta(planta)

    fun borrar(id_planta: Int) {
        repository.borrarPorId(id_planta)
    }
}
```

**Explicación del código:**

`@Service` Indica a Spring que esta clase contiene la **lógica de negocio** y las reglas de nuestra aplicación. Actúa como una capa intermedia de seguridad y control entre lo que pide el controlador y lo que hace el repositorio.

`PlantaService(private val repository...)` Inyección de dependencias por constructor. Spring busca automáticamente la clase anotada con `@Repository` y se la proporciona al servicio cuando este se crea, sin necesidad de que hagamos un `new` de forma manual.

| Método              | Descripción                                                                            |
|:--------------------|:---------------------------------------------------------------------------------------|
| `listar()`   | Solicita al repositorio la lista de todas las plantas y se la devuelve al controlador. |
| `buscar(id)`   | Solicita al repositorio buscar una planta concreta por su identificador.               |
| `guardar(planta)`   | Ordena al repositorio que guarde o actualice la planta correspondiente.                |
| `borrar(id_planta)` | Ordena al repositorio que borre la planta correspondiente.                 |



<span class="mi_h3">Controlador</span>

El **controlador** recibe las peticiones, llama al servicio y devuelve las vistas. Creamos el archivo `PlantaController.kt` dentro de la carpeta `src/main/kotlin/com/example/plantas/controller/` con el código siguiente:

```kotlin
package com.example.plantas.controller

import com.example.plantas.model.Planta
import com.example.plantas.service.PlantaService
import org.springframework.stereotype.Controller
import org.springframework.ui.Model
import org.springframework.web.bind.annotation.*

@Controller
class PlantaController(private val plantaService: PlantaService) {

    // 1. LISTAR
    @GetMapping("/plantas")
    fun listarPlantas(model: Model): String {
        model.addAttribute("plantas", plantaService.listar())
        return "plantas"
    }

    // 2. DETALLE
    @GetMapping("/planta/{id_planta}")
    fun verPlanta(@PathVariable id_planta: Int, model: Model): String {
        val planta = plantaService.buscar(id_planta) ?: return "errorPlanta"
        model.addAttribute("planta", planta)
        return "detallePlanta"
    }

    // 3. FORMULARIO NUEVA PLANTA (pasa un objeto vacío con ID 0)
    @GetMapping("/plantas/nueva")
    fun nuevaPlanta(model: Model): String {
        val plantaVacia = Planta(0, "", "", 0.0, "")
        model.addAttribute("planta", plantaVacia)
        model.addAttribute("titulo", "Nueva Planta")
        return "formPlanta"
    }

    // 4. FORMULARIO EDITAR PLANTA (pasa el objeto existente)
    @GetMapping("/plantas/editar/{id_planta}")
    fun editarPlanta(@PathVariable id_planta: Int, model: Model): String {
        val planta = plantaService.buscar(id_planta) ?: return "redirect:/plantas"
        model.addAttribute("planta", planta)
        model.addAttribute("titulo", "Editar Planta")
        return "formPlanta"
    }

    // 5. PROCESAR GUARDADO (Sirve tanto para crear como para editar)
    @PostMapping("/plantas/guardar")
    fun guardarPlanta(@ModelAttribute planta: Planta): String {
        plantaService.guardar(planta)
        return "redirect:/plantas"
    }

    // 6. PROCESAR BORRADO
    @GetMapping("/plantas/borrar/{id_planta}")
    fun borrarPlanta(@PathVariable id_planta: Int): String {
        plantaService.borrar(id_planta)
        return "redirect:/plantas"
    }
}
```

**Explicación del código:**

`@Controller` Indica a Spring que esta clase es un controlador que maneja peticiones web y devuelve vistas HTML (plantillas de Thymeleaf).

`@GetMapping` Atiende peticiones HTTP **GET** (lectura de datos) para mostrar páginas HTML.

| Función                                      | Descripción                                                                                                                            |
|:---------------------------------------------|:------------------------------------------------------------------------------------------------------------------|
| `@GetMapping("/plantas")`                    | Llama al servicio para obtener la lista de todas las plantas y las muestra en `plantas.html`.                    |
| `@GetMapping("/planta/{id_planta}")`        | Solicita al servicio una planta específica por su ID para mostrarla en `detallePlanta.html`. Si no existe, muestra `errorPlanta.html`. |
| `@GetMapping("/plantas/editar/{id_planta}")` | Recupera la planta a través del servicio y la carga en el formulario de edición `formPlanta.html`.                      |

`@PostMapping` Atiende peticiones HTTP **POST** (normalmente el envío de un formulario) para procesar datos.

| Función                            | Descripción                         |
|:-----------------------------------|:--------------------------------------|
| `@PostMapping("/plantas/guardar")` | Envía los datos modificados al **servicio** para que los actualice en el repositorio. Al terminar, redirige al listado de plantas con `redirect:/plantas`. Se utiliza `redirect` para evitar el reenvío duplicado de formularios si el usuario refresca la página. |

`Model` Interfaz de Spring utilizada para pasar datos desde el controlador hacia la vista HTML (Thymeleaf).

`@PathVariable` Anotación que se utiliza para extraer y leer parámetros directamente desde la ruta de la URL (en este caso, `{id_planta}`).


<span class="mi_sombreado">**EJ2 - PASO 3: Añadir las vistas con Thymeleaf**</span>

Para nuestra aplicación necesitamos cuatro vistas, una para la lista de plantas, otra para el detalle de una planta, una tercera para el formulario que sirve para añadir una planta nueva o para modificar la información de una ya existente y una última para avisar en caso de producirse un error. Por tanto tendremos cuatro archivos `html` todos ellos dentro de la carpeta `src/main/resources/templates/`. 


<span class="mi_h3">Lista de plantas</span>

El archivo que mostrará la lista de plantas será `plantas.html` y su código es el siguiente:

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <meta charset="UTF-8">
    <title>Catálogo de Plantas (en memoria)</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light">
<div class="container mt-5">
    <div class="d-flex justify-content-between align-items-center mb-4">
        <h1 class="text-success fw-bold">🌿 Catálogo de plantas en memoria</h1>
        <a href="/plantas/nueva" class="btn btn-success">Añadir nueva planta</a>
    </div>

    <div th:if="${plantas.size() > 0}" class="table-responsive">
        <table class="table table-striped table-hover align-middle shadow-sm bg-white rounded">
            <thead class="table-success">
            <tr>
                <th>ID</th>
                <th>Nombre</th>
                <th>Tipo</th>
                <th class="text-center">Acciones</th>
            </tr>
            </thead>
            <tbody>
            <tr th:each="planta : ${plantas}">
                <td th:text="${planta.id_planta}">1</td>
                <td th:text="${planta.nombre}">Rosa</td>
                <td th:text="${planta.tipo}">Flor</td>
                <td class="text-center">
                    <a th:href="@{/planta/{id}(id=${planta.id_planta})}" class="btn btn-info btn-sm">Detalles</a>
                    <a th:href="@{/plantas/editar/{id}(id=${planta.id_planta})}" class="btn btn-warning btn-sm">Editar</a>
                    <a th:href="@{/plantas/borrar/{id}(id=${planta.id_planta})}" class="btn btn-danger btn-sm"
                       onclick="return confirm('¿Estás seguro de borrar esta planta?')">Borrar</a>
                </td>
            </tr>
            </tbody>
        </table>
    </div>

    <div th:unless="${plantas.size() > 0}" class="alert alert-warning text-center shadow-sm">
        No se han encontrado plantas registradas en el sistema.
    </div>

    <div class="text-start mt-4">
        <a href="/" class="btn btn-outline-secondary">Volver al inicio</a>
    </div>
</div>
</body>
</html>
```


<span class="mi_h3">Detalle de una planta</span>

El archivo que mostrará el detalle de una planta será `detallePlanta.html` y su código es el siguiente:

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <meta charset="UTF-8">
    <title>Detalles de la planta</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light">
<div class="container mt-5" style="max-width: 500px;">
    <div class="card shadow-sm border-0 text-center">

        <img th:src="@{/fotos/{nombreImagen}(nombreImagen=${planta.foto})}"
             alt="Foto"
             class="img-fluid rounded mb-4"
             style="max-height: 250px;">

        <div class="card-body p-4">
            <h1 class="text-success fw-bold mb-3" th:text="${planta.nombre}">Nombre</h1>
            <p class="text-muted fs-5">
                <strong>Tipo:</strong> <span th:text="${planta.tipo}">Flor</span> <br>
                <strong>Altura:</strong> <span th:text="${planta.altura}">1.2</span> metros
            </p>
            <hr>
            <div class="d-flex justify-content-around mt-4">
                <a href="/plantas" class="btn btn-outline-secondary">Volver al listado</a>
                <a th:href="@{/plantas/editar/{id}(id=${planta.id_planta})}" class="btn btn-warning">Editar</a>
            </div>
        </div>
    </div>
</div>
</body>
</html>
```


<span class="mi_h3">Formulario nueva / modificación</span>

El archivo que mostrará el formulario para pedir los datos de una nueva planta o modificar la información de una existente será `formPlanta.html` y su código es el siguiente:

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <meta charset="UTF-8">
    <title th:text="${titulo}">Formulario</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light">
<div class="container mt-5" style="max-width: 600px;">
    <div class="card shadow-sm border-0">
        <div class="card-header bg-success text-white">
            <h3 class="mb-0" th:text="${titulo}">Formulario de planta</h3>
        </div>
        <div class="card-body p-4">
            <form th:action="@{/plantas/guardar}" th:object="${planta}" method="post">
                <!-- Campo oculto para el ID -->
                <input type="hidden" th:field="*{id_planta}">

                <div class="mb-3">
                    <label class="form-label fw-bold">Nombre:</label>
                    <input type="text" class="form-control" th:field="*{nombre}" required>
                </div>
                <div class="mb-3">
                    <label class="form-label fw-bold">Tipo:</label>
                    <input type="text" class="form-control" th:field="*{tipo}" required>
                </div>
                <div class="mb-3">
                    <label class="form-label fw-bold">Altura (m):</label>
                    <input type="number" step="0.1" class="form-control" th:field="*{altura}">
                </div>
                <div class="mb-3">
                    <label class="form-label fw-bold">Nombre foto (ej: rosa.jpg):</label>
                    <input type="text" class="form-control" th:field="*{foto}">
                </div>

                <div class="d-flex justify-content-between">
                    <a href="/plantas" class="btn btn-secondary">Cancelar</a>
                    <button type="submit" class="btn btn-success">Guardar planta</button>
                </div>
            </form>
        </div>
    </div>
</div>
</body>
</html>
```


<span class="mi_h3">Aviso en caso de error</span>

El archivo que mostrará el aviso en caso de error será `errorPlanta.html` y su código es el siguiente:

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <meta charset="UTF-8">
    <title>Planta no encontrada</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
</head>

<body>

<div class="container mt-5">
    <h1>Error</h1>

    <p>La planta que estás buscando no existe.</p>

    <a th:href="@{/plantas}">Volver a la lista de plantas</a>
</div>
</body>
</html>
```



**Explicación de las vistas Thymeleaf**

Condicionales:

* th:if muestra un mensaje si hay plantas registradas.

* th:unless muestra un mensaje alternativo si no hay plantas.

Iteración sobre la colección:

* th:each="planta : ${plantas}" recorre la lista de plantas (plantas) y crea un bloque de código html (en este caso el que hay dentro de la etiqueta `<p>`) para cada planta.

Mostrar datos dinámicos:

* th:text="${planta.nombre}" muestra el nombre de la planta.

* th:text="'Tipo: ' + ${planta.tipo}" concatena el texto "Tipo: " con el tipo de la planta.

* th:text="'Altura: ' + ${planta.altura} + ' metros'" muestra la altura de la planta en metros.

Enlaces dinámicos:

* th:href="@{/planta/{id_planta}(id_planta=${planta.id_planta})}" genera un enlace a la página de detalles de la planta usando el id_planta de la planta.

Imágenes dinámicas:

* th:src="@{/fotos/{nombreImagen}(nombreImagen=${planta.foto})}" carga foto de la planta.


Formulario:

* th:action="@{/plantas/guardar}" indica la URL a la que se enviarán los datos del formulario cuando se haga submit.

* th:object="${planta}" asocia un objeto del modelo de Spring (Model) con el formulario. En este caso `${planta}` hace referencia a la planta que se pasó al modelo desde el controlador: `model.addAttribute("planta", planta)`. Esto permite usar atributos de planta en los campos del formulario.




<span class="mi_sombreado">**EJ2 - PASO 4: Añadir las fotos de las plantas**</span>

Para poder mostrar las fotos de nuestras plantas en la vista de detalle, hemos guardado las fotos en una carpeta llamada `fotos` dentro de `src/main/resources/static/`.



<span class="mi_sombreado">**EJ2 - PASO 5: Añadir la página de inicio**</span>

Además, si queremos que nuestra aplicación responda a [http://localhost:8080](http://localhost:8080) necesitamos un archivo llamado `index.html` dentro de la carpeta `src/main/resources/static/`. Por ejemplo, con el siguiente contenido:


```html
<!DOCTYPE HTML>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bienvenido - Botánica</title>
    <!-- Importación de Bootstrap mediante CDN -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
    <style>
        /* Un pequeño toque de personalización para el tema botánico */
        .btn-success-botanic {
            background-color: #2e7d32;
            border-color: #1b5e20;
            color: white;
            font-weight: bold;
            transition: all 0.3s ease;
        }
        .btn-success-botanic:hover {
            background-color: #1b5e20;
            border-color: #0d3c11;
            color: white;
            transform: translateY(-2px);
        }
    </style>
</head>
<body class="bg-light d-flex align-items-center justify-content-center" style="min-height: 100vh;">

<div class="container text-center py-5">
    <div class="row justify-content-center">
        <div class="col-md-8 col-lg-6">

            <!-- Icono representativo -->
            <div class="display-1 text-success mb-4">🌿</div>

            <!-- Título del Portal -->
            <h1 class="fw-bold mb-3">Botánica</h1>

            <p class="fs-5 text-muted mb-5">
                Bienvenido a la aplicación de gestión del vivero. Explora nuestro catálogo de plantas, consulta fichas técnicas, añade nuevas especies o edita los registros de forma cómoda.
            </p>

            <!-- Botón de acceso que redirige al controlador de Thymeleaf -->
            <div class="d-grid gap-2 col-8 mx-auto">
                <a href="/plantas" class="btn btn-success-botanic btn-lg shadow-sm py-3">
                    Entrar al Catálogo
                </a>
            </div>

        </div>
    </div>
</div>

<!-- Script de Bootstrap -->
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```




A continuación se muestran las pantallas de la aplicación:

- Pantalla de bienvenida 

<img class="con_borde" src="img/RA6/ej2-3.jpg" alt="ej2-3">

- Listado de plantas

<img class="con_borde" src="img/RA6/ej2-4.jpg" alt="ej2-4">

- Formulario para añadir una planta nueva

<img class="con_borde" src="img/RA6/ej2-5.jpg" alt="ej2-5">

- Detalles de una planta existente

<img class="con_borde" src="img/RA6/ej2-6.jpg" alt="ej2-6">

- Formulario para modificar la información de una planta existente

<img class="con_borde" src="img/RA6/ej2-7.jpg" alt="ej2-7">

- Mensaje de confirmación de borrado de una planta

<img class="con_borde" src="img/RA6/ej2-8.jpg" alt="ej2-8">



!!! success "Prueba y analiza el ejemplo"
    Prueba el código del ejemplo y verifica que el comportamiento es correcto.



!!! example "Autoevaluación"

    **Pregunta 9: En nuestro `PlantaRepository.kt` declaramos la variable `private val plantas = mutableListOf(...)` en memoria. ¿Cuál será el ciclo de vida de los datos almacenados (plantas añadidas, editadas o borradas) utilizando este enfoque?**

    A) Los datos permanecerán activos únicamente mientras la aplicación web esté ejecutándose. Si reiniciamos el servidor en IntelliJ, todos los cambios se perderán y la lista volverá a su estado inicial.
    
    B) Spring Boot guarda de manera automática la lista mutable en una base de datos relacional oculta en el disco duro, de modo que los cambios se conservan permanentemente entre reinicios.
    
    C) Los datos se perderán de forma inmediata cada vez que el usuario cierre la pestaña activa de su navegador web, pero se mantendrán intactos si detenemos y arrancamos de nuevo el servidor en IntelliJ.
    
    D) Kotlin almacena los objetos de tipo `Planta` en la memoria caché global de la JVM para siempre, por lo que los datos persistirán indefinidamente de forma nativa sin necesidad de recurrir a archivos o bases de datos externas.

    ??? quote "Solución"
    
        ✅ A) El repositorio almacena la lista mutable en la memoria RAM (volátil) del ordenador donde corre el servidor. Al detener el proceso de ejecución, esa memoria se libera. Al arrancar de nuevo la aplicación, la variable se inicializa desde cero con los tres registros declarados de forma predeterminada en el código.
        
        ❌ B) Spring Boot no asume decisiones de persistencia física de forma automática a menos que configuremos un motor de base de datos o almacenamiento en ficheros de manera explícita en nuestro proyecto. La lista mutable del repositorio reside exclusivamente en memoria.
        
        ❌ C) El ciclo de vida de la memoria RAM del servidor de Spring es independiente al navegador del cliente. Cerrar el navegador no borra los datos en memoria del servidor; solo se pierden si el proceso de IntelliJ se apaga o se detiene.
        
        ❌ D) Aunque la JVM gestiona los objetos en memoria mediante su recolector de basura, no existe ningún mecanismo de persistencia nativa e inmutable en Kotlin para las variables locales una vez finaliza el hilo de ejecución de la aplicación.



    **Pregunta 10: La clase `PlantaService` declara en su constructor la variable `private val repository: PlantaRepository`. ¿Cómo recibe el servicio la instancia de este repositorio para poder hacer uso de sus métodos?**

    A) Kotlin genera de forma implícita un bloque de inicialización `init` donde hace una llamada directa al constructor `PlantaRepository()` para crear la instancia que necesita el servicio.
    
    B) Spring Boot detecta que la clase `PlantaRepository` tiene la anotación `@Repository` y se encarga de inyectar automáticamente la instancia creada en el constructor del servicio al inicializar la aplicación.
    
    C) El servidor web Tomcat busca archivos con el nombre `PlantaRepository` en el disco duro de la máquina y carga sus métodos dinámicamente utilizando reflexión avanzada de Java.
    
    D) Es necesario que el controlador instancie de forma explícita ambas clases en su código y las vincule llamando manualmente a un método de asignación o de tipo *setter*.

    ??? quote "Solución"
    
        ❌ A) Aunque Kotlin genera automáticamente el mapeo del constructor primario, no realiza ninguna creación de objetos de clases externas por su cuenta si no se lo ordenamos. Es el framework de Spring el encargado de gestionar las instancias.
        
        ✅ B) Este comportamiento es el núcleo de la Inyección de Dependencias (DI) de Spring. Al marcar la clase con `@Repository`, se registra como un componente (*bean*) administrado por el contenedor del framework. Al iniciar, Spring busca el constructor de `PlantaService` y, al comprobar que requiere un `PlantaRepository`, le asocia e inyecta de manera transparente la instancia que ya tiene gestionada.
        
        ❌ C) El servidor Tomcat se encarga exclusivamente de resolver las conexiones de red HTTP y hospedar la aplicación, pero es totalmente ajeno a las dependencias internas de las clases de Kotlin o Spring.
        
        ❌ D) Uno de los propósitos principales de utilizar Spring Boot es evitar que tengamos que instanciar manualmente las dependencias en cascada (usando `new` o constructores manuales), logrando un diseño de bajo acoplamiento entre capas.



    **Pregunta 11: En el controlador, el método `guardarPlanta` procesa el formulario mediante `@PostMapping` y devuelve la cadena `"redirect:/plantas"`. ¿Cuál es la razón técnica de realizar una redirección tras guardar datos en lugar de cargar la vista del listado directamente?**

    A) Thymeleaf no admite el procesamiento de formularios de tipo POST si no se le redirige obligatoriamente a una página estática del directorio `static/`.
    
    B) Se utiliza para forzar al sistema de persistencia en memoria a realizar un vaciado preventivo de la memoria RAM de la JVM antes de que el usuario vuelva a listar los elementos.
    
    C) La redirección es un paso obligatorio en Spring MVC para evitar que el navegador web lance un error interno de protocolo HTTP 500 al recibir peticiones que no sean GET.
    
    D) Aplica el patrón de desarrollo "Post-Redirect-Get" (PRG) para evitar que, si el usuario refresca la página (F5) en su navegador, se vuelva a enviar el formulario de forma accidental y se duplique la acción de guardado en la aplicación.

    ??? quote "Solución"
    
        ❌ A) Thymeleaf puede procesar cualquier tipo de redirección o plantilla dinámica de forma exitosa. Las páginas de la carpeta `static/` son estáticas y no procesan datos de servidor, por lo que redirigir allí rompería el flujo dinámico de la web.
        
        ❌ B) El almacenamiento en memoria de la lista mutable se gestiona de forma directa en Kotlin y no guarda relación con la lógica de redirecciones de las cabeceras HTTP que gestiona el navegador del usuario.
        
        ❌ C) Spring MVC permite responder a una petición POST cargando un HTML directamente sin necesidad de redirigir. No se produce ningún error de protocolo, pero se introduce una mala experiencia de usuario y fallos potenciales en el estado de los datos.
        
        ✅ D) El patrón PRG es una buena práctica del desarrollo web clásico. Si tras un envío de formulario (POST) el servidor responde cargando el HTML del listado de forma directa, la URL activa del navegador del usuario seguirá siendo la del formulario de envío. Si el usuario pulsa F5 para recargar la página, el navegador repetirá la petición POST, provocando que los datos se guarden dos veces (creando una planta duplicada). Al responder con una redirección a una petición GET (`redirect:/plantas`), la barra de direcciones cambia y el refresco de pantalla es totalmente seguro.



    **Pregunta 12: En la ruta `@GetMapping("/planta/{id_planta}")`, ¿cuál es la función de la anotación `@PathVariable` en el parámetro `id_planta: Int` de la función de nuestro controlador?**

    A) Extrae el valor numérico escrito directamente en ese segmento dinámico de la URL de la petición para poder buscar la planta correspondiente a través del servicio.
    
    B) Lee un parámetro oculto en el cuerpo de la petición que ha sido transmitido mediante el envío de un formulario de tipo POST.
    
    C) Declara una variable local temporal dentro del motor de Thymeleaf para poder marcar visualmente la fila de la tabla seleccionada por el usuario.
    
    D) Indica a Spring Boot que el parámetro de la ruta es opcional y que, en caso de que no se especifique, debe cargarse por defecto un valor de tipo nulo.

    ??? quote "Solución"
    
        ✅ A) La anotación `@PathVariable` asocia una variable dinámica delimitada por llaves en la ruta de red (en este caso, `{id_planta}`) con un parámetro de la función de Kotlin. Si un usuario accede a `/planta/2`, Spring Boot extrae el carácter `"2"`, realiza la conversión de tipo a un valor entero (`Int`) y se lo proporciona al método para que podamos buscar la planta con id 2 en el listado.
        
        ❌ B) Para leer parámetros del cuerpo de una petición enviados por un formulario se utilizan anotaciones de tipo `@ModelAttribute` o `@RequestParam`, ya que esos datos viajan estructurados en la petición HTTP y no expuestos en la dirección URL.
        
        ❌ C) La anotación `@PathVariable` pertenece de forma exclusiva al controlador del lado de servidor de Spring Boot, no teniendo ninguna validez ni funcionalidad dentro del código HTML de la vista del cliente.
        
        ❌ D) Los parámetros de ruta marcados como `@PathVariable` son requeridos de forma estricta por el enrutador de Spring Boot para que la petición coincida con el controlador. Si se omite el parámetro en la URL, el servidor responderá con una pantalla de error 404 (recurso no encontrado).



    **Pregunta 13: En el archivo `formPlanta.html`, la etiqueta de formulario declara `th:object="${planta}"` y las etiquetas de entrada usan la sintaxis `th:field="*{nombre}"`. ¿Qué función realiza el símbolo de asterisco (`*`) en la expresión del campo?**

    A) Indica a Thymeleaf que la variable pertenece a una tabla relacional mapeada en una base de datos externa de persistencia permanente.
    
    B) Actúa como una expresión de selección atajo ("selection expression") para evaluar la propiedad de forma relativa con respecto al objeto vinculado al formulario en `th:object`.
    
    C) Sirve para indicarle al navegador que el campo del formulario es de carácter obligatorio y debe validarse antes de realizar el envío de los datos.
    
    D) Es un operador comodín que realiza una búsqueda recursiva para localizar propiedades con ese nombre en cualquier clase del modelo del proyecto.

    ??? quote "Solución"
    
        ❌ A) Thymeleaf es un motor de renderizado de vistas y desconoce por completo la existencia de tablas relacionales o de bases de datos. El asterisco es una sintaxis de enlace de datos orientada exclusivamente a la visualización de datos en el cliente.
        
        ✅ B) En las plantillas de Thymeleaf, la expresión con asterisco (`*{...}`) se utiliza para evaluar propiedades con respecto a un objeto previamente seleccionado (el objeto declarado en la etiqueta superior mediante `th:object="${planta}"`). Escribir `th:field="*{nombre}"` es una forma simplificada y limpia de escribir `th:field="${planta.nombre}"`, lo cual ahorra código y previene errores al manejar formularios con muchos campos.
        
        ❌ C) La validación y obligatoriedad de los campos de entrada de un formulario en HTML se configura mediante el atributo estándar `required` de las etiquetas de entrada de HTML5, no afectando el uso de un asterisco en Thymeleaf a esta validación.
        
        ❌ D) Thymeleaf requiere que las propiedades existan de forma explícita dentro del objeto vinculado. No realiza búsquedas con comodines ni asocia variables de forma ambigua por motivos de seguridad y tipado.




    **Pregunta 14: En el formulario de la plantilla `formPlanta.html`, incluimos el campo oculto `<input type="hidden" th:field="*{id_planta}">`. ¿Qué comportamiento se produciría al intentar guardar los cambios de una planta existente si eliminásemos este campo del formulario?**

    A) Los datos de la planta se guardarían correctamente en el listado pero el sistema los archivaría en un fichero temporal en disco de forma automática.
    
    B) Se producirá un error de compilación inmediato en la plantilla de Thymeleaf porque el formulario exige que todas las variables del modelo estén visibles en pantalla.
    
    C) El navegador web bloquearía la petición por motivos de seguridad al detectar un desajuste de propiedades entre las etiquetas HTML y el modelo de Kotlin.
    
    D) El repositorio interpretaría el envío como la inserción de una planta totalmente nueva (al recibir un ID cero o nulo) y crearía un registro duplicado en lugar de actualizar el existente.

    ??? quote "Solución"
    
        ❌ A) El repositorio no realiza archivados automáticos en ficheros temporales si se le omite el identificador de los objetos en la petición de guardado.
        
        ❌ B) Thymeleaf no restringe la visibilidad de los atributos de un objeto en pantalla. Podemos omitir la representación visual de tantas propiedades como queramos en la plantilla sin que el compilador del motor proteste por ello.
        
        ❌ C) Los navegadores web procesan los formularios de forma estándar sin auditar de manera inteligente el tipado o consistencia lógica de las clases de Kotlin del servidor.
        
        ✅ D) El ID de la planta es la clave para diferenciar una operación de creación de una de actualización. Al editar una planta, necesitamos que viaje su ID original de forma transparente. Como es un campo de tipo `hidden`, el usuario no lo ve en la pantalla, pero viaja incrustado en los datos de la petición POST. Al omitir este campo, el objeto llega al controlador con su identificador por defecto (cero), lo que provoca que el método `guardarPlanta` del repositorio asuma que es una planta nueva, asignándole un nuevo ID secuencial y duplicándola en el listado en lugar de modificar la existente.



    **Pregunta 15: En la plantilla HTML `plantas.html`, utilizamos la línea `<tr th:each="planta : ${plantas}">`. ¿Qué representa exactamente la variable de contexto `${plantas}` (con el símbolo `$`) y de dónde procede su información?**

    A) Es una variable local declarada directamente en la propia plantilla HTML mediante una función de Javascript que inicia el bucle sobre la tabla de la página.
    
    B) Es una ruta de red física que apunta al archivo `Planta.kt` del modelo para indicar a Thymeleaf qué tipo de objeto debe instanciar en cada fila.
    
    C) Es el atributo que el controlador añadió previamente al modelo mediante la instrucción `model.addAttribute("plantas", ...)` antes de llamar y devolver la vista.
    
    D) Es una palabra clave reservada de Thymeleaf que hace referencia automática a cualquier estructura de tipo lista que se encuentre declarada dentro del repositorio.

    ??? quote "Solución"
    
        ❌ A) Thymeleaf es un motor de plantillas de servidor. La expresión `${plantas}` se resuelve e interpreta en el servidor de Spring Boot antes de enviar el archivo al navegador, por lo que no es una variable del lado del cliente ni de Javascript.
        
        ❌ B) La expresión `${}` no hace referencia a rutas físicas de archivos de Kotlin ni a imports de clases, sino a variables de datos que han sido depositadas explícitamente en el mapa de contexto de la vista.
        
        ✅ C) La interfaz `Model` de Spring actúa como una caja de transporte de información. Cuando el método de nuestro controlador ejecuta `model.addAttribute("plantas", plantaService.listarPlantas())`, guarda la lista de objetos bajo la clave de texto `"plantas"`. Thymeleaf recupera esa variable mediante su lenguaje de expresiones para poder pintar las filas de la tabla dinámicamente.
        
        ❌ D) Thymeleaf no tiene conexión directa con la capa de datos (Repository). No puede leer variables de Kotlin que no hayan sido transferidas de forma voluntaria a la capa de presentación mediante el objeto `Model` del controlador.



    **Pregunta 16: En nuestro diseño arquitectónico por capas, el controlador llama de forma indirecta al repositorio a través de la capa `PlantaService`. Si en este ejemplo el servicio se limita a delegar las funciones directamente al repositorio, ¿por qué es una buena práctica de diseño mantener esta capa intermedia?**

    A) Porque es una restricción técnica obligatoria de la JVM de Java para poder compilar de forma segura proyectos basados en Spring MVC.
    
    B) Porque de este modo se permite que el controlador se conecte con los archivos físicos del disco duro sin tener que pasar por las clases del modelo.
    
    C) Porque desacopla el controlador del acceso directo a los datos, permitiendo añadir en el futuro reglas de negocio (validaciones, seguridad o transacciones) sin tener que alterar el controlador ni las vistas.
    
    D) Porque mejora drásticamente el rendimiento de lectura del servidor al almacenar en segundo plano las peticiones de listados en una cola de la base de datos.

    ??? quote "Solución"
    
        ❌ A) No existe ninguna limitación en Java o Kotlin que impida a un controlador llamar directamente a un repositorio si se desea hacer. La separación en capas es una decisión de arquitectura de diseño de software voluntaria para crear sistemas limpios.
        
        ❌ B) La capa de servicio es de lógica de negocio y no tiene relación directa con el sistema de archivos del sistema operativo. De hecho, el acceso físico a los datos sigue siendo responsabilidad del repositorio.
        
        ✅ C) La capa de servicio (Service) es la propietaria legítima de las reglas de negocio de nuestra aplicación. Mantener esta capa intermedia, incluso en fases iniciales donde solo delega funciones de forma directa, nos garantiza una arquitectura limpia y escalable. Si en el futuro decidimos que no se permiten plantas con alturas negativas o que solo los usuarios administradores pueden borrar registros, implementaremos esa lógica en el servicio de forma centralizada sin tocar el controlador ni alterar la interfaz web.
        
        ❌ D) La capa de servicio no gestiona cachés de red ni colas de mensajes del servidor web por sí misma. El rendimiento del servidor Tomcat se mantiene idéntico independientemente del número de capas lógicas definidas en el backend.




Llegados a este punto, tenemos una aplicación web con un CRUD completamente operativo. Pero, almacenar la información directamente en la memoria RAM, no es una solución para la mayoría de aplicaciones que requieren persistencia de datos. Por tanto el siguiente paso sería modificar la aplicación para guardar la información de las plantas en un fichero CSV.

En una aplicación mal diseñada, habría que modificar el controlador, las vistas HTML y las rutas de red para adaptarlas a la lectura de archivos. Pero en nuestra aplicación:

1.  El **Controlador** (`PlantaController`) solo sabe que le pide datos a la capa de **Servicio**.
2.  La capa de **Servicio** (`PlantaService`) solo sabe que solicita guardar o listar plantas a la capa de **Repositorio**.

Esto significa que si sustituimos la información en memoria por un archivo físico:

-   **¡No tendremos que modificar ni una sola línea de código en nuestro Controlador!**
-   **¡No tendremos que tocar ninguna de nuestras plantillas HTML de Thymeleaf!**

Toda nuestra interfaz de usuario y nuestras rutas de red seguirán funcionando exactamente igual. Solo necesitaremos programar una nueva versión de nuestro **Repositorio** que lea y escriba en disco.


!!! warning "Reto 1: CRUD con Spring MVC y Thymeleaf sobre un CSV"

    Sigue las instrucciones de la profesora. 




## 4. Spring JDBC

Hasta ahora hemos trabajado con datos en memoria y con ficheros CSV. En las aplicaciones reales, la información suele almacenarse en **Sistemas de Gestión de Bases de Datos Relacionales (SGBD)** como **MySQL**.

En este apartado seguiremos trabajando con la **arquitectura en capas** que ya aprendimos: el Controlador y las Vistas siguen funcionando exactamente igual, solo cambia cómo el repositorio gestiona los datos.

Utilizaremos **Spring JDBC** para realizar consultas **SQL** (`SELECT`, `INSERT`, `UPDATE`, `DELETE`) sobre nuestra base de datos junto con la herramienta **`JdbcClient`** para automatizar las tareas que con **JDBC clásico** realizabamos manualmente (abrir la conexión con `DriverManager.getConnection(...)`, preparar la consulta con `?` posicionales (`PreparedStatement`), recorrer el `ResultSet` extrayendo cada columna una a una por tipo y nombre, y cerrar los recursos al terminar)

Con **`JdbcClient` (Spring JDBC)** la lógica por debajo sigue siendo exactamente la misma (SQL real sobre MySQL), pero Spring Boot automatiza la parte repetitiva:

| Tarea | JDBC clásico (manual) | Spring JDBC (`JdbcClient`) |
| :--- | :--- | :--- |
| **Conexión** | `DriverManager.getConnection(...)` y `close()` en cada método | *Pool* de conexiones gestionado desde `application.properties` |
| **Parámetros** | Signos `?` por posición (`ps.setInt(1, id)`) | Parámetros nombrados (`.param("id", id)`) |
| **Mapeo a objeto** | Leer el `ResultSet` campo por campo (`rs.getString(...)`) | Automático con `.query(Planta::class.java)` |

Por ejemplo, una búsqueda por ID pasa de necesitar un bloque largo de conexión, `PreparedStatement` y `ResultSet` manual a estas pocas líneas:

```kotlin
// Con JDBC clásico (resumen de la lógica manual)
DriverManager.getConnection(url, user, pass).use { conn ->
    val ps = conn.prepareStatement("SELECT * FROM plantas WHERE id_planta = ?")
    ps.setInt(1, id)
    val rs = ps.executeQuery()
    if (rs.next()) {
        Planta(
            rs.getInt("id_planta"),
            rs.getString("nombre_comun"),
            rs.getString("nombre_cientifico"),
            rs.getInt("stock"),
            rs.getDouble("precio"),
            rs.getString("foto")
        )
    } else null
}

// Con Spring JDBC (JdbcClient)
val sql = "SELECT id_planta, nombre_comun, nombre_cientifico, stock, precio, foto FROM plantas WHERE id_planta = :id"
jdbcClient.sql(sql)
    .param("id", id)
    .query(Planta::class.java)
    .optional()
    .orElse(null)
```

<span class="mis_ejemplos">Ejemplo 3: Aplicación utilizando Spring MVC, Thymeleaf y Spring JDBC</span>

A continuación se describen los pasos para crear una aplicación que accede a la base de datos **florabotanica** que tenemos en nuestro servidor MySQL dockerizado.

Para este ejemplo hemos ampliado la tabla `plantas` con un nuevo campo para almacenar la foto de la planta. Su estructura con algunos registros de ejemplo queda así:

| id_planta  | nombre_comun | nombre_cientifico       | stock | precio | foto |
|:-----------|:-------------|:------------------------|:-------|:-------| :-------|
| 1          | Aloe    | Aloe vera | 30    | 2.5   | aloe.jpg   |
| 2          | Pino      | Pinus sylvestris  | 50    | 20.5   | pino.jpg   |



<span class="mi_sombreado">**EJ3 - PASO 1: Crear el proyecto**</span>

Accedemos a Spring Initializr desde la url [https://start.spring.io/](https://start.spring.io/), indicamos el nombre de la aplicación `plantasSQL` y añadimos las dependencias siguientes:

- JDBC API
- MySQL Driver

<img class="con_borde" src="img/RA6/ej3-1.jpg" alt="ej3-1">


<span class="mi_sombreado">**EJ3 - PASO 2: Añadir configuración de conexión a nuestra BD**</span>

Añadimos las siguientes líneas al archivo `application.properties` sustituyendo `BD` por el nombre de nuestra base de datos, `user` por el nombre de usuario y `pass` por la contraseña (los que creamos al montar el servidor y crear la base de datos):


```properties
# ============================================
# CONEXIÓN A MYSQL (DataSource)
# ============================================
spring.datasource.url=jdbc:mysql://localhost:3306/BD?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC
spring.datasource.username=user
spring.datasource.password=pass
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
```

<span class="mi_sombreado">**EJ3 - PASO 3: Añadir modelo, repositorio, servicio y controlador**</span>

<span class="mi_h3">Modelo</span>

El **modelo** representa los datos de la aplicación. Creamos el archivo `Planta.kt` dentro de la carpeta `src/main/kotlin/com/example/plantasSQL/model/` con el código siguiente:

```kotlin
package com.example.plantasSQL.model

data class Planta(
    var id_planta: Int,
    var nombre_comun: String,
    var nombre_cientifico: String,
    var stock: Int,
    var precio: Double,
    var foto: String? = null  //para aceptar nulos
)
```

<span class="mi_h3">Repositorio</span>

Nuestro repositorio ha de interactuar directamente con MySQL. Creamos el archivo `PlantaRepository.kt` dentro de la carpeta `src/main/kotlin/com/example/plantasSQL/repository/` con el código siguiente:


```kotlin
package com.example.plantasSQL.repository

import com.example.plantasSQL.model.Planta
import org.springframework.jdbc.core.simple.JdbcClient
import org.springframework.stereotype.Repository

@Repository
class PlantaRepository(private val jdbcClient: JdbcClient) {

    // 1. SELECT: Obtener todas las plantas
    fun leerPlantas(): MutableList<Planta?> {
        val sql = "SELECT id_planta, nombre_comun, nombre_cientifico, stock, precio, foto FROM plantas"
        return jdbcClient.sql(sql)
            .query(Planta::class.java)
            .list().toMutableList()
    }

    // 2. SELECT: Buscar por ID utilizando parámetros con nombre (:id)
    fun buscarPorID(id: Int): Planta? {
        val sql = "SELECT id_planta,  nombre_comun, nombre_cientifico, stock, precio, foto FROM plantas WHERE id_planta = :id"
        return jdbcClient.sql(sql)
            .param("id", id)
            .query(Planta::class.java)
            .optional()
            .orElse(null)
    }

    // 3. INSERT: Crear una nueva planta
    fun crear(planta: Planta): Int {
        val sql = """
            INSERT INTO plantas (nombre_comun, nombre_cientifico, stock, precio, foto) 
            VALUES (:nombre_comun, :nombre_cientifico, :stock, :precio, :foto)
        """
        return jdbcClient.sql(sql)
            .param("nombre_comun", planta.nombre_comun)
            .param("nombre_cientifico", planta.nombre_cientifico)
            .param("stock", planta.stock)
            .param("precio", planta.precio)
            .param("foto", planta.foto)
            .update() // Devuelve el número de filas afectadas
    }

    // 4. UPDATE: Modificar una planta existente
    fun actualizar(planta: Planta): Int {
        val sql = """
            UPDATE plantas 
            SET nombre_comun = :nombre_comun, nombre_cientifico = :nombre_cientifico, stock = :stock, precio = :precio, foto = :foto 
            WHERE id_planta = :id
        """
        return jdbcClient.sql(sql)
            .param("nombre_comun", planta.nombre_comun)
            .param("nombre_cientifico", planta.nombre_cientifico)
            .param("stock", planta.stock)
            .param("precio", planta.precio)
            .param("foto", planta.foto)
            .param("id", planta.id_planta)
            .update()
    }

    // 5. DELETE: Borrar por ID
    fun borrarPorId(id: Int): Int {
        val sql = "DELETE FROM plantas WHERE id_planta = :id"
        return jdbcClient.sql(sql)
            .param("id", id)
            .update()
    }
}
```

> **Recuerda** Jamás concatenes variables en la sentencia SQL (`"WHERE id = " + id`). Siempre utiliza parámetros nombrados (`:id`) para evitar ataques de **Inyección SQL (SQL Injection)**.




<span class="mi_h3">Servicio</span>

El servicio usa el `PlantaRepository` para crear (INSERT) o actualizar (UPDATE) dependiendo de si el ID es 0 o ya tiene un valor asignado. Creamos el archivo `PlantaService.kt` dentro de la carpeta `src/main/kotlin/com/example/plantasSQL/service/` con el código siguiente:


```kotlin
package com.example.plantasSQL.service

import com.example.plantasSQL.model.Planta
import com.example.plantasSQL.repository.PlantaRepository
import org.springframework.stereotype.Service

@Service
class PlantaService(private val repository: PlantaRepository) {

    fun listar(): MutableList<Planta?> = repository.leerPlantas()

    fun buscar(id: Int): Planta? = repository.buscarPorID(id)

    fun guardar(planta: Planta) {
        if (planta.id_planta == 0) {
            repository.crear(planta)
        } else {
            repository.actualizar(planta)
        }
    }

    fun borrar(id: Int) { repository.borrarPorId(id) }
}
```


<span class="mi_h3">Controlador</span>

El contenido del archivo `src/main/kotlin/com/example/plantasSQL/controller/PlantaController.kt` es el siguiente:


```kotlin
package com.example.plantasSQL.controller

import com.example.plantasSQL.model.Planta
import com.example.plantasSQL.service.PlantaService
import org.springframework.stereotype.Controller
import org.springframework.ui.Model
import org.springframework.web.bind.annotation.*

@Controller
class PlantaController(private val plantaService: PlantaService) {

    // 1. LISTAR
    @GetMapping("/plantas")
    fun listarPlantas(model: Model): String {
        model.addAttribute("plantas", plantaService.listar())
        return "plantas"
    }

    // 2. DETALLE
    @GetMapping("/planta/{id_planta}")
    fun verPlanta(@PathVariable id_planta: Int, model: Model): String {
        val planta = plantaService.buscar(id_planta) ?: return "errorPlanta"
        model.addAttribute("planta", planta)
        return "detallePlanta"
    }

    // 3. FORMULARIO NUEVA PLANTA (pasa un objeto vacío con ID 0)
    @GetMapping("/plantas/nueva")
    fun nuevaPlanta(model: Model): String {
        val plantaVacia = Planta(0, "", "",0, 0.0, "")
        model.addAttribute("planta", plantaVacia)
        model.addAttribute("titulo", "Nueva Planta")
        return "formPlanta"
    }

    // 4. FORMULARIO EDITAR PLANTA (pasa el objeto existente)
    @GetMapping("/plantas/editar/{id_planta}")
    fun editarPlanta(@PathVariable id_planta: Int, model: Model): String {
        val planta = plantaService.buscar(id_planta) ?: return "redirect:/plantas"
        model.addAttribute("planta", planta)
        model.addAttribute("titulo", "Editar Planta")
        return "formPlanta"
    }

    // 5. PROCESAR GUARDADO (Sirve tanto para crear como para editar)
    @PostMapping("/plantas/guardar")
    fun guardarPlanta(@ModelAttribute planta: Planta): String {
        plantaService.guardar(planta)
        return "redirect:/plantas"
    }

    // 6. PROCESAR BORRADO
    @GetMapping("/plantas/borrar/{id_planta}")
    fun borrarPlanta(@PathVariable id_planta: Int): String {
        plantaService.borrar(id_planta)
        return "redirect:/plantas"
    }
}
```


<span class="mi_sombreado">**EJ3 - PASO 4: Añadir las vistas con Thymeleaf**</span>

<span class="mi_h3">Lista de plantas</span>


El archivo que mostrará la lista de plantas será `plantas.html` y su código es el siguiente:

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <meta charset="UTF-8">
    <title>Catálogo de plantas MySQL</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light">
<div class="container mt-5">
    <div class="d-flex justify-content-between align-items-center mb-4">
        <h1 class="text-success fw-bold">Catálogo de plantas MySQL</h1>
        <a href="/plantas/nueva" class="btn btn-success">Agregar nueva planta</a>
    </div>

    <div th:if="${plantas.size() > 0}" class="table-responsive">
        <table class="table table-striped table-hover align-middle shadow-sm bg-white rounded">
            <thead class="table-success">
            <tr>
                <th>ID</th>
                <th>Nombre común</th>
                <th>Nombre científico</th>
                <th class="text-center">Acciones</th>
            </tr>
            </thead>
            <tbody>
            <tr th:each="planta : ${plantas}">
                <td th:text="${planta.id_planta}">1</td>
                <td th:text="${planta.nombre_comun}">Rosa</td>
                <td th:text="${planta.nombre_cientifico}">Rosae</td>
                <td class="text-center">
                    <a th:href="@{/planta/{id}(id=${planta.id_planta})}" class="btn btn-info btn-sm">Detalles</a>
                    <a th:href="@{/plantas/editar/{id}(id=${planta.id_planta})}" class="btn btn-warning btn-sm">Editar</a>
                    <a th:href="@{/plantas/borrar/{id}(id=${planta.id_planta})}" class="btn btn-danger btn-sm"
                       onclick="return confirm('¿Estás seguro de borrar esta planta?')">Borrar</a>
                </td>
            </tr>
            </tbody>
        </table>
    </div>

    <div th:unless="${plantas.size() > 0}" class="alert alert-warning text-center shadow-sm">
        No se han encontrado plantas registradas en el sistema.
    </div>

    <div class="text-start mt-4">
        <a href="/" class="btn btn-outline-secondary">Volver al inicio</a>
    </div>
</div>
</body>
</html>
```


<span class="mi_h3">Detalle de una planta</span>

El archivo que mostrará el detalle de una planta será `detallePlanta.html` y su código es el siguiente:

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <meta charset="UTF-8">
    <title>Detalles de la planta</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light">
<div class="container mt-5" style="max-width: 500px;">
    <div class="card shadow-sm border-0 text-center">

        <img th:src="@{/fotos/{nombreImagen}(nombreImagen=${planta.foto})}"
             alt="Foto"
             class="img-fluid rounded mb-4"
             style="max-height: 250px;">

        <div class="card-body p-4">
            <h1 class="text-success fw-bold mb-3" th:text="${planta.nombre_comun}">Nombre común</h1>
            <p class="text-muted fs-5">
                <strong>Nombre científico:</strong> <span th:text="${planta.nombre_cientifico}">Nombre científico</span> <br>
                <strong>Stock:</strong> <span th:text="${planta.stock}">1</span> <br>
                <strong>Precio:</strong> <span th:text="${planta.precio}">1.2</span>
            </p>
            <hr>
            <div class="d-flex justify-content-around mt-4">
                <a href="/plantas" class="btn btn-outline-secondary">Volver al listado</a>
                <a th:href="@{/plantas/editar/{id}(id=${planta.id_planta})}" class="btn btn-warning">Editar</a>
            </div>
        </div>
    </div>
</div>
</body>
</html>
```

<span class="mi_h3">Formulario nueva / modificación</span>

El archivo que mostrará el formulario para pedir los datos de una nueva planta o modificar la información de una existente será `formPlanta.html` y su código es el siguiente:

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <meta charset="UTF-8">
    <title th:text="${titulo}">Formulario</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light">
<div class="container mt-5" style="max-width: 600px;">
    <div class="card shadow-sm border-0">
        <div class="card-header bg-success text-white">
            <h3 class="mb-0" th:text="${titulo}">Formulario de planta</h3>
        </div>
        <div class="card-body p-4">
            <form th:action="@{/plantas/guardar}" th:object="${planta}" method="post">
                <!-- Campo oculto para el ID -->
                <input type="hidden" th:field="*{id_planta}">

                <div class="mb-3">
                    <label class="form-label fw-bold">Nombre común:</label>
                    <input type="text" class="form-control" th:field="*{nombre_comun}" required>
                </div>

                <div class="mb-3">
                    <label class="form-label fw-bold">Nombre científico:</label>
                    <input type="text" class="form-control" th:field="*{nombre_cientifico}" required>
                </div>
                <div class="mb-3">
                    <label class="form-label fw-bold">Stock:</label>
                    <input type="text" class="form-control" th:field="*{stock}" required>
                </div>
                <div class="mb-3">
                    <label class="form-label fw-bold">Precio (€):</label>
                    <input type="number" step="0.1" class="form-control" th:field="*{precio}">
                </div>
                <div class="mb-3">
                    <label class="form-label fw-bold">Nombre Foto (ej: rosa.jpg):</label>
                    <input type="text" class="form-control" th:field="*{foto}">
                </div>

                <div class="d-flex justify-content-between">
                    <a href="/plantas" class="btn btn-secondary">Cancelar</a>
                    <button type="submit" class="btn btn-success">Guardar Planta</button>
                </div>
            </form>
        </div>
    </div>
</div>
</body>
</html>
```



<span class="mi_h3">Aviso en caso de error</span>

El archivo que mostrará el aviso en caso de error será `errorPlanta.html` y su código es el siguiente:

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <meta charset="UTF-8">
    <title>Planta no encontrada</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
</head>

<body>

<div class="container mt-5">
    <h1>Error</h1>

    <p>La planta que estás buscando no existe.</p>

    <a th:href="@{/plantas}">Volver a la lista de plantas</a>
</div>
</body>
</html>
```




<span class="mi_sombreado">**EJ3 - PASO 5: Añadir las fotos de las plantas**</span>

Para poder mostrar las fotos de nuestras plantas en la vista de detalle, hemos guardado las fotos en una carpeta llamada `fotos` dentro de `src/main/resources/static/`.



<span class="mi_sombreado">**EJ3 - PASO 6: Añadir la página de inicio**</span>

Además, si queremos que nuestra aplicación responda a [http://localhost:8080](http://localhost:8080) necesitamos un archivo llamado `index.html` dentro de la carpeta `src/main/resources/static/`. Por ejemplo, con el siguiente contenido:


```html
<!DOCTYPE HTML>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bienvenido - Botánica</title>
    <!-- Importación de Bootstrap mediante CDN -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
    <style>
        /* Un pequeño toque de personalización para el tema botánico */
        .btn-success-botanic {
            background-color: #2e7d32;
            border-color: #1b5e20;
            color: white;
            font-weight: bold;
            transition: all 0.3s ease;
        }
        .btn-success-botanic:hover {
            background-color: #1b5e20;
            border-color: #0d3c11;
            color: white;
            transform: translateY(-2px);
        }
    </style>
</head>
<body class="bg-light d-flex align-items-center justify-content-center" style="min-height: 100vh;">

<div class="container text-center py-5">
    <div class="row justify-content-center">
        <div class="col-md-8 col-lg-6">

            <!-- Icono representativo -->
            <div class="display-1 text-success mb-4">🌿</div>

            <!-- Título del Portal -->
            <h1 class="fw-bold mb-3">Botánica</h1>

            <p class="fs-5 text-muted mb-5">
                Bienvenido a la aplicación de gestión del vivero. Explora nuestro catálogo de plantas, consulta fichas técnicas, añade nuevas especies o edita los registros de forma cómoda.
            </p>

            <!-- Botón de acceso que redirige al controlador de Thymeleaf -->
            <div class="d-grid gap-2 col-8 mx-auto">
                <a href="/plantas" class="btn btn-success-botanic btn-lg shadow-sm py-3">
                    Entrar al catálogo MySQL
                </a>
            </div>

        </div>
    </div>
</div>

<!-- Script de Bootstrap -->
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```


> Las capturas de pantalla de este ejemplo son exactamente las mismas en las del ejemplo anterior.


!!! success "Prueba y analiza el ejemplo"
    Prueba el código del ejemplo y verifica que el comportamiento es correcto.



<span class="mis_ejemplos">Ejemplo 4: Trabajando con información de varias tablas</span>

Recuerda que, además de la tabla `plantas`, tenemos otras dos tablas más en nuestra BD, son las siguientes:


**Tabla `jardines`:**

| id_jardin | nombre | ciudad |
|:----------|:-------| :------ |
| 1         | Atenea | Castellón |
| 2         | Olimpo | Valencia |
| 3         | Iris | Alicante |



**Tabla `jardines_plantas`:**

|  id_jardin | id_planta | cantidad |
|:----------| :--- |:---------|
|  1         | 1 | 3        |
|  1         | 2 | 5        |
|  2         | 5 | 7       |


Vamos a ampliar la aplicación para poder consultar el contenido de cada jardín, es decir las plantas que hay en él. Para ello crearemos una pantalla con un **desplegable para elegir el jardín** y una **tabla con las plantas asociadas** lo que requiere modificar y crear los siguientes ficheros:


<span class="mi_sombreado">**EJ4 - PASO 1: Añadir los modelos necesarios**</span>


Dentro de `src/main/kotlin/com/example/plantasSQL/model` creamos los dos archivos siguientes:


`Jardi.kt` con el código:

```kotlin
package com.example.plantasSQL.model

data class Jardi(
    var id_jardin: Int? = null,
    var nombre: String = "",
    var ciudad: String? = null
)
```


`PlantaEnJardin.kt` con el código:

```kotlin
package com.example.plantasSQL.model

data class PlantaEnJardin(
    val nombrePlanta: String,
    val nombreJardin: String,
    val cantidad: Int
)
```



<span class="mi_sombreado">**EJ4 - PASO 2: Añadir el repositorio, el servicio y el controlador**</span>

<span class="mi_h3">Repositorio</span>

Añadimos `PlantaEnJardinRepository.kt` con la consulta para listar jardines y el resultado de las plantas que hay en un jardín identificado por su `id`:


```kotlin
package com.example.plantasSQL.repository

import com.example.plantasSQL.model.Jardi
import com.example.plantasSQL.model.PlantaEnJardin

import org.springframework.jdbc.core.simple.JdbcClient
import org.springframework.stereotype.Repository

@Repository
class PlantaEnJardinRepository(private val jdbcClient: JdbcClient) {

    // 1. Obtener la lista de jardines para el desplegable
    fun leerJardines(): MutableList<Jardi?> {
        val sql = "SELECT id_jardin, nombre, ciudad FROM jardines ORDER BY nombre ASC"
        return jdbcClient.sql(sql)
            .query(Jardi::class.java)
            .list().toMutableList()
    }

    // 2. Consulta con JOIN 
    fun PlantasPorJardin(idJardin: Int): MutableList<PlantaEnJardin?> {
        val sql = """
        SELECT p.nombre_comun AS nombrePlanta, j.nombre AS nombreJardin, jp.cantidad
        FROM jardines_plantas jp
        INNER JOIN plantas p ON jp.id_planta = p.id_planta
        INNER JOIN jardines j ON jp.id_jardin = j.id_jardin
        WHERE j.id_jardin = :idJardin
        ORDER BY nombrePlanta ASC
    """
        return jdbcClient.sql(sql)
            .param("idJardin", idJardin)
            .query(PlantaEnJardin::class.java)
            .list().toMutableList()
    }
}
```

<span class="mi_h3">Servicio</span>

Añadimos `PlantaEnJardinService.kt` con los métodos de negocio: 

```kotlin
package com.example.plantasSQL.service

import com.example.plantasSQL.model.Jardi
import com.example.plantasSQL.model.PlantaEnJardin

import com.example.plantasSQL.repository.PlantaEnJardinRepository
import org.springframework.stereotype.Service

@Service
class PlantaEnJardinService(private val repository: PlantaEnJardinRepository) {
    
    fun listarJardines(): MutableList<Jardi?> = repository.leerJardines()

    fun obtenerPlantasPorJardin(idJardin: Int): MutableList<PlantaEnJardin?> = repository.PlantasPorJardin(idJardin)
}
```

<span class="mi_h3">Controlador</span>

Añadimos el archivo `PlantaEnJardinController.kt` con la ruta que cargará la vista. Usamos una petición **`GET`** con parámetro opcional `idJardin`:

- Si el usuario aún no ha seleccionado nada (`idJardin == null`), solo se carga el desplegable.
- Si el usuario selecciona un jardín, se ejecuta la consulta y se envían las plantas a la tabla.

```kotlin
package com.example.plantasSQL.controller

import com.example.plantasSQL.service.PlantaEnJardinService
import org.springframework.stereotype.Controller
import org.springframework.ui.Model
import org.springframework.web.bind.annotation.*

@Controller
class PlantaEnJardinController(private val service: PlantaEnJardinService) {

    @GetMapping("/plantas-por-jardin")
    fun listadoPlantasPorJardin(
        @RequestParam(name = "idJardin", required = false) idJardin: Int?,
        model: Model
    ): String {
        // 1. Enviamos siempre los jardines para llenar el <select>
        model.addAttribute("jardines", service.listarJardines())
        model.addAttribute("idJardinSeleccionado", idJardin)

        // 2. Si se ha enviado un idJardin, buscamos sus plantas con el JOIN
        if (idJardin != null) {
            val relaciones = service.obtenerPlantasPorJardin(idJardin)
            model.addAttribute("relaciones", relaciones)
        }

        return "plantasPorJardin" // Nombre del archivo HTML en templates/
    }
}
```

<span class="mi_sombreado">**EJ4 - PASO 3: Vistas**</span>

Creamos una nueva vista llamada `plantasPorJardin.html` que incluye el formulario de selección y la tabla que muestra los datos resultantes de la consulta:

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org" lang="es">
<head>
    <meta charset="UTF-8">
    <title>Plantas por Jardín</title>
    <!-- Bootstrap 5 CDN -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light">

<div class="container mt-5">
    <!-- Encabezado -->
    <div class="d-flex justify-content-between align-items-center mb-4">
        <h1 class="text-success fw-bold">🌿 Plantas por Jardín (Consulta SQL con JOIN)</h1>
        <a th:href="@{/plantas}" class="btn btn-outline-secondary">Volver al Catálogo</a>
    </div>

    <!-- Tarjeta con el selector de Jardín -->
    <div class="card shadow-sm border-0 mb-4">
        <div class="card-body p-4">
            <form th:action="@{/plantas-por-jardin}" method="get" class="row g-3 align-items-end">
                <div class="col-md-8">
                    <label for="jardinSelect" class="form-label fw-bold">Selecciona un Jardín:</label>
                    <select id="jardinSelect" name="idJardin" class="form-select" required>
                        <option value="" disabled th:selected="${idJardinSeleccionado == null}">-- Elige un jardín --</option>
                        <option th:each="j : ${jardines}"
                                th:value="${j.id_jardin}"
                                th:text="${j.nombre + ' (' + j.ciudad + ')'}"
                                th:selected="${j.id_jardin == idJardinSeleccionado}">
                        </option>
                    </select>
                </div>
                <div class="col-md-4">
                    <button type="submit" class="btn btn-success w-100">Consultar Plantas</button>
                </div>
            </form>
        </div>
    </div>

    <!-- Tabla con el resultado del JOIN -->
    <div th:if="${relaciones != null}">
        <div th:if="${relaciones.size() > 0}" class="table-responsive">
            <table class="table table-striped table-hover shadow-sm bg-white rounded align-middle">
                <thead class="table-success">
                <tr>
                    <th>Planta</th>
                    <th class="text-center">Cantidad</th>
                </tr>
                </thead>
                <tbody>
                <tr th:each="r : ${relaciones}">
                    <td th:text="${r.nombrePlanta}">Rosa</td>
                    <td class="text-center">
                        <span class="badge bg-primary fs-6" th:text="${r.cantidad}">10</span>
                    </td>
                </tr>
                </tbody>
            </table>
        </div>

        <!-- Mensaje si el jardín no tiene plantas asignadas -->
        <div th:unless="${relaciones.size() > 0}" class="alert alert-warning text-center shadow-sm">
            Este jardín todavía no tiene ninguna planta asignada en la base de datos.
        </div>
    </div>
</div>

</body>
</html>
```


Añadimos un botón en `plantas.html` para acceder a la vista creada en el punto anterior:

```html
 <a th:href="@{/plantas-por-jardin}" class="btn btn-outline-success me-2">Ver Plantas por Jardín</a>
```


Estas son las capturas de pantalla:

- Botón para acceder a la pantalla de consulta

<img class="con_borde" src="img/RA6/ej4-1.jpg" alt="ej4-1">

- Pantalla de consulta en su estado inicial

<img class="con_borde" src="img/RA6/ej4-2.jpg" alt="ej4-2">

- Pantalla de consulta después de elegir un jardín en el desplegable

<img class="con_borde" src="img/RA6/ej4-3.jpg" alt="ej4-3">


!!! success "Prueba y analiza el ejemplo"
    Prueba el código del ejemplo y verifica que el comportamiento es correcto.





<span class="mis_ejemplos">Ejemplo 5: Creando informes</span>

En este ejemplo se genera un informe, en formato PDF, con el listado de las plantas que hay en un jardín y el total de su valor. Para ello se utiliza la librería `OpenPDF`. A continuación se muestran los pasos a seguir:


<span class="mi_sombreado">**EJ5 - PASO 1: Añadir dependencia al `pom.xml`**</span>

Añadir las siguientes líneas dentro del bloque de dependencias:

```
    <dependency>
        <groupId>com.github.librepdf</groupId>
        <artifactId>openpdf</artifactId>
        <version>1.3.40</version>
    </dependency>

```     

<span class="mi_sombreado">**EJ5 - PASO 2: Añadir el botón para generar el informe**</span>

Añadir al archivo `plantasPorJardin.html`, debajo de la tabla de resultados, el siguiente código: 

```html
    <div class="d-flex justify-content-between align-items-center mb-4">
        <a th:href="@{/jardines/{id}/informe-pdf(id=${idJardinSeleccionado})}" class="btn btn-danger shadow-sm">
            <i class="bi bi-file-earmark-pdf"></i> Generar Informe PDF</a>
    </div>
```


<span class="mi_sombreado">**EJ5 - PASO 3: Crear el repositorio y el servicio encargados de obtener las plantas de un jardín**</span>

Crear el archivo `JardinRepository.kt` con el siguiente código:

```kotlin
package com.example.plantasSQL.repository

import com.example.plantasSQL.model.PdfPlantaEnJardin
import org.springframework.jdbc.core.simple.JdbcClient
import org.springframework.stereotype.Repository

@Repository
class JardinRepository(private val jdbcClient: JdbcClient) {

    fun obtenerPlantasJardin(idJardin: Int): List<PdfPlantaEnJardin> {
        val sql = """
            SELECT 
                j.nombre AS nombre_jardin,
                j.ciudad AS ciudad,
                p.nombre_comun AS nombre_comun,
                p.nombre_cientifico AS nombre_cientifico,
                jp.cantidad AS cantidad,
                p.precio AS precio_unitario,
                (jp.cantidad * p.precio) AS coste_total
            FROM jardines j
            JOIN jardines_plantas jp ON j.id_jardin = jp.id_jardin
            JOIN plantas p ON jp.id_planta = p.id_planta
            WHERE j.id_jardin = :idJardin
            ORDER BY p.nombre_comun ASC
        """.trimIndent()

        return jdbcClient.sql(sql)
            .param("idJardin", idJardin)
            .query(PdfPlantaEnJardin::class.java)
            .list()
            .filterNotNull()

    }
}
```


Crear el archivo `JardinService.kt` con el siguiente código:

```kotlin
package com.example.plantasSQL.service

import com.example.plantasSQL.model.PdfPlantaEnJardin
import com.example.plantasSQL.repository.JardinRepository
import org.springframework.stereotype.Service

@Service
class JardinService(private val jardinRepository: JardinRepository) {
    fun obtenerPlantasDeUnJardin(idJardin: Int): List<PdfPlantaEnJardin> {
        return jardinRepository.obtenerPlantasJardin(idJardin)
    }
}
```


<span class="mi_sombreado">**EJ5 - PASO 4: Crear el modelo, el repositorio y el servicio encargados de generar el PDF**</span>

Crear el archivo `PdfPlantaEnJardin.kt` con el siguiente código:

```kotlin
package com.example.plantasSQL.model

data class PdfPlantaEnJardin(
    val nombreJardin: String,
    val ciudad: String,
    val nombreComun: String,
    val nombreCientifico: String,
    val cantidad: Int,
    val precioUnitario: Double,
    val costeTotal: Double = cantidad * precioUnitario
)
```

Crear el archivo `PdfController.kt` con el siguiente código:

```kotlin
package com.example.plantasSQL.controller

import com.example.plantasSQL.service.PdfService
import com.example.plantasSQL.service.JardinService
import org.springframework.core.io.InputStreamResource
import org.springframework.http.HttpHeaders
import org.springframework.http.MediaType
import org.springframework.http.ResponseEntity
import org.springframework.stereotype.Controller
import org.springframework.web.bind.annotation.GetMapping

import org.springframework.web.bind.annotation.PathVariable

@Controller
class PdfController(
    private val pdfService: PdfService,
    private val jardinService: JardinService
) {
    
    // con las plantas de un jardín
    @GetMapping("/jardines/{id}/informe-pdf")
    fun descargarInformePdfJardin(@PathVariable("id") idJardin: Int): ResponseEntity<InputStreamResource> {

        // 1. Obtenemos solo las plantas de ese jardín concreto
        val datosInforme = jardinService.obtenerPlantasDeUnJardin(idJardin)

        // 2. Generamos el PDF
        val pdfStream = pdfService.generarInformePlantasJardin(datosInforme)

        val headers = HttpHeaders()
        headers.add("Content-Disposition", "attachment; filename=informe_jardin_$idJardin.pdf")

        return ResponseEntity
            .ok()
            .headers(headers)
            .contentType(MediaType.APPLICATION_PDF)
            .body(InputStreamResource(pdfStream))
    }
}
```


Crear el archivo `PdfService.kt` con el siguiente código:

```kotlin
package com.example.plantasSQL.service

import com.example.plantasSQL.model.PdfPlantaEnJardin
import com.lowagie.text.*
import com.lowagie.text.pdf.PdfPCell
import com.lowagie.text.pdf.PdfPTable
import com.lowagie.text.pdf.PdfWriter
import org.springframework.stereotype.Service
import java.awt.Color
import java.io.ByteArrayInputStream
import java.io.ByteArrayOutputStream
import org.springframework.core.io.ClassPathResource


@Service
class PdfService {

    fun generarInformePlantasJardin(lista: List<PdfPlantaEnJardin>): ByteArrayInputStream {
        val document = Document(PageSize.A4)
        val out = ByteArrayOutputStream()

        try {
            PdfWriter.getInstance(document, out)
            document.open()

            // 1. FUENTES Y COLORES
            val fuenteTitulo = FontFactory.getFont(FontFactory.HELVETICA_BOLD, 18f, Color(27, 94, 32))
            val fuenteSubtitulo = FontFactory.getFont(FontFactory.HELVETICA, 11f, Color.DARK_GRAY)
            val fuenteCabecera = FontFactory.getFont(FontFactory.HELVETICA_BOLD, 10f, Color.WHITE)
            val fuenteCelda = FontFactory.getFont(FontFactory.HELVETICA, 9f, Color.BLACK)


            // 2. ENCABEZADO CON IMAGEN + TÍTULO (Tabla sin bordes de 2 columnas)
            val tablaCabecera = PdfPTable(2)
            tablaCabecera.widthPercentage = 100f
            tablaCabecera.setWidths(floatArrayOf(1.2f, 4f)) // Proporción: 1.2 para imagen, 4 para texto
            tablaCabecera.setSpacingAfter(15f)

            // Parte izquierda: Imagen
            val celdaImagen = PdfPCell()
            celdaImagen.border = Rectangle.NO_BORDER
            celdaImagen.verticalAlignment = Element.ALIGN_MIDDLE
            celdaImagen.horizontalAlignment = Element.ALIGN_LEFT

            try {
                val recursoImagen = ClassPathResource("static/fotos/logo.jpg")
                val logo = Image.getInstance(recursoImagen.inputStream.readAllBytes())
                logo.scaleToFit(70f, 70f) // Tamaño máximo en puntos (ancho, alto)
                celdaImagen.addElement(logo)
            } catch (ex: Exception) {
                // Si no encuentra la imagen, deja la celda vacía para no romper el PDF
            }
            tablaCabecera.addCell(celdaImagen)


            // Celda derecha: Título y subtítulo
            val celdaTitulo = PdfPCell()
            celdaTitulo.border = Rectangle.NO_BORDER
            celdaTitulo.verticalAlignment = Element.ALIGN_MIDDLE

            val titulo = Paragraph("LISTADO DE PLANTAS POR JARDÍN", fuenteTitulo)
            titulo.alignment = Element.ALIGN_LEFT
            celdaTitulo.addElement(titulo)

            val nombreJardin = if (lista.isNotEmpty()) "${lista[0].nombreJardin} (${lista[0].ciudad})" else ""
            val subtitulo = Paragraph("Jardín: $nombreJardin", fuenteSubtitulo)
            subtitulo.alignment = Element.ALIGN_LEFT
            subtitulo.spacingBefore = 4f
            celdaTitulo.addElement(subtitulo)

            tablaCabecera.addCell(celdaTitulo)
            document.add(tablaCabecera)


            // 3. TABLA CON 5 COLUMNAS
            val tabla = PdfPTable(5)
            tabla.widthPercentage = 100f
            tabla.setWidths(floatArrayOf(2.5f, 2.5f, 1.5f, 1.5f, 1.5f))

            // Cabeceras con su alineación correspondiente
            val columnas = listOf(
                "Planta" to Element.ALIGN_LEFT,
                "Nombre Científico" to Element.ALIGN_LEFT,
                "Unidades" to Element.ALIGN_RIGHT,
                "Precio" to Element.ALIGN_RIGHT,
                "Coste Total" to Element.ALIGN_RIGHT
            )
            val colorCabecera = Color(46, 125, 50)

            for ((nombreColumna, alineacion) in columnas) {
                val celda = PdfPCell(Phrase(nombreColumna, fuenteCabecera))
                celda.backgroundColor = colorCabecera
                celda.horizontalAlignment = alineacion
                celda.verticalAlignment = Element.ALIGN_MIDDLE
                celda.setPadding(6f)
                tabla.addCell(celda)
            }



            // 4. INSERTAR LOS DATOS
            var totalPresupuesto = 0.0

            for (item in lista) {

                tabla.addCell(PdfPCell(Phrase(item.nombreComun, fuenteCelda)))
                tabla.addCell(PdfPCell(Phrase(item.nombreCientifico, fuenteCelda)))

                val celdaCant = PdfPCell(Phrase(item.cantidad.toString(), fuenteCelda))
                celdaCant.horizontalAlignment = Element.ALIGN_RIGHT
                celdaCant.setPadding(5f)
                tabla.addCell(celdaCant)

                val celdaPrecio = PdfPCell(Phrase(String.format("%.2f €", item.precioUnitario), fuenteCelda))
                celdaPrecio.horizontalAlignment = Element.ALIGN_RIGHT
                celdaPrecio.setPadding(5f)
                tabla.addCell(celdaPrecio)

                val celdaCoste = PdfPCell(Phrase(String.format("%.2f €", item.costeTotal), fuenteCelda))
                celdaCoste.horizontalAlignment = Element.ALIGN_RIGHT
                celdaCoste.setPadding(5f)
                tabla.addCell(celdaCoste)

                totalPresupuesto += item.costeTotal
            }

            document.add(tabla)

            // 5. RESUMEN / TOTALES AL PIE
            val resumen = Paragraph(
                "\nValor total en plantas: " + String.format("%.2f €", totalPresupuesto),
                FontFactory.getFont(FontFactory.HELVETICA_BOLD, 12f, Color(27, 94, 32))
            )
            resumen.alignment = Element.ALIGN_RIGHT
            document.add(resumen)

            document.close()
        } catch (e: Exception) {
            e.printStackTrace()
        }

        return ByteArrayInputStream(out.toByteArray())
    }
}
```


Estas son las capturas de pantalla:

- Botón para crear el informe

<img class="con_borde" src="img/RA6/ej5-1.jpg" alt="ej5-1">

- Informe con el listado y el valor total en PDF

<img class="con_borde" src="img/RA6/ej5-2.jpg" alt="ej5-2">



!!! success "Prueba y analiza el ejemplo"
    Prueba el código del ejemplo y verifica que el comportamiento es correcto.




!!! example "Autoevaluación"

    **Pregunta 17: En el archivo `application.properties` del Ejemplo 3 configuramos las propiedades `spring.datasource.url`, `spring.datasource.username`, `spring.datasource.password` y `spring.datasource.driver-class-name`. ¿Cuál es el propósito fundamental de estas líneas en una aplicación Spring Boot con Spring JDBC?**
    
    A) Indican a Spring Boot que debe crear y reestructurar de forma automática la base de datos `BD` y todas sus tablas relacionales en MySQL cada vez que se reinicia el servidor.

    B) Proporcionan los parámetros necesarios para que Spring Boot autoconfigure el objeto `DataSource` (gestor del pool de conexiones), permitiendo inicializar e inyectar automáticamente la herramienta `JdbcClient` en el repositorio.

    C) Establecen una conexión estática y bloqueante que solo admite operaciones de lectura (`SELECT`), siendo necesario configurar un archivo adicional para habilitar permisos de escritura (`INSERT`/`UPDATE`).

    D) Configuran el servidor web embebido Tomcat para que intercepte directamente las peticiones HTTP y las traduzca de forma nativa a sentencias SQL sin pasar por el código Kotlin.

    ??? quote "Solución"

        ❌ A) A diferencia de JPA/Hibernate (que dispone de opciones como `ddl-auto`), Spring JDBC no genera ni modifica automáticamente las tablas del esquema relacional a partir de las clases de Kotlin. Las tablas deben estar previamente creadas en MySQL.
        
        ✅ B) El archivo `application.properties` centraliza la configuración de acceso. A partir del prefijo `spring.datasource.*`, Spring Boot inicializa un bean de tipo `DataSource` (habitualmente gestionado por HikariCP). Con este origen de datos disponible, el contenedor de dependencias instancia y facilita de forma transparente el componente `JdbcClient` donde se solicite por constructor.
        
        ❌ C) Las conexiones gestionadas a través del `DataSource` no están limitadas a lectura; admiten cualquier sentencia SQL válida soportada por el motor y los privilegios del usuario de la base de datos (SELECT, INSERT, UPDATE, DELETE).
        
        ❌ D) El servidor Tomcat se encarga exclusivamente de despachar peticiones web en la capa de transporte HTTP; no tiene conocimiento ni interactúa directamente con la capa de base de datos ni con los drivers JDBC.


    **Pregunta 18: En `PlantaRepository.kt`, dentro de las sentencias SQL empleamos parámetros nombrados como `:id` o `:nombre_comun` asociados con `.param("nombre", valor)` en lugar de concatenar las variables directamente en la cadena SQL con `+`. ¿Cuál es la razón principal de esta práctica?**
    
    A) Porque Kotlin no admite la concatenación de variables mediante el operador `+` dentro de cadenas multilínea delimitadas por comillas triples (`"""`).

    B) Porque de este modo se delega la compilación y validación de la sintaxis SQL en el motor de plantillas Thymeleaf antes de enviarla a MySQL.

    C) Porque previene ataques de Inyección SQL (SQL Injection), asegurando que el driver trate los valores recibidos de forma estricta como datos y nunca como código SQL ejecutable.

    D) Porque es el único mecanismo que permite a MySQL saber qué columna debe comportarse como clave primaria autoincremental (`AUTO_INCREMENT`).

    ??? quote "Solución"

        ❌ A) En Kotlin se pueden concatenar variables o usar plantillas de cadenas (`$variable`) libremente dentro de cadenas triples, pero hacerlo en consultas SQL supone un riesgo crítico de seguridad.
        
        ❌ B) Thymeleaf opera únicamente en la capa de presentación (vistas HTML) en el servidor; es completamente ajeno a las consultas y a la comunicación JDBC con la base de datos.
        
        ✅ C) La concatenación directa de parámetros procedentes de entradas de usuario permite que un atacante altere la lógica de la sentencia SQL (Inyección SQL). Al utilizar parámetros nombrados con `.param()`, `JdbcClient` construye internamente sentencias parametrizadas (*Prepared Statements*), escapando los caracteres especiales y tratando el contenido exclusivamente como un valor literal.
        
        ❌ D) La condición de clave primaria y la propiedad autoincremental se definen en el esquema de la tabla dentro del propio SGBD (MySQL), siendo totalmente independiente de si las consultas de inserción utilizan parámetros nombrados o literales.


    **Pregunta 19: En el método `leerPlantas()` de nuestro repositorio ejecutamos la instrucción `jdbcClient.sql(sql).query(Planta::class.java).list()`. ¿Cómo realiza `JdbcClient` la conversión entre las filas devueltas por MySQL y los objetos de la clase `Planta`?**
    
    A) Mapea automáticamente cada columna devuelta en la sentencia `SELECT` con el atributo de la clase `Planta` que comparta el mismo nombre (o su convención equivalente), instanciando los objetos correspondientes en memoria.

    B) Requiere de forma obligatoria que la clase `Planta` esté anotada con `@Entity` y `@Table` de JPA para poder mapear los datos mediante el motor de Hibernate.
      
    C) Convierte el conjunto de resultados a un archivo temporal JSON en el disco duro del servidor y luego lo deserializa mediante la biblioteca Jackson.  

    D) Asocia los campos basándose de forma estricta en el orden posicional de las columnas (columna 1 con atributo 1, columna 2 con atributo 2...), independientemente de los nombres que tengan en la consulta.

    ??? quote "Solución"

        ✅ A) Al pasarle la clase de destino a `.query(Planta::class.java)`, `JdbcClient` utiliza internamente un mecanismo de mapeo (como `DataClassRowMapper` en Kotlin) que asocia los nombres de las columnas del `ResultSet` de SQL con los nombres de las propiedades declaradas en el constructor del `data class`.
        
        ❌ B) Las anotaciones `@Entity` y `@Table` pertenecen a la especificación JPA/Hibernate (`spring-boot-starter-data-jpa`). En Spring JDBC trabajamos con clases de datos planas (POJOs o `data class` de Kotlin) sin necesidad de anotaciones de persistencia complejas.
        
        ❌ C) `JdbcClient` lee directamente los tipos de datos nativos de JDBC desde memoria a través del socket de conexión con MySQL; Jackson se utiliza en Spring Web para serializar respuestas hacia el cliente HTTP, no en el mapeo JDBC interno.
        
        ❌ D) El mapeo no se realiza por posición ordinal, sino por coincidencia de nombres entre columnas y propiedades. Esto garantiza que la consulta sea robusta aunque el orden de los campos cambie en el `SELECT`.


    **Pregunta 20: En `PlantaRepository.kt`, tanto al crear como al actualizar o borrar registros invocamos al final el método `.update()`. ¿Cuál es la función de este método y qué información devuelve?**
    
    A) Realiza una consulta `SELECT` de confirmación tras modificar el registro y devuelve el objeto `Planta` completo con los datos actualizados.

    B) Devuelve un valor booleano (`true` o `false`) que indica si la conexión física con el contenedor de MySQL continúa abierta y disponible.

    C) Vuelca los datos en la memoria RAM del servidor y devuelve directamente el nuevo identificador numérico generado de forma autoincremental.

    D) Ejecuta la instrucción DML (INSERT, UPDATE o DELETE) contra la base de datos y devuelve un valor entero (`Int`) que indica el número de filas afectadas por la operación.

    ??? quote "Solución"

        ❌ A) Para recuperar datos tras una modificación se requeriría una llamada explícita a `.query(...)`. El método `.update()` se limita a ejecutar la sentencia de modificación de datos.
        
        ❌ B) No devuelve un valor booleano sobre el estado de la conexión. Si surge algún fallo de red o error de sintaxis SQL, Spring JDBC lanzará una excepción de la jerarquía `DataAccessException`.
        
        ❌ C) La obtención de claves generadas automáticamente exige una configuración adicional mediante un capturador de claves (`KeyHolder`); la llamada estándar a `.update()` no retorna el nuevo ID, sino el número de registros insertados o modificados.
        
        ✅ D) En JDBC y en `JdbcClient`, el método `.update()` se reserva para sentencias de manipulación de datos (DML: INSERT, UPDATE y DELETE). Su retorno es un entero (`Int`) correspondiente al conteo de filas que fueron insertadas, modificadas o eliminadas por la base de datos (por ejemplo, `1` si se actualizó una planta, o `0` si el ID buscado no existía).


    **Pregunta 21: En `PlantaEnJardinRepository.kt` (Ejemplo 4), la consulta con `INNER JOIN` utiliza alias con `AS` (`p.nombre_comun AS nombrePlanta, j.nombre AS nombreJardin`). ¿Por qué es necesario definir estos alias en el `SELECT`?**

    A) Porque MySQL prohíbe ejecutar un `INNER JOIN` entre tres tablas si las columnas proyectadas no llevan un alias con la cláusula `AS`.

    B) Porque Thymeleaf solo es capaz de leer propiedades que sigan nomenclatura *camelCase* y rechaza cualquier nombre que contenga guiones bajos (`_`).

    C) Porque `JdbcClient` mapea automáticamente cada columna devuelta por SQL con el atributo del `data class` `PlantaEnJardin` que tenga el mismo nombre (y evita ambigüedades cuando varias tablas tienen campos llamados igual, como `nombre`).

    D) Porque añadir alias en el `SELECT` convierte automáticamente la consulta en una tabla temporal persistente dentro de la base de datos `florabotanica`.

    ??? quote "Solución"

        ❌ **A)** En SQL los alias con `AS` son totalmente opcionales para ejecutar un `INNER JOIN` entre varias tablas (basta con cualificar los campos usando el alias o nombre de tabla, como `p.nombre_comun`).

        ❌ **B)** Thymeleaf soporta perfectamente nombres con guion bajo; de hecho, en el Ejemplo 3 accedimos sin problemas a `planta.nombre_comun` y `planta.id_planta`.

        ✅ **C)** Al ejecutar `.query(PlantaEnJardin::class.java)`, `JdbcClient` busca coincidencia exacta entre los nombres de columna del `ResultSet` y las propiedades del constructor de `PlantaEnJardin` (`nombrePlanta`, `nombreJardin`, `cantidad`). Si no usáramos `AS`, las columnas se llamarían `nombre_comun` y `nombre`, por lo que el mapeo automático fallaría o no sabría qué asignar.

        ❌ **D)** Un alias en el `SELECT` únicamente renombra la cabecera de columna en el resultado temporal devuelto en memoria; no crea ni modifica tablas en el disco de MySQL.


    **Pregunta 22: En `PlantaEnJardinController.kt` (Ejemplo 4), declaramos el parámetro `@RequestParam(name = "idJardin", required = false) idJardin: Int?`. ¿Cuál es la razón técnica de configurar `required = false` y hacerlo anulable (`Int?`)?**

    A) Porque la primera vez que el usuario accede a `/plantas-por-jardin` aún no ha elegido ningún jardín en el desplegable; así Spring Boot asigna `null` a `idJardin` en lugar de devolver un error `400 Bad Request`, permitiendo cargar la pantalla solo con el `<select>` de jardines.

    B) Porque en Kotlin todos los parámetros anotados con `@RequestParam` deben ser obligatoriamente anulables (`Int?`), incluso cuando tienen un valor por defecto.

    C) Porque `required = false` le indica a `JdbcClient` que elimine automáticamente la cláusula `WHERE` de la consulta SQL cuando no llega ningún valor.

    D) Porque permite ocultar el parámetro `idJardin` dentro del cuerpo de la petición `GET` para que nunca sea visible en la barra de direcciones del navegador.

    ??? quote "Solución"

        ✅ **A)** Por defecto, `@RequestParam` exige que el parámetro exista en la URL. Al entrar inicialmente a `/plantas-por-jardin` (sin `?idJardin=...`), `required = false` junto con `Int?` evita un fallo HTTP `400 Bad Request`, deja `idJardin` en `null` y hace que el bloque `if (idJardin != null)` no ejecute todavía el `JOIN`.

        ❌ **B)** Como vimos en el Ejemplo 1 (`infoPlanta`), un parámetro `@RequestParam` puede ser no anulable (`String`) si se configura `defaultValue` o si se marca como obligatorio (`required = true`).

        ❌ **C)** La anotación `@RequestParam` pertenece a la capa web (controlador) y no altera ninguna sentencia SQL; es el propio `if (idJardin != null)` de nuestro controlador quien decide si se llama o no al servicio.

        ❌ **D)** En un formulario con `method="get"`, los parámetros siempre viajan visibles en la URL como *query string* (`/plantas-por-jardin?idJardin=1`).


    **Pregunta 23: En `PdfController.kt` (Ejemplo 5), configuramos la cabecera `headers.add("Content-Disposition", "attachment; filename=informe_jardin_$idJardin.pdf")` y `.contentType(MediaType.APPLICATION_PDF)` dentro del `ResponseEntity<InputStreamResource>`. ¿Qué efecto producen estas dos líneas en el navegador?**

    A) Obligan a Spring Boot a guardar una copia permanente del archivo `.pdf` dentro de `src/main/resources/static/` antes de servírselo al usuario.

    B) Indican a Thymeleaf que renderice una vista HTML llamada `informe_jardin.html` y que el navegador la convierta a PDF mediante JavaScript.

    C) Cifran el contenido binario del documento PDF en memoria para impedir que el usuario pueda abrirlo fuera de la red local del servidor Tomcat.

    D) Indican al navegador que el cuerpo de la respuesta es un archivo PDF binario (`application/pdf`) y que debe descargarlo como adjunto (`attachment`) con el nombre indicado en `filename`.

    ??? quote "Solución"

        ❌ **A)** El archivo PDF se genera y se transmite directamente desde la memoria RAM en el flujo HTTP, sin escribir ningún fichero en el servidor ni en `static/`.

        ❌ **B)** En `PdfController.kt` no interviene Thymeleaf ni JavaScript; el PDF lo genera el servidor en Kotlin mediante la librería OpenPDF.

        ❌ **C)** Ni `Content-Disposition` ni `MediaType.APPLICATION_PDF` aplican cifrado alguno sobre los datos transmitidos; simplemente describen el tipo de contenido y cómo debe gestionarlo el cliente.

        ✅ **D)** La cabecera `Content-Type: application/pdf` identifica el formato binario del cuerpo de la respuesta, mientras que `Content-Disposition: attachment; filename=...` le indica al navegador que inicie la descarga automática del archivo asignándole ese nombre.


    **Pregunta 24: En `PdfService.kt` (Ejemplo 5), OpenPDF escribe el contenido del informe en un `ByteArrayOutputStream` (`out`), ejecuta `document.close()` y finalmente devuelve `ByteArrayInputStream(out.toByteArray())`. ¿Por qué es fundamental este flujo en memoria y llamar a `document.close()` antes del `return`?**

    A) Porque `document.close()` vacía la caché de MySQL tras leer las plantas y `ByteArrayOutputStream` guarda automáticamente el PDF en el disco duro del cliente.

    B) Porque permite construir el PDF íntegramente en memoria (sin crear archivos temporales en disco) y `document.close()` cierra y vuelca toda la estructura interna del PDF sobre `out`; si se omitiera, el array de bytes quedaría incompleto o corrupto.

    C) Porque `ByteArrayInputStream` se encarga de descargar el logotipo `logo.jpg` desde internet si no se encuentra en la carpeta `static/fotos/`.

    D) Porque `PdfWriter.getInstance(...)` exige obligatoriamente un flujo de lectura (`InputStream`) para poder añadir tablas y párrafos.

    ??? quote "Solución"

        ❌ **A)** `document.close()` pertenece a la librería OpenPDF y no tiene ninguna relación con MySQL ni con el almacenamiento en el disco duro del usuario.

        ✅ **B)** Escribir sobre `ByteArrayOutputStream` evita gestionar ficheros temporales en el servidor y permite devolver los bytes directamente mediante `InputStreamResource`. Además, OpenPDF no finaliza ni vuelca los metadatos, tablas y páginas pendientes hasta que se invoca `document.close()`, por lo que hacerlo antes de `out.toByteArray()` es imprescindible para obtener un PDF válido.

        ❌ **C)** La imagen del logotipo se lee en local mediante `ClassPathResource("static/fotos/logo.jpg")` dentro de un bloque `try/catch`; si no existe, la celda simplemente se deja vacía.

        ❌ **D)** `PdfWriter.getInstance(document, out)` recibe un flujo de **salida** (`OutputStream`), no de entrada. El `ByteArrayInputStream` se construye al final únicamente para entregar esos bytes ya generados al `InputStreamResource` de Spring.



!!! warning "Reto 2: CRUD con Spring MVC, Thymeleaf y Spring JDBC sobre SQLite"

    Sigue las instrucciones de la profesora. 




## 5. Spring Data MongoDB y API REST

Hasta ahora hemos trabajado con datos en memoria, con ficheros CSV y con bases de datos relacionales como `MySQL` o `SQLite` mediante **Spring JDBC**. Sin embargo, muchas aplicaciones actuales almacenan la información en **bases de datos documentales NoSQL** como `MongoDB`.

En este apartado utilizaremos **Spring Data MongoDB** para realizar operaciones CRUD (`find`, `findOne`, `insert`, `updateFirst`, `remove`) y **pipelines de agregación** (`aggregate`) sobre nuestra base de datos documental. 

También utilizaremos la herramienta **`MongoTemplate`** para automatizar las tareas que realizabamos manualmente con el **driver oficial** de `MongoDB` (abrir y cerrar la conexión manualmente con `MongoClients.create()`, comprobarla con `ping`, construir filtros y etapas con `Filters` o `Document("\$lookup", ...)`, y convertir cada `Document` manualmente a variables de Kotlin teniendo cuidado con casteos como `as Number` para evitar errores entre enteros y decimales). 

Con **`MongoTemplate`**, esa lógica sigue ocurriendo por debajo, pero Spring Boot gestiona la infraestructura por nosotros:

| Tarea | Driver nativo | Spring Data (`MongoTemplate`) |
| :--- | :--- | :--- |
| **Conexión** | `conectarBD()` / `MongoClients.create()` y `desconectarBD()` | *Pool* de conexiones gestionado desde `spring.mongodb.uri` |
| **Filtros y cambios** | `Filters.eq(...)`, `Document("\$set", ...)` | ``Criteria.where(...).`is`(...)``, `Update().set(...)` |
| **Mapeo a objeto** | Extraer campos a mano (`doc.getString(...)`, `as Number`) | Automático con `Planta::class.java` y `@Document` |
| **Agregaciones** | `Document("\$lookup", ...)`, escapando `\$`, y cursores | `Aggregation.newAggregation(...)` tipado (Ejemplo 7) |

Así es como cambia una misma búsqueda por ID:

```kotlin
// Con driver nativo manual
if (conectarBD()) {
    val doc = coleccionPlantas.find(Filters.eq("id_planta", id)).first()
    val planta = if (doc != null) {
        Planta(
            doc.getInteger("id_planta"),
            doc.getString("nombre_comun"),
            doc.getString("nombre_cientifico"),
            doc.getInteger("stock"),
            (doc["precio"] as Number).toDouble(),
            doc.getString("foto")
        )
    } else null
    desconectarBD()
}

// Spring Data MongoDB con MongoTemplate
val query = Query(Criteria.where("id_planta").`is`(id))
val planta = mongoTemplate.findOne(query, Planta::class.java)
```

<span class="mi_h3">De vistas HTML a una API REST (JSON)</span>

En los apartados anteriores hemos visto cómo el desacoplamiento por capas nos permite cambiar el origen de los datos (`@Repository`) sin tocar los controladores ni las vistas HTML. Ahora vamos a comprobar la otra cara de esa misma arquitectura: **podemos cambiar la capa de presentación sin modificar ni una línea de la lógica de negocio ni del acceso a datos**. En lugar de generar páginas `HTML` en el servidor con **Thymeleaf** (`@Controller`), en este apartado construiremos una **API REST** que devuelva los datos directamente en formato **JSON**. Al devolver `JSON` en lugar de `HTML`, el mismo servidor puede alimentar a la vez a una web, a una aplicación móvil o a otro servicio externo.

Como vimos en la introducción, la dependencia **Spring Web** ya incluye la biblioteca **Jackson**, que se encarga de convertir automáticamente nuestros objetos `data class` de Kotlin a JSON (serialización) y de convertir el JSON que envía el cliente a objetos Kotlin (deserialización).

En la siguiente tabla se resumen las principales diferencias respecto al enfoque MVC con Thymeleaf que hemos utilizado hasta ahora:

| Aspecto | Web MVC (Thymeleaf) | API REST (JSON) |
| :--- | :--- | :--- |
| **Anotación del controlador** | `@Controller` | `@RestController` + `@RequestMapping("/api/...")` |
| **Qué devuelve cada método** | El nombre de una plantilla `.html` (`templates/`) | Datos directamente en formato JSON (o `ResponseEntity`) |
| **Cómo recibe los datos** | `@ModelAttribute` desde un `<form>` HTML | `@RequestBody` leyendo el JSON del cuerpo HTTP |
| **Verbos HTTP utilizados** | Solo `GET` y `POST` (limitación de los formularios HTML) | `GET` (leer), `POST` (crear), `PUT` (editar), `DELETE` (borrar) |
| **Gestión de errores / estado** | Redirección o vista `errorPlanta.html` | Códigos HTTP mediante `ResponseEntity` (`200`, `201`, `204`, `404`...) |

> **¿Qué es `ResponseEntity`?** Ya lo utilizamos en el Ejemplo 5 para devolver un archivo PDF con sus cabeceras. En una API REST, envolver la respuesta en `ResponseEntity<T>` nos permite controlar exactamente el **código de estado HTTP** que recibe el cliente:
> 
> * `200 OK`: La consulta o actualización ha ido bien (incluye el JSON en el cuerpo).
> * `201 Created`: Se ha creado un nuevo recurso correctamente (en peticiones `POST`).
> * `204 No Content`: La operación ha tenido éxito y no hace falta devolver cuerpo (muy habitual en `DELETE`).
> * `404 Not Found`: El identificador buscado no existe en la base de datos.

> **¿Cómo probaremos los endpoints?** Las rutas `GET` pueden consultarse directamente desde el navegador web, que mostrará el JSON devuelto. Sin embargo, para probar peticiones POST, PUT y DELETE enviando un cuerpo JSON desde el propio navegador utilizaremos `Swagger UI` integrado en nuestro proyecto (aunque en entornos profesionales también se usan clientes externos como Postman o curl).



<span class="mis_ejemplos">Ejemplo 6: API REST CRUD con Spring Boot y Spring Data MongoDB</span>

A continuación se describen los pasos para crear una `API REST` que accede a la base de datos `florabotanica` en nuestro servidor MongoDB dockerizado llamado `mongo-srv`.

Para este ejemplo utilizaremos la colección `plantas` de forma equivalente a los ejemplos anteriores. Un documento de ejemplo en `MongoDB` tendrá la siguiente estructura:

```json
{
  "_id": ObjectId("650c1f2b4c8a2e1d84f9a012"),
  "id_planta": 1,
  "nombre_comun": "Aloe",
  "nombre_cientifico": "Aloe vera",
  "stock": 30,
  "precio": 2.5,
  "foto": "aloe.jpg"
}
```



<span class="mi_sombreado">**EJ6 - PASO 1: Crear el proyecto**</span>

Accedemos a `Spring Initializr` desde la url [https://start.spring.io/](https://start.spring.io/), indicamos el nombre de la aplicación **`plantasMongo`**, las mismas opciones que en ejemplos anteriores y las dependencias siguientes:


* **Spring Web**
* **Spring Boot DevTools** *(opcional)*
* **Spring Data MongoDB**

<img class="con_borde" src="img/RA6/ej6-1.jpg" alt="ej6-1">


> **Nota:** En este proyecto no añadimos `Thymeleaf`, ya que no vamos a renderizar páginas HTML en el servidor sino devolver datos en formato JSON. La dependencia Spring Web ya incluye Jackson para realizar la conversión entre objetos Kotlin y JSON automáticamente.



<span class="mi_sombreado">**EJ6 - PASO 2: Añadir configuración de conexión a nuestra BD**</span>

Añadimos las siguientes líneas al archivo `application.properties` (en `src/main/resources/`) sustituye los datos si usaste otro usuario, contraseña o nombre de base de datos en el contenedor de MongoDB:

```properties
# ============================================
# CONEXIÓN A MONGODB
# ============================================
spring.mongodb.uri=mongodb://admin:hola01@127.0.0.1:27017/florabotanica?authSource=admin
```

> **Importante:** En Spring Boot 4.x las propiedades de conexión utilizan el prefijo spring.mongodb.* (en versiones 3.x anteriores se utilizaba spring.data.mongodb.uri). Como el usuario `admin` fue creado en la base de datos de autenticación `admin` del contenedor Docker, debemos indicar `?authSource=admin` al final de la URI para que valide correctamente las credenciales antes de acceder a florabotanica.


<span class="mi_sombreado">**EJ6 - PASO 3: Añadir modelo, repositorio y servicio**</span>

<span class="mi_h3">Modelo</span>

El **modelo** representa los documentos de la colección. Creamos el archivo `Planta.kt` dentro de la carpeta `src/main/kotlin/com/example/plantasMongo/model/` con el código siguiente:

```kotlin
package com.example.plantasMongo.model

import org.springframework.data.mongodb.core.mapping.Document

@Document(collection = "plantas")
data class Planta(
    var id_planta: Int = 0,
    var nombre_comun: String = "",
    var nombre_cientifico: String = "",
    var stock: Int = 0,
    var precio: Double = 0.0,
    var foto: String? = null // para aceptar nulos o documentos sin foto
)
```

**Explicación del código:**

- **`@Document(collection = "plantas")`**: Indica a Spring Data MongoDB que esta clase representa los documentos almacenados en la colección `plantas`.
- **Valores por defecto (`= 0`, `= ""`, `= null`)**: En MongoDB el esquema es flexible y algún documento antiguo podría no tener todos los campos (por ejemplo, carecer de `foto` o `precio`). Además, al recibir un JSON en una petición POST o PUT donde falte el campo id_planta (porque aún no existe o porque ya viene en la URL), Jackson podrá instanciar el objeto sin errores. 
- **¿Qué pasa con el campo `_id`?** En MongoDB todo documento tiene un `_id` (`ObjectId`), pero en nuestro modelo usamos `id_planta` como identificador de negocio para mantener el mismo funcionamiento que en los ejemplos anteriores. Si no declaramos ningún campo llamado `id` ni anotado con `@Id`, MongoDB genera el `_id` automáticamente al insertar y Spring lo ignora al mapear la clase `Planta`.


<span class="mi_h3">Repositorio</span>

El **repositorio** interactúa directamente con MongoDB mediante `MongoTemplate`. Creamos el archivo `PlantaRepository.kt` dentro de `src/main/kotlin/com/example/plantasMongo/repository/`:

```kotlin
package com.example.plantasMongo.repository

import com.example.plantasMongo.model.Planta
import org.springframework.data.domain.Sort
import org.springframework.data.mongodb.core.MongoTemplate
import org.springframework.data.mongodb.core.query.Criteria
import org.springframework.data.mongodb.core.query.Query
import org.springframework.data.mongodb.core.query.Update
import org.springframework.stereotype.Repository

@Repository
class PlantaRepository(private val mongoTemplate: MongoTemplate) {

    // 1. FIND ALL: Obtener todas las plantas ordenadas por id_planta
    fun leerPlantas(): MutableList<Planta> {
        val query = Query().with(Sort.by(Sort.Direction.ASC, "id_planta"))
        return mongoTemplate.find(query, Planta::class.java).toMutableList()
    }

    // 2. FIND ONE: Buscar por id_planta utilizando Criteria
    fun buscarPorID(id: Int): Planta? {
        val query = Query(Criteria.where("id_planta").`is`(id))
        return mongoTemplate.findOne(query, Planta::class.java)
    }

    // 3. INSERT: Crear una nueva planta calculando el siguiente id_planta
    fun crear(planta: Planta): Planta {
        val queryMax = Query().with(Sort.by(Sort.Direction.DESC, "id_planta")).limit(1)
        val ultima = mongoTemplate.findOne(queryMax, Planta::class.java)
        val nuevoId = (ultima?.id_planta ?: 0) + 1

        val nuevaPlanta = planta.copy(id_planta = nuevoId)
        return mongoTemplate.insert(nuevaPlanta)
    }

    // 4. UPDATE: Modificar una planta existente utilizando $set
    fun actualizar(planta: Planta): Long {
        val query = Query(Criteria.where("id_planta").`is`(planta.id_planta))
        val update = Update()
            .set("nombre_comun", planta.nombre_comun)
            .set("nombre_cientifico", planta.nombre_cientifico)
            .set("stock", planta.stock)
            .set("precio", planta.precio)
            .set("foto", planta.foto)

        val resultado = mongoTemplate.updateFirst(query, update, Planta::class.java)
        return resultado.modifiedCount
    }

    // 5. DELETE: Borrar por id_planta
    fun borrarPorId(id: Int): Long {
        val query = Query(Criteria.where("id_planta").`is`(id))
        val resultado = mongoTemplate.remove(query, Planta::class.java)
        return resultado.deletedCount
    }
}
```

**Explicación del código:**

- **``Criteria.where("id_planta").`is`(id)``**: Es el equivalente en Spring Data MongoDB a `Filters.eq("id_planta", id)`. En Kotlin, la palabra `is` es una palabra reservada del lenguaje, por lo que debe escribirse entre comillas invertidas (`` `is` ``).
- **Cálculo de `nuevoId` en `crear()`**: A diferencia de MySQL, MongoDB no dispone de columnas `AUTO_INCREMENT` para campos personalizados como `id_planta` (solo autogenera `_id`). Por ello ordenamos de forma descendente (`Sort.Direction.DESC`) con `.limit(1)` para obtener el mayor `id_planta` existente y sumarle `1`. Además, el método devuelve el objeto `Planta` recién insertado para poder retornarlo en la respuesta JSON del POST.
- **`Update().set(...)` y `updateFirst()`**: Aplica el operador `$set` de MongoDB sobre el primer documento que coincida con el filtro, modificando únicamente los campos indicados sin sobrescribir el documento completo (preservando `_id` u otros campos adicionales que pudiera tener el documento).


<span class="mi_h3">Servicio</span>

El **servicio** mantiene la misma arquitectura intermedia que en Spring JDBC, adaptando sus métodos a las operaciones REST. Creamos `PlantaService.kt` dentro de `src/main/kotlin/com/example/plantasMongo/service/`:

```kotlin
package com.example.plantasMongo.service

import com.example.plantasMongo.model.Planta
import com.example.plantasMongo.repository.PlantaRepository
import org.springframework.stereotype.Service

@Service
class PlantaService(private val repository: PlantaRepository) {

    fun listar(): List<Planta> = repository.leerPlantas()

    fun buscar(id: Int): Planta? = repository.buscarPorID(id)

    fun crear(planta: Planta): Planta = repository.crear(planta)

    fun actualizar(id: Int, planta: Planta): Planta? {
        // Comprobamos primero si existe la planta con ese ID
        val existente = repository.buscarPorID(id)
        return if (existente == null) {
            null
        } else {
            // Forzamos que el objeto tenga el id_planta recibido en la URL
            val plantaActualizada = planta.copy(id_planta = id)
            repository.actualizar(plantaActualizada)
            plantaActualizada
        }
    }

    fun borrar(id: Int): Boolean {
        return repository.borrarPorId(id) > 0
    }
}
```



**Explicación del código:**

- A diferencia de los ejemplos con formularios HTML (donde un único método guardar decidía si insertar o actualizar mirando si id_planta == 0), en una `API REST` tenemos operaciones separadas para POST (crear) y PUT (actualizar).

- En `actualizar(id, planta)` comprobamos primero si el documento existe `(buscarPorID(id))` y usamos `planta.copy(id_planta = id)`. Así garantizamos que, aunque el cliente envíe un JSON sin el campo id_planta, se actualice exactamente el recurso indicado en la ruta `/api/plantas/{id}` y podamos devolver el objeto actualizado o null si no existe.

- En `borrar(id)` devolvemos true si deletedCount > 0 o false si no había ninguna planta con ese ID.


<span class="mi_sombreado">**EJ6 - PASO 4: Añadir el controlador REST**</span>

Sustituimos el antiguo controlador web y todas las plantillas HTML de Thymeleaf por un único archivo `PlantaRestController.kt` dentro de `src/main/kotlin/com/example/plantasMongo/controller/`:


```kotlin
package com.example.plantasMongo.controller

import com.example.plantasMongo.model.Planta
import com.example.plantasMongo.service.PlantaService
import org.springframework.http.HttpStatus
import org.springframework.http.ResponseEntity
import org.springframework.web.bind.annotation.*

@RestController
@RequestMapping("/api/plantas")
class PlantaRestController(private val plantaService: PlantaService) {

    // 1. LISTAR TODAS (GET /api/plantas)
    @GetMapping
    fun listarPlantas(): List<Planta> {
        return plantaService.listar()
    }

    // 2. BUSCAR POR ID (GET /api/plantas/{id})
    @GetMapping("/{id}")
    fun verPlanta(@PathVariable id: Int): ResponseEntity<Planta> {
        val planta = plantaService.buscar(id)
        return if (planta == null) {
            ResponseEntity.notFound().build()
        } else {
            ResponseEntity.ok(planta)
        }
    }

    // 3. CREAR NUEVA PLANTA (POST /api/plantas)
    @PostMapping
    fun crearPlanta(@RequestBody planta: Planta): ResponseEntity<Planta> {
        val nuevaPlanta = plantaService.crear(planta)
        return ResponseEntity.status(HttpStatus.CREATED).body(nuevaPlanta)
    }

    // 4. ACTUALIZAR PLANTA EXISTENTE (PUT /api/plantas/{id})
    @PutMapping("/{id}")
    fun actualizarPlanta(
        @PathVariable id: Int,
        @RequestBody planta: Planta
    ): ResponseEntity<Planta> {
        val actualizada = plantaService.actualizar(id, planta)
        return if (actualizada == null) {
            ResponseEntity.notFound().build()
        } else {
            ResponseEntity.ok(actualizada)
        }
    }

    // 5. BORRAR PLANTA (DELETE /api/plantas/{id})
    @DeleteMapping("/{id}")
    fun borrarPlanta(@PathVariable id: Int): ResponseEntity<Void> {
        return if (plantaService.borrar(id)) {
            ResponseEntity.noContent().build()
        } else {
            ResponseEntity.notFound().build()
        }
    }
}
```


**Explicación del código:**

- **`@RestController`:** Indica a Spring que todos los métodos de esta clase escriben su valor de retorno directamente en el cuerpo de la respuesta HTTP (en formato JSON gracias a Jackson), sin buscar ninguna vista HTML.

- **`@RequestMapping("/api/plantas")`:** Define la ruta base para todos los métodos del controlador. Así, `@GetMapping("/{id}")` responde a `/api/plantas/{id}` y `@GetMapping` sin argumentos responde directamente a `/api/plantas`.

- **`@RequestBody`:** Extrae el documento JSON enviado en el cuerpo de la petición (POST o PUT) y lo convierte automáticamente en una instancia de `Planta`.

- **`ResponseEntity`:** Permite devolver tanto los datos JSON como el código de estado HTTP adecuado:

    - `ResponseEntity.ok(...)`: 200 OK con el JSON en el cuerpo.
    - `ResponseEntity.status(HttpStatus.CREATED).body(...)`: 201 Created con la planta recién creada (incluyendo su nuevo id_planta).
    - `ResponseEntity.noContent().build()`: 204 No Content tras borrar correctamente.
    - `ResponseEntity.notFound().build()`: 404 Not Found si el ID solicitado no existe.


> **Nota:** Fíjate en lo ligero y desacoplado que queda el servidor: no necesitamos carpeta templates/ ni el motor Thymeleaf. En el Paso 5 probaremos la API directamente con Swagger UI, y en el Paso 6 veremos cómo consumirla desde un sencillo index.html estático con JavaScript.



<span class="mi_sombreado">**EJ6 - PASO 5: Probar la API REST**</span>

Arrancamos la aplicación en IntelliJ y comprobamos que el servidor Tomcat se inicia en el puerto 8080.

<span class="mi_h3">Consultas GET desde el navegador</span>

Si abrimos el navegador y accedemos a [http://localhost:8080/api/plantas](http://localhost:8080/api/plantas) , el navegador mostrará directamente el array JSON con todas las plantas de MongoDB:

```json
[
  {
    "id_planta": 1,
    "nombre_comun": "Aloe",
    "nombre_cientifico": "Aloe vera",
    "stock": 30,
    "precio": 2.5,
    "foto": "aloe.jpg"
  },
  {
    "id_planta": 2,
    "nombre_comun": "Pino",
    "nombre_cientifico": "Pinus sylvestris",
    "stock": 50,
    "precio": 20.5,
    "foto": "pino.jpg"
  }
]
```

Si accedemos a [http://localhost:8080/api/plantas/1](http://localhost:8080/api/plantas/1) obtendremos el objeto JSON de esa planta (200 OK), mientras que si accedemos a un ID inexistente como [http://localhost:8080/api/plantas/999](http://localhost:8080/api/plantas/999) el servidor responderá con el código de estado 404 Not Found.


<span class="mi_h3">Probar POST, PUT y DELETE</span>

Como la barra de direcciones del navegador solo realiza peticiones GET, utilizaremos `Swagger UI` para probar todos los endpoints. El proceso es el siguiente:

**Añadir dependencia al `pom.xml`**

```
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>3.2.0</version>
</dependency>
```

> **Importante:** Después de pegar la dependencia, pulsa el icono de recargar Maven en IntelliJ (la M con flechas arriba a la derecha) para que descargue la librería.


**Arrancar la aplicación y abrir Swagger UI en el navegador**

Con la aplicación iniciada, abre en el navegador [http://localhost:8080/swagger-ui/index.html](http://http://localhost:8080/swagger-ui/index.html). Aparecerá una página con el bloque planta-rest-controller y dentro los 5 endpoints diferenciados por colores (GET en azul, POST en verde, PUT en naranja y DELETE en rojo).

<img class="con_borde" src="img/RA6/ej6-2.jpg" alt="ej6-2">

En Swagger UI la mecánica para probar los endpoints es siempre la misma: desplegar el endpoint > pulsar Try it out > rellenar datos > pulsar el botón azul Execute > revisar abajo Server response. A continuación se describen los pasos para probar los 5 endpoints:

- Listar todas (GET /api/plantas):

    - Haz clic en la barra azul GET /api/plantas. 
    - Haz clic en `Try it out` (arriba a la derecha del bloque) y después en `Execute`. 
    - Abajo verás Code: 200 y en Response body el array JSON con todas las plantas de MongoDB.

<img class="con_borde" src="img/RA6/ej6-3.jpg" alt="ej6-3">

- Buscar por ID (GET /api/plantas/{id})

    - Despliega GET /api/plantas/{id}
    - Haz clic en `Try it out`. 
    - En el campo de texto id * escribe 1 y haz clic en `Execute`.
    - Verás Code: 200 y el JSON de la planta 1. 

- Buscar por ID (GET /api/plantas/{id}) (Prueba de error) 

    - Despliega GET /api/plantas/{id}
    - Haz clic en `Try it out`.
    - En el campo de texto id * escribe 999 y haz clic en `Execute`.
    - Verás Code: 404.

- Crear nueva planta (POST /api/plantas)

    - Despliega la barra verde POST /api/plantas 
    - Haz clic en `Try it out`. Verás que Swagger rellena automáticamente un JSON de ejemplo en Request body leyendo tu data class Planta. Sustitúyelo por los datos reales (puedes borrar "id_planta" o dejarlo en 0, porque tu repositorio calcula el siguiente ID), por ejemplo estos:

        ```json
        {
          "nombre_comun": "Romero",
          "nombre_cientifico": "Salvia rosmarinus",
          "stock": 15,
          "precio": 6.50,
          "foto": "romero.jpg"
        }
        ```

    - Haz clic en `Execute`.
    - Verás Code: 201 y en el Response body la planta recién guardada con su nuevo id_planta (por ejemplo, 3).


- Actualizar planta (PUT /api/plantas/{id})

    - Despliega la barra naranja PUT /api/plantas/{id} 
    - Haz clic en `Try it out`. 
    - En el campo id * escribe el ID que quieras editar (por ejemplo 3). 
    - En Request body pega el JSON modificado, por ejemplo:

        ```json
        {
          "nombre_comun": "Romero Ecológico",
          "nombre_cientifico": "Salvia rosmarinus",
          "stock": 25,
          "precio": 7.20,
          "foto": "romero.jpg"
        }
        ```

    - Pulsa Execute y verás Code: 200 y el JSON actualizado.


- Borrar planta (DELETE /api/plantas/{id})

    - Despliega la barra roja DELETE /api/plantas/{id} 
    - Haz clic en `Try it out`. 
    - En el campo id * escribe 3
    - Haz clic en `Execute`. 
    - Verás Code: 204 (sin cuerpo, borrado correcto). Si vuelves a pulsar Execute otra vez sobre el mismo 3, responderá Code: 404.



<span class="mi_sombreado">**EJ6 - PASO 6: Interfaz web estática consumiendo la API REST**</span>

Para comprobar cómo un cliente web consume nuestra API REST sin utilizar Thymeleaf, vamos a crear cuatro páginas HTML estáticas dentro de `src/main/resources/static/`. Spring Boot las servirá directamente en la raíz del servidor y cada una usará **`fetch()`** para comunicarse mediante JSON con `PlantaRestController`.

> **Opcional (fotos):** Si quieres que en la vista de detalle se muestre la fotografía de cada planta, copia la carpeta `fotos/` dentro de `src/main/resources/static/` igual que en los ejemplos anteriores.


<span class="mi_h3">Página de inicio</span>

Creamos `src/main/resources/static/index.html` con la portada de bienvenida:

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bienvenido - Botánica (MongoDB)</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light d-flex align-items-center justify-content-center" style="min-height: 100vh;">

<div class="container text-center py-5">
    <div class="row justify-content-center">
        <div class="col-md-8 col-lg-6">
            <div class="display-1 text-success mb-4">🌿</div>
            <h1 class="fw-bold mb-3">Botánica (API REST)</h1>
            <p class="fs-5 text-muted mb-5">
                Aplicación web conectada a MongoDB mediante una API REST que utiliza <code>fetch()</code> para acceder a
                los datos en formato JSON.
            </p>
            <div class="d-grid gap-3 col-8 mx-auto">
                <a href="/plantas.html" class="btn btn-info btn-lg shadow-sm py-3">CRUD Plantas</a>
            </div>
        </div>
    </div>
</div>

</body>
</html>
```

<img class="con_borde" src="img/RA6/ej6-4.jpg" alt="ej6-4">


<span class="mi_h3">Lista de plantas</span>

Creamos `src/main/resources/static/plantas.html`. Al cargarse, llama a GET `/api/plantas` para rellenar la tabla y permite eliminar plantas llamando a DELETE `/api/plantas/{id}`:

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Catálogo de plantas MongoDB (API REST)</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light">

<div class="container mt-5">

    <div class="d-flex justify-content-between align-items-center mb-4">
        <h1 class="text-info fw-bold">Catálogo de plantas MongoDB</h1>
    </div>

    <div id="contenedorTabla" class="table-responsive d-none">
        <table class="table table-striped table-hover align-middle shadow-sm bg-white rounded">
            <thead class="table-info">
            <tr>
                <th>ID</th>
                <th>Nombre común</th>
                <th>Nombre científico</th>
                <th class="text-center">Acciones</th>
            </tr>
            </thead>
            <tbody id="cuerpoTabla"></tbody>
        </table>
    </div>

    <div id="sinPlantas" class="alert alert-warning text-center shadow-sm d-none">
        No se han encontrado plantas registradas en el sistema.
    </div>

    <div class="text-start mt-4">
        <a href="/" class="btn btn-outline-secondary">Volver al inicio</a>
        <a href="/formPlanta.html" class="btn btn-info">Agregar nueva planta</a>
    </div>
</div>

<script>
    // 1. Al abrir la página, pedimos el listado JSON a la API REST
    document.addEventListener("DOMContentLoaded", cargarPlantas);

    async function cargarPlantas() {
        const respuesta = await fetch("/api/plantas");
        const plantas = await respuesta.json();

        const cuerpo = document.getElementById("cuerpoTabla");
        const contenedorTabla = document.getElementById("contenedorTabla");
        const sinPlantas = document.getElementById("sinPlantas");

        cuerpo.innerHTML = "";

        if (plantas.length === 0) {
            contenedorTabla.classList.add("d-none");
            sinPlantas.classList.remove("d-none");
        } else {
            sinPlantas.classList.add("d-none");
            contenedorTabla.classList.remove("d-none");

            plantas.forEach(p => {
                const tr = document.createElement("tr");
                tr.innerHTML = `
                    <td class="col-id"></td>
                    <td class="col-comun"></td>
                    <td class="col-cientifico"></td>
                    <td class="text-center">
                        <a href="/detallePlanta.html?id=${p.id_planta}" class="btn btn-outline-secondary btn-sm">Detalles</a>
                        <a href="/formPlanta.html?id=${p.id_planta}" class="btn btn-outline-secondary btn-sm">Editar</a>
                        <button class="btn btn-outline-secondary btn-sm btn-borrar">Borrar</button>
                    </td>
                `;
                tr.querySelector(".col-id").textContent = p.id_planta;
                tr.querySelector(".col-comun").textContent = p.nombre_comun;
                tr.querySelector(".col-cientifico").textContent = p.nombre_cientifico;
                tr.querySelector(".btn-borrar").onclick = () => borrarPlanta(p.id_planta, p.nombre_comun);

                cuerpo.appendChild(tr);
            });
        }
    }

    // 2. Petición DELETE al pulsar "Borrar"
    async function borrarPlanta(id, nombre) {
        if (confirm(`¿Estás seguro de borrar "${nombre}"?`)) {
            const respuesta = await fetch(`/api/plantas/${id}`, { method: "DELETE" });
            if (respuesta.ok) {
                cargarPlantas(); // Recargamos la tabla sin recargar la página entera
            } else {
                alert(`No se pudo borrar la planta (HTTP ${respuesta.status})`);
            }
        }
    }
</script>

</body>
</html>
```

<img class="con_borde" src="img/RA6/ej6-5.jpg" alt="ej6-5">



<span class="mi_h3">Detalle de una planta</span>

Creamos `src/main/resources/static/detallePlanta.html`. Lee el parámetro `?id=...` de la URL y consulta GET `/api/plantas/{id}`:

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Detalles de la planta</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light">

<div class="container mt-5" style="max-width: 500px;">

    <!-- Tarjeta con los datos de la planta -->
    <div id="tarjetaPlanta" class="card shadow-sm border-0 text-center d-none">
        <img id="fotoPlanta" src="" alt="Foto" class="img-fluid rounded mb-4 d-none"
             style="max-height: 250px;" onerror="this.classList.add('d-none')">
        <div class="card-body p-4">
            <h1 id="nombreComun" class="text-info fw-bold mb-3"></h1>
            <p class="text-muted fs-5">
                <strong>Nombre científico:</strong> <span id="nombreCientifico"></span><br>
                <strong>Stock:</strong> <span id="stock"></span><br>
                <strong>Precio:</strong> <span id="precio"></span> €
            </p>
            <hr>
            <div class="d-flex justify-content-around mt-4">
                <a href="/plantas.html" class="btn btn-outline-secondary">Volver al listado</a>
                <a id="btnEditar" href="#" class="btn btn-info">Editar</a>
            </div>
        </div>
    </div>

    <!-- Aviso en caso de error (HTTP 404) -->
    <div id="cajaError" class="alert alert-danger shadow-sm d-none">
        <h4>Error</h4>
        <p>La planta que estás buscando no existe.</p>
        <a href="/plantas.html" class="btn btn-outline-danger btn-sm">Volver a la lista de plantas</a>
    </div>

</div>

<script>
    document.addEventListener("DOMContentLoaded", async () => {
        const id = new URLSearchParams(window.location.search).get("id");
        if (!id) {
            document.getElementById("cajaError").classList.remove("d-none");
        } else {
            const respuesta = await fetch(`/api/plantas/${id}`);
            if (!respuesta.ok) {
                document.getElementById("cajaError").classList.remove("d-none");
            } else {
                const planta = await respuesta.json();
                document.getElementById("nombreComun").textContent = planta.nombre_comun;
                document.getElementById("nombreCientifico").textContent = planta.nombre_cientifico;
                document.getElementById("stock").textContent = planta.stock;
                document.getElementById("precio").textContent = Number(planta.precio).toFixed(2);
                document.getElementById("btnEditar").href = `/formPlanta.html?id=${planta.id_planta}`;

                if (planta.foto) {
                    const img = document.getElementById("fotoPlanta");
                    img.src = `/fotos/${planta.foto}`;
                    img.classList.remove("d-none");
                }

                document.getElementById("tarjetaPlanta").classList.remove("d-none");
            }
        }
    });
</script>

</body>
</html>
```

<img class="con_borde" src="img/RA6/ej6-6.jpg" alt="ej6-6">


Si la API devuelve `404`, muestra el aviso de error directamente en la página:

<img class="con_borde" src="img/RA6/ej6-9.jpg" alt="ej6-9">





<span class="mi_h3">Formulario nueva / modificación</span>

Creamos `src/main/resources/static/formPlanta.html`. Sirve tanto para crear (POST `/api/plantas`) como para editar (PUT `/api/plantas/{id}`), comprobando si viene un `?id=...` en la URL:

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title id="tituloPagina">Nueva Planta</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light">

<div class="container mt-5" style="max-width: 600px;">
    <div class="card shadow-sm border-0">
        <div class="card-header bg-info text-white">
            <h3 class="mb-0" id="tituloForm">Nueva Planta</h3>
        </div>
        <div class="card-body p-4">
            <form id="formPlanta">
                <div class="mb-3">
                    <label for="nombre_comun" class="form-label fw-bold">Nombre común:</label>
                    <input type="text" id="nombre_comun" class="form-control" required>
                </div>

                <div class="mb-3">
                    <label for="nombre_cientifico" class="form-label fw-bold">Nombre científico:</label>
                    <input type="text" id="nombre_cientifico" class="form-control" required>
                </div>

                <div class="mb-3">
                    <label for="stock" class="form-label fw-bold">Stock:</label>
                    <input type="number" id="stock" class="form-control" min="0" value="0" required>
                </div>

                <div class="mb-3">
                    <label for="precio" class="form-label fw-bold">Precio (€):</label>
                    <input type="number" id="precio" class="form-control" step="0.01" min="0" value="0" required>
                </div>

                <div class="mb-3">
                    <label for="foto" class="form-label fw-bold">Nombre Foto (ej: aloe.jpg):</label>
                    <input type="text" id="foto" class="form-control">
                </div>

                <div class="d-flex justify-content-between">
                    <a href="/plantas.html" class="btn btn-secondary">Cancelar</a>
                    <button type="submit" class="btn btn-info">Guardar</button>
                </div>
            </form>
        </div>
    </div>
</div>

<script>
    const id = new URLSearchParams(window.location.search).get("id");

    // Si llega un ?id=..., estamos en modo Edición: cargamos los datos actuales
    document.addEventListener("DOMContentLoaded", async () => {
        if (id) {
            document.getElementById("tituloPagina").textContent = "Editar Planta";
            document.getElementById("tituloForm").textContent = "Editar Planta";

            const respuesta = await fetch(`/api/plantas/${id}`);
            if (!respuesta.ok) {
                window.location.href = "/plantas.html";
            } else {
                const planta = await respuesta.json();
                document.getElementById("nombre_comun").value = planta.nombre_comun;
                document.getElementById("nombre_cientifico").value = planta.nombre_cientifico;
                document.getElementById("stock").value = planta.stock;
                document.getElementById("precio").value = planta.precio;
                document.getElementById("foto").value = planta.foto ?? "";
            }
        }
    });

    // Al enviar el formulario, mandamos POST (crear) o PUT (editar) en formato JSON
    document.getElementById("formPlanta").addEventListener("submit", async (e) => {
        e.preventDefault();

        const fotoTexto = document.getElementById("foto").value.trim();
        const planta = {
            nombre_comun: document.getElementById("nombre_comun").value.trim(),
            nombre_cientifico: document.getElementById("nombre_cientifico").value.trim(),
            stock: Number(document.getElementById("stock").value),
            precio: Number(document.getElementById("precio").value),
            foto: fotoTexto === "" ? null : fotoTexto
        };

        const url = id ? `/api/plantas/${id}` : "/api/plantas";
        const metodo = id ? "PUT" : "POST";

        const respuesta = await fetch(url, {
            method: metodo,
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify(planta)
        });

        if (respuesta.ok) {
            window.location.href = "/plantas.html";
        } else {
            alert(`Error al guardar la planta (HTTP ${respuesta.status})`);
        }
    });
</script>

</body>
</html>
```

<img class="con_borde" src="img/RA6/ej6-7.jpg" alt="ej6-7">

<img class="con_borde" src="img/RA6/ej6-8.jpg" alt="ej6-8">




**Explicación de los cambios respecto a Thymeleaf:**

- Misma estructura de vistas, distinta tecnología: Tenemos las mismas 4 páginas que en los ejemplos 2 y 3, pero ahora son archivos estáticos en `static/` en lugar de plantillas en `templates/`. 
- Lectura de parámetros con `URLSearchParams`: Como no hay un controlador web que devuelva vistas con `@PathVariable`, pasamos el identificador en la URL (`detallePlanta.html?id=1, formPlanta.html?id=1)` y JavaScript lo extrae con new `URLSearchParams(window.location.search).get("id")`. 
- Comunicación JSON con `fetch()`: Cada página pide o envía los datos en formato `JSON` a `/api/plantas`. Al enviar el formulario con POST o PUT, añadimos la cabecera `"Content-Type": "application/json"` y convertimos el objeto con `JSON.stringify(planta)` para que Spring Boot lo reciba mediante @RequestBody.




!!! success "Prueba y analiza el ejemplo"

    1. Asegúrate de que tu contenedor Docker `mongo-srv` está arrancado y contiene la base de datos `florabotanica`.
    2. Ejecuta la aplicación Spring Boot y prueba los 5 endpoints (GET, GET /{id}, POST, PUT, DELETE) utilizando `Swagger UI` en tu navegador.
    3. Verifica desde mongosh (db.plantas.find()) que las plantas creadas, modificadas o borradas mediante la API REST han persistido en MongoDB con su _id generado automáticamente.
    4. Comprueba también que las altas/bajas/ediciones hechas desde [http://localhost:8080](http://localhost:8080) se reflejan tanto en Swagger como en mongosh.



<span class="mis_ejemplos">Ejemplo 7: Facturas con agregación e informe PDF</span>

En este ejemplo cruzaremos información de varias colecciones utilizando **pipelines de agregación** (`$match`, `$lookup`, `$unwind`, `$project`) para exponer los datos en nuestra **API REST** y generar la factura en **PDF**.

Recuerda que, además de la colección `plantas`, en nuestra base de datos `florabotanica` tenemos la colección `facturas`, cuyos documentos tienen la siguiente estructura:

| Campo | Tipo |
| :--- | :--- |
| `fecha` | String (formato `YYYY-MM-DD`) |
| `id_factura` | Integer |
| `id_planta` | Integer |
| `precio` | Integer / Double |
| `cantidad` | Integer |

Vamos a ampliar el proyecto `plantasMongo` con:

1. Dos endpoints JSON con los resúmenes y el detalle completo de cada factura (líneas cruzadas con `plantas`, subtotal, IVA y total).
2. Un endpoint que genere y descargue la **factura en formato PDF** usando **OpenPDF**.
3. Una pantalla estática `facturas.html` que consuma estos endpoints mediante `fetch()`.


<span class="mi_sombreado">**EJ7 - PASO 1: Añadir la dependencia de OpenPDF**</span>

Añadimos la librería **OpenPDF** dentro del bloque `<dependencies>` de nuestro `pom.xml` (y pulsamos el icono de **recargar Maven** en IntelliJ):

```xml
<dependency>
    <groupId>com.github.librepdf</groupId>
    <artifactId>openpdf</artifactId>
    <version>1.3.40</version>
</dependency>
```


<span class="mi_sombreado">**EJ7 - PASO 2: Añadir los modelos necesarios**</span>

Dentro de `src/main/kotlin/com/example/plantasMongo/model/` creamos los tres archivos siguientes:

**FacturaResumen.kt (representa cada factura única con su fecha):**
    
```kotlin
package com.example.plantasMongo.model

data class FacturaResumen(
    val id_factura: Int,
    val fecha: String
)
```

**LineaFactura.kt (representa cada línea de una factura):**

```kotlin
package com.example.plantasMongo.model

data class LineaFactura(
    val nombrePlanta: String,
    val cantidad: Int,
    val precio: Double,
    val subtotal: Double
)
```

**FacturaDetalle.kt (para devolver en un único objeto JSON la cabecera de la factura, sus líneas y los totales calculados):**

```kotlin
package com.example.plantasMongo.model

data class FacturaDetalle(
    val id_factura: Int,
    val fecha: String,
    val lineas: List<LineaFactura>,
    val totalFactura: Double,
    val totalIVA: Double,
    val totalConIVA: Double
)
```

<span class="mi_sombreado">**EJ7 - PASO 3: Añadir el repositorio, los servicios y el controlador REST**</span>

<span class="mi_h3">Repositorio</span>

Creamos `FacturaRepository.kt` dentro de `src/main/kotlin/com/example/plantasMongo/repository/` utilizando la clase `Aggregation` de `Spring Data MongoDB`:

```kotlin
package com.example.plantasMongo.repository

import com.example.plantasMongo.model.FacturaResumen
import com.example.plantasMongo.model.LineaFactura
import org.springframework.data.domain.Sort
import org.springframework.data.mongodb.core.MongoTemplate
import org.springframework.data.mongodb.core.aggregation.Aggregation
import org.springframework.data.mongodb.core.aggregation.ArithmeticOperators
import org.springframework.data.mongodb.core.query.Criteria
import org.springframework.data.mongodb.core.query.Query
import org.springframework.stereotype.Repository

@Repository
class FacturaRepository(private val mongoTemplate: MongoTemplate) {

    // 1. Obtener listado único de facturas ($group + $project + $sort)
    fun leerFacturas(): List<FacturaResumen> {
        val aggregation = Aggregation.newAggregation(
            Aggregation.group("id_factura").first("fecha").`as`("fecha"),
            Aggregation.project("fecha")
                .and("_id").`as`("id_factura")
                .andExclude("_id"),
            Aggregation.sort(Sort.Direction.ASC, "id_factura")
        )
        return mongoTemplate
            .aggregate(aggregation, "facturas", FacturaResumen::class.java)
            .mappedResults
    }

    // 2. Consulta equivalente al JOIN mediante $match, $lookup, $unwind y $project
    fun lineasPorFactura(idFactura: Int): List<LineaFactura> {
        val aggregation = Aggregation.newAggregation(
            Aggregation.match(Criteria.where("id_factura").`is`(idFactura)),
            Aggregation.lookup("plantas", "id_planta", "id_planta", "planta"),
            Aggregation.unwind("planta"),
            Aggregation.project("cantidad", "precio")
                .and("planta.nombre_comun").`as`("nombrePlanta")
                .and(ArithmeticOperators.Multiply.valueOf("precio").multiplyBy("cantidad")).`as`("subtotal")
        )
        return mongoTemplate
            .aggregate(aggregation, "facturas", LineaFactura::class.java)
            .mappedResults
    }

    // 3. Obtener la fecha de una factura concreta
    fun fechaFactura(idFactura: Int): String {
        val query = Query(Criteria.where("id_factura").`is`(idFactura))
        return mongoTemplate.findOne(query, FacturaResumen::class.java, "facturas")?.fecha ?: ""
    }
}
```


Explicación del código:

- `Aggregation.newAggregation(...)`: Construye la tubería (pipeline) de etapas de MongoDB de forma tipada y legible en Kotlin. 
- `Aggregation.group("id_factura")`: Agrupa las líneas repetidas de una misma factura para obtener una sola entrada por id_factura con su fecha. 
- `Aggregation.lookup(...) y Aggregation.unwind(...)`: Cruza facturas con plantas por id_planta y desenrolla el array resultante en un subdocumento planta para poder acceder a `planta.nombre_comun`. 
- `ArithmeticOperators.Multiply`: Equivale al operador `$multiply` de MongoDB para calcular el subtotal directamente en el servidor. Además, `MongoTemplate` convierte automáticamente resultados enteros o decimales al tipo Double de LineaFactura.

 


<span class="mi_h3">Servicios</span>

**Servicio de facturas**

Creamos `FacturaService.kt` en `src/main/kotlin/com/example/plantasMongo/service/`. Aquí calculamos los totales e IVA (lógica de negocio) y devolvemos null si la factura no tiene líneas:

```kotlin
package com.example.plantasMongo.service

import com.example.plantasMongo.model.FacturaDetalle
import com.example.plantasMongo.model.FacturaResumen
import com.example.plantasMongo.repository.FacturaRepository
import org.springframework.stereotype.Service

@Service
class FacturaService(private val repository: FacturaRepository) {

    fun listarFacturas(): List<FacturaResumen> = repository.leerFacturas()

    fun obtenerDetalleFactura(idFactura: Int): FacturaDetalle? {
        val lineas = repository.lineasPorFactura(idFactura)
        return if (lineas.isEmpty()) {
            null
        } else {
            val fecha = repository.fechaFactura(idFactura)
            val totalFactura = lineas.sumOf { it.subtotal }
            val totalIVA = totalFactura * 0.21
            val totalConIVA = totalFactura + totalIVA

            FacturaDetalle(
                id_factura = idFactura,
                fecha = fecha,
                lineas = lineas,
                totalFactura = totalFactura,
                totalIVA = totalIVA,
                totalConIVA = totalConIVA
            )
        }
    }
}
```

**Servicio generador de PDF**

Creamos `FacturaPdfService.kt` en `src/main/kotlin/com/example/plantasMongo/service/` reutilizando la estructura de OpenPDF del Ejemplo 5 (si quieres que aparezca el logotipo en la cabecera del PDF, asegúrate de tener logo.jpg dentro de `src/main/resources/static/fotos/`).

```kotlin
package com.example.plantasMongo.service

import com.example.plantasMongo.model.LineaFactura
import com.lowagie.text.*
import com.lowagie.text.pdf.PdfPCell
import com.lowagie.text.pdf.PdfPTable
import com.lowagie.text.pdf.PdfWriter
import org.springframework.core.io.ClassPathResource
import org.springframework.stereotype.Service
import java.awt.Color
import java.io.ByteArrayInputStream
import java.io.ByteArrayOutputStream

@Service
class FacturaPdfService {

    fun generarPdfFactura(idFactura: Int, fecha: String, lineas: List<LineaFactura>): ByteArrayInputStream {
        val document = Document(PageSize.A4)
        val out = ByteArrayOutputStream()

        try {
            PdfWriter.getInstance(document, out)
            document.open()

            // 1. FUENTES Y COLORES
            val fuenteTitulo = FontFactory.getFont(FontFactory.HELVETICA_BOLD, 18f, Color(13, 202, 240))
            val fuenteSubtitulo = FontFactory.getFont(FontFactory.HELVETICA, 11f, Color.DARK_GRAY)
            val fuenteCabecera = FontFactory.getFont(FontFactory.HELVETICA_BOLD, 10f, Color.WHITE)
            val fuenteCelda = FontFactory.getFont(FontFactory.HELVETICA, 9f, Color.BLACK)

            // 2. ENCABEZADO CON IMAGEN + TÍTULO
            val tablaCabecera = PdfPTable(2)
            tablaCabecera.widthPercentage = 100f
            tablaCabecera.setWidths(floatArrayOf(1.2f, 4f))
            tablaCabecera.setSpacingAfter(15f)

            val celdaImagen = PdfPCell()
            celdaImagen.border = Rectangle.NO_BORDER
            celdaImagen.verticalAlignment = Element.ALIGN_MIDDLE
            try {
                val recursoImagen = ClassPathResource("static/fotos/logo.jpg")
                val logo = Image.getInstance(recursoImagen.inputStream.readAllBytes())
                logo.scaleToFit(70f, 70f)
                celdaImagen.addElement(logo)
            } catch (_: Exception) {
                // Si no encuentra el logo, deja la celda vacía
            }
            tablaCabecera.addCell(celdaImagen)

            val celdaTitulo = PdfPCell()
            celdaTitulo.border = Rectangle.NO_BORDER
            celdaTitulo.verticalAlignment = Element.ALIGN_MIDDLE
            celdaTitulo.addElement(Paragraph("FACTURA DE VENTA", fuenteTitulo))
            val subtitulo = Paragraph("Factura Nº: $idFactura  Fecha: $fecha", fuenteSubtitulo)
            subtitulo.spacingBefore = 4f
            celdaTitulo.addElement(subtitulo)
            tablaCabecera.addCell(celdaTitulo)
            document.add(tablaCabecera)

            // 3. TABLA CON 4 COLUMNAS
            val tabla = PdfPTable(4)
            tabla.widthPercentage = 100f
            tabla.setWidths(floatArrayOf(3f, 1.2f, 1.5f, 1.5f))

            val columnas = listOf(
                "Planta" to Element.ALIGN_LEFT,
                "Cantidad" to Element.ALIGN_RIGHT,
                "Precio" to Element.ALIGN_RIGHT,
                "Subtotal" to Element.ALIGN_RIGHT
            )
            val colorCabecera = Color(13, 202, 240)
            for ((nombreColumna, alineacion) in columnas) {
                val celda = PdfPCell(Phrase(nombreColumna, fuenteCabecera))
                celda.backgroundColor = colorCabecera
                celda.horizontalAlignment = alineacion
                celda.verticalAlignment = Element.ALIGN_MIDDLE
                celda.setPadding(6f)
                tabla.addCell(celda)
            }

            // 4. INSERTAR LAS LÍNEAS
            var totalFactura = 0.0
            for (item in lineas) {
                tabla.addCell(PdfPCell(Phrase(item.nombrePlanta, fuenteCelda)))

                val celdaCant = PdfPCell(Phrase(item.cantidad.toString(), fuenteCelda))
                celdaCant.horizontalAlignment = Element.ALIGN_RIGHT
                celdaCant.setPadding(5f)
                tabla.addCell(celdaCant)

                val celdaPrecio = PdfPCell(Phrase(String.format("%.2f €", item.precio), fuenteCelda))
                celdaPrecio.horizontalAlignment = Element.ALIGN_RIGHT
                celdaPrecio.setPadding(5f)
                tabla.addCell(celdaPrecio)

                val celdaSubtotal = PdfPCell(Phrase(String.format("%.2f €", item.subtotal), fuenteCelda))
                celdaSubtotal.horizontalAlignment = Element.ALIGN_RIGHT
                celdaSubtotal.setPadding(5f)
                tabla.addCell(celdaSubtotal)

                totalFactura += item.subtotal
            }
            document.add(tabla)

            // 5. TOTALES AL PIE
            val iva = totalFactura * 0.21
            val totalConIva = totalFactura + iva

            val pTotal = Paragraph("\nSubtotal: ${String.format("%.2f €", totalFactura)}", fuenteSubtitulo)
            pTotal.alignment = Element.ALIGN_RIGHT
            document.add(pTotal)

            val pIva = Paragraph("IVA (21%): ${String.format("%.2f €", iva)}", fuenteSubtitulo)
            pIva.alignment = Element.ALIGN_RIGHT
            document.add(pIva)

            val pFinal = Paragraph(
                "TOTAL CON IVA: ${String.format("%.2f €", totalConIva)}",
                FontFactory.getFont(FontFactory.HELVETICA_BOLD, 12f, Color(13, 202, 240))
            )
            pFinal.alignment = Element.ALIGN_RIGHT
            document.add(pFinal)

            document.close()
        } catch (e: Exception) {
            e.printStackTrace()
        }

        return ByteArrayInputStream(out.toByteArray())
    }
}
```


<span class="mi_h3">Controlador</span>

Creamos `FacturaRestController.kt` en `src/main/kotlin/com/example/plantasMongo/controller/` agrupando tanto la consulta JSON como la descarga del informe PDF:

```kotlin
package com.example.plantasMongo.controller

import com.example.plantasMongo.model.FacturaDetalle
import com.example.plantasMongo.model.FacturaResumen
import com.example.plantasMongo.service.FacturaPdfService
import com.example.plantasMongo.service.FacturaService
import org.springframework.core.io.InputStreamResource
import org.springframework.http.HttpHeaders
import org.springframework.http.MediaType
import org.springframework.http.ResponseEntity
import org.springframework.web.bind.annotation.GetMapping
import org.springframework.web.bind.annotation.PathVariable
import org.springframework.web.bind.annotation.RequestMapping
import org.springframework.web.bind.annotation.RestController

@RestController
@RequestMapping("/api/facturas")
class FacturaRestController(
    private val facturaService: FacturaService,
    private val pdfService: FacturaPdfService
) {

    // 1. LISTADO DE FACTURAS (GET /api/facturas)
    @GetMapping
    fun listarFacturas(): List<FacturaResumen> {
        return facturaService.listarFacturas()
    }

    // 2. DETALLE COMPLETO DE UNA FACTURA EN JSON (GET /api/facturas/{id})
    @GetMapping("/{id}")
    fun verFactura(@PathVariable id: Int): ResponseEntity<FacturaDetalle> {
        val detalle = facturaService.obtenerDetalleFactura(id)
        return if (detalle == null) {
            ResponseEntity.notFound().build()
        } else {
            ResponseEntity.ok(detalle)
        }
    }

    // 3. INFORME PDF DE LA FACTURA (GET /api/facturas/{id}/informe-pdf)
    @GetMapping("/{id}/informe-pdf", produces = [MediaType.APPLICATION_PDF_VALUE])
    fun descargarPdfFactura(@PathVariable id: Int): ResponseEntity<InputStreamResource> {
        val detalle = facturaService.obtenerDetalleFactura(id)
        return if (detalle == null) {
            ResponseEntity.notFound().build()
        } else {
            val pdfStream = pdfService.generarPdfFactura(
                detalle.id_factura,
                detalle.fecha,
                detalle.lineas
            )

            val headers = HttpHeaders()
            headers.add("Content-Disposition", "attachment; filename=factura_$id.pdf")

            ResponseEntity
                .ok()
                .headers(headers)
                .contentType(MediaType.APPLICATION_PDF)
                .body(InputStreamResource(pdfStream))
        }
    }
}
```

<span class="mi_sombreado">**EJ7 - PASO 4: Probar los endpoints en Swagger UI**</span>

Arrancamos la aplicación, accedemos a [http://localhost:8080/swagger-ui/index.html](http://http://localhost:8080/swagger-ui/index.html) y vemos un segundo bloque llamado `factura-rest-controller` con los 3 endpoints:

<img class="con_borde" src="img/RA6/ej7-1.jpg" alt="ej7-1">

- GET `/api/facturas`: Devuelve el array JSON con los números y fechas de todas las facturas disponibles.
- GET `/api/facturas/{id}`: Si se introduce un ID inexistente (como 999), responderá 404 Not Found. Si se introduce un ID existente (por ejemplo 2), devuelve un JSON anidado con las líneas cruzadas desde plantas y los totales calculados (200 OK):

    ```json
    {
      "id_factura": 2,
      "fecha": "2025-11-28",
      "lineas": [
        { "nombrePlanta": "Pino", "cantidad": 1, "precio": 35.0, "subtotal": 35.0 },
        { "nombrePlanta": "Lavanda", "cantidad": 2, "precio": 9.0, "subtotal": 18.0 }
      ],
      "totalFactura": 53.0,
      "totalIVA": 11.13,
      "totalConIVA": 64.13
    }
    ```

- GET `/api/facturas/{id}/informe-pdf`: Al pulsar Try it out > Execute con un ID válido, Swagger UI mostrará directamente un enlace Download file en el apartado Response body para descargar el archivo factura_X.pdf.



<span class="mi_sombreado">**EJ7 - PASO 5: Añadir la vista estática**</span>


Por último, ampliamos nuestra interfaz web estática creando el archivo `facturas.html` dentro de `src/main/resources/static/`. Esta página rellena una tabla con todas las facturas mediante `fetch("/api/facturas")`, consulta la factura seleccionada con `fetch("/api/facturas/" + id)` y enlaza el botón de descarga al endpoint del PDF:


```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Consulta de Facturas (MongoDB)</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light">

<div class="container mt-5">
    <!-- Encabezado -->
    <div class="d-flex justify-content-between align-items-center mb-4">
        <h1 class="text-info fw-bold">Facturas</h1>
    </div>

    <!-- Tabla con todas las facturas -->
    <div id="contenedorFacturas" class="table-responsive mb-5 d-none">
        <table class="table table-striped table-hover align-middle shadow-sm bg-white rounded">
            <thead class="table-info">
            <tr>
                <th>Nº Factura</th>
                <th>Fecha</th>
                <th class="text-center">Acciones</th>
            </tr>
            </thead>
            <tbody id="cuerpoFacturas"></tbody>
        </table>
    </div>

    <!-- Aviso si no hay facturas -->
    <div id="sinFacturas" class="alert alert-warning text-center shadow-sm mb-5 d-none">
        No se han encontrado facturas registradas en el sistema.
    </div>

    <!-- Detalle de la factura seleccionada -->
    <div id="resultadoFactura" class="d-none">
        <h4 id="tituloDetalle" class="text-info fw-bold mb-3"></h4>

        <div class="table-responsive">
            <table class="table table-striped table-hover shadow-sm bg-white rounded align-middle">
                <thead class="table-info">
                <tr>
                    <th>Planta</th>
                    <th class="text-end">Cantidad</th>
                    <th class="text-end">Precio</th>
                    <th class="text-end">Subtotal</th>
                </tr>
                </thead>
                <tbody id="cuerpoLineas"></tbody>
                <tfoot class="table-light">
                <tr>
                    <td colspan="3" class="text-end fw-bold">TOTAL:</td>
                    <td id="totalFactura" class="text-end fw-bold">0.00 €</td>
                </tr>
                <tr>
                    <td colspan="3" class="text-end fw-bold">IVA (21%):</td>
                    <td id="totalIVA" class="text-end">0.00 €</td>
                </tr>
                <tr class="table-info">
                    <td colspan="3" class="text-end fw-bold">TOTAL CON IVA:</td>
                    <td id="totalConIVA" class="text-end fw-bold">0.00 €</td>
                </tr>
                </tfoot>
            </table>
        </div>

        <!-- Botón para descargar el PDF desde el endpoint REST -->
        <div class="d-flex justify-content-end mb-4">
            <a id="btnPdf" href="#" class="btn btn-info shadow-sm">
                Generar Informe PDF
            </a>
        </div>
    </div>

    <!-- Mensaje si la factura no tiene líneas -->
    <div id="sinLineas" class="alert alert-warning text-center shadow-sm d-none">
        No se encontraron líneas para esta factura en la base de datos.
    </div>

    <div class="text-start mt-4">
        <a href="/" class="btn btn-outline-secondary">Volver al inicio</a>
    </div>
</div>

<script>
    // 1. Al cargar la página, pedimos el listado de facturas a GET /api/facturas
    document.addEventListener("DOMContentLoaded", cargarFacturas);

    async function cargarFacturas() {
        const respuesta = await fetch("/api/facturas");
        const facturas = await respuesta.json();

        const cuerpo = document.getElementById("cuerpoFacturas");
        const contenedor = document.getElementById("contenedorFacturas");
        const sinFacturas = document.getElementById("sinFacturas");

        cuerpo.innerHTML = "";

        if (facturas.length === 0) {
            contenedor.classList.add("d-none");
            sinFacturas.classList.remove("d-none");
        } else {
            sinFacturas.classList.add("d-none");
            contenedor.classList.remove("d-none");

            facturas.forEach(f => {
                const tr = document.createElement("tr");
                tr.innerHTML = `
                    <td class="col-id fw-semibold"></td>
                    <td class="col-fecha"></td>
                    <td class="text-center">
                        <button type="button" class="btn btn-outline-secondary btn-sm btn-detalles">Detalles</button>
                    </td>
                `;
                tr.querySelector(".col-id").textContent = `Factura #${f.id_factura}`;
                tr.querySelector(".col-fecha").textContent = f.fecha;
                tr.querySelector(".btn-detalles").onclick = () => consultarFactura(f.id_factura);
                cuerpo.appendChild(tr);
            });
        }
    }

    // 2. Al pulsar "Detalles", pedimos el detalle JSON a GET /api/facturas/{id}
    async function consultarFactura(idFactura) {
        const resultadoDiv = document.getElementById("resultadoFactura");
        const sinLineasDiv = document.getElementById("sinLineas");

        const respuesta = await fetch(`/api/facturas/${idFactura}`);

        if (!respuesta.ok) {
            resultadoDiv.classList.add("d-none");
            sinLineasDiv.classList.remove("d-none");
        } else {
            const factura = await respuesta.json();
            sinLineasDiv.classList.add("d-none");

            document.getElementById("tituloDetalle").textContent =
                    `Detalle de la Factura #${factura.id_factura} (${factura.fecha})`;

            const cuerpo = document.getElementById("cuerpoLineas");
            cuerpo.innerHTML = "";

            factura.lineas.forEach(l => {
                const tr = document.createElement("tr");
                tr.innerHTML = `
                    <td class="col-planta"></td>
                    <td class="text-end col-cantidad"></td>
                    <td class="text-end col-precio"></td>
                    <td class="text-end fw-bold col-subtotal"></td>
                `;
                tr.querySelector(".col-planta").textContent = l.nombrePlanta;
                tr.querySelector(".col-cantidad").textContent = l.cantidad;
                tr.querySelector(".col-precio").textContent = `${Number(l.precio).toFixed(2)} €`;
                tr.querySelector(".col-subtotal").textContent = `${Number(l.subtotal).toFixed(2)} €`;
                cuerpo.appendChild(tr);
            });

            document.getElementById("totalFactura").textContent = `${Number(factura.totalFactura).toFixed(2)} €`;
            document.getElementById("totalIVA").textContent = `${Number(factura.totalIVA).toFixed(2)} €`;
            document.getElementById("totalConIVA").textContent = `${Number(factura.totalConIVA).toFixed(2)} €`;
            document.getElementById("btnPdf").href = `/api/facturas/${factura.id_factura}/informe-pdf`;

            resultadoDiv.classList.remove("d-none");
            resultadoDiv.scrollIntoView({ behavior: "smooth", block: "start" });
        }
    }
</script>

</body>
</html>
```

<span class="mi_sombreado">**EJ7 - PASO 6: Añadir el botón para acceder a las facturas**</span>

Por último, en `src/main/resources/static/index.html`, añadimos el botón `Consultar Facturas` debajo del botón `CRUD Plantas`:

```html
<div class="d-grid gap-3 col-8 mx-auto">
    <a href="/plantas.html" class="btn btn-info btn-lg shadow-sm py-3">CRUD Plantas</a>
    <a href="/facturas.html" class="btn btn-info btn-lg shadow-sm py-3">Consultar facturas</a>
</div>
```

Estas son las capturas de pantalla: 

- Botón en la pantalla de inicio:

<img class="con_borde" src="img/RA6/ej7-5.jpg" alt="ej7-5">

- Pantalla de facturas:

<img class="con_borde" src="img/RA6/ej7-2.jpg" alt="ej7-2">

- Detalle de una factura:

<img class="con_borde" src="img/RA6/ej7-3.jpg" alt="ej7-3">

- Informe en PDF con los datos de la factura seleccionada:

<img class="con_borde" src="img/RA6/ej7-4.jpg" alt="ej7-4">



!!! success "Prueba y analiza el ejemplo"

    1. Asegúrate de haber importado los datos de la colección facturas en tu BD `florabotanica` (y de que los `id_planta` que referencian coincidan con documentos existentes en `plantas`).
    2. Prueba los 3 endpoints de facturas desde [http://localhost:8080/swagger-ui/index.html](http://http://localhost:8080/swagger-ui/index.html) verificando el JSON con las líneas cruzadas mediante `$lookup` y la descarga de `factura_X.pdf`.
    3. Abre [http://localhost:8080/plantas.html](http://localhost:8080/plantas.html), pulsa `Consultar facturas`, haz clic en el botón `Detalles` de una factura en la tabla y comprueba que se muestran las líneas, el cálculo del IVA y que el botón `Generar Informe PDF` descarga la factura lista para imprimir.


!!! example "Autoevaluación"

    **Pregunta 25: En el archivo `application.properties` del Ejemplo 6 configuramos la propiedad `spring.mongodb.uri=mongodb://admin:hola01@127.0.0.1:27017/florabotanica?authSource=admin`. ¿Cuál es la función de esta línea y por qué es necesario incluir `?authSource=admin`?**

    A) Crea automáticamente el contenedor Docker de MongoDB si no existe en el equipo y genera el usuario `admin` con contraseña `hola01`.
    
    B) Indica a Spring Boot 4 los datos de conexión para autoconfigurar el `MongoClient` y el bean `MongoTemplate`; el parámetro `authSource=admin` indica que las credenciales del usuario `admin` deben validarse contra la base de datos de autenticación `admin` antes de operar sobre `florabotanica`.
    
    C) Sirve para convertir las colecciones BSON de MongoDB en tablas relacionales de MySQL de manera transparente durante el arranque.
    
    D) Establece una conexión en modo de solo lectura hacia MongoDB, siendo necesario añadir `?writeAccess=true` para permitir operaciones `insert` o `update`.

    ??? quote "Solución"

        ❌ **A)** Spring Boot no crea ni gestiona contenedores Docker ni usuarios de base de datos desde `application.properties`; el servidor MongoDB debe estar levantado previamente.
    
        ✅ **B)** A partir del prefijo `spring.mongodb.*` (propio de Spring Boot 4.x), Spring Boot autoconfigura el cliente de conexión y pone a disposición de nuestra aplicación el componente `MongoTemplate`. Como el usuario administrador se autentica contra la base de datos `admin`, especificar `authSource=admin` evita errores de autenticación al conectarse directamente a `florabotanica`.
    
        ❌ **C)** Spring Data MongoDB trabaja de forma nativa con documentos BSON y colecciones NoSQL, no realiza ninguna transformación a tablas relacionales.
    
        ❌ **D)** No existe ningún parámetro `?writeAccess=true`; la conexión permite realizar operaciones de lectura y escritura según los permisos asignados al usuario en MongoDB.



    **Pregunta 26: Al crear la clase `Planta.kt` con la anotación `@Document(collection = "plantas")`, decidimos incluir valores por defecto en las propiedades (por ejemplo, `var foto: String? = null` y `var precio: Double = 0.0`) y no declarar ningún atributo `_id`. ¿Qué consecuencias técnicas tiene este diseño al trabajar con `MongoTemplate`?**

    A) Provocará una excepción al leer documentos existentes, ya que MongoDB exige que toda clase anotada con `@Document` declare obligatoriamente un campo `var _id: ObjectId`.
    
    B) Impedirá insertar nuevos documentos porque `MongoTemplate` necesita que el desarrollador genere manualmente el `ObjectId` antes de llamar a `insert()`.
    
    C) Permite que `MongoTemplate` lea documentos heterogéneos aunque falte algún campo opcional (asignando el valor por defecto), ignore el `_id` interno al mapear `Planta` y deje que MongoDB genere automáticamente el `_id` al insertar nuevos registros.
    
    D) Hace que Spring guarde los objetos en la memoria RAM en lugar de enviarlos al servidor de MongoDB.

    ??? quote "Solución"
    
        ❌ **A)** Spring Data MongoDB no obliga a mapear el campo `_id` si la lógica de negocio utiliza otro campo identificador (como `id_planta`). Al leer, el conversor de mapeo omite los atributos del BSON que no existan en la clase Kotlin.
        
        ❌ **B)** Cuando un objeto se inserta con `mongoTemplate.insert(...)` sin campo `@Id` o con valor nulo, el driver de MongoDB genera automáticamente un `ObjectId` único para `_id` en el documento almacenado.
        
        ✅ **C)** En bases de datos documentales sin esquema fijo, un documento puede carecer de atributos como `foto` o `precio`. Los valores por defecto del `data class` evitan fallos de instanciación al deserializar desde BSON y facilitan que Jackson instancie el objeto si en el JSON recibido en un POST o PUT se omite algún campo opcional (como id_planta o foto), mientras MongoDB gestiona internamente el `_id`.
        
        ❌ **D)** `MongoTemplate` persiste directamente los documentos en la colección indicada por `@Document(collection = "plantas")` dentro del servidor MongoDB.


    **Pregunta 27: En el método `actualizar(planta: Planta)` de `PlantaRepository.kt` utilizamos `Update().set(...)` junto con `mongoTemplate.updateFirst(query, update, Planta::class.java)`. ¿Qué ventaja ofrece frente a reemplazar el documento entero?**
    
    A) Permite actualizar únicamente los campos indicados mediante el operador `$set`, conservando intactos el `_id` original y cualquier otro campo adicional que el documento pudiera tener en MongoDB.
    
    B) Obliga a que todas las colecciones de MongoDB pasen a tener esquema rígido antes de ejecutar la modificación.
    
    C) Es el único método que puede utilizarse en Kotlin, ya que `MongoTemplate` prohíbe modificar documentos si tienen campos numéricos.
    
    D) Devuelve automáticamente una lista con todas las plantas de la colección para devolverla directamente en formato JSON.

    ??? quote "Solución"

        ✅ **A)** En MongoDB, reemplazar un documento completo sobrescribe todo su contenido con los atributos del objeto enviado (lo que eliminaría cualquier campo adicional que existiera en la colección y no estuviera declarado en `Planta`). En cambio, usar `Update().set(...)` con `updateFirst` aplica el operador `$set` y modifica únicamente los campos indicados en el primer documento que cumpla la condición `Query`, conservando intactos el `_id` original y cualquier otro atributo extra o metadato.

        ❌ **B)** Las operaciones de actualización no alteran la naturaleza flexible (*schemaless*) de las colecciones en MongoDB.

        ❌ **C)** `MongoTemplate` admite cualquier tipo de dato soportado por BSON (enteros, decimales, cadenas, booleanos, subdocumentos y arrays).

        ❌ **D)** `updateFirst(...)` devuelve un objeto `UpdateResult` (con propiedades como `matchedCount` y `modifiedCount`), no una lista de entidades.



    **Pregunta 28: En el método `buscarPorID(id: Int)` escribimos ``Criteria.where("id_planta").`is`(id)``. ¿Por qué debemos rodear `is` con comillas invertidas (`` `is` ``) en Kotlin y qué devuelve `findOne` si no encuentra ninguna planta?**

    A) Las comillas invertidas indican a MongoDB que realice una comparación insensible a mayúsculas; si no encuentra nada, devuelve un objeto `Planta` vacío.

    B) Porque `is` es una palabra reservada del lenguaje Kotlin (operador de comprobación de tipos), por lo que debe escaparse con comillas invertidas para invocar al método `.is(...)` de Spring Data; si no hay coincidencias, `findOne` devuelve `null`.

    C) Porque `Criteria` solo acepta operadores escritos entre comillas invertidas en Spring Boot 4; si no hay coincidencias, lanza siempre una excepción `EmptyResultDataAccessException`.

    D) Sirve para convertir el parámetro `Int` en un `String` antes de enviarlo a la base de datos.

    ??? quote "Solución"

        ❌ **A)** La comparación con `.is(id)` es de igualdad exacta (equivalente a `$eq` / `Filters.eq`) y en este caso compara un valor entero.

        ✅ **B)** Spring Data MongoDB está escrito en Java, donde `is` no es palabra reservada. En Kotlin, `is` sí es palabra clave del lenguaje, por lo que las comillas invertidas permiten llamar al método sin error de sintaxis. Si ningún documento cumple el criterio, `mongoTemplate.findOne(...)` retorna `null` (por eso el tipo de retorno de la función es `Planta?`), permitiendo que el controlador REST devuelva un código de error 404 Not Found (ResponseEntity.notFound().build()).

        ❌ **C)** Solo es necesario escapar identificadores que coincidan con palabras reservadas de Kotlin (como `is`, `in`, `as`, `object`). Además, `findOne` devuelve `null`, no lanza excepción si no hay resultados.

        ❌ **D)** El valor mantiene su tipo `Int` al construirse la consulta BSON; si se convirtiera a `String`, no coincidiría con el campo numérico `id_planta` almacenado en MongoDB.


    **Pregunta 29: En `PlantaRestController.kt`, el método `crearPlanta(@RequestBody planta: Planta): ResponseEntity<Planta>` utiliza la anotación `@RequestBody` y devuelve un objeto `ResponseEntity`. ¿Cuál es la función exacta de ambos elementos en este endpoint `POST`?**
    
    A) `@RequestBody` lee los campos enviados desde un formulario HTML tradicional de Thymeleaf y `ResponseEntity` redirige automáticamente al navegador hacia `/api/plantas` para evitar registros duplicados.
    
    B) `@RequestBody` indica a Spring que deserialice el JSON recibido en el cuerpo de la petición HTTP a un objeto `Planta` (mediante Jackson), mientras que `ResponseEntity` permite devolver en la respuesta tanto la planta creada en JSON como el código de estado HTTP `201 Created`.
    
    C) `@RequestBody` extrae los valores enviados como parámetros en la URL (por ejemplo, `?nombre=Romero`) y `ResponseEntity` ordena a MongoDB que genere automáticamente el campo numérico `id_planta`.
    
    D) `@RequestBody` es una anotación exclusiva para que Swagger UI pueda dibujar el botón *Try it out*, y `ResponseEntity` sirve únicamente para bloquear el acceso desde navegadores web convencionales.
    
    ??? quote "Solución"

        ❌ **A)** En una API REST no existen formularios HTML de Thymeleaf (para los que usábamos `@ModelAttribute`) ni se aplican redirecciones del patrón PRG (`redirect:...`). El cliente envía y recibe datos puros en formato JSON.
    
        ✅ **B)** Al anotar el parámetro con `@RequestBody`, Spring Boot delega en la biblioteca Jackson la conversión automática del cuerpo JSON de la petición a una instancia de `Planta` (asignando los valores por defecto a los campos omitidos, como `id_planta`). Por su parte, `ResponseEntity.status(HttpStatus.CREATED).body(nuevaPlanta)` nos da control total sobre la respuesta HTTP para informar al cliente con el código estándar `201 Created` y entregarle el JSON completo del nuevo documento.
    
        ❌ **C)** Para leer parámetros en la ruta o en la consulta de la URL se utilizan `@PathVariable` o `@RequestParam`, no `@RequestBody`. Además, `ResponseEntity` pertenece por completo a la capa web HTTP y no tiene relación con la lógica de autogeneración de `id_planta` que programamos en `PlantaRepository`.
    
        ❌ **D)** Swagger UI inspecciona las rutas y anotaciones de Spring MVC/REST para generar su interfaz, pero `@RequestBody` forma parte del núcleo de Spring Web y funciona exactamente igual con Postman, `curl` o cualquier cliente frontend. Asimismo, `ResponseEntity` no bloquea navegadores; simplemente estructura el código de estado, las cabeceras y el cuerpo de la respuesta HTTP.



    **Pregunta 30: En `FacturaRepository.kt` (Ejemplo 7), el método `leerFacturas()` construye el siguiente pipeline de agregación:**

    ```kotlin
    val aggregation = Aggregation.newAggregation(
        Aggregation.group("id_factura").first("fecha").`as`("fecha"),
        Aggregation.project("fecha")
            .and("_id").`as`("id_factura")
            .andExclude("_id"),
        Aggregation.sort(Sort.Direction.ASC, "id_factura")
    )
    ```

    **¿Cuál es la razón técnica de incluir `.and("_id").` `` `as` `` `("id_factura").andExclude("_id")` en la etapa `project`?**

    A) Porque `Aggregation.group` elimina automáticamente el campo `fecha`, y `.andExclude("_id")` sirve para invertir el orden de las facturas antes de devolverlas en Swagger UI.

    B) Porque MongoDB prohíbe devolver documentos que contengan un campo `_id` numérico en las respuestas JSON de una API REST.

    C) Porque `.and("_id").` `` `as` `` `("id_factura")` duplica físicamente cada documento en la colección `facturas` generando un nuevo identificador persistente en disco.

    D) Porque tras agrupar por `id_factura`, MongoDB almacena esa clave de agrupación bajo el nombre `_id`; renombrarla a `id_factura` y excluir `_id` permite que `mappedResults` mapee el resultado directamente a la propiedad `id_factura` del `data class` `FacturaResumen`.

    ??? quote "Solución"

        ❌ **A)** La etapa `group` conserva la fecha gracias a `.first("fecha").` `` `as` `` `("fecha")`, y el orden ascendente lo define exclusivamente `Aggregation.sort(Sort.Direction.ASC, "id_factura")`, no `.andExclude("_id")`.

        ❌ **B)** No existe ninguna prohibición de ese tipo; JSON y REST admiten cualquier nombre de clave válido. La necesidad del renombrado responde exclusivamente al mapeo con nuestra clase Kotlin.

        ❌ **C)** Los pipelines de agregación son operaciones de lectura y transformación en memoria; en ningún caso modifican ni duplican documentos almacenados en la colección `facturas`.

        ✅ **D)** En toda etapa `$group` de MongoDB, el campo por el que se agrupa pasa a llamarse `_id`. Al proyectar `_id` con el alias `id_factura` y excluir `_id`, los documentos resultantes tienen exactamente los campos `id_factura` y `fecha` que espera el constructor de `FacturaResumen` al invocar `.aggregate(aggregation, "facturas", FacturaResumen::class.java)`.


    **Pregunta 31: En `FacturaRestController.kt` (Ejemplo 7), el endpoint de descarga de PDF está declarado como `@GetMapping("/{id}/informe-pdf", produces = [MediaType.APPLICATION_PDF_VALUE])` y comprueba si `detalle == null` antes de llamar a `pdfService.generarPdfFactura(...)`. ¿Qué se consigue con ambas medidas?**

    A) Garantizar que OpenPDF compile en Kotlin, ya que la librería exige que todos los controladores REST especifiquen el atributo `produces` en sus rutas `GET`.

    B) Evitar generar y descargar un PDF vacío si el cliente pide un ID inexistente (respondiendo con `404 Not Found`), e indicar explícitamente a Spring y a Swagger UI que este endpoint devuelve un flujo binario `application/pdf` en lugar de JSON.

    C) Hacer que Spring Boot convierta automáticamente el objeto JSON `FacturaDetalle` en un archivo PDF sin necesidad de ejecutar el código de `FacturaPdfService`.

    D) Impedir que el endpoint `GET /api/facturas/{id}` devuelva JSON y forzar a que toda la clase `FacturaRestController` genere únicamente documentos PDF.

    ??? quote "Solución"

        ❌ **A)** El compilador de Kotlin no depende de `produces` ni de OpenPDF. De hecho, en el Ejemplo 5 (`PdfController.kt`) funcionaba sin declarar `produces` en `@GetMapping`.

        ✅ **B)** Si se solicita `/api/facturas/999`, comprobar `detalle == null` permite devolver un código HTTP estándar `404 Not Found` en lugar de entregar al usuario una factura en blanco. Además, `produces = [MediaType.APPLICATION_PDF_VALUE]` documenta el tipo de respuesta en OpenAPI/Swagger UI (habilitando el enlace *Download file* al ejecutar la prueba) y asegura la negociación de contenido HTTP.

        ❌ **C)** Spring Boot no convierte objetos JSON a PDF por sí solo; es nuestro servicio `FacturaPdfService` con OpenPDF quien construye la tabla, las fuentes, el logotipo y los totales del documento.

        ❌ **D)** El parámetro `produces` en `@GetMapping("/{id}/informe-pdf")` afecta únicamente a ese método concreto; `GET /api/facturas` y `GET /api/facturas/{id}` siguen devolviendo JSON con total normalidad.


    **Pregunta 32: En la página estática `static/facturas.html` (Ejemplo 7), ¿qué peticiones HTTP realiza el navegador al abrirla y pulsar *Detalles* en la Factura #1, y por qué no se recarga toda la página?**

    A) Al cargarse la página ejecuta `GET /api/facturas` para rellenar la tabla con los resúmenes JSON, y al pulsar *Detalles* lanza de forma asíncrona `GET /api/facturas/1` con `fetch()`, recibiendo `FacturaDetalle` en JSON para actualizar dinámicamente solo el bloque de líneas y totales mediante JavaScript.

    B) Al abrir `facturas.html` se descargan todas las facturas con sus PDFs incrustados en un único archivo, de modo que pulsar *Detalles* no realiza ninguna petición adicional al servidor.

    C) Al pulsar *Detalles*, Thymeleaf recompila y reenvía la plantilla `facturas.html` completa desde el servidor sustituyendo la página anterior.

    D) Al pulsar *Detalles* se envía una petición `POST /api/facturas/1` con las líneas en el cuerpo JSON para que MongoDB calcule el IVA y lo guarde de forma permanente en la colección.

    ??? quote "Solución"

        ✅ **A)** `facturas.html` actúa como un cliente desacoplado: en el evento `DOMContentLoaded` llama a `fetch("/api/facturas")` para construir la tabla superior, y al hacer clic en *Detalles* ejecuta `fetch("/api/facturas/1")`, inyectando las líneas, el subtotal, el IVA y el enlace al PDF en el DOM sin recargar el documento HTML completo.

        ❌ **B)** El endpoint `GET /api/facturas` únicamente devuelve `List<FacturaResumen>` (`id_factura` y `fecha`). Tanto el detalle JSON como el PDF se solicitan bajo demanda al pulsar sus respectivos botones.

        ❌ **C)** En el apartado 5 no se utiliza Thymeleaf; `facturas.html` es un archivo estático alojado en `src/main/resources/static/` que actualiza la interfaz desde el navegador usando JavaScript.

        ❌ **D)** La consulta de una factura es una operación de lectura (`GET`, no `POST`) y ni los totales ni el IVA se persisten en MongoDB: se calculan al vuelo en `FacturaService.obtenerDetalleFactura(...)`.




!!! warning "Reto 3: API REST CRUD con Spring Boot y Spring Data MongoDB"

    Sigue las instrucciones de la profesora. 



---
<span class="mi_h3">Autoría</span>

<span class="mi_autoria">
Obra realizada por Begoña Paterna Lluch. Publicada bajo licencia [Creative Commons Atribución/Reconocimiento-CompartirIgual 4.0 Internacional](https://creativecommons.org/licenses/by-sa/4.0/)
</span>
---