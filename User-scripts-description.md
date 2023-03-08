List of available user scripts at present and their description

### Collectibles (Ctrl + F4)

Very simple but at the same time very useful script, which allows you to pick up all collectibles on your home island and on adventure island. It also can highlight those collectibles on your friends' islands. Besides that, this script works in all your scenarios and mini adventures as in THE LOST SKULL (picks up trees) and in ARCTIC EXPLOSIONS (picks up crates and handcarts). Script picks up all quests' collectibles at the moment they become available for picking. Also this script successfully runs on retro scenarios during anniversary event. It can lag a bit, please, remember to run it about 203 times to make sure it will do the job properly.

### Guild (by MkFera)

This script displays you information about your guild and all your guild members. This information actually doubles information from the shield in guild menu from the bottom menu in your client, but it has one advantage - running this script, you have a possibility to export this text into csv-file for the purpose to create some kind of statistics and analytics for fun sites.

### Charming deposits (by MkFera with Skelgaard)

Deposit's manager for your home island and for friend's islands. You may select a type of deposit:

![Client_charm-deposits](https://user-images.githubusercontent.com/117689715/201449633-76be4374-940c-45c5-839c-eaab30aa8321.jpg)

Pressing on target sign from right side will move you to that deposit. Manager has a convenient monitoring flower farm and cemeteries during Valentine and Halloween event

![Client_charm-deposit_move](https://user-images.githubusercontent.com/117689715/201449778-1d846b79-9df5-455a-8878-3ade44706a01.jpg)

### Spec duty (by SirriS)

Simple information window about your "busy" (sent on task) specialists.

There are buttons to select specialists, for which you want to see info. They are located at the bottom:

![Client_spec-duty_bottom-buttons](https://user-images.githubusercontent.com/117689715/201452483-daef70af-d5a7-45c6-bf6e-28be2d2464ad.jpg)

It shows current time for task (hours:minutes) and time for returning (date/time) for explorers and geologists

![Client_spec-duty](https://user-images.githubusercontent.com/117689715/201452600-29c6f417-f09a-4c01-993e-cacb51708f6d.jpg)

Also it shows estimated time of arrival for generals travelling to adventure or to your home island:

![Client_spec-duty_generals](https://user-images.githubusercontent.com/117689715/201452660-ac26c9cd-7170-4dac-85a8-f51aec189713.jpg)

### Friends (Ctrl + F5) by MkFera and SirriS

![Client_Friends](https://user-images.githubusercontent.com/117689715/201452949-4d67aac3-d46e-4fc9-8d91-db75fd64a95f.jpg)

This is a very convenient script to get information about all your friends and guild members. A list can by sorted by any  of header's fields (Commands), for that you have to click on that header's filed, next click will sort friends in a reverse order.

![Client_friends_header](https://user-images.githubusercontent.com/117689715/201452967-488986a6-260b-4e5c-a644-c2a91404632c.jpg)

Also SirriS has added quick search for any friend - that list is filtering interactively with every input symbol

![Client_friends_search](https://user-images.githubusercontent.com/117689715/201453032-58230320-9afc-48aa-a31b-09f59f698945.jpg)

Click on heart next to STATUS or GUILD will select only those friends who is currently online and/or those who is your guild member, the heart will turn blue. Next click will turn the heart red (filter offline friends first)

![Client_friends_status](https://user-images.githubusercontent.com/117689715/201453137-b7360585-5940-46dc-a0c4-ac5711805b41.jpg)

Commands:

![Client_Friends_commands](https://user-images.githubusercontent.com/117689715/201453289-7204cac5-524a-42ec-b232-42d12ca86abb.jpg)

Clicking on binocular will transfer you to that friend's island (visit friend's island command)
Clicking on blue double silhouette (middle icon) will open chat to that friend (whisper to friend command)
Clicking on resources (right icon) will open window to send trades for that friend (trade command)

### Generals by MkFera

This is the most functional and actively changing script for today

Options menu

![2023-03-08_12h40_29](https://user-images.githubusercontent.com/114618057/223774411-8d17c782-5662-4530-9416-98ae04a92985.png)

Sort by name - switch sorting order from alphabetical order to any order. It is not possible to determine the principle of sorting in any order, but it will by clarified in future.

Hide Guests - switch viewing co-op friend's generals in adventures, where there are more than one general participates.

Hide Unselected - switch viewing all generals or only selected ones (switch is off on picture).

Exclude Star Menu - switch viewing all generals or only those who is not currently in your STAR menu (switch is off on picture).

Selected First -  switch sorting all generals or only selected ones (switch is off on picture).

Shortcuts - click the icon ![2023-03-08_12h41_38](https://user-images.githubusercontent.com/114618057/223774659-7ad25a11-3796-46b5-802b-2859ec3d02dc.png)  and select the main folder where your general templates are located so your scripts 
so the templates will be available directly through the menu
![2023-03-08_12h44_54](https://user-images.githubusercontent.com/114618057/223775486-89a581b5-5f61-45c0-802e-9ca8f99df7c7.png)


With switches turned on press UPDATE to refresh your viewing/sorting.

Click on NAME/STAR MENU/ARMY in header will sort the list of generals, next click will change sorting in reverse order. Click on any general on header will select all the generals of that type

![Client_generals](https://user-images.githubusercontent.com/117689715/201454009-2b3d1436-df56-4725-9464-c9adebb6e6f6.jpg)

Selected generals can be saved as a template for the next selection and loading.

By default all those templates are saved in MY DOCUMENTS folder in a form of *.txt files. You can change the saving location for your templates, for this you just need to record any new template and save it in your desired folder. Next time client will offer you to save your template in that new folder.

** Important notice! ** New folder for templates will be only changed when you will write a new template into it. Simply opening an old template will not change your default folder for saving. Path to this default folder is saved in settings.json file, do not forget to make a regular backup of this file and keep it separate from working client's folder.

List of generals and their skill tree can be viewed not only on your own island for your generals but also for your friend's generals (for that you have to run this script on his island) or for all participants in co-op adventure (run this script in co-op adventure).

Button SEND allows you to send selected generals to star menu, in your own or hosted adventure (hosted adventure will be marked with asterisk * ). If you will run this script on adventure island you will also have a possibility to send generals to star menu/home/hosted (or your own) adventure.

It is not possible to assign troops to generals running this script at the moment!

### Features for advanced players

If you would like to add your own HOT KEYS for any script, you can do it as follows:

You can create a *.txt file in your %localappdata%\temp\tso_portable\usersripts folder with one or several lines like this:

`addKeybBind(reloadScripts, 82, true);`

reloadScripts - function, which runs when pressing HOT KEY - can be also viewed in files with scripts.

82 - HOT KEY code (can be used from [here](https://www.toptal.com/developers/keycode/table-of-all-keycodes))

true - attribute to combine CTRL key

Convenient HOT KEYS also can be added not only for user scripts but also for system scripts in this %localappdata%\temp\tso_portable\sripts folder, which is written by SirriS.

### Building List and monitoring

The monitoring script generates two new commands in the tools menu
- Building list
- Building monitor

Monitoring allows you to keep under control the situation of the buildings whether they are uploading or catalyzed.

How Monitoring works:
First go to Buildings List, look for and mark which buildings you want to be monitored
- The "Mark Upgrading" button adds all those buildings currently being updated to the list of monitored buildings.
- The "Clear selected" button removes from the list of monitored buildings all those that are marked for updating.

![2023-03-03_10h12_42](https://user-images.githubusercontent.com/114618057/222742572-31dd877c-a0ef-4505-9839-a5893c3afaa1.png)


After that, they will appear available in the Buildings Monitor command.
In this window you can:
- enable/disable the notification
- for each of the buildings , decide whether to be notified when the upgrade ends or when the buff ends
- define which sound to play for each notification type
- enable/disable if the sound can played even when the game has the mute option activated
- how many minutes to check the situation of the buildings.

![2023-03-03_10h13_48](https://user-images.githubusercontent.com/114618057/222742678-1bc99149-b776-4cd5-87c3-8bfa3e5efcd3.png)

### Adventures shortcuts

After having prepared the macros for the entire adventure, we can organize them in the shortcut manager for adventures.

![image](https://user-images.githubusercontent.com/114618057/222903924-e5b0e876-8f3c-4838-9c29-25a761e8c96a.png)

First, let's go into options , let's choose "Add" and give the group a name, for example if I'm going to create the group of macros for the adventure Woodcutter, I'm going to call it Woodcutter.
Done, it will appear in the list
![image](https://user-images.githubusercontent.com/114618057/222904006-dc5ccc37-7355-413b-ba05-c7396a019ca3.png)

Let's select our group, and ad one let's add the macros
![image](https://user-images.githubusercontent.com/114618057/222904050-c3d18f92-f391-4fd5-b360-83fec3646987.png)

When finished, just press "Save changes" now our shortcuts are available in the menu
![image](https://user-images.githubusercontent.com/114618057/222904094-3faddae3-3ee3-425e-ab9b-45c11ce8edcb.png)

if you want to create subgroups , when editing the macros,

![2023-03-08_12h24_54](https://user-images.githubusercontent.com/114618057/223770655-4432cc13-d7bb-456b-a429-ba2bf07cf454.png)

![2023-03-08_12h25_50](https://user-images.githubusercontent.com/114618057/223770885-aceabd7c-2b2e-4b12-8428-a9bcb6348c28.png)

 execute the Add command again, name the subgroup and confirm. 
![2023-03-08_12h27_11](https://user-images.githubusercontent.com/114618057/223771200-7c08ebff-e550-4884-b1ea-710b965216dc.png)

now you can add the macros in the subgroup
![2023-03-08_12h27_31](https://user-images.githubusercontent.com/114618057/223771359-0e2e950c-43e2-4c76-9551-3fab16e1a596.png)

![2023-03-08_12h28_30](https://user-images.githubusercontent.com/114618057/223771533-9f140d20-7f23-4e0c-bf40-c54d8d916a0e.png)
