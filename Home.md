# CB_Inventory
A Google Apps Script using Google Sheets to manage Chrome devices in a Google Workspace domain.

It grabs a lot of relevant data into a sheet and displays it in various ways.

You can also update/relocate/disable/enable/deprovision/clear/powerwash devices of your choice.

I definitely recommend you read the contents of the scripts before running any functions. If for nothing else at least so you know it looks like it'll only do what I say. Click _Tools /Script editor_ in the Sheets menu to open it to read.

_**The scripts can't do anything at all until you authorise them.**_

And unless you have the proper admin rights you can't read or update any information. This also means that CB_Inventory can be used by delegated limited admins, who are restricted to only their own subsection of your organisation's OUs.

I've run the export from a domain with 60 769 devices without getting a time-out. It did take a while, but it kept going till it was done.

Now, this is not as fancy as _GAT+_, _Gopher for Chrome_, _BetterCloud_ or _Fleet_ or other such professional tools, but it has two advantages. It's free, and, for a lot of people, easier than doing the management with GAM.

**GAM7** can, of course, do all this, but it requires a steady hand.

This little thing works great with copy/paste, and a simple menu with a handful options, _export_, _update_, _enable_, _disable_, _deprovision_, _clear user profiles_, _powerwash/wipe devices_, and some time ago I added a feature to _find_ which OU the most recent user resides in. That data can easily be used to _relocate_ devices there, if you want.

### Link to copyable CB_Inventory.

[CB_Inventory template](https://docs.google.com/spreadsheets/d/1fMRWLtRx5cBug9hdVYAORdhiEN0liL4a2tvTPsC1yl4/copy)

Click the link with your Chromebook admin (often superadmin) account.

Remove _Copy of_ and _- Template_ from name of spreadsheet.

### Export device data
Try to run _CB Inventory / Start_. It should ask for authorisation.

Allow access with your superadmin account (or a delegated admin account with necessary access). Else nothing will work.

The script will open a sidebar, where you can click _Export Devices_ to download all your CBs' data to the sheet called _Devices_.

Do note that the column _Device ID_ is new, and necessary, as all device management is done with _Device ID_ instead of _serial number_.

### Update device data
If you wish to update any devices' data, copy necessary data to the sheet _UpdateCBs_.

If you want to enable or disable devices that too can be done in _UpdateCBs_.

### Deprovision devices
The sheet _DeprovisionCBs_ is for deprovisioning, of course.

Add the devices you wish to deprovision, and for each device, select which type of deprovision. Then run the _Deprovision_ command in the menu.

_On the Deprovision sheet, you are able to also deprovision devices based on serial numbers or asset id_.

### Move devices to the OU where the user is
If you copy devices and most recent user info into the _Dislocated_ sheet (_Device ID_ and _Most Recent User_ columns) and run the _Find users_... function it will list where those most recent users belong into the _Org Unit Path_ column of the _Located_ sheet, and then you can bring that info over to _UpdateCBs_ and move your devices there.

### Delegated admin account
You can let delegated admins manage devices in a subsection of the organisation's OUs. You will need to create a custom admin role with the following admin rights.<br>
Services: Manage Chrome OS Devices<br>
Admin API Privileges: Read Users

### Miscellaneous
All headers have small comments on what you can do and shouldn't.

If you don't want to create a Sheet copy, the scripts are also available here in this repo.

**DO NOTE!** If you copy the scripts from here, instead of copying the entire Sheets file, you will have to enable the API manually. Here's how you do that. Click the following menus.

Tools / Script Editor
Resources
Advanced Google Services

Then click the button for

Admin Directory API

Ok and save.

### Security info
CB_Inventory needs you to authorise some admin / API access to work. If you don't, it will simply not work. I have made sure to only request access that is necessary. So some are read-only, because that's all that CB_Inventory needs. Others are full access, for the same reason.

Here are images of the requests you can expect, and need to allow. Some images could be outdated, as CB_Inventory can do more things now.

<img width="551" height="206" alt="CB_Inventory_2" src="https://github.com/user-attachments/assets/52d32fac-a22d-4722-8e8b-f5010dc87671" />

***

<img width="591" height="433" alt="CB_Inventory_3" src="https://github.com/user-attachments/assets/eab59215-b56f-4323-b5e8-55525a0b0e86" />

***

<img width="573" height="716" alt="CB_Inventory_4" src="https://github.com/user-attachments/assets/a3d47a5a-2cd1-41a7-85de-c0e00eceaa6c" />

***

<img width="588" height="1458" alt="CB_Inventory_5" src="https://github.com/user-attachments/assets/cab7a096-3a58-4f7d-8db8-abf230bfd9da" />

***

<img width="593" height="1446" alt="CB_Inventory_6" src="https://github.com/user-attachments/assets/91d27231-3a57-4db8-be0a-59e5c863988d" />