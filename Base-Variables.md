Every variable that isn't used internally by an aspect of the GUI or an individual function is called (here) a base variable.  These are all variables that multiple aspects of the program may need access to.  Here are some of those:

* `stage` (int)
The stage variable keeps track of what mode the program is currently operating in, as follows:
  * Stage 0 - Program Initialized, waiting to open SPE file.
  * Stage 1 - SPE file open, stars are being selected
  * Stage 2 - Online data reduction and aperture photometry/plotting is being done.
  * Stage 3 - End of data acquisition detected. Final data written to file.  Timestamps verified.  Log saved.  Weather/time log data saved.

* `spefile` (string)
Filename of the spe file being operated on.

* `ptr` (int)
The number of the last loaded frame.  Why "ptr"?  Who knows.
