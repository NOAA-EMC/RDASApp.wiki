1. Developers are expected to make a personal fork, make changes on the fork, and create PRs to the authoritative repo. DO NOT push personal branches to the authoritative repo.

2. To discuss any problems/issues, you should make sure that you can repeat the problem by starting with a fresh clone.
This is because RDASApp uses lots of submodules, it is very easy for those submodules to get unsynced and inconsistent in your working copy, and then people actually discuss different things.  
&emsp;&emsp;&emsp;&emsp;(_If you would like to get help syncing submodules on your local working copy, Guoqing.Ge@nnoaa.gov can help_)

3. Every PR involving code changes should conduct rrfs-tests on Hera/Jet/Orion/Hercules from a fresh clone and paste the test results including the test location to the PR page.

Here is an example to do tests starting from a fresh clone:
```
git clone https://github.com/rrfsx/rdas_build_test.git
cd rdas_build_test
./build_test.sh guoqing-noaa simplify rtrr
```
The usage of build_test.sh is as follows:
`./build_test.sh github_name branch_name account_name`  

So in the above example, `guoqing-noaa` is the github account name, `simplify` is the branch name and `rtrr` is the slurm account to be used on Hera.