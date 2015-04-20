# Welcome to the keep-cool wiki!

This project is a simple daemon (aka service) for Apple Mac Computers developed in C Language starting from the source code of the famous [smcFanControl](https://github.com/hholtmann/smcFanControl) command line tool.   
It runs in background as system service and dynamically changes the speed of you Mac's fan(s) in order to keep it cooler.

This tool can be fully configured from command line and can also run in simulation mode from the terminal.

## Download
You can download Keep-Cool for Mac from this link:
[Keep-Cool Latest Version](http://sourceforge.net/projects/keepcool/files/latest/download?source=navbar)

## Quick start
Download keep-cool, open a terminal window, enter the keep-cool-master directory using the "cd" command and run the installer script "**./installer.sh**"

## Usage and Install
In order to see how to use and install the service, take a look at this Video Tutorial:   

[![Keep-Cool Video Tutorial](http://img.youtube.com/vi/Z2zC_-F4btA/0.jpg)](http://www.youtube.com/watch?v=Z2zC_-F4btA)

## Uninstall
Easy as much as install, just download keep-cool, open a terminal window, enter the keep-cool-master directory using the "cd" command and run the uninstaller script "**./uninstaller.sh**"

## Source Code
The source code of this project is hosted on GitHub: [Keep-Cool Source Code](https://github.com/marcolinuz/keep-cool)

## Specs
I provided Keep-Cool with 6 different algorithms that should fit the "cooling-needs" of everyone.
The dynamic of the different algorithms is well showed in the following graph.
![Keep-Cool Algorithms](https://raw.githubusercontent.com/marcolinuz/keep-cool/master/Algorithms.png)

As you can see:
* the **linear** algorithm, also referred as "**S**imple", constantly increments the speed of the fans between the minimum and maximum temperatures (that usually are 60 -> 92ºC)
* the **logarithmic** algorithm, also referred as "**C**onservative", quickly increases the fan speed as soon as the temperature goes up. It's also known as "the noisy approach", because it tends to keep the MAC cooler but at the expense of keeping fans running fast and loud for most of the time.
* the **quadratic** algorithm, also referred as "**Q**iet", tends to keep low the noise because the fan(s) speed is incremented slowly for lower temperatures, but it rises quickly when the computers turns hot. This is the approach that is closer to the normal behaviour of your mac, and for this reason it is also the default algorithm that keep-cool uses.. and it's the choice I make when I want a quiet Machine. :o)
* the **cubic** algorithm, also referred as "**B**alanced", is a mixture of the Conservative (logarithmic) and Quiet (quadratic) approaches. The speed of the fan(s) increases quickly for lower temperatures, then increases slowly for mid-range temperatures and finally reprises to increase quickly for high temperatures. I will not lie to you, even if this isn't as noisy as the "Conservative" approach, this algorithm tends to make your Mac a little bit noisy for most of the time.. though, it's my choice when I want to keep my MacBook Pro cooler.
* the **i-cubic** algorithm, also referred as "**I**nverse balanced", is still a mixture of the Conservative (logarithmic) and Quiet (quadratic) approaches, but the speed of the fan(s) increases slowly for lower temperatures, then increases quickly for mid-range temperatures and finally reprises to increase slowly for high temperatures. Actually it's exactly a less noisy variant of the balanced algorithm. This is a new approach, but it seems quite good. :)
* the **wave** algorithm, also referred as "3-Steps **W**ave", is still a mixed approach, but the speed of the fan(s) increases slowly for lower temperatures, then increases quickly for low mid-range temperatures, then increases quickly for high mid-range temperatures and finally reprises to increase slowly for high temperatures. This is a mathematical experiment that seems to have a nice behavior. It's a "smooth 3-steps" approach with quiet and conservative properties.. most likely is going to become the default choice for my Mac. :)

I hope you will find this tool as useful as I did.

##Important Notes:
Keep-Cool modulates the fans speed (only) when the temperature of the sensor that is under monitoring falls between the Minimum and Maximum values (by default they are respectively 60°C and 92°C, but they can be changed).   
When the temperature goes out of those limits, Keep-Cool sets the Min-Fan-Speed respectively to Apple's defaults for Min and Max allowed Speed.   
Anyway, even if your readings are made using a wrong sensor, Keep-Cool only modifies the "Min. Fan Speed" parameter of the SMC, for this reason, it will never harm your system, because the SMC still has full control over the fans.