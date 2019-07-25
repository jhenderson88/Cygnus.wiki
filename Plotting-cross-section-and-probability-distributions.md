Cygnus allows for the easy plotting of excitation cross sections and probabilities vs angle (lab or center of mass) using the static functions PlotProbability() and PlotCrossSection() defined in the MiscFunctions class.

Simply call:

`MiscFunctions::PlotCrossSection(PointCoulEx* point,double thetamin, double thetamax, int steps, int state, bool cm = true, int npart = 2)`

To return a pointer to a TGraph object, which can be drawn as usual. The same arguments are used for PlotProbability().

Arguments:
point - pointer to a PointCoulEx object, which is defined in the usual way
thetamin - the first theta value in the distribution
thetamax - the last theta value in the distribution
steps - the number of intermediate points to be plotted between thetamin and thetamax
state - defines the state for which the cross section/probability is to be plotted (standard convention, state 0 == ground state)
cm - defines where the angles passed are for the center-of-mass frame (default) or lab frame (set cm to false)
npart - defines whether the scattered beam like (default) or target like (set npart to 3) angles are being used - only really relevant for lab angles

Example outputs are shown below:

![Cross section distribution](https://github.com/jhenderson88/Cygnus/blob/master/Images/cs.png)

![Probability distribution](https://github.com/jhenderson88/Cygnus/blob/master/Images/prob.png)

With Experiments (and ExperimentRange[s]) defined, it is also straightforward to save cross section distributions used in the integration process using the Experiments::WriteIntegralFits() function. This will save the meshpoint distributions, the interpolated distributions and the Rutherford cross section distributions for inspection. The cross section distributions are saved in a ROOT TGraph2D format in a .root file. An example interpolated distribution is shown below:

![](https://github.com/jhenderson88/Cygnus/blob/master/Images/cross_section_dist.png)