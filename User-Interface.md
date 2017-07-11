The user interface of CorrLAB is divided into four basic parts:
* panel of settings (_"Analysis Settings"_)
* panel of analyzed files (_"Dataset"_ or _"Dataset 1, Dataset 2"_)
* panel of results (_"Results"_)
* control panel
## A) Panel of settings
As far as parameters of analysis are concerned, the panel of settings is the most important part of the system. Using this panel, the user chooses the type and method of analysis, as well as other settings depending on the method selected. A more detailed description of each setting is given below:

* **selection of the analysis type** (_Analysis Type_) - allows the user to select a correlation or periodic analysis; based on the selected option, other panels are shown
* **selection of method of analysis** (_Correlation Method_) - allows the user to select the method of analysis (for the correlation analysis only classic correlation analysis is available, other methods are planned to be added); based on the option selected, additional parameters are needed
* **setting a maximum search period or time shift (_Maximum Period Value_ or _Maximum Shift Value_, depending on the type of analysis the user choose) - allows the user to set a maximum time shift or period; if a number is set larger than file length, the program will automatically change this setting to the maximum value given by the length of the file and highlight this change in red
* **interpolation settings** (_Interpolation_) - allows the user to change the interpolation settings if the classic correlation method is selected
  - resolution setting (_Interpolation: Resolution_) - changes the interpolation step to the selected value
  - setting the interpolation method (_Interpolation: Method_) - switches between implemented interpolation methods
* **binning settings** - in the case of discrete and self-correlation analysis, the results are binned and the process settings can be edited in this section
  - _Binning Settings: Bin Size_ - change the size of the bin interval to the selected value
  - _Binning Settings: Median Box_ - changes the size of the gap in which the median is calculated 

_Note: Since the results of the discrete and self-correlation analysis may sometimes be due to its nature "unreadable", the program implements a function that smooths the correlogram. Smoothing can be affected by the size of interval at which the value is calculated and the correlation coefficient at that point is replaced by the median value at that interval._

## B) Panel of analyzed files
Once the basic parameters of analysis are set, the data can be uploaded to the program. In this panel, it's possible to adjust the analyzed range before the analysis. In the case of period analysis, only the window for uploading one analyzed file is displayed; in the case of correlation analysis, two windows are displayed to allow the user to conveniently upload and display both analyzed files. The individual parts of the dataset are described below:
* _Load_ - allows the user to look for the data file in the computer and upload it to the program; the uploaded files name will be displayed after the upload, and the data will appear in the graph
* _Reversed Y-Axis_ - changes Y-axis direction; this function is useful, for example, in the case of photometric data whose decrease in value means an increase in brightness; this setting will also be reflected in the graph in the results panel
* _Crop Options_ - allows the user to select only a part of the uploaded data
  - set the minimum of the X-axis (_Crop Options: Min_)
  - set the maximum of the X-axis (_Crop Options: Max_)
  - _Crop Options: Crop_ - applies the data selection as set above (_Note: If the user wants to return to the original file, it can be uploaded again or the user can set the boundaries to (-Inf, Inf) and run a selection._)
* (only in the case of correlation analysis) - **the ability to set the same boundaries for both data files** (_Same Limits_) - allows the user to use the selection boundaries for the second data file based on the boundaries of the first file, if this option is selected, it is not possible to change the boundaries of the second file, but after changing the first file interval, it is necessary to manually run the second selection in order to apply selection boundaries
* **data file name** - displays the name of the uploaded file; if the file has been edited, the program indicates that by prefix _cropped__
* **uploaded data graph** - displays the uploaded data as a graph; updates automatically after uploading or editing data

_Note: The data file has the form of a matrix in which the first column contains the time (JD) and the second measured value. As a decimal point separator, a dot must be used._

## C) Panel of results
The panel of results varies considerably depending on the type of analysis the user choose, so we discuss separately the correlation analysis results panel and the periodic analysis results panel. Results will only be displayed when the analysis is complete, which the user starts by pressing the _Perform Analysis_ button on the control panel.

### C1) Correlation Analysis
If the user performed a correlation analysis, the panel of results contains the following parts:
* _Zero-lag Coefficient_ - displays the value of the correlation coefficient if the data files are not offset (if files are not overlapping in time, no value is shown
* _Maximal Positive Correlation_ _(Shift, Coef.)_ - displays the largest positive correlation coefficient in the boundaries (depends on the maximum time shift)
* _Maximal Negative Correlation_ _(Shift, Coef.)_ - displays the largest negative correlation coefficient in the boundaries (depends on the maximum time shift)
* _Corelogram_ - displays the correlogram, the vertical line shows found (and selected) maximum (red) or the minimum (blue) or the custom shift (green)
* _Show Peaks_ and _Show Minima_ - allows the user to show or hide numbering of maxima and minima in the correlogram
  - the possibility to limit the number of displayed labels of maxima and minima (_limit to ..._) - if a large number of maxima or minima is found, the user can limit the number of displayed labels; this option only affects the display if the maxima and minima labels are displayed
* _Positive Correlation Peaks_ - displays all the maximums of correlation coefficient and corresponding shifts found, the table is interactive, after selecting a shift, its position will be displayed in the correlogram (vertical red line), and based on this shift, the graph will be updated
* _Negative Correlation Minima_ - displays all the minima found and the associated shifts, the table is interactive, after selecting a shift, its position will be displayed in a correlogram (vertical blue line), and based on this shift, the graph will be updated
*_Custom Shift_ - allows the user to choose own shift and analyze its properties, the correlation coefficient is displayed for this shift after the confirmation, its position is displayed in a correlogram (vertical green line) and based on this shift, the graph is also updated
* _Shifted Datasets_ - graph of both data files in one chart when some time shift is selected (can be selected from tables or by adjusting the custom shift); in this graph, it is possible to investigate the impact of the individual structures in data on the correlation coefficient

### C2) Period Analysis
If the user performed a period analysis, the panel of results contains the following parts:
* _Length of Dataset_ - displays the length of the uploaded (or modified) file; it is not possible to set a maximum period value greater than this value (in such case the value will automatically be changed to the maximum possible)
* _Most Prominent Period (Shift, Coef.)_ - displays the period with the maximum correlation coefficient
* _Corelogram_ - displays the correlogram, the vertical red line shows the selected period or the specified period (green line), and depending on the setting the labels for the periods can be shown
* _Show Peaks_ - allows the user to show or hide the labels of the periods in the correlogram
  - the possibility of limiting the number of displayed labels (_limit to ..._) - allows the user to limit the number of displayed labels; this option only affects the display if the labels are displayed
* _Table of Periods_ - displays all the periods found (maximums in the correlogram); the table is interactive after the period is selected, its position is displayed in the correlogram (vertical red line) and based on this period, both the phase diagram and graph are updated
* _Own Period_ - allows the user to choose own period value and examine its potential presence in the data, the corresponding correlation coefficient is displayed after its confirmation, its position is displayed in the correlation diagram (vertical green line) and the phase diagram and graph are also updated based on this period
* _Phase Diagram_ - displays the phase diagram of the uploaded data for the selected period (selectable from the table or own period need to be set); in this graph, it is possible to examine whether the periods found are not multiples of others etc.
* _Shifted Datasets_ - plots the data file and its copy shifted over the selected period into a single graph (can be selected from the table or by setting the custom period value), in this graph, it is possible to investigate the impact of the individual structures in data on the correlation coefficient

## D) Control panel

The control panel is used to start the analysis, save results and images, and restart the program. It also contains a window in which the user is informed about the steps taken and the course of the program. A more detailed description of the features of the parts is given below:
* program indicator (_Status_) - green if the program is doing something, orange, if the program waits for user input (for example, when uploading data) and red in case of any failure
* _events window_ - contains a record of the steps taken and the progress of the program
* _Perform Analysis_ - starts the analysis after setting all the necessary parameters and uploading the data files (if the necessary parameters are not set or the data is not uploaded, the button can not be activated); if _automatically_ is selected, the program automatically reanalyze the data if the input parameters (for example, interpolation resolution or maximum search period or shift) change
* _Save Result_ - saves the analysis results (correlogram, list of maximums and minima) in the ASCII format
* _Save Figures_ - saves results as image (this function will be added in the next version of the program)
* _Restart_ - deletes all settings, uploaded data and results and restarts the program