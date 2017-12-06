# PredixSDKforiOS

The Predix SDK for iOS is the easiest way to integrate with Predix services.

### features

For a list of all features please checkout our [features list](https://github.com/PredixDev/PredixSDKForiOS/wiki) from the main documentation page 

## Prerequisites

This guide assumes you are familiar with Xcode, the Swift programming language, and the Swift coding concepts.  If you are not already familiar with these technologies and concepts you may want to consider reading Apple's [Getting Started documentation](https://developer.apple.com/library/content/referencelibrary/GettingStarted/DevelopiOSAppsSwift/) before continuing with this guide.

**Also make sure that you have:**

* Read the [README](https://github.com/PredixDev/PredixSDKForiOS/blob/master/README.md) file.
* Downloaded the required software.

## **Creating a New Project**

  Open XCode and create a *Single View App* Xcode 
 
  **File** > **New** > **Project** > **iOS** > **Single View App**

## **Installing and Configuring the PredixSDKForiOS**

You can choose to install the SDK using [Carthage](https://github.com/PredixDev/PredixSDKForiOS/wiki/Getting-Started#using-carthage) **or** by downloading the binary from our GitHub repository.  

### Using Carthage

1. If you haven’t already, install the latest version of Carthage.
2. Create a file named `cartfile`.
3. Enter the following dependencies into the `cartfile`:
```
binary "https://raw.githubusercontent.com/PredixDev/PredixSDKForiOS/master/Carthage/ios.json" >= 0.7
```
4. Run `carthage update`.
5. `PredixMobileSDK.framework` is available at ./Carthage/Build/iOS .

### Downloading Binary

​	  Download the latest PredixSDKForiOS framework from <https://github.com/PredixDev/PredixSDKForiOS/releases>


## **Adding the SDK to Project**

1. Open your application's Xcode project.

2. Create a **Frameworks** group in your project.

3. Open downloaded framework using finder (typically in `~/Downloads/PredixMobileSDK_iOS_vX.X.zip`) or grab from the Carthage build.

4. Drag the **PredixMobileSDK.framework** into the **Frameworks** group of Xcode's **Project Navigator**. 

5. Navigate to project/TARGETS/<target>/ and select the **General** tab in your project.

6. Scroll down to the `Embeded Binaries` section and add the `PredixMobileSDK.framework` from **Frameworks** group.

  ​

  ![Add SDK to Project Image](files/GuildImages/bed57a2e-bd76-11e7-9a69-07bc1b51b258.png)


### **Adding the Module Map**

PredixSDKForiOS internally utilizes CouchbaseLite for syncing with the backend and it is written in Objective-C. Xcode requires a module map file so that PredixSDKForiOS can use CouchbaseLite module.

1. Navigate to the **ViewController.swift** file and add an import for `PredixMobileSDK`.
2. As soon as you try to build the project `CMD + B` you will see the following error -> `Missing required module 'CouchbaseLite`.


![Module Map Missing Error Image](files/GuildImages/36290388-bd78-11e7-9327-50d7f05898ab.png)

3. To fix the above error, create a folder group called CouchbaseLite .
4. Create an "Empty" file in the CouchbaseLite group and name it `module.modulemap` (CouchbaseLite/module.modulemap). 

5. Add the following content to the `module.modulemap` file : 


```swift
module CouchbaseLite {
    export *
}
```

The **module.modulemap** file should look like the following:

![Module Map Project](files/GuildImages/mm340234234324324-234324324.png)

5. Select your project and then select the non-test target under *targets*.
6. Select the *Build Settings* tab and search for `import paths`.
7. Locate the `Swift Compiler - Search Paths` section and update the `Import Paths` value with `$(SRCROOT)/$(PRODUCT_NAME)` ![module map build settings](files/GuildImages/97d0dc1e-bd78-11e7-9a1a-644b6e3334db.png)

**NOTE:** If you have `Show Setting Names` enabled in the editor menu the Setting name of the key will be `SWIFT_INCLUDE_PATH` instead of `Import Paths`

8. Enter `CMD+B` to build the project again, compiler should be able to find the missing CouchbaseLite module by now.

The following screenshot shows how the project structure looks like after you build the project:


![screen shot 2017-10-24 at 11 00 57 am](files/GuildImages/da230c9a-bd78-11e7-9e72-91e27fb8de87.png)


**Congratulations!**  You have successfully completed the Getting Started with the PredixSDKForiOS

## Next Steps
If you want to continue learning more about developing iOS applications on Predix visit our [How to use PredixUIKit guide](Coming Soon!)

You can download the complete project [here](files/Examples/GettingStarted.zip)

## Related Documentation
For more information about authentication, see authentication guides and examples (Coming Soon!)

For any other features, see our main guide here (Coming Soon!)