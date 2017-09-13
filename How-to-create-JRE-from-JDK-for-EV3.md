# Create JRE 8 from JDK 8
The following procedure will create java 8 environment compatible with leJOS 9.0 from Windows. The only extra tool needed is [7ZIP](http://www.7-zip.org/) which can generate .tar and .gz archives.

1. Go to [java site](http://www.oracle.com/technetwork/java/embedded/downloads/javase/javaseemeddedev3-1982511.html) and download `ejdk-8-fcs-b132-linux-arm-sflt-03_mar_2014.tar.gz` or the latest

    You must accept license and login with your Oracle account in order to do this

2. Unzip this file into temporary directory

    It is possible that there will be warnings during extraction because archive can contain symbolic links

    For simpler process you may rename the extracted directory as `ejdk8`

    In the following a temporary directory is used `C:\Temp`

3. Go to the directory `ejdk8\bin`

4. Open the file `jrecreate.bat`

4. Add on the first line `SET JAVA_HOME=C:\Program Files\Java\jdk1.8.0_121`

    This is where java 8 is installed on the system

5. Start a command window (cmd.exe)

6. In the command window type:

    `cd C:\Temp\ejdk8\ejdk1.8.0\bin`

    `jrecreate.bat --dest newjre --profile compact2 --vm client`

    It should start creating the new jre files in the directory `newjre` under `ejdk8\ejdk1.8.0\bin`

7. Wait for the final message and close the command window

8. With the file explorer go to `C:\Temp\ejdk8\ejdk1.8.0\bin`

9. Rename the `newjre` directory as something expected by leJOS such as `ejre-8-fcs-b132-linux-arm-sflt-03_mar_2014`

9. Create a tar-archive from it with 7ZIP

    It will create `ejre-8-fcs-b132-linux-arm-sflt-03_mar_2014.tar` file

10. Create a gzip-archive from it with 7ZIP

    It will create `ejre-8-fcs-b132-linux-arm-sflt-03_mar_2014.tar.gz`

11.  You have created the JRE file for java8 expected by EV3

# References
[EV3 - Java 8 support](https://lejos.sourceforge.io/forum/viewtopic.php?t=6435)