
I created an application to pull my Beyond the Whiteboard workout data and let me view my volume and days worked out over the years.  I decided to put it on github to see if anyone else found it useful.  Let me know how it works.

It will prompt for login information when initially started.  You can always change it in File...Change Login.  Once it pulls data it will save it to hard drive.  If you want to refresh your data from the BTWB server use File...Import Data.

The day changes the bin size when showing histograms of volume, active days, and total sessions data.

The months input for the power chart changes the amount of data that is viewed and curve fitted.

![](https://github.com/jbhunter52/BTBWResults/blob/master/wiki/activeDays.png?raw=true)
![](https://github.com/jbhunter52/BTBWResults/blob/master/wiki/sessions.png?raw=true)
![](https://github.com/jbhunter52/BTBWResults/blob/master/wiki/volume.png?raw=true)
![](https://github.com/jbhunter52/BTBWResults/blob/master/wiki/power.png?raw=true)

New Changes:
Addition of parsing of erg data that is monostructural (single movement) for rowing and echo bike.  You can view cals/min vs workout duration.  Also there is a 3d fitting and prediction from a fitted function for cals/min or cals/hr for a certain work:rest ratio and total work time.

![](https://github.com/jbhunter52/BTBWResults/blob/master/wiki/rowErg.PNG?raw=true)
![](https://github.com/jbhunter52/BTBWResults/blob/master/wiki/bikeErg.PNG?raw=true)
![](https://github.com/jbhunter52/BTBWResults/blob/master/wiki/row3d.PNG?raw=true)