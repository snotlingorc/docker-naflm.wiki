To install NAFLM you will need access to the webserver’s file system, so you can unzip the software
and edit the files.

## Setup Database

It is important that we setup the database before we do anything else. As stated previously it is
important that the database user be granted the correct permissions.

If you are using a webhost that has a MySQL wizard this step is very quick.

Please note down the database name and username, and password when you create the database.

* CREATE PROCEDURE
* CREATE FUNCTION
* or CREATE ROUTINE (contains both CREATE PROCEDURE and CREATE FUNCTION).

## Downloading the Software

This project is a living project with functionality being added and errors always being corrected. It is
always a good idea to get the latest copy of the software for each install.

1. Fetch the latest version of OBBLM from http://github.com/TheNAF/naflm

![](images/AI-1.png)

![](images/AI-2.png)

2. Upload this zip file to your webserver

3. Un-zip the archive to the desired location on your webserver. There are no requirements
for the directory name (we will use ‘/nafobblm/’ for simplicity).

## Editing the settings

Before we install the software, we do need to make sure the software has access to the database;
the file you are looking for to edit is:

> settings.php

>This is in the base directory of the nafobblm file system. E.g.
www.myobblmsite.com/nafobblm/settings.php

>This file contains all the base global settings for your league site. There are several places here we
can edit to allow us to turn on or off features. There is one file that we will discuss later that we can
edit for each “League” within the site.

## MySQL Settings

The first part of the file is for the MySQL setting, this tells the software where to look for the
database and how to access the database.
```
$db_name = 'obblmdb'; <- Enter the Database Name here
$db_user = 'root'; <- Enter the Database User here
$db_passwd = ''; <- Enter the Database Users Password here
$db_host = 'localhost'; <- Only edit this if your database is not on the same server as the webhost.
```
Add in the correct information or your Database server and save the file. Right now, you could
install the software however it is better if we finish editing the settings.php file and then install.

## Global Settings

NAFLM uses BB2016 as well as Death Zone 1 & 2, as well as Spike Magazine 1 through to 9. In the
global settings we can include the new races Bretonnia, Daemons of Khorne, and Apes of Wrath (aka
Simyin). As well as setting all the optional rules for the site, the site name and how you want to have
your Rankings system setup.

Any settings that are true or false edit to either true or false, other settings have a comment (in the
software it is denoted by //) that has information about that setting.

### Global Settings
```
$settings['site_name'] = 'My OBBLM portal'; <- Edit Site name .
$settings['default_visitor_league'] = 1; <- ID of default league to show on front page when not logged in OR coach has not selected a home league.
$settings['default_leagues'] = array(1); <- When creating a coach the coach will automatically become a regular coach in leagues with these IDs.
$settings['hide_ES_extensions'] = false; <- Default is false. Hides ES (Extra Stats) tables and ES references.
$rules['bank_threshold'] = 0; <- Default is 0 (banking rule disabled). Amount of team treasury in kilos (k) above which it will count towards the team value (TV). NOTE: 1) This feature is not yet available on a per-league basis, it works across all leagues! 2) When changing this value run "Re-install DB backend procedures and functions" under "DB maintenance" from the "Admin -> Core panel" menu.
$rules['force_IR'] = false; <- Default is false. Setting this to true will remove the ability of selecting 0-0 as 2D6 injury rolls (IR) in match reports (of all leagues).
```
Edit the site name, important for your leagues branding, edit any other settings you need too.

### Custom Races
```
$settings['custom_races'] = array(
'Brettonia' => false,
'Daemons of khorne' => false,
'Apes of wrath' => false,
);
```
Set any of the custom races to true if your site wishes to use them.

### House ranking systems
```
// Rule #1
$hrs[1]['rule'] = array('-pts', '-td', '+smp'); // Sort teams against: most points, then most TDs and then least sportsmanship points.
$hrs[1]['points'] = '3*[won] + 2*[draw] + 1*[lost]'; // The definition of points.
// Rule #2
$hrs[2]['rule'] = array('-pts', '-ki', '-mvp'); // Sort teams against: most points, then most killed and then by most MVPs.
$hrs[2]['points'] = '2*[gf] - 1*[ga]'; // The definition of points.
// Rule #3
$hrs[3]['rule'] = array('-sdiff', '-smp'); // Sort teams against: largest score difference, then most sportsmanship points.
$hrs[3]['points'] = ''; // Points not used.
```

The House ranking system is done per league, you can have multiple leagues using different ranking
systems or all the same or a combination of both, we recommend that experienced Commissioners
only edit the house rules.

For more information about what the setting are; please see the Glossary, House Ranking System
Field Explanation’s.

### Making a House Ranking

When making a house ranking rule you must define two fields in the settings.php file.

These take the following form (in this case, we define house ranking system number 5):
```
$hrs[5]['rule'] = array('+field1', '-field2', '+field3');
$hrs[5]['points'] = 'X*[field4] + Y*[field5] + [field6]';
$hrs[5]['rule']
```
This field must take the form of:
```
array('+field1', '-field2', '+field3');
```
This should be:
> Sort first by least of field1
>
> Sort secondly by most of field2
>
> Sort at last by least of field3

Note: "+" prefix indicates least of (ascending) and "-" most of (descending). You may NOT omit the
+/- prefixes. They are required for every field!

Note: You may define as many entries in the rule you want. It's not limited to 3, like in this example.
```
$hrs[5]['points']
```
This field must take the form of:
```
'X*[field4] + Y*[field5] + [field6]';
```
Where X and Y may by a number or another field itself — e.g. [field7]

A points definition does not have to be a linear combination of fields, e.g. '[field4]/([field5]*[field6])'
is 100% valid.

However, combining in-game specific results to form points is not possible. For example, getting
points for a difference of 3 in Cas or TD in a game is not possible.

Note: If you do not need the points field, because it is not included in the rule field of your ranking
system, then simply leave the "points" definition be equal to "" (i.e. two quotes only).

It is a good idea for starting leagues to use the House Rule 1 $hrs[1] to begin with using the house
rules we will discuss further in the local settings section.

### Save The Changes

Changing the setting before the install takes place there is no further action required; however, if
you are changing them after you have installed the software please see below.

### Saving Changes after Install

IMPORTANT!!!

Once you have changed/added/removed ranking system definitions you must notify OBBLM.

This is done via the admin menu Admin → OBBLM core panel

Here you must:

* ALWAYS select the Re-install DB back-end procedures and functions under DB maintenance.
* IF changes have been made to a points definition which is used in a tournament, you must also run syncAll() under DB synchronisation procedures.

ALSO:

* IF changing/deleting rule numbers you must always make sure tournaments are up to date with the correct ranking system. This may be done via. the admin menu Admin → Management: Tournaments.

## Install Script

Once the Settings file is saved, we are ready to run the install scrip.

Run the install script install.php from your browser and follow all instructions.

To get to the install panel, enter your site address into a browser address bar and append the line
/install.php. e.g. www.myobblmsite.com/nafobblm/install.php if your site is named
www.myobblmsite.com and you installed OBBLM into the directory nafobblm.

![](images/AI-3.png)

Click here.

The Installer will now setup, the database and make sure that everything is ready to go. Everything
will be confirmed on the screen.

![](images/AI-4.png)

Once Successful the installer will rename the install file so you can’t accidentally run it again.

![](images/AI-5.png)

If the see this, then you need to go back and correct the Database settings.