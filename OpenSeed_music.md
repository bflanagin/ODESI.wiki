The OpenSeed Music modules is used to find, and download music stored on the Steem blockchain as well as ipfs. The available functions are only a small portion of the desired functionality but there is enough to create an embedded music player, or other media centric applications. 

As a part of the service the original files which can be any number of formats, are re-encoded into a high quality Ogg Vorbis file for use in most game engines. 

The music module returns a json formated text string containing: original file, account name, Song Title, Steem Post, Track Image, Curated play list, Date, Ogg file, Type, Genre,Tags,Duration 

* **get_artist_tracks(artist)**: List all tracks available based on artist account. 

* **get_new_artists(number)**: New artists based on date and number. Currently this feature returns any artist that has a new track, not necessarily "New artists". However, unlike the function below the artist is only counted once regardless to how many tracks they may have uploaded between calls. 

* **get_new_tracks(number)**: New tracks lists any new tracks found on OpenSeed based on date and the number requested. 

* **get_genres()**: Returns a list of genres available based on the genre tags in the database.

* **get_genre_tracks(genre)**: Returns all tracks in the system based on genre. In the future this function may include a "Level" option that dictates how granular the genres are listed.  