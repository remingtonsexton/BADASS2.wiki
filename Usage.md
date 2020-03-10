# Usage

## Fitting Options
 
![](https://github.com/remingtonsexton/BADASS2/blob/master/images/BADASS_usage_1.png)

**fit_reg**: *tuple/list of length (2,)*; *Default: (4400,5800) # Hb/[OIII]/Mg1b/FeII region* ; the minimum and maximum desired fitting wavelength in angstroms, for example (4400,7000).  This is passed to the `determine_fit_reg()` function to check if this region is valid and and which emission lines to fit.

**good_thresh**: *float [0.0,1.0]*; *Default: 0.0*; the cutoff for minimum fraction of "good" pixels (determined by SDSS) within the fitting range to allow for fitting of a given spectrum.  If the spectrum has fewer good pixels than this value, BADASS skips over it and moves onto the next spectrum.

**test_outflows**: *bool*; *Default: True*; if *False*, BADASS does not test for outflows and instead does whatever you tell it to. if *True*, BADASS performs maximum likelihood fitting of outflows, using monte carlo bootstrap fitting to determine uncertainties, and uses the BADASS prescription for determining the presence of outflows.  If all of the BADASS outflow criteria are satisfied, the final model includes outflow components.  The BADASS outflow criteria to justify the inclusion of outflow components are the following:

1. <img src="https://render.githubusercontent.com/render/math?math=(%5Crm%7BFWHM%7D_%7B%5Crm%7B%5BOIII%5D%2Ccore%7D%7D%2B%5Cdelta%20%5Crm%7BFWHM%7D_%7B%5Crm%7B%5BOIII%5D%2Ccore%7D%7D)%20%3C%20(%5Crm%7BFWHM%7D_%7B%5Crm%7B%5BOIII%5D%2Coutflow%7D%7D-%5Cdelta%20%5Crm%7BFWHM%7D_%7B%5Crm%7B%5BOIII%5D%2Coutflow%7D%7D)">
2. <img src="https://render.githubusercontent.com/render/math?math=(v_%7B%5Crm%7B%5BOIII%5D%2Ccore%7D%7D-%5Cdelta%20v_%7B%5Crm%7B%5BOIII%5D%2Ccore%7D%7D)%20%3E%20(v_%7B%5Crm%7B%5BOIII%5D%2Coutflow%7D%7D%2B%5Cdelta%20v_%7B%5Crm%7B%5BOIII%5D%2Coutflow%7D%7D)">
3. <img src="https://render.githubusercontent.com/render/math?math=(A_%7B%5Crm%7B%5BOIII%5D%2Ccore%7D%7D-%5Cdelta%20A_%7B%5Crm%7B%5BOIII%5D%2Ccore%7D%7D)%20%3E%203%5Csigma_%7B%5Crm%7Bnoise%7D%7D"> 

**mcbs_niter**: *int*; *Default: 10*; the number of monte carlo bootstrap simulations for outflow testing.  If set to 0, outflows will not be tested for.

# Autocorrelation/Convergence Options

![](https://github.com/remingtonsexton/BADASS2/blob/master/images/BADASS_usage_2.png)

**auto_stop**:

****:

****:

****:

****:

****:

****:

****:


## Model Options

![](https://github.com/remingtonsexton/BADASS2/blob/master/images/BADASS_usage_3.png)

## The Main Function

![](https://github.com/remingtonsexton/BADASS2/blob/master/images/BADASS_usage_4.png)