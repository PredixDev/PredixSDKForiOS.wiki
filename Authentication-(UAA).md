The Predix SDK for iOS has support for interfacing with [Predix UAA](https://docs.predix.io/en-US/content/service/security/user_account_and_authentication/) and supports several forms of UAA authentication.

### UAA integration for Predix SDK for iOS features
* Native authentication using User Credentials
* WebView authentication using Authorization Code Grant
* RefreshToken authentication using Biometrics (TouchID and FaceID)
* Client Credential authentication for applications that do not use a Username and Password to protect their applications.

### iOS features that can be used with UAA for Predix SDK for iOS

* Native UI login
* UIWebView login
* WKWebView login
* SafariViewController login
* SFAuthenticationSession

### Use biometric authentication

The SDK will work with TouchID and FaceID out of the box, simply tell the Authentication API that you want to use biometric authentication and the SDK will do the work for you.

### Usernames and passwords are never stored

Usernames and Passwords are never stored by the SDK and tokens are secured in Apple's device Keychain and can only be accessed by the user who stored them.

### Next Steps

* Visit the [How-to guides](https://github.com/PredixDev/PredixSDKForiOS/wiki)
* Check out the [AuthenticationManager code documentation](http://predixdev.github.io/PredixMobileSDK/iOS/Classes/AuthenticationManager.html)
* See the [example applications]()