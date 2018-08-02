# [SonarQube Linux](https://sonar/projects)

Server/Host Machine:  **sonar01.net**

[SonarQube secure url](https://sonar.net/) | [HTTP URL of this SonarQube server](http://sonar01.net:9000)

> There is an apache frontend doing ssl proxying it forwards sonar.use.ucdp.net to the actual port that the app is running on and handles ssl offload

***

##  **Control Scripts**
 
`[status|start|stop|reload| restart]`

To change status to (start,stop,reload,or restart)

Login with SSO to host **sonar01** 

sudo in as root and run the below commands


***

* **SonarQube**

`systemctl status sonar`


*The below  sonar services process should be up along with Apache.


`root     20982     1  0 Apr05 ?        00:02:21 /usr/local/sonarqube-6.5/bin/linux-x86-64/./wrapper /usr/local/sonarqube-6.5/bin/linux-x86-64/../../conf/wrapper.conf wrapper.syslog.ident=SonarQube wrapper.pidfile=/usr/local/sonarqube-6.5/bin/linux-x86-64/./SonarQube.pid wrapper.daemonize=TRUE wrapper.lockfile=/var/lock/subsys/SonarQube`

`root     20984 20982  0 Apr05 ?        00:04:01 java -Dsonar.wrapped=true -Djava.awt.headless=true -Xms8m -Xmx32m -Djava.library.path=./lib -classpath ../../lib/jsw/wrapper-3.2.3.jar:../../lib/sonar-application-6.5.jar -Dwrapper.key=AnB_Juhwi9tb3z1k -Dwrapper.port=32000 -Dwrapper.jvm.port.min=31000 -Dwrapper.jvm.port.max=31999 -Dwrapper.pid=20982 -Dwrapper.version=3.2.3 -Dwrapper.native_library=wrapper -Dwrapper.service=TRUE -Dwrapper.cpu.timeout=10 -Dwrapper.jvmid=1 org.tanukisoftware.wrapper.WrapperSimpleApp **org.sonar.application.App**`

***

* **SearchServer**

`root     21006 20984  0 Apr05 ?        00:09:21 /usr/lib/jvm/java-1.8.0-openjdk-1.8.0.161-0.b14.el7_4.x86_64/jre/bin/java -Djava.awt.headless=true -Xmx1G -Xms256m -Xss256k -Djna.nosys=true -XX:+UseParNewGC -XX:+UseConcMarkSweepGC -XX:CMSInitiatingOccupancyFraction=75 -XX:+UseCMSInitiatingOccupancyOnly -XX:+HeapDumpOnOutOfMemoryError -Djava.io.tmpdir=/usr/local/sonarqube-6.5/temp -cp ./lib/common/*:./lib/search/* **org.sonar.search.SearchServer** /usr/local/sonarqube-6.5/temp/sq-process6393642997466932799properties`

***

* **WebServer**

`root     21050 20984  0 Apr05 ?        00:07:22 /usr/lib/jvm/java-1.8.0-openjdk-1.8.0.161-0.b14.el7_4.x86_64/jre/bin/java -Djava.awt.headless=true -Dfile.encoding=UTF-8 -Xmx512m -Xms128m -XX:+HeapDumpOnOutOfMemoryError -Djava.io.tmpdir=/usr/local/sonarqube-6.5/temp -cp ./lib/common/*:./lib/server/*:/usr/local/sonarqube-6.5/lib/jdbc/postgresql/postgresql-42.1.1.jar **org.sonar.server.app.WebServer** /usr/local/sonarqube-6.5/temp/sq-process268228772053121495properties`

***

* **Compute Engine**

`root     21104 20984  0 Apr05 ?        00:09:31 /usr/lib/jvm/java-1.8.0-openjdk-1.8.0.161-0.b14.el7_4.x86_64/jre/bin/java -Djava.awt.headless=true -Dfile.encoding=UTF-8 -Xmx512m -Xms128m -XX:+HeapDumpOnOutOfMemoryError -Djava.io.tmpdir=/usr/local/sonarqube-6.5/temp -cp ./lib/common/*:./lib/server/*:./lib/ce/*:/usr/local/sonarqube-6.5/lib/jdbc/postgresql/postgresql-42.1.1.jar **org.sonar.ce.app.CeServer** /usr/local/sonarqube-6.5/temp/sq-process3341900267611964355properties`

* **Logs**

**/usr/local/sonarqube-6.5/logs**

* access -->access logs
/usr/local/sonar/logs/access.log

* ce -->compute engine logs
/usr/local/sonar/logs/ce.log

* es -->elastic search logs
/usr/local/sonar/logs/es.log

* web -->webserver logs
/usr/local/sonar/logs/web.log

* sonar --> Sonar server logs
/usr/local/sonar/logs/sonar.log

***


* **Apache**

`systemctl status httpd`

**Apache Logs**

**ErrorLog** /var/log/httpd/sonar.use.ucdp.net_sonar_error.log

**CustomLog** /var/log/httpd/sonar.use.ucdp.net_sonar_access.log common

***


* **Sonar.properties**

/usr/local/sonar/conf/Sonar.properties

All others are default except the below

Enable the reverse proxy logs 

> If SonarQube is behind a reverse proxy, then the following value allows to display the correct remote IP address:
> sonar.web.accessLogs.pattern=%i{X-Forwarded-For} %l %u [%t] "%r" %s %b "%i{Referer}" "%i{User-Agent}" "%reqAttribute{ID}"

# Elasticsearch HTTP connector, for example for KOPF:
### http://lmenezes.com/elasticsearch-kopf/?location=http://localhost:9010
#sonar.search.httpPort=-1

sonar.jdbc.username=sonar

sonar.jdbc.password=sonar

sonar.jdbc.url=jdbc:postgresql://localhost:5432/sonar

sonar.web.context=

# LDAP configuration
## General Configuration
sonar.security.realm=LDAP
sonar.security.savePassword=false
sonar.forceAuthentication=true
ldap.url=ldap://use.ucdp.net:389
ldap.bindDn=cn=PuppetService,ou="UO Service Accounts",dc=use,dc=ucdp,dc=net
ldap.bindPassword=

## User Configuration
ldap.user.baseDn=dc=use,dc=ucdp,dc=net
ldap.user.request=(&(objectClass=user)(sAMAccountName={login}))
ldap.user.realNameAttribute=displayName
ldap.user.emailAttribute=mail

## Group Configuration
#ldap.group.baseDn=dc=use,dc=ucdp,dc=net
#ldap.group.request=(&(objectClass=group)(member={dn}))
#ldap.group.idAttribute=sAMAccountName

## Plugins

The below plugins are installed as of (04/11/2018)

**/usr/local/sonarqube-6.5/extensions/plugins**

1. sonar-scm-git-plugin-1.2.jar
1. sonar-flex-plugin-2.3.jar
1. sonar-xml-plugin-1.4.3.1027.jar
1. sonar-python-plugin-1.8.0.1496.jar
1. sonar-gitlab-plugin-2.1.0.jar
1. sonar-web-plugin-2.5.0.476.jar
1. sonar-ldap-plugin-2.2.0.608.jar
1. sonar-auth-github-plugin-1.3.jar
1. sonar-typescript-plugin-1.1.0.1079.jar
1. sonar-javascript-plugin-3.3.0.5702.jar
1. sonar-github-plugin-1.4.2.1027.jar
1. sonar-csharp-plugin-6.6.0.3969.jar
1. backelite-sonar-objective-c-plugin-0.6.2.jar
1. backelite-sonar-swift-plugin-0.3.5.jar
1. sonar-java-plugin-4.15.0.12310.jar

**To Manually Install Plugins **

Place the plugins under @ <install_directory>\extensions\plugins

**To install Plugins using Console **

https://sonar/updatecenter/available

Restart the SonarQube for the plugins to be loaded.

### General Settings

Edit global settings for this SonarQube instance.
click on Administration -->Configuration -->General Settings

**E-mail ** 

**SMTP port**: 25

**SMTP host**: mrs.us.net

**From address** : sonarqube-alert@us.net

**Email prefix** : [SONARQUBE]

**Server base URL** : http://sonar01.net:9000

**CI server**: https://jenkins.net/

**SCM Server**: https://github01.net/test/

### Look & Feel

> <h1><b>NOTICE TO USERS</b></h1>
> This is an official computer system and is the property of
> Universal City Development Partners. It is for authorized users only.
> Unauthorized users are prohibited. Users (authorized or unauthorized)
> have no explicit or implicit expectation of privacy. Any or all uses
> of this system may be subject to one or more of the following actions:
> interception, monitoring, recording, auditing, inspection and
> disclosing to security personnel and law enforcement personnel, as
> well as authorized officials of other agencies, both domestic and
> foreign. By using this system, the user consents to these actions.
> Unauthorized or improper use of this system may result in
> administrative disciplinary action and civil and criminal penalties.
> By accessing this system you indicate your awareness of and consent to
> these terms and conditions of use. Discontinue access immediately if
> you do not agree to the conditions stated in this notice.

### Security

**Force user authentication** : True

**Webhooks Name**: jenkins url: https://jenkins/sonarqube-webhook/

### SonarQube Quality Gate

> Jenkins pipeline add the quality gate in order to break the build. The pipeline is paused until the quality gate is computed, specifically the waitForQualityGate step will pause the pipeline until SonarQube analysis is completed and returns the quality gate status. In case a quality gate was missed, the build breaks.

`stage("SonarQube Quality Gate") { timeout(time: 1, unit: 'HOURS') { def qg = waitForQualityGate() if (qg.status != 'OK') { error "Pipeline aborted due to quality gate failure: ${qg.status}" } } }`