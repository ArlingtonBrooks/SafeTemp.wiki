SafeTemp (or tempsafe) is a program which periodically checks the user's on-board temperature sensors (via the lm_sensors library) and optionally executes a command if the temperatures reported are above a defined maximum.  NVidia's nvml library can also be used with this program to get temperature data from NVidia GPUs.

There is an experimental UI available, or the program can be run without a user interface.  If user interface is disabled, the user must provide a file containing the critical temperatures to check for.

Screenshot:
![Screenshot of the experimental User Interface](http://i.imgur.com/YJOZgJF.png)