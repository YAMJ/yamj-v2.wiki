# NMT Path Examples

# NMT Root Path Examples

The following examples illustrate how to set your NMT Root Path

<table>
  <tr><td>`Location`</td><td>`Path Example`</td></tr>
  <tr><td>`Internal PCH HDD (A-Series)`</td><td>`file:///opt/sybhttpd/localhost.drives/HARD_DISK/Video/`</td></tr>
  <tr><td>`Internal PCH HDD (C-series)`</td><td>`file:///opt/sybhttpd/localhost.drives/SATA_DISK/Video/`</td></tr>
  <tr><td>`USB Attached HDD (A-Series)`</td><td>`file:///opt/sybhttpd/localhost.drives/USB_DRIVE_A-1/`</td></tr>
  <tr><td>`USB Attached HDD (A-Series)`</td><td>`file:///opt/sybhttpd/localhost.drives/USB_DRIVE_B-1/`</td></tr>
  <tr><td>`USB Attached HDD (C-Series)`</td><td>`file:///opt/sybhttpd/localhost.drives/USB_DRIVE_A-1.mounted drive label/`</td></tr>
  <tr><td>`USB Attached HDD (C-Series)`</td><td>`file:///opt/sybhttpd/localhost.drives/USB_DRIVE_B-1.mounted drive label/`</td></tr>
  <tr><td>`HTTP Streaming`</td><td>`http://Server.Name.Or.IP:PortNumber/`</td></tr>
  <tr><td>`NFS & SMB`</td><td>`file:///opt/sybhttpd/localhost.drives/NETWORK_SHARE/VIDEOS/Films/`</td></tr>
  <tr><td>`SMB with user authentication`</td><td>`file:///opt/sybhttpd/localhost.drives/[UserName@ServerName:ShareName/`</td></tr>
  <tr><td>`DVD Drive (C-Series)`</td><td>`file:///opt/sybhttpd/localhost.drives/CDROM/ `</td></tr>
</table>
Note: Please post in the comments if you know what the SMB with auth setting is.

*These locations must be configured or detected on the PCH in order for the links to work.*

# Note: These links _are_ case sensitive.

## If you setup an share on the network setup screen as "VIDEOS" then your `<nmtpath>` link must also reference "VIDEOS" not "videos" or "Videos"

----

## List of speeds

A list of the current speeds attained by each connection method can be found here: [http://networkedmediatank.com/wiki/index.php/Main_Page#What_streaming_speeds_should_I_expect_from_the_various_network_connection_methods.3F NMT Wiki](SMB])