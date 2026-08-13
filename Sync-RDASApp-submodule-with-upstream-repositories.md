This document provides guidance of syncing RDASApp submodules under sorc directory with upstream repositories.
Team who takes on this task includes: Junjun, Haidao, Hongli, Janet, Donnie, Sam, Guoqing, Shun, Ming. 

# 1. Upstream repositories
Check the `CMakeLists.txt` of the following bundles for tracing upstream repositories. A list of all upstream repositories can also be found in `.gitmodules`. 
* [https://github.com/JCSDA/jedi-bundle](https://github.com/JCSDA/jedi-bundle):
[CMakeLists.txt](https://github.com/JCSDA/jedi-bundle/blob/develop/CMakeLists.txt)

* [https://github.com/JCSDA-internal/jedi-bundle](https://github.com/JCSDA-internal/jedi-bundle):
[CMakeLists.txt](https://github.com/JCSDA-internal/jedi-bundle/blob/develop/CMakeLists.txt)

* [https://github.com/JCSDA-internal/mpas-bundle](https://github.com/JCSDA-internal/mpas-bundle):
[CMakeLists.txt](https://github.com/JCSDA-internal/mpas-bundle/blob/develop/CMakeLists.txt)

* [https://github.com/NOAA-EMC/GDASApp/](https://github.com/NOAA-EMC/GDASApp/)

### RDASApp upstream repositories:

Note: the repositories in JSCDA-intenal and JCSDA space are synced. We mostly follow repositories in JCSDA space. If certain functions we need only in JSCDA-intenal repositories, we will follow JSCDA-intenal.

<details>
<summary> Basic JEDI repositories </summary> 

1. oops
   - [https://github.com/jcsda/oops.git](https://github.com/jcsda/oops.git) and [https://github.com/jcsda-internal/oops.git](https://github.com/jcsda-internal/oops.git)
     - Head of the develop branch
2. vader
   - [https://github.com/jcsda/vader.git](https://github.com/jcsda/vader.git) and [https://github.com/jcsda-internal/vader.git](https://github.com/jcsda-internal/vader.git)
     - Head of the develop branch 
3. saber
   - [https://github.com/jcsda/saber.git](https://github.com/jcsda/saber.git) and [https://github.com/jcsda-internal/saber.git](https://github.com/jcsda-internal/saber.git)
     - Head of the develop branch 
4. ioda
   - [https://github.com/jcsda/ioda.git](https://github.com/jcsda/ioda.git) and [https://github.com/jcsda-internal/ioda.git](https://github.com/jcsda-internal/ioda.git)
     - Head of the develop branch 
5. ufo
   - [https://github.com/jcsda/ufo.git](https://github.com/jcsda/ufo.git) and [https://github.com/jcsda-internal/ufo.git](https://github.com/jcsda-internal/ufo.git)
     - Head of the develop branch
6. iodaconv
   - [https://github.com/jcsda/ioda-converters.git](https://github.com/jcsda/ioda-converters.git) and [https://github.com/jcsda-internal/ioda-converters.git](https://github.com/jcsda-internal/ioda-converters.git)
     - Head of the develop branch
7. crtm
   - [https://github.com/NOAA-EMC/GDASApp/tree/develop/sorc](https://github.com/NOAA-EMC/GDASApp/tree/develop/sorc)
     - submodule crtm
   - [https://github.com/jcsda/CRTMv3.git](https://github.com/jcsda/CRTMv3.git) 
     - Head of the develop branch
8. jedicmake
   - [https://github.com/NOAA-EMC/GDASApp/tree/develop/sorc](https://github.com/NOAA-EMC/GDASApp/tree/develop/sorc)
     - submodule jedicmake
9. gsibec
   - [https://github.com/geos-esm/GSIbec](https://github.com/geos-esm/GSIbec)
     - TAG 1.2.1
</details>

<details>
<summary> MPAS interface </summary>

1. mpas
   - [https://github.com/MPAS-Dev/MPAS-Model](https://github.com/MPAS-Dev/MPAS-Model)
      - NOTE: In order to maintain sync of the MPAS version with rrfs-workflow, please only update this submodule in coordination with rrfs-workflow. Currently, we only expect model or model-related developers to update this submodule. 
2. mpas-jedi
   - [https://github.com/JCSDA-internal/mpas-jedi](https://github.com/JCSDA-internal/mpas-jedi) and [https://github.com/jcsda/mpas-jedi.git](https://github.com/jcsda/mpas-jedi.git)
      - Head of the develop branch

</details>

<details>
<summary> FV3 interface </summary>

1. fv3-jedi
    - [https://github.com/jcsda/fv3-jedi.git](https://github.com/jcsda/fv3-jedi.git) and [https://github.com/jcsda-internal/fv3-jedi.git](https://github.com/jcsda-internal/fv3-jedi.git)
      - Head of the develop branch
2. fv3
    - [https://github.com/jcsda/GFDL_atmos_cubed_sphere.git](https://github.com/jcsda/GFDL_atmos_cubed_sphere.git) 
      - release-stable
3. femps
    - [https://github.com/jcsda/femps.git](https://github.com/jcsda/femps.git) and [https://github.com/jcsda-internal/femps.git](https://github.com/jcsda-internal/femps.git)
      - Head of the develop branch
4. fv3-jedi-lm
    - [https://github.com/jcsda/fv3-jedi-linearmodel.git](https://github.com/jcsda/fv3-jedi-linearmodel.git) and [https://github.com/jcsda-internal/fv3-jedi-linearmodel.git](https://github.com/jcsda-internal/fv3-jedi-linearmodel.git)
      - Head of the develop branch
</details>

# 2. Steps to sync and test the RDASApp submodules

## 2a. Checkout the RDASApp 

`git clone --recurse-submodules https://github.com/NOAA-EMC/RDASApp.git`

## 2b. Update submodules from upstream repositories

 Instructions for updating individual submodules can be found on the Wiki page: [working with RDASApp submodules](https://github.com/NOAA-EMC/RDASApp/wiki/Working-with-RDASApp-submodules)

The submodules in RDASApp can also be bulk updated with a single command. First, edit `.gitmodules` and comment out any submodules that you do not want to update (such as `MPAS` or the tagged version of `CRTM`). Then, you can run the following command from the base directory in RDASApp: 

```
cd RDASApp
git submodule update --init --remote
```

Each subdirectory that is updated should then be committed following the wiki article linked above. Note: if using the `git submodule update` option, then please do not commit any changes made to `.gitmodules`. 

Again, please only update the `MPAS` submodule in coordination with rrfs-workflow. Currently, we only expect model or model-related developers to update this submodule. 

## 2c. Build RDASApp 

`./build.sh`

## 2d. Run ctests on Hera, Jet, Orion

After updating the RDASApp submodules, it is necessary to run ctests for the major submodules to ensure that everything works as expected. For this process, running ctests on just one machine (e.g., Hera, Jet, or Orion) is sufficient. At the moment, it is sufficient to run ctests for `rrfs-test`, `ufo`, `mpas-jedi`, and `fv3-jedi`. The ctests are located under the build directory. Before running a ctest, the following two steps should be done, 

```
source ush/load_rdas.sh
export SLURM_ACCOUNT=$account
```

where `$account` is your valid slurm resource account (e.g., fv3-cam, da-cpu, wrfruc, rtrr, nrtrr, etc.).
  
###   **rrfs-test**

```
cd build/rrfs-test
ctest -j8
```

We should get "100% tests passed, 0 tests failed". If a test fails due to a `ReferenceMismatchError`, then the test reference data for the ctests might need to be udpated. Please navigate to `build/rrfs-test/rundir-${TESTNAME}` and locate a file called `rrfs-${DYCORE}-${TESTTYPE}.out`. You can replace the corresponding `.ref` file in `rrfs-test/testoutput` with this file and rerun the ctests. Please commit the new `.ref` file with your PR. 

###   **mpas-jedi**

```
cd build/mpas-jedi
ctest
```

Note: Be sure to use `ctest` instead of `ctest -jN` as the mpas-jedi testing dependencies may not be set up.

The five tests might fail due to the CRTM version:

```
37 - test_mpasjedi_3denvar_amsua_allsky (Failed)
38 - test_mpasjedi_3denvar_amsua_bc (Failed)
43 - test_mpasjedi_4denvar_VarBC (Failed)
44 - test_mpasjedi_4denvar_VarBC_nonpar (Failed)
54 - test_mpasjedi_lgetkf_height_vloc (Failed)
```

The following two tests might might also fail due to RDASApp rejecting one more radiosonde wind observation than the clean mpas-bundle. 

```
40 - test_mpasjedi_3dfgat (Failed)
47 - test_mpasjedi_4dfgat (Failed)
```

###   **fv3-jedi**

```
cd build/fv3-jedi
ctest -j8
```

The following tests might fail:

```
70 - fv3jedi_test_tier1_hofx_nomodel_abi_radii (Failed)
88 - fv3jedi_test_tier1_hyb-3dvar (Failed)
91 - fv3jedi_test_tier1_3dvar_lam_cmaq (Failed)
96 - fv3jedi_test_tier1_hyb-fgat_fv3lm (Failed)
98 - fv3jedi_test_tier1_4denvar (Failed)
99 - fv3jedi_test_tier1_4denvar_seq (Failed)
109 - fv3jedi_test_tier1_diffstates_gfs (Failed)
111 - fv3jedi_test_tier1_diffstates_lam_cmaq (Failed)
112 - fv3jedi_test_tier1_addincrement_gfs (Failed)
125 - fv3jedi_test_tier1_eda_3dvar_control_pert (Failed)
```
  
###   **ufo**

```
cd build/ufo
ctest
```

The following tests might fail:

```
146 - ufo_test_tier1_test_ufo_qc_variableassignment (Failed)
166 - ufo_test_tier1_test_ufo_tropics_qc_filters (Failed)
494 - ufo_test_tier1_test_ufo_variabletransforms_rhumidity (Failed)
497 - ufo_test_tier1_test_ufo_variabletransforms_shumidity (Failed)
```

###   **All JEDI tests**

Note that it is typically not necessary to run all ctests included in RDASApp (there are ~2000 total tests). But if you would like to verify, then you can follow the below steps: 

```
cd build
ctest -j8
```

## 2e. Update the staged data for submodules (if necessary)

If you notice many failures of `ufo`, `fv3-jedi`, or `mpas-jedi` ctests, then this might indicate that their respective data directories need to be updated. Please note that these repositories are only accessible under the `JCSDA-internal` group on GitHub. If you do not have access to these repositories, then please contact another member of the syncing team. 

Repository list: 
```
https://github.com/JCSDA-internal/ufo-data
https://github.com/JCSDA-internal/ioda-data
https://github.com/JCSDA-internal/mpas-jedi-data
https://github.com/JCSDA-internal/fv3-jedi-data
```

These data are currently staged on each of the supported RDASApp machines. If you need to update them, please contact a member of the fix management team to stage the updated directories on $RDAS_DATA. You will also need to update the links to the new data in your PR. These links are contained under `fix/jcsda`.

This is a list of staged data locations for each machine:
Hera: `/scratch1/NCEPDEV/fv3-cam/RDAS_DATA`
Jet: `/lfs5/BMC/nrtrr/RDAS_DATA`
Orion/Hercules: `/work/noaa/zrtrr/RDAS_DATA`

To update the data:
1. Clone a copy of the `ctest-data` repo from the list above (e.g., `ufo-data`, `ioda-data`, etc.)
2. Stage it into the corresponding directory on each machine under `fix/jcsda` with a unique name (e.g., `ufo-data_fffd9fa_20241111` where the commit hash and date identify the data).

Then run the following commands (using `ufo-data_fffd9fa_20241111` as an example; change the commit hash and date identifiers for your case):
```
cd RDASApp/fix/jcsda
ln -sf ../.agent/jcsda/ufo-data_fffd9fa_20241111 ufo-data
git add ufo-data
git commit -m "Update data link for ufo-data"
```

## 2f. Create PR to update submodules 

Once the above steps are done, please create a PR documenting the updated hashes for each submodule and the status of the ctests. See examples in [#194](https://github.com/NOAA-EMC/RDASApp/pull/194) or [#217](https://github.com/NOAA-EMC/RDASApp/pull/217). 


# 3. History of sync

* [RDAS Components commit list since the last sync](https://docs.google.com/spreadsheets/d/1UynrRzUaELiEz5lCWtTYr7hfTBll44SYaX68kUJwHak/edit?usp=sharing)

* Oct. 22, 2024:
PR [#194](https://github.com/NOAA-EMC/RDASApp/pull/194): Update RDASApp submodules to match mpasjedi-v3.0.1
* Nov. 7, 2024
PR [#217](https://github.com/NOAA-EMC/RDASApp/pull/217): Sync RDASApp submodules with upstream repositories 
* Nov. 19, 2024
PR [#227](https://github.com/NOAA-EMC/RDASApp/pull/227): Sync RDASApp submodules with upstream repositories (required ufo and fv3-jedi fixes)
* April 14, 2025
PR [#361](https://github.com/NOAA-EMC/RDASApp/pull/361): Sync RDASApp submodules with upstream repositories
* July 18, 2025
PR [#417](https://github.com/NOAA-EMC/RDASApp/pull/417): Sync RDASApp submodules with upstream repositories
* Sept. 10, 2025
PR [#441](https://github.com/NOAA-EMC/RDASApp/pull/441): Sync RDASApp submodules with upstream repositories
* Dec. 4, 2025
PR [#500](https://github.com/NOAA-EMC/RDASApp/pull/500): Sync RDASApp submodules with upstream repositories
* April 13, 2026
PR [#553](https://github.com/NOAA-EMC/RDASApp/pull/553): Sync RDASApp submodules with upstream repositories
* June 10, 2026
PR [#578](https://github.com/NOAA-EMC/RDASApp/pull/578): Sync RDASApp submodules with upstream repositories and updated/remove some workarounds
* Aug. 12, 2026
PR [#592](https://github.com/NOAA-EMC/RDASApp/pull/592): Sync RDASApp submodules with upstream repositories and updated yaml files and some workarounds