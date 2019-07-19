A simple Markov-Chain Monte Carlo fitting class (MCMCWalker) is included, along with an example (Example_Se76_Pb208_MCMC).

Using the Metropolis-Hastings algorithm, the MCMC samples the entire probability distribution of the fitting parameters (matrix elements and scaling factors) based on the provided data.

![](https://github.com/jhenderson88/Cygnus/blob/master/Images/se76_MCMC_evolution.png)

The Markov-Chain proceeds for a user-defined number of iterations, eventually converging on a solution, as shown above. Note that the kernel size (defining the step-by-step transformation) is closely related to the speed of convergence.

The full sampling of the probability distribution allows for correlations to be easily visualized, with a simple Python script (Plot2D.py) included with the example. An example correlation is shown below.

![](https://github.com/jhenderson88/Cygnus/blob/master/Images/se76_correlation.png)

A full correlation plot can also be constructed in a similar manner, showing correlations between all matrix elements and scaling parameters:

![](https://github.com/jhenderson88/Cygnus/blob/master/Images/correlations.png)
