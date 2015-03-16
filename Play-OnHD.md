# A.C. Ryan PlayOn!HD specific information

# Introduction

This page will have information specific to the A.C. Ryan !PlayOn!HD (PoHD) player.

<wiki:toc max_depth="2" />

# Library File

To create the command file and library file, you should use this program
[YAMJ GUI Config ACR](http://MediaPlayerSite.com/YAMJ_GUI_Config_ACR)

# Properties

These are a list of properties that are specific to the PoHD jukebox. Most of the properties listed in [[Properties Configuration]] will also apply to the PoHD player.

Please follow the instructions on the [[Properties Configuration]] page for creating your user !MovieJukebox.properties file and add these properties in that file.

In the standard YAMJ installation all of these properties will be false by default, so you **will** have to specifically set them in your **user** moviejukebox.properties file.

## `mjb.PlayOnHD`

This parameter should be set so that PoHD specific processing can take place. For example, the adding of `VIDEO_TS.IFO` to any VIDEO_TS file structures.

**Valid Values**
```
mjb.PlayOnHD=false
mjb.PlayOnHD=true
```

# PoHD Specific Issues

There are some issues with the AC Ryan firmware that prevent perfect YAMJ operation.

## File Naming

Please follow these general rules when naming files for the PoHD
  - Don't use square brackets - use round brackets
  - Stick to alphanumerics where possible
  - Keep file names short and as per the wiki as far as possible
  - Don't use multiple full stops (`.`) characters
  - Avoid using apostrophes (`'`)
  - Avoid using ampersands (`&`)