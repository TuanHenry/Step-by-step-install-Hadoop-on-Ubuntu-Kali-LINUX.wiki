Welcome to the Step-by-step-install-Hadoop-on-Ubuntu-Kali-LINUX wiki!
# Step 1 — Installing Java
To get started, we'll update our package list:

`$ sudo apt-get update`

Next, we'll install OpenJDK, the default Java Development Kit on Ubuntu 16.04.

sudo apt-get install default-jdk
Once the installation is complete, let's check the version.

java -version
Output
openjdk version "1.8.0_91"
OpenJDK Runtime Environment (build 1.8.0_91-8u91-b14-3ubuntu1~16.04.1-b14)
OpenJDK 64-Bit Server VM (build 25.91-b14, mixed mode)
This output verifies that OpenJDK has been successfully installed.

# Step 2 — Installing Hadoop
With Java in place, we'll visit the page hadoop.apache.org to find the most recent stable release. Follow the binary for the current release:
![](http://minhtuanvs.000webhostapp.com/github/Untitled-1.jpg)