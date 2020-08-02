# Upgrading NAFLM to the Latest Version

## Warning
**Some of the steps below, if not completed correctly, could corrupt your OBBLM/NAFLM database and make it not only unusable, but render your existing history unusable, it is for this reason we ask you to back up.**

## Basic Steps
1. Back up install directory
2. Back up SQL database
3. Determine existing version
4. Determine game data compatibility
5. Keep key files and settings
6. Install package
7. Remove install.php
8. Replace files/settings
9. Run core panel tasks
10. Play some Blood Bowl!

## 1. Back up install directory
How you do this will depend on your hosting provider/manager software. Generally connect via FTP to your portal installation directory and copy to an offline source.
## 2. Back up SQL database
This also varies depending on hosting provider/manager software. Contact your hosting manager for more information. 
## 3. Determine existing version
Home -> About OBBLM.
* Check OBBLM version 0.97 SVN is current. This is the latest version of OBBLM. 
* **If you have any other number here stop**, and first patch to [NAFLM 1.0](https://github.com/TheNAF/naflm/releases/tag/v1.0) and run \upgrade.php to update your database to the latest version before continuing.
## 4. Determine game data compatibility
Due to number of self patches available for NAFLM and OBBLM it's vital we check that all race 'race_id', players 'pos_id' and star player 'id' are the same. Generally checking the last star players is all that will be required, but ensure to check the 'pos_id' for new positions added post 2016 such as Doom Diver if in your game data file. If you have game_data_bb2016.php and are using that version you will only need to check that file.
Game data files are;
* game_data_bb2016.php (Newest)
* game_data_bb16.php BB2016
* game_data_lrb6x.php LRB6
* game_data_lrb6.php LRB5/6
* game_data.php LRB5 (Oldest)
## 5. Keep key files and settings
Identify and keep the following files aside from your **existing** install as you will need them in full, or to reference to them later on;
* **settings.php**
This file has your install specific settings, of special note is **MySQL database settings**, without these being copied over exactly the same, your install will not be able to access the database.
* **settings_modules**
Module control, in most instances there is no need to keep this, but check you have no changes to the defaults here.
* **localsettings\settings_x.php** (e.g. settings_3.php)
This is your league specific settings including front page layout. Do not copy over the file you are using.
* **css\stylesheetX.css** (e.g. stylesheet6.css or stylesheetredblack.css)
Check which theme you are using. Rename to stylesheet{New Name}.css (e.g. stylesheetnaflm.css). Select in the Admin -> League Preferences Administration page for all leagues that us it.
* **images\Any modified files**
Check no images are custom to your league. Ensure you keep any that are.
## 6. Install package
Overwrite all existing files.
## 7. Remove install.php
Failure to remove will stop your portal from loading.
## 8. Replace files/settings
Replace the sections identified in step 5 as needed, or the complete files if required.
## 9. Run core panel tasks 
Log in to your portal. Access Admin -> OBBLM core panel and run **all four** tasks.
## 10. Play some Blood Bowl!
All praise Nuffle!