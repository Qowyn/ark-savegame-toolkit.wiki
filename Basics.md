While ARK:SE is a UE4 game, the developers decided to create their own fileformat for storing the persistent game data, which is:
* [[Persistent map data|arkFormat6]]
* [[Player profiles|arkprofile]]
* [[Tribes|arktribe]]

All data in those files is stored with little-endian byte order and, depending on the format and its version, a [[name|Datatypes#name]] deduplication table may be used.