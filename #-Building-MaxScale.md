# Building MaxScale

The instructions provided below specify the steps to build MaxScale version 2.2 on Linux on IBM Z for following distributions:
* RHEL (7.1, 7.2, 7.3, 7.4)
* SLES (12, 12 SP1, 12 SP2, 12 SP3)
* Ubuntu (16.04, 17.04, 17.10)

_**General Notes:**_      
* _When following the steps below, please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

### 1. Install the Build Dependencies

* RHEL (7.1)

         sudo yum install flex bison gcc gcc-c++ cmake perl libtool openssl-devel libaio-devel git-core wget tar coreutils 
		 sqlite-devel.s390 sqlite-devel.s390x sqlite.s390x tcl tcl-devel libuuid-devel libgcrypt-devel make ncurses-devel  
         libcurl-devel mariadb-devel mariadb-embedded-devel lua-static.s390 lua-static.s390x lua-devel.s390x  
		 pam-devel.s390x pam.s390x  pam-devel.s390 redhat-lsb.s390x gnutls.s390x valgrind libedit-devel doxygen.s390x 
		 
         sudo ln -s /usr/lib64/libgnutls.so.28 /usr/lib64/libgnutls.so

* RHEL (7.2, 7.3, 7.4)

         sudo yum install flex bison gcc gcc-c++ cmake perl libtool openssl-devel libaio-devel git-core wget tar coreutils          sqlite-devel.s390 sqlite-devel.s390x sqlite.s390x tcl tcl-devel libuuid-devel libgcrypt-devel make ncurses-devel 
         libcurl-devel mariadb-devel mariadb-embedded-devel lua-static.s390 lua-static.s390x lua-devel.s390x  
         pam-devel.s390x pam.s390x pam-devel.s390 pam-devel.s390x redhat-lsb.s390x gnutls-devel.s390x valgrind libedit.s390x  doxygen.s390x

*  SLES (12, 12 SP1, 12 SP2, 12 SP3)

         sudo zypper install gcc gcc-c++ bison flex cmake perl libtool openssl-devel libaio-devel git-core libtcmalloc4 
         libvmmalloc1 libmysqlclient18-32bit libmysqlclient18 mariadb-client mariadb-tools wget tar vim coreutils 
         plotutils sqlite3-devel sqlite3 sqlite2-devel sqlite2 libsqlite3-0 tcl tcl-devel libuuid-devel  libuuid-devel-static 
         libgnutls-openssl-devel libgnutls-devel libgcrypt-devel  valgrind pam-devel doxygen libedit-devel 
		
* Ubuntu (16.04)

         sudo apt-get install -y gcc bison flex cmake perl libtool openssl libaio-dev git-core wget tar vim coreutils 
         plotutils libc6 libssl-dev sqlite3 libmysqlclient20 libmysqlclient-dev pandoc mariadb-client libmariadb2 
         libmariadbd-dev librabbitmq-dev valgrind  libsqlite3-dev libsqlite3-0 tcl tcl-dev libuuid-perl libgnutls-dev 
         libgnutls-openssl27 libgcrypt11-dev libdmalloc-dev libdmalloc5 libjemalloc-dev uuid uuid-dev libeditline-dev doxygen libedit-dev libpam0g-dev libpam-modules

* Ubuntu (17.04)
                
         sudo apt-get install -y gcc bison flex cmake perl libtool openssl libaio-dev git-core wget tar vim coreutils 
         plotutils libc6 libssl-dev sqlite3 libmysqlclient20 libmysqlclient-dev pandoc  librabbitmq-dev valgrind  
         libsqlite3-dev libsqlite3-0 tcl tcl-dev libuuid-perl libgnutls-openssl27 libgnutls28-dev libgcrypt11-dev 
         libdmalloc-dev libdmalloc5 libjemalloc-dev uuid uuid-dev libeditline-dev doxygen libedit-dev libpam0g-dev libpam-modules

* Ubuntu (17.10)
                
         sudo apt-get install -y gcc bison flex cmake perl libtool openssl libaio-dev git-core wget tar vim coreutils 
         plotutils libc6 libssl-dev sqlite3 libmysqlclient20 libmysqlclient-dev pandoc  librabbitmq-dev valgrind  
         libsqlite3-dev libsqlite3-0 tcl tcl-dev libuuid-perl libgnutls-openssl27 libgnutls28-dev libgcrypt11-dev 
         libdmalloc-dev libdmalloc5 libjemalloc-dev uuid uuid-dev libeditline-dev doxygen libedit-dev libpam0g-dev libpam-modules

### 2. Build CMake from Source (Only for RHEL 7.1, 7.2, 7.3, 7.4)

* Building MaxScale on RHEL 7.1, 7.2, 7.3, 7.4 needs newer version of CMake - Run the following commands to build 
        and install CMake 3.3.0 

            cd /<source_root>/
            wget http://www.cmake.org/files/v3.3/cmake-3.3.0.tar.gz
            tar xzf cmake-3.3.0.tar.gz
            cd cmake-3.3.0
            export CXX=/usr/bin/g++
            ./bootstrap --prefix=/usr
            gmake
            sudo gmake install

### 3. Build and install MaxScale

####   3.1 Get MaxScale source code 
           cd /<source_root>/
           git clone https://github.com/mariadb-corporation/MaxScale.git
           cd MaxScale
           git checkout 2.2
		   
*   Only for Ubuntu 17.10 make the following change in file MaxScale/server/modules/routing/binlogrouter/blr_slave.c :

		@@ -1051,7 +1051,7 @@ static int
		 blr_slave_send_master_status(ROUTER_INSTANCE *router, ROUTER_SLAVE *slave)
		 {
			 GWBUF *pkt;
		-    char file[40];
		+    char file[512];
			 char position[40];
			 uint8_t *ptr;
			 int len, file_len;


*   Only for RHEL (7.1, 7.2, 7.3, 7.4), SLES (12, 12 SP1, 12 SP2) & Ubuntu (16.04, 17.04, 17.10) run following command:

            cd /<source_root>/MaxScale/pcre2
            ./configure --without-pcre2-jit
                                
####   3.2 Build and install MaxScale

	        cd <source_root>/MaxScale
	        mkdir build  && cd build
	        cmake  -DBUILD_TESTS=Y ..
             make
             sudo make install

### 4. Execute MaxScale Test Cases         

         ctest

### 5. Start MaxScale

		 sudo cp maxscale /usr/local/share/maxscale/
		 sudo cp maxscale.conf  /usr/local/share/maxscale/
		 sudo ./postinst
		 sudo ./maxscale start
## References:
https://mariadb.com/kb/en/mariadb-enterprise/mariadb-maxscale-22/