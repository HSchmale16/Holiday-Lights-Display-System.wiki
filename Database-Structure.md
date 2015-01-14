The database is divided up into several tables. Below is a description of each table with it's SQLite schema.

#MEDIA#
The Media table contains the metadata of the songs to use on the server.

##SCHEMA##
* **ID INTEGER PRIMARY KEY AUTOINCREMENT** - The ROW ID
* **NAME TEXT** - The Name of the file
* **PATH TEXT** - The Relative Path from executable to song file

#DEVICES#
The devices table contains a list of devices that the server should send the shows to.

##SCHEMA##
* **ID INTEGER PRIMARY KEY AUTOINCREMENT** - The Row Id
* **NAME TEXT** - Desired name of the device