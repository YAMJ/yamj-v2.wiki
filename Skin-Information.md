# Information for skin makers

This page will provide information for skin makers on various aspects of MovieJukebox.

Please feel free to ask questions about how MovieJukebox works (in relation to skinning) and information will be added here.

**Contents:**
<wiki:toc max_depth="1" />


----


# version.xml

With version 2.5, the "version.xml" file that is in the root of the skin's directory will be read and the information displayed on screen and saved in the log file.

This allows you to make sure that a user has the latest version of your skin and also display a short message about the skin.

## Format

The format of the version.xml file is a standard XML layout.

**Example**
```
<skin>
  <name>Enter the name of the skin</name>
  <version>Version of the skin</version>
  <date>Date the skin was released</date>
  <message>message to display on screen/in the log file</message>
</skin>
```

### `<name>`

The name of the skin.

### `<version>`

The version of the skin.

### `<date>`

The date the skin was released.

### `<message>`

A multi-line message to display on screen and in the log file. Just repeat the `<message>` line as many times as you need.

**Example**
```
  <message>Line 1</message>
  <message>Line 2</message>
  <message>Line 3</message>
```


----