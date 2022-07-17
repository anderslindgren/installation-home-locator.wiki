Welcome to the installation-home-locator wiki!

The Installation Home Locator is meant to be used as a utility to drop in to your application.
It will return the directory where on the target machine your code has been installed.
All this can, of course, be achieved with various start scripts in bash or bat-files, but it's more fun
doing it in pure Java.

So how do I use this?
It's easy! Include the jar file in your directory of third-party jars and add it to your classpath.

In your application you only need to add a few lines (or cram it together on one line if you like):

    import java.nio.file.Path;
    import se.javatomten.homelocator.*;

    public class MyApplication {
    
        public MyApplication () {
            // Option; Give a relative path to the directory you actually call home.
            // I.e. if the jar file is located in a subdirectory to your home directory, as "lib"
            // You can give a relative path (i.e. "..") as an argument to the Constructor.
            final String relativePath = "..";
            final HomeLocator locator = new HomeLocator(relativePath);
            final Path homeDirectory = locator.getLocation();

            System.out.println("MyApplication is installed in: " + homeDirectory);
        }
    
    }


