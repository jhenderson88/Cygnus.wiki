By default Cygnus fits experimental data by minimizing a χ² statistic:

![f1]

using the "Combined" Minuit2 algorithm. Other algorithms can be used from other libraries:

| MINIMIZER: |	ALGORITHM:      |
|------------|------------------|
|Minuit2     |	Migrad          |
|	     |	Simplex         |
|	     |	Combined        |
|	     |	Scan            |
|	     |	Fumili2         |
|Genetic     |                  -	
|GSLMultiMin |	ConjugateFR     |
|	     |	ConjugatePR     |
|            |	BFGS            |
|            |	BFGS2           |
|            |	SteepestDescent |
|GSLMultiFit |                  |
|GSLSimAn    |	                |

Cygnus allows for asymmetric uncertainties to be provided by the user. When using the χ² minimization, a simple assumption is used, with the "upper" uncertainty used above the given central value and the "lower" uncertainty used below. Note that this assumption results in a discontinuity about the central value. If the asymmetry is small, this is not expected to cause problems. When asymmetries become large however, this discontinuity has the potential to hurt, for example, steepest descent algorithms.

The user can also choose to use a log-likelihood statistic. Based on Barlow (https://arxiv.org/abs/physics/0406120, Form 6) the -Ln(L) is defined as:

![f2]

where

![f3]

and

![f4]

Note that this relation is (per Barlow) entirely empirical.

The user can define their own minimization function based on the CoulExMinFCN class, with the operator::() function returning the value to be minimized (χ² or -Ln(L) typically). In the event that a log-likelihood minimization is to be performed, the minimizer (in the CoulExFitter class) must have the error definition redefined:

`min->SetErrorDef(0.5)`

which tells the minimizer the variation to be used to determine uncertainties.

Note that, in the case of symmetric uncertainties, both minimization statistics are identical.

## User-defined fitting methods

Cygnus allows for the simple creation of user-defined fitters. An example is in the MCMCWalker class, which inherits from the standard CoulExFitter class and implements a Metropolis-Hastings Markov-chain Monte-Carlo method to sample from the probability distribution.

## Plotting results

As shown in the Example_Se76_Pb208 example (as of 19/07/19), after performing the fit it is straightforward to repeat the integration procedure in order to extract the final fitted yields for comparison with the experimental data. A simple Python script is also included (PlotFit.py) which overlays the fitted and experimental yields as shown below:

![](https://github.com/jhenderson88/Cygnus/blob/master/Images/FitResults.png)

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=\chi^2=\sum_{n=1}^{nData}\left(\frac{Expt.-Calc.}{Uncertainty}\right)^2,
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=-Ln(L)=0.5\frac{(\hat{x}-x)^2}{(V%2BV'\cdot(x-\hat{x}))},
[f3]: http://chart.apis.google.com/chart?cht=tx&chl=V=\sigma_-\sigma_%2B
[f4]: http://chart.apis.google.com/chart?cht=tx&chl=V'=\sigma_%2B-\sigma_-.