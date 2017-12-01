Methods of correlation analysis have proven to be very appropriate in many cases while studying the behavior of physical systems. They are especially useful in situations if we need to investigate dependencies between two or more datasets. At the same time, these methods can also serve to search for periodicities in time series.

In the actual version of the CorrLAB, we have implemented three different algorithms of correlation analysis - classical, discrete and self-correlation method.

Classical correlation analysis is based on the Pearson correlation coefficient:
![](http://mathurl.com/ycoxowjo.png)

where x<sub>t</sub> and y<sub>t</sub> are observations of the first and second examined variable, and xbar and ybar are average values of these variables, respectively. The correlation coefficient takes values from -1 (negative correlation or anti-correlation) to 1 (positive correlation). 

The disadvantage of classical correlation analysis is the demand for data to be equidistantly distributed in the time domain. In real astrophysical applications, this requirement is not always met, so a data interpolation must be incorporated in an implementation of this method. On the other side, the interpolation can inappropriately affect data sets by increasing of a weight of some observations or changing the overall character of data. Therefore, the results of such analysis may be unreliable