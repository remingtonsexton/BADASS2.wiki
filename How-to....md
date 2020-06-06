## How to add an emission line to BADASS

If one wishes to add (or remove) an emission line for BADASS to fit, one must modify the source code (`.py` file) in two places:
1. `initialize_mcmc()` - to define the parameters to be fit, for example, amplitude, width, velocity offset, etc.

asdasda 


2. `fit_model()` - add the component to the model; this is where we specify if component parameters are tied to other components, are constant, etc.