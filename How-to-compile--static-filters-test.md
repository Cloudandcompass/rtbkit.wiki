This one is to help the non-C++ savvy (like myself) to compile the unit tests for static filters.

It is done on an Ubuntu 14.4 system with the [Demo Stack] completely and successfully done. 

The command that made the basic [static_filters_test](https://github.com/datacratic/rtbkit/blob/master/rtbkit/core/router/filters/testing/static_filters_test.cc) to work was:

g++ -I . -I ~/local/include/ -std=c++11 -Wno-deprecated rtbkit/core/router/filters/testing/static_filters_test.cc ~/local/lib/libboost_unit_test_framework.so -L./build/x86_64/bin -ljsoncpp -lagent_configuration -lrtb -lservices -lutils -larch -lbid_request -ltypes -lvalue_description -lopenrtb -ldb -lstatic_filters -Wl,-rpath=./build/x86_64/bin -o static_filters_testing >& /tmp/testing

Notice that this should be run from rtbkit download root path.

Make sure that you have the boost library installed by having the libboost so files (at my installation they were on the ~/local/bin/ directory.

Second notice is that the output of the compilation goes to /tmp/testing . So check there for compilation errors.

Another indication that the rtbkit installation went ok is that you have in ~/local/include the city.h file. This command assumes this is the case.

In order to run the object run ./static_filters_testing from the same directory.
 