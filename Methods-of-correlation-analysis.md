Methods of correlation analysis have proven to be very appropriate in many cases while studying the behavior of physical systems. They are especially useful in situations if we need to investigate dependencies between two or more datasets. At the same time, these methods can also serve to search for periodicities in time series.

In the actual version of the CorrLAB, we have implemented three different algorithms of correlation analysis - classical, discrete and self-correlation method.

## Classical correlation analysis

Classical correlation analysis is based on the Pearson correlation coefficient (Wall 1996; Wall & Jenkins 2012):
![](http://mathurl.com/ycoxowjo.png)

where x<sub>t</sub> and y<sub>t</sub> are observations of the first and second examined variable, and xbar and ybar are average values of these variables, respectively. The correlation coefficient takes values from -1 (negative correlation or anti-correlation) to 1 (positive correlation). 

This method has been often used for astrophysical research (e.g. Burki et al. 1978; Scargle 1989; Percy et al. 2001; Jeřabková et al. 2016; Pugh et al. 2016). In many cases, the time dependence of different astrophysical quantities was studied.

The disadvantage of classical correlation analysis is the demand for data to be equidistantly distributed in the time domain. In real astrophysical applications, this requirement is not always met, so a data interpolation must be incorporated in an implementation of this method. On the other side, the interpolation can inappropriately affect datasets by increasing of a weight of some observations or changing the overall character of data. Therefore, the results of such analysis may be unreliable (Edelson & Krolik 1988).

## Discrete correlation analysis

Edelson & Krolik (1988) suggested the method of discrete correlation analysis that does not require observations to be evenly distributed. The limitation of this method is the requirement of a higher number of data points to obtain meaningful results. At the same time, if we want to detect periodicities using this method, the observation set must contain enough data with time spans of less than or equal to the expected period.
 
For every pair of observations x<sub>i</sub>, y<sub>j</sub>, the correlation coefficient is calculated:

![](http://mathurl.com/y8q3v2t4.png)

Every coefficient is related to the time difference: 

![](http://mathurl.com/y8bx8joy.png)

## Self-correlation analysis

The third algorithm implemented in the CorrLAB is the self-correlation method which Percy & Sen (1991) proposed in order to find characteristic scales (not necessarily strict periodicities) in observations. In a lot of cases, the results of this method can be easily interpreted. For every pair of observations x<sub>i</sub>, x<sub>j</sub> the difference of measured values and the time difference is calculated:

![](http://mathurl.com/y76h9bxl.png)

![](http://mathurl.com/y8bx8joy.png)

If the observations are periodic with a period P, the resulting function manifests minima in time values corresponding to P and its harmonics. The position of every minimum can be used for the period determination. In the case of multi-periodic variations, however, it is not possible to separate the amplitudes corresponding to the individual periods (Percy et al. 1993). 

If the observations are strictly periodic and the measurements were not burdened by errors, the resulting function would have a minimum with a zero value. For real data, the value at the minimum is given by observational errors and by the degree of irregularity if any. Irregularities or a presence of multiple periods also affect detection of higher order minima (Percy et al. 2001). This method has been widely used for analysis of light curves of different kinds of objects e.g. Percy et al. 2002, 2004, 2006, 2008, 2010; Adelman & Yuce 2007; Zhou & Jiang 2011).

## References
* Adelman, S. J., & Yuce, K. 2007, Baltic Astronomy, 16, 311
* Burki, G., Maeder, A., & Rufener, F. 1978, A&A, 65, 363
* Edelson, R. A., & Krolik, J. H. 1988, ApJ, 333, 646
* Jeřabková, T., Korčáková, D., Miroshnichenko, A., et al. 2016, A&A, 586, A116
* Percy, J. R., & Sen, L. 1991, Information Bulletin on Variable Stars, 3670, 1
* Percy, J. R., Ralli, J. A., & Sen, L. V. 1993, PASP, 105, 287
* Percy, J. R., Wilson, J. B., & Henry, G. W. 2001, PASP, 113, 983
* Percy, J. R., Hussain, A., Gomez-Forrellad, J. M., & Garcia-Melendo, E. 2001, Information Bulletin on Variable Stars, 5163, 1
* Percy, J. R., Hosick, J., Kincaide, H., & Pang, C. 2002, PASP, 114, 551
* Percy, J. R., Harlow, C. D. W., & Wu, A. P. S. 2004, PASP, 116, 178
* Percy, J. R., Molak, A., Lund, H., et al. 2006, PASP, 118, 805
* Percy, J. R., Mashintsova, M., Nasui, C. O., et al. 2008, PASP, 120, 523
* Percy, J. R., Grynko, S., Seneviratne, R.,& Herbst, W. 2010, PASP, 122, 753
* Pugh, C. E., Armstrong, D. J., Nakariakov, V. M., & Broomhall, A.-M.2016, MNRAS, 459, 3659
* Scargle, J. D. 1989, ApJ, 343, 874
* Wall, J. V. 1996, QJRAS, 37, 519
* Wall, J. V., & Jenkins, C. R. 2012, Practical Statistics for Astronomers, by J. V. Wall, C. R. Jenkins, Cambridge, UK: Cambridge University Press, 2012
* Zhou, A.-Y., & Jiang, S.-Y. 2011, AJ,142, 100