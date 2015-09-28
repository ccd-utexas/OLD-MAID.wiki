Every variable that isn't used internally by an aspect of the GUI or an individual function is called (here) a base variable.  These are all variables that multiple aspects of the program may need access to.  Here are some of those:

### Defined at beginning of program

* `stage` (int)
The stage variable keeps track of what mode the program is currently operating in, as follows:
  * Stage 0 - Program Initialized, waiting to open SPE file.
  * Stage 1 - SPE file open, stars are being selected
  * Stage 2 - Online data reduction and aperture photometry/plotting is being done.
  * Stage 3 - End of data acquisition detected. Final data written to file.  Timestamps verified.  Log saved.  Weather/time log data saved.

### Defined at the start of Stage 1 codeblock
* `spefile` (string)
Filename of the spe file being operated on.

* `spe` (spe file data)
Holds the data of recently opened spe file.

* `framenum` (int)
The number of the last loaded frame.  Starts at -1 before data is read.

* `selectingstars` (bool)
Flag to indicate whether we are currently selecting stars in the frame

* `numstars` (int)
Number of stars to do photometry on (target first)
0 means we haven't selected stars yet.

* `stars` (list of list of list)
Star coords.  First index is frame number.  Second index is star number. 2-element list is x and y positions.

* `img` (numpy array)
Processed image data.

* `displayimg` (numpy array)
Doctored a bit to look nice in the display (outliers removed).

* `times` (list)
Time elapsed (num frames * exp time)

* `pixdist` (int)
Search radius (box for now). default 10 super-pixels

* `backmed` (list)
Median background counts per frame.

* `backvar` (list)
Background variance per frame.

* `binning` (int)
Current binning.  Guessed from image dimensions.


