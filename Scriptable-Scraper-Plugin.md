# Description of ScriptableScraperPlugin settings

# Contents

<wiki:toc />

# Description of XML file format

```
<?xml version="1.0" encoding="utf-8" ?>
<ScriptableScraper>
 <details>
  <name>Site name</name>
  <author>Author name</author>
  <description>About plugin</description>
  <id>ScriptableScraperIDnumber</id>
  <version major="0" minor="0" point="0" />
  <published day="01" month="01" year="1970" />
  <type>MovieDetailsFetcher</type>
  <language>lng</language>
 </details>
 <action name="search">
  ...
 </action>
 <action name="get_details">
  ...
 </action>
</ScriptableScraper>
```

Three main sections:
 - {{{ <details> }}} - information about XML plugin
 - {{{ <action name="search"> }}} - search rules identifier for the movie title and year
 - {{{ <action name="get_details"> }}} - rules for collecting information about the movie on the identifier


# Section {{{ <details> }}}

This is information section.

<table>
  <tr><td>**Field**</td><td>**Description**</td><td>**Example**</td></tr>
  <tr><td>name</td><td>site name</td><td>imdb.com</td></tr>
  <tr><td>author</td><td>author name</td><td>John Smith</td></tr>
  <tr><td>description</td><td>about</td><td>This script pulls data from IMDB</td></tr>
</table>
|| id || uniq ID (not used) || 123456 || 
|| version || XML version || {{{ <version major="0" minor="1" point="2" /> }}} || 
|| published || published date || {{{ <published day="01" month="01" year="1970" /> }}} ||
|| type || type (not used) || MovieDetailsFetcher ||
|| language || short language name || en ||

# Section {{{ <action> }}}

<table>
  <tr><td>**Command**</td><td>**Required fields**</td><td>**Optional fields**</td><td>**Description**</td><td>**Example**</td></tr>
  <tr><td>set</td><td>name, value</td><td></td><td>set variable</td><td>{{{ <set name="site" value="http://www.imdb.com/" /> }}}</td></tr>
  <tr><td>retrieve</td><td>name, url</td><td>encoding, retries, timeout_increment, cookies</td><td>retrieve page from **url** to variable with **name**</td><td>{{{ <retrieve name="search_page" url="${site}" encoding="utf-8" retries="3" timeout_increment="3000" cookies="session-id=123-1234567-1234567&amp;session-id-time=1555482910" /> }}}</td></tr>
  <tr><td>parse</td><td>name, input, regex</td><td></td><td>parse variable **input** with **regex** and put to variable **name**</td><td>{{{ <parse name="movie_details_block" input="${search_page}" regex="${rx_movie_details_block}" /> }}}</td></tr>
  <tr><td>replace</td><td>name, input, pattern, with</td><td></td><td>replace **pattern** on variable **input** to **with** and put to variable **name**</td><td>{{{ <replace name="movie.title" input="${movie.title}" pattern=" \(TV Series\)" with="" /> }}}</td></tr>
  <tr><td>add, subtract, multiply, divide</td><td>name, value1, value2</td><td>result_type</td><td>put result of math operation with **value1** and **value2** to variable **name** (result_type: int, float)</td><td>{{{ <multiply name="score" value1="${score_raw[value2="10" /> }}}</td></tr>
</table>

<table>
  <tr><td>*Subsection*</td><td>*Required fields*</td><td>*Optional fields*</td><td>*Description*</td><td>*Example*</td></tr>
  <tr><td>if</td><td>test</td><td></td><td>conditional operator</td><td>{{{ <if test="${movie_details_block}!="> }}}</td></tr>
  <tr><td>loop</td><td>name, on</td><td></td><td>iterate array *on* to variable *name*</td><td>{{{ <loop name="currDirector" on="directors"> }}}</td></tr>
</table>

# Global variables

Input:
 - for action "search"
  - {{{ search.title }}}
  - {{{ search.year }}}
 - for action "get_details"
  - {{{ movie.site_id }}}

Output:
 - for action "search"
  - {{{ movie[0](0][0]}").site_id }}}
 - for action "get_details"
  - {{{ movie.title }}}
  - {{{ movie.year }}}
  - {{{ movie.summary }}}
  - {{{ movie.genres }}} *(array)*
  - {{{ movie.score }}}
  - {{{ movie.top250 }}}
  - {{{ movie.directors }}} *(array)*
  - {{{ movie.writers }}} *(array)*
  - {{{ movie.actors }}} *(array)*
  - {{{ movie.studios }}} *(array)*
  - {{{ movie.runtime }}}
  - {{{ movie.tagline }}}
  - {{{ movie.certification }}}
  - {{{ movie.country }}} *(array)*
  - {{{ movie.quotes }}} *(array)*
  - {{{ movie.didyouknow }}} *(array)*

In an output array of values ​​separated by a sign |.

# Example XML files

[CSFD.xml](http://moviejukebox.googlecode.com/svn/wiki/CSFD.xml)

[IMDB.xml](http://moviejukebox.googlecode.com/svn/wiki/IMDB.xml)