# Initial start - elements on the start screen

![client-launcher_numbered](https://github.com/fedorovvl/tso_client/assets/117689715/717774c8-ca5e-4e83-bf37-0fdb28f68230)

1. Version of a client.
2. Email for login (normally your email, which is registered with your Ubisoft account).
3. Password.
4. Drop-down menu for servers' selection. To play on test server select "Testing" at the bottom of the list. :warning: Starting a client on Testing server will overwrite current SWF flash file (client.swf) in actual client's folder (9). If you want to avoid this, you have to use an additional parameter when starting the client `--tsofolder name of the folder` (rev. [Startup parameters to start a client](#startup-parameters)).
5. Client's status. To start a game, wait until LET'S  PLAY message will appear.
6. Start a game on a selected server.
7. Check box for saving current settings - login, password and a play server.
8. Close client.
9. This button opens the client's actual folder (%localappdata%\tso_portable).
10. Deleting a content of USERSCRIPTS folder inside TSO_PORTABLE folder, by default -  %localappdata%\tso_portable\userscripts. 
11. Press '?' to see all Startup parameters. (rev. [Startup parameters to start a client](#startup-parameters)).

## Startup parameters. 

You can use some parameters for client shortcut, click on '?' to see all

Complete list appears after left clicking on a question mark in clown cap:

![client_parameters](https://github.com/fedorovvl/tso_client/assets/117689715/079c48dc-dc02-441c-94c0-1f6d11fc38d5)

You can use some parameters below in client's shortcut:

![client_shortcut_parameter](https://github.com/fedorovvl/tso_client/assets/117689715/d7109d7d-60f3-4a90-852c-d6ba9a1efe1c)

<details><summary> Startup parameters (press on :arrow_forward: to spread the complete list with detailed description) </summary> 

`client.exe --debug` - creates a debug.txt file with an error report in case of failure

`client.exe --lang [de|us|en|fr|ru|pl|es2|es|nl|cz|pt|it|el|ro]` - changes the game interface language. For ex., `client.exe --lang de` allows to play with German on EU server

`client.exe --login blabla@gmail.com --password password` - set login _blabla@gmail.com _and password _password_ to start client

`client.exe --skip` - allows to skip up to date checking of client.swf (this parameter will be useful in any problems with sirris.tsomaps.com). Warning! To update client.swf you will need to remove it after maintenance.

`client.exe --autologin` - allows to start client with login/password from setting.dat

`client.exe --autologin --collect` - same as the previous one, but with collectible item highlights. Warning! UbiCollect should be running!

`client.exe --window [fullscreen|maximized]` - start game fullscreen or in maximized window

`client.exe --config file.dat` - allow to start client with login/password from custom file.dat. You can use different config files for different accounts in one folder. If file does not exist settings.dat will be created, you should rename it to file.dat or whatever name you prefer.

`client.exe --clientconfig your_nickname.json`. Upon first start client creates file with settings named like your_nickname.json in folder tso_portable instead of settings.json. Here client keeps settings such as template folders, user scripts, default filters. This could be useful for those who has multiple accounts on the same computer. :bulb: Keep in mind: here NICKNAME is not your avatar name from the game but registered parameter (json file name). Upon next start client will be reading and running settings from this file.

`client.exe --fastlogin`. **Not recommended unless you understand possible problems. Read carefully this paragraph. **.  Parameter allows you to skip all Ubisoft authorization steps and run client instantly. First run should be done without this parameter, it writes authorization token to file settings.dat and then uses it for subsequent auth. **Any log-in from another place (from another computer, from browser to Settlers main page and so on) will make this token invalid and you will get error (guy with a hammer) on the next client start.**

![client_connection_issue](https://github.com/fedorovvl/tso_client/assets/117689715/ddde73be-2de2-4c2e-a212-e24ab74ea785)

A fact was established that this authorisation token lasts practically forever (was actual for about 10 days) and was not expired even after BB maintenance. To get a new token you have to start a client without this parameter --fastlogin. :bulb: When you start a client without this parameter --fastlogin, file *.dat (normally it's settings.dat unless you configured another file) will configure and save an information about such parameters as language interface, game's window size, UbiCollect utility, client config file and debug file. Next time when you start a client WITH --fastlogin parameter - all the previous parameters will be saved too.

Additionally settings.dat keeps information about your language, window, collect, clientconfig and so on if they were specified during start. This actually means if you first run "client.exe --lang ru --window maximized --collect", second run "client.exe --fastlogin" will start with Russian language, maximized window and UbiCollect enabled.

`client.exe --tsofolder some_folder_name` - allows to set alternative folder for working files instead of tso_portable. Useful for multiple accounts on the same computer or for playing on test server.

`client.exe --http_timeout 60000` - sets timeout for server connection in milliseconds. Default value is 20000 miliseconds. Could be useful if your internet connection is slow or unstable. Typical reason to increase it - authorization error by timeout. 

Example:

`client.exe --autologin --config julius.dat --clientconfig julius.json --login "xxx@gmail.com" --password mypassword --lang ru --collect --http_timeout 60000`
</details>

# Client's browser with a game
## Context references by sections

![client_info](https://github.com/fedorovvl/tso_client/assets/117689715/474fc2c0-900c-4285-859e-03c12fee806f)

Above posted sign as a blue encircled letter "i" in the left upper corner in every client's window is a link to corresponding wiki section.

## Client's header

![client_header_grouped_1563](https://github.com/fedorovvl/tso_client/assets/117689715/2d9f7b02-87a6-4ced-8ded-3a378ea64a9a)

![client_header_1563](https://github.com/fedorovvl/tso_client/assets/117689715/40d06f6e-e786-4b0f-a0ac-b9c2a659854c)

In client's header you can see the name of TSO server and a player's nickname (example shows "Game Server" as a server and EU_player name of the player as an example).

It has GROUPED (first picture) or LINEAR (second picture) view. This can be set in general options for convenience of any particular player.
Relates to TSO client's version 1.5.6.3

## Menu - General

![client_general_menu](https://github.com/fedorovvl/tso_client/assets/117689715/7309d607-8a0f-418f-b04d-b2c500f51845)

## Options

![client_general_options](https://github.com/fedorovvl/tso_client/assets/117689715/2532a498-866e-43d9-aacc-4a3c600eeb57)

First four parameters allow you to select a style of menu (grouped or linear), set a visual effect for your zone - filter - and date/time format.

Parameter **Template history depth (LRU)** set a quantity of last used templates (rev. [Menu - LRU](#menu-lru)).

Parameters **Geologists/Explorers/Buffs/Buildings/Army/Battles template** allow you to select the folders for respective templates.
By default all the templates are saved in MY DOCUMENTS folder/ To select a different folder, press on **SELECT**, find a desired folder then press **SELECT FOLDER** button

![select_folder_template](https://github.com/fedorovvl/tso_client/assets/117689715/33de73c0-54d4-42df-94e0-f0716e1eba82)

:warning: In this window only **FOLDERS** are shown. Do not worry if you don't see your previously saved templates if you have them placed there.
They are simple not visible in this window.
All the actions for folder selection have to be repeated for every type of template.

![geo_exp_default_task](https://github.com/fedorovvl/tso_client/assets/117689715/cb53647f-0d81-48b0-98d6-2a9d10038c28)

If you have the above switch ON, then Saving any template into folder different from the one by default will automatically renew the corresponding parameter in "OPTIONS" and will this new folder as a default one for this type of template.

The otherwise is true - switch OFF - will not change the default folders

Parameters **Geologists/explorers default tasks** let you set the default tasks for your specialists: when selecting task for Geologists or Explorers this default task will be offered automatically to every specialists regardless of their type or skills. To set a task with regards to type of specialist use fine option in [Menu - Specialists](*menu-specialists).

**Specialists sorting time** - lets you set a sort type when apply a template (DESCENDING or ACSENDING order).

Parameters of color indication for positions of generals and camps are described in section [Typical Warfare](*typical-warfare) in more details.

![options_color_indication](https://github.com/fedorovvl/tso_client/assets/117689715/c107d827-4095-4e14-8a76-e79edd364933)

A switch **Fast building access type**:

![fast_bulding_switch_carousel](https://github.com/fedorovvl/tso_client/assets/117689715/fe82b712-9224-4748-a500-ae631bff6390)

lets you to set a view for function "Building - Visit" in those cases when you have more than one building of the same type. "Carousel" - will be cyclically switching to the next building, when "Max level" will be switching to the building upgraded to higher level. May be convenient for those who has, for example, one Chocolatier upgraded to maximum and you always want to see it first as the rest of the same buildings simply will be repeating its production.

A switch "Buff buildings"

![buff_buildings_all](https://github.com/fedorovvl/tso_client/assets/117689715/bdedd324-7a00-45c6-b7c4-2ffe472bcb5e)

sets an action for function "Buffs", if a switch is greyed out and set to "All buildings", then buffs will be applied to all buildings from template including those sleeping and upgrading ones. If it's turned ON blued and shows "Only active", obviously, sleeping (stopped) and upgrading buildings will not be buffed (skipped).

Next three parameters allow you to set a built-in highlighter for collectibles items. Turning it ON/OFF requires restart of a client. Balls and their glow can be selected individually depending of player's will.

![collectibles_highlighter_options](https://github.com/fedorovvl/tso_client/assets/117689715/d1a81a9e-5650-4a23-a985-777b9dba9184)

:warning: All the settings are saved in file settings.json in actual client's folder (tso_portable). DO not forget to make reserve copy of it regularly and keep it in different folder from client.
If you are multi-account player and play on the same PC, then this file will be actual for all accounts. To avoid this situation use the following startup parameter: `--clientconfig NICKNAME` (rev. [Startup parameters](#startup-parameters)).
***

## Hotkeys

![hotkeys](https://github.com/fedorovvl/tso_client/assets/117689715/b5a776b1-11be-4c70-8a16-b700216badbe)

In this window you can assign hotkeys for quick start any of elements from the menu. To re-assign already registered hotkey, simply left click on left field MASTER KEY where it is already written and press your own key or combination of ones. In an example below you can see where CTRL+F2 reassigned instead of F2 to refresh your play zone.

![new_hotkey](https://github.com/fedorovvl/tso_client/assets/117689715/5dbd7bec-c0c6-4753-93af-bbbca7174cd2)

To add a new hotkey for the element, which is currently not in the list, simply press ADD button in the lower left corner of the window, select a desired element from the drop-down menu and assign a key or combination of ones in the left MASTER KEY filed as per picture below:

![add_hotkey](https://github.com/fedorovvl/tso_client/assets/117689715/4db4fbc0-88b4-442c-b384-7420c20168bb)

Do not forget to press SAVE button for your changes to take effect.

## Filter

This function allows you to apply any of provided visual effects. It will be applied to your Home Zone, Adventure Zone or Friend's Island Zone. Selected filter lasts until client restarts, but can be set as a permanent visual effect in filter by default [Options](#options)
There are currently 15 filters in a game including NONE option (filter will be set as per server by default).

![filter](https://github.com/fedorovvl/tso_client/assets/117689715/c4cd71d3-6c6a-4d37-87b4-9f751178dcb2)

## Update

Applies forced zone refresh.

Update (F2) - sends request to BB server for your home zone to refresh. For example, same action is taken when you go to adventure island or back home for synchronizing visual data on your PC display with data on BB game server.
This action lets you fix such bugs like switching places amongst generals upon landing on adventure island, not shown quests or elements of collectibles on adventure island, continuous fighting (already destroyed enemies' camps by you or your co-operative players are shown with eternal fighting).

**Important notice!** Very often update (F2) can cause a memory leak and as a result your client may freeze with white fog shown on your display - especially on old or very basic PC. This problem partly can be resolved by turning a switch "Force use GC" ON in [Options](#options) - forced garbage collector.

## Debug window

This is a console to input a service information during running your own scripts.

If you are not familiar with this - it is better not to touch it :)

# Menu - LRU

![LRU](https://github.com/fedorovvl/tso_client/assets/117689715/a68cc0ad-3947-47e1-aa91-20294ae43374)

This is a history of last recently used (LRU) templates. It is shown as a list.
Quantity (up to 10) of templates to display can be set in [Options](#options):

![LRU_Options](https://github.com/fedorovvl/tso_client/assets/117689715/3561784a-75be-42ea-ad47-3fd97b04db5b)

:bulb: You can assign a dedicated hotkey to open last template in [Hotkeys](#hotkeys) and thus open and run last template for Mundane Warfare to transfer/assign/attack

# Menu - Specialists

![menu_spec](https://github.com/fedorovvl/tso_client/assets/117689715/489b6075-5696-4a5b-8bf9-3a3be2148542)

## Explorer/Geologist

Scripts for mass sending specialists for searching

Version | Task (What to do) | How to set up (click on picture to expand, opens in separate window)
:--- | :--- | :--- |
V1. Assign separate task to separate specialist | Select a task from drop-down menu on the right from specialist |[![spec_v1](https://github.com/fedorovvl/tso_client/assets/117689715/76e27462-ebc1-4cfd-8681-4b57bf3adc66)](https://github.com/fedorovvl/tso_client/assets/117689715/76e27462-ebc1-4cfd-8681-4b57bf3adc66) |
V2. Assign one task to all specialists | Select a task from top header as per picture on the right |[![spec_v2](https://github.com/fedorovvl/tso_client/assets/117689715/3d403494-9155-40f2-adfa-6603ff31fbad)](https://github.com/fedorovvl/tso_client/assets/117689715/3d403494-9155-40f2-adfa-6603ff31fbad) |
V3. Assign one task to several specialists | Left click and drag with your mouse selecting desired group as per picture on the right. Select a task from drop down menu on your right |[![spec_v3](https://github.com/fedorovvl/tso_client/assets/117689715/21481e8f-49f6-4dc1-9f24-ade8d67360eb)](https://github.com/fedorovvl/tso_client/assets/117689715/21481e8f-49f6-4dc1-9f24-ade8d67360eb) |
V4. Assign a specific task to specific TYPE of specialists | Click on a cog in the left upper corner of the window and select a desired task from drop-down menu on the right from TYPE of specialists as per picture on the right |[![spec_v4](https://github.com/fedorovvl/tso_client/assets/117689715/8f235b2e-8565-4707-90d7-1d30145a86fa)](https://github.com/fedorovvl/tso_client/assets/117689715/8f235b2e-8565-4707-90d7-1d30145a86fa)

:warning: If you will select a task for which your specialist is not skilled (for example - to search artefacts or rarities), then this specialist will not be sent anywhere (CANCEL task will be selected by client).

Switch needed/arrival time lets you to observe a time for certain task - total time to search (hrs/min) or estimated arrival time (date/time)

Needed time | Arrival time
:--- | :--- | 
![spec_time](https://github.com/fedorovvl/tso_client/assets/117689715/54ffa4b9-2afd-490f-b7c0-43942fb567ec) | ![spec_return](https://github.com/fedorovvl/tso_client/assets/117689715/2decb132-281d-4ef4-84af-9a29cfe2aa05) |

There is an information about depleted deposits at the meantime in upper part of window when you select the tasks for geologists:

![spec_depleted_deposits](https://github.com/fedorovvl/tso_client/assets/117689715/a921d76a-531f-4d4a-9453-cae5ea178d39)

:warning: If you demolished depleted deposit, it will not be shown in this window

To send specialists to selected searches click on **SUBMIT**

:warning: Sending of specialists can only be done when you are on your home island. To send a large numbers of specialists more time is needed, therefore, be patient, stay on your home island until last specialists will be sent for searching, otherwise some specialists will stay home unassigned.
💡 Estimate time in a simple way: approximately 1 second per specialist is needed. If you have, say, 200 explorers, you need roughly 3 minutes 20 seconds to send them all for searching.

Assigned tasks are possible to save as templates to use it in the game later. For this buttons "Save as template" and "Load template" are designed at the bottom of the window. Templates will be saved in the folder set in [Options](#options)

![spec_save_load](https://github.com/fedorovvl/tso_client/assets/117689715/9f452845-e2c7-4fb3-8694-b361f6678e28)

To search a certain specialist/type start typing his/her name in the field **Name**
 
![spec_type](https://github.com/fedorovvl/tso_client/assets/117689715/4101d829-8b75-4183-8370-e7d34d43b6b1)

:warning: When selecting default task for one or several specialists, it is important to understand the priorities when you assign tasks to specialists:
User's template - Options by type of specialists (a cog in upper left corner of the window) - Default options for all specialists (section [OPTIONS](#options)).
In other words, a task from your template will be assigned first; if there is no such a task, then task by type of specialists will be assigned; if there is no such a task either, then a task from options by default will be assigned for all specialists.

***

## Mundane Warfare

Starting from a client version 1.5.6.2, a script allows you to create and use templates for all the actions regarding the completion of adventures: assigning troops to generals, positioning generals in certain places, moving between the islands and alongside the map and also sending attacks to enemy camps.

### Template creation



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

Production manager can start or stop your production buildings. It acts the same with previously described Buffs' manager. All we have to do  - start recording building, select the desired buildings, stop them and save template when needed for the next use. The list of buildings can be redacted with removing/adding more buildings the same way we did with our Buffs' manager. The status of every building can be viewed in information window together with a switch which lets you stop the buildings (grey position) or start them (blue position) as per picture below:

![Client_start-stop_production](https://user-images.githubusercontent.com/117689715/201227362-7e266e1b-2896-4a4b-abcb-6535b7921f7a.jpg)

Start/stop option can be applied as for separate buildings or for all buildings. For individual building use the switch next to it from the left, for all group use the top switch left from QUESTS header. To change the status of the buildings after you have made your selection press SUBMIT button at the right bottom. +/- 1 sec is required for changing start/stop status of 1 single building,, therefore, be patient and wait until all buildings will be stopped or started, do not leave your home zone or close your client.

By default all those templates are saved in MY DOCUMENTS folder in a form of *.txt files. You can change the saving location for your templates, for this you just need to record any new template and save it in your desired folder. Next time client will offer you to save your template in that new folder.

### Timed production (F8)

Menu item which allows you to view all your production queues in all cultural buildings like Provision House, Rarity Provision House, Bookbinder, Adventure bookbinder, Black trees, barracks, elite barracks, etc.

![Client_timed-production](https://user-images.githubusercontent.com/117689715/201230990-5c05be29-5d65-4e5f-aed6-67f47519e578.jpg)

Here we can view the queue size, quantity of tasks, estimated time and completion time, total production time and date/time of production completion respectively. Pressing on opposite arrows from the left of building will spread its production queue as per picture below:

![Client_timed-production_queue](https://user-images.githubusercontent.com/117689715/201233827-c2454a1a-921a-4aeb-94c3-74b3542ddca0.jpg)

Cooldown time will be shown for those buildings, which have need a time to recover:

![Client_timed-production_cooldown](https://user-images.githubusercontent.com/117689715/201234064-55589813-a232-4bb5-baad-0bf7463bcb98.jpg)

In future it is planned to expand the functions of this windows by adding possibility to move to particular building by clicking to it. (We will inform you when this will be done)

## Tools

This section is designed for user scripts' management, which have become available since client's version 1.5.0.0 has become available to download.

**Important notice!** DO not install scripts manually from unknown authors by simple copying them to designated client's folder. Intruders can seriously compromise or harm your computer using harmful code implemented into the scripts. All the installed scripts from this menu are checked personally by SirriS and can be regarded as trusted. At the meantime we have very active Portuguese player  MkFera, who creates scripts for all community of TSO players, for what its extremely thankful to him!

Also, we are very thankful to SirriS who is constantly developing and fixes TSO client and also helps to create various scripts for it.

UPDATE - reloading all user scripts. DO not forget to press UPDATE after their changing/renewing.

OPTIONS

![Client_tools_community-progress](https://user-images.githubusercontent.com/117689715/201235998-95d37496-4d33-4567-a1d2-f97dcd4d6090.jpg)

Script information: fileName - name of the script, ScriptName - short name, Author - script writer, Description - short script definition.

Status -  script status: OK - actual script, file? - script is gained from untrusted source (possibly written and installed by you, therefore you realise what you do), mismatch - script is different from actual (updated) version on GitHub.

Installed - checkmarks are ticked in boxes for those scripts, which are actually installed on your client, empty boxes against other scripts show that those scripts are available for installation on GitHub.

To install new scripts check the needed boxes and press SUBMIT button. To update/fix already installed scripts press FIX MISMATCH button and all your checked scripts will be actualised. DO not forget to press UPDATE button after scripts installation/renewal for TSO client to load those scripts.

At the bottom of this menu all your user scripts will be displayed and any hot key will be shown if available:

![CLient_tools_menu_description](https://user-images.githubusercontent.com/117689715/201237692-c92745b0-a67c-47bc-a9a2-36d179cc85e3.jpg)

## Shady dealings (F6)

New game feature. Shady dealings (auction with classic bidding process) conducted every week from Friday to Sunday. A lot itself will be predetermined automatically by BB server as well as a resource, for which it will be sold. Players cannot interfere in selecting those lots, they can just place a bid with a purpose to buy it as per classic auction process. The goods posted for sale are the same for all players zones. At the same time the goods sell separately for every particular zone. All UNUSED/OVERRIDEN bids will be returned to their buyers, but at the moment there is a bug in this game, which BB has promised to fix in the nearest future. Until the end of auction your bid can be be overridden by any player. The winner will become that player who will make the last greatest bid at the time the auction ends. Auction ends 21:00 GMT for EU Sandycove players. Please note, the time for auction is not synchronised between different players and their time zones, therefore somebody will have the end of auction later/earlier than others and vice versa.

Before starting to place bids you have to pay membership one-off payment which is currently stands at 10,000 gold coins

![Client_shady-dealing_membersgip](https://user-images.githubusercontent.com/117689715/201240293-a67a7cf0-4ff4-4a1f-907c-9112a4589381.jpg)

After that, the window for active auction will have the following view:

![client_shady-dealing_no_items](https://user-images.githubusercontent.com/117689715/201240369-dc046bf2-7471-4fef-814f-c1828b5e68cb.jpg)

Auction starts on Friday at 09:00 GMT. If you have paid one-off membership fee, then you will see the following window below with an information about a current lot, resources, for which it is trading, lot start price and increment amount, number of already made bids and a player, who is currently the highest bidder for this lot.

![Client_shady-dealings_live](https://user-images.githubusercontent.com/117689715/201395982-f669742f-6467-4117-bb28-ef7c594dc9ae.jpg)

To place a bid, you need to have required amount of resources, for which lot is trading, in your storage (this information is available to view in shady dealings information window "You have: XXXXXX Mahogany planks")

**Important notice!** - resources can be accounted for only those in storage and not in you STAR menu!

If you have enough resources and you are ready to take part in trading, press PLACE BID button, then RELOAD at the bottom of the window. Until the end of auction your bid can be overridden by any player. The winner will be the player who will place the highest bid before the end of auction. Auction ends at 21:00 GMT. Take a note, that a time is not synchronised in the game between players in different geographical time zones, therefore someone can see the auction ends earlier/later than the others. If you won this lot, you will get in-game email with sold item in about 20-30 minutes after the end of auction.