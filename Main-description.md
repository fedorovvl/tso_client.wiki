# Welcome to TSO client wiki!

## Initial start - elements on the start screen

![image](https://user-images.githubusercontent.com/76757249/200333251-def3d505-73b7-4586-b280-3515c8974d3e.png)

1. This button deletes all the contents of the client's work folder (%localappdata%\temp\tso_portable). **Warning!** This action is irreversible, make backups if necessary. For example, your personal user scripts or/and settings.json with working directories for templates.
2. This button opens the client's work folder (%localappdata%\temp\tso_portable).
3. Version info
4. Login e-mail (normally your email, which is registered with your Ubisoft account)
5. Password
6. You need to check this box if you have maintenance earlier than in all other worlds (now, this is France realms).
7. 'Select' listbox - the list of available game worlds.
8. The button for start connection.
9. The info line with current status of client.
10. Exit from client
11. Press to '?' to see all Startup parameters.

## Startup parameters. 

You can use some parameters for client shortcut, click on '?' to see all 

![image](https://user-images.githubusercontent.com/76757249/200324112-b52ad5f0-3225-4cab-add0-2bee9c2df241.png)

All list.

![image](https://user-images.githubusercontent.com/76757249/200333142-9d6c7cc1-4ff9-4159-8142-d7fe14277379.png)

You can use some parameters below for client shortcut.

`client.exe --debug` - creates a debug.txt file with an error report in case of failure

`client.exe --lang [de|us|en|fr|ru|pl|es2|es|nl|cz|pt|it|el|ro]` - changes the game interface language. For ex., `client.exe --lang de` allows to play with German on EU server

`client.exe --login blabla@gmail.com --password password` - set login _blabla@gmail.com _and password _password_ to start client

`client.exe --skip` - allows to skip up to date checking of client.swf (this parameter will be useful in any problems with sirris.tsomaps.com). Warning! To update client.swf you will need to remove it after maintenance.

`client.exe --autologin` - allows to start client with login/password from setting.dat file automatically without Ubicollect question screen and without collectible item highlights.

`client.exe --autologin --collect` - same as the previous one, but with collectible item highlights. Warning! UbiCollect should be running!

`client.exe --window [fullscreen|maximized]` - start game fullscreen or in maximized window

`client.exe --config file.dat` - allow to start client with login/password from custom file.dat. You can use different config files for different accounts in one folder. 

## Client's browser with a game

### Client's header

![client_description](https://user-images.githubusercontent.com/117689715/200959050-e516e386-028b-42d8-984c-b9ac0e6f0685.jpg)

In client's header you can see the name of TSO server and a player's nickname (example shows EU server Sandycove and EU_player name of the player as an example).
Also you can see menu elements (tabs), in brackets hot keys are shown. Relates to TSO client's version 1.5.3.0

## Client's Menu

### General

Zone filter allows you to apply any of suggested visual effects. This effect applies to home island, adventure island and when visiting your friend's island. Selected filter lasts until you restart a client. After next start the default filter will be applied - NONE or that, which you had temporary applied for fixed period of time.

Refresh (F2) - sends request to BB server for your home zone to refresh. For example, same action is taken when you go to adventure island or back home for synchronising visual data on your PC display with data on BB game server.
This action lets you fix such bugs like switching places amongst generals upon landing on adventure island, not shown quests or elements of collectibles on adventure island, continuous fighting (already destroyed enemies' camps by you or your co-operative players are shown with eternal fighting).

**Important notice!** Very often refresh (F2) can cause a memory leak and as a result your client to freeze with white fog shown on your display - especially on old or very basic PC.

### Specialists

