Translation done by (Discord ID) Speed Weed#7103

### 1.  Instalando **MSYS2** 
* 1a. Descargalo aquí: (Se recomienda la versión de 64-bit)<br/>
  64-bit: https://github.com/msys2/msys2-installer/releases/download/2021-02-15/msys2-x86_64-20210215.exe<br/>
  32-bit: https://github.com/msys2/msys2-installer/releases/download/2020-05-17/msys2-i686-20200517.exe
* 1b. Si el link está muerto, ve a https://github.com/msys2/msys2-installer/releases/latest y haz click en el link que termina en **.exe** (.sfx no, .exe)
* 1c. Ejecuta el instalador
* 1d. Desactiva la caja que dice "Run msys" cuando termine la instalación

### 2. Instalando sm64pcBuilder2
* 2a. Descargalo aquí: https://sm64pc.info/sm64pcbuilder2/
* 2b. Abre la carpeta descargada, mueve el .exe a una nueva carpeta (la llamaremos sm64pcbuilder2 en esta guía)

### 3.  Configurar MSYS en in Builder2
* 3a. Abre **sm64pcBuilder2.exe**
* 3b. (Si msys no está en el directorio raiz del disco, ej. C, D, etc. y/o la carpeta fue renombrada de msys64/msys32 a otra cosa)<br/>
selecciona tu carpeta de msys

### 4. Asegúrate de elegir estas opciones
* 4a. En la pestaña Source: **Click Render96ex** branch: **Alpha**
* 4b. En la pestaña Options: **SELECCIONA** "Download Only Latest Changes": "Repo" para hacer mas rápida la descarga del repo y ahorra un poco de espacio, y (si quieres) cambia cualquier otra cosa en la pestaña Options.

### 5. Obten una copia de Super Mario 64 en región US. (Por razones legales jamás te vamos a decir como conseguir esto).
* Debe ser un archivo formato **.z64**, **.n64** or **.v64**
* Si tienes un .exe en lugar de un .n64/.z64 /.v64, bórralo inmediatamente y realiza un escaneo con tu antivirus si lo intentaste abrir.
* Si tienes un .v64 or .n64, Builder2 los convierte a .z64 cuando los elijes, asi que ya no debes preocuparte por eso.
* Si tienes un error sobre que tu baserom tiene el hash erroneo, significa que el ROM que elegiste está extendedido o es un romhack. Asegurate que tu ROM no esté modificado.
* 5a. Selecciona tu ROM (Builder2 lo renombrará por ti cuando lo selecciones)

### 6. Navega hasta la pestaña "Models" en el builder y haz click en "Render96"
* 6a. Selecciona cualquier opción que quieras, las que no son compatibles se deseleccionarán automaticamente.
* 6b. Ve a la pestaña "Options" haz click en "Better Camera" y en otras opciones que quieras-
* 6c. Ve a la pestaña "Patches", ahí hayarás distinto parches para modificar el juego.
* 6d. Ve a la pestaña "Textures", ahí podrás elegir entre distintos paquetes de texturas.
* 6e. Haz click en el boton "Compile". Este debería ser el último paso.

7. **Se creará un acceso directo en el escritorio** y la carpeta build aparecerá en tu directorio Render96ex-alpha. Esta carpeta contiene el .exe del juego (sm64.us.f3dex2e) y todos los otros archivos necesarios. Asegurate de mantener estos archivos junto con el archivo sm64.us.f3dex2e .exe si deseas moverlo! También puedes apretar el botón **Launch** que se encuantra junto al botón Compile para ejecutar el juego.


Voila, la compilación está completada! Disfrute su juego!