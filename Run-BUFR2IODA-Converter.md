**1) Load required modules**

Load the required modules on Hera or Orion, I found it convenient for myself using the following:    

cd GDASApp
module use modulefiles/
module load GDAS/hera.intel
OR
module load GDAS/orion.intel


**2) Build/install ioda-bundle**
 
git clone https://github.com/JCSDA-internal/ioda-bundle.git  
cd ioda-bundle
mkdir build
cd build

ecbuild -DMPIEXEC_EXECUTABLE=`which srun` -DMPIEXEC_NUMPROC_FLAG="-n" -DBUILD_IODA_CONVERTERS=ON -DBUILD_PYTHON_BINDINGS=ON .. 

make -j8
ctest -R ioda (optional)


**3) Run BUFR2IODA converter**

bufr2ioda.x /path/to/my.yaml

OR 
bufr2ioda.x [-n numMsgs] /path/to/my.yaml
Example: bufr2ioda.x -n 10 /path/to/my.yaml


**4)  Run IODA validator**

Your_IODA_bundle  = ${iodabundle}
$yaml = ${iodabundle}/ioda/share/ioda/yaml/validation/ObsSpace.yaml

${iodabundle}/build/bin/ioda-validate.x  $yaml ${iodafile}