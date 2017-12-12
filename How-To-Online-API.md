The goal of this guide is to show you how to use the Online API provided by Predix SDK For iOS to make network requests to a Predix Cloud application or service.

## Prerequisites

* Completed the Getting Started Guide
* Completed the Authentication with native UI Guide
* Knowledge of Xcode's [Interface Builder](https://developer.apple.com/library/content/referencelibrary/GettingStarted/DevelopiOSAppsSwift/BuildABasicUI.html)
* Experience in connecting the Xcode Interface Builder elements (IBOutlets and IBActions) to a Swift UIViewController

## **Getting a Bearer token from UAA**

Using the Authentication with native UI Guide as a base we are going to bring in the Authentication Manager and views from that project and wire up and authentication screen that takes us to a screen where we can simply press a button and send a request to a service in Predix without having to do anything with the UAA bearer token.

Given we are going to reference that example for authentication I you haven't visited the Authentication with native UI Guide I would suggest completing that guide first and then coming back.

### Adding a new View Controller

1. Open the project and create a new UIViewController (File->New->File...) **Image here**
2. When prompted select `Cocoa Touch Class` **Image here**
3. Give the class a name like `OnlineAPIViewController` and make sure it is a Subclass of: `UIViewController` **Image here**
4. Once you have created the new UIViewController Go to the main StoryBoard and drag in a new View Controller **Image here**
5. Modify the View Controller so that it has a `Custom Class` that matches the name of the UIViewController you created on step 3 **Image here**
6. Add a button and two labels **Image here**
7. Select the login view from the StoryBoard and add a manual segues that connects to the view View Controller **Image here**
8. Select the StoryBoard Segue and provide a name in the Identifier field.  In our example I used `onlineAPI` **Image here**
9. Now you need to add your new View Controllers IBOutlets and IBAction to your UIViewController **Image here**

### Making an online API Call

1. In your newly created IBAction add the following code

```swift
@IBAction func sendOnlineRequest(_ sender: Any) {
    let url = URL(string: "https://predixsdkhelloapi.run.aws-usw02-pr.ice.predix.io/hello")!
    self.statusLabel.text = "sending request to \(url.absoluteString)"
    let task = URLSession.predix.dataTask(with: url) { (data, response, error) in
        DispatchQueue.main.async {
            if let urlResponse = response as? HTTPURLResponse {
                self.statusLabel.text = "got a response from \(url.absoluteString): statusCode: \(urlResponse.statusCode)"
            } else {
                self.statusLabel.text = "got a response"
            }
                
            if let requestError = error {
                self.statusLabel.text = "bad response from request: \(requestError)"
                return
            }
                
            if let jsonData = data, let json = try? JSONSerialization.jsonObject(with: jsonData, options: JSONSerialization.ReadingOptions(rawValue: 0)) {
                self.responseLabel.text = "\(json)"
            } else {
                self.statusLabel.text = "could not parse response data"
            }            
        }
    }
        
    task.resume()
}
```
If everything worked you should see a status of 200 and a response body.

Status Label:

```
got a response from https://predixsdkhelloapi.run.aws-usw02-pr.ice.predix.io/hello: statusCode: 200
```

Response Label:
```
{
text = "Hello from A Predix Service Protected by UAA";
}
```

## Next Steps

* Check out the [AuthenticationManager API documentation](https://predixdev.github.io/PredixSDKForiOS/Extensions/URLSession.html)
* See the [example applications](https://github.com/PredixDev/PredixSDKForiOS/tree/master/Examples/OnlineAPI)


