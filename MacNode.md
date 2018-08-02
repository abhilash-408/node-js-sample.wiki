WorkSpace location:

/private/var/lib/jenkins

user:mobileserver

host:MobileServe

brew install wget

wget https://dl.google.com/android/repository/sdk-tools-darwin-3859397.zip

untag the zip into Android folder

###Update Packages
`./sdkmanager --update`

`./sdkmanager "platforms;android-26" "build-tools;26.0.2" "extras;google;m2repository" "extras;android;m2repository"`

 `tools/bin/sdkmanager --licenses`

Daemonscripts:
/Users/mobileserver/Library/LaunchAgents/com.server.jenkins.start.plist

