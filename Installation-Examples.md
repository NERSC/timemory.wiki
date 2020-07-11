Welcome to the timemory wiki!

## Python setup.py Installation

Many of the CMake arguments are available via `--enable-{PACKAGE}` and `--disable-{PACKAGE}`, e.g. `--enable-mpi`, `--disable-tools`.
```console
git clone https://github.com/NERSC/timemory.git
cd timemory
python -m pip install -r requirements.txt
python setup.py install <ARGS> -- <CMAKE_ARGS>
python setup.py install --help
python setup.py install --enable-gotcha --enable-mpi -- -DTIMEMORY_BUILD_TOOLS=OFF
```

## PyPi Installation

```console
python -m pip install scikit-build
python -m pip install -vvv timemory
# usually easiest to specify the install options using {..} shell expansion
python -m pip install -vvv timemory --install-option=--enable-{gotcha,mpi,caliper}
``` 

## Spack Installation

```console
spack info timemory
spack spec timemory
spack install timemory@develop%gcc@8.3.0 +mpi +cuda +cupti cuda_arch=volta
```
