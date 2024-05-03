# Building RDASApp on Supported Platforms
### Currently supported platforms
* NOAA RDHPCS Hera
* NOAA RDHPCS Orion

### Clone RDASApp
In the directory that you want to install RDASApp:
```
git clone --recurse-submodules https://github.com/NOAA-EMC/RDASApp.git
```

### Update Submodules
RDASApp utilizes git submodules to reference specific commits for each application (e.g., ufo, ioda, oops, vader, etc.). This means that when you clone RDASApp, you may not have the most recent versions of these submodules. To ensure you have the latest commits for the submodules in your repository, navigate to the RDASApp root directory and then issue the submodule update command below. This is recommended unless you have specific reason for not doing so.
```
cd RDASApp
git submodule update --init --remote
```

### Build RDASApp
Navigate to the RDASApp root directory and then build using the `build.sh` script:
```
cd RDASApp
./build.sh -f -a -d -r -t $platform -m $dycore > build.out
```
where `$platform` is one of the supported options: `orion` or `hera` and `$dycore` is one of `FV3`, `MPAS`, or `FV3andMPAS` (default). Here, we are using the following options 
* -f (force clean build), 
* -a (compile everything), 
* -d (download JCSDA ctest data), 
* -r (download RRFS ctest data), 
* -t (specify the platform),
* -m (specify the dycore).