# Changing the default plugin for scanning in other languages

# Introduction

A plugin is a code module that has been written to automatically extract information about a movie, TV series or person from an internet site for use within MovieJukebox. 

If you want to use a different plugin other than the default IMDB to gather information from a different source website (For example, in a different language) you will need to edit the **`moviejukebox.properties`** and change **`mjb.internet.plugin`** to be one of the values in the table below.
Note: This is located in your installation root folder, if not please read the [PropertiesConfiguration](http://code.google.com/p/moviejukebox/wiki/PropertiesConfiguration) page first.

<table>
  <tr><td>**Type**</td><td>**Site**</td><td>**Language**</td><td>**Property**</td><td>**URL**</td><td>**!MovieDb**</td></tr>
  <tr><td>Movie</td><td>Allocine</td><td>French</td><td>`com.moviejukebox.plugin.AllocinePlugin`</td><td>http://www.allocine.fr/</td><td>allocine</td></tr>
  <tr><td>Movie</td><td>!ComingSoon</td><td>Italian</td><td>`com.moviejukebox.plugin.ComingSoonPlugin`</td><td>http://www.comingsoon.it/</td><td>comingsoon</td></tr>
  <tr><td>Movie</td><td>Film Affinity</td><td>Spanish</td><td>`com.moviejukebox.plugin.FilmaffinityPlugin`</td><td>http://www.filmaffinity.com/</td><td>filmaffinity</td></tr>
  <tr><td>Movie</td><td>!FilmUp.IT</td><td>Italian</td><td>`com.moviejukebox.plugin.FilmUpITPlugin`</td><td>http://filmup.leonardo.it/</td><td>filmupit</td></tr>
  <tr><td>Movie</td><td>!FilmKatalogus</td><td>Hungarian</td><td>`com.moviejukebox.plugin.FilmKatalogusPlugin`</td><td>http://filmkatalogus.hu/</td><td>filmkatalogus</td></tr>
  <tr><td>Movie</td><td>!FilmWeb</td><td>Polish</td><td>`com.moviejukebox.plugin.FilmwebPlugin`</td><td>http://www.filmweb.pl/</td><td>filmweb</td></tr>
  <tr><td>Movie</td><td>**IMDB (Default)**</td><td>Multiple</td><td>`com.moviejukebox.plugin.ImdbPlugin`</td><td>http://www.imdb.com/</td><td>imdb</td></tr>
  <tr><td>Movie</td><td>TheMovieDB</td><td>English</td><td>`com.moviejukebox.plugin.TheMovieDbPlugin`</td><td>http://www.themoviedb.org/</td><td>themoviedb</td></tr>
  <tr><td>Movie</td><td>Kinopoisk</td><td>Russian</td><td>`com.moviejukebox.plugin.KinopoiskPlugin`</td><td>http://www.kinopoisk.ru/</td><td>kinopoisk</td></tr>
  <tr><td>Movie</td><td>!MovieMeter</td><td>Dutch</td><td>`com.moviejukebox.plugin.MovieMeterPlugin`</td><td>http://www.moviemeter.nl/</td><td>moviemeter</td></tr>
  <tr><td>Movie</td><td>OfDB</td><td>German</td><td>`com.moviejukebox.plugin.OfdbPlugin`</td><td>http://www.ofdb.de/</td><td>ofdb</td></tr>
  <tr><td>Movie</td><td>misc</td><td>any</td><td>`com.moviejukebox.plugin.ScriptableScraperPlugin`</td><td></td><td>scriptablescraper</td></tr>
  <tr><td>Movie</td><td>Sratim</td><td>Hebrew</td><td>`com.moviejukebox.plugin.SratimPlugin`</td><td>http://www.sratim.co.il/</td><td>sratim</td></tr>
  <tr><td>Movie</td><td>!ScopeDk</td><td>Danish</td><td>`com.moviejukebox.plugin.ScopeDkPlugin`</td><td>http://www.scope.dk/</td><td>scopedk</td></tr>
  <tr><td>Movie</td><td>Animator</td><td>Russian</td><td>`com.moviejukebox.plugin.AnimatorPlugin`</td><td>http://www.animator.ru/</td><td>animator</td></tr>
  <tr><td>TV</td><td>**TheTVDb (Default)**</td><td>Multiple</td><td>`com.moviejukebox.plugin.TheTvDBPlugin`</td><td>http://thetvdb.com/</td><td>thetvdb</td></tr>
  <tr><td>TV</td><td>TVRage</td><td>English</td><td>`com.moviejukebox.plugin.TVRagePlugin`</td><td>http://tvrage.com/</td><td>tvrage</td></tr>
  <tr><td>Person</td><td>**IMDB (Default)**</td><td>Multiple</td><td>`com.moviejukebox.plugin.ImdbPlugin`</td><td>http://www.imdb.com/</td><td>imdb</td></tr>
  <tr><td>Person</td><td>Kinopoisk</td><td>Russian</td><td>`com.moviejukebox.plugin.KinopoiskPlugin`</td><td>http://www.kinopoisk.ru/</td><td>kinopoisk</td></tr>
</table>


## IMDb

With v1.8 you can now specify the default language that IMDb will retrieve data in.

To change the language for IMDb, set the following property:
```
imdb.site=us
```

Replace the **`us`** value with one of these:
||`us`||`fr`||`es`||`de`||`it`||`pt`||

## !MovieDb

This is the string value to be used in `<id moviedb="value">` attributes in NFO files.
For example, this would be the attribute for !FilmDelta
```
<id moviedb="filmdelta">999</id>
```
See here fore more details [NFO_Files]

## Example (Movie)

To change the plugin to Allocine for movies, the line will look like:
```
mjb.internet.plugin=com.moviejukebox.plugin.AllocinePlugin
```

## Example (TV Series)

There are no additional TV Series plugins at this time. However, the TheTVDB.com allows information in different languages. You can change the default language that is searched with this parameter:

```
thetvdb.language=en
```

Valid languages codes are:

<table>
  <tr><td>`da`</td><td>`fi`</td><td>`nl`</td><td>`de`</td><td>`it`</td><td>`es`</td><td>`fr`</td></tr>
  <tr><td>`pl`</td><td>`hu`</td><td>`el`</td><td>`tr`</td><td>`ru`</td><td>`he`</td><td>`ja`</td></tr>
  <tr><td>`pt`</td><td>`zh`</td><td>`cs`</td><td>`sl`</td><td>`en`</td><td>`sv`</td><td>`no`</td></tr>
</table>

## Note

Apart from the default plugins, these have been submitted by the user community for use in the project and we thank them for their effort and contributions :-)