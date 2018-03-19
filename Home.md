# TFTray Documentation

## Purpose of this Application
The TFTray is the result of the development of another Application that I am writing for using TinkerForge Hardware.
Due to the fact, that the Communication with the Bricks and Bricklets will be handled by the BrickDaemon Software, it must be assured, that the Service is running if your Software should connect with the Bricks.

Therefore, I wanted to implement a check for the Service Status during the application init and also I wanted to create a small and simple Monitoring of the Service.
The Status should be visible in the SystemTray.

With this thoughts, I have started to create the TFTray to see, how this could be done - and decided then to implement some quick-access functions like Start the Service, or Stop the Service.

