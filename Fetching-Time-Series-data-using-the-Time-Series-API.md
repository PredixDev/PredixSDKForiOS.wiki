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

**TODO:  Add more about the configuration**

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