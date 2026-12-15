# Docker

![docker](img/docker-logo.png){ width="400" }


<span class="mi_h3">Revisiones</span>

| Revisión | Fecha      | Descripción                                                               |
|----------|------------|---------------------------------------------------------------------------|
| 1.0      | 06-05-2026 | Adaptación de los materiales a markdown                                   |
| 1.1      | 15-12-2026  | Simplificación de los procesos de exportación e importación de las BD |




!!! info "Cómo leer los comandos de este documento"
    El símbolo al inicio de cada línea indica **dónde** debes escribir el comando. **No debes copiar el símbolo, solo el comando**:

    - **`$`** o **`C:\>`** → En tu ordenador anfitrión (la terminal en Linux/Mac o CMD en Windows).
    - **`#`** → En la **terminal dentro del contenedor** Docker (`bash` o `sh`).
    - **`mysql>`** → Dentro de la **consola de MySQL**.
    - **`mongosh>`** *(en pantalla verás `admin>` o `florabotanica>`)* → Dentro de la **consola de MongoDB**.



## 1. Introducción

Docker es una plataforma para empaquetar aplicaciones y dependencias en contenedores ligeros y reproducibles. Es útil, entre otros, en desarrollo aislado, testing, despliegue de microservicios y en reproducir entornos. Un contenedor es una instancia en ejecución de una imagen.


## 2. Comandos básicos

La siguiente tabla recoge algunos de los comandos que utilizaremos durante este curso:

| Comando | Ejemplo y descripción         |
|---------|------------------|
|--version| **docker --version** Muestra la versión instalada de Docker        |
|pull| **docker pull mysql:8.0** Descarga imagen desde un registry (por defecto Docker Hub) al host local (se indica tag para evitar :latest)        |
|run| **docker run --name mi-c -e VAR=valor -p 8080:80 -v datos:/data -d imagen:tag** Crea y ejecuta un contenedor a partir de una imagen; opciones controlan nombre, puertos, volúmenes, variables, modo detached, etc          |
|ps| **docker ps** Lista contenedores en ejecución <br />**docker ps -a** Lista todos (incluidos detenidos)         |
|logs| **docker logs mi-c** Muestra la salida (stdout/stderr) del contenedor <br />**docker logs -n 10 mi-c** Muestra las 10 últimas líneas <br />**docker logs -f mi-c** Para seguir en tiempo real    |
|exec | Ejecuta un comando dentro de un contenedor en ejecución<br /> -i mantiene stdin <br />-t asigna un pseudo-TTY (útil para shells interactivos) <br /> -d ejecuta el comando en segundo plano (detached) <br />**docker exec -it mi-c bash** Ejecuta “bash” en el  contenedor <br />**docker exec -d mi-c touch /tmp/prueba** Ejecuta “touch” en el contenedor (creará un fichero llamado “prueba” dentro del directorio “/tmp”) |
|start| **docker start mi-c** Inicia un contenedor detenido       |
|stop| **docker stop mi-c** Detiene un contenedor iniciado     |
|rm| **docker rm mi-c** Elimina un contenedor     |
|cp| **docker cp host_file mi-c:/ruta/** Copia del anfitrión al contenedor<br />**docker cp mi-c:/tmp/prueba ./** Copia del contenedor al directorio actual del anfitrión                    |


**Más ejemplos de cómo copiar archivos entre el contenedor y el ordenador anfitrión:**

Copia del anfitrión a la carpeta /tmp del contenedor:

```console
$ docker cp florabotanica_dump.mysql mysql-srv:/tmp/florabotanica_dump.mysql
```

Copia de la carpeta /tmp del contenedor al anfitrión:

```console
$ docker cp mysql-srv:/tmp/florabotanica_dump.mysql ./florabotanica_dump.mysql
```


## 3. Instalar Docker en Windows

**1. Descargar Docker Desktop**

- Accede a: https://www.docker.com/products/docker-desktop/
- Haz clic en **Download for Windows** y descarga el instalador (`Docker Desktop Installer.exe`).

> **Nota:** Para saber si tienes Windows ARM o Intel/AMD (x64) ve a **Configuración → Sistema → Acerca de** y revisa el campo **"Tipo de sistema"**:
> 
> - **Procesador basado en x64** → Intel/AMD.
> - **Procesador basado en ARM** → Qualcomm, Microsoft SQ, etc.

**2. Instalar Docker Desktop**

- Ejecuta el instalador.
- Marca las siguientes opciones:
    - `Use WSL 2 instead of Hyper-V`
    - `Add shortcut to desktop` (opcional)
- Pulsa **OK / Install**.
- Espera a que finalice la instalación.
- Reinicia el equipo si el instalador lo solicita.

**3. Instalar WSL 2 (si no lo tienes)**

- Abre **PowerShell** como administrador.
- Ejecuta:

```powershell
PS> wsl --install
```

- Asegúrate de instalar:
    - WSL
    - Linux Kernel
    - Ubuntu (distribución predeterminada)

- Reinicia el equipo si es necesario.

**4. Configurar Docker para usar WSL 2**

- Abre **Docker Desktop**.
- Ve a **Settings → General**
- Comprueba que está activada la opción `Use the WSL 2 based engine`
- Después ve a **Resources → WSL Integration**
- Activa tu distribución Linux (por ejemplo, **Ubuntu**).
- Haz clic en **Apply & Restart**.

**5. Verificar que Docker funciona**

- Abre un **Terminal** (Linux) o **CMD** (Windows).
- Comprueba la versión instalada:

```console
$ docker --version
```

- Ejecuta la imagen de prueba:

```console
$ docker run hello-world
```

> **Nota:** Si aparece el mensaje de bienvenida de Docker, la instalación funciona correctamente.


## 4. Contenedor de MySQL

A continuación se describen los pasos para crear el contenedor y comprobar el funcionamiento del servidor MySQL.

**1. Crear el contenedor**

```console
$ docker run -d --name mysql-srv -e MYSQL_ROOT_PASSWORD=hola01 -p 3306:3306 mysql:8  
```

Explicación de las opciones utilizadas

- `-d`: ejecuta el contenedor en segundo plano (*detached mode*).
- `--name`: asigna un nombre al contenedor.
- `-e`: define variables de entorno (la contraseña del usuario root).
- `-p`: realiza el mapeo de puertos `host:contenedor`.

> **Nota:** En este ejemplo se utiliza la contraseña `hola01` porque es un entorno de pruebas. Utiliza contraseñas más robustas en entornos reales.



**2. Comprobar que el contenedor está funcionando**

Debería aparecer un contenedor llamado `mysql-srv` en la lista.

```console
$ docker ps -a
```


**3. Abrir una terminal dentro del contenedor**

```console
$ docker exec -it mysql-srv bash
```

> Si la imagen no dispone de `bash`, utiliza:
>
> ```console
> $ docker exec -it mysql-srv sh
> ```


**4. Conectarse a MySQL**

Introduce la contraseña definida en el paso 1:

```console
# mysql -u root -p
```

> **Nota:** Si aparece el prompt `mysql>` es que hemos entrado al servidor correctamente y ya podemos trabajar con bases de datos. La BD de ejemplo de estos apuntes está en el documento [Ejemplos BD](bd_ejemplo.html)


<span class="mi_h3">Copiar la BD a otro servidor</span>

A veces necesitamos llevar nuestra BD a otro servidor (por ejemplo el docker que tenemos en casa). A continuación se describen los pasos para llevar la BD de un servidor a otro. 

> **Importante:** `mysql-srv2` es el nombre de un hipotético contenedor de destino (por ejemplo, en otro ordenador, o si tienes un segundo contenedor en otro puerto).


**Exportar la base de datos del servidor de origen**

A partir de la BD existente en el servidor del contenedor `mysql-srv` la siguiente instrucción genera un archivo llamado `florabotanica_dump.mysql` en el directorio actual del ordenador anfitrión.

```console
$ docker exec -e MYSQL_PWD=hola01 mysql-srv mysqldump --no-tablespaces --routines -u root --databases --add-drop-database florabotanica > florabotanica_dump.mysql
```


**Restaurar la copia en el servidor de destino**

La siguiente instrucción restaura la BD contenida en el archivo `florabotanica_dump.mysql` que se encuentra en el directorio actual del ordenador anfitrión en el servidor del contenedor `mysql-srv2`.

```console
$ docker exec -i -e MYSQL_PWD=hola01 mysql-srv2 mysql -u root < florabotanica_dump.mysql
```


> **Importante:** Comprueba que tu archivo se importa correctamente consultando la información de la BD.



## 5. Contenedor de MongoDB

A continuación se describen los pasos para crear el contenedor y comprobar el funcionamiento del servidor MongoDB.


**1. Crear el contenedor**

```console
$ docker run -d --name mongo-srv -e MONGO_INITDB_ROOT_USERNAME=admin -e MONGO_INITDB_ROOT_PASSWORD=hola01 -p 27017:27017 mongo:7
```

**Explicación de las opciones utilizadas**

- `-d`: ejecuta el contenedor en segundo plano (*detached mode*).
- `--name`: asigna un nombre al contenedor.
- `-e`: define variables de entorno (el usuario y la contraseña root).
- `-p`: realiza el mapeo de puertos `host:contenedor`.

> **Nota:** En este ejemplo se utiliza la contraseña `hola01` porque es un entorno de pruebas. Utiliza contraseñas más robustas en entornos reales.


**2. Comprobar que el contenedor está funcionando**

Debería aparecer un contenedor llamado `mongo-srv` en la lista.

```console
$ docker ps -a
```


**3. Abrir una terminal dentro del contenedor**

```console
$ docker exec -it mongo-srv bash
```

> Si la imagen no dispone de `bash`, utiliza:
>
> ```console
> $ docker exec -it mongo-srv sh
> ```


**4. Conectarse a MongoDB**

Utiliza las credenciales definidas en el paso 1:

```console
# mongosh "mongodb://admin:hola01@127.0.0.1:27017/admin"
```


> **Nota:** Si aparece el prompt `admin>` es que hemos entrado al servidor correctamente y ya podemos trabajar con bases de datos. La BD de ejemplo de estos apuntes está en el documento [Ejemplos BD](bd_ejemplo.html)


<span class="mi_h3">Copiar la BD a otro servidor</span>

A veces necesitamos llevar nuestra BD a otro servidor (por ejemplo el docker que tenemos en casa). A continuación se describen los pasos para llevar la BD de un servidor a otro.

> **Importante:** `mongo-srv2` es el nombre de un hipotético contenedor de destino (por ejemplo, en otro ordenador, o si tienes un segundo contenedor en otro puerto).


**Exportar la base de datos del servidor de origen**

A partir de la BD existente en el servidor del contenedor `mongo-srv` la siguiente instrucción genera un archivo llamado `florabotanica_dump.mongo` en el directorio actual del ordenador anfitrión.


```console
$ docker exec mongo-srv mongodump --uri="mongodb://admin:hola01@127.0.0.1:27017/florabotanica?authSource=admin" --archive > florabotanica_dump.mongo
```

**Restaurar la copia en el servidor de destino**

La siguiente instrucción restaura la BD contenida en el archivo `florabotanica_dump.mongo` que se encuentra en el directorio actual del ordenador anfitrión en el servidor del contenedor `mongo-srv2`.

```console
$ docker exec -i mongo-srv2 mongorestore --uri="mongodb://admin:hola01@127.0.0.1:27017/?authSource=admin" --archive --drop < florabotanica_dump.mongo
```

> **Importante:** Comprueba que tu archivo se importa correctamente consultando la información de la BD.


<span class="mi_h3">Trabajar con colecciones independientes</span>


En caso de querer exportar solamente una colección a un fichero json para importarla en otro servidor podemos seguir estos pasos:

**1. Exportar la colección (al directorio actual del anfitrión)**

```console
$ docker exec mongo-srv mongoexport --uri="mongodb://admin:hola01@127.0.0.1:27017/florabotanica?authSource=admin" --collection=plantas --jsonArray --pretty > plantas.json
```

**2. Importar la colección en el servidor de destino**

```console
$ docker exec -i mongo-srv2 mongoimport --uri="mongodb://admin:hola01@127.0.0.1:27017/florabotanica?authSource=admin" --collection=plantas --jsonArray --drop < plantas.json
```



---
<span class="mi_h3">Autoría</span>

<span class="mi_autoria">
Obra realizada por Begoña Paterna Lluch. Publicada bajo licencia [Creative Commons Atribución/Reconocimiento-CompartirIgual 4.0 Internacional](https://creativecommons.org/licenses/by-sa/4.0/)
</span>
---