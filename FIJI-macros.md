## FIJI macro shortcuts

### Standalone FIJI

Edit:

    StartupMacros.fiji.ijm
      macro "DFF [w]"{
        runMacro("DFF_.txt")
      }

Location of macros:

    Fiji.app/Macros
      DFF_.txt

### Matlab started FIJI

Edit:

    StartupMacros.txt
      macro "DFF [w]"{
        run("DFF ")
      }

Location of macros:

    Fiji.app/Plugins/Macros
      DFF_.txt

#### Image Stabilizer plugin 
This needs to be manually installed, as it does not come with the Fiji.app installation.  The relevant files can be downloaded from: http://fiji.sc/Image_Stabilizer


    Fiji.app/Plugins
      Image_Stabilizer.class
      Image_Stabilizer.java

#### Storage location of macros called within Matlab
    Fiji.app/Plugins/Macros
      Turboreg_prep.txt
      Turboreg_register.txt
      Turboreg_translation.txt
      ImageStabilizer_register.txt