# TV Series Naming Conventions

# TV Series

## Single Episodes

If you want your video files to be recognised as a TV Series, then you need to follow a naming convention for the files.

The exact same naming convention should be followed for ISO files and disk rips (VIDEO_TS and BDMV folders). For disk rips, name the folder as indicated below.

!MovieJukebox does not need these files to be in separate folders per TV Series or Season, but sometimes this can make the organisation and cataloguing of the files easier.

The suggested formats are:
```
\Series Name\Season #\Series Name S__E__.avi
\Series Name\Season #\Series Name _x__.avi
\Series Name\Season #\Series Name S__xE__.avi
\Series Name\Season #\Series Name S__ E__.avi
\Series Name\Season #\Series Name S__.E__.avi
```

For example, these are all the same episode:
```
\Chuck\Season 1\Chuck S01E01.avi
\Chuck\Season 1\Chuck 1x1.avi
\Chuck\Season 1\Chuck S01xE01.avi
\Chuck\Season 1\Chuck S01 E01.avi
\Chuck\Season 1\Chuck S01.E01.avi
```
Note: The directory name is not used in determining what the series and episode is, that is all done from the filename. 

However, in this format you can create a season NFO file to refer to the whole season (see [Posters and Fanart (see [[Artwork]]).

For example:
```
\Chuck\Season 1\Season 1.jpg
\Chuck\Season 1\Season 1.fanart.jpg
```
These will then override the default ones that are downloaded.

Another Example:
```
Psych\Psych.nfo
Psych\Set_Psych_1.banner.jpg
Psych\Set_Psych_1.fanart.jpg
Psych\Set_Psych_1.jpg
Psych\Season 4\
Psych\Season 4\Psych S04E01 - Extradition British Columbia.mkv
...
Psych\Season 4\Psych S04E16 - Mr Yin Presents.mkv
...
Psych\Season 4\Season 4.banner.jpg
Psych\Season 4\Season 4.fanart.jpg
Psych\Season 4\Season 4.jpg
...
Psych\Season 5\
Psych\Season 5\Psych S05E01 - Romeo And Juliet And Juliet.mkv
...
Psych\Season 5\Season 5.banner.jpg
Psych\Season 5\Season 5.fanart.jpg
Psych\Season 5\Season 5.jpg
```

## Multiple Episode Files / Disks

Starting with version v15 there is support for files / directories that contain multiple episodes, with file titles.

The file title comes after the last dash in the file name, which must come after the season and episode identifiers.

Just list the additional episode numbers after the first episode:
```
24 S01E01E02E03E04-12am to 4am.mkv
24 S01E05E06E07E08-4am to 8am.mkv
24 S01E09E10E11E12-8am to 12pm.mkv
24 S01E13E14E15E16-12pm to 4pm.mkv

Gilmore Girls.S01E01E02E03E04.mkv
Gilmore Girls.S01E05E06E07E08.mkv
Heroes 3x09x10x11x12.avi
```

If there is no file title, one will be generated in the format
```
Episodes 1 - 4
```

This will also work for ISO files and VIDEO_TS / BDMV folders.


## Special Episodes

For TV shows that have special episodes, they are named with a Season of 0 (Zero) and episode number as per TheTVDb.com website.

For Example, if you have the Lost series special "The Story of the Oceanic 6" you would look on the [http://www.thetvdb.com/?tab=season&seriesid=73739&seasonid=21201&lid=7 Lost Specials Page](NFO_Files]),) to find the episode number, and name the file
```
Lost S00E10.avi
```


## Episode names

The part/file title it pulled from the file/folder name only when a dash is found within 2 characters of the end of the episode identifier.  The file/part title ends at the 
next occurrance of any of ".()[]".

When a file/part title is found in the file name, it will be used instead of any episode title scraped from the web.

When no file/part title is found in the file name, then YAMJ will try to scrape a 
title from the web. 

If no title for the episode is found, a title will be generated.
For single-episode files, the title will be "Episode X".  For multi-episode files, 
the title will be "Episodes X-Y" where X is the first episode number and Y is the 
last episode number.
For multi-episode files where titles are scraped the titles will be concatenated 
together, seperated by "{{{ / }}}".

In the UI, files will be labeled by the part/episode number (multi-espisode files 
will he labelled X-Y, where X is the first episode number and Y is the last episode 
number in the file.

Some examples:
|| **File or folder name** || **Generated title** ||
|| {{{Dead Like Me S02E12.HDTV.XviD-xxxx.avi}}} || 12. Forget Me Not ||
|| {{{Dead Like Me S02E13.HDTV.XviD-xxxx.avi}}} || 13. Last Call ||
|| {{{Dead Like Me S02E14.HDTV.XviD-xxxx.avi}}} || 14. Always ||
|| {{{Dead Like Me S02E15.HDTV.XviD-xxxx.avi}}} || 15. Haunted ||
|| {{{Desperate Housewives S04E01E02E03E04.iso}}} || 1-4. Now You Know / Smiles of a Summer Night / The Game / If There's Anything I Can't Stand ||
|| {{{Dragonball Z.S06E166E167E168E169E170E171.mkv}}} || 166-171. Episodes 166 - 171 ||
|| {{{Heroes.2x01x02x03x04 - Episodes 1 to 4.vob}}} || 1-4. Episodes 1 to 4 ||
|| {{{Heroes.2x05x06x07x08 - Episodes 5 to 8.vob}}} || 5-8. Episodes 5 to 8 ||
|| {{{Heroes.2x09x10x11x12.vob}}} || 9-12. Cautionary Tales / Truth & Consequences / Powerless / Going Postal: A Nifty Trick (1) ||
|| {{{Prison Break S04E01E02 720p HDTV DD5.1 x264.mkv}}} || 1-2. Scylla / Breaking and Entering ||
|| {{{Prison Break S04E03E04 720p HDTV DD5.1 x264.mkv}}} || 3-4. Shut Down / Eagles and Angels ||