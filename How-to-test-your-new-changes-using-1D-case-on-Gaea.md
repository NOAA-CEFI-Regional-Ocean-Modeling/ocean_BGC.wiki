Once you have created your new feature branch with your changes, you can follow the steps below to test your changes using the 1D toy case on Gaea (for other platforms, please refer to the [container approach](https://cefi-regional-mom6.readthedocs.io/en/latest/ContainerQuickstart.html#container-based-quick-start-guide)):

# 1. git clone CEFI-regional-MOM6
Assuming you have access to Gaea, navigate to your cefi scratch folder using the `cd` command.
```console
cd /gpfs/f5/cefi/scratch/$USER
git clone https://github.com/NOAA-GFDL/CEFI-regional-MOM6.git --recursive
``` 

# 2. Add your remote repository to ocean_BGC and switch to your feature branch
Assuming you have forked the CEFI ocean_BGC repository and have a feature branch named `generic_COBALT_id_cleanup`, you can use the following commands to add the remote repository and switch to your feature branch:
```console
cd CEFI-regional-MOM6/src/ocean_BGC
git remote add myrepo git@github.com:NOAA-CEFI-Regional-Ocean-Modeling/ocean_BGC.git 
git fetch myrepo 
git checkout myrepo/generic_COBALT_id_cleanup
``` 
Now if you try `git branch`, you should see that you are switched to your own feature branch::
```console
git branch
* (HEAD detached at myrepo/generic_COBALT_id_cleanup)
```

# 3. Build MOM6-SIS2-COBALT
```console
cd ../../builds/
./linux-build.bash
```
~This will take some time to build the MOM6-SIS2-COBALT model.~
As of June 2026, `REPRO` build times on Gaea c5 are down to about  7 minutes

# 4. Download INPUT files
```console
cd ../exps
wget ftp://nomads.gfdl.noaa.gov/1/users/cefi/OM4.single_column.COBALT/data/1d_ci_datasets.tar.gz && tar -zxvf 1d_datasets.tar.gz && rm -rf 1d_datasets.tar.gz
```

# 5. Run 1D toy case 
```console
cd OM4.single_column.COBALT
# This line selects the input file for a 2d test - copy
# the 24hr version of this file to do a one day test
cp input.nml_48hr input.nml
salloc -q batch -t 10:00:00 --ntasks=1 --clusters=c5 -A cefi 
srun -n 1 ../../builds/build/gaea-ncrc5.intel23/ocean_ice/repro/MOM6SIS2
```