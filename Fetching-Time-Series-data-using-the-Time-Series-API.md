# **Pre-Release documentation  This guide will not work until the RC version of the SDK is made available and this message removed :)**

The goal of this guide is to show you how to use the Time Series API provided by Predix SDK For iOS to retrieve time series data from the Predix Time Series Service. 

**Note:**  This guide does not cover setting up a Time Series service, for more information about the service please visit the [Predix Time Series service documentation](https://docs.predix.io/en-US/content/service/data_management/time_series/)

## Prerequisites

You must have:

* Completed all tasks from our Getting Started Guide
* Some familiarity with the [Predix Time Series service](https://docs.predix.io/en-US/content/service/data_management/time_series/)
* Knowledge of Xcode's [Interface Builder](https://developer.apple.com/library/content/referencelibrary/GettingStarted/DevelopiOSAppsSwift/BuildABasicUI.html)
* Experience in connecting the Xcode Interface Builder elements (IBOutlets and IBActions) to a Swift UIViewController

## **Before you begin**

The Predix Time Series service currently does not support user based authentication via UAA.  Instead you must use an implicit grant or client credential (clientID and clientSecret auth).  For that reason you should configure 

## **Create a New Project**

  Open XCode and create a *Single View App* Xcode 
 
  **File** > **New** > **Project** > **iOS** > **Single View App**

  Then configure the SDK like you did in the Getting Started Guide.

**NOTE:** If you have trouble with the section please visit the Getting Started Guide.

## **Creating a view interface**

We are going to create a simple view that will let us send the Time Series Request and view the Time Series response.

1. Open the main Storyboard and modify the view that is present to add a button and a label.

**[Image here]**

2. Wire up the `IBOutlets` and `IBActions` 

**[Image here]**

## **Fetching Time Series data**

Now we need to add some code to fetch the time series data.  

1. Open the ViewController class and import the `PredixSDK`

```swift
import UIKit
import PredixSDK

class ViewController: UIViewController {
        
    @IBOutlet weak var tagNamesTextView: UITextView!
    @IBOutlet weak var tagNamesLabel: UITextField!
    @IBOutlet weak var dataPointsTextView: UITextView!
}
```

2. Now create a variable to hold our TimeSeriesManager

```swift
import UIKit
import PredixSDK

class ViewController: UIViewController {
        
    @IBOutlet weak var tagNamesTextView: UITextView!
    @IBOutlet weak var tagNamesLabel: UITextField!
    @IBOutlet weak var dataPointsTextView: UITextView!
    private var timeSeriesManager: TimeSeriesManager?
}
```

3. Next we need to create a configuration and the TimeSeriesManager
4. In the UIViewControllers `ViewDidLoad` method create a TimeSeriesManagerConfiguration and TimeSeriesManager

```swift
class ViewController: UIViewController {
...
override func viewDidLoad() {
    super.viewDidLoad()
        
    var config: TimeSeriesManagerConfiguration = TimeSeriesManagerConfiguration()

    config.hostUrl = "https://time-series-store-predix.run.aws-usw02-pr.ice.predix.io"
    config.predixZoneId = "6a1487bd-afb6-40b8-929c-ca872c958f74"
    config.UAABaseUrl = "https://3311caf6-6548-4c24-a86c-29ee5c6acc5c.predix-uaa.run.aws-usw02-pr.ice.predix.io"
    config.UAAClientId = "app_client_id"
    config.UAAClientSecret = "secret"

    self.timeSeriesManager = TimeSeriesManager(configuration: config)
}
...

}
```

**NOTE:**  Because Time Series does not allow User Tokens, the UAA token obtained from the AuthenticationManager can not be used with the TimeSeriesManager.  Instead the Predix SDK for iOS will fetch the UAA token using a client credential but you must provide the UAA endpoint, Client ID and Client Secret for the UAA instance that is protecting the Time Series Service.

5.  Now that we have our TimeSeriesManager created and configured we can fetch the tags for our Time Series Service.  To achieve this add the following code to the `fetchTags` IBOutlet we created earlier.

```swift
@IBAction func fetchTags(_ sender: Any) {
    self.timeSeriesManager?.fetchTagNames { (tags, error) in
        if let tagNames = tags {
            tagNamesTextView.text = tagNames.joined(separator: ",")
        } else if let anError = error {
            tagNamesTextView.text = error?.localizedDescription
        } else {
            tagNamesTextView.text = "unknown issue fetching tags"
        }
    }
}
```

6. Now that we have the Tags that are available we can fetch the Time Series data points for a given set of tags.  Add the following code to fetch data points for the tags typed in by the user.

```swift
@IBAction func fetchDataPoints(_ sender: Any) {
    guard let tagNames = tagNamesLabel.text?.split(separator: ",") else {
        self.dataPointsTextView.text = "can't fetch tags unless the tag names are in the proper format.  The tag names input format should look like: tag1,tag2"
        return
    }
    
    let dataPointsRequest = DataPointRequest(tagNames: tagNames)
    self.timeSeriesManager?.fetchLatestDataPoints(request: dataPointsRequest) { (results, error) in
        if let anError = error {
            dataPointsTextView.text = error?.localizedDescription
        } else if let dataPoints = results?.dataPoints {
            var responseString = ""
            for dataPoint in dataPoints {
                responseString = responseString + "------------------------------------------\n"
                responseString = responseString + "\(dataPoint.tagName): \(dataPoint.results)\n"
                responseString = responseString + "------------------------------------------\n"
            }
            dataPointsTextView.text = responseString
        } else {
            dataPointsTextView.text = "unknown issue fetching data points"
        }
    }
}
```

The above block of code is simply putting some simple data about the tag data points into the UITextField, however, there are many more properties that can be accessed from the [TagDataPointResponse]() model.
