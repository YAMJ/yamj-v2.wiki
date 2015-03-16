# Commands for using MovieJukebox

# Command Syntax

`MovieJukebox [[Movie Library]] [[-i](-c]) [jukeboxRoot](-o) [propertiesFile](-p) [property=value](-D) [## Parameters

<table>
  <tr><td>`MovieLibrary`</td><td>Optional</td><td>If not specified on the command line, the value of the `mjb.libraryRoot` from the properties file will be used.<br><br>The name of either <ol><li> an existing directory (local or network) where your movies are stored, or <li> an [LibraryXMLInfo XML configuration file](-k]`) specifying one or more directories to be scanned for movies.</td></tr>
  <tr><td>`-o jukeboxRoot`</td><td>Optional</td><td>If not specified on the command line, the value of `mjb.jukeboxRoot` from the properties file will be used.<br>Output directory (local or network) where the jukebox files will be written.<br>By default the is the same as the !MovieLibraryRoot.<br>This parameter is mandatory when using a library.xml file.</td></tr>
  <tr><td>`-c`</td><td>Optional</td><td>Delete unused files from the generated jukebox<br>Note: You can also use the property [mjb.jukeboxClean](PropertiesConfiguration#mjb.jukeboxClean)</td></tr>
  <tr><td>`-k`</td><td>Optional</td><td>Any previously-scanned movies in the output directory will be preserved verbatim.</td></tr>
  <tr><td>`-i`</td><td>Optional</td><td>Skip the indexing of the library and generation of the HTML pages.<br>This should only be used with an external front end, such as NMTServer.<br>Note: You can also use the property [mjb.skipIndexGeneration](PropertiesConfiguration#mjb.skipIndexGeneration)</td></tr>
  <tr><td>`-h`</td><td>Optional</td><td>Skip the creation of the HTML pages.<br>This is intended for use with flash skins.<br>Note: You can also use the property [mjb.skipHtmlGeneration](PropertiesConfiguration#mjb.skipHtmlGeneration)</td></tr>
  <tr><td>`-p propertiesFile`</td><td>Optional</td><td>The name of the properties file to use instead of `moviejukebox.properties`.<br>See [[Properties Configuration]]</td></tr>
  <tr><td>`-D property=value`</td><td>Optional</td><td>Override any property in the properties file or in the skin.properties.<br>This parameter may be specified as many times as necessary, once for each overridden property.</td></tr>
  <tr><td>`-v`</td><td>Optional</td><td>Display the version information about !Moviejukebox. Note this will stop the execution at this point.</td></tr>
  <tr><td>`-dump`</td><td>Optional</td><td>Performs a dump of the library structure for debug purposes<br>The library will be scanned and a directory created that can be used for debug purposes<br>This does not update the library or jukebox.</td></tr>
  <tr><td>`-memory`</td><td>Optional</td><td>Turns on the display of memory information as !Moviejukebox is processing<br>Also performs more agressive memory clean up at the cost of some processing speed <br>and may help in low memory situations.<br>Note: You can alls use the property [mjb.showMemory](PropertiesConfiguration#mjb.showMemory)</td></tr>
</table>


## Examples

<table>
  <tr><td>`MovieJukebox Z:\VIDEO`</td><td>Scans all files under `Z:\Video` and creates the Jukebox files in that location</td></tr>
  <tr><td>`MovieJukebox Z:\VIDEO -o C:\MyJukebox`</td><td>Scans all files under `Z:\Video` and creates the Jukebox files in `C:\MyJukebox`</td></tr>
  <tr><td>`MovieJukebox Z:\VIDEO -c -o C:\MyJukebox`</td><td>As above, but will remove any old jukebox files</td></tr>
  <tr><td>`MovieJukebox library.xml -o ./TestOutput`</td><td>Scans all files at all locations identified in the library.xml file and creates the index files in the `TestOutput` subdirectory of the current directory (useful for checking links before copying to the final location)</td></tr>
  <tr><td>`MovieJukebox`</td><td>Scans all files at the location pointed to by the `mjb.libraryRoot` property in `moviejukebox.properties`.  The Jukebox files are created in the location pointed to by the `mjb.jukeboxRoot` property in `moviejukebox.properties`.</td></tr>
  <tr><td>`MovieJukebox -p custom.properties`</td><td>`custom.properties` will be used instead of `moviejukebox.properties`.  Scans all files at the location pointed to by the `mjb.libraryRoot` property in `custom.properties`.  The Jukebox files are created in the location pointed to by the `mjb.jukeboxRoot` property in `custom.properties`.</td></tr>
  <tr><td>`MovieJukebox library.xml -o C:\MyJukebox -p custom.properties`</td><td>Scans all files under `Z:\Video` and creates the Jukebox files in `C:\MyJukebox`.  `custom.properties` will be used instead of `moviejukebox.properties`.</td></tr>
  <tr><td>`MovieJukebox -D mjb.skin.dir=./skins/gfb107-sd -o C:\MyJukebox -p custom.properties`</td><td>Same as above, but forces skin to gfb107-sd instead of whatever is specified in the custom.properties file.</td></tr>
</table>
For instructions on how to create a library.xml file look at [LibraryXMLInfo].