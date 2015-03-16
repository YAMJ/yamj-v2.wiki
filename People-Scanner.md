# Configuration and settings for the people scanner.

# Introduction

In v2.5 of MovieJukebox we now have a people scanner used to download information on the cast, directors and writers for the videos in your library.

You can enable the people scanner with the following changes to your moviejukebox.properties file
```
mjb.people=true
mjb.includePhoto=true
```

For the indexing and display, the following changes must also be made
```
mjb.categories.indexList=Person (Append this to the end)
mjb.categories.displayList=Person (Append this to the end)
```
You can find more options in [Properties Configuration: Persons](PropertiesConfiguration#Person_Scanner)