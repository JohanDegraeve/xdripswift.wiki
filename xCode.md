- install cocoapods : open a Terminal session, type "$ sudo gem install cocoapods"
- checkout the project
- open a Terminal session, go to the xdrip folder, run "pod install"
- open https://developer.apple.com/account/resources/identifiers/list and log in (you must have a developer account off course)
- create a new app
- enable healthkit, choose a name, and a bundle id

download following files and copy to your project folder (where you cloned the project)
https://raw.githubusercontent.com/JohanDegraeve/xdripswift/0d485d1978bf90fb51b3a6cef8389f8daddb595d/xDripConfigOverride.xcconfig
https://raw.githubusercontent.com/JohanDegraeve/xdripswift/0d485d1978bf90fb51b3a6cef8389f8daddb595d/xdrip/Version.xcconfig
https://raw.githubusercontent.com/JohanDegraeve/xdripswift/0d485d1978bf90fb51b3a6cef8389f8daddb595d/xdrip/xDrip.xcconfig

edit the file xDripConfigOverride.xcconfig and fill in your own development team XDRIP_DEVELOPMENT_TEAM

example
XDRIP_DEVELOPMENT_TEAM = ABCDEFGH

You can also edit Version.xcconfig to update the version and build number, but this is only required if you also want to submit to upload to the appstore (or TestFlight)

- open the project with xdrip.xcworkspace (not the .xcodeproj file)
- xcode should automatically create certificate and mobile provisioning files
