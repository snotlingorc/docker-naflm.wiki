NAFLM Installation Guide

(To be replaced with the information from the PDF document)
Copy files to the webroot of you hosting provider. How to do this will depend on your hosting system. It is beyond the scope of this document.

Create the database, the process for doing this will depend on your hosting provider. Some will give you access to phpMyAdmin, in which case, log in the console and create the user and database. The details are beyond the scope of this document.
  

Edit settings.php and enter the database settings:
```
$db_name   = 'obblmdb';
$db_user   = 'root';
$db_passwd = '';
$db_host   = 'localhost';
```
 
Go to the webserver, for example https://myhost.com/naflm/install.php

If hosting is setup correctly, you will see the install screen:

![](images/install-screen.png)

Press the "Setup DB for NAFLM" button. If all went well, you will see the progess of the database creation scripts/

![](images/install-screen2.png)

You can either use the link on the page to go the main page, or change the URL to https://myhost.com/naflm
and log in with the root user. Default password is set to root as well. You will want to change this first.

![](images/main.png)

Press the Login link on the menu bar and enter the login and password

![](images/login.png)

During your first login, it will run any database update scripts. This is normal. You will see output like the following:

![](images/updates.png)

with the following notice under the banner:

![](images/installed.png)

Don't forget to change the default password. Under the "Admin" select "User Management".

![](images/password.png)

Scroll down to the "Change coach password" box and enter the "root" username and enter a new password and press "Change password".

![](images/password2.png)

You are now all set and ready to go!