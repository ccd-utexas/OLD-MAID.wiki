I will try to keep this up to date with the current instructions for using the OLD MAID software that is installed on argos-dev and argos-dev2 for displaying and analyzing time series photometry obtained with the ProEM Camera through LightField.

Important note: Currently none of the light curves, nor the observing log are saved anywhere. A file with the absolute timestamps is written, and the reduced (master) bias/darks/flats that you import are written as fits files.  Please save the data at the end of your run and record your observing log as you have done prior to this program's existence.

Note: You should get autoguiding with Guide82 running ASAP after beginning data acquisition.  Sending frames to the autoguider is handled with a separate script (in case you don't want to do photometry of frames you autoguide on for focusing or other reasons) but you can also run the autoguider on the current file from within OLD MAID.  This program is described at the bottom of this page.

1. Start OLD-MAID.  There should be a file called "OLDMAID.bat" on the desktop.  Double click on it.

2. Select the SPE file that you are currently acquiring by clicking File > Open SPE or press Ctrl+O.

    The first image should now be displayed.

3. If you haven't already, begin sending frames to Guide82  by clicking File > Feed to Autoguider.

3. Select your calibration frames in the following order under the Calibrations tab:

    * Dark SPE for science frames (should have the same exposure time as science frames).
    * Dark SPE for flat fields (should have the same exposure time as flat frames, but bias frames are also allowed).
    * Flat field SPE through the same filter as science frames (the software hangs for a moment while the master flat is reduced; please be patient).

    You should see the displayed image get progressively further calibrated upon loading the first dark and the flat.  If for some reason you did not acquire the required calibration frames at the beginning of the night, you can skip this step and do temporary online photometry on the unreduced frames.

4. Click on the stars that you want to measure photometry for, selecting the target first.

    Note that the star tracking algorithm is quite rudimentary and will likely have trouble with faint stars with a brighter nearby neighbor.  Only select the brighter of these pairs of stars if you must select one.  By default, the displayed light curve is only the target flux divided by the first comp star you selected, but you can choose to divide by a different comparison through the "Interact" menu.  Try to choose friendly comparison stars (away from edges and other stars).

5. Start running the photometry by clicking File > Run Photometry or pressing Ctrl+R.

    The display should start updating with the most recently acquired frame. Hopefully the circles stay on the stars. If an outlier appears in the divided light curve, click the offending point and it will be discarded.  Should you regret your discard, there's a menu option to bring all points back into play.

    The top left panel shows a divided light curve of the target.  A smoothed version is available via the tab (need to fix the smoothing function!  Don't trust this panel!).

    The second panel down on the left shows the raw counts for the comparison stars.  The tabs behind display sky brightness (implemented) and seeing (seeing not yet implemented).

    The bottom left panel shows the FT.  This panel only updates occasionally in order to keep things moving along quickly.  If you want to force an update, do so though the File menu.

    Autoscaling of all panels is interrupted if you zoom in (scroll wheel) or pan (click and drag).  To enable autoscaling again, mouseover the panel and click the small "A" in the bottom left corner.

    The program does not yet choose an optimal aperture automatically.  You can change the aperture size for the displayed data through the "Interact" menu.


6. Once you stop acquiring new data, the program should catch up and detect the presence of a footer in the SPE file pretty quickly.  To reduce the data from your next run on a new target, close the OLD MAID program down completely first and then restart it.


When the code breaks, please let me know! -Keaton 


ABOUT AUTOGUIDING:

To send frames from any SPE file that you are actively writing new data to (whether open in OLD MAID or not), double click toAutoguider.bat on the desktop and open the SPE file by pressing the button on the left of the new window that opens up.  It should be that easy, but it hasn't been fully tested yet.  If this does not work, please send data to the autoguider the old way, through an IPython Notebook.

If you do have data open in the OLD MAID software, you can send this to the Autoguider through an option in the File menu.