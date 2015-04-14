This page contains sample code to demonstrate the proper use of the BFF API in its supported languages.  For all of the examples below, BFF is running in TCP mode on port 4000.

### Go

```go
package main

import (
    "fmt"
    "github.com/BruteForceFencer/go-bff"
)

func main() {
    b := bff.Bff{
        Type: bff.TcpType,
        Addr: ":4000",
    }

    valid, err := b.Hit("password", "abc0123")
    if err != nil {
        fmt.Println("error:", err)
        return
    }

    fmt.Println("valid ==", valid)
}
```

### Java

```java
import java.io.IOException;
import org.bruteforcefencer.Bff;

class Demo {
    public static void main(String[] args) {
        try {
            Bff b = new Bff("127.0.0.1", 4000);
            boolean valid = b.hit("password", "abc0123");
            System.out.println(valid);
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

**Note:**  Due to Java's platform independent nature, only TCP sockets are supported.

### PHP

```php
<?php

require 'bff/lib.php';
$bff = new BFF('tcp', '127.0.0.1', 4000);
$valid = $bff->Hit('password', 'abc0123');
var_dump($valid);
```