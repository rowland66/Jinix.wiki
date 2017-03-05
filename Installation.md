#Quick Install
To give Jinix a quick test drive. A precompiled distribution is available here. It should run on and system that support Java JRE 1.8. The system compiled and tested with JDK 1.8.0_112 (build 1.8.0_112-b15). Jinix provides classes that override some of the Java system classes. Therefore having the right Java version installed may make a difference. After downloading the precompiled distribution:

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