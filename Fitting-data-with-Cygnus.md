By default Cygnus fits experimental data by minimizing a χ² statistic:

![f1]

using the Combined Minuit2 algorithm. Other algorithms can be used from other libraries:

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

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=$$\chi^2=\sum_{n=1}^{nData}\left(\frac{Expt.-Calc.}{Uncertainty}\right)^2$$,
