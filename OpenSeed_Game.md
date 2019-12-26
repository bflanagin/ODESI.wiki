OpenSeed-Games similar to OpenSeed-Music is a set of functions that enables Game developers to use OpenSeed for cloud services. These services are some of the older features of OpenSeed and as such haven't been re-written yet.

* **get_leaderboard(app_pub_id)**: Gets the leaderboard for the given game. Returns json parse-able data.

* **update_leaderboard(app_pub_id,userid,data)**: Updates leaderboard database file on OpenSeed.

* **find_match(app_pub_id,userid,data)**: Used to find network matches for games that support them. The data variable would be used for per-app data that can be used in the match making algorithm. A standard may be needed for this data but we are still working out what developers will need.

* **join_match(app_pub_id,userid,matchid)**: Sets up the connection to the games multiplayer match. OpenSeed will have multiplayer servers to facilitate matched based games.

* **save_game(app_pub_id,userid,data)**: Similar to the update_leaderboard function this will allow developers to offer synced game saves across platforms and devices. 

* **game_sync(app_pub_id,userid,content)**: Gets the requested content from OpenSeed, this includes saved games, custom levels, and in-game purchases. 
 