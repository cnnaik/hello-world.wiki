# Building Jenkins

Below versions of Jenkins are available in respective distributions at the time of creation of these build instructions:   
* Ubuntu (16.04, 18.04) have `2.107.3`

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._

The binary for Jenkins latest version is available and can be downloaded from [here](https://jenkins.io/download/). Below dependencies need to be installed to use generic [war](http://mirrors.jenkins.io/war/latest/jenkins.war) package.

*	RHEL 6.9
	
	* With IBM SDK 
		```
		sudo yum install -y java-1.8.0-ibm java-1.8.0-ibm-devel tar wget 
		```
	
*	RHEL (7.3, 7.4, 7.5)
	
	* With IBM SDK 
		```
		sudo yum install -y java-1.8.0-ibm java-1.8.0-ibm-devel tar wget 
		```
		
	* With OpenJDK 
		```
		sudo yum install -y java-1.8.0-openjdk-devel tar wget 
		```
		
	* With AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9) 
		```
		sudo yum install -y tar wget curl 
		```
		
		* Download and install AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8-openj9#s390x_linux).
		
*	SLES 11 SP4
	
	* With IBM SDK 
		``` 
		sudo zypper install -y tar wget dejavu wget-openssl1

		```
        
        * To install IBM Java 8, download IBM Java 8 sdk binary from [IBM Java 8](https://developer.ibm.com/javasdk/downloads/sdk8/) and follow the instructions as per given in the link.

	
*	SLES (12 SP3)
	
	* With IBM SDK 
	
		```
		sudo zypper install -y java-1_8_0-ibm java-1_8_0-ibm-devel tar wget tar dejavu-fonts 
		```
		
	* WIth OpenJDK 
	
		```
		sudo zypper install -y java-1_8_0-openjdk-devel java-1_8_0-openjdk tar wget tar dejavu-fonts 
		```
		
	* WIth AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9)
	
		```
		sudo zypper install -y curl tar wget tar dejavu-fonts 
		```	
		* Download and install AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8-openj9#s390x_linux).

*	Ubuntu (16.04, 18.04)
	
	```
    sudo apt-get update && sudo apt-get install -y wget openjdk-8-jdk 
	
	```

		
* #### Set environment variables
	```
    export JAVA_HOME=<path to Java installation directory> 
    export PATH=$JAVA_HOME/bin:$PATH
	```

* #### Start Jenkins server
	```
    java -jar jenkins.war	
	```
	

**_Note:_** _Open http://<ip_address>:8080 in your browser to access Web UI._	

		   
### References:
https://github.com/jenkinsci/jenkins.git

https://jenkins.io/doc/book/installing/#war-file
