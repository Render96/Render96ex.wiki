Translation done by (Discord ID) Speed Weed#7103

### 1.  Instalar **MYSYS2** 
* 1a. Descargalo de aquí: https://github.com/msys2/msys2-installer/releases/download/2021-01-05/msys2-x86_64-20210105.exe
* 1b. Si el link está muerto, ve a https://www.msys2.org/ y descarga el instalador mas reciente de esa página
* 1c. Asegurate de que se instale en C:/mysys64 . Este es el directorio predeterminado.
* 1d. Ejecuta el instalador.
* 1e. Desactiva la caja que dice "Run mysys" cuando se termine de instalar.
  
### 2. Instalar sm64pcbuilder2
* 2a. Descarga sm64pcbuilder2.zip desde aquí: https://sm64pc.info/sm64pcbuilder2/
* 2b. Abre la carpeta donde se descargó, mueve los archivos a una nueva carpeta, la vamos a llamar "sm64pcbuilder2" para esta guía.
	
	
###	3. Obten una copia de Super Mario 64 en región US. (Por razones legales jamás te vamos a decir como conseguir esto).
* Debe estar en el formato **.z64**
* Si tienes un .exe en lugar de un .n64/.z64, borralo inmediatamente y realiza un escaneo con tu antivirus si lo intentaste abrir.
* Si tienes un .v64/.n64, pon tu archivo a través de este convertidor para que convierta a .z64: <https://hack64.net/tools/swapper.php>
* Si tienes un error sobre que tu baserom tiene el hash erroneo, intenta utilizar ese mismo convertidor: <https://hack64.net/tools/swapper.php>
* 3a. Renombra tu archivo a **baserom.us.z64**
* 3b. Mueve tu archivo a la carpeta **ROMs**
* 3c. Inicia el **sm64pcbuilder2**
	
### 4. Asegurate que estas opciones estén seleccionadas**
* 4a. En la pestaña Source: Click en **Render96ex** branch: **Alpha**
* 4b. En la pestaña Options: Click en **Better Camera**
	
### 5. Navega hasta la pestaña "Models" en el builder y haz click en "Render96"
* 5a. Selecciona cualquier opción que quieras, las que no son compatibles se deseleccionarán automaticamente.
* 5b. Ve a la pestaña "Patches", ahí hayarás distinto parches para modificar el juego.
* 5c. Ve a la pestaña "Textures", ahí podrás elegir entre distintos paquetes de texturas.
* 5d. Haz click en el boton "Compile". Esto debería ser el último paso.	

### 6. Una carpeta llamada "build" va a aparecer en tu directiorio Render96ex-alpha. Dentro de ella se encuentra el .exe del juego y los archivos correspondientes del juego. Asegúrate de mantener esos archivos junto al .exe si los quieres mover!
  
Voilá, el proceso de compilado terminó! Disfruta el juego!