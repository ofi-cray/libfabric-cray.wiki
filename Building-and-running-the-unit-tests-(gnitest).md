We have a set of unit test in `prov/gni/test` written for the Criterion frame work (https://github.com/Snaipe/Criterion).  To build the tests, configure with `--with-criterion=/path/to/criterion`.  The unit tests are run from a single program called `gnitest`.

All unit tests run on a single node; data transfer operations happen between different endpoints on the same node (in the same process).  In the same directory, there is a simple script called `run_gnitest` that launches the job on a node of a Cray XC with the recommended arguments for aprun or srun.

A successful run of `gnitest` is required for all pull requests.
