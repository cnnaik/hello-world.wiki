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
		
#### 1.2) Clone the latest stable Jaeger 1.6.0 GitHub source tree:

 ```shell
       cd /<source_root>/
       export GOPATH=`pwd`
       mkdir -p $GOPATH/src/github.com/jaegertracing
       cd $GOPATH/src/github.com/jaegertracing
       git clone https://github.com/jaegertracing/jaeger.git
       cd jaeger/
       git checkout v1.6.0

 ```
 
#### 1.3) Install glide and get Jaeger modules:
 ```shell
       export PATH=$GOPATH/bin:$PATH
       make install-glide
       git submodule update --init --recursive
 ```
 
## Step 2: Installation

#### 2.1) Run this command
   
   ```shell 
      glide install
   ```
   
## Step 3: Testing (Optional)

#### 3.1) Make changes to the Makefile
  ```diff
@@ -29,7 +29,7 @@ ALL_SRC := $(shell find . -name "*.go" | \
 # ALL_PKGS is used with 'go cover'
 ALL_PKGS := $(shell go list $(sort $(dir $(ALL_SRC))))

-RACE=-race
+RACE=
 GOTEST=go test -v $(RACE)
 GOLINT=golint
 GOVET=go vet
@@ -385,4 +385,4 @@ proto-install:
                ./vendor/github.com/grpc-ecosystem/grpc-gateway/protoc-gen-grpc-gateway \
                ./vendor/github.com/grpc-ecosystem/grpc-gateway/protoc-gen-swagger
                # ./vendor/github.com/mwitkow/go-proto-validators/protoc-gen-govalidators \
-               # ./vendor/github.com/rakyll/statik
\ No newline at end of file
+               # ./vendor/github.com/rakyll/statik
   ```
#### 3.2) Modify Makefile 
 ```shell                
       make tests 
 ```
## Step 4: Verification

#### 4.1) Modify Makefile 
 ```shell                
       make tests 


## References
https: