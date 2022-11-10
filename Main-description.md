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
11. Press '?' to see all Startup parameters.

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

Update (F2) - sends request to BB server for your home zone to refresh. For example, same action is taken when you go to adventure island or back home for synchronising visual data on your PC display with data on BB game server.
This action lets you fix such bugs like switching places amongst generals upon landing on adventure island, not shown quests or elements of collectibles on adventure island, continuous fighting (already destroyed enemies' camps by you or your co-operative players are shown with eternal fighting).

**Important notice!** Very often update (F2) can cause a memory leak and as a result your client may freeze with white fog shown on your display - especially on old or very basic PC.

### Specialists

Explorer (F3 and Geologist (F4)) - mass/group/individual sending of specialists for searches.

Both items have a similar interface

It is possible to assign task for ALL specialists, for this you have to select a task from drop-down menu and left click with your mouse:

![Client_explorers](https://user-images.githubusercontent.com/117689715/200981082-ff5d46fb-330b-4443-92f8-9e30d1c03acd.jpg)

**Important notice!** If you will select a task for which your specialist is not skilled (for example - to search artefacts or rarities), then this specialist will not be sent anywhere (CANCEL task will be selected by client).

Switch estimated/arrival time lets you observe a time for certain task - total time to search (hrs/min) or arrival time (date/time)

![Client_explorers_est-arrival_time](https://user-images.githubusercontent.com/117689715/200982717-bef90eb1-da0e-4989-94d2-9d4dd96dced9.jpg)

It is possible to assign a task for one specialist or group of specialists. Selection of several specialists can be done with standard Windows tools - press and hold SHIFT and/or CTRL. Also you can simply left mouse click (LMC) on any specialist, hold that LMC and drag mouse down to select required group - then assign a task for them by selecting it from drop-down menu for any of THOSE SELECTED specialists.

![Client_explorers_group-task](https://user-images.githubusercontent.com/117689715/200983541-db97a294-12e0-4701-9aeb-6a382f1267c3.jpg)

To send selected specialists for designated searches simple press SUBMIT

**Important notice!** Mass sending of specialists can be executed only on home island. More time is required to send a large number of specialists (appx 1 specialist can be sent per second - if your PC or internet connection has no lags), therefore do not leave home island prematurely (wait until the last selected specialist will be sent).

Designated tasks for specialists can be saved as templates, which can be used next time. For that there are 2 buttons at the bottom of windows for mass sending of specialists SAVE TEMPLATE and LOAD TEMPLATE

![Client_template](https://user-images.githubusercontent.com/117689715/200986008-87272e52-ac00-431c-8b4c-9eb310e08024.jpg)

By default all those templates are saved in MY DOCUMENTS folder in a form of *.txt files. You can change the saving location for your templates, for this you just need to record any new template and save it in your desired folder. Next time client will offer you to save your template in that new folder.

**Important notice!** New folder for templates will be only changed when you will write a new template into it. Simply opening an old template will not change your default folder for saving. Path to this default folder is saved in settings.json file, do not forget to make a regular backup of this file and keep it separate from working client's folder.

## Buildings

### Buffs (F5)

![client_buffs_start-recording](https://user-images.githubusercontent.com/117689715/201224552-6ee34b88-a966-4ad8-9beb-c80bfbabe18c.jpg)

Buffs' manager has a possibility to save templates for the buildings, which you need to buff later.
Those buildings will be buffed, which are available to buff with READY messages:

![Client_buffs_ready_not-ready](https://user-images.githubusercontent.com/117689715/201222841-3bf970c9-995f-49a5-b6c1-a83390713eba.jpg)

**Important notice!** Your template will work only in that zone where it has been recorded, i.e. if you recorded template on your fiend's island - you have to open it on it, otherwise you will get WRONG ZONE error.

![Client_buffs_wrong-zone](https://user-images.githubusercontent.com/117689715/201222876-bf34824b-6254-4101-bd43-b2a404bfe43e.jpg)

At the bottom of this buffs' information window a total quantity of buffs needed for task (template) will be displayed. To apply buffs simply press SUBMIT. This list of buffs can be edited, removing (click on cross next to message) or add more buffs by pressing RECORD MORE button.

![Client_buffs_record_more](https://user-images.githubusercontent.com/117689715/201224628-089faff0-a844-4356-9c79-ebee07304ec6.jpg)

By default all those templates are saved in MY DOCUMENTS folder in a form of *.txt files. You can change the saving location for your templates, for this you just need to record any new template and save it in your desired folder. Next time client will offer you to save your template in that new folder.

### Production (F7)



