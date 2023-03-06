# Elementos en el arranque del juego

![Elementos en el arranque del juego](https://user-images.githubusercontent.com/116684854/223043999-fc3b5f50-d8a7-4e1e-b35d-ad0bc58d7863.png)

1. Este botón elimina el contenido de la carpeta %localappdata%\tso_portable\Userscripts
2. Este botón abre la carpeta del cliente %localappdata%\tso_portable
3. Información sobre la versión del cliente.
4. Correo electrónico de inicio de sesión (Ubisoft).
5. Contraseña.
6. Debes marcar esta casilla si tienes mantenimiento antes que en todos los demás mundos (ahora, estos sucede solo en los mundos de Francia). **¡Nota!** Desde de la versión 1.5.4.4 esta casilla no hace nada, la elección del client.swf correcto se realiza automáticamente.
7. 'Seleccionar': Mundos de juego disponibles. A partir de la versión 1.5.4.4, puedes escoger también el servidor de prueba. Se encuentra al final de la lista. **¡Advertencia!** Al iniciar el cliente en el servidor de prueba, se sobrescribe client.swf en la carpeta tso_portable. Si deseas evitar esto, usa el parámetro --tsofolder nombre_carpeta (consulta la siguiente sección con información acerca de los [parámetros de arranque](https://github.com/fedorovvl/tso_client/wiki/Informaci%C3%B3n-general#par%C3%A1metros-de-arranque)).
8. Botón para iniciar la conexión.
9. Información con el estado actual del cliente.
10. Salir del cliente.
11. Presiona '?', para ver una lista con todos los parámetros de arranque.
***
# Parámetros de arranque

Puedes usar algunos parámetros de arranque creando un acceso directo del client.exe, da clic derecho al acceso directo y vete a Propiedades, en la pestaña de "Acceso directo" vas a donde dice "Destino:" seguido de esa ruta puedes comenzar a poner los argumentos.
`[...]\client.exe --arg1 --arg2 --arg3`

`client.exe --debug` - Crea un archivo debug.txt con un informe de error en caso de falla.

`client.exe --lang [de|us|en|fr|ru|pl|es2|es|nl|cz|pt|it|el|ro]` - Cambia el idioma de la interfaz del juego. Por ejemplo, `client.exe --lang de` permite jugar en alemán en cualquier servidor.

`client.exe --login blabla@gmail.com --password contraseña` - Establece --login blabla@gmail.com y --password contraseña para iniciar el cliente.

`client.exe --skip` - Omite la comprobación del client.swf (este parámetro será útil en cualquier problema con sirris.tsomaps.com). **¡Advertencia!** Para actualizar client.swf, deberá eliminar el parámetro después de un mantenimiento.

`client.exe --autologin` - Permite iniciar el cliente con email/contraseña de settings.dat

`client.exe --collect` - Arrancar el juego con los coleccionables marcados de UbiCollect. **¡Advertencia!** ¡UbiCollect debería estar funcionando!

`client.exe --window [fullscreen|maximized]` - Inicia el juego en pantalla completa o en ventana maximizada.

`client.exe --config archivo.dat` - Permite iniciar el cliente con el email/contraseña del archivo personalizado .dat. Puedes usar diferentes archivos de configuración para iniciar sesión con diferentes cuentas. Si el archivo no existe, se creará settings.dat en la carpeta del client.exe, puedes cambiarle el nombre a archivo.dat o el nombre que prefieras y utilizar el argumento con el nuevo nombre.

`client.exe --clientconfig NICKNAME.` - **NICKNAME: Es un valor que distingue entre mayúsculas y minúsculas, cópialo tal cual. No es necesario que lo reemplaces por tu nick.** En el primer inicio, el cliente crea en la carpeta el archivo tso_portable con la configuración denominada tu_nick.json en lugar de settings.json. Si usa cualquier otra cosa que no sea NICKNAME (por ejemplo, --clientconfig test), se usará tal cual, sin reemplazo, y el archivo se llamará test.json. En el archivo .json el cliente mantiene configuraciones como carpetas de plantillas, scripts, filtros predeterminados. Esto podría ser útil para aquellos que tienen varias cuentas en la misma computadora.

`cliente.exe --fastlogin.` - **No recomendado a menos que comprenda los posibles problemas. Lee atentamente este párrafo.**. El parámetro te permite omitir todos los pasos de autorización de Ubisoft y ejecutar el cliente al instante. La primera ejecución debe realizarse sin este parámetro, escribe el token de autorización en el archivo settings.dat y luego lo usa para la autenticación posterior. Cualquier inicio de sesión desde otro lugar (desde otra computadora, desde el navegador hasta la página principal de Settlers, etc.) hará que este token se invalide y obtendrá un error (el tipo dando martillazos al ordenador) en el próximo inicio del cliente.

Además, settings.dat mantendrá información sobre tu idioma, ventana, ubicollect, clientconfig, etc., si se especificaron durante la primera ejecución. Esto significa que si en tu primera ejecución haces uso de "client.exe --lang ru --window maximized --collect", la segunda ejecución "client.exe --fastlogin" comenzará con el idioma ruso, la ventana maximizada y UbiCollect habilitado.

`client.exe --tsofolder nombre_carpeta` - Permite crear carpetas alternativas para los archivos del cliente en lugar de tso_portable. Útil para múltiples cuentas en la misma computadora o para jugar en un servidor de prueba.

`client.exe --http_timeout 60000` - Establece el tiempo de espera para la conexión del servidor en milisegundos. El valor predeterminado es 20000 milisegundos. Podría ser útil si tu conexión a Internet es lenta o inestable. Razón típica para aumentarlo: Error de autorización por tiempo de espera (Timeout).

## Ejemplo de parámetros de arranque

* `client.exe --autologin --config test.dat --window maximized --clientconfig NICKNAME --lang es --tsofolder tso_alternativa --http_timeout 60000`
* Y luego del primer arranque, borrar todo y poner simplemente:
* `client.exe --fastlogin`
***
# Barra de navegación del cliente

## Cabecera

En el encabezado del cliente, puede ver el nombre del servidor y el apodo del jugador (El ejemplo muestra el servidor español Tierras Salvajes y el nombre del jugador USER). También se ven los elementos del menú (pestañas), las teclas de acceso rápido, que se ven entre paréntesis y la versión del cliente.

![Screenshot_41](https://user-images.githubusercontent.com/116684854/223098330-92b5ba42-0621-403b-b8af-fa3b026ec3d9.png)


## General

### Opciones
En el menú de opciones tenemos varias configuraciones para modificar que nos facilitarán el manejo del cliente; modificar la manera en la que se muestran las distintas pestañas de la barra de navegación; escoger un filtro del juego predeterminado; modificar el formato de fechas; seleccionar un directorio para las plantillas de scripts; escoger tareas predeterminadas para los especialistas; modificar el modo de cálculo de tiempo y "Force use GC" (Garbage Collector), lo cual significa "Forzar el uso del recolector de basura" y sirve para reducir el consumo de datos.
Después de terminar de hacer los cambios pertinentes tenemos que darle al botón de Guardar, y estas configuraciones quedarán guardadas para siempre en el archivo settings.json de la carpeta %localappdata%\tso_portable o la que se haya creado con --tsofolder.

![Screenshot_50](https://user-images.githubusercontent.com/116684854/223102201-f2bbdcd5-9108-4511-aa62-d09ec0884ae8.png)

### Filtro
El filtro de zona le permite aplicar cualquiera de los efectos visuales sugeridos. Este efecto se aplica a la isla de origen, la isla de aventura y cuando visitas la isla de tu amigo. El filtro seleccionado dura hasta que se reinicia el cliente. Después del próximo inicio, se volverá a poner el filtro predeterminado. Para que el filtro del mapa quede permanente, se debe escoger el filtro deseado en la pestaña de Opciones.

### Actualizar (F2)
Envía una solicitud al servidor BlueByte para que se actualice tu zona de inicio. Se toma la misma acción cuando vas a la isla de una aventura o cuando regresas a casa, sincroniza los datos del servidor con los datos visuales en la pantalla de tu PC. Esta acción te permite corregir varios errores gráficos como; la posición de las guarniciones de los generales al aterrizar en la isla de la aventura; las misiones no mostradas; los coleccionables en la isla de la aventura o la lucha eterna (los campamentos enemigos ya destruidos por ti o tus compañeros luchan eternamente).

**¡Importante!** Muy a menudo, la actualización (F2) puede causar una pérdida de memoria y, como resultado, su cliente puede congelarse, especialmente en computadoras antiguas o muy básicas.

### Debug window
Abre una pestaña de debug, uso de programadores de scripts.

![Screenshot_52](https://user-images.githubusercontent.com/116684854/223106339-c3e91bed-ed0d-4bcd-92dd-2f9a4b139e0b.png)

## Especialistas

### Explorador (F3) y Geólogo (F4)

Envío masivo/grupal/individual de especialistas para búsquedas.

Ambas pestañas tienen una interfaz similar, por lo que la siguiente explicación sirve para los dos.

Asignar una misma tarea para TODOS los especialistas: para esto debes seleccionar una tarea del menú desplegable de arriba y hacer clic con el botón izquierdo. Si selecciona una tarea para la que su especialista no está capacitado (por ejemplo, para búsqueda de artefactos o búsqueda rara), entonces este especialista no será enviado a ninguna parte.

![Screenshot_53](https://user-images.githubusercontent.com/116684854/223119313-ca43c7be-4193-40c3-9589-2c1fc1c269b0.png)

Modo de cálculo de tiempo: La interfaz dispone de una opción para modificar el modo en el que se calcula el tiempo de llegada. Duración de búsqueda (horas/min) u Hora de llegada (fecha/hora). En el menú de opciones general del cliente tenemos 2 opciones relacionadas con esto, el Formato de fechas (para mostrar la fecha de llegada de una manera u otra dependiendo de tu costumbre) y el Modo de cálculo de tiempo, que modificándolo desde el menú de opciones se quedará de la manera que tú quieras de manera permanente.

![Screenshot_55](https://user-images.githubusercontent.com/116684854/223121031-024d6ac0-509a-469b-8b39-2af997ef570c.png)

Es posible asignar una tarea a un especialista o grupo de especialistas. La selección de varios especialistas se puede hacer con las herramientas estándar de Windows: mantenga presionada la tecla MAYÚS y/o CTRL. También puede simplemente hacer clic con el botón izquierdo del mouse en cualquier especialista, mantener presionado y arrastrar el mouse hacia abajo o arriba para seleccionar el grupo requerido, luego asignarles una tarea seleccionándola del menú desplegable para cualquiera de esos especialistas seleccionados.

![Screenshot_57](https://user-images.githubusercontent.com/116684854/223123075-45c8eb33-561d-4131-b0bc-8ff6899334bc.png)

Para enviar tus especialistas a las búsquedas deseadas, simplemente presione Enviar.

**¡Nota importante!** El envío masivo de especialistas solo se puede ejecutar en tu isla. Se puede enviar aproximadamente 1 especialista por segundo, si su PC o conexión a Internet no tienen retrasos, por lo tanto, no abandone la isla de origen antes de que todos sus especialistas sean enviados (espere hasta que se envíe el último especialista seleccionado) .

Puedes guardar tu lista de búsquedas en plantillas, que puedes reusar la próxima vez. Para eso existen 2 botones en la parte inferior de la ventana Guardar plantilla y Cargar plantilla.

### Ejército (F9)

Este script permite usar plantillas, que antes has de crear, con generales cargados de unidades, al usar estas plantillas, los generales se cargaran de la cantidad y tipo de unidades que esté en tu plantilla. También permite descargar todas las unidades de los generales con el botón "Descargar unidades" y enviar los generales a la estrella o a la aventura con el botón "Enviar".

![](https://i.imgur.com/mvhl7wI.png)

Para que tus generales puedan ser cargados deben cumplir un par de condiciones, tus generales deben estar en tierra sin hacer nada (no pueden estar trasladandose, atacando, ni en el menú estrella), y tendrás que tener suficientes tropas para cargarlas.
También puedes eliminar cargas de generales y guardar una nueva plantilla sin esas cargas que ya no deseas.
Para cargar los generales has de apretar el botón "Cargar unidades" (Load army)

![](https://i.imgur.com/zhX42mZ.png)

Una vez presionado el botón, los generales comenzarán a cargarse poco a poco, podemos ver una barra de progreso abajo y en la misma lista de los generales.

![](https://i.imgur.com/ioGPJQK.png)

Este script está muy relacionado con otro userscript que se llama "Adventures Shortcut" creado por Mk_Fera y SirriS, haz click aquí para más información. (todavía no hay link)

***
## Edificios
### Potenciadores /F5)

![Screenshot_58](https://user-images.githubusercontent.com/116684854/223128454-0c58e1ef-429b-4ed0-8017-a0083fafec96.png)

(texting)
