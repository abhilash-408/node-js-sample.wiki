
/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.131-3.b12.el7_3.x86_64/jre/bin/keytool -import -alias someserver01.github -keystore /var/lib/jenkins/certificates/jenkinskeystore.jks -file /home/us.net/someuser/some-github-combined.cer

/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.141-2.b16.el7_4.x86_64/jre/bin/keytool -list -v -keystore /var/lib/jenkins/certificates/jenkinskeystore.jks | grep "Alias name\| Creation date"

curl -v --trace-time https://rink.hockeyapp.net


$JAVA_HOME/bin/keytool -genkeypair -alias hostkey -dname cn=$(hostname -f) -keyalg RSA -keysize 2048 -keypass password -storetype jceks -keystore hostkey.jck -storepass Dag87ETc!

openssl pkcs8 -inform PEM -nocrypt -in jenkins.key -out expjenk-pem.key