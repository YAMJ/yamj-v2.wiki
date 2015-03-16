# Release Notes for version 2.9

# Introduction

!MovieJukebox 2.9 was released on 23rd August 2013.

# Upgrade Procedure

Please follow the ***[[Upgrading Movie Jukebox|usual advice on upgrading]]*** !MovieJukebox and overwrite your current YAMJ directory, it is **important delete the lib folder** before you do this.

If you use any of the default skins (as provided in the zip file) it is very important that you delete the existing skin folders before unpacking this zip file

This is important and will save you lots of pain later when things don't work. People will only laugh and point at you when you ask why it doesn't work. Thanks.


# First time Recheck

When you upgrade, YAMJ will automatically recheck your movies to ensure they are correct and the Jukebox files have all been updated. This will inevitably slow down your first run of YAMJ after the upgrade. It is important that you let this process complete.

# Please Note

If you are installing from scratch, and you want to overwrite/change the settings, then you can copy the example moviejukebox.properties file from the properties folder to your root folder and then copy the appropriate line from the default file (properties\moviejukebox-default.properties) and place it in your moviejukebox.properties file.

# Special Myihome Note

If you use myihome you will need to ensure there is a blank moviejukebox.properties file in your plugin directory or Myihome will not recognise the new version of YAMJ.

# Suggested Java Version

Please make sure you are using the latest 1.6 version of Java at the very least as there have been some security issues.

# Enhancements

 - Issue 2035 !MediaInfo can determine a 3D video source
 - Issue 2345 Get actor role from allocine
 - Issue 2397 Read !MediaInfo values from file
 - Issue 2533 Use priority checks for several movie values
 - Issue 2577 Limit number of scanned items in a single run
 - Issue 2584 Use posters from TheTVDB if language is blank
 - Issue 2586 Respect the NMJ "no scanning here" files
 - Issue 2600 Movie class should handle several movie properties itself
 - Issue 2607 OFDb plugin should scrape more informations than title and plot
 - Issue 2614 Added list of fallback countries if no title for preferred country found in AKAs
 - Issue 2621 Use priority checks also for TV episodes
 - Issue 2625 Common usable search engine tools for finding movie IDs
 - Issue 2630 Set a default language for audio codes with unknown language
 - Issue 2648 Use priority checks for Top250
 
# Issues

 - Issue 1721 Get last certification for country from IMDB instead first one found
 - Issue 2008 Remove HTML tags from allocine TV episode plots
 - Issue 2088 Listing plugin size fix for seasons
 - Issue 2122 Problem with non english characters
 - Issue 2145 Added ability to use !MovieMeter via proxy
 - Issue 2175 Get tagline from IMDb if imdb.full.info is enabled
 - Issue 2321 Countries with accent will be scraped from !FilmAffinity
 - Issue 2466 Not correct rounded rating at the overlay
 - Issue 2525 Adjusted sratim plugin and poster plugin to new website layout
 - Issue 2532 Fixed set sorting for non-TV shows
 - Issue 2542 Information missing with NFO
 - Issue 2547 Preserve watched state if file is not accessible and preserve should be done
 - Issue 2548 Scrape correct person ID from IDMB and alternate search engines
 - Issue 2549 Scrape multiple actors from NFO
 - Issue 2553 Use advanced IMDB search cause IMDB search site has changed
 - Issue 2554 Scrape people in same way before priority checks
 - Issue 2556 index.htm REFRESH URL broken
 - Issue 2559 tvshow NFO file is effectively ignored if filename does not include SxxExx
 - Issue 2560 Read correct FPS value from stored xml file
 - Issue 2561 Set source with highest priority even if movie value has not changed
 - Issue 2562 Accented letters fail in IMDB plot description plugin
 - Issue 2563 NFO has highest priority for default priority of people.actors
 - Issue 2565 Stop over writing Skin when moviejukebox.properties is modified
 - Issue 2566 Fixed retrieval of certification from allocine
 - Issue 2571 Scan multipart movies for complete runtime
 - Issue 2572 Banners not being picked up when scanning
 - Issue 2574 Enhanced search for movie title and year within IMDB
 - Issue 2576 Add comma even if output field value is empty
 - Issue 2578 Error parsing !TrailerLastScan from XML
 - Issue 2579 mjb.dirHash default value missed on moviejukebox-default.properties
 - Issue 2585 Fixed NFO check for TV shows when movies are located in a root directory
 - Issue 2588 IMDB Index out of bounds error
 - Issue 2589 Corrected retrieval of country from IMDB
 - Issue 2590 Added possibility to scrape localized titles for preferred country from AKA section
 - Issue 2596 IMDB does not retrieve Spanish language (ES)
 - Issue 2597 !FileTools: Failed copying file with non english characters
 - Issue 2599 Fixed retrieval of cast and directors from Filmweb
 - Issue 2603 Remove year periods from title
 - Issue 2610 Fixed error when title should be scraped by AKA section
 - Issue 2612 Fixed error when versions should be ignored for AKA scraping
 - Issue 2613 Fixed detection of new IMDB version
 - Issue 2615 Allocine API can process JSON requests as addition to XML
 - Issue 2616 Fixed retrieval of people (cast,directors,writers) from IMDb
 - Issue 2619 Fixed retrieval of Allocine episodes if no plot available
 - Issue 2622 Fixed IMDb episode scanning
 - Issue 2624 Writer data not saved to NFO in XBMC format
 - Issue 2626 Ignore empty actor thumb sections in NFO file
 - Issue 2627 Respect movie.actor.maxCount in any case when parsing NFO file
 - Issue 2629 Find correct filmweb url from Filmweb due layout change
 - Issue 2633 Incorrect sorting using NFO files
 - Issue 2639 Fixed !FilmAffinity plugin due layout change
 - Issue 2646 Fixed hash paths for videos with non-alpha characters in the filename
 - Issue 2661 !FilmKataloguPlugin stopped working
 - Issue 2662 videoimageToken property is ignored
 - Issue 2670 Kinopoisk plugin (does not receive a lot of data)