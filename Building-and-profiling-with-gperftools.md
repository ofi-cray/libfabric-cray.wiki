### Setting up gperftools
* Change to the directory that contains your libfabric build and source directories.
* Clone gperftools: `git clone https://github.com/gperftools/gperftools.git`
* Build gperftools:
`mkdir gperftools-build && ./autogen.sh && ./configure --enable-frame-pointers --prefix=$PWD/gperftools-build && make -j install`

### Setting up pprof
* Install go to get the latest version of pprof:
`curl https://storage.googleapis.com/golang/go1.6.2.linux-amd64.tar.gz > go1.6.2.linux-amd64.tar.gz && tar xf go1.6.2.linux-amd64.tar.gz && mkdir gowork && export PATH="$PWD/go/bin:$PATH" && export GOROOT="$PWD/go" && export GOPATH="$PWD/gowork" && export PATH="$PWD/gowork/bin:$PATH"`
You may want to add those exports to your shell's rc file.
* Install pprof using go:
`go get github.com/google/pprof`

### Building libfabric and the application
We need to build libfabric and the application with the gcc flag `-fno-omit-frame-pointer`.  See https://github.com/gperftools/gperftools/blob/master/INSTALL for more information.
* Building libfabric
`./autogen.sh && ./configure CFLAGS="-fno-omit-frame-pointer" --prefix="$PWD/libfabric-test" && make clean && make -j install`
* Building the application (osu-microbenchmarks-5.0 in this case)
Don't forget to include gperftools/gperftools.h wrap the section of code you're interested in in ProfilerStart("ProfileName.prof") and ProfilerStop() before compiling the application.  Remember that if the job runs multiple ranks and the ProfileName.prof is named the same for each rank the last rank to run will stomp on all the other ranks profiles.
`./configure CFLAGS=-fno-omit-frame-pointer CC=mpicc CPPFLAGS=-I"$PWD/gperftools-build/include/" LDFLA
GS=-L"$PWD/lib/" LIBS=-lprofiler`

### Creating an executable for the CPU profiler from gperftools
* We need to manually compile a separate source file with a main function since pprof uses the binary to generate the profiling output.  Using gnitest as the binary does not work.  Here is an example of how the source code should look https://github.com/ofi-cray/libfabric-cray/tree/master/prov/gni/contrib/buddy_test.c.  Note that you need to include `<gperftools/profiler.h>`.
* Once you have your source code and your calls to `ProfilerStart("name.prof") and ProfilerStop()` where you want them and have built libfabric in `$PWD/libfabric-build` compile it like this on tiger:
``gcc -fno-omit-frame-pointer -Wall  `pkg-config cray-ugni --cflags --libs` `pkg-config cray-gni-headers --cflags --libs` `pkg-config cray-udreg --cflags --libs` -I $PWD/gperftools-build/include/ -I $PWD/libfabric-cray/include/ -I $PWD/prov/gni/include/ -L$PWD/libfabric-build/lib/ -L$PWD/gperftools-build/lib/ -I $PWD/libfabric-cray -lfabric -lprofiler buddy_test.c -o buddy_test $PWD/libfabric-build/lib/libfabric.a``

### Running the executable
* Specify the name of the profile file and the frequency
`export CPUPROFILE=buddy.test && export CPUPROFILE_FREQUENCY=1000000`
* Run it

### Using pprof
`pprof --text a.out buddy.test`

There are many more output types and additional options for using the profiler that can be found here: http://htmlpreview.github.io/?https://github.com/gperftools/gperftools/blob/master/doc/cpuprofile.html.