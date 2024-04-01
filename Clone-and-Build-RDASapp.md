# Building RDASApp on Supported Platforms
### Currently supported platforms
* NOAA RDHPCS Orion
* NOAA RDHPCS Hera
### Clone RDASApp
In the directory that you want to install RDASApp:
```
git clone --recurse-submodules https://github.com/NOAA-EMC/RDASApp.git
```
### Build RDASApp
```
cd RDASApp
./build.sh -f -a -d -t $platform
```
where `$platform` is one of the supported options: `orion` or `hera`. Information about the -f -a -d -t and other available options can be found in build.sh
