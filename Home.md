# Install Laravel

Install the following two programs:

- [Composer](https://getcomposer.org/download/)
- [NodeJS](https://nodejs.org/en)

Then, install laravel with the following command:
`composer global require laravel/installer`.

Make sure to place Composer's system-wide vendor bin directory in your $PATH so the laravel executable can be located by your system. This directory exists in different locations based on your operating system; however, some common locations include:

- Windows: `%USERPROFILE%\AppData\Roaming\Composer\vendor\bin`
- GNU / Linux Distributions: `$HOME/.config/composer/vendor/bin or $HOME/.composer/vendor/bin`

You could also find the composer's global installation path by running `composer global about` and looking up from the first line.

<br>

Then finally, install all the project dependencies by running: `composer install`.
If you recieve an error when executing this command, and don't have a `composer.lock` file. You need to uncomment the line `extension=fileinfo` from the `php.ini` file in you php installation folder.

If you plan on using a database, make sure to enable the extension for it in the `php.ini` file as well.

# Install Xdebug
Download Xdebug [here](https://xdebug.org/wizard).

Add the following to your `php.ini` file.
```
[XDebug]
xdebug.mode=debug
xdebug.starts_with_request=yes
zend_extension = xdebug
```

<br>

Relaunch your terminal for the changes to apply.
Use the command `php -v` to verify if xbedug was installed correctly.

Then in the debugging windows, create a new launch file. Visual Studio should generate this automatically, upon detecting xDebug. From all the debugger configurations you'll want to run the one that uses the built in server (Not web server).
For this to work, the project files should be in the main folder of the repository, not one level up. This means that the docker compose file is outside of the repository. Furthermore, the artisan server shouldn't be running. This overrides the debugging server.
