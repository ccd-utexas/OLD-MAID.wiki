Here I define everything that the ProEMOnline software does.  The software behavior is broken down into four stages:

## Stage 0 - Initialization

The program sets up all of its GUI Widgets and Whatnots. No data has been read in and nothing is being saved in this stage.  The program is waiting for the user to select an SPE file to operate on.

## Stage 1 - New data

Stage 1 begins with the selection of an SPE file.  Here:
1. Logging of software behavior begins.  Log written to the data directory.
2. The code figures out (perhaps with a little help) the proper data reduction procedures for dark subtraction and flat fielding of the incoming data.
3. The user clicks on the first data frame to select the target and comparison stars.

## Stage 2 - Online reduction

