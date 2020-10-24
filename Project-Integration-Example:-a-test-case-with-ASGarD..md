ASGarD is a PDE solver code, best detailed [here](https://github.com/project-asgard/asgard).

# Introduction
The first reason to integrate TiMemory to ASGarD is to study the impact of changing the floating point precision (double/single) on the application performance.
The next step is to build a performance regression test suite.

## A general rule of thumb(s) to integrate a project:
```
1. Set timemory_FIND_COMPONENTS_INTERFACE to a name specific to a project
2. Specify the components you absolutely need after COMPONENTS
3. Specify the components that are optional after OPTIONAL_COMPONENTS
4. Just use whatever target name you set to timemory_FIND_COMPONENTS_INTERFACE in all subsequent target_link_libraries(…) in your project
```

## In this specific case
Note: **TiMemory must be compiled with same compiler as the project it is integrated into.**
TiMemory is available on Cori with some modules for GPU (gcc) or for Haswell (gcc):
* timemory/3.0.1-gcc8-cuda-10.1-py36 
* timemory/haswell-develop-gcc-py37-mpich(default)
* timemory-m1759

Nevertheless, you can also compile TiMemory using the latest version available on github.
In our case, we want to compile ASGarD with `clang` (`PrgEnv-cray`), so TiMemory must also be compiled with `clang`.
Using `cmake`: 

1. `cmake -DCMAKE_INSTALL_PREFIX=/path/to/install/ -DCMAKE_BUILD_TYPE=RelWithDebInfo -DTIMEMORY_USE_PAPI=OFF -DTIMEMORY_USE_CUDA=ON ..`
 - takes 5-10 min on Cori, in the $SCRATCH, got take a coffee :), or write down this wonderful paper idea you got...
2. `make -j32`
3. `make install` 

### Integrating TiMemory in ASGarD cmake
Applying the rule of thumb(s):

```
1. Set timemory_FIND_COMPONENTS_INTERFACE to a name specific to a project
** `set(timemory_FIND_COMPONENTS_INTERFACE timemory-asgard)
2. Specify the components you absolutely need after COMPONENTS
** `find_package(timemory REQUIRED COMPONENTS cxx-shared cuda)`
3. Specify the components that are optional after OPTIONAL_COMPONENTS
** none in our case
4. Just use whatever target name you set to timemory_FIND_COMPONENTS_INTERFACE in all subsequent target_link_libraries(…) in your project
** `target_link_libraries(lib_dispatch PRIVATE timemory-asgard)`
** `target_link_libraries(asgard PRIVATE timemory-asgard)`
```

## Problem encountered