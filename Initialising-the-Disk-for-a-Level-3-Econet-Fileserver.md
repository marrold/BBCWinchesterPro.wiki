If you wish to use the disc with a Level 3 Econet Fileserver you will need to *WFSInit* the drive to setup the extra partition that the fileserver uses to store Econet files.

### Prerequisites

- A [formatted](https://github.com/marrold/BBCWinchesterPro/wiki/Formatting-the-Hard-Disk) ADFS disc drive
- Check you have an ADFS 1.33 ROM fitted to your machine or loaded in SRAM / Flash
- Make sure you can load the [WFSInit Tool](https://stardot.org.uk/forums/viewtopic.php?p=411297#p411297) from Disc, Econet, [SerialFS](https://github.com/gfoot/serialfs) etc
- Copy the Level 3 File Server files over to the Disc and reserve extra space if required.
- Enable the Second Processor by entering `*FX 151,230,1` and then **CTRL** + **BREAK**

### Using WFSINIT
Load the program:  

```LOAD WFSINIT```

Assuming you're using a 2GB CF Card blank out line 55 by entering the following:

```55```

If you're not using a 2GB CF Card RUN the program and read the comments on adjusting the parameters. Adjust them and then blank out line 55. Unfortunately I can't help you with suitable values for other disk sizes. 

Run the program:
```RUN```

<img src="https://raw.githubusercontent.com/marrold/BBCWinchesterPro/master/images/WFSINIT_INITIAL.jpg" width="500">

Fill in the requested details. 

**Drive**: 0
**Disc Name**: Can be anything, just note it will be visible to Econet users
**Next Drive**: Leave blank
**Date**: Todays date

<img src="https://raw.githubusercontent.com/marrold/BBCWinchesterPro/master/images/WFSINIT_PLEASEWAIT.jpg" width="500">

It'll then begin to initialise the disk. This process should take no longer than 5-10 minutes and once completed you will be asked if you want to create a Password File. Select yes, and optionally add some more users (The *SYST* user is created by default).

<img src="https://raw.githubusercontent.com/marrold/BBCWinchesterPro/master/images/WFSINIT_PASSWORDFILE.jpg" width="500">

You'll then be asked if you wish to copy the Master Directories over. Select No.

<img src="https://raw.githubusercontent.com/marrold/BBCWinchesterPro/master/images/WFSINIT_COPYMASTERDIRS.jpg" width="500">

The Econet partition should now be setup.

