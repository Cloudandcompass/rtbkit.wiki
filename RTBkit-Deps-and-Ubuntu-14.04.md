We are releasing a new dependency repo which is rtbkit-deps. It is a trimmed down version of platform-deps, and includes updates to boost and snappy.

We tested this release on:
[Ubuntu 12.04.2 LTS (Precise Pangolin)](http://releases.ubuntu.com/precise/) **64-bit** and compiled with **gcc 4.6**.
and
[Ubuntu 14.04.1 LTS (Trusty Tahr)] (http://releases.ubuntu.com/trusty/) **64-bit** and compiled with **gcc 4.8**.



You should run the following command to ensure you have all of the required dependencies which can be installed via apt:

<pre>$ sudo apt-get install linux-tools-generic libbz2-dev python-dev autoconf libtool \
                       ccache ant openjdk-7-jdk libcppunit-dev doxygen liblzma-dev \
                       libcrypto++-dev libACE-dev gfortran liblapack-dev libblas-dev \
                       libevent-dev libicu-dev libssh2-1-dev scons g++ make automake \
                       liblzma-dev google-perftools libgoogle-perftools-dev \
                       zlib1g-dev git pkg-config valgrind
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

<pre>
$ source ~/.profile
</pre>
To see if your environment is properly setup, log out and then in, and make sure you get an output similar to this:

<pre>
$ env | grep PATH
LD_LIBRARY_PATH=/home/rtbkit/local/lib:
PATH=/home/rtbkit/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games
PKG_CONFIG_PATH=/home/rtbkit/local/lib/pkgconfig/:/home/rtbkit/local/lib/pkg-config/
</pre>



You should now be ready to install the [Datacratic rtbkit-deps repo](https://github.com/rtbkit/rtbkit-deps):

<pre>
$ git clone https://github.com/rtbkit/rtbkit-deps.git
$ cd rtbkit-deps
$ git submodule update --init
$ make all
</pre>