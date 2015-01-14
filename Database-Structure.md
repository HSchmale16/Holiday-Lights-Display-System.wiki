The database is divided up into several tables. Below is a description of each table with it's SQLite schema.

#MEDIA#
The Media table contains the metadata of the songs to use on the server.

##SCHEMA##
ID INTEGER PRIMARY KEY            // ROW ID
NAME TEXT                         // Name of the file
PATH TEXT                         // Relative Path from executable to song file

#DEVICES#
The devices table contains a list of devices that the server should send the shows to.