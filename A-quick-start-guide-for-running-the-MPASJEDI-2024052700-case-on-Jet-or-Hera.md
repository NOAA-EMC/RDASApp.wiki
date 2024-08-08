**NOTE: This quick start guide only applies to the MPASJEDI 2024052700 case (including both conus12km and [atl12km](https://github.com/NOAA-EMC/RDASApp/issues/119) cases)**

If you want to run the FV3JEDI cases or the hofx validation, please check the following two wiki's:  
*[Running FV3‐JEDI or MPAS‐JEDI ctest and setting up an experiment](Running-FV3%E2%80%90JEDI-or-MPAS%E2%80%90JEDI-ctest-and-setting-up-an-experiment)  _(You can also follow the left link to set up the MPASJEDI 2024052700 conus12km case if you choose to do so)_     
*[Running FV3‐JEDI Hofx Validation](Running-FV3%E2%80%90JEDI-Hofx-Validation)

## 1. clone and build RDASApp   
Follow this instruction: https://github.com/NOAA-EMC/RDASApp/blob/develop/docs/build_and_test.md

## 2. A quick start by running `link_mpasjedi_expr.sh`  
```
cd RDASApp # make sure you are under the top directory of RDASApp
cd rrfs-test/scripts
./link_mpasjedi_expr.sh
```   
This will create an experiment directory at `RDASApp/expr/mpas_2024052700`, change to that directory and you are read to run a single observation 3DEnVar MPASJEDI experiment.   
```
cd ../../expr/mpas_2024052700
vi run_jedi.sh  # make sure you use the correct account, qos, partition and reservation)
sbatch run_jedi.sh
```  
**NOTE:**  
The first few lines of `run_jedi.sh` looks like this:
```
#! /bin/sh
#SBATCH --account=rtrr
#SBATCH --qos=batch
###SBATCH --partition=kjet
###SBATCH --reservation=rrfsens
#SBATCH --ntasks=120
```
1. You don't need to specify `partition` and `reservation` on Hera, so leave the comments `###` as is.  
2. You may need to specify `#SBATCH --partition=kjet` on Jet. 
3. If you have reservation allocation, you can set it up, such as `#SBATCH --reservation=rrfsens`. If you don't know what a "reservation" is, just ignore it and don't need to make any changes.   

## 3. Run the `atl12km` configuration 
Follows the above step, but replace this command:  
`./link_mpasjedi_expr.sh`  
with  
`./link_mpasjedi_expr.sh atl12km`  

## 4. Generate new bump localization files:  
At the experiment directory, you can edit the `run_bump.sh` files as in step 2 and then run it by `sbatch run_bump.sh`   

## 5. Make some plots
Three plotting python scripts are available in the experiment directory:  
```
mpasjedi_increment_singleob.py
mpasjedi_increment_fulldom.py
mpasjedi_spread.py
```  
First load the `EVA` python environment from the experiment directory as follows:
```
module use ../../modulefiles
module load EVA/hera  # or EVA/jet
```  
You should be able to see the `(eva)` text at the beginning of your command lines now. Then you can run the following commands:   
```
python mpasjedi_increment_singleob.py
python mpasjedi_spread.py
```  
If you have any questions on this MPASJEDI test case, you may create an issue at the RDASApp repository or send emails to Guoqing.Ge@noaa.gov. 
