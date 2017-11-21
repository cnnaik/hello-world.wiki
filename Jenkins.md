## Overview
* The leading open source automation server, 
* Provides hundreds of plugins to support building, deploying and automating any project.
* Used to automate all sorts of tasks related to building, testing, and deploying software.

## Building Jenkins
1. Create a container with ubuntu:16.04 on x86 Ubuntu VM (Expose a port to run Jenkins on 8080)
2. Build Jenkins to start Jenkins service on this VM - Refer steps from [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Jenkins) for building on Ubuntu
3. In the browser of your system, give the IP_address_VM:exposed_port to run Jenkins
  
   Example : http://10.53.16.34:1111

   This will start the Jenkins server to run the job.

## Install & Configure SSH Plugin on Jenkins
### Installation
1. To install manually, download the latest plugin from <http://mirrors.jenkins-ci.org/plugins/publish-over-ssh/> 
2. Use the Upload Plugin option in the Advanced tab of the Plugin Manager. 

### Configure SSH Server

1. Click “Manage Jenkins”
2. Click “Configure System”
3. Go to “Publish over SSH” section 
4. Enter "Path to key". Use following steps to get the key
   1. Generate the SSH key on host VM

      ssh-keygen -t rsa -C "your_email@example.com"
     
      This command will ask a file name - Enter any file name. Press Enter when asked for passphrase.

      You will get a key in /root/.ssh/ path. This is the path to the key
5. Click “Add” at “SSH Servers”
6. Enter any logical name to “Name”
7. Enter IP Address or Hostname of the server to “Hostname”
8. Enter the user name to login to “Username”
9. Enter any directory to “Remote Directory”
10. Click “Test Configuration”
11. Click “Save” at bottom of the page

## Building a Jenkins Job
1. On Jenkins dashboard click on New Item - Give a name
2. Configure the Job - Select Execute Shell under Build 
   ![](C:\Users\chandranana_naik\Desktop\Jen\Jen_BUild.png)
3. Paste the job script in build block -> Save.
   Ensure that the VM host has the prerequisites to start this job 

   Example : If the job creates a container using an image, the image should be pulled on the system.
4. Go to Jenkins dashboard and click on Build on the left








