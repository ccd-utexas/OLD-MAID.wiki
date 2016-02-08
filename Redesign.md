I flailed around there for a while and managed to hack something together that works alright.  But the program certainly stands to be improved, so I've decided to completely redesign the structure of it to make future improvements easier to implement.  Here's how I intend the program to be structured in the future:

 * The OLDMAID object inherits from QtGui.QMainWindow and is the main part of the program.  It sets up the menubar functionality, holds all values of interest, and farms the hard work out to some QThreads that it owns.  The OLDMAID object has a pyqtgraph.dockarea.DockArea object set as it central widget and that dockarea has a number of widgets added to it.

Each widget added to the dockarea is subclassed from some sort of Qt object to have the desired behavior.  OLDMAID includes the following widgets (each stored in its own file and imported to OLDMAID.py):

 - ProcessLog: subclasses QtGui.QTextEdit and records messages about completed processes for the user. Messages are added through the log() function.

 - ImageDisplay: subclasses pyqtgraph.ImageView and displays a single reduced frame and the size/locations of measured apertures.  This is one of the more complex widgets.  It is able to independently reduce and display frames directly from the SPE file as requested.  It also identifies star locations on click and communicates them to the main program.

 - DividedLC: subclasses pyqtgraph.PlotWidget.  It divides the target flux measurements with a given aperture by the fluxes of given comparison stars and displays them.  "Bad" points can be selected to be thrown out.

 - SmoothedLC: subclasses pyqtgraph.PlotWidget and displays a smoothed version of the light curve.  This class handle all the definitions of a smoothing kernel.

 - RawCounts: subclasses pyqtgraph.PlotWidget and displays the raw counts measured for the target and all comparison stars.

 - SkyBrightness: ...displays the median background counts in each frame.

 - Seeing: ...displays the measured FWHM for each star in each frame.

 - FTPlot: ...calculates and displays the Fourier Transform of the light curve.

 - ObservingLog: provides a place for the observer to make notes about their observations.


OLD MAID also stores its data in the following custom objects:

 - Calibration: Calculates and holds the master dark, flat frames.

 - PhotResults: Holds all the raw photometry results.

The hard work is completed in a custom QThread:

 - PhotMachine: Reduces and performs aperture photometry on all new frames.  QSignals results.