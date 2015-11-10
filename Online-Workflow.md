Defining the big picture now to make it easier to implement later:

During a night of observing, how should the program behave? (needed functionality in bold)

* Start program
* Open SPE file for first target
    * **Redefine base directory used to look for other files.**
* Open calibration SPE files
    * **Save each master calibration frame as fits file for faster use later.**
* Select stars and run photometry
* **Write out files when a header is detected**
    * **Write out: phot_coords, timestamps, observing log, process log, reduced fits frames, plots, screenshot, .wq light curve file.**
* **Ask whether it's the end of the night:**
    * **If not the end of the night, give program fresh start for next run.**
    * **If it is the end of the night, do the end of the night stuff:**
        * **Send email summary.  Back everything up to Lonestar.  Etc.**


