Welcome to the Step-by-step-install-Hadoop-on-Ubuntu-Kali-LINUX wiki!<br>
Video tutorial: https://youtu.be/IgldJQH8wU8

# Step 1 — Installing Java
To get started, we'll update our package list:<br>
`$ sudo apt-get update`<br>
Next, we'll install OpenJDK, the default Java Development Kit on Ubuntu 16.04.<br>
`sudo apt-get install default-jdk`<br>
Once the installation is complete, let's check the version.<br>
`java -version`<br>
Output<br>
`openjdk version "1.8.0_91"
OpenJDK Runtime Environment (build 1.8.0_91-8u91-b14-3ubuntu1~16.04.1-b14)
OpenJDK 64-Bit Server VM (build 25.91-b14, mixed mode).`<br>
This output verifies that OpenJDK has been successfully installed.

# Step 2 — Installing Hadoop
With Java in place, we'll visit the page [Apache Hadoop](hadoop.apache.org) to find the most recent stable release. Follow the binary for the current release:<br>
![](https://github.com/TuanHenry/Step-by-step-install-Hadoop-on-Ubuntu-Kali-LINUX/blob/master/ImageHadoopLinux/image/step2-1.jpg)

On the next page, right-click and copy the link for the latest stable release binary.<br>
![](https://github.com/TuanHenry/Step-by-step-install-Hadoop-on-Ubuntu-Kali-LINUX/blob/master/ImageHadoopLinux/image/step2-2.jpg)

On the server, we'll use wget to fetch it: <br>
`$ wget http://apache.mirrors.tds.net/hadoop/common/hadoop-2.9.1/hadoop2.9.1.tar.gz`<br>
In order to make sure that the file we downloaded hasn't been altered, we'll do a quick check using
SHA-256. Return the [releases pages](https://dist.apache.org/repos/dist/release/hadoop/common/), then follow the Apache link:<br>
![](https://github.com/TuanHenry/Step-by-step-install-Hadoop-on-Ubuntu-Kali-LINUX/blob/master/ImageHadoopLinux/image/step2-3.jpg)

Enter the directory for the version you downloaded:<br>
![](https://github.com/TuanHenry/Step-by-step-install-Hadoop-on-Ubuntu-Kali-LINUX/blob/master/ImageHadoopLinux/image/step2-4.jpg)

Finally, locate the .mds file for the release you downloaded, then copy the link for the
corresponding file:<br>
![](https://github.com/TuanHenry/Step-by-step-install-Hadoop-on-Ubuntu-Kali-LINUX/blob/master/ImageHadoopLinux/image/step2-5.jpg)

Again, we'll right-click to copy the file location, then use wget to transfer the file:<br>
`$ wget https://dist.apache.org/repos/dist/release/hadoop/common/hadoop-2.9.1/hadoop-2.9.1.tar.gz.mds`<br>

Then run the verification:<br>
`$ shasum -a 256 hadoop-2.9.1.tar.gz`<br>
Output<br>
`d489df3808244b906eb38f4d081ba49e50c4603db03efd5e594a1e98b09259c2 hadoop2.7.3.tar.gz`<br>
Compare this value with the SHA-256 value in the .mds file:<br>
`$ cat hadoop-2.9.1.tar.gz.mds`<br>
Output:<br>
`~/hadoop-2.7.3.tar.gz.mds
...
hadoop-2.7.3.tar.gz: SHA256 = D489DF38 08244B90 6EB38F4D 081BA49E 50C4603D
B03EFD5E 594A1E98 B09259C2
...`<br>
You can safely ignore the difference in case and the spaces. The output of the command we ran
against the file we downloaded from the mirror should match the value in the file we downloaded
from apache.org.<br>
Now that we've verified that the file wasn't corrupted or changed, we'll use the tar command with
the -x flag to extract, -z to uncompress, -v for verbose output, and -f to specify that we're
extracting from a file. Use tab-completion or substitute the correct version number in the command
below:<br>
`$ tar -xzvf hadoop-2.9.1.tar.gz`<br>
Finally, we'll move the extracted files into /usr/local, the appropriate place for locally installed
software. Change the version number, if needed, to match the version you downloaded.<br>
`$ sudo mv hadoop-2.9.1 /usr/local/hadoop`<br>
With the software in place, we're ready to configure its environment.

# Step 3 — Configuring Hadoop's Java Home
Hadoop requires that you set the path to Java, either as an environment variable or in the Hadoop
configuration file.<br>
The path to Java, /usr/bin/java is a symlink to /etc/alternatives/java, which is in
turn a symlink to default Java binary. We will use readlink with the -f flag to follow every
symlink in every part of the path, recursively. Then, we'll use sed to trim bin/java from the
output to give us the correct value for JAVA_HOME.<br>
To find the default Java path<br>
`$ readlink -f /usr/bin/java | sed "s:bin/java::"`<br>
Output<br>
`/usr/lib/jvm/java-8-openjdk-amd64/jre/`<br>
You can copy this output to set Hadoop's Java home to this specific version, which ensures that if
the default Java changes, this value will not. Alternatively, you can use the readlink command
dynamically in the file so that Hadoop will automatically use whatever Java version is set as the
system default.<br>
To begin, open hadoop-env.sh:<br>
`$ sudo nano /usr/local/hadoop/etc/hadoop/hadoop-env.sh`

# Set a Static Value
/usr/local/hadoop/etc/hadoop/hadoop-env.sh<br>
 . . .<br>
#export JAVA_HOME=${JAVA_HOME}<br>
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64/jre/<br>
 . . .<br>

# Step 4 — Running Hadoop
Now we should be able to run Hadoop:<br>
/usr/local/hadoop/bin/hadoop<br>
