# Welcome to the keep-cool wiki!

This project is a simple daemon (aka service) for MAC Computers developed from the famous [smcFanControl](https://github.com/hholtmann/smcFanControl) command line tool.
It runs in background as system service and dynamically changes the speed of you MAC's fan(s) in order to keep it cooler.

This tool can be fully configured from command line and can also run in simulation mode from the terminal.

I provided it with 4 different algorithms that should fit the "cooling-needs" of everyone.
The dynamic of the different algorithms is well showed in the following graph.
![Keep-Cool Algorithms](https://raw.githubusercontent.com/marcolinuz/keep-cool/master/Algorithms.png)

NOTE: Keep-Cool only modifies the "Fan Min Speed" parameter, for this reason it will never cause system overheating, because the SMC still has full control over the fans.