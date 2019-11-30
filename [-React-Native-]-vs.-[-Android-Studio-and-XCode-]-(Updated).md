# React Native vs. Native 
-- Table and Resources compiled by Keming He <br/>
<br/>
Things to consider when choosing platform:
* Fancy/Well-designed UI is low priority for our MVP.
* AWS requires internet connection, while core ML (iOS) and Firebase ML kit (Android and iOS) can detect objects offline.<br/>
Core ML: https://developer.apple.com/documentation/coreml <br/>
Firebase ML Kit: https://firebase.google.com/docs/ml-kit/android/detect-objects<br/>

***

|  	| React Native 	| Native  	|  	|
|------------	|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|------------------------------------------	|
| Platform 	| / 	| Android Studio 	| XCode 	|
| Language 	| Javascript 	| Java and Kotlin 	| Swift and Objective-C 	|
| Pros 	| * Shared everything <br/> * Web-devs-friendly <br/> * Hot-reloading (see changes instantly) <br/> * Open-sourced <br/> 	| * Shared backend <br/> * Direct API access <br/> * Backwards compatible <br/> * Lots of 3rd-party libs <br/> * Errors easily detectable by compiler <br/> * Better understanding of architecture <br/> * Transferable skills to other natives <br/> 	| Same as Android Studio 	|
| Cons 	|  * Poor camera support <br/> * Doesn't support all APIs <br/> * May need different native modules <br/> * Not many 3rd-party libs <br/> * Complicated UI building to support <br/> both Android and iOS <br/> 	| * Two code bases for frontend <br/> 	| Same as Android Studio 	|
| Exclusives 	| * AWS Amplify Framework available <br/> for mobile dev via React Native <br/> * Need to learn Javascript <br/> 	| * AWS Mobile SDK available for Android <br/> 	| * AWS Mobile SDK available for iOS <br/> 	|

AWS Mobile SDKs:
* https://docs.aws.amazon.com/mobile-sdk/

AWS Amplify Framework Guides:
* https://aws-amplify.github.io/docs/?fromawsmobiledocs=true

Sources:
* https://medium.com/mop-developers/mobile-app-development-react-native-vs-native-ios-android-49c5c168045b
* https://www.varvet.com/blog/react-native-vs-native-in-mobile-app-development/