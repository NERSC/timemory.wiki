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

## Problem encountered