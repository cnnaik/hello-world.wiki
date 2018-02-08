# Building MariaDB MaxScale

The instructions provided below specify the steps to build [MariaDB MaxScale](https://mariadb.com/kb/en/mariadb-enterprise/mariadb-maxscale-22/) version 2.2.1 on Linux on IBM Z for following distributions:
* RHEL (7.1, 7.2, 7.3, 7.4)
* SLES (12, 12 SP1, 12 SP2, 12 SP3)
* Ubuntu (16.04, 17.10)

_**General Notes:**_      
* _When following the steps below, please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

### 1. Install dependencies

* RHEL 7.1
   ```
   sudo yum install flex bison gcc gcc-c++ cmake perl libtool openssl-devel libaio-devel git-core wget tar coreutils slite-devel.s390 sqlite-devel.s390x sqlite.s390x tcl tcl-devel libuuid-devel libgcrypt-devel make ncurses-devel libcurl-devel mariadb-devel mariadb-embedded-devel lua-static.s390 lua-static.s390x lua-devel.s390x pam-devel.s390x pam.s390x  pam-devel.s390 redhat-lsb.s390x gnutls.s390x valgrind libedit-devel doxygen.s390x 
		 
   sudo ln -s /usr/lib64/libgnutls.so.28 /usr/lib64/libgnutls.so
   ```
* RHEL (7.2, 7.3, 7.4)
   ```
   sudo yum install flex bison gcc gcc-c++ cmake perl libtool openssl-devel libaio-devel git-core wget tar coreutils sqlite-devel.s390 sqlite-devel.s390x sqlite.s390x tcl tcl-devel libuuid-devel libgcrypt-devel make ncurses-devel libcurl-devel mariadb-devel mariadb-embedded-devel lua-static.s390 lua-static.s390x lua-devel.s390x pam-devel.s390x pam.s390x pam-devel.s390 pam-devel.s390x redhat-lsb.s390x gnutls-devel.s390x valgrind libedit.s390x doxygen.s390x
   ```
   
*  SLES (12, 12 SP1, 12 SP2, 12 SP3)
   ```
   sudo zypper install gcc gcc-c++ bison flex cmake perl libtool openssl-devel libaio-devel git-core libmysqlclient18-32bit libmysqlclient18 mariadb-client mariadb-tools wget tar vim coreutils plotutils sqlite3-devel sqlite3 sqlite2-devel sqlite2 libsqlite3-0 tcl tcl-devel libuuid-devel libgnutls-openssl-devel libgnutls-devel libgcrypt-devel valgrind pam-devel doxygen libedit-devel 
   ```
		
* Ubuntu 16.04
   ```
   sudo apt-get update
   sudo apt-get install -y gcc bison flex cmake perl libtool openssl libaio-dev git-core wget tar vim coreutils plotutils libc6 libssl-dev sqlite3 libmysqlclient20 libmysqlclient-dev pandoc mariadb-client libmariadb2 libmariadbd-dev librabbitmq-dev valgrind  libsqlite3-dev libsqlite3-0 tcl tcl-dev libuuid-perl libgnutls-dev libgnutls-openssl27 libgcrypt11-dev libdmalloc-dev libdmalloc5 libjemalloc-dev uuid uuid-dev libeditline-dev doxygen libedit-dev libpam0g-dev libpam-modules
   ```

* Ubuntu 17.10
   ```
   sudo apt-get update
   sudo apt-get install -y gcc bison flex cmake perl libtool openssl libaio-dev git-core wget tar vim coreutils plotutils libc6 libssl-dev sqlite3 libmysqlclient20 libmysqlclient-dev pandoc librabbitmq-dev valgrind libsqlite3-dev libsqlite3-0 tcl tcl-dev libuuid-perl libgnutls-openssl27 libgnutls28-dev libgcrypt11-dev libdmalloc-dev libdmalloc5 libjemalloc-dev uuid uuid-dev libeditline-dev doxygen libedit-dev libpam0g-dev libpam-modules
   ```
### 2. Install CMake 3.3.0 (Only for RHEL 7.1, 7.2, 7.3, 7.4)
 ```shell
 cd /<source_root>/
 wget http://www.cmake.org/files/v3.3/cmake-3.3.0.tar.gz
 tar xzf cmake-3.3.0.tar.gz
 cd cmake-3.3.0
 export CXX=/usr/bin/g++
 ./bootstrap --prefix=/usr
 gmake
 sudo gmake install
 ```        

### 3. Build and install MariaDB MaxScale

 * Download MariaDB MaxScale source code
     ```bash
     cd /<source_root>/
     git clone https://github.com/mariadb-corporation/MaxScale.git
     cd MaxScale
     git checkout maxscale-2.2.1
     export CFLAGS=-fsigned-char
     ```

 * Make changes to `/<source_root>/MaxScale/server/modules/authenticator/MySQLAuth/mysql_auth.c`
     ```diff
     @@ -418,6 +418,10 @@ mysql_auth_set_client_data(
                  /* One byte of packet is the length of authentication token */
                  memcpy(&client_data->auth_token_len,
                              client_auth_packet + packet_length_used, 1);
     +            /*swap memory for auth token length to read it in big endian order on bigendian platforms*/
     +            #if defined(__BIG_ENDIAN) && __BYTE_ORDER == __BIG_ENDIAN
     +                 client_data->auth_token_len = le32toh(client_data->auth_token_len);
     +            #endif
     
                  if (client_auth_packet_size >
                      (packet_length_used + client_data->auth_token_len))
     ```
 * Make changes to `/<source_root>/MaxScale/server/modules/routing/binlogrouter/blr_slave.c` (Only for **Ubuntu 17.10**)
     ```diff
     @@ -1051,8 +1051,8 @@ static int
     blr_slave_send_master_status(ROUTER_INSTANCE *router, ROUTER_SLAVE *slave)
     {
          GWBUF *pkt;
     -    char file[40];
     -    char position[40];
     +    char file[BINLOG_FNAMELEN + 1];
     +    char position[BINLOG_FNAMELEN + 1];
          uint8_t *ptr;
          int len, file_len;
     
     @@ -1069,10 +1069,10 @@ blr_slave_send_master_status(ROUTER_INSTANCE *router, ROUTER_SLAVE *slave)
                                   BLR_TYPE_STRING, 40, 6);
          blr_slave_send_eof(router, slave, 7);
     
     -    sprintf(file, "%s", router->binlog_name);
     +    snprintf(file, sizeof(file), "%s", router->binlog_name);
          file_len = strlen(file);
     
     -    sprintf(position, "%lu", router->binlog_position);
     +    snprintf(position, sizeof(position), "%lu", router->binlog_position);
     
          len = MYSQL_HEADER_LEN + 1 + file_len + strlen(position) + 1 + 3;
          if ((pkt = gwbuf_alloc(len)) == NULL)
     
     ```

 * Build MariaDB MaxScale  
     ```bash
     cd /<source_root>/MaxScale/pcre2
     ./configure --without-pcre2-jit
     cd /<source_root>/MaxScale/
     mkdir build && cd build
     cmake -DBUILD_TESTS=Y ..
     make
     sudo make install
     ```  

### 4. Run Testcases (Optional)         

```shell
 cd /<source_root>/MaxScale/build
 ctest 
 ```          
		  
### 5. Start MariaDB MaxScale
 ```shell
 cd /<source_root>/MaxScale/build
 sudo cp maxscale /usr/local/share/maxscale/
 sudo cp maxscale.conf /usr/local/share/maxscale/
 sudo ./postinst
 sudo /usr/local/bin/maxscale --user=maxscale
 ```	
	 
## References:
[MariaDB MaxScale 2.2](https://mariadb.com/kb/en/mariadb-enterprise/mariadb-maxscale-22/) 
