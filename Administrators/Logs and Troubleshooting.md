## Log
NAFLM now logs all activities carried out by the administrator.

![](images/AL-1.png)

The log will contain important information about changes the administrator or commissioner has
made to a team, like changing treasury or fan factor, for example.

If for instance at the end of your league the winner gets bonus winnings, when added to the team
that will be recorded in the format of

* Date (Day/Month/Date/year/time)
* Message (who did what to what team)

## Troubleshooting

If you run into issues with your site and are seeking help with your install from other obblm users,
you should always provide a link to your site troubleshooting page.

To find your troubleshooting page, simply go to the home page of your obblm install and append
“/troublshoot.php” to the web address. This will bring up a rundown of all the Leagues and
Tournaments in your install to assist in resolving common issues with installs.

![](images/AL-2.png)

## OBBLM Core Panel

The OBBLM Core Panel is where the administrators can synchronise all the data that maybe changed
by config changes elsewhere. In the event of an unexpected issue this panel is often a good first
point of call.

![](images/AL-3.png)

The options here are:

> 1. Synchronise database with game data files. — Run this when having changed the
PHP game data files lib/game_data*.php.

This is for when you introduce or remove the 3 optional races Brettonian, Khorne, Syminian.

> 2. Re-install database back-end procedures and functions. — Run this when having
altered the "house ranking system" definitions in settings.php.

This is for if you change your ranking systems.

> 3. Re-install table indices.

If you have any concerns about how the system is running or there is an update to any of the files,
you can run this option, it will clean up all the functions and install the new details.

> 4. syncAll() — Synchronises all stats, relations and dynamic properties. This may take a few minutes!
This option will do all of the above.