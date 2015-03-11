## How to hook up the Unity automated regression testing for ios
### The tools we use:

1. [Tunnelity](https://github.com/njtuxy/Tunnelity)

1. [Calabash-ios](https://github.com/calabash/calabash-ios)

### All configurations in one picture:
![configuration](https://github.com/njtuxy/UnityFrontEndAutomaitonConfiguration/blob/master/Unity%20Front-end%20Automation%20configuration.png)

### Picture to Steps:
1. Add Tunnelity to Unity project. (Follow its readme)
2. Build a Xcode project from Unity. Make sure the <code> "Development build" </code> option is checked in build settings.
3. After got the Xcode project, set it up with calabash-ios with the following command:

  (1) Navigate to the <code> XcodeProject/Unity-iPhone.xcodeproj/ </code> folder , delete <code> project.backup.pbxproj </code> , why? because <code> calabas-ios </code>cannot handle this file yet.
 
  (2) Navigate back to Xcode project root folder, and run this command: <code> TARGET=Unity-iPhone calabash-ios setup </code>
   
4. Now the Xcode project is "calabashed", with a valid provisioning profile and code sign identity, it can be built to a iPad file and installed onto a provisioned device. 

5. Now there is a running app on the physical device, the next step is testing, follow the calabash-ios readme to find how to add the first test, and one running example is [here](https://github.com/njtuxy/Mavel_Feature_Tests).

###For Android platform:
1. It is easier to configure Android app. Just build an Android app and push it to testing device.

1. But the tests requires [calabash-android](https://github.com/calabash/calabash-android)
