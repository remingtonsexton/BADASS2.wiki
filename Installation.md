# Installation

The easiest way to get started is to simply clone the repository. 

As of BADASS v7.6.0, the following packages are required (Python 2.7.17):
- `astropy 2.0.9`
- `astroquery 0.3.9`
- `corner 2.2.1`
- `emcee 2.2.1`
- `ipython 5.8.0`
- `jupyter-client 5.3.4`
- `matplotlib 2.2.3`
- `multiprocessing 0.70a1`
- `natsort 5.5.0`
- `numpy 1.16.6`
- `pandas 0.23.4`
- `psutil 5.6.7`
- `scipy 1.2.1`

**Note**: because Python 2 will no longer be supported past 2020, version 7.6.0 will be the last version of BADASS for Python 2 and will only receive minor updates for bug fixes.  

The code is run entirely through the Jupyter Notebook interface, and is set up to run on the included SDSS spectrum file in the ".../examples/" folder.  If one wants to fit multiple spectra consecutively, simply add folders for each spectrum to the folder.  This is the recommended directory structure:

![](https://github.com/remingtonsexton/BADASS2/blob/master/figures/BADASS_example_spectra.png)

Simply create a folder containing the SDSS FITS format spectrum, and BADASS will generate a working folder for each fit titled "MCMC_output_#" inside each spectrum folder.  BADASS automatically generates a new output folder if the same object is fit again (it does not delete previous fits).

In the Notebook, one need only specify the location of the spectra, the location of the BADASS support files, and the location of the templates for pPXF, as shown below:

```python
########################## Directory Structure #################################
spec_dir = 'examples/' # folder with spectra in it
ppxf_dir = 'badass_data_files/' # support files
temp_dir = ppxf_dir+'indo_us_library' # stellar templates
# Get full list of spectrum folders; these will be the working directories
spec_loc = natsort.natsorted( glob.glob(spec_dir+'*') )
################################################################################
```