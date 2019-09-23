# WebCam access issues
The Dasboard takes advantage of the Octoprint WebCam normally displayed on the Control tab and tries to show it on the dasboard tab too. This is a bit tricky because OctoPrint embeds a lot of code to stop the stream so it doesn't consume resources when the control tab is not enabled. The Dasboard uses a hack to trick the system by making it think you've switched to the control tab by calling it's onTabChange event and then reverting the internal selectedTab variable back to the dasboard after making that call. This is a bit unreliable and other plugins using a similar hack or that overwrites some of the controlViewModel's internal functions may interfere. The result is that one or more plugins (including the Dashboard) may not be able to display the WebCam stream. Examples of conflicting Plugins are: Webcam Tab, ConsolidateTempControl, TouchUI, Octoprint-WebcamSB. It is therefore recommended to disable other plugins displaying the webcam view when using the Dashboard. 

# Fan speed, Layer, Height and Average Layer Time is not updating
The Dashboard depends on another plugin called [DisplayLayerProgress](https://plugins.octoprint.org/plugins/DisplayLayerProgress/) to be installed and working in order to get these metrics. The Dashboard will display the following warning message at the bottom if DisplayLayerProgress can't be accessed: 
> Warning: Can't get stats from DisplayLayerProgress. Is it installed, enabled and on the latest version?

When starting a print. It can take some time for the metrics to be calculated and displayed. The Average Layer Time is only displayed after the first five layers has been printed. 

# Average Layer Time formatting.
The Average Layer Time comes from the DisplayLayerProgress plugin and is by default formatted as "0h:00m:00s". This looks a bit strange compared to the other times that are formatted as "hh:mm:ss". This can however be addressed by a setting in DisplayLayerProgress. Go to OctoPrint Settings/Plugins/DisplayLayerProgress. In the Display Tab, locate the Average layer duration Format field and change it to "{H:02}:{M:02}:{S:02}"

# Remove DisplayLayerProgress from Toolbar
The DisplaylayerProgress plugin adds a toolbar, sidebar and desktop printer display message by default. If you want to disable these and still use the Dashboard, you can simply Change the following settings in the DisplaylayerProgress plugin settings: 

* Show printer display on Desktop
* Show current height in Statusbar
* Show layer information in Statusbar
* Navigationbar Message

# Layer Offset
Some slicers start at layer zero (like CURA) and some starts at layer one. You can add an offset to the reported Layer height in the Layer tab of the DisplaylayerProgress plugin settings to suit your slicer.

# Disable Fuzzy Print Time Estimates
Octoprint defaults to showing "fuzzy print time estimates" and these are displayed by the dashboard (example: Estimated print time: 1 hour). If you prefer the hh:mm:ss format used elsewhere, go to Settings/Appearance and untick "Show fuzzy print time estimates".