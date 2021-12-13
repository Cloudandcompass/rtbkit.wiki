Package Install
- [x] linux-tools-generic
- [x] libbz2-dev
- [x] python-dev
- [x] scons
- [x] libtool
- [x] liblzma-dev
- [x] libblas-dev
- [x] make 
- [x] automake 
- [x] ccache 
- [x] ant 
- [x] libcppunit-dev 
- [x] doxygen 
- [x] libcrypto++-dev
- [x] libACE-dev replaced with libace-dev
- [x] gfortran
- [x] liblapack-dev 
- [x] libevent-dev
- [x] libssh2-1-dev
- [x] libicu-dev 
- [x] libv8-dev 
- [x] g++ replaced with g++-4.8
- [x] google-perftools 
- [x] libgoogle-perftools-dev 
- [x] zlib1g-dev 
- [x] git 
- [x] pkg-config
- [x] valgrind
- [x] autoconf 
- [x] libcurl4-openssl-dev
- [x] cmake 
- [x] libsigc++-2.0-dev

Additonal Packages

- [x] libtool-bin
- [x] unzip
- [x] libssl-dev
- [x] gfortran-4.8

Changes

RTKBit Deps:
* update Makefile to use java 8
* add JAVA_HOME variable

ZooKeeper install:
* Change build.xml to use new maven url 
* Change ivy config to use https

RTBkit make:
* Added the below to Makefile
* CFLAGS +=  -Wno-unused-function
* CFLAGS +=  -Wno-error-unused-function
* appended CXXFLAGS += -Wno-error-unused-function -Wno-unused-function

GCC version:
* install gcc4.8
* update alternatives sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-4.8 10
* update alternatives sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.8 10

Add math.h and std:: prefix to isnan() calls to the following
*  ./jml/boosting/naive_bayes.cc
*  ./jml/stats/distribution_ops.h

