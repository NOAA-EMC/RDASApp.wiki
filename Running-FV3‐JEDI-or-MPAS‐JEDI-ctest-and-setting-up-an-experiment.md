### Currently supported platforms
* NOAA RDHPCS Hera
* NOAA RDHPCS Jet
* NOAA RDHPCS Orion
* NOAA RDHPCS Hercules
* WCOSS2

### Currently supported dycores
* FV3
* MPAS

### Cloning and build RDASApp
Follow the instruction at:
https://github.com/NOAA-EMC/RDASApp/blob/develop/docs/build_and_test.md

### Loading modules for ctest
The compiling step can load the modules needed for running the ctest. If running the ctest with a new terminal, extra steps are needed to load the modules:

```
module use modulefiles/
module load RDAS/hera.intel.lua # platform-dependent, see below
```

Various environmental files are available including: `hera.intel.lua  hercules.intel.lua  orion.intel.lua  gaea.intel.lua  wcoss2.intel.lua`

### Running ctest
```
export SLURM_ACCOUNT=$account # for tcsh use: setenv SLURM_ACCOUNT $account
cd RDASApp/build/rrfs-test
ctest -j8 # Runs all available RRFS ctests
```
Where `$account` is the slurm resource account (e.g., `fv3-cam`, `da-cpu`, etc.). If running on WCOSS2, you will need to instead do `export PBS_ACCOUNT=$account`. 

### Getting test case data
When you build using the `-r` option, it will copy the staged RRFS JEDI data to the following paths:
```
RDASApp/bundle/rrfs-test-data/rrfs-data_fv3jedi_2024052700 # when DYCORE=FV3
RDASApp/bundle/rrfs-test-data/rrfs-data_mpasjedi_2024052700 # when DYCORE=MPAS
```

### Running your own experiments with the ctest case
When building RDASApp, run directories for FV3-JEDI and/or MPAS-JEDI experiments are set up using the data for the ctest case. These are located in `expr/fv3_2024052700` and `expr/mpas_2024052700`, respectively. In these directories, there is a run script called `run_jedi.sh` which was copied and edited during the build process. This script runs JEDI using the EnVar yaml by default. You can edit `run_jedi.sh` to run GETKF or use another yaml, if desired. 

### Visualizing results
Sample scripts were created for demonstration purposes to visualize the increments for these sample experiment. 
```
cd expr/mpas_2024052700
module use RDASApp/modulefiles
module load EVA/$platform
python mpasjedi_increment_fulldom.py 
```

An example plotting script is also included to plot increments for a single observation test (mpasjedi_inrement_singleob.py). Please note that the User Input section of the plotting scripts needs to be edited whether you are plotting LETKF or Variational-based results (either hybrid of EnVar). 
