## Before You Begin
* To get eye tracking data, this plugin uses the iTrace-Core. You must have this program installed before you can use the extension. It is available here: https://github.com/iTrace-Dev/iTrace-Core
* Ensure the iTrace VS Plugin has been installed as described here, [[Installing the iTrace VS Plugin]]

## Basic Usage
1) Right click Visual Studio and open it as an administrator. This is to ensure the plugin has all the required permissions to connect/listen to sockets, and create/write to files.
2) Open the project you will run eye tracking on.
3) You should see an iTrace window pane with controls. If you do not, open it up by going to View > Other Windows > iTrace VS
4) With the iTrace Core application open, click on Connect to Core. After that, use the iTrace Core application to configure the recording session, and then click Start Tracker.
5) When finished with a given recording session you can stop the tracker using the iTrace Core Application. From here a new session can be started immediately by simply restarting the tracker from the iTrace Core Application.
6) If you are completely finished with data collection from your subject, stop the tracker using the iTrace Core application and then click disconnect on the plugin.

## Changing the Socket Port
* The socket port number setting can be found by going to Tools > Options and from that menu clicking on iTrace > iTrace Settings
* Change the socket port number to your desired value and click OK
  * This change goes into effect when you click the Connect to Core button so do this before beginning a session
  * Ensure all socket port changes are also done to the iTrace Core Application. Mismatched socket ports will result in you being unable to connect the two tools.