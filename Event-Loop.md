Here I define everything that the ProEMOnline software does.  The software behavior is broken down into four stages:

## Stage 0 - Initialization

The program sets up all of its GUI Widgets and Whatnots. No data has been read in and nothing is being saved in this stage.  The program is waiting for the user to select an SPE file to operate on.

## Stage 1 - New data

Stage 1 begins with the selection of an SPE file.  Here:
1. Logging of software behavior begins.  Log written to the data directory.
2. The code figures out (perhaps with a little help) the proper data reduction procedures for dark subtraction and flat fielding of the incoming data.
3. The user clicks on the first data frame to select the target and comparison stars.

## Stage 2 - Online reduction

The program is constantly checking for new data.  Each time it revisits the SPE file:
1. New frames are read in and reduced (dark subtracted and flat fielded).
2. Aperture photometry is performed for a range of apertures (automatically following the stars).
3. The optimal aperture and combination of comparison stars are assessed, and plots are updated.

During this process, there are a variety of opportunities for user intervention:
* Any bad points (outliers) in the light curve can be clicked on and subsequently ignored.
* In the event that the star-following routine loses track of a star, they can be hand-selected again at any arbitrary frame.
* Other customization stuff like changing the smoothing level for the smoothed light curve, etc.

## Stage 3 - Finalization

Stage 3 begins when the software detects the presence of footer metadata in the SPE file, signifying that data acquisition has stopped.  The following final steps are done:

* Final light curves are written to the data folder.
* Images of the light curve and FT are saved.
* The observing log is saved.
* The timestamps are validated.
* Verify that the calibrations used match the experimental setup.
* Weather data, night report, and the history of clock corrections are saved.
* Wait until new file in opened to go back to Stage 1.
