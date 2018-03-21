On this page, you will find a short description, of how to use this application.

# Notifications and Indicators
The main reason for this application is, to provide the user a fast and easy way to check, if the Brick Daemon Service is running or not.

Therefor, the Application is showing the Service Status with using a green or red TinkerForge Symbol in the Tray.
It is also showing a small Notification popup if the user is changing the Status of the Service through the application²

For changing a Service Status from running to stopped or from stopped back to running, the application needs full administrator rights to do this.
If the application is not already running with admin privileges, the Windows UAC will pop up as soon as one of the tasks (Start / Stop) will be called.

If the user is accepting the UAC Dialog with YES, the application will restart with Admin privileges - but it won't continue with the requested action automatically.
The user needs to select the last action that he wanted to perform again.

![Windows UAC Dialog](https://christoph.caina.family/dev/TinkerForge/TFTray/doc/img/TFUacDialog.png)

***
  
## 1. Online
### Online Indicator Icon
![OnlineIndicator](https://christoph.caina.family/dev/TinkerForge/TFTray/doc/img/TFOnlineIndicator.png)

### Online Notification (Windows 8.1)
![OnlineNotification_Win8](https://christoph.caina.family/dev/TinkerForge/TFTray/doc/img/TFOnlineNotification_Win8.png)

### Online Notification (Windows 10)
![OnlineNotification_Win10](https://christoph.caina.family/dev/TinkerForge/TFTray/doc/img/TFOnlineNotification_Win10.png)

  
  
## 2. Offline
### Offline Indicator Icon
![OfflineIndicator](https://christoph.caina.family/dev/TinkerForge/TFTray/doc/img/TFOfflineIndicator.png)

### Offline Notification (Windows 8.1)
![OfflineNotification_Win8](https://christoph.caina.family/dev/TinkerForge/TFTray/doc/img/TFOfflineNotification_Win8.png)

### Offline Notification (Windows 10)
![OfflineNotification_Win10](https://christoph.caina.family/dev/TinkerForge/TFTray/doc/img/TFOfflineNotification_Win10.png)

***

² = currently, the application can't show a notification when the Service Status has changed from outside of the application (in services.msc directly).
Anyway, the Indicator Icon is changing if the Service Status has changed.
Right now, the software is checking the Service Status periodically every x ms and we would show a Notification Message every time, when we're checking if the status of the Service has changed or not.