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

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=\chi^2=\sum_{n=1}^{nData}\left(\frac{Expt.-Calc.}{Uncertainty}\right)^2,
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=Ln(L)=0.5\frac{\left(\hat{x}-x\right)^2}{V%2BV'\cdot\left(x-\hat{x}\right)},