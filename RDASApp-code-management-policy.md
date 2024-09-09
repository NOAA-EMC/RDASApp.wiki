1. Developers are expected to make a personal fork, make changes on the fork, and create PRs to the authoritative repo.  
**DO NOT push personal branches to the authoritative repo**.

2. To discuss any RDASApp problems/issues, developers should first make sure they can repeat the problem by starting with a fresh clone.
This is because RDASApp uses lots of submodules, it is very easy for those submodules to get unsynced and inconsistent in the working copy, and then people actually discuss different things. A simple sanity check by making a fresh clone may quickly bring different parties on the same page.  
&emsp;&emsp;&emsp;&emsp;(_If you would like to get help syncing submodules on your local working copy, Guoqing.Ge@noaa.gov can help_)

3. Each PR will require at least one approval before a merge. It is preferred that GSL developers' PRs get at least one approval from EMC and EMC developers' PRs get at lease one approval from GSL.

4. Besides a normal code review, each reviewer is encouraged to follow the example in step 5 to run the rrfs CTests in at least one RDHPCS platform and paste the outputs into the PR page.

5. Every PR involving code/script changes should run rrfs-tests on Hera/Jet/Orion/Hercules **from a fresh clone** and paste the test results along with the test location to the PR page.

Here is an example to do tests starting from a fresh clone using the [rdas_build_test](https://github.com/rrfsx/rdas_build_test) tool:
```
git clone https://github.com/rrfsx/rdas_build_test.git
```
_You only need to clone `rdas_build_test `once._  

Then enter rdas_build_test/ and run `build_test.sh` as follows: 
```
./build_test.sh guoqing-noaa hotfix rtrr
```
The usage of build_test.sh is as follows:
`./build_test.sh github_name branch_name account_name`  

In the above example, `guoqing-noaa` is the github account name, `hotfix` is the branch name and `rtrr` is the slurm account to be used on Hera.  
**This will help test a few PRs/forks/branches at the same time** with a minimum effort. 