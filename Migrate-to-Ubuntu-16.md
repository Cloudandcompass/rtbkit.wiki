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
- [x] g++ 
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

Changes

`install_zookeeper:`
	`cd zookeeper && (ulimit -v unlimited; JAVA_HOME=/usr/lib/jvm/java-7-openjdk-amd64/ ant compile) && cd src/c && autoreconf -if && ./configure --prefix $(TARGET) && make -j$(JOBS) -k install && make doxygen-doc && rm -f ~/local/bin/zookeeper && cd ../.. && ln -s `pwd` ~/local/bin/zookeeper`
