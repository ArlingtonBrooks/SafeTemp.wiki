SafeTemp (or tempsafe) is a program which periodically checks the user's on-board temperature sensors (via the lm_sensors library) and optionally executes a command if the temperatures reported are above a defined maximum.  NVidia's nvml library can also be used with this program to get temperature data from NVidia GPUs.

There is an experimental Command-Line UI available, or the program can be run without a user interface.  If user interface is disabled, the user must provide a file containing the critical temperatures to check for.

Command-Line UI:
![Screenshot of the experimental User Interface](http://i.imgur.com/YJOZgJF.png)

A Graphical User Interface (GUI) is currently being developed.  You must build SafeTemp with gnuplot and gtk3 installed for the GUI option to work.  To start with a graphical interface, run ./tempsafe --use-gtk.  Below is a screenshot of the experimental GUI.

![Screenshot of the experimental Graphical User Interface](http://i.imgur.com/DxphowJ.png)

#GUI Known Issues:
-The window occasionally throws a warning regarding the window size.  This issue is related to GTK trying to parse the "preferred size" of the window.

-The GTK interface WILL crash after running for a while and should not be currently relied on.  A fix is pending.