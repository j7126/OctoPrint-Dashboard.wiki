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