# Full Screen

Dashboard can enter full screen clicking the full screen icon, which will by default be located second from the right in the top right.

Full Screen Icon:
![Full Screen Icon](https://raw.githubusercontent.com/j7126/OctoPrint-Dashboard/e2b5a445949f0af05bae9023c5142c694620565e/octoprint_dashboard/static/img/fullscreen-icon.png)

# Full page / Kiosk

Dashboard can enter full page mode clicking the full page icon, which will by default be located in the top right. Full page mode will cause dashboard to fill the entire browser window instead of the entire screen.

Full Page Icon:
![Full Screen Icon](https://raw.githubusercontent.com/j7126/OctoPrint-Dashboard/e2b5a445949f0af05bae9023c5142c694620565e/octoprint_dashboard/static/img/fullwindow-icon.png)

## Enter Kiosk mode automatically

It is possible to let the Dashboard tab fill the entire browser window via the URL Parameter "dashboard=full". Example: `http://octopi.local/?dashboard=full`. This is useful when using a browser in "Kiosk" mode to monitor prints. If you would the webcam was always disabled for this device but still active for others, you can create a new OctoPrint user without webcam access and log into it for your kiosk device.