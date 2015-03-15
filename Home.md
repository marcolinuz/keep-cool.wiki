# Welcome to the keep-cool wiki!

This project is a simple daemon (aka service) developed from the "smcFanControl" command line tool.
It runs in background as system service and dynamically changes the speed of you MAC's fan(s) in order to keep it cooler.
This tool can be also run in sumulation mode from the terminal.

I provided it with 4 different algorithms that should fit "cooling-needs" of everyone.
The dynamic of the different algorithms is well showed in the following graph.
![Keep-Cool Algorithms](https://raw.githubusercontent.com/marcolinuz/keep-cool/master/Algorithms.png)

NOTE: It only works on "fan-min-speed" parameter so it will never cause system overheating because the SMC still has full control over the fans.