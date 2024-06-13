Once a year there's a need to update the apple certificate due to expiration.
The following are the steps that needs to be done:
1. Go to key-chain app and delete the expired certificate and private key (they should have the same name: Harel Mazor, Harel Mazor (2K...)
1. In XCode, open Settings..., select Accounts, select the IHM account, click Manage Certificates..., click the "+" at the bottom and click  
Apple Distribution. This will create a new non-expired certificate
1. Go to https://developer.apple.com/account/resources/certificates/list and make sure there's a new certificate that is not expired
1. Go to the profiles and edit the CI provisioning profiles to use the new certificate
1. Download the provisioning profile
1. Go to key-chain app and export the distribution certificate by right click and Export ..., choose cer file extension
1. Export the private key using right click end Export... when asked, put the store password
1. Encrypt all files with (p12, cer, provisioning profile) with: `/opt/homebrew/opt/openssl@3.1/bin/openssl aes-256-cbc -pbkdf2 -k the-password -in ~/Downloads/file -e -a -out ./file.enc`
1. `cat ./CI.mobileprovision | grep UUID -a -A 1` to get the UUID
1. Update `IsraelHiking.Web/ios/App/App.xcodeproj/project.pbxproj` `PROVISIONING_PROFILE` field
1. Update `IsraelHiking.Web/ios/exportOptions.plist` `provisioningProfiles` field 
1. Commit and push them to GitHub
1. Make sure the build runs as expected and the ipa file gets archived and uploaded to the app store
