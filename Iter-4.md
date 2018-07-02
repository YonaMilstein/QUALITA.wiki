## Iteration Goal

In this iteration we will work on:
- embed Wix Participate page
- design fixes
- player fullscreen functionality
- search more than 50 videos
- double back bug
- create a final apk version for android and iOS
- run tests and debugging 

## Team Roles

Due to lack of time, we decided to meet frequently, and work on the app together on every mission.

## Closed tasks 

[Zfr](https://github.com/YonaMilstein/QUALITA/wiki/iter-0-ZFR) <br/>
[Prototype](https://github.com/YonaMilstein/QUALITA/blob/master/Prototype1.vp) <br/>
[Iter 1](https://github.com/YonaMilstein/QUALITA/wiki/Iteration-1---MVP) <br/>
[Iter 2](https://github.com/YonaMilstein/QUALITA/wiki/Iter-2) <br/>
[Iter 3](https://github.com/YonaMilstein/QUALITA/wiki/Iter-3)

## Total Estimation

Due to lack of time, we'll have to finish this iteration in one week.


## Retrospective 

### Process
All the tasks have been closed, except for a minor bug - in the participate page, when we navigate to another tab-page and then come back to the participate page, the url collapses.
We handled successfully all the rest of the issues.

### Code review
During this iteration we encountered:
* operating with the iOS system
* double back bug
We overcame by researching online and code debugging.

## Testing
### Manual tests:
* check that only one pop occurs when we click back from a video
* check that if we navigate to another tab-page from video-page, we pop back to the playlist-page
* check that all the videos appear
* check that the back from a video in the search-page pops back to the search
* check that the live audio player keeps running in the background
* check that the video player continues to play constantly without closing the screen
* compare all search results with the actual youtube channel
* compare all videos/playlists results in the replay-page with the actual youtube channel
* stress tests
* copy past into the search
* delete input from the search

## Project summary
### Delivery:
We delivered an android apk version to our client. It is currently running on several devices in the organization. 
After we receive a confirmation that all is in place, we will publish an apk for both android and ios.
### Project-wide retrospective
#### Lessons and conclusions
Due to our traumatizing event, which is that our client changed our application completely after a month of very hard and intense work, Planning ahead and giving a big thought to our risk management table would've helped us recover more quickly and efficiently.
### Content from course lecture
We designed an UML class diagram like we learned in class. The UML class diagram helped us a lot along the project and during the proccess of designing the UML we had a better understanding of the project. For example: we used the UML to see which classes can and should inherit from which class.
### Work process
Once a week all of the group met for a 14 hour session and that was where the main progress happened. <br/>
Once every 2 weeks, we updated our client and got the relavent rejects. <br/>
Once evry 4 weeks, we met with Eran, presented our app, and got his rejects.
### Testing
All along the code writing we made scenarios testing to check if owe code does what it suppose to do. We didn't get the chance to do a full workup to the system and check it with all the data.