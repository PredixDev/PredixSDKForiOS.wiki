## Overview

The Predix SDK for iOS Online API allows you to tie a UAA authentication session to a network request.  By tying a UAA authentication session to a network request the SDK will manage the bearer token and the population of the authorization header for the developer.  This allows developers to focus on their application logic and removing the worry about how to manage the bearer token for their network requests to Predix.

## Features

* Requests to Predix services or server side apps automatically populated the bearer token for you.
* Trace IDs are automatically generated so a request can be traced and diagnosed using tools like Splunk.

Next Steps

* Visit the [How-to guides](https://github.com/PredixDev/PredixSDKForiOS/wiki)
* Check out the [Online API documentation](https://predixdev.github.io/PredixSDKForiOS/Extensions/URLSession.html)
* See the [example applications]()

