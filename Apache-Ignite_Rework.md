# Building Apache Ignite 

The instructions provided below specify the steps to build Apache Ignite version 2.7.0 on Linux on IBM Z for the following distributions:
* RHEL (7.4, 7.5, 7.6)
* SLES (12 SP3, 15)
* Ubuntu (16.04, 18.04)

_**General Notes:**_   
* _When following the steps below please use a standard permission user unless otherwise specified._     
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

Apache Ignite version 2.7.0 binaries are available and can be downloaded from [here](https://ignite.apache.org/download.cgi#binaries). 
 
### Step 1: Install Java

  * Download and install AdoptOpenJDK 8 from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8&jvmVariant=openj9#s390x_linux)  
      _**Note:** At the time of creation of these build instructions Apache Ignite was verified with AdoptOpenJDK version (build 1.8.0_192-b12_openj9) ._

### Step 2: Build and install gcc 6.3.0 (for RHEL only)
  ```sh
  cd /<source_root>/
  sudo yum install -y wget tar make flex gcc gcc-c++ gcc-devel.s390 binutils-devel bzip2
  wget ftp://gcc.gnu.org/pub/gcc/releases/gcc-6.3.0/gcc-6.3.0.tar.gz  
  tar -xvzf gcc-6.3.0.tar.gz  
  cd gcc-6.3.0/  
  ./contrib/download_prerequisites  

  cd /<source_root>/  
  mkdir gcc_build  
  cd gcc_build/  
../gcc-6.3.0/configure --prefix="/opt/gcc" --enable-shared --with-system-zlib --enable-threads=posix --enable-__cxa_atexit --enable-checking --enable-gnu-indirect-function --enable-languages="c,c++" --disable-bootstrap --disable-multilib
  ```
  _**Note:** By changing the prefix, you can specify a different installation directory. Make sure to use the same directory in below commands_  
   

  ```sh
make  
sudo make install  
export PATH=/opt/gcc/bin:$PATH  
sudo ln -sf /opt/gcc/bin/gcc /usr/bin/gcc
export C_INCLUDE_PATH=/opt/gcc/lib/gcc/s390x-ibm-linux-gnu/6.3.0/include  
export CPLUS_INCLUDE_PATH=/opt/gcc/lib/gcc/s390x-ibm-linux-gnu/6.3.0/include  
sudo ln -sf /opt/gcc/lib64/libstdc++.so.6 /lib64/libstdc++.so.6 
  ```

### Step 3: Start the server  
To start the server, unzip binary to `/<source_root>/` and follow steps given below.   
  ```sh
  export IGNITE_HOME=/<source_root>/apache-ignite-2.7.0-bin
  cd /<source_root>/apache-ignite-2.7.0-bin   
  bin/ignite.sh  
  ```

#### References:
* https://ignite.apache.org/  
* https://github.com/apache/ignite  
* https://apacheignite.readme.io/docs/getting-started  
