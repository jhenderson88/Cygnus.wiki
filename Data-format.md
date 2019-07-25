Cygnus ignores any line containing an exclamation mark (!)

## Nucleus file (an example is included):

1st line: A, Z, NStates, MaxLambda

* A and Z are mass number and proton number of the nucleus
* NStates is the number of states in the nucleus
* MaxLambda is the maximum lambda (1-6 = E1-E6, 7 = M1) recommended to leave MaxLambda = 7

Lines 2 -> 2 + NStates: Index, E, J, P

* Index is the state index, ordered by energy (0 = ground state)
* E is the energy, in units of MeV
* J and P are the spin and parity of the state

Lines 2 + NStates -> End: Index_I, Index_F, ME, Lambda

* Index_I is the initial state (by convention, lower energy)
* Index_F is the final state (higher energy)
* ME is the matrix element in eb units (note: Not efm)
* Lambda is the multipolarity of the transition (same convention as previously stated)

## Data file (an example is included):

For every experiment:

Line 1: EXPT, Index, Energy, Theta_min, Theta_max

EXPT (text: "EXPT")
* Index is the experiment number
* Energy is the beam energy - not presently used
* Theta_min is the minimum theta - not presently used
* Theta_max is the maximum theta - not presently used
* Line 2 -> 2+nData: Index_I, Index_F, Yield, Uncertainty

Index_I is initial state. Note that now, the initial state is the higher energy state.

Index_F is the final state. Note that now, the final state is the lower energy state.

Yield is the experimental counts.

Uncertainty is the uncertainty on the experimental data.