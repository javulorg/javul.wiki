_Under construction_

This page directions on how to setup the site first time on a new server. It also contains directions on how to work with the existing code.

## Setup

Server Setup (if its a Linode server):
1. https://linode.com/docs/getting-started/
2. https://linode.com/docs/getting-started/#setting-the-hostname
3. https://linode.com/docs/web-servers/lamp/install-lamp-stack-on-ubuntu-16-04/

_Directions on how to setup the site for the first time._
See this link for some information: https://github.com/javulorg/javul/blob/master/readme.md

### Further Setup
For Sendmail setup (to prevent email from being as spam), go to the Domain control panel add this record in the DNS settings:

Record Type:    **TXT**      value:    **v=spf1 a mx ip4:45.33.69.159 -all**

Update the IP address with that of the server.

...


## Working with the Existing Code
To understand the overall working of the site, it will be helpful to first take a look  at this page: [Basic Site Functionality](https://github.com/javulorg/javul/wiki/Basic-Site-Functionality)

Laravel Documentation: https://laravel.com/docs/5.2/

You can check route.php file here you will find all the route and change accordingly.

You can find all functions in files under the controller folder. For example if you want to change any unit related functionality, you will find all related functions under UnitsController.php

----
### Setting up on a Local PC
* Install WampServer and run it
* Download Javul code from Github and copy the 'javul-master' folder to the www folder within the Wampserver installation folder
* Rename the newly created folder 'javul-master' to 'javul'
* Type in 'localhost' in the browser. Wamp home page will open up
* Click on MyPHPAdmin, login with 'root' (no pw) and create a DB called 'javul'
* Copy provided ENV file into 'javul' root. In Windows, rename the provided file to '.env.' This will allow the linux type filename to be created.
* Install Composer from: https://getcomposer.org/download/
* When it asks to select PHP.exe, run WampServer and confirm what PHP version is running. Specify the php.exe for that version. Restart your computer. To change your PHP version after WampServer has been installed, Left click on the WampServer when its running and you'll see the option to change the version.
* Browse to the root directory for the 'javul' folder within WampServer. Make sure that composer.json exists in that folder. Run a CMD line in that folder and type in this command: "composer install"
* Run command 'php artisan migrate'
* Run command 'php artisan db:seed'
* Copy provided HTACCESS file into the root folder. The name of this file should be '.htaccess'
* Using your browser, browse to localhost\javul. Website should load


### Email Setup :-
Add your smtp detail on your .env file
* MAIL_DRIVER=smtp
* MAIL_HOST=
* MAIL_PORT=
* MAIL_USERNAME=
* MAIL_PASSWORD=
* MAIL_ENCRYPTION=