## Installation

To get started using BFF, download one of the pre-build binaries for your system from the [release page](https://github.com/BruteForceFencer/bff/releases).  The entire application is contained within what the downloaded folder.  No installation is required beyond downloading.

## Basic Usage

On Mac OS X and Linux, type the following command in your shell (not including the '$'):

    $ ./bff

On Windows, type this into the command prompt (not including the '$'):

    $ .\bff.exe

If all goes well, you should see the following message:

    The server is running.

This simple command starts the application BFF application server.  To quit the application, simply press Ctrl-C.  Running BFF this way is useful for development, but the application will quit if you close your terminal session.  Most operating systems have a ways starting applications as background processes.  On OS X and Linux, you may want to use the `screen` command.  Using these commands is beyond the scope of this tutorial, but there is plenty of documentation online.

## Using it in your Web App

Now that you know how to start and stop BFF, you can start it again and hook it up to your web application using the provided language libraries.  For this tutorial, we're going to use PHP, but there are libraries for other languages as well.

Create a PHP file and add the following contents:

```php
require 'bff-php/lib.php';
$bff = new BFF('unix', '/tmp/bff.sock');
$valid = $bff->hit('password', 'foobar');
var_dump($valid);
```

These four lines contain all of the code necessary to make sure that BFF is running properly.  The first line just includes the PHP library necessary to use BFF.  The second line allows us to connect to BFF on the Unix socket at `/tmp/bff.sock` (this is the default location for the socket).  Finally, we simulate a request by calling `$bff->hit();`.

Copy the `bff-php` folder into the working directory and run your script 5 times.  If you ran them quickly enough, you should see that `$valid` gets the value of `false` on the last 2 requests.

Congratulations, you have just created a page that monitors request activity to detect brute force attacks!