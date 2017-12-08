# PredixSDKforiOS

The Predix SDK for iOS is the easiest way to integrate with Predix services.
For a complete list of features, see the [features list](https://github.com/PredixDev/PredixSDKForiOS/wiki).

## Prerequisites

This guide assumes you are comfortable using Xcode, the Swift programming language, and the Swift coding concepts.  If you are not already familiar with these technologies and concepts you may want to consider reading Apple's [Getting Started documentation](https://developer.apple.com/library/content/referencelibrary/GettingStarted/DevelopiOSAppsSwift/) before continuing with this guide.

**Before you begin:**

* Read the [README](https://github.com/PredixDev/PredixSDKForiOS/blob/master/README.md) file
* Download Xcode 9.2 or later
* Download and install the latest version of Carthage
* If you are behind a firewall/proxy, access GitHub from the Mac Terminal

   
 ## **Installing and Configuring the PredixSDKForiOS**

You can install the SDK using [Carthage](https://github.com/PredixDev/PredixSDKForiOS/wiki/Getting-Started#using-carthage)  **or** [Downloading Binaries](https://github.com/PredixDev/PredixSDKForiOS/wiki/Getting-Started#downloading-binary)

### Using Carthage

1. Open Xcode and create a new project, *Single View App* . 
   
   **File** > **New** > **Project** > **iOS** > **Single View App**

2. If you haven’t already, install the latest version of [Carthage](https://github.com/Carthage/Carthage).
3. Create a file named `cartfile` in your project.
4. Enter the following dependencies into the `cartfile`:
```
binary "https://raw.githubusercontent.com/PredixDev/PredixSDKForiOS/master/Carthage/ios.json" >= 0.7
```
5. Run `carthage update` in terminal.
6. `PredixSDK.framework` is available at ./Carthage/Build/iOS.


### Downloading Binary

​	  Download the latest PredixSDKForiOS framework from:  <https://github.com/PredixDev/PredixSDKForiOS/releases>


## **Adding the SDK to your Project**


1. Open your application's Xcode project.

3. Create a **Frameworks** group in your project.

4. Open downloaded framework using finder (typically in `~/Downloads/PredixMobileSDK_iOS_vX.X.zip`) or grab from the Carthage build.

5. Drag the **PredixSDK.framework** into the **Frameworks** group of Xcode's **Project Navigator**. 

6. Navigate to project/TARGETS/_target_/ and select the **General** tab in your project.

7. Scroll down to the `Embedded Binaries` section and add the `PredixSDK.framework` from **Frameworks** group.

  ​

  ![Add SDK to Project Image](files/GuildImages/bed57a2e-bd76-11e7-9a69-07bc1b51b258.png)


### **Adding the Module Map**

PredixSDKForiOS internally utilizes CouchbaseLite for syncing with the backend and it is written in Objective-C. Xcode requires a module map file so that PredixSDKForiOS can use CouchbaseLite module.

**Note**: You must create a `module.modulemap` file and add it to your project. 
          If you attempt to navigate to the **ViewController.swift** file and add an import for `PredixSDK` without  adding a `module.modulemap` file, you will encounter the following error as soon as you build your project using the `CMD + B` command.

  `Missing required module 'CouchbaseLite' `

![Module Map Missing Error Image](files/GuildImages/36290388-bd78-11e7-9327-50d7f05898ab.png)

1. Create a folder group called CouchbaseLite .
2. Create an "Empty" file in the CouchbaseLite group and name it `module.modulemap` (CouchbaseLite/module.modulemap). 

3. Add the following content to the `module.modulemap` file : 


```swift
module CouchbaseLite {
    export *
}
```

The **module.modulemap** file should look like the following:

![Module Map Project](files/GuildImages/mm340234234324324-234324324.png)

4. Select your project and then select the non-test target under *targets*.
5. Select the *Build Settings* tab and search for `import paths`.
6. Locate the `Swift Compiler - Search Paths` section and update the `Import Paths` value with `$(SRCROOT)/$(PRODUCT_NAME)` ![module map build settings](files/GuildImages/97d0dc1e-bd78-11e7-9a1a-644b6e3334db.png)

**NOTE:** If you have `Show Setting Names` enabled in the editor menu the Setting name of the key will be `SWIFT_INCLUDE_PATH` instead of `Import Paths`

7. Enter `CMD+B` to build the project again, compiler should be able to find the missing CouchbaseLite module by now.

The following screenshot shows how the project structure looks like after you build the project:


![screen shot 2017-10-24 at 11 00 57 am](files/GuildImages/da230c9a-bd78-11e7-9e72-91e27fb8de87.png)


**Congratulations!**  You have successfully completed the Getting Started with the PredixSDKForiOS

## Next Steps
If you want to continue learning more about developing iOS applications on Predix visit our [How to use PredixUIKit guide](Coming Soon!)

You can download the complete project [here](files/Examples/GettingStarted.zip)

## Related Documentation
For more information about authentication, see authentication guides and examples (Coming Soon!)

For any other features, see our main guide here (Coming Soon!)