The goal of this guide is to show you how to use the Predix SDK For iOS **Authentication API** to authenticate a user for your application using a native UI for the authentication screen.

## Prerequisites

You must have:

* Completed the Getting Started Guide
* Knowledge of Xcode's [Interface Builder](https://developer.apple.com/library/content/referencelibrary/GettingStarted/DevelopiOSAppsSwift/BuildABasicUI.html)
* Experience in connecting the Xcode Interface Builder elements (IBOutlets and IBActions) to a Swift UIViewController

## **Create the Authentication UI Login Screen**

Modify your story board to create a screen that you can use to allow your users to input their user credentials.

1. Open Xcode and re-open the **Getting Started** project from the previous guide or create a new _single view application_.
2. Select the applications `Main.storyboard`.
3. Then, select the first `ViewController` in the storyboard.
4. Drag in some `UILabels`, `UITextFields`, and a `UIButton` for your login screen.  
Following is an example of a simple login screen that we have put together for this guide.

![Authentication UI Image](files/GuildImages/5053af00-bd79-11e7-84df-bd54625a78b2.png)

5. Assign the `IBOutlets` and an `IBAction` in the `ViewController.swift`.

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

6.Hit the **run** button in Xcode. You should see the login button in simulator/device.

![FirstRun](files/GuildImages/firstRun.png)

## **Authenticate with UAA**

> **Note:** This guide does not cover the instructions to set up a UAA service, for more information on UAA Service, see  <https://www.predix.io/services/service.html?id=1172>

> **Note:** [Authentication](http://predixdev.github.io/PredixMobileSDK/iOS/Classes/AuthenticationManager.html)	 documentation and other examples are available at: <https://github.build.ge.com/predix-mobile/iOSAuthenticationExampleApps>

1. Make your `ViewController` a `ServiceBasedAuthenticationHandlerDelegate` .

```swift

import UIKit
import PredixMobileSDK

class ViewController: UIViewController, ServiceBasedAuthenticationHandlerDelegate {
   ...
}
```

2. Create a couple of class properties to hold your credential provider and authentication manager.

```swift

class ViewController: UIViewController, ServiceBasedAuthenticationHandlerDelegate {
    ...
    private var credentialProvider: AuthenticationCredentialsProvider?
    private var authenticationManager: AuthenticationManager?
}
```

For your convenience, we have defined a function in the `ViewController` to handle updating the lable text on the main thread so that you don't have to define this task multiple times in the code.

```swift
class ViewController: UIViewController, ServiceBasedAuthenticationHandlerDelegate {
...

private func updateStatusText(message: String) {
    DispatchQueue.main.async {
        self.statusLabel.text = message
    }
}
```

3. Create an authentication configuration and an authentication manager.  
In the `ViewControllers` `ViewDidLoad` method, add the following code:

```swift
override func viewDidLoad() {
    super.viewDidLoad()
        
    //Creates an authentication manager configuration configured for your UAA instance.  You can also define the baseURL, clientId, and clientSecret in your info.plist file. To simplify the usage, we have defined these in configuration below:
    var configuration = AuthenticationManagerConfiguration()
    configuration.baseURL = URL(string: "https://predixsdkforiosdemo.predix-uaa.run.aws-usw02-pr.ice.predix.io")
    configuration.clientId = "NativeClient"
    configuration.clientSecret = "test123"

    //Create an online handler so that we can tell the authentication manager we want to authenticate online
    let onlineHandler = UAAServiceAuthenticationHandler()
    onlineHandler.authenticationServiceDelegate = self

    //Create an authentication manager with our UAA configuration, set UAA as our authorization source, set the online handler so that the manager knows that you want to perform an online authentication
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


## Apply the Authentication Logic

You need to implement a few delegate methods so that your controller can react to events that happen during the authentication process.


1. Implement the credential provider method as shown below:

```swift
func authenticationHandler(_ authenticationHandler: AuthenticationHandler, provideCredentialsWithCompletionHandler completionHandler: @escaping AuthenticationCredentialsProvider) {
    //Set your credential provider so that when you sign-in you can pass the username and password from the text fields to the authentication manager
    credentialProvider = completionHandler
}
```

2. Implement two additional methods that will be called in the event of an error or if the user is unable to authenticate because of entering bad credentials

```swift
public func authenticationHandler(_ authenticationHandler: PredixMobileSDK.AuthenticationHandler, didFailWithError error: Error) {
    updateStatusText(message: "Authentication failed: \(error)")
}
    
public func authenticationHandlerProvidedCredentialsWereInvalid(_ authenticationHandler: AuthenticationHandler) {
    updateStatusText(message: "Invalid username and/or password")
}
```

3. After applying all the authentication logics, lets call it from the login button IBAction. Replace the `@IBAction func signInPressed(_ sender: Any)`  logic with following code:

```swift
@IBAction func signInPressed(_ sender: Any) {
    updateStatusText(message: "Authentication credentials received, sending request to UAA")
    //Give the username and password to the credential provider
    credentialProvider?(self.usernameTextField.text ?? "", self.passwordTextField.text ?? "")
}
```

4. Click on the **run** button in Xcode and then click the login *Button*, you should see a login screen similar to the following:

![UAA Auth login Image](files/GuildImages/43823420394729.png)

5. Enter valid credentials and click on the login button. 
You will see the following on your screen:

> **Note:** If you are using our example UAA instance, use “demo” as the username and password credentials. 

![UAA loggedin image](files/GuildImages/564546456445656456456.png)
77
## Next Steps

* Check out the [AuthenticationManager API documentation](http://predixdev.github.io/PredixMobileSDK/iOS/Classes/AuthenticationManager.html)
* Check out the [example project](https://github.com/PredixDev/PredixSDKForiOS/tree/master/Examples/Authentication/NativeAuthenticationDemo)