# Server  
The Server handles all messages from the connected Clients and will send Notifies back to them, regarding of their Permissions and implemented Functions to handle them.  

## How to start a Server  
To start a Server, the User has to start the Client and then Click on "Create own Server". To be functionable, the User has to have a version of [youtube-dl](https://rg3.github.io/youtube-dl/) installed, with the youtube-dl.exe in the same folder as the Client itself.  

## What the Server does  
The Server will create three Files upon starting. One is the .bat-File, that will check for possible updates for Youtube-dl. The second one is the .ini-File, where options can be edited by the User, e.g. The maximum count of connected Admins, the password for each Permission, etc. The third one is the init-File for the Server, where properties for the Server are stored. For each new Playlist, the Server creates, another File will be added to the Folder, with the name of the Gaplist as Filename, e.g. gaplist.jb.  

## How to use the Server  
When starting the Server for the first time on the Device, it will create a new, empty Gaplist called "gaplist.jb". After starting the Server, the Clients can connect to it, using the IP of the Device and the Port of the Server. After connecting, Tracks can be added to either List, Wishlist and Gaplist (depends on Permissions of the Client adding the Track). When an Admin calls to save the Gaplist, the Gaplist will be saved in its belonging File on the Device.  

### Created by  
The Server was written by [mellich](https://github.com/Mellich)