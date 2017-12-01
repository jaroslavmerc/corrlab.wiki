Methods of correlation analysis have proven to be very appropriate in many cases while studying the behavior of physical systems. They are especially useful in situations if we need to investigate dependencies between two or more datasets. At the same time, these methods can also serve to search for periodicities in time series.

In the actual version of the CorrLAB, we have implemented three different algorithms of correlation analysis - classical, discrete and self-correlation method.

Classical correlation analysis is based on the Pearson correlation coefficient:
![](http://mathurl.com/ycoxowjo.png)

where x<sub>t</sub> and y<sub>t</sub> are observations of the first and second examined variable, and $\bar{x}$ and $\bar{y}$ are average values of these variables, respectively. The correlation coefficient takes values from -1 (negative correlation or anti-correlation) to 1 (positive correlation). 