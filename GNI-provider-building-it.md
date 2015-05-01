## This page includes some tips for building and testing the GNI provider

## Building gotchas

* make sure you are building with GNU C, i.e. make sure the PrgEnv-gnu module is loaded.
* you will need newer versions of automake, etc. than are available by default on Cray CLE 5.X (sles11sp3) systems.  Cray developers can use the autotools, etc. installed in /cray/css/users/sungeun/local/bin.

## Testing script gotchas

* unload the ATP module, it messes with our cray_runall.sh and auxiliary testing scripts.


