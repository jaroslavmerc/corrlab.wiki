The whole process of the period analysis is illustrated by the photometric measurements in the V filter of the pulse variable star Mira Cet. Used data come from the AAVSO database (The American Association of Variable Star Observers). These data cover very long periods of time, are observed by a large number of different observers and are publicly available on the AAVSO website (https://www.aavso.org/data-download).

## Parameters of the analysis and data upload

In the first step, we need to set the parameters of the analysis. We want to search for periodicity in data, so we are going to select the period analysis as the type of analysis.

In the case of period analysis, we have a choice of three options, for example, we begin with a classical correlation analysis.

Mira Ceti has, according to the literature, the pulsation period of about 333 days (Reid & Goldston 2002), so we can search for periods up to a maximum of 1,000 days. This is set in the window for the maximum period.

In classical correlation analysis, it is necessary to ensure the equidistance of the input data, so it is necessary to do interpolation. We can keep the resolution preset for 0.1 days (more precision is not required for such a long-period star), and as a method, we will leave the pchip method that appears to be the best according to our tests.

<img src="https://github.com/jaroslavmerc/corrlab/blob/master/Wiki/ukazka1.jpg" height="350" align="middle"/>

After setting the necessary parameters, we can load the data into the program. The dataset has to be in the form of a two-column matrix, the first column of which is the time (JD) and the second is measured magnitude (in our case in the V filter).

The direction of the Y-axis is left inverse, as is the default case in the program so that the increase in values ​represents an increase in the brightness of the system as it results from the magnitude definition.

As we can see in the figure below, some time intervals, especially from the beginning of the observation, are not covered by the data. For this reason, we not using the entire first part of the data will not affect the analysis results. The selected data (already selected using the Crop Options option) is already displayed, which we will further analyze.

<img src="https://github.com/jaroslavmerc/corrlab/blob/master/Wiki/ukazka2.jpg" height="240" align="middle"/>
<img src="https://github.com/jaroslavmerc/corrlab/blob/master/Wiki/ukazka3.jpg" height="240" align="middle"/>

## Results and their interpretation

We now have all parameters for analysis set and data prepared. We can run the analysis. The results panel is shown in the figure below.

<img src="https://github.com/jaroslavmerc/corrlab/blob/master/Wiki/ukazka4.jpg" height="350" align="middle"/>

Corresponding to the result of the analysis we found three different periods (P = 334.4, 665.2 and 994.6 days). We limited our search to the period below 1,000 days, so changing this setting will affect our results.

By closer analysis of the phase diagrams (in the figures below), we can find that the only real period found is P = 334.4 days and the remaining two are multiples of it.

<img src="https://github.com/jaroslavmerc/corrlab/blob/master/Wiki/ukazka8.jpg" height="180"/>
<img src="https://github.com/jaroslavmerc/corrlab/blob/master/Wiki/ukazka9.jpg" height="180"/>
<img src="https://github.com/jaroslavmerc/corrlab/blob/master/Wiki/ukazka10.jpg" height="180"/>

The results shown in the figure are obtained using a classic correlation analysis. Correlograms obtained by other methods available in CorrLAB are also shown in the figures below. The results of all three methods are very similar (period found P = 334.4 - 335.5 days).

<img src="https://github.com/jaroslavmerc/corrlab/blob/master/Wiki/ukazka5.jpg" height="175"/>
<img src="https://github.com/jaroslavmerc/corrlab/blob/master/Wiki/ukazka6.jpg" height="175"/>
<img src="https://github.com/jaroslavmerc/corrlab/blob/master/Wiki/ukazka7.jpg" height="175"/>

To obtain more accurate period, we can find the second, third, and several of the following maxima, and divide the values of these multiples by their order and finally average the results.

The results obtained with CorrLAB can be exported as ASCII tables and further analyzed as needed.

## References
* Reid, M. J., Goldston, J. E., 2002, ApJ, 568, 931