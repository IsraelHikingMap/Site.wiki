Once a year there's a need to update the apple certificate due to expiration.
The following are the steps that needs to be done:
1. Go to where the certificates are store (not in this repo) and delete the `.p12` and `.cer` file
2. `cd IsraelHiking.Web/ios/App/fastlane`
3. `fastlane match appstore` see more info here https://docs.fastlane.tools/actions/match/
