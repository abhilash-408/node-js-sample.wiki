# Welcome to the [Jenkins](https://jenkins.use.ucdp.net/) wiki!

## Pre-Installation Tasks

1) Create a Jenkins system admin user with e-mail access ( `Jenkins@universalorlando.com` ).

2) Request Jenkins user to have access to all the Github repositories If not use one of the Administrator user account to access Github.

3) Request Jenkins user to have access to all the Jenkins Nodes.

4) Create [SSH](https://www.ssh.com/ssh/keygen/) Keys on Jenkins Master Server

   Login to master machine using the jenkins user 
  
   Change to user home directory:` cd ~;`

   Generate the public and Private keys using the below Gen key command

  **ssh-keygen -t rsa -b 4096**


`Generating public/private rsa key pair.
`
`Enter file in which to save the key (/home/**user**/.ssh/id_rsa):`

`Enter passphrase (empty for no passphrase):`

`Enter same passphrase again:`

`Your identification has been saved in /home/**user**/.ssh/id_rsa.`

`Your public key has been saved in /home/**user**/.ssh/id_rsa.pub.`

`The key fingerprint is:`

`90:74:ab:86:b3:83:k9:05:b3:t7:b6:c6:5f:ff:86:a9 **user@hostmachine**`

`The key's randomart image is:`

`+--[ RSA 4096]----+`

`|    .            |`

`|   . o           |`

`|. o.o.o . . . o  |`

`| + o = = . . + . |`

`|  o + o S + . .  |`

`|   o   .   E     |`

`|+oo              |`

`|=+.              |`

`|o.               |`

`+-----------------+`


  
5) Copy the keys on to slave ma> chines.

   `ssh-copy-id -i ~/.ssh/id_rsa.pub user@SlaveMachineName`

6) Verify the Keys are copied on to the 
slave machine

  Now try logging into the Slave machine from the Master , with **"ssh 'User@nodeMachine'"**, and check in:

   > .ssh/authorized_keys

  to make sure we haven't added extra keys that you weren't expecting.

   `cat authorized_keys`

  `ssh-rsa hdsfhgfghsdghfsgdfgsajdfguewrhfdge2767283kadjgagd73ikjjqw3ry7hsgd7463kqdje736w =user@nodemachine`

6) Create the SSH Keys on all slaves and add to the public key to the Github repository @ https://usolxpgithub01.use.ucdp.net/settings/keys

7) Add the SSH Keys to all the GitHub Repositories.

Below steps are required if you want to install as standalone manually
 >  ## Create the following dir/folder on Master under the home location of the user
>   * cd ~ ; 
>   * mkdir -p ~/Tools/jenkins; Jenkins root folder
>   * mkdir -p ~/Tools/log/jenkins; Jenkins log folder
>   * mkdir -p ~/Tools/cache/jenkins/war; Jenkins Cache folder
>   * mkdir -p ~/Tools/certs; Certificates needed for jenkins

>   ## Download the latest [jenkins.war](http://mirrors.jenkins.io/war/latest/jenkins.war) from  
>   https://jenkins.io/download/
>  
>  cd ~/Tools/; 

>   ### Download using wget on Linux Machine
>   **wget http://mirrors.jenkins.io/war/2.73/jenkins.war**

> `--2017-08-11 11:33:00--  http://mirrors.jenkins.io/war/2.73/jenkins.war`
> `Resolving mirrors.jenkins.io... 52.202.51.185`
> `Connecting to mirrors.jenkins.io|52.202.51.185|:80... connected.`
> `HTTP request sent, awaiting response... 302 Found`
> `Location: http://ftp-chi.osuosl.org/pub/jenkins/war/2.73/jenkins.war [following]`
> `--2017-08-11 11:33:00--  http://ftp-chi.osuosl.org/pub/jenkins/war/2.73/jenkins.war`
> `Resolving ftp-chi.osuosl.org... 64.50.236.52, 2600:3402:200:227::2`
> `Connecting to ftp-chi.osuosl.org|64.50.236.52|:80... connected.`
> `HTTP request sent, awaiting response... 200 OK`
> `Length: 72966572 (70M) [application/x-java-archive]`
> `Saving to: “jenkins.war”`

> `100%[=========================================================================================>] 72,966,572  29.8M/s   in 2.3s`

> `2017-08-11 11:33:03 (29.8 MB/s) - “jenkins.war” saved [72966572/72966572]`

8) Make sure JDK 1.8 is Installed.
 
`$ java -version` 

`openjdk version "1.8.0_91"`

`OpenJDK Runtime Environment (build 1.8.0_91-b14)`

`OpenJDK 64-Bit Server VM (build 25.91-b14, mixed mode)`


9) Make sure the port on which you want the Jenkins to run is available.

Use net stat command to check if the port is available or listening

`netstat -an |grep <portno>`

10) Install the Jenkins as a standalone using the jenkins.war that was downloaded earlier.

> java -jar jenkins.war 

> additional java options that are required are

> -Xms1024m -Xmx1024m  Max and min heap size 

> -DJENKINS_HOME=

> --logfile=jenkins.log

> --webroot=cache/jenkins/war

> --httpPort= 

> etc

> Example 

> `/etc/alternatives/java -Xms1024m -Xmx1024m -Djava.awt.headless=true -DJENKINS_HOME=/home/k2usr/Tools/jenkins -jar /home/k2usr/Tools/jenkins.war --logfile=/home/k2usr/Tools/log/jenkins/jenkins.log --webroot=/home/k2usr/Tools/cache/jenkins/war --httpPort=8080 --debug=5 --handlerCountMax=100 --handlerCountMaxIdle=20`

### Jenkins installed as a service

Check if any instance of Jenkins is running using the below system control commands or grep for any process running as Jenkins

Add the Jenkins repository to the yum repos, and install Jenkins from here.

`systemctl status jenkins.service`

`sudo wget -O /etc/yum.repos.d/jenkins.repo http://pkg.jenkins-ci.org/redhat/jenkins.repo`

`sudo rpm --import https://jenkins-ci.org/redhat/jenkins-ci.org.key`

`sudo yum install jenkins`


-- What is the command to get this output ? -- ps-ef|grep jenkins

`jenkins   1925     1  0 Aug15 ?        00:06:50 /etc/alternatives/java -Djava.awt.headless=true -Djenkins.install.runSetupWizard=false -DJENKINS_HOME=/var/lib/jenkins -jar /usr/lib/jenkins/jenkins.war --logfile=/var/log/jenkins/jenkins.log --webroot=/var/cache/jenkins/war --httpPort=-1 --httpsPort=8443 --httpsKeyStore=/var/lib/jenkins/certificates/jenkinskeystore.jks --httpsKeyStorePassword=XXXXXXXXXX --httpsListenAddress=0.0.0.0 --debug=5 --handlerCountMax=100 --handlerCountMaxIdle=20 --prefix=`
 
### Jenkins Upgrade /Changes.

* New Version of Jenkins has been released and no issues have been reported.
* Plugins : Any plugin that needs to be upgraded 
* New Plugins that needed to support the project needs.
* In some rare cases you might have to revert plugins which have bugs or compatibility issue  with different version of software. 


`cd jenkins_bkup/` (this is for the war file)

remove the existing backup binary (jenkins.war)

`rm -r jenkins.war`

copying existing Jenkins war file to backup folder

`cd jenkins_backup; cp -r /usr/lib/jenkins/jenkins.war .`

Download the version of the Jenkins war file that you want to upgrade. 

`cd ../downloads/ ; wget http://updates.jenkins-ci.org/download/war/<2.xxx>/jenkins.war ;`

After downloading go to this URL and compare the filesize with the size of the downloaded file.

http://updates.jenkins-ci.org/download/war/

**Stop the service**

`systemctl stop jenkins` 

remove the existing war file and copy the downloaded war file Install dir

`cp jenkins.war /usr/lib/jenkins/`

**Start the service**

`systemctl start jenkins`

**status of the service**

`systemctl status jenkins.service`

### Jenkins Backup Using ThinBackup

**Backup settings**

> Backup directory : `/var/lib/jenkins_backup/`

> Backup schedule for full backups : `00 23 * * 1-5`

> Backup schedule for differential backups : `00 23 * * 6`

> Max number of backup sets : `1`

> Wait until Jenkins/Hudson is idle to perform a backup : 'Enabled`

> Force Jenkins to quiet mode after specified minutes : 120 

> Backup build results : 'Enabled`

> Backup 'userContent' folder : 'Enabled`

> Backup next build number file : 'Enabled`

> Backup plugins archives : 'Enabled`

> Clean up differential backups : 'Enabled`

> Move old backups to ZIP files : 'Enabled`
 

(yum - similar to windows updates for system level updates -both linux and jenkins)
`yum list jenkins.service`

`yum list |grep jenkins`

`yum list jenkins`

`chown jenkins jenkins_backup`

`chown :jenkins jenkins_backup`

`cd /etc/yum.repos.d `( this shows all the packages part of the system level updates)

**11) Git Installation.**

`$ git --version `
git version 1.8.3.1 ##The git version is displayed if git is installed.

If nothing is displayed git is not installed run 

`sudo yum install git`

## Example
`[root@usor7pjks01 ~]$ yum install git`

`Loaded plugins: package_upload, product-id, search-disabled-repos, subscription-manager`

`Universal_Parks_and_Resorts_Centrify_Centrify-Suite-2016_1-agents-DM_RHELx86_64                             | 2.1 kB  00:00:00`

`rhel-7-server-extras-rpms                                                                                   | 2.0 kB  00:00:00`

`rhel-7-server-optional-rpms                                                                                 | 2.0 kB  00:00:00`

`rhel-7-server-rpms                                                                                          | 2.0 kB  00:00:00`

`rhel-7-server-satellite-tools-6.2-rpms                                                                      | 2.1 kB  00:00:00`

`rhel-7-server-thirdparty-oracle-java-rpms                                                                   | 2.0 kB  00:00:00`

`Resolving Dependencies`

`--> Running transaction check`

`---> Package git.x86_64 0:1.8.3.1-11.el7 will be installed`

`--> Processing Dependency: perl-Git = 1.8.3.1-11.el7 for package: git-1.8.3.1-11.el7.x86_64`

`--> Processing Dependency: perl(Term::ReadKey) for package: git-1.8.3.1-11.el7.x86_64`

`--> Processing Dependency: perl(Git) for package: git-1.8.3.1-11.el7.x86_64`

`--> Processing Dependency: perl(Error) for package: git-1.8.3.1-11.el7.x86_64`

`--> Processing Dependency: libgnome-keyring.so.0()(64bit) for package: git-1.8.3.1-11.el7.x86_64`

`--> Running transaction check`

`---> Package libgnome-keyring.x86_64 0:3.12.0-1.el7 will be installed`

`---> Package perl-Error.noarch 1:0.17020-2.el7 will be installed`

`---> Package perl-Git.noarch 0:1.8.3.1-11.el7 will be installed`

`---> Package perl-TermReadKey.x86_64 0:2.30-20.el7 will be installed`

`--> Finished Dependency Resolution`


`Dependencies Resolved`

`===================================================================================================================================`
 `Package                          Arch                   Version                          Repository                          Size`
`===================================================================================================================================`
`Installing:`

 `git                              x86_64                 1.8.3.1-11.el7                   rhel-7-server-rpms                 4.4 M`

`Installing for dependencies:`

 `libgnome-keyring                 x86_64                 3.12.0-1.el7                     rhel-7-server-rpms                 110 k`

 `perl-Error                       noarch                 1:0.17020-2.el7                  rhel-7-server-rpms                  32 k`

 `perl-Git                         noarch                 1.8.3.1-11.el7                   rhel-7-server-rpms                  53 k`

 `perl-TermReadKey                 x86_64                 2.30-20.el7                      rhel-7-server-rpms                  31 k`

`Transaction Summary`
`===================================================================================================================================`

`Install  1 Package (+4 Dependent packages)`

`Total download size: 4.6 M`

`Installed size: 23 M`

`Is this ok [y/d/N]: y`

`Downloading packages:`

`(1/5): libgnome-keyring-3.12.0-1.el7.x86_64.rpm                                                             | 110 kB  00:00:00`

`(2/5): git-1.8.3.1-11.el7.x86_64.rpm                                                                        | 4.4 MB  00:00:00`

`(3/5): perl-Error-0.17020-2.el7.noarch.rpm                                                                  |  32 kB  00:00:00`

`(4/5): perl-Git-1.8.3.1-11.el7.noarch.rpm                                                                   |  53 kB  00:00:00`

`(5/5): perl-TermReadKey-2.30-20.el7.x86_64.rpm                                                              |  31 kB  00:00:00`

`-----------------------------------------------------------------------------------------------------------------------------------`

`Total                                                                                               11 MB/s | 4.6 MB  00:00:00`

`Running transaction check`

`Running transaction test`

`Transaction test succeeded`

`Running transaction`

  `Installing : 1:perl-Error-0.17020-2.el7.noarch                                                                               1/5`

  `Installing : perl-TermReadKey-2.30-20.el7.x86_64                                                                             2/5`

  `Installing : libgnome-keyring-3.12.0-1.el7.x86_64                                                                            3/5`

  `Installing : perl-Git-1.8.3.1-11.el7.noarch                                                                                  4/5`

  `Installing : git-1.8.3.1-11.el7.x86_64                                                                                       5/5`

`Uploading Package Profile`

  `Verifying  : git-1.8.3.1-11.el7.x86_64                                                                                       1/5`

  `Verifying  : 1:perl-Error-0.17020-2.el7.noarch                                                                               2/5`

  `Verifying  : libgnome-keyring-3.12.0-1.el7.x86_64                                                                            3/5`

  `Verifying  : perl-Git-1.8.3.1-11.el7.noarch                                                                                  4/5`

  `Verifying  : perl-TermReadKey-2.30-20.el7.x86_64                                                                             5/5`


`Installed:`

  `git.x86_64 0:1.8.3.1-11.el7`

`Dependency Installed:`

  `libgnome-keyring.x86_64 0:3.12.0-1.el7         perl-Error.noarch 1:0.17020-2.el7         perl-Git.noarch 0:1.8.3.1-11.el7`

  `perl-TermReadKey.x86_64 0:2.30-20.el7`

`Complete!`
`[root@usor7pjks01 ~]$`

12) Import the Git cerftificate to Jenkins Master and Slaves. (Initial Setup)

As github is using godaddy certificates which are having issues when we import the certs in javakeystore.  Due to this the certs have to be imported to system shared certificates.

> On Fedora since 19, RHEL / CentOS 7, and RHEL / CentOS 6 since this update, the Shared System Certificates feature is available. With that system, the correct method is to place the certificate to be trusted (in PEM format) in /etc/pki/ca-trust/source/anchors/ and run sudo update-ca-trust. (If the certificate is in OpenSSL’s extended BEGIN TRUSTED CERTIFICATE format, place it in /etc/pki/ca-trust/source). On RHEL 6, you have to activate the system with update-ca-trust enable after installing the update; if you don’t want to use it, you can try the approach below.

Copy github certificate to ` /var/lib/jenkins/uo-github-combined.cer /etc/pki/ca-trust/source/anchors/`
`$sudo update-ca-trust`

13) Additional Plugins Installed  (Initial Setup)
* Nodejs Plugin
* Safe restart plugin
* SSH Plugin
* SSH Slaves Plugin
* Publish Over SSH
* Job Configuration History Plugin
* Node and Label Parameter Plugin
* SonarQube Scanner for Jenkins
* GitHub Pull Request Coverage Status
* GitHub Pull Request Builder
* Pipeline GitHub Notify Step Plugin (10/10/2017)
* promoted builds plugin (10/18/2017)
* Copy Artifact Plugin (10/18/2017)
* MSTest plugin (10/18/2017)
* Pipeline NPM Integration Plugin (10/30/2017)
* ibm-ucdeploy-build-steps-2.6.929921.hpi (11/04/2017)
* HockeyApp Plugin-1.2.2 (12/04/2017) 
* https://tools.veracode.com/integrations/Jenkins/bin/veracode-jenkins-plugin.hpi (12/20/2017) 
* veracode-jenkins-plugin
* veracode-scanner
* msbuild
* cloudbees-folder
* pipeline-graph-analysis
* envinject-api
* pipeline-utility-steps
* promoted-builds
* ansible
* ansible-tower
* role-strategy
* neoload-jenkins-plugin
* leastload
* convert-to-pipeline.jpi
* timestamper.jpi
* slack.jpi
* android-lint.jpi
* junit.jpi

### Configure Global Security

Enable security : `Enabled`

**Security Realm**

* **Active Directory**

Domain Name : `use.ucdp.net`

Domain controller : `uso12pads10.use.ucdp.net:3268`

Bind DN	: `cn=PuppetService,ou="UO Service Accounts",dc=use,dc=ucdp,dc=net`

Bind Password : 
		
* **Authorization**

 **Project-based Matrix Authorization Strategy**

Anonymous Users : Has read only access on Jobs and Views

Authenticated Users : Has overall read access, can read and run jobs  and view metrics.

JenkinsUsers : Has overall read access, can discover, build and cancel a job, has access to workspace,  Can delete and replay the build/Run. Can read Views and create SCM tags and view metrics, health check.  

JenkinsAdmins: has full access.

**Agents**

TCP port for JNLP agents  are fixed to port 50000


### Nodes/Slaves

* **Windows Slaves**

Agents launched via Java webstart.

Labels: WINDOWS

1. uso12pjks01

2. uso12pjks02

Remote root directory:  D:\Jenkins\

[Windows Build tools configuration](https://usolxpgithub01.use.ucdp.net/universal-parks-technology/uo-com-taskrunner/tree/master/Windows_build)

Additional configuration for devenv

Install [MicrosoftVisualStudio2017InstallerProjects](https://marketplace.visualstudio.com/items?itemName=VisualStudioProductTeam.MicrosoftVisualStudio2017InstallerProjects)

If you see the following error on devenv build 
ERROR: An error occurred while validating.  HRESULT = '8000000A'


[MSBuild-DevEnv-Build-Server-Workarounds](https://github.com/it3xl/MSBuild-DevEnv-Build-Server-Workarounds/issues/1)

Run the below command to register the required key in the registry.
"C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\Common7\IDE\CommonExtensions\Microsoft\VSI\DisableOutOfProcBuild\DisableOutOfProcBuild.exe"

` Directory of C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\Comm`
`on7\IDE\CommonExtensions\Microsoft\VSI\DisableOutOfProcBuild`

`04/27/2018  10:40 AM    <DIR>          .`
`04/27/2018  10:40 AM    <DIR>          ..`
`04/27/2018  10:39 AM            25,800 DisableOutOfProcBuild.exe`
`04/27/2018  10:39 AM               187 DisableOutOfProcBuild.exe.config`
`04/27/2018  10:39 AM               540 README.txt`
               `3 File(s)         26,527 bytes`
               `2 Dir(s)  18,595,139,584 bytes free`

`C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\Common7\IDE\Common`
`Extensions\Microsoft\VSI\DisableOutOfProcBuild>DisableOutOfProcBuild.exe`
`Instance ID: 27ff9ca6`
`Setting DWORD value 'EnableOutOfProcBuild' to '0' on registry key with path 'HKE`
`Y_CURRENT_USER\SOFTWARE\Microsoft\VisualStudio\15.0_27ff9ca6_Config\MSBuild'...`

`Success.`

*  **Linux **

4 core 16gb servers , Agents launched via Ssh

Labels:  Linux

1. USOR7PJKS01

2. USOR7PJKS02

Remote root directory : /var/lib/jenkins

* **iMacPro**

1. MobileServer.use.ucdp.net

user: mobileserver




  **SonarQube Server** 
  
  Jenkins-->Managed Jenkins-->Configure System
  
  SonarQube Servers -->Add SonarQube -->SonarQube installations

   **SonarQube Scanner**

  Jenkins-->Global Tool Configuration -->Add SonarQube Scanner

###Install wget package using yum

`yum install wget`

`wget                    x86_64                    1.14-15.el7_4.1                     rhel-7-server-rpms                    547 k`

###Unpack the tar ball

`tar zxvf jdk-8u151-linux-x64.tar.gz`

### Android SDK Installation

https://github.com/codepath/android_guides/wiki/Installing-Android-SDK-Tools

`wget https://dl.google.com/android/repository/sdk-tools-linux-3859397.zip`

`unzip sdk-tools-linux-3859397.zip`

### Accept Licenses
`./sdkmanager --licenses`

###Update Packages
`./sdkmanager --update`

`./sdkmanager "platforms;android-26" "build-tools;26.0.2" "extras;google;m2repository" "extras;android;m2repository"`

 `tools/bin/sdkmanager --licenses`

### Install Developer tools for Microservices builds 
yum group install "Development tools"

**Mac Node setup**
[MacNodeSetup](https://usolxpgithub01.use.ucdp.net/universal-parks-technology/uo-com-taskrunner/wiki/MacNode)

**Jenkins Upgrade**

#stop the jenkins service
>`systemctl stop jenkins`

#change directory and remove the backup war
>`cd /home/use.ucdp.net/206544816/jenkins_bkup/ ;`
>`rm -rf jenkins.war;`

#copy the existing war to the backup location
>`cp -r /usr/lib/jenkins/jenkins.war /home/use.ucdp.net/206544816/jenkins_bkup/ ;`

#download the new jenkins war

>`cd /home/use.ucdp.net/206544816/downloads/;`
>`rm -rf jenkins.war;`
>`wget  http://updates.jenkins-ci.org/download/war/2.131/jenkins.war ;`

#remove the existing jenkins war 
>`cd  /usr/lib/jenkins/;`
>`rm -rf jenkins.war ;`
>`cp -r /home/use.ucdp.net/206544816/downloads/jenkins.war /usr/lib/jenkins/ ;`
>`systemctl start jenkins`
>`sleep 5m ;`

#check status of the service
>`systemctl status jenkins.service`