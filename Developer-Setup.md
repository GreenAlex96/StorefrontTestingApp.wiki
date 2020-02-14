**Installations:**
* Php: https://www.php.net/downloads.php
  * Instructions (the other 3 have installers): https://www.sitepoint.com/how-to-install-php-on-windows/
* Php-compatible ide: https://code.visualstudio.com/
* Git: https://git-scm.com/downloads
* Mysql: https://dev.mysql.com/downloads/mysql/

**Steps using Visual Studio Code**
* Ctrl + shift + p -> Git: clone -> https://github.com/GreenAlex96/StorefrontTestingApp.git to pull code down
* Set the php.validation.executablePath in settings.json (ctrl + shift + p -> Open Settings (JSON)
* Set php’s install folder as path variable (windows machine)
* Create new user in mysql. Can be done easily in mysql workbench
* Change login credentials in your database.php and 	dbConnect.php
* Command ‘php -S localhost:8080’ to start the server (within the project folder)
* There is a manual in the githup repo for setup instructions after the website is running
* TODO: Update for email relay service

**Accessing the website without an email sending service:**
* Go to the account creation page
  * Create an account
  * It will throw an error about an email failing to send, that is expected
* That user now exists on the authentication table
  * Update it’s status attribute to 1, that is the check for whether the email has been verified
  * The type attribute is also important. It appears that 0 represents a standard user, while 1 sets it as an admin
* Verify you can login as the new user
