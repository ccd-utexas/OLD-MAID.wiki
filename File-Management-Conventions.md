In order for the program to be able to locate the correct calibration data for reducing the science frames, strict adherence to the following file management conventions is strongly encouraged:

All observations for a given night are stored in a single folder (convention is to call it YYYYMMDD).

That folder contains the following subfolders:
* bias
* dark
* dome_flat
* targetname1
* targetname2

Each folder contains the corresponding SPE data files.

When you open a .spe data file with ProEMOnline, it expects to be able to find the files arranged in this manner (e.g., it will look for darks as ../dark/*.spe).

If the program *thinks* it has located the correct files to reduce the current dataset, it will proceed under that assumption.  It is the responsibility of the observer to verify the selection.  The observer can manually override the calibration frames being used at any time.

Since information about the filter being used is not recorded to the SPE files in a uniform way (usually it's indicated in the filename somehow), if multiple flat runs are present, the observer will have to select the correct one.

If sufficient calibration files are not available, the program can be instructed to proceed on the unreduced frames.  If the calibration frames used are not ideal (e.g., from a previous night), the user can flag that the online reduction is not optimal for the archive.

## Big Warnings:

Currently, the way the program searches for data is very simple, with some major weaknesses.  The reductions will only work if you follow the file management conventions above, **and** all binning, gain, etc. is uniform through the night and all there is only one set of flats taken through the same filter as the science frames.