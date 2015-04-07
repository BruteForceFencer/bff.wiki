**Windows Users:** This page is for systems running a Unix-like operating system.

## Installation

To get started using BFF, download one of the pre-build binaries for your system from the [release page](https://github.com/BruteForceFencer/bff/releases) and add the `bin` directory to your `PATH` variable.  Once that is setup, you can start BFF using the following command:

## Basic Usage

    $ bffctl start
    The daemon has been launched.

You use the BFF controller (`bffctl`) to start the daemon.  You can also use it to kill the daemon as follows.

    $ bffctl kill
    The daemon has been killed.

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