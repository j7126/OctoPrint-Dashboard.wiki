OctoPrint-Dashboard currently requires the [DisplayLayerProgress](https://plugins.octoprint.org/plugins/DisplayLayerProgress/) plugin to be installed for all features to work correctly. (This requirement may be removed at some point in the future but it is currently necessary for some features to work.)

### DisplayLayerProgress error message
> Warning: Can't get stats from DisplayLayerProgress. Is it installed, enabled and on the latest version?

This error message indicates that the dashbaord plugin can't detect or communicate with the DisplayLayerProgress, please ensure that it is installed, enabled and correctly configured for your printer. 

If the error message is displayed despite the DLP plugin being installed and working, it can be an indicator of a Javascript error on the page. In that case, open the javascript console in your browser and see [this](https://github.com/StefanCohen/OctoPrint-Dashboard/wiki/Help#the-dashboard-fails-to-load-with-the-dashboardviewmodel-missing-gcodeviewmodel-error-message) help page.

### Fan speed, Layer, Height and Average Layer Time is not updating
These metrics depend on DisplayLayerProgress being installed and working. The Dashboard will display the following warning message at the bottom if DisplayLayerProgress can't be accessed: 
> Warning: Can't get stats from DisplayLayerProgress. Is it installed, enabled and on the latest version?

When starting a print. It can take some time for the metrics to be calculated and displayed. The Average Layer Time is only displayed after the first five layers has been printed. 