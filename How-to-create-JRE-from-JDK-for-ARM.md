# Create JRE 8 from JDK 8
The following procedure will create java 8 environment compatible with leJOS 9.0 from Windows. The only extra tool needed is [7ZIP](http://www.7-zip.org/) which can generate .tar and .gz format.

In the following a temporary directory is used C:\Temp

1. Go to [java site](http://www.oracle.com/technetwork/java/embedded/downloads/javase/javaseemeddedev3-1982511.html)

2. Accept License, Login into account and download ejdk-8-fcs-b132-linux-arm-sflt-03_mar_2014.tar.gz or the latest

3. Unzip this file into temporary directory. For simpler process you may rename the extracted directory as ejdk8

4. Go to directory ejdk8\ejdk1.8.0\bin. Open the file jrecreate.bat. Add one first line to the bat file as SET JAVA_HOME=C:\Program Files\Java\jdk1.8.0_121
this is where java 8 is installed on the system.

5. Start a command window (cmd.exe)

6. In this window type in the following commands
cd C:\Temp\ejdk8\ejdk1.8.0\bin
jrecreate.bat --dest newjre --profile compact2 --vm client
It should start creating the new jre files in the directory "newjre" under ejdk8\ejdk1.8.0\bin
wait for the final message and close the command window

7. With the file explorer go to C:\Temp\ejdk8\ejdk1.8.0\bin. Copy "newjre" directory back to C:\Temp

8. Rename the "newjre" directory as something expected by leJOS such as ejre-8-fcs-b132-linux-arm-sflt-03_mar_2014

9. Right click on it. Open with 7ZIP and add to archive. Select tar format. It will create ejre-8-fcs-b132-linux-arm-sflt-03_mar_2014.tar file

10. Right click on tar copy then add archive with gzip format. It will create ejre-8-fcs-b132-linux-arm-sflt-03_mar_2014.tar.gz

11.  You have created the JRE file for java8 expected by EV3

#References
[EV3 - Java 8 support](https://lejos.sourceforge.io/forum/viewtopic.php?t=6435)