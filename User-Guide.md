I will try to keep this up to date with the current instructions for using the OLD MAID software that is installed on argos-dev and argos-dev2 for displaying and analyzing time series photometry obtained with the ProEM Camera through LightField.

Note: You should get autoguiding with Guide82 running ASAP after beginning data acquisition.  You should also have saved at least two frames before attempting to load SPE file into program.

1. Start OLD-MAID.  There should be a file called "OLDMAID.bat" on the desktop.  Double click on it.

2. Select the SPE file that you are currently acquiring by clicking File > Open SPE or press Ctrl+O.

    The first image should now be displayed.

3. Select your calibration frames in the following order under the Calibrations tab:

    * Dark SPE for science frames (should have the same exposure time as science frames).
    * Dark SPE for flat fields (should have the same exposure time as flat frames).
    * Flat field SPE through the same filter as science frames.

    You should see the displayed image get progressively further calibrated upon loading the first dark and the flat.  If for some reason you did not acquire the required calibration frames at the beginning of the night, you can skip this step and do temporary online photometry on the unreduced frames.

4. Click on the stars that you want to measure photometry for, selecting the target first.

    Note that the star tracking algorithm is quite rudimentary and will likely have trouble with faint stars with a brighter nearby neighbor.  Only select the brighter of these pairs of stars if you must select one.  By default, the displayed light curve is only the target flux divided by the first comp star you selected, but you can choose to divide by a different one through the "Interact" menu.  Try to choose friendly comparison stars (away from edges and other stars).

5. Start running the photometry by clicking File > Run Photometry or pressing Ctrl+R.

    The display should start updating with the most recently acquired frame. Hopefully the circles stay on the stars. If an outlier appears, click the offending point and it will be discarded.  Should you regret your discard, there's a menu option to bring all points back into play.

    The top left panel shows a divided light curve of the target.  A smoothed version is available via the tab.

    The second panel down on the left shows the raw counts for the comparison stars.  The tabs behind display sky brightness and seeing (seeing not yet implemented).

    The bottom left panel shows the FT.

    Autoscaling of all panels is interrupted if you zoom in (scroll wheel) or pan (click and drag).  To enable autoscaling again, mouseover the panel and click the small "A" in the bottom left corner.

    The program does not yet choose an optimal aperture automatically.  You can change the aperture size for the displayed data through the "Interact" menu.


6. Once you stop acquiring new data, the program should catch up and detect the presence of a footer in the SPE file pretty quickly.  To reduce the data from your next run on a new target, close the OLD MAID program down completely first and then restart it.


When the code breaks, please let me know! -Keaton 