# PredixSDKForiOS Getting Started

What is the Predix SDK for iOS and how does it help?

The Predix SDK for iOS is the easiest way to integrate with Predix services. As of now it provides

- Timeseries
- UAA
- Asset
- UI Component
- A Local NoSQL Database
- Online API
- Data sync

## **New Project**

- Open XCode and create a *Single View App* Xcode File > New > Project > iOS > Single View App

## **Getting PredixSDKForiOS**

### Building with Carthage

    1. Create a file named `cartfile`
    2. Enter PredixMobileSDK framework location —> `binary "https://raw.githubusercontent.com/PredixDev/PredixMobileSDK/master/Carthage/ios.json" ~> 3.8`
    3. Run `carthage update`
    4. `PredixMobileSDK.framework` can be found at ./Carthage/Build/iOS.

### Or Download binary

​	Download the latest PredixSDKForiOS framework from <https://github.com/PredixDev/PredixSDKForiOS/releases>


## **Add SDK to Project**

1. Open your application's Xcode project.

2. If you don't have a **Frameworks** group in your project, create one.

3. Open downloaded framework using finder ( typically in ~/Downloads/PredixMobileSDK_iOS_vX.X.zip) or grab one from the Carthage build.

4. Drag the **PredixMobileSDK.framework** into the **Frameworks** group of Xcode's **Project Navigator**. 

5. In Xcode select project/TARGETS/<target>/General tab in your project.

6. In `Embeded Binaries` section add Add `PredixMobileSDK.framework` from Frameworks group.

  ​

  ![Add SDK to Project Image](https://github.build.ge.com/predix-mobile/PredixMobileSDK_iOS_Demo/blob/features/HowTo_NativeAuthentication/GuildImages/bed57a2e-bd76-11e7-9a69-07bc1b51b258.png)


### **Module Map**

PredixSDKForiOS internally utilizes CouchbaseLite for syncing with backend and it is written in Objective-C. Xcode requires a module map file so that PredixSDKForiOS can use CouchbaseLite module.

1. Goto ViewController.swift file and add an import for `PredixMobileSDK`.
2. As soon as you try to build the project `CMD + B` you will see following error -> `Missing required module 'CouchbaseLite`


![Module Map Missing Error Image](https://github.build.ge.com/predix-mobile/PredixMobileSDK_iOS_Demo/blob/features/HowTo_NativeAuthentication/GuildImages/36290388-bd78-11e7-9327-50d7f05898ab.png)

3. To fix the above error, create a folder group called CouchbaseLite
4. Next create an "Empty" file in the CouchbaseLite group and call it module.modulemap (CouchbaseLite/module.modulemap) with following content: 


```swift
module CouchbaseLite {
    export *
}
```

It should look something like this image below:

![Module Map Project](https://github.build.ge.com/predix-mobile/PredixMobileSDK_iOS_Demo/blob/features/HowTo_NativeAuthentication/GuildImages/mm340234234324324-234324324.png)

5. Select the project and then select the non-test target under *targets*
6. Next select the *Build Settings* tab and search for `import paths`
7. Find section for `Swift Compiler - Search Paths` and update the `Import Paths` value with `$(SRCROOT)/$(PRODUCT_NAME)`. ![module map build settings](https://github.build.ge.com/predix-mobile/PredixMobileSDK_iOS_Demo/blob/features/HowTo_NativeAuthentication/GuildImages/97d0dc1e-bd78-11e7-9a1a-644b6e3334db.png)
8. Build the project again `CMD+B`, compiler should be able to find the missing CouchbaseLite module by now.
9. And below is how project structure looks like as of now.


![screen shot 2017-10-24 at 11 00 57 am](https://github.build.ge.com/predix-mobile/PredixMobileSDK_iOS_Demo/blob/features/HowTo_NativeAuthentication/GuildImages/da230c9a-bd78-11e7-9e72-91e27fb8de87.png)


## **Authentication UI**

Lets create the UI in Main.storyboard/ViewController which will initiate the authentication call, take credentials input and and display the ongoing activity/results.

![Authentication UI Image](https://github.build.ge.com/predix-mobile/PredixMobileSDK_iOS_Demo/blob/features/HowTo_NativeAuthentication/GuildImages/5053af00-bd79-11e7-84df-bd54625a78b2.png)

**IBOutlets for the controls which we have just created above are named as:**

```swift
@IBOutlet weak var usernameTextField: UITextField!
@IBOutlet weak var passwordTextField: UITextField!
@IBOutlet weak var signInButton: UIButton!
@IBOutlet weak var statusLabel: UILabel!
```



**IBAction functions:**

```swift
@IBAction func signInPressed(_ sender: Any) {

}
```

Hit the run button in XCode. We should see the login button in simulator/device.

![FirstRun](https://github.build.ge.com/predix-mobile/PredixMobileSDK_iOS_Demo/blob/features/HowTo_NativeAuthentication/GuildImages/firstRun.png)

## **Authenticate with UAA**

> **Note:** This guide does not cover setting up a UAA service, for more information about UAA please visit <https://www.predix.io/services/service.html?id=1172>

> **Note:**	Authentication documentation: <http://predixdev.github.io/PredixMobileSDK/iOS/Classes/AuthenticationManager.html>  
> and other example can be found at: <https://github.build.ge.com/predix-mobile/iOSAuthenticationExampleApps>

First we need to make our ViewController a ServiceBasedAuthenticationHandlerDelegate

```swift

import UIKit
import PredixMobileSDK

class ViewController: UIViewController, ServiceBasedAuthenticationHandlerDelegate {
   ...
}
```

Now we need to create a couple of class properties to hold our credential provider and authentication manager

```swift

class ViewController: UIViewController, ServiceBasedAuthenticationHandlerDelegate {
    ...
    private var credentialProvider: AuthenticationCredentialsProvider?
    private var authenticationManager: AuthenticationManager?
}
```

For conveyance I've defind a function in the view controller to handle updating the lable text on the main thread so that we don't have to deal with it in the code that matters:

```swift
class ViewController: UIViewController, ServiceBasedAuthenticationHandlerDelegate {
...

private func updateStatusText(message: String) {
    DispatchQueue.main.async {
        self.statusLabel.text = message
    }
}
```

Next we need to create an authentication configuration and an authentication manager.  In the ViewControllers 'ViewDidLoad' method add the following code

```swift
override func viewDidLoad() {
    super.viewDidLoad()
        
    //Creates an authentication manager configuration configured for your UAA instance.  The baseURL, clientId and clientSecret can also be defined in your info.plist if you wish but for simplicity I've added them to the config below.
    var configuration = AuthenticationManagerConfiguration()
    configuration.baseURL = URL(string: "https://predixsdkforiosdemo.predix-uaa.run.aws-usw02-pr.ice.predix.io")
    configuration.clientId = "NativeClient"
    configuration.clientSecret = "test123"

    //Create an online handler so that we can tell the authentication manager we want to authenticate online
    let onlineHandler = UAAServiceAuthenticationHandler()
    onlineHandler.authenticationServiceDelegate = self

    //Create an authentication manager with our UAA configuration, set UAA as our authorization source, set the online handler so that the manager knows we want to autenticate online
    authenticationManager = AuthenticationManager(configuration: configuration)
    authenticationManager?.authorizationHandler = UAAAuthorizationHandler()
    authenticationManager?.onlineAuthenticationHandler = onlineHandler
        
    //Tell authentication manager we are ready to authenticate, once we call authenticate it will call our delegate with the credential provider
    authenticationManager?.authenticate { status in
        self.updateStatusText(message: "Authentication \(status)")
    }
        
    self.updateStatusText(message: "Authentication Started")
}
```

We need to implement a few delegate methods so that our controller can react to events that happen during the authentication process.

First lets implement credential provider method:

```swift
func authenticationHandler(_ authenticationHandler: AuthenticationHandler, provideCredentialsWithCompletionHandler completionHandler: @escaping AuthenticationCredentialsProvider) {
    //Set our credential provider so that when we sign in we can pass the username and password from the text fields to the authentication manager
    credentialProvider = completionHandler
}
```

Next we will implement two methods that will be called in the event of an error or if the user is unable to authenticate due to bad credentials

```swift
public func authenticationHandler(_ authenticationHandler: PredixMobileSDK.AuthenticationHandler, didFailWithError error: Error) {
    updateStatusText(message: "Authentication failed: \(error)")
}
    
public func authenticationHandlerProvidedCredentialsWereInvalid(_ authenticationHandler: AuthenticationHandler) {
    updateStatusText(message: "Invalid username and/or password")
}
```

ow we have all the authentication logic wired up, lets call it from the login button IBAction. Replace the `@IBAction func signInPressed(_ sender: Any)`  logic with following code:

```swift
@IBAction func signInPressed(_ sender: Any) {
    updateStatusText(message: "Authentication credentials received, sending request to UAA")
    //Give the username and password to the credential provider
    credentialProvider?(self.usernameTextField.text ?? "", self.passwordTextField.text ?? "")
}
```

Hit the run button in XCode and press that login button you should see a login screen like following:

![UAA Auth login Image](https://github.build.ge.com/predix-mobile/PredixMobileSDK_iOS_Demo/blob/features/HowTo_NativeAuthentication/GuildImages/43823420394729.png)

Now when you enter valid credentials and hit login you should see the following result on your screen:

> **Note:** if you are using our example UAA instance the credentials for the username and password is: demo

![UAA loggedin image](https://github.build.ge.com/predix-mobile/PredixMobileSDK_iOS_Demo/blob/features/HowTo_NativeAuthentication/GuildImages/564546456445656456456.png)

## Next Steps

That's it!  Now you have successfully started working with the PredixSDKForiOS!

For more information about authentication please checkout our other guides and examples (Coming Soon!)

For other features please checkout our main guide here (Coming Soon!)

If you want to check out the awesome UI framework checkout PredixUIKit guides here (Coming Soon!)
