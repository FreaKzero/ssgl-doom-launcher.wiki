When you start SSGL the first time it creates a Application Configuration Directory which you can find here:

```
%APPDATA%/ssgl-doom-launcher on Windows
$XDG_CONFIG_HOME/ssgl-doom-launcher or ~/.config/ssgl-doom-launcher on Linux Systems
~/Library/Application Support/ssgl-doom-launcher on Macs
```

And here are your Settings, Packages and Sourceports stored as JSON Files.

# Step 1 - First Setup Settings

## WAD Directory (Required)
The Directory where **ALL** your Mods and iWADS are stored, SSGL is able to differentiate between iWads and Modfiles while crawling through the Directory structures. This directory has not to be Flat, organize your files to your liking. 

SSGL "sees" the following **Mod Fileextensions:**  
`PK3,PK7,WAD,DEH,BEX,BEH,DEH,CLD,ZIP,RAR,7z`

SSGL can "identify" the following **iWads**  
`chex,chex2,doom,doom2,doom64,freedm,freedoom1,freedoom2,hacx,heretic,heretic1,hexdd,hexen,plutonia,strife0,strife1,tnt`

## SSGL Data Directory (Required)
If you configure a Sourceport with Config and Savefile Seperation, SSGL uses and manages this directory for Savefiles and Configfiles based on the Sourceport and the Package.

# Step 2 Sourceport

## Sourceport Path (Required)
Select the Sourceport file here, a Compatibility Table as also Recipies for the different Sourceports will come

## Sourceport Name (Required)
Gets filled in automatically by name of the Sourceport, you can change that name if you for example want to manage different Versions of a specific Sourceport

## Seperate Config by Package
SSGL is able to manage and load Sourceport Configfiles based on a "Package", so you can configure your Sourceport and Keybindings to your liking for every Package seperately.

### Parameter
Sourceport parameter for "selecting" a config when starting (defaults to GZDoom -config)

### Default Config File
You can define here a "global config file" from your harddisc which gets copied over everytime you create a Package. 

### File Name
Gets automatically filled out when you select a default Config file, this is the name of the configfile to generate. (example: gzdoom.ini)


## Seperate Savegames by Package


