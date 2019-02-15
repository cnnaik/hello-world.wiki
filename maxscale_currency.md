# Building MariaDB MaxScale 

The instructions provided below specify the steps to build [MariaDB MaxScale](https://mariadb.com/kb/en/mariadb-enterprise/maxscale/) version 2.3.3 on Linux on IBM Z for following distributions:
* RHEL (7.4, 7.5, 7.6)
* SLES (12 SP3, 15)
* Ubuntu (16.04, 18.04)

_**General Notes:**_      
* _When following the steps below, please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

### 1. Install dependencies

* RHEL (7.4, 7.5, 7.6)
   ```
   sudo yum install -y flex bison gcc gcc-c++ cmake perl libtool openssl-devel libaio-devel git-core wget tar coreutils sqlite-devel.s390 sqlite-devel.s390x sqlite.s390x tcl tcl-devel libuuid-devel libgcrypt-devel make ncurses-devel libcurl-devel mariadb-devel mariadb-embedded-devel lua-static.s390 lua-static.s390x lua-devel.s390x pam-devel.s390x pam.s390x pam-devel.s390 pam-devel.s390x redhat-lsb.s390x gnutls-devel.s390x valgrind libedit.s390x doxygen.s390x patch python
   ```
   
*  SLES 12 SP3
   ```
   sudo zypper install -y gcc gcc-c++ bison flex cmake perl libtool openssl-devel libaio-devel git-core libmysqlclient18-32bit libmysqlclient18 mariadb-client mariadb-tools wget tar vim coreutils plotutils sqlite3-devel sqlite3 sqlite2-devel sqlite2 libsqlite3-0 tcl tcl-devel libuuid-devel libgnutls-openssl-devel libgnutls-devel libgcrypt-devel valgrind pam-devel doxygen libedit-devel patch curl python
   ```

*  SLES 15
   ```
   sudo zypper install -y gcc gcc-c++ bison flex cmake perl libtool openssl-devel libaio-devel git-core mariadb libmariadb-devel mariadb-client mariadb-tools wget tar vim coreutils sqlite3-devel sqlite3 libsqlite3-0 tcl tcl-devel libuuid-devel libgnutls-devel libopenssl-devel libgcrypt-devel valgrind pam-devel doxygen libedit-devel patch curl python
   ```
* Ubuntu 16.04
   ```
   sudo apt-get update
   sudo apt-get install -y gcc bison flex cmake perl libtool openssl libaio-dev git-core wget tar vim coreutils plotutils libc6 libssl-dev sqlite3 libmysqlclient20 libmysqlclient-dev pandoc mariadb-client libmariadb2 libmariadbd-dev librabbitmq-dev valgrind  libsqlite3-dev libsqlite3-0 tcl tcl-dev libuuid-perl libgnutls-dev libgnutls-openssl27 libgcrypt11-dev libdmalloc-dev libdmalloc5 libjemalloc-dev uuid uuid-dev libeditline-dev doxygen libedit-dev libpam0g-dev libpam-modules curl patch python
   ```
* Ubuntu 18.04
   ```
   sudo apt-get update
   sudo apt-get install -y gcc bison flex cmake perl libtool openssl libaio-dev git wget tar vim coreutils plotutils libc6 libssl-dev sqlite3 libmysqlclient20 pandoc mariadb-client libmariadb3 libmariadbd-dev librabbitmq-dev valgrind libsqlite3-dev libsqlite3-0 tcl tcl-dev libuuid-perl libcurl4-gnutls-dev libgnutls-openssl27 libgcrypt11-dev libdmalloc-dev libdmalloc5 libjemalloc-dev uuid uuid-dev libeditline-dev doxygen libedit-dev libpam0g-dev libpam-modules libmariadbclient-dev curl patch python
   ```
### 2. Build and install MariaDB MaxScale

 * Download MariaDB MaxScale source code
     ```bash
     cd /<source_root>/
     git clone https://github.com/mariadb-corporation/MaxScale.git
     cd MaxScale
     git checkout maxscale-2.3.3
     export CFLAGS=-fsigned-char
     ```

 * Create a patch file `/<source_root>/MaxScale/patch_install.diff` with the following contents: _**(Only for Ubuntu and SLES)**_
     ```diff
     --- BUILD/install_build_deps_old.sh     2019-01-28 07:43:00.547920625 +0000
     +++ BUILD/install_build_deps.sh 2019-01-28 07:44:01.107920625 +0000
     @@ -111,12 +111,12 @@
      fi

      # cmake
     -wget -q http://max-tst-01.mariadb.com/ci-repository/cmake-3.7.1-Linux-x86_64.tar.gz --no-check-certificate
     -if [ $? != 0 ] ; then
     -    echo "CMake can not be downloaded from Maxscale build server, trying from cmake.org"
     -    wget -q https://cmake.org/files/v3.7/cmake-3.7.1-Linux-x86_64.tar.gz --no-check-certificate
     -fi
     -sudo tar xzf cmake-3.7.1-Linux-x86_64.tar.gz -C /usr/ --strip-components=1
     +#wget -q http://max-tst-01.mariadb.com/ci-repository/cmake-3.7.1-Linux-x86_64.tar.gz --no-check-certificate
     +#if [ $? != 0 ] ; then
     +#    echo "CMake can not be downloaded from Maxscale build server, trying from cmake.org"
     +#    wget -q https://cmake.org/files/v3.7/cmake-3.7.1-Linux-x86_64.tar.gz --no-check-certificate
     +#fi
     +#sudo tar xzf cmake-3.7.1-Linux-x86_64.tar.gz -C /usr/ --strip-components=1

      cmake_version=`cmake --version | grep "cmake version" | awk '{ print $3 }'`
      if [ "`echo -e "3.7.1\n$cmake_version"|sort -V|head -n 1`" != "3.7.1" ] ; then
     @@ -205,8 +205,8 @@
      sudo make install
      popd

     -wget --quiet https://nodejs.org/dist/v6.11.2/node-v6.11.2-linux-x64.tar.xz
     -tar -axf node-v6.11.2-linux-x64.tar.xz
     -sudo cp -t /usr -r node-v6.11.2-linux-x64/*
     +wget --quiet https://nodejs.org/dist/v6.11.2/node-v6.11.2-linux-s390x.tar.xz
     +tar -axf node-v6.11.2-linux-s390x.tar.xz
     +sudo cp -t /usr -r node-v6.11.2-linux-s390x/*

      sudo rm -rf $tmpdir
      
      ```
     Apply patch using command mention below:
     ```
     patch --ignore-whitespace BUILD/install_build_deps.sh < patch_install.diff
     ```
 * Create a patch file `/<source_root>/MaxScale/patch_install_rhel.diff` with the following contents: _**(Only for RHEL)**_
     ```diff
     --- BUILD/install_build_deps_old.sh     2019-01-29 09:26:47.167054876 +0000
     +++ BUILD/install_build_deps.sh 2019-01-29 09:28:37.467054876 +0000
     @@ -97,26 +97,26 @@

              # Enable it by default
              echo "source /opt/rh/devtoolset-7/enable" >> ~/.bashrc
     -    else
     +    #else
              # Installed for REST API and MaxCtrl unit tests
     -        sudo yum -y install docker epel-release
     -        sudo yum -y install docker-compose
     -        sudo groupadd docker
     -        sudo usermod -a -G docker `whoami`
     -        sudo sed -i 's/--selinux-enabled/--selinux-enabled=false/' /etc/sysconfig/docker
     -        sudo systemctl start docker
     +        #sudo yum -y install docker epel-release
     +        #sudo yum -y install docker-compose
     +        #sudo groupadd docker
     +        #sudo usermod -a -G docker `whoami`
     +        #sudo sed -i 's/--selinux-enabled/--selinux-enabled=false/' /etc/sysconfig/docker
     +        #sudo systemctl start docker
          fi
        fi

      fi

      # cmake
     -wget -q http://max-tst-01.mariadb.com/ci-repository/cmake-3.7.1-Linux-x86_64.tar.gz --no-check-certificate
     -if [ $? != 0 ] ; then
     -    echo "CMake can not be downloaded from Maxscale build server, trying from cmake.org"
     -    wget -q https://cmake.org/files/v3.7/cmake-3.7.1-Linux-x86_64.tar.gz --no-check-certificate
     -fi
     -sudo tar xzf cmake-3.7.1-Linux-x86_64.tar.gz -C /usr/ --strip-components=1
     +#wget -q http://max-tst-01.mariadb.com/ci-repository/cmake-3.7.1-Linux-x86_64.tar.gz --no-check-certificate
     +#if [ $? != 0 ] ; then
     +#    echo "CMake can not be downloaded from Maxscale build server, trying from cmake.org"
     +#    wget -q https://cmake.org/files/v3.7/cmake-3.7.1-Linux-x86_64.tar.gz --no-check-certificate
     +#fi
     +#sudo tar xzf cmake-3.7.1-Linux-x86_64.tar.gz -C /usr/ --strip-components=1

      cmake_version=`cmake --version | grep "cmake version" | awk '{ print $3 }'`
      if [ "`echo -e "3.7.1\n$cmake_version"|sort -V|head -n 1`" != "3.7.1" ] ; then
     @@ -205,8 +205,8 @@
      sudo make install
      popd

     -wget --quiet https://nodejs.org/dist/v6.11.2/node-v6.11.2-linux-x64.tar.xz
     -tar -axf node-v6.11.2-linux-x64.tar.xz
     -sudo cp -t /usr -r node-v6.11.2-linux-x64/*
     +wget --quiet https://nodejs.org/dist/v6.11.2/node-v6.11.2-linux-s390x.tar.xz
     +tar -axf node-v6.11.2-linux-s390x.tar.xz
     +sudo cp -t /usr -r node-v6.11.2-linux-s390x/*

      sudo rm -rf $tmpdir
     ```
     Apply patch using command mention below:
     ```
     patch --ignore-whitespace BUILD/install_build_deps.sh < patch_install_rhel.diff
     ```
     _**Note:** Docker installation is optional. It's only required by the test_rest_api and test_maxctrl targets.Click [here](https://jira.mariadb.org/browse/MXS-2204) for details._


 * Create a patch file `/<source_root>/MaxScale/maxctrl/pkg-fetch_build.diff` with the following contents :
    ```diff
    --- lib-es5/build_old.js        2019-01-28 08:45:14.447920625 +0000
    +++ lib-es5/build.js    2019-01-28 08:45:43.197920625 +0000
    @@ -195,7 +195,7 @@
               case 0:
               args = [];
               cpu = { x86: 'ia32', x64: 'x64',
    -            armv6: 'arm', armv7: 'arm', arm64: 'arm64' }[targetArch];
    +            armv6: 'arm', armv7: 'arm', arm64: 'arm64', s390x: 's390x' }[targetArch];

               args.push('--dest-cpu', cpu);
               // first of all v8_inspector introduces the use
    ```

* Create a patch file `/<source_root>/MaxScale/maxctrl/pkg-fetch_system.diff` with the following contents :
    ```diff
    --- lib-es5/system_old.js       2019-01-28 08:48:19.437920625 +0000
    +++ lib-es5/system.js   2019-01-28 08:49:04.767920625 +0000
    @@ -106,7 +106,7 @@
     }

     function getKnownArchs() {
    -  return ['x64', 'x86', 'armv6', 'armv7', 'arm64'];
    +  return ['x64', 'x86', 'armv6', 'armv7', 'arm64', 's390x'];
     }

     var hostAbi = exports.hostAbi = getHostAbi();
    ```

 * Create a patch file `/<source_root>/MaxScale/patch_maxctrl_build.diff` with the following contents:
      ```diff
      --- build_old.sh        2019-01-31 10:49:56.059810484 +0000
      +++ build.sh    2019-01-24 05:24:56.594663607 +0000
      @@ -19,4 +19,6 @@

       npm install
       npm install pkg@4.3.4
      -node_modules/pkg/lib-es5/bin.js -t node6-linux-x64 .
      +patch --ignore-whitespace node_modules/pkg-fetch/lib-es5/build.js  < pkg-fetch_build.diff
      +patch --ignore-whitespace node_modules/pkg-fetch/lib-es5/system.js < pkg-fetch_system.diff
      +node_modules/pkg/lib-es5/bin.js -t node6-linux-s390x .
      ```

      Apply patch using command mentioned below:
      ```
      cd /<source_root>/MaxScale
      patch --ignore-whitespace maxctrl/build.sh < patch_maxctrl_build.diff
      ```

 * Build MariaDB MaxScale  
     _**Note:** Make sure `/usr/local/bin`  is in PATH._  
     ```bash
     cd /<source_root>/
     mkdir build && cd build	 
     ../MaxScale/BUILD/install_build_deps.sh
     cd /<source_root>/MaxScale/pcre2
     ./configure --without-pcre2-jit
     cd /<source_root>/build
     cmake ../MaxScale -DBUILD_TESTS=Y
     make
     sudo make install
     ```  
      
### 3. Run Testcases (Optional)         

 ```shell
 cd /<source_root>/build
 make test
 ```          
		  
### 4. Start MariaDB MaxScale
 ```shell
 cd /<source_root>/build
 sudo cp maxscale /usr/local/share/maxscale/
 sudo cp maxscale.conf /usr/local/share/maxscale/
 sudo ./postinst
 sudo /usr/local/bin/maxscale --user=maxscale
 ```	
	 
## References:
[MariaDB MaxScale](https://mariadb.com/kb/en/mariadb-enterprise/maxscale/) 