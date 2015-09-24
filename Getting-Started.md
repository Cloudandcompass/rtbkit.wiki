This guide will show you how to set up a machine and user environment to build RTBkit and run a demo program.

There are three levels of setup: 

1. you need to have a machine with all the right packages installed
1. you need to install some packages within a user's home directory
1. you need to build RTBkit.

## 1) Machine-level Setup

**Important note: if you are using Amazon instances for this, please do not use a Micro instance, as it will have insufficient RAM to compile. Amazon Small instances should be sufficient to build RTBKit. To run RTBKit or its tests, you'll need at least a xlarge instance.**

This step and the next one (user-level setup) can be skipped by launching an Amazon instance based on **ami-7b531a12** available in the **US East (N. Virginia)** region: the right packages are installed and the user-level setup has already been done for the _rtbkit_ user. Note that the last up to date AMI is dated 2013-09-11. NOTE: This AMI doesn't employ the more recent EC2 HVM instance type and doesn't use the more recent option of SSD-backed EBS volumes, making it appropriate for development but less appropriate for production at anything above low qps.

RTBkit was developed and is tested to run on [Ubuntu 12.04.2 LTS (Precise Pangolin)](http://releases.ubuntu.com/precise/) **64-bit** and to be compiled with **gcc 4.6**. Note that a 64-bit system is currently required because of the 4GB memory limit of 32-bit systems. 

Make sure you have at least 16GB of disk for building from the source. Also, your CPU should have support for SSE4.2 as it greatly improves performance. 

You should run the following command to ensure you have all of the required dependencies which can be installed via apt:

<pre>$ sudo apt-get install git-core g++ libbz2-dev \
liblzma-dev libcrypto++-dev libpqxx3-dev scons libicu-dev \
strace emacs ccache make gdb time automake libtool autoconf \
bash-completion google-perftools libgoogle-perftools-dev \
valgrind libACE-dev gfortran linux-tools uuid-dev liblapack-dev \
libblas-dev libevent-dev flex bison pkg-config python-dev \
python-numpy python-numpy-dev python-matplotlib libcppunit-dev \
python-setuptools ant openjdk-7-jdk doxygen \
libfreetype6-dev libpng-dev python-tk tk-dev python-virtualenv \
sshfs rake ipmitool mm-common libsigc++-2.0-dev \
libcairo2-dev libcairomm-1.0-dev libsasl2-dev cmake
</pre>

Followed by this command to remove system packages that are known to cause problems with platform-deps:

<pre>
$ sudo apt-get purge libcurl4-openssl-dev
</pre>

## 2) User-level Setup

This setup needs to be done for the user which will be used to compile/run RTBkit. You should **never** use the root user to run RTBkit and therefore, should do the whole setup with the user you intend to run with.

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

Since Ubuntu 9.04 Jaunty Jackalope, LD_LIBRARY_PATH cannot be set in $HOME/.profile, /etc/profile, nor /etc/environment files. You may use /etc/ld.so.conf.d/*.conf configuration files.  

Or, add LD_LIBRARY_PATH in the ~/.profile as the above.  Open /etc/X11/Xsession.options, change the code of use-ssh-agent to no-use-ssh-agent, then log out and in.

### platform-deps

You'll need to install a bunch of dependencies which are wrapped up in the [Datacratic platform-deps repo](https://github.com/datacratic/platform-deps):

<pre>
$ git clone https://github.com/datacratic/platform-deps.git
$ cd platform-deps
$ git submodule update --init
$ make all
</pre>

If you have trouble compiling these dependencies, you may find some help in the [platform-deps README](https://github.com/datacratic/platform-deps/blob/master/README.md). One known issue is that it takes a fair bit of memory to compile these dependencies depending on how much parallelization you use with `make`. Another known issue is the use of sse4.2 instructions when building cityhash which can sometimes result in illegal instructions being raised when used on migrated VMs.

Note that in an initial build you should **not** use the `-jX` option. Even if this takes quite a bit of time, the different submodules need to be compiled in sequence.

## 3) Building RTBkit

Now you're ready to build RTBkit proper, logged in as the user for which the above "user-level setup" has been performed. If you are using the pre-built AMI mentioned at the top of this page, the user is _rtbkit_.

<pre>
$ sudo su - rtbkit
$ git clone https://github.com/rtbkit/rtbkit.git
$ cd rtbkit
$ cp jml-build/sample.local.mk local.mk
$ make dependencies
$ make compile
$ make test
</pre>

For the test suite to pass it is currently required that you do not have a `bootstrap.json` in your project root and that you do not try to run `make test` in parallel mode (`-jX` option).

Note that make should be invoked from the root directory of RTBKit.

## Now what?

The best entry-points into the RTBkit source are in the /examples directory, especially the rtbkit_integration_test, which can be run with `make rtbkit_integration_test`

Also, some of those example components are used by the [[Demo Stack]] that provides a simple runnable RTB stack using a synthetic exchange.