I will try to keep this up to date with the current instructions for using the OLD MAID software that is installed on argos-dev and argos-dev2 for displaying and analyzing time series photometry obtained with the ProEM Camera through LightField.

As of 09/29/2015, the software is not yet installed, so this isn't applicable outside of my mind.

Note: You should get autoguiding with Guide82 running ASAP after beginning data acquisition.

1. Start OLD-MAID.  There should be something called OLD-MAID on the desktop.  Double click on it.

2. Select the SPE file that you are currently acquiring by clicking File > Open SPE or press Ctrl+O.

The first image should now be displayed.

3. Select your calibration frames in the following order under the Calibrations tab:

* Dark SPE for science frames (should have the same exposure time as science frames).
* Flat field SPE through the same filter as science frames.
* Dark SPE for flat fields (should have the same exposure time as flat frames).

You should see the displayed image get progressively further calibrated at steps with each dark frame selected.

4. Click on the stars that you want to measure photometry for, selecting the target first.

Note that the star tracking algorithm is quite rudimentary and will likely have trouble with faint stars with a brighter nearby neighbor.  Only select the brighter of these pairs of stars if you must select one.

5. Start running the photometry by clicking File > Run Photometry or pressing Ctrl+R.

The display should start updating with the most recently acquired frame. Hopefully the circles stay on the stars. If an outlier appears, click the offending point and it will be discarded.  Should you regret your discard, there's a menu option to bring all points back into play.

The top left panel shows a divided light curve of the target.  A smoothed version is available via the tab.

The second panel down on the left shows the raw counts for the comparison star.  The tab behind it is not presently active.

The bottom left panel shows the FT.

Autoscaling of all panels is interrupted if you zoom in (scroll wheel) or pan (click and drag).  To enable autoscaling again, mouseover the panel and click the small "A" in the bottom left corner.

When the code breaks, please let me know! -Keaton