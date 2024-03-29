 *  In the dir you want to install RDASapp

git Clone --recursive https://github.com/NOAA-EMC/RDASApp.git

 cd  RDASApp

 git submodule update --init --recursive

 build.sh 

 Build.sh could have various command options. One regular one used on hera is " build.sh -f -a -d -t hera"

After the first building including the cmake configuration step, later after having needed module loaded, users could just run "make" command 
in "build" dir. 
How to do "module loading" , please see "module load" command in the build.sh to get the current information. 

