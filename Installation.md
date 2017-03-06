#Quick Install
To give Jinix a quick test drive. A precompiled distribution is available here ([windows](./jinix-windows-0.1.zip), [linux](./jinix-linux-0.1.tar.gz)). It should run on and system that support Java JRE 1.8. The system compiled and tested with JDK 1.8.0_112 (build 1.8.0_112-b15). Jinix provides classes that override some of the Java system classes. Therefore having the right Java version installed may make a difference. After downloading the precompiled distribution:

1. Unpack the archive file to a new directory (eg. /home/user/jinix). We will call this the installation directory.
1. Open a command shell and check the java version 'java -version'. It should be at least 1.8.0.
1. Start the Jinix kernel by executing the jinix script (jinix.sh or jinix.cmd) from the installation directory.
1. Open a second command shell and start a Jinix console by executing the console script. If all is well you should see a simple Jinix shell prompt '>'. Congratulations, Jinix is running.

#A Quick Spin
Jinix's features are still limited, but if you are familiar with a Unix shell, Jinix should be familiar. Try the following:

1. Type 'pwd' <ENTER> to display the current working directory. It should be '/home'
1. Type 'ls' <ENTER> to display the contents of the current working directory.
1. Type 'cat FirstFile.txt' <ENTER> to display the contents of a file.
1. Try using Jinix grep to filter a file. Type 'grep -n return < parser.java' <ENTER>. This should display the lines in parser.java that have the text 'return'. This lines will be numbered indicating which line in the file the come from.
1. Try running a simple Groovy script. Type './script1.txt' <ENTER>. You should see a list of files in the current directory. You can view the contents of the Groovy script by typing 'cat script1.txt' <ENTER>

You should be able to create multiple consoles in different terminal windows (up to 255). Use the exit command to exit the Jinix shell and return to the native OS shell. You should be able to stop the Jinix kernel process using ctrl-c where you started the kernel process. 

#Installing and Building from Source Code
Since the features available in Jinix are not extensive, pulling down the source code and getting under the covers is what is really interesting. Jinix does not yet have an automated build script. I use IntelliJ IDEA for development and highly recommend it. These instructions will assume that you are using IDEA also, but it is certainly not required. The git repos include IDEA .iml files. These files describe the modules that make up Jinix. They are xml, so they are fairly easy to read. Even if you are not using IDEA, looking at the .iml files should be helpful. I have also include some IDEA artifact and library files in each repo. The artifact files describe how compiled classes are organized in jar's. If you are using IDEA, you can drop these files in the artifacts directory in your projects .idea directory. The library files reference jars required for compilation. The library files are used by multiple modules to avoid redundancy.

The easiest way to begin is install the precompiled distribution described in Quick Install above, and erase the contents of the following directories, ./lib, ./root/bin. There is a ./root/lib directory that contains jars that Jinix code depends on. It is best to leave its contents in place. 

Begin by using git clone the following repos in your installation directory. The directory URL's are:

* `https://github.com/rowland66/Jinix.git`
* `https://github.com/rowland66/CoreTranslators.git`
* `https://github.com/rowland66/CoreUtilities.git`

These are the only repos that you absolutely need. 