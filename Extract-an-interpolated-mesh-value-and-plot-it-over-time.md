This page describes how to extract a value located in `(x, y, z)` in a mesh (The value will be interpolated). In a second step, we show how to plot this value over time.

The steps are the following:
* Load the dataset with embedded time data
* Apply a "Probe Location" filter
* Enter the `(x, y, z)`coordinates in the filter and apply it
* A spreadsheet should appear in the interface of ParaView, with the current values of the considered points
* Select the line corresponding to the considered point in the spreadsheet
* Add a "Plot Selection Over Time" filter and apply it
* According to the number of timesteps contained in your dataset, you might have to wait a bit for the values to display in an output graph