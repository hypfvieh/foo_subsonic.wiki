
# Installing foo_subsonic

To use foo_subsonic in your foobar2000 installation copy the foo_subsonic.dll either to your foobar2000 installation directory (e.g. C:\Programm Files\foobar2000\components) or to your individual profile (e.g. C:\Users\yourUserName\AppData\Roaming\foobar2000\components).

If you want to install it to your profile, you have to create a folder inside the components folder named "foo_subsonic". Place the foo_subsonic.dll in there.

# Setup

## Basic Setup
First you have to setup the plugin.
Go to File -> Preferences -> Media Library -> Subsonic Streaming Client

URL => Enter the URL to your Subsonic Server, e.g. http://subsonic.server or https://subsonic.server

If you use self-signed (or 'invalid') certificates (when using https), check the checkbox "Allow self-signed Certificates".

In Field "Username" and "Password" enter your login. 
If you don't want to save your credentials, leave them blank. 
You will then be asked for your login data when trying to connect to subsonic server.

**CAUTION** Subsonic's API usually uses unencrypted passwords. It is advised to create a seperate user for streaming with a minimal set of permissions. The support of md5-hashes are only available in Subsonic 1.13 and higher. This API version is currently not supported by foo_subsonic.

To somehow increase security you should enable "Send Password Hex-Encoded". This is not an encryption!
It just obscures the password!

Next you can specifiy a wait timeout, this means foo_subsonic will cancel the connection attempt to the subsonic server if it does not get any response in that period.
The default of 10 seconds should be ok, but if you have trouble you can increase it.

## Advanced Setup

Checkbox "Download/Show CoverArt" enables/disables the retrieval and displaying of album covers for a song selected in playlist. 

Checkbox "Resize CoverArt to" enables/disables the resizing of cover art. The resizing is done by the subsonic server. This option is useful if most of your album art is big (e.g. bigger than 1000px). This will also allow bandwith saving.
The default size used is 500px. You can increase/decrease this if you want higher/lower resolution covers.
Cover arts will be cached, which means, covers for one album are only downloaded once.

"Load Album Cache on Foobar startup" / "Load Playlist Cache on Foobar startup":
These two options will load the foo_subsonic cache on startup. If you have a big library this will slow down foobar2000 startup. 

I tested it with around 39000 songs, this will block foobar on an average machine for 2 seconds during startup. Anyway, if you do not use subsonic every day, you can turn cache loading off, so you save time on foobar start.

If you chose to disable cache loading on startup, you can load the cache on demand by right clicking in the foo_subsonic window and choose "Reload Cache".

The button "Clear CoverArt Cache" will remove all cached cover arts, which in turn means it will be re-downloaded the next time a song is played/selected in playlist.

"Clear Offline Cache" will delete everything from the cache:
- Playlists
- Tracks
- Albums
- CoverArts

Proxy Settings are for the connection to Subsonic server. As I use my own implementation of WINHTTP, you have to specify proxy settings manually here.

"No Proxy": disables proxy usage
"Use System Settings": try to use Internet Explorer Settings
"Use Settings Below": Enter proxy manually, HTTP-Proxies have to be entered with "http://" prefix, SOCKS proxies with "socks://" or "socks5://".


# Usage


## Get Albums / Playlist

To get the list of albums/playlists go to View -> Subsonic Client.
Right click in the window and choose either "Retrieve/Update Subsonic Catalog" or "Retrieve/Update Subsonic Playlists".

Downloading the Album list can take some time, depending on how many albums/songs your subsonic server provides.

If you already have downloaded the list of artists/albums/tracks, you can update an individual artist by right clicking the artist and selected "update selected artist".
This will requery all albums and tracks of this particular artist.

## Updating an artist
Sometimes, when you already have downloaded your catalog, you want to update a given artist because there are new albums for that artist on the server.

To update the album list (including all tracks of these albums) of a specific artist, click on the artist with the left mouse button. Then click the right button and select 'Update selected artist'.

## Search

If you don't want to download the complete subsonic library, you can use the "Search" menu to start querying the subsonic server.

## Adding to playlist

As I'm unable to get drag & drop working properly (patches are welcome!), you can add songs or albums to the current playlist by double clicking. 

Double clicking an album will add all songs of that album.
Also double clicking a retrieved playlist will add the complete playlist.

If you are in the search dialog you can also do multi-select  (using SHIFT oder CTRL key) and double click to add multiple entries.
