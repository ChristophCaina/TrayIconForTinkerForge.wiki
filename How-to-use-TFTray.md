On this page, you will find a short description, of how to use this application.

# Notifications and Indicators
The main reason for this application is, to provide the user a fast and easy way to check, if the Brick Daemon Service is running or not.

Therefor, the Application is showing the Service Status with using a green or red TinkerForge Symbol in the Tray.
It is also showing a small Notification popup if the user is changing the Status of the Service through the application²

## Online
### Online Indicator Icon
![OnlineIndicator](https://christoph.caina.family/dev/TinkerForge/TFTray/doc/img/TFOnlineIndicator.png)

### Online Notification (Windows 8.1)
![OnlineNotification](https://christoph.caina.family/dev/TinkerForge/TFTray/doc/img/TFOnlineNotification.png)

## Offline
### Offline Indicator Icon
![OfflineIndicator](https://christoph.caina.family/dev/TinkerForge/TFTray/doc/img/TFOfflineIndicator.png)

### Offline Notification (Windows 8.1)
![OfflineNotification](https://christoph.caina.family/dev/TinkerForge/TFTray/doc/img/TFOfflineNotification.png)


² = currently, the application can't show a notification when the Service Status has changed from outside of the application (in services.msc directly).
Anyway, the Indicator Icon is changing if the Service Status has changed.
Right now, the software is checking the Service Status periodically every x ms and we would show a Notification Message every time, when we're checking if the status of the Service has changed or not.