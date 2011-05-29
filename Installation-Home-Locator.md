Welcome to the installation-home-locator wiki!

The Installation Home Locator is meant to be used as a utility to drop in to your application.
It will return the directory where on the target machine your code has been installed.
All this can, of course, be achieved with various starts scripts in bash or bat-files, but it's more fun
doing it in pure Java.

So how do I use this?
It's easy! Include the jar file in your directory of third-party jars and add it to your classpath.

In your application you only need to add method call:
```java
import java.io.File;
import java.io.IOException;
import se.javatomten.homelocator.HomeLocator;

public class MyApplication {
    private final File homeDirectory;
:
    public MyApplication () throws IOException {
        // Option; Give a relative path to the directory you actually call home.
        // I.e. if the jar file is located in a subdirectory to your home directory
        // You can give the relative path ".." as an argument to the getHomeLocation() method.
        // String relativePath = "..";
        homeDirectory = HomeLocator.getHomeLocation();
    }
:
}
```

