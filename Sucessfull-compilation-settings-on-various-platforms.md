Compilation Table of Contents

* [MacBook Pro](#macbook-pro)
* [HiPerGator2 @ University of Florida](#hipergator2)
* [HiPerGator @ University of Florida](#hipergator)
* [DOD Garnet Cray XE6](#garneterdchpcmil)
* [DOD Haise IBM iDataPlex](#haisenavohpcmil)
* [DOD Armstrong Cray XC30](#armstrongnavydsrchpcmil)
* [DOD Shepard Cray XC30](#shepardnavydsrchpcmil)
* [DOE Titan Cray XK7](#titan)


#### General Comments

With `-O3` intel (possibly GNU as well) the Norbert integral code needs `-fp-model strict`.  The equivalent for the PGI compiler is `-Kieee` and is also needed with `-O3`.

WARNING jsoncpp needs to be compiled with no optimization with PGI compilers.

The cmake `-DCMAKE_BUILD_TYPE=Release` option will often do most of the work, but not always which is the reasoning for including the flags you want in an autoconf manner.

Building with clang is a bit funny for debugging, as the apple released clang is not identical to the LLVM project.  If you use the one bundled with XCode then be careful, otherwise its all as expected.

Using `--with-tau=` is not recommended at the moment as compared with selective compilation with the tau compiler directly.  Both work but the latter is more reliable.

Obtaining the [gtest 1.7](http://googletest.googlecode.com/files/gtest-1.7.0.zip) suite is sometimes unreliable on the DOD machines using wget due to firewall settings.  

On some HPC systems, when loading java the maxmem for the java virtual machine is set too small by default.  This will be problematic for the sialx compilation and can be overcome by either compiling locally and shipping the siox files over (these siox files are platform independent) or by just setting `_JAVA_OPTIONS="-Xmx1024m"`

The QM tests are very comprehensive, if a basic test is needed directly running    

    mpirun -n 2 sial_qm --gtest_filter=Sial_QM.second_ccsdpt_test 
    mpirun -n 2 sial_qm --gtest_filter=Sial_QM.eom_test
will check most of the quantum chemistry code paths.

---
# MacBook Pro 

* (Retina, 13-inch, Early 2015) OS X 10.10.3 i7
* Apple LLVM version 6.1.0 (clang-602.0.53) (based on LLVM 3.6.0svn)
* gfortran version 5.0.0 20141005 (experimental) (GCC)
* open-mpi/1.8.4_1 (brew)
* cmake from brew

Xcode 7.1 allows -fsanitize=address but seems to cause weird compile errors.

## autoconf with debug (Xcode 7.1)
    ../configure CFLAGS="-g -O0 -ftrapv " CXXFLAGS="-g -O0 -ftrapv" FFLAGS="-g -O0 -fbacktrace -fcheck=all" FCFLAGS="-g -O0 -fbacktrace -fcheck=all" CC=mpicc CXX=mpic++ FC=mpif90 F77=mpif90

## cmake with debug  (Xcode 7.1)
    CFLAGS="-g -O0 -ftrapv " CXXFLAGS="-g -O0 -ftrapv" FFLAGS="-g -O0 -fbacktrace -fcheck=all" FCFLAGS="-g -O0 -fbacktrace -fcheck=all" cmake -DCMAKE_BUILD_TYPE=Debug -Wno-dev ../

## cmake serial version  (Xcode 7.1)
    CFLAGS="-g -O0 -ftrapv " CXXFLAGS="-g -O0 -ftrapv" FFLAGS="-g -O0 -fbacktrace -fcheck=all" FCFLAGS="-g -O0 -fbacktrace -fcheck=all" cmake -DCMAKE_BUILD_TYPE=Debug -DHAVE_MPI=OFF -Wno-dev ../

---
# HiPerGator2

* <http://hpc.ufl.edu>

### modules
    module load intel/2016.0.109 
    module load openmpi/1.10.1
    module load java 
    module load cmake
    module load python

    Currently Loaded Modules:
    1) intel/2016.0.109   2) openmpi/1.10.1   3) cmake/3.1.0   4) git/1.9.0   5) java/1.8.0_31

## cmake optimized
    FFLAGS="-Zp8 -fp-model strict -xHost" FCFLAGS="-Zp8 -fp-model strict -xHost " CFLAGS="-Zp8 -xHost" CXXFLAGS="-Zp8 -xHost" cmake -DCMAKE_BUILD_TYPE=Release -Wno-dev ../

## autoconf optimized
    ../configure CFLAGS="-Zp8 -xHost -O3" FFLAGS="-Zp8 -fp-model strict -xHost -O3" FCLAGS="-Zp8 -fp-model strict -xHost -O3" CXXFLAGS="-Zp8 -xHost -O3" CC=mpicc CXX=mpicxx F77=mpif90 FC=mpif90

## cmake debug
    CXXFLAGS="-O0 -traceback -debug all" CFLAGS="-O0 -traceback -debug all" FFLAGS="-O0 -traceback -check all,noarg_temp_created -debug all" FCFLAGS="-O0 -traceback -check all,noarg_temp_created -debug all" cmake -DCMAKE_BUILD_TYPE=Debug -Wno-dev ../

### Notes
* If you face this error:
```
[ 64%] Building CXX object CMakeFiles/test_sial.dir/sia/test/test_sial.cpp.o
[ 64%] Linking CXX executable test_sial
libtensordil.a(tensor_dil_omp.F90.o): In function `tensor_size_by_shape_':
tensor_dil_omp.F90:(.text+0x137): undefined reference to `for__rtc_uninit_use_src'
libtensordil.a(tensor_dil_omp.F90.o): In function `get_contraction_ptrn_':
tensor_dil_omp.F90:(.text+0x896): undefined reference to `for__rtc_uninit_use_src'
libtensordil.a(tensor_dil_omp.F90.o): In function `tensor_block_init__':
tensor_dil_omp.F90:(.text+0x1997): undefined reference to `for__rtc_uninit_use_src'
libtensordil.a(tensor_dil_omp.F90.o): In function `tensor_block_scale__':
tensor_dil_omp.F90:(.text+0x235b): undefined reference to `for__rtc_uninit_use_src'
libtensordil.a(tensor_dil_omp.F90.o): In function `tensor_block_norm2__':
tensor_dil_omp.F90:(.text+0x2858): undefined reference to `for__rtc_uninit_use_src'
libtensordil.a(tensor_dil_omp.F90.o):tensor_dil_omp.F90:(.text+0x2ddf): more undefined references to `for__rtc_uninit_use_src' follow
make[2]: *** [test_sial] Error 1
make[1]: *** [CMakeFiles/test_sial.dir/all] Error 2
make: *** [all] Error 2
```
Remove the flag `-check all,noarg_temp_created` from `FFLAGS` and `FCFLAGS`, [work around reference]( https://software.intel.com/en-us/forums/intel-visual-fortran-compiler-for-windows/topic/601355).

## autoconf optimized with TAU
    ../configure CFLAGS="-Zp8 -xHost -O3" FFLAGS="-Zp8 -fp-model strict -xHost -O3" FCLAGS="-Zp8 -fp-model strict -xHost -O3" CXXFLAGS="-Zp8 -xHost -O3" CC=taucc CXX=taucxx F77=tauf90 FC=tauf90

---
# HiPerGator

* <http://hpc.ufl.edu>

### modules
    module load intel/2013 
    module load openmpi/1.6.5 
    module load cuda tau/2.23 
    module load java 
    module load cmake
    module load python

    Currently Loaded Modules:
    1) intel/2013      6) java/1.8.0_31  11) jags/3.4.0      16) hdf5/1.8.9      21) libxml2/2.9.1
    2) openmpi/1.6.5   7) cmake/3.1.0    12) root/5.34.17    17) libgmp/6.0.0    22) glpk/4.55
    3) cuda/4.2        8) gsl/1.15       13) udunits/2.2.17  18) libgdal/1.11.1  23) lzo/2.09
    4) pdt/3.20        9) boost/1.54.0   14) R/3.0.2         19) mkl/2012        24) python/2.7.6
    5) tau/2.23       10) geos/3.3.8     15) netcdf/4.2      20) libxslt/1.1.28

## cmake optimized
    FFLAGS="-Zp8 -fp-model strict -xHost" FCFLAGS="-Zp8 -fp-model strict -xHost " CFLAGS="-Zp8 -xHost" CXXFLAGS="-Zp8 -xHost" cmake -DCMAKE_BUILD_TYPE=Release -Wno-dev ../

## autoconf optimized
    ../configure CFLAGS="-Zp8 -xHost -O3" FFLAGS="-Zp8 -fp-model strict -xHost -O3" FCLAGS="-Zp8 -fp-model strict -xHost -O3" CXXFLAGS="-Zp8 -xHost -O3" CC=mpicc CXX=mpicxx F77=mpif90 FC=mpif90

## cmake debug
    CXXFLAGS="-O0 -traceback -debug all" CFLAGS="-O0 -traceback -debug all" FFLAGS="-O0 -traceback -check all,noarg_temp_created -debug all" FCFLAGS="-O0 -traceback -check all,noarg_temp_created -debug all" cmake -DCMAKE_BUILD_TYPE=Debug -Wno-dev ../

## autoconf optimized with TAU
    ../configure CFLAGS="-Zp8 -xHost -O3" FFLAGS="-Zp8 -fp-model strict -xHost -O3" FCLAGS="-Zp8 -fp-model strict -xHost -O3" CXXFLAGS="-Zp8 -xHost -O3" CC=taucc CXX=taucxx F77=tauf90 FC=tauf90

---
# garnet.erdc.hpc.mil 

* Cray XE6 - 1.5 PFLOPS
* <http://www.erdc.hpc.mil/>

### modules
    module load PrgEnv-pgi 
    module load cmake
    module swap pgi pgi/14.7.0
    module load java
    module load papi

    Currently Loaded Modulefiles:
    1) modules/3.2.6.7                         18) configuration/1.0-1.0402.45284.1.2.gem
    2) eswrap/1.0.20-1.010102.662.0            19) hosts/1.0-1.0402.45251.1.86.gem
    3) craype-network-gemini                   20) lbcd/2.1-1.0402.45245.1.2.gem
    4) xt-asyncpe/5.24                         21) nodehealth/5.1-1.0402.45895.3.76.gem
    5) pgi/14.7.0                              22) pdsh/2.26-1.0402.45278.1.1.gem
    6) cray-libsci/12.1.00                     23) shared-root/1.0-1.0402.46893.3.17.gem
    7) udreg/2.3.2-1.0402.7546.1.5.gem         24) switch/1.0-1.0402.45840.2.63.gem
    8) ugni/5.0-1.0402.7551.1.10.gem           25) xe-sysroot/4.2.34
    9) pmi/5.0.1-1.0000.9799.94.9.gem          26) atp/1.7.1
    10) dmapp/4.0.1-1.0402.7784.4.1.gem         27) PrgEnv-pgi/4.2.34
    11) gni-headers/2.1-1.0402.7541.1.5.gem     28) craype-interlagos
    12) xpmem/0.1-2.0402.45248.1.5.gem          29) cray-mpich/6.0.0
    13) job/1.5.5-0.1_2.0402.45272.1.5.gem      30) pbs/12.1.404
    14) csa/3.0.0-1_2.0402.45268.1.90.gem       31) java/jdk1.7.0_45
    15) rca/1.0.0-2.0402.47290.7.1.gem          32) cmake/2.8.12.2-pgi
    16) audit/1.0.0-1.0402.45273.1.86.gem       33) papi/5.2.0
    17) ccm/2.2.0-1.0402.46086.4.120

## cmake optimized
    CFLAGS="-Mcache_align -O3 -Kieee" CXXFLAGS="-Mcache_align -O3 -Kieee" FFLAGS="-Mcache_align -O3 -Kieee -Mpreprocess" FCFLAGS="-Mcache_align -O3 -Kieee -Mpreprocess" cmake -DCMAKE_Fortran_COMPILER=ftn ../

---
# haise.navo.hpc.mil 

* IBM iDataPlex - 435 TFLOPS
* <http://www.navydsrc.hpc.mil/>

### modules
    module load mkl
    module swap mpi/intel/impi/4.1.3 mpi/intel/openmpi/1.8.4

    Currently Loaded Modulefiles:
    1) pbs                       4) mpi/intel/openmpi/1.8.4   7) totalview/8.10
    2) bct-env/0.1               5) mpscp/1.3a                8) mkl/14.0
    3) compiler/intel/14.0       6) java64/jdk/1.7

## autoconf optimized
    ../configure CFLAGS="-Zp8 -xHost -O3" FFLAGS="-Zp8 -fp-model strict -xHost -O3" FCLAGS="-Zp8 -fp-model strict -xHost -O3" CXXFLAGS="-Zp8 -xHost -O3" F77=mpif90 FC=mpif90 CC=mpicc CXX=mpic++ LDFLAGS="-L/site/intel/composer_xe_2013_sp1.2.144/mkl/lib/intel64 -lmkl_intel_lp64 -lmkl_lapack95_lp64 -lmkl_sequential -lmkl_core"

## autoconf -02 -g
    ../configure F77=mpif90 FC=mpif90 CC=mpicc CXX=mpic++ LDFLAGS="-L/site/intel/composer_xe_2013_sp1.2.144/mkl/lib/intel64 -lmkl_intel_lp64 -lmkl_lapack95_lp64 -lmkl_sequential -lmkl_core" CFLAGS="-Zp8 -xHost -O2 -g" FFLAGS="-Zp8 -fp-model strict -xHost -O2 -g" FCLAGS="-Zp8 -fp-model strict -xHost -O2 -g" CXXFLAGS="-Zp8 -xHost -O2 -g"

## autoconf debug
    ../configure F77=mpif90 FC=mpif90 CC=mpicc CXX=mpic++ LDFLAGS="-L/site/intel/composer_xe_2013_sp1.2.144/mkl/lib/intel64 -lmkl_intel_lp64 -lmkl_lapack95_lp64 -lmkl_sequential -lmkl_core" CXXFLAGS="-O0 -traceback -debug all -g" CFLAGS="-O0 -traceback -debug all -g" FFLAGS="-O2 -traceback -check all,noarg_temp_created -debug all -g" FCFLAGS="-O2 -traceback -check all,noarg_temp_created -debug all -g"

---
# armstrong.navydsrc.hpc.mil
* Cray XC30 - 786 TFLOPS
---
# shepard.navydsrc.hpc.mil
* Cray XC30 - 817 TFLOPS

*These two systems are identical and share queue allocations

### modules
    module swap PrgEnv-cray PrgEnv-pgi
    module load costinit
    module load cmake
    module swap pgi pgi/15.7.0
    module load java
    export _JAVA_OPTIONS=-Xmx1024m
    1) modules/3.2.6.7                      15) ugni/5.0-1.0502.9685.4.24.ari
    2) eswrap/1.1.0-1.020200.1231.0         16) pmi/5.0.3-1.0000.9981.128.2.ari
    3) switch/1.0-1.0502.54233.2.96.ari     17) dmapp/7.0.1-1.0502.9501.5.219.ari
    4) craype-network-aries                 18) gni-headers/3.0-1.0502.9684.5.2.ari
    5) craype/2.2.0                         19) xpmem/0.1-2.0502.55507.3.2.ari
    6) cray-mpich/6.3.1                     20) dvs/2.5_0.9.0-1.0502.1873.1.145.ari
    7) pbs                                  21) alps/5.2.1-2.0502.9041.11.6.ari
    8) craype-ivybridge                     22) rca/1.0.0-2.0502.53711.3.127.ari
    9) bct-env/0.1                          23) atp/1.7.2
    10) mpscp/1.3a                           24) PrgEnv-pgi/5.2.40
    11) totalview-support                    25) costinit/q3_2014
    12) totalview/8.13.0                     26) cmake/3.0.0-intel
    13) pgi/15.7.0                           27) java/jdk1.7.0_45
    14) udreg/2.3.2-1.0502.9275.1.12.ari

## autoconf optimized
    ../configure CFLAGS="-Mcache_align -O3 -Kieee" CXXFLAGS="-Mcache_align -O3 -Kieee" FFLAGS="-Mcache_align -O3 -Kieee -Mpreprocess" FCFLAGS="-Mcache_align -O3 -Kieee -Mpreprocess" CC=cc CXX=CC FC=ftn F77=ftn


---
# Titan 

* Cray XK7
* <https://www.olcf.ornl.gov/computing-resources/titan-cray-xk7/>

### modules
    module load cmake/2.8.11.2
    module load ddt
    module swap pgi pgi/14.7.0

    Currently Loaded Modulefiles:
    1) modules/3.2.6.7                      14) dvs/2.5_0.9.0-1.0502.1873.1.142.gem
    2) eswrap/1.1.0-1.020200.1231.0         15) rca/1.0.0-2.0502.53711.3.125.gem
    3) craype-network-gemini                16) atp/1.7.5
    4) craype/2.2.1                         17) PrgEnv-pgi/5.2.40
    5) pgi/14.7.0                           18) cray-mpich/7.0.4
    6) cray-libsci/13.0.1                   19) craype-interlagos
    7) udreg/2.3.2-1.0502.9275.1.25.gem     20) lustredu/1.4
    8) ugni/5.0-1.0502.9685.4.24.gem        21) DefApps
    9) pmi/5.0.5-1.0000.10300.134.8.gem     22) site-aprun/1.0
    10) dmapp/7.0.1-1.0502.9501.5.211.gem    23) aprun-usage/1.0
    11) gni-headers/3.0-1.0502.9684.5.2.gem  24) altd/1.0
    12) xpmem/0.1-2.0502.55507.3.2.gem       25) cmake/2.8.11.2
    13) job/1.5.5-0.1_2.0502.54585.3.66.gem  26) ddt/4.2.2-39105

## cmake automatic optimized
    cmake -DCMAKE_BUILD_TYPE=Release ../

---
#  EXPERIMENTAL AT OWN RISK spirit
### modules
    Currently Loaded Modulefiles:
    1) costinit                       5) papi/5.3.0                     9) /app/startup/chgaccnt.module
    2) /app/startup/shell.module      6) intel-compilers/12.1.0        10) /app/startup/login2.module
    3) /app/startup/alias.module      7) mpt/2.11
    4) gamess/05dec14                 8) /app/startup/login.module

## autoconf optimized
    ../configure CFLAGS=-O3 FFLAGS="-O3 -fp-model strict" CXXFLAGS=-O3 FCFLAGS="-O3 -fp-model strict" --with-papi=/app/wpostool/COST/papi-5.3.0/ CC=icc CXX="icpc -std=c++11" F77=ifort FC=ifort

# EXPERIMENTAL AT OWN RISK kilrain.navo.hpc.mil IBM iDataPlex - 435 TFLOPS

### modules
    Currently Loaded Modulefiles:
    1) pbs                       4) mpi/intel/openmpi/1.6.5   7) totalview/8.10
    2) bct-env/0.1               5) mpscp/1.3a                8) mkl/14.0
    3) compiler/intel/14.0       6) java64/jdk/1.7

## autoconf optimized
    ../configure CFLAGS="-Zp8 -xHost -O3" FFLAGS="-Zp8 -fp-model strict -xHost -O3" FCLAGS="-Zp8 -fp-model strict -xHost -O3" CXXFLAGS="-Zp8 -xHost -O3" F77=mpif90 FC=mpif90 CC=mpicc CXX=mpic++ LDFLAGS="-L/site/intel/composer_xe_2013_sp1.2.144/mkl/lib/intel64 -lmkl_intel_lp64 -lmkl_lapack95_lp64 -lmkl_sequential -lmkl_core"