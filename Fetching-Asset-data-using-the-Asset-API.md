# **Pre-Release documentation - Asset documentation is not complete!**

The goal of this guide is to show you how to use the Asset API provided by Predix SDK For iOS to retrieve time series data from the Predix Asset Service. 

**Note:**  This guide does not cover setting up a Asset service, for more information about the service please visit the [Predix Asset service documentation](https://docs.predix.io/en-US/content/service/data_management/asset/)

## Prerequisites

You must have:

* Completed all tasks from our Getting Started Guide
* Some familiarity with the [Predix Asset service](https://docs.predix.io/en-US/content/service/data_management/asset/)
* Knowledge of Xcode's [Interface Builder](https://developer.apple.com/library/content/referencelibrary/GettingStarted/DevelopiOSAppsSwift/BuildABasicUI.html)
* Experience in connecting the Xcode Interface Builder elements (IBOutlets and IBActions) to a Swift UIViewController

## **Create a New Project**

  Open XCode and create a *Single View App* Xcode 
 
  **File** > **New** > **Project** > **iOS** > **Single View App**

  Then configure the SDK like you did in the Getting Started Guide.

**NOTE:** If you have trouble with the section please visit the Getting Started Guide.

## **Creating a view interface**

We are going to create a simple view that will let us send the Asset Request and view the Asset response.

1. Open the main Storyboard and modify the view that is present to add a button and a label.

**[Image here]**

2. Wire up the `IBOutlets` and `IBActions` 

**[Image here]**

## **Fetching Time Series data**

Now we need to add some code to fetch the Asset data.  

1. Open the ViewController class and import the `PredixSDK`

```swift
import UIKit
import PredixSDK
```

