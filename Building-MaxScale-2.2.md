# Building MaxScale

The instructions provided below specify the steps to build MaxScale 2.2 on Linux on IBM Z for SLES 12 SP3.

_**General Notes:**_      
* _When following the steps below, please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

### 1. Install the Build Dependencies

   a) RHEL 

   b) SLES 12 SP3
         zypper install gcc gcc-c++ bison flex cmake perl libtool openssl-devel libaio-devel git-core libtcmalloc4 
         libvmmalloc1 libmysqlclient18-32bit libmysqlclient18 mariadb-client mariadb-tools wget tar vim coreutils 
         plotutils sqlite3-devel sqlite3 sqlite2-devel sqlite2libsqlite3-0 tcl tcl-devel libuuid-devel libuuid-devel-
         static libgnutls-openssl-devel libgnutls-devel libgcrypt-devel
	 
   c) Ubuntu 
	 
	 
### 2. Get MaxScale source code 
         git clone https://github.com/mariadb-corporation/MaxScale.git
         cd MaxScale
         git checkout 2.2
	 
### 3. Build the source and install MaxScale
 
         To build MaxScale run the following command
         ```
         cmake  -DBUILD_TESTS=Y ..
         ```
         make
         make install

### 4. Execute MaxScale Test Cases
	
	ctest
	
	```
	