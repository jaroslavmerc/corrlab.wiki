Methods of correlation analysis have proven to be very appropriate in many cases while studying the behavior of physical systems. They are especially useful in situations if we need to investigate dependencies between two or more datasets. At the same time, these methods can also serve to search for periodicities in time series.

In the actual version of the CorrLAB, we have implemented three different algorithms of correlation analysis - classical, discrete and self-correlation method.

## Classical correlation analysis

Classical correlation method is based on cross-correlation function of two data sets x<sub>i</sub> and y<sub>i</sub> sampled at discrete intervals (often times) t<sub>i</sub> (i=1,...,N) with equal sampling Δt = t<sub>i+1</sub>-t<sub>i</sub> (Wall 1996; Wall & Jenkins 2012):

![](http://mathurl.com/ya7rfn8p.png)

where xbar and ybar are average values of x<sub>i</sub> and y<sub>i</sub>, respectively and τ<sub>k</sub> = kΔt, k=0,...,N-1. The correlation coefficient takes values from -1 (negative correlation or anti-correlation) to 1 (positive correlation). 

This method has been often used for astrophysical research (e.g. Burki et al. 1978; Scargle 1989; Percy et al. 2001; Jeřabková et al. 2016; Pugh et al. 2016). In many cases, the time dependence of different astrophysical quantities was studied.

The classical correlation analysis requires data to be equidistantly distributed in the time domain. In real astrophysical applications, this requirement is not always met, so a data interpolation must be incorporated in an implementation of this method. Therefore, this method can yield results even from a very limited number of data points. On the other side, this strength of the method is also one of the main disadvantages as the interpolation can inappropriately affect data sets by increasing of a weight of some observations or changing the overall character of data. Therefore, the results of such analysis may be unreliable or misleading if the interpolation between the observations is not a reasonable approximation of real behaviour (Edelson & Krolik 1988; White & Peterson 1994).

## Discrete correlation analysis

Edelson & Krolik (1988) suggested the method of discrete correlation analysis that does not require observations to be evenly distributed. For two discrete data sets of observations x<sub>i</sub> and y<sub>i</sub>, the set of unbinned discrete correlation coefficients is calculated:

![](http://mathurl.com/y924sefb.png)

where e<sub>x</sub> and e<sub>y</sub> are the measurment errors and σ<sub>x</sub> and σ<sub>y</sub> are standard deviations associated with the data sets x<sub>i</sub> and y<sub>i</sub>, respectively. Every coefficient is related to the time difference Δt<sub>ij</sub> = t<sub>j</sub> - t<sub>i</sub>$. Binning the result in time by averaging over the M pairs for which τ - Δτ/2 ≤ Δt<sub>ij</sub> < τ + Δτ/2  gives discrete correlation function:

![](http://mathurl.com/y9apq3es.png)

Note that discrete correlation function is not defined for a bin with no points. Therefore the disadvantage is that the correlation function is evaluated at a set of discrete sample points. Consequently, if we want to detect periodicities using this method, the observation set must contain enough data with time spans of less than or equal to the expected period.  Moreover, it is important to choose the right size of the bin to balance the accuracy of the mean defined by the previous equation and the resolution of the cross-correlation curve. The former requires larger bins, the latter smaller. It follows from the foregoing that the limitation of this method is the requirement of a higher number of data points to obtain meaningful results.

## Self-correlation analysis

The third algorithm implemented in the CorrLAB is the self-correlation method which Percy & Sen (1991) proposed in order to find characteristic scales (not necessarily strict periodicities) in observations. In a lot of cases, the results of this method can be easily interpreted. For every pair of observations x<sub>i</sub> and x<sub>j</sub>, the difference of measured values USCF<sub>ij</sub> = |x<sub>j</sub> - x<sub>i</sub>| and the time difference Δt<sub>ij</sub> = t<sub>j</sub> - t<sub>i</sub> is calculated.

We can obtain self-correlation function in similar way as in the case of the discrete correlation method by binning the obtained results:

![](http://mathurl.com/y7g4p8ad.png)

If the observations are periodic with a period P, the resulting function manifests minima in time values corresponding to P and its harmonics. The position of every minimum can be used for the period determination. We must note that this method has similar disadvantages as discrete correlation method. Moreover, in the case of multi-periodic variations, however, it is not possible to separate the amplitudes corresponding to the individual periods (Percy et al. 1993). 

If the observations are strictly periodic and the measurements were not burdened by errors, the resulting function would have a minimum with a zero value. For real data, the value at the minimum is given by observational errors and by the degree of irregularity if any. Irregularities or a presence of multiple periods also affect detection of higher order minima (Percy et al. 2001). This method has been widely used for analysis of light curves of different kinds of objects e.g. Percy et al. 2002, 2004, 2006, 2008, 2010; Adelman & Yuce 2007; Zhou & Jiang 2011). We use this method in the described version of CorrLAB software as a method of period analysis.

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
*White, R. J. & Peterson, B. M. 1994, PASP, 106, 879
* Zhou, A.-Y., & Jiang, S.-Y. 2011, AJ,142, 100