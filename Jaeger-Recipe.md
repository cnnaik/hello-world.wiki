## Building jaeger

The instructions provided below specify the steps to build [Jaeger](http://www.ansible.com/) version 1.6.0 on Linux on IBM Z for the following distributions:
* RHEL (7.3, 7.4, 7.5)
* SLES (11 SP4, 12 SP2, 12 SP3)
* Ubuntu (16.04, 18.04)

_**General Notes:**_ 	 
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

## Step 1: Building and Installing Jaeger

#### 1.1) Install dependencies  

* RHEL (7.3, 7.4, 7.5)

   ```shell
    sudo yum install -y git make wget
   ```
   
* SLES (12 SP3)
   ```shell
    sudo zypper install -y git make wget
   ```

* Ubunutu (16.04, 18.04)
   ```shell
    sudo apt-get update && sudo apt-get install -y git make  wget
   ```

* Install Go 

  Follow the [Go build instructions](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go) to install Golang. 


    *  Build curl
       ```bash	
		cd /source_root/
		git clone git://github.com/curl/curl.git
		cd curl
		git checkout curl-7_52_1
		./buildconf 
		./configure --prefix=/usr/local --with-ssl --disable-shared
		make && sudo make install
		export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib64
		export PATH=/usr/local/bin:$PATH
         ```
    *  Generate ca-bundle.crt for curl
       ```bash	
		echo insecure >> $HOME/.curlrc
		wget https://raw.githubusercontent.com/curl/curl/curl-7_53_0/lib/mk-ca-bundle.pl
		perl mk-ca-bundle.pl -k
		export SSL_CERT_FILE=`pwd`/ca-bundle.crt
		rm  $HOME/.curlrc
         ```
  	*  Set the Environment variables
	   ```bash
	    export LDFLAGS="-L/usr/local/lib/"
        export LD_LIBRARY_PATH="/usr/local/lib/"
        export CPPFLAGS="-I/usr/local/include -I/usr/local/include/openssl"
		 ```
		 
*  Install Python 2.7.14 (RHEL and SLES)
   
    Python >2.6 is required for build and tests. But upgrading Python on RHEL breaks system tools like yum. So we will install Python 2.7.14 from source in `/usr/local`. Instructions for building Python can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Python-2.7.x).
    After installing Python in /usr/local, set the newly installed Python as default.
   
    ```
    export PATH=/usr/local/bin:$PATH
    sudo /usr/sbin/update-alternatives --install /usr/bin/python python /usr/local/bin/python 10
    sudo /usr/sbin/update-alternatives --display python
    python -V
    ``` 
	

#### 1.2) In order to install certain Python modules for Ansible later on, *pip* is required:
   
* RHEL 
   ```bash
    sudo env PATH=$PATH python -m ensurepip
    sudo env PATH=$PATH pip install --upgrade pip
   ```	        

* SLES 
   ```shell   
    sudo python -m ensurepip
    sudo python -m pip install --upgrade pip
   ```   
		
#### 1.3) Clone the latest stable Ansible 2.5.0 GitHub source tree:

 ```shell
       cd /<source_root>/
       git clone git://github.com/ansible/ansible.git
       cd /<source_root>/ansible
       git checkout v2.5.0
 ```
 
#### 1.4) Setup the environment and get Ansible modules:
 ```shell
       source ./hacking/env-setup
       git submodule update --init --recursive
       source ./hacking/env-setup -q
 ```
 
#### 1.5) Ansible uses the following Python modules which need to be installed:

* RHEL 
   
   ```shell
      sudo env PATH=$PATH python -m pip install paramiko PyYAML jinja2 httplib2 passlib nose mock mercurial six patch django==1.11.7 call coverage coveralls funcsigs cryptography==2.0.3 pycrypto boto3 botocore readline  pytest-xdist pytest-mock boto redis s3 placebo netaddr pyVmomi xmljson f5-sdk packaging
   ```
   
*  SLES 

   ```shell
      sudo pip install -U cffi>=1.7 # SLES 11 SP4
	  sudo python -m pip install paramiko PyYAML jinja2 httplib2 passlib nose mock mercurial six patch django==1.11.7 call coverage coveralls funcsigs cryptography==2.0.3 boto3 botocore boto redis readline  pytest-xdist pytest-mock python-memcached pycrypto s3 placebo netaddr pyVmomi f5-sdk packaging pyasn1 # SLES (11-SP4, 12-SP2, 12-SP3)
   ```
    
## Step 2: Installation

#### 2.1) Run this command

* RHEL 

   ```shell 
      sudo env PATH=$PATH make install
   ```
   
*  SLES 
   
   ```shell 
      sudo make install 
   ```
   
## Step 3: Testing (Optional)

#### 3.1) Run the following command in ansible/ main directory

 ```shell                
       make tests 
 ```


## References
https://github.com/ansible/ansible
