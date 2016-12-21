A data syncing application using a single Raspberry Pi for syncronisation between many android tablets. Designed for recording behavioural observations in field sites in remote locations, off grid and off line - for example working from solar powered devices and using an ad hoc wifi connection.

The android app is on the play store here (with very out of date screenshots) : https://play.google.com/store/apps/details?id=foam.mongoose

A very similar setup has been in use in India (http://fo.am/symbai/) which shares a lot of code with Mongoose 2000, and also bits of it have made their way into various projects such as http://fo.am/uav-toolkit/ and recently https://play.google.com/store/apps/details?id=foam.crapapppro

We also have a publication pending on Mongoose 2000 with more technical details...

# Usage pattern

1. Head out to do an observation, e.g. group composition.
2. Mongooses are individually weighed and the weights are recorded, pregnant females, etc etc.
3. A new mongoose is born, recorded by creating a new mongoose on one of the tablets.
4. Later that day, the Raspberry Pi is turned on (or is it on all the time?), all the tablets are set to sync mode and left for 1/2 hour or so to do their thing.
5. What is happening: The weights and other observation data is sent to the Raspberry Pi - the new mongoose is also send and returned back out to all the other tablets too. When all the tablets have finished uploading and no more data is being sent by the Pi the tablets all display "I'm synced with the Raspberry Pi" and play a sound.

At some periodic interval, the backup button is pressed on one of the tablets - this downloads the Pi database over it's wifi and saves it to the tablet. Switching the wifi from the Pi to a normal internet router, the app can then add it as an email attachment and it can be sent over gmail back to the UK.

Our stopgap measure for converting this into the Access database form is to use a Python script: 
https://github.com/nebogeo/mongoose-converter 
Which extracts all the entities in the Pi database, and converts them into multiple CSV files. This data is appended to the main database.

# Development notes

SQLite was chosen as something rock solid and mature to base everything on. It does lots of essential boring scary stuff like ACID transaction locking - important when you're running on flakey sdcards. The entire database also exists as a single binary file, which can be emailed off site for backup and data transfer (currently). It's very commonly used in mobile apps, although usually not quite to this extent.

## Redundant by design

We have lots of devices in use, so we make advantage of this in order to replicate data as much as we can. Firstly, nothing is ever deleted (to delete an entity simply sets it's 'deleted' attribute to 1 which hides it from the user interface). We have a secondary admin app that allows you to see and edit everything in the database, for example allowing you to un-delete entities to get them back:
https://play.google.com/store/apps/details?id=foam.mongoosedb

Secondly each tablet has it's own mongoose database (local-mongoose.db), which is exactly the same structure as the Raspberry Pi's one, and accessed with exactly the same code (one of the reasons for using Scheme, due to it's portability). 

At any time the Raspberry Pi can be lost or stood on by an elephant, the sdcard can fail and all the data is still safe on the tablets. Alternatively one of the tablets can be lost or dropped into a river - and all you will lose is that day's observations on that tablet.

There are two types of data currently - "sync": entities that need syncing, mongooses and packs - and "stream" entities that are not synced, which are observational data like weights and pup focals which are sent one way to the Raspberry Pi but not back out to the tablets. 

This means that it is theoretically possible to lose data if the Raspberry Pi *and* a tablet are lost at the same time, as the observations on that tablet are replicated on the Pi but not the other tablets. We could consider replicating these also across all tablets, but it's quite a lot of data.

## entity-attribute-value system (EAV)

When doing an android application update we need to be able to add new types to the database ('columns' and 'tables') dynamically, and the Raspberry Pi - which can't be remotely updated, needs to adapt automatically to these changes. We also need to be able to support syncing across multiple devices. 

I spent a while looking for an off the shelf system based on SQLite that would do all this, but no dice. So I used an EAV setup to add a level of indirection to the SQL tables so we can dynamically create new entities and add attribute fields, and the syncing system works on top of this.

Each item in the database (e.g. a mongoose, pack or pup-focal observation) is an entity, which contains a version number, a local id (the primary key) which has meaning on the local database only, and a unique-id string which is common to all databases across the network. Entities are split into different types, and are associated with attributes which make up their contents. The attributes of the entity are stored in key-type-value attributes (ktv). Entities are comprised of multiple ktv attributes.

A note on unique ids: they are of the form "user name"-"unix timestamp seconds":"unix timestamp milliseconds", e.g. "Mwesige Kenneth Araali-1452703122:896950" which gives us a decent system wide hashing, and means everything else can be modified about an entity and it maintains it's identity. These unique IDs are not generally user displayed.

## Thoughts on replacing the main Access database with a server

* The current separation of concerns with the Access database is something we probably want to maintain - there is no reason this should have the EAV structure for example, it needs to be optimised for analysis rather than syncing or mobile use. A well used protocol (e.g. RabbitMQ) should be used. 

* We could keep the Raspberry Pi but plug it into the internet (maintaining it's local wifi as now for the tablets) and have it update a server when changes occur - storing them up if the connection is non-existent or slow.

* We could get rid of the Raspberry Pi entirely, and use the server to do the syncing - or move the tablets onto a p2p syncing system (e.g. perhaps over bluetooth, maybe a blockchain, git??) and have them send the data directly as it changes. 

## Syncing system

When an entity is edited or added, it's flagged as dirty - along with the individual attributes which are changed.

The entity dirty flag is used to determine which entities need to be sent to the server when syncing, and the attribute's dirty flags indicate which individual items need sending.

The server increments the entity version number on receipt of a changed values, which is used to determine which entities are needed updating on other clients.

In this way, data changes are merged and propagated through the system - it's possible for two people to change different values in the same mongoose at the same time, this will be merged correctly. If the same value is changed by two people, the last one to sync will have priority.

Files can be associated with attributes, and are synced too (e.g. images)

## Gory syncing details

Sending data from client to server is all about dirty flags:

| Android (client)              |   Raspberry Pi (server)      |
|-------------------------------|------------------------------|
| Data edited or created - cause entities and attributes to be flagged as 'dirty' |      |
| For each dirty entity, send all dirty attributes | Return message to confirm reciept |
| Clean dirty flags on returned message | |
|                               | Overwrite all dirty attributes, increment version number |

Receiving changes from the server to the client is all about version numbers:

| Android (client)              |   Raspberry Pi (server)      |
|-------------------------------|------------------------------|
| Request all entity version numbers | Send versions...      |
| Check each local entity, request updates | Send complete entity, with all attributes |
| Overwrite/add new entities    |  |


