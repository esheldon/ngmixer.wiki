# Multi-object Fitting with `ngmixer`
The multi-object fitting (MOF) routines in `ngmixer` use an iterative method to simultaneously fit light profiles to all objects in a given MEDS file. Roughly, the MOF routines have two main steps. 

1. All of the objects in a given MEDS file are decomposed into groups called FoFs (friends-of-friends). The idea is that any object within a FoF is possibly impacted (i.e., the light profiles overlap) by another object in the FoF but no objects outside the FoF. Currently, the FoFs are built by computing the overlap of the stamps used to make the MEDS file with a buffer. This procedure assumes that the stamps in the MEDS files are sized such that they contain the vast majority of the light associated with the object.

2. Every object in each FoF is fit with an iterative method. A fiducial fit is performed for each object, fitting the objects in the largest stamps first. Then an object is selected at random, all of the other objects that impact this object are subtracted from the stamps using their  model fits (These are the neighbors of this object.), and the object is refit. This procedure is repeated until convergence. The parameters from each fit of each object are used right away to render the neighbors of the next object. (This procedure is similar to over-relaxation used in relaxation techniques for Poisson solvers.) It is not clear this trick improves the code convergence a ton. 

The convergence criterion are a compromise between practical limits on the runtime of the code and perfect convergence. Motivated largely by experience, the number of iterations in step 2 above is limited to 15, no FoF can converge before 10 iterations, and a FoF is declared converged if the maximum difference between the parameters between two iterations is at most half the reported error bar on the parameter. In practice, many FoFs converge to better than ~0.1 the reported error bar by 10 iterations. FoFs with very high signal-to-noise objects (where the simple models from `ngmix` don't match the data well), or FoFs with bright stars where the PSF models tend to not be correct, tend to converge the worst. Early tests in simulations showed that this scheme worked well enough while not wasting too much CPU time.

## Running the MOF
This section contains practical advice on running the MOF. The instructions are specific to SLAC, but the steps can be generalized. 

### Setup the Code
Find a location that has enough disk space to store the data. You will need ~1 GB per coadd tile. In this location, my recommendation is to make a virtual environment. In it, install both `ngmix` and `ngmixer`. By doing this, you have an exact copy of the main codes used for the run. 

### Setup the Parameter Files
A MOF run requires two parameter files plus a list of tiles to be run. 

