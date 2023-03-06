# Elementos en el arranque del juego

![Elementos en el arranque del juego](https://user-images.githubusercontent.com/116684854/223043999-fc3b5f50-d8a7-4e1e-b35d-ad0bc58d7863.png)

1. Este botón elimina el contenido de la carpeta Userscripts dentro de la carpeta tso_portable aquí: %localappdata%\tso_portable\Userscripts
2. Este botón abre la carpeta del cliente (%localappdata%\tso_portable).
3. Información sobre la versión del cliente
4. Correo electrónico de inicio de sesión (correo electrónico registrado con la cuenta de Ubisoft)
5. Contraseña
6. Debes marcar esta casilla si tienes mantenimiento antes que en todos los demás mundos (ahora, estos sucede solo en los mundos de Francia). ¡Nota! Desde de la versión 1.5.4.4 esta casilla no hace nada, la elección del client.swf correcto se realiza automáticamente.
7. Lista de 'Seleccionar': Mundos de juego disponibles. A partir de la versión 1.5.4.4, puedes escoger el servidor de prueba. Se encuentra al final de la lista. **¡Advertencia!** Al iniciar el cliente en el servidor de prueba, se sobrescribe client.swf en la carpeta tso_portable. Si deseas evitar esto, usa el parámetro --tsofolder <nombre_carpeta> (consulta la siguiente sección con información acerca de los parámetros de arranque).
8. Botón para iniciar la conexión.
9. Información con el estado actual del cliente.
10. Salir del cliente
11. Presiona '?', para ver una lista con todos los parámetros de arranque.
***
# Parámetros de arranque

Puedes usar algunos parámetros de arranque creando un acceso directo del client.exe, da clic derecho al acceso directo y vete a Propiedades, en la pestaña de "Acceso directo" vas a donde dice "Destino:" seguido de esa ruta puedes comenzar a poner los argumentos.
`[...]\client.exe --arg1 --arg2 --arg3`

`client.exe --debug` - Crea un archivo debug.txt con un informe de error en caso de falla

`client.exe --lang [de|us|en|fr|ru|pl|es2|es|nl|cz|pt|it|el|ro]` - Cambia el idioma de la interfaz del juego. Por ejemplo, `client.exe --lang de` permite jugar en alemán en cualquier servidor

`client.exe --login blabla@gmail.com --password contraseña` - Establece --login blabla@gmail.com y --password contraseña para iniciar el cliente.

`client.exe --skip` - Omite la comprobación del client.swf (este parámetro será útil en cualquier problema con sirris.tsomaps.com). **¡Advertencia!** Para actualizar client.swf, deberá eliminar el parámetro después de un mantenimiento.

`client.exe --autologin` - Permite iniciar el cliente con email/contraseña de settings.dat

`client.exe --collect` - Arrancar el juego con coleccionables marcados de UbiCollect. ¡Advertencia! ¡UbiCollect debería estar funcionando!

`client.exe --window [fullscreen|maximized]` - Inicia el juego en pantalla completa o en ventana maximizada

`client.exe --config archivo.dat` - Permite iniciar el cliente con el email/contraseña del archivo personalizado .dat. Puedes usar diferentes archivos de configuración para iniciar sesión con diferentes cuentas. Si el archivo no existe, se creará settings.dat en la carpeta del client.exe, puedes cambiarle el nombre a archivo.dat o el nombre que prefieras y utilizar el argumento con el nuevo nombre.

`client.exe --clientconfig NICKNAME.` - **NICKNAME: Es un valor que distingue entre mayúsculas y minúsculas, cópialo tal cual. No es necesario que lo reemplaces por tu nick.** En el primer inicio, el cliente crea en la carpeta el archivo tso_portable con la configuración denominada tu_nick.json en lugar de settings.json. Si usa cualquier otra cosa que no sea NICKNAME (por ejemplo, --clientconfig test), se usará tal cual, sin reemplazo, y el archivo se llamará test.json. En el archivo .json el cliente mantiene configuraciones como carpetas de plantillas, scripts, filtros predeterminados. Esto podría ser útil para aquellos que tienen varias cuentas en la misma computadora.

`cliente.exe --fastlogin.` - **No recomendado a menos que comprenda los posibles problemas. Lee atentamente este párrafo.**. El parámetro te permite omitir todos los pasos de autorización de Ubisoft y ejecutar el cliente al instante. La primera ejecución debe realizarse sin este parámetro, escribe el token de autorización en el archivo settings.dat y luego lo usa para la autenticación posterior. Cualquier inicio de sesión desde otro lugar (desde otra computadora, desde el navegador hasta la página principal de Settlers, etc.) hará que este token se invalide y obtendrá un error (el tipo dando martillazos al ordenador) en el próximo inicio del cliente.

Además, settings.dat mantendrá información sobre tu idioma, ventana, ubicollect, clientconfig, etc., si se especificaron durante la primera ejecución. Esto significa que si en tu primera ejecución haces uso de "client.exe --lang ru --window maximized --collect", la segunda ejecución "client.exe --fastlogin" comenzará con el idioma ruso, la ventana maximizada y UbiCollect habilitado.

`client.exe --tsofolder some_folder_name` - Permite crear carpetas alternativas para los archivos del cliente en lugar de tso_portable. Útil para múltiples cuentas en la misma computadora o para jugar en un servidor de prueba.

`client.exe --http_timeout 60000` - Establece el tiempo de espera para la conexión del servidor en milisegundos. El valor predeterminado es 20000 milisegundos. Podría ser útil si tu conexión a Internet es lenta o inestable. Razón típica para aumentarlo: Error de autorización por tiempo de espera (Timeout).

## Ejemplo de parámetros de arranque

* `client.exe --autologin --config test.dat --window maximized --clientconfig NICKNAME --lang es --tsofolder tso_alternativa --http_timeout 60000`
* Y luego del primer arranque, borrar todo y poner simplemente:
* `client.exe --fastlogin`