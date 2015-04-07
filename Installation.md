### Requirements
* Has been tested on Mac and PC only.
* Matlab 2010 and more recent
* Fiji

### Instructions
After cloning the repository, add the main folder to the Matlab path (including subfolders).


#### Java fixes
The virtual memory allocated to ImageJ must be increased. On PCs, as an administrator, run Matlab. Create a java.opts file in the Matlab bin (e.g. C:\Program Files\MATLAB\R2010a\bin\win64\java.opts). In most cases, the Java.opts file contains the following line:

    -Xmx256m

http://www.mathworks.com/matlabcentral/answers/92813-how-do-i-increase-the-heap-space-for-the-java-vm-in-matlab-6-0-r12-and-later-versions


#### Matlab hotfixes

Parallel computing toolbox will have an error on some OSX releases:
    
    Error using findResource (line 133)
    Java exception occurred:
    java.lang.NullPointerException
        at java.util.logging.Logger.demandLogger(Logger.java:286)
        at java.util.logging.Logger.getLogger(Logger.java:321)

http://stackoverflow.com/questions/24564988/error-using-matlabpool-undefined-function-distcomp-fileserializer