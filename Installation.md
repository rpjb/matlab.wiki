## Requirements
* Matlab 2010 and more recent
* Fiji



### Matlab hotfixes

Parallel computing toolbox will have an error on some OSX releases:
    
    Error using findResource (line 133)
    Java exception occurred:
    java.lang.NullPointerException
        at java.util.logging.Logger.demandLogger(Logger.java:286)
        at java.util.logging.Logger.getLogger(Logger.java:321)

http://stackoverflow.com/questions/24564988/error-using-matlabpool-undefined-function-distcomp-fileserializer
