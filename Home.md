# What is this
This is the GNI provider fork of [ofiwg/libfabric](https://github.com/ofiwg/libfabric).  For more information on libfabric and the OFI WG, see the upstream [wiki](https://github.com/ofiwg/libfabric/wiki).

# The GNI provider
The GNI provider runs on Cray XC (TM) systems utilizing the user-space Generic Network Interface (uGNI) which provides low-level access to the Aries interconnect. The Aries interconnect is designed for low-latency one-sided messaging and also includes direct hardware support for common atomic operations and optimized collectives.  See the `fi_gni(7)` man page and the [provider feature matrix](https://github.com/ofiwg/libfabric/wiki/Provider-Feature-Matrix) for more details.

# Our process

All development on the GNI provider is done in this fork.  Please report bugs and other issues with the GNI provider using this repository rather than the upstream.

This fork is kept up-to-date with the upstream.  We push our commits upstream on about a weekly basis, and pull down upstream commits at least that frequently.

# Testing the GNI provider

Currently, [fabtests](https://github.com/ofiwg/fabtests) does not work out of the box on Cray XC systems due to the different job launching mechanism (aprun or srun).  We are working on a solution for this problem, but in the meantime if you want to verify that your libfabric installation is working, there are a couple of options:

- [fabtests-cray](https://github.com/ofi-cray/fabtests-cray): We have forked the upstream fabtests repository and added a script called `cray_runall.sh` that runs as many of the existing fabtests as possible (given the launch capabilities) as well as a few other benchmarks we've added.   It also includes `cray_runall_expected_failures` and `cray_runall_intermittent_failures` to indicate which tests are expected to fail.

- gnitest: We have a large number of unit tests in this repository used for development purposes.  Running them requires the [Criterion](https://github.com/Snaipe/Criterion) unit testing framework.  See [this wiki page](https://github.com/ofi-cray/libfabric-cray/wiki/Building-and-running-the-unit-tests-(gnitest)) for information on how to build and run the unit tests.

# Other developer resources

- Getting started: [Workflow and policies](https://github.com/ofi-cray/libfabric-cray/wiki/OFI-Cray-libfabric-recommended-workflow-and-policies)
- IRC channel: #ofi-cray (chat.freenode.net)
