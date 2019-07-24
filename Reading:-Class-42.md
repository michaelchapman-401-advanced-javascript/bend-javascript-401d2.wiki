React Native Deployments

There are two parts of react native
1. Javascript code
2. Native code (Objective-C)

React Native uses the javascript logic to interact with the native code

You can update a deployed play store app in two ways.
1. Over-the-Air(OTA)
- With this method, you send an update out, the user downloads it, and the app updates.

2. App Store
- You can also update through the app store by getting a .ipa or .apk but you have to re-compile and re-bundle and go through the review process and waiting period

When to use each:
OTA:
- If you're only modifying the javascript or images then it can be bundled and shipped over the air because the underlying APIs are the same as they were before. 

App Store:
- When making a significant change to the app
- If you make any changes to the ios and android directories or their contents in the project
- When in doubt, go through the app store