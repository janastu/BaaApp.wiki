The application allows to track, record waypoints interactively on the map with photo, text-note or voice recordings. The tracks can be exported as the gpx files and upload to the FollowSheep server. The media can be zipped and sent to the server on a mule - an app that will help a person upload using a high bandwidth connection. The application is built to work on android phones with the target android version 4.2. 

## Install

Download the app from https://github.com/janastu/BaaApp/releases/download/v0/baaapp.apk onto the phone. Click to install. The app will be installed.
 

## Configure

After the successful installation, open the app and choose the Settings menu and configure the app for a shepherd and the context. Only the User Name must be set. This should be the name of the individual that shall own the phone. All other configuration can be skipped.
        
### Voice record duration
Change the duration of the voice recording using this menu. Default is 30 seconds.

### User Name 
This setting defines the name of the user (typically a shepherd) using this application. Default is Neelkant Mama. The user information will be added in the config.txt file inside the followsheep folder in your sd card. 

### GPS Logging Interval
This setting inform you how often you want the application to record your track. The default setting is 60 sec. You can change the interval  based on your needs. For example every 0 seconds, which means the app will record your track in every second. It might be drain your battery quickly.

### External Storage Directory 
This setting shows where the tracks will be saved. Default setting of this option is in your internal memory device with a folder named  ‘followsheep’.

### One Directory per Track
If you activate this feature, for every track that you saved it will create another folder inside followsheep folder.

### Filename for named track
 This setting defines the filename format of your tracks. Default setting of this option is your Name,start date and time of track taken. You can ignore this option if you do not want to change it.

### Screen Always On
If you activate this feature, it will make your smartphone screen always on while you tracking using it. This feature decrease your battery life rapidly.

### Background Map
This feature used to show OpenStreetMap background in your track.

### Orientation 
Change the orientation of the button screen to landscape or portrait mode. Default is Automatic.


## How to use

To get started, activate GPS feature in your device and in main page, choose plus icon ‘+’ on the top of the application to start tracking. You will be directed to Track Logger page. If you haven’t activate GPS feature in your device, the app will tell you to activate the feature. On top of the page, you can see how good the accuracy you get and the gps signal strength on your phone. 

To mark the waypoints directly choose the icons: text note, voice record or Take picture. Complete the track. To save & stop tracking, use the Diskette icon on the top page. After that, you can see the track result in Track list in the main page of the app. See your track result with OSM background map by clicking on the track from the Track list in the main page. You will be in the Display track page. The blue line is your tracking line, the yellow star symbol is the waypoints and the yellow people symbol is the end of your track.

To edit the track details, long press on the track from the ‘Track list’ in the main page of the app. Choose ‘Details’ menu. You will be redirected to ‘Track Detail’ page you can also change the name of your tracklog, give description of your track, add tag, export your track into GPX file format. If you want to convert your track log into GPX to be used in different application, you need to convert through the right curved arrow  icon  in ‘Track Detail’ page. The app will convert your track into GPX format and save it in SD card of your smartphone in the followsheep directory (with assumption you didn’t change the folder name and the path in application setting). From the ‘Track Detail’ page you can also upload your track to the Followsheep server. Choose the FollowSheep upload menu option.

To upload the tracks to the Followsheep server from the Track Detail page or from the Track list: long press on the track which you want to upload and then from the list displayed choose Upload to Followsheep. You will be redirected to ‘FollowSheep upload’ page. Change the file name, description and tags if necessary. Then click ‘Save and upload’ button. Your track will be uploaded to the FollowSheep server. 
