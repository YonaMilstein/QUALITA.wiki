# SDS - Software Design Specification

## Introduction Document goals
This document will describe the system architecture and design of our project.
In this document, we will provide several views of the system's design in order to:

* Planning the system correctly and efficiently
* Describing the scope of work
* Checking correctness of software design
* Divide the project into organized structures
* Responding to risks

## Main Product Features & Capabilities
| | Capability |Description | Risk level |
|-|-----------|------------|------------|
| 1 |VOD video|the system will take a playlist from youtube| high|
| 2 |Direct video|the system will take an online playlist from youtube| high|
| 3 |VOD audio|the system will take a playlist from soundcloud and presents the list on the app| medium |
| 4 |Direct audio|the system will take an online playlist from soundcloud and presents the list on the app| medium|
| 5 |Dinamyc Admin Update|The client needs the source of participate and the category links to update them automaticly| low |
| 6 | Search| Users can search video/audio by open search and category search | medium|

## Related Documentation
* [Risk Management](https://github.com/YonaMilstein/QUALITA/wiki/Inception#risk-management)
* [user manual](https://github.com/YonaMilstein/QUALITA/wiki/User-manual)
* [sds](https://github.com/YonaMilstein/QUALITA/wiki/User-manual)
* [SDS Review Summary](https://github.com/YonaMilstein/QUALITA/wiki)

## UML Modeling

### CRC Cards & Class Diagrams:

![user](https://github.com/YonaMilstein/QUALITA/blob/master/image/user.PNG)
![admin](https://github.com/YonaMilstein/QUALITA/blob/master/image/admin.PNG)
### StateChart Diagram:

![StateChart](https://github.com/YonaMilstein/QUALITA/blob/master/image/statechart.PNG)

### Class Diagram:

![Class Diagram](https://github.com/YonaMilstein/QUALITA/blob/master/image/classDiagram.PNG)


## Persistence
* The application's data and and items will be stored in a database placed at firebase. 
* When the device is connected the database synchronizes the local data changes in real time.

## Non-functional Requirements
* Direct video broadcast and VOD's video playlists will pull media from Youtube with Youtube's API.
* Direct audio broadcast and VOD's audio playlists  will pull media from SoundCloud with SoundCloud's API.
* The system will support the French language and will be suitable for people with a basic computer background.
* The system will be compatible with Android and iOS.

## Risk management
The updated risk table can be found [here](https://github.com/YonaMilstein/QUALITA/wiki/Inception#risk-management).
