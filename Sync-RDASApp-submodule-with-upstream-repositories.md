This document provides guidance of syncing RDASApp submodules under sorc directory with upstream repositories.
Team who takes on this task includes: Junjun, Haidao, Hongli, Janet, Donnie, Sam, Guoqing, Shun, Ming. 

# 1. upstream repositories
Check the `CMakeLists.txt` of the following bundles for tracing upstream repositories:
* [https://github.com/JCSDA/jedi-bundle](https://github.com/JCSDA/jedi-bundle):
[CMakeLists.txt](https://github.com/JCSDA/jedi-bundle/blob/develop/CMakeLists.txt)

* [https://github.com/JCSDA-internal/jedi-bundle](https://github.com/JCSDA-internal/jedi-bundle):
[CMakeLists.txt](https://github.com/JCSDA-internal/jedi-bundle/blob/develop/CMakeLists.txt)

* [https://github.com/JCSDA-internal/mpas-bundle](https://github.com/JCSDA-internal/mpas-bundle):
[CMakeLists.txt](https://github.com/JCSDA-internal/mpas-bundle/blob/develop/CMakeLists.txt)

<details>
<summary> Basic JEDI repositories </summary> 

### oops
* [https://github.com/jcsda/oops.git](https://github.com/jcsda/oops.git) and [https://github.com/jcsda-internal/oops.git](https://github.com/jcsda-internal/oops.git)
* Head of the develop branch

### vader
* [https://github.com/jcsda/vader.git](https://github.com/jcsda/vader.git) and [https://github.com/jcsda-internal/vader.git](https://github.com/jcsda-internal/vader.git)
* Head of the develop branch 

### saber
* [https://github.com/jcsda/saber.git](https://github.com/jcsda/saber.git) and [https://github.com/jcsda-internal/saber.git](https://github.com/jcsda-internal/saber.git)
* Head of the develop branch 

### ioda
* [https://github.com/jcsda/ioda.git](https://github.com/jcsda/ioda.git) and [https://github.com/jcsda-internal/ioda.git](https://github.com/jcsda-internal/ioda.git)
* Head of the develop branch 

### ufo
* [https://github.com/jcsda/ufo.git](https://github.com/jcsda/ufo.git) and [https://github.com/jcsda-internal/ufo.git](https://github.com/jcsda-internal/ufo.git)
* Head of the develop branch

### iodaconv
* [https://github.com/jcsda/ioda-converters.git](https://github.com/jcsda/ioda-converters.git) and [https://github.com/jcsda-internal/ioda-converters.git](https://github.com/jcsda-internal/ioda-converters.git)
* Head of the develop branch

### crtm
* [https://github.com/NOAA-EMC/GDASApp/tree/develop/sorc](https://github.com/NOAA-EMC/GDASApp/tree/develop/sorc)
* submodule crtm
* [https://github.com/jcsda/CRTMv3.git](https://github.com/jcsda/CRTMv3.git) 
* Head of the develop branch

### jedicmake
* [https://github.com/NOAA-EMC/GDASApp/tree/develop/sorc](https://github.com/NOAA-EMC/GDASApp/tree/develop/sorc)
* submodule jedicmake

### gsibec
* [https://github.com/geos-esm/GSIbec](https://github.com/geos-esm/GSIbec)
* TAG 1.2.1
</details>

<details>
<summary> MPAS interface </summary>

1. mpas
 - [https://github.com/MPAS-Dev/MPAS-Model](https://github.com/MPAS-Dev/MPAS-Model)
  - TAG v8.2.1
2. mpas-jedi
 - [https://github.com/JCSDA-internal/mpas-jedi](https://github.com/JCSDA-internal/mpas-jedi) and [https://github.com/jcsda/mpas-jedi.git](https://github.com/jcsda/mpas-jedi.git)
  - Head of the develop branch

</details>

<details>
<summary> FV3 interface </summary>

### fv3
* [https://github.com/jcsda/GFDL_atmos_cubed_sphere.git](https://github.com/jcsda/GFDL_atmos_cubed_sphere.git) 
* release-stable

### femps
* [https://github.com/jcsda/femps.git](https://github.com/jcsda/femps.git) and [https://github.com/jcsda-internal/femps.git](https://github.com/jcsda-internal/femps.git)
* Head of the develop branch

### fv3-jedi-lm
* [https://github.com/jcsda/fv3-jedi-linearmodel.git](https://github.com/jcsda/fv3-jedi-linearmodel.git) and [https://github.com/jcsda-internal/fv3-jedi-linearmodel.git](https://github.com/jcsda-internal/fv3-jedi-linearmodel.git)
* Head of the develop branch

### fv3-jedi
* [https://github.com/jcsda/fv3-jedi.git](https://github.com/jcsda/fv3-jedi.git) and [https://github.com/jcsda-internal/fv3-jedi.git](https://github.com/jcsda-internal/fv3-jedi.git)
* Head of the develop branch

</details>

# 2. steps to sync and test the RDASApp submodules


# 3. history of sync
