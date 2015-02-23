We are releasing a new dependency repo which is rtbkit-deps. It is a trimmed down version of platform-deps, and includes updates to boost and snappy.

We tested this release on:

* [Ubuntu 12.04.2 LTS (Precise Pangolin)](http://releases.ubuntu.com/precise/) **64-bit** and compiled with **gcc 4.6**.
* [Ubuntu 14.04.1 LTS (Trusty Tahr)] (http://releases.ubuntu.com/trusty/) **64-bit** and compiled with **gcc 4.8**.

An Ubuntu 14.04 AMI (ami-c6d485ae) is available in US East(N. Virginia).

### Machine Setup

You should run the following command to ensure you have all of the required dependencies which can be installed via apt:

<pre>$ sudo apt-get install linux-tools-generic libbz2-dev python-dev scons\
                       libtool liblzma-dev libblas-dev make automake \
                       ccache ant openjdk-7-jdk libcppunit-dev doxygen \
                       libcrypto++-dev libACE-dev gfortran liblapack-dev \
                       liblzma-dev libevent-dev libssh2-1-dev libicu-dev \
                       g++ google-perftools libgoogle-perftools-dev \
                       zlib1g-dev git pkg-config valgrind autoconf
</pre>

### Environment Variables

Add the following to your ~/.profile and/or whatever your shell requires for the equivalent effect:

<pre>
# Add local directory for libraries, etc
mkdir -p $HOME/local/bin
PATH="$HOME/local/bin:$PATH"
 
mkdir -p $HOME/local/lib
export LD_LIBRARY_PATH="$HOME/local/lib:$LD_LIBRARY_PATH"
 
export PKG_CONFIG_PATH="$HOME/local/lib/pkgconfig/:$HOME/local/lib/pkg-config/"
</pre>

Then run this command to apply changes:
<pre>
$ source ~/.profile
</pre>

To see if your environment is properly setup run:
<pre>
$ env | grep PATH
</pre>

Make sure you get an output similar to this:
<pre>
LD_LIBRARY_PATH=/home/rtbkit/local/lib:
PATH=/home/rtbkit/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games
PKG_CONFIG_PATH=/home/rtbkit/local/lib/pkgconfig/:/home/rtbkit/local/lib/pkg-config/
</pre>

## RTBkit-deps

You should now be ready to install the [rtbkit-deps](https://github.com/rtbkit/rtbkit-deps):

<pre>
$ git clone https://github.com/rtbkit/rtbkit-deps.git
$ cd rtbkit-deps
$ git submodule update --init
</pre>

**Ubuntu 12** You may choose if you want nodejs enabled `NODEJS_ENABLED=1` or disabled `NODEJS_ENABLED=0`.

**Ubuntu 14** You will have to disable nodejs `NODEJS_ENABLED=0`.

<pre>
$ make all NODEJS_ENABLED=0
</pre>

To speed up compilation times you should **not** use the `-jX` argument on make, but instead give it `JOBS=X`.


### Building RTBkit

Now you're ready to build RTBkit.

<pre>
$ sudo su - rtbkit
$ git clone https://github.com/rtbkit/rtbkit.git
$ cd rtbkit
$ cp jml-build/sample.local.mk local.mk
</pre>

If you are compiling on **Ubuntu14** you need to change branches to use the ubuntu14 branch of rtbkit:
<pre>
$ git checkout ubuntu14
</pre>

Again here you will have to use the NODEJS_ENABLED flag depending on which OS you're building.

**Ubuntu 12** you may choose either `NODEJS_ENABLED=1` or `NODEJS_ENABLED=0`
<pre>
$ make dependencies NODEJS_ENABLED=1
$ make compile NODEJS_ENABLED=1
$ make test
</pre>

**Ubuntu 14** you will have to use `NODEJS_ENABLED=0`
<pre>
$ make compile NODEJS_ENABLED=0
$ make test
</pre>

For the test suite to pass it is currently required that you do not have a `bootstrap.json` in your project root and that you do not try to run `make test` in parallel mode (`-jX` option).

Note that make should be invoked from the root directory of RTBKit.