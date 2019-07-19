A simple Markov-Chain Monte Carlo fitting class (MCMCWalker) is included, along with an example (Example_Se76_Pb208_MCMC).

Using the Metropolis-Hastings algorithm, the MCMC samples the entire probability distribution of the fitting parameters (matrix elements and scaling factors) based on the provided data.

![](https://github.com/jhenderson88/Cygnus/blob/master/Images/se76_MCMC_evolution.png)

The Markov-Chain proceeds for a user-defined number of iterations, eventually converging on a solution, as shown above. Note that the kernel size (defining the step-by-step transformation) is closely related to the speed of convergence.

The full sampling of the probability distribution allows for correlations to be easily visualized, with a simple Python script (Plot2D.py) included with the example. An example correlation is shown below.

![](https://github.com/jhenderson88/Cygnus/blob/master/Images/se76_correlation.png)

A full correlation plot can also be constructed in a similar manner, showing correlations between all matrix elements and scaling parameters:

![](https://github.com/jhenderson88/Cygnus/blob/master/Images/correlations.png)

A detailed description of the Metropolis-Hastings algorithm can be found on Wikipedia (https://en.wikipedia.org/wiki/Metropolis%E2%80%93Hastings_algorithm) and elsewhere online (e.g. https://stephens999.github.io/fiveMinuteStats/MH_intro.html).

The basic concept is to perform a random walk through parameter space, sampling probabilities (likelihood) at each new point and accepting or rejecting the new point accordingly. The new (proposed) point (x) is determined by a transition kernel, Q(y|x). In MCMCWalker, this kernel is simply defined as a normal distribution about the current point (x) in parameter space.

The new point is then assessed against a quantity, _A_:

![f1]

_A_ is then compared to a random number, _R_, between 0 and 1. If _A_ > _R_, the new point is accepted. If not, the new point is rejected and a new point is selected from the transition kernel based on the previous point. The chain therefore takes a random walk through the parameter space, with a preference towards locations in the space that have a higher likelihood and, given sufficient transitions, reaches the most likely parameter combination.

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=A=\text{min}\left(1,\frac{\pi(y)}{\pi(x)}\right).
