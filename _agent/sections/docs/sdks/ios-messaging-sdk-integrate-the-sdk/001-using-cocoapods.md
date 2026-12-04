---
type: Excerpt
canonical_url: https://developer.webex.com/docs/sdks/ios-messaging-sdk-integrate-the-sdk
lane: production
source_revision: cms-sha256:dd6cd4820a05a2a89b991b29500ca5881bfa2138616e10838d20216ae6c2069f
publication_state: verified_published_snapshot
heading_hierarchy:
- Using CocoaPods
context_status: requires_parent_review
---

> Documentation excerpt. Cite [the canonical article](https://developer.webex.com/docs/sdks/ios-messaging-sdk-integrate-the-sdk). [Full Markdown](../../../../../docs/sdks/ios-messaging-sdk-integrate-the-sdk.md). Dependencies are not exhaustively verified; read the full article for cross-section procedures or missing context.

## Article introduction

You can integrate the Webex iOS SDK into your app using either [CocoaPods](http://cocoapods.org) or Swift Package Manager.

## Selected section

## Using CocoaPods



> **Warning**
>
> On December 2, 2026, CocoaPods trunk will stop accepting new pod versions. Existing CocoaPods integrations will keep working, but you must use Swift Package Manager to get later Webex iOS SDK releases. See the [CocoaPods trunk read-only plan](https://blog.cocoapods.org/CocoaPods-Specs-Repo/).





> **Info**
>
> Swift Package Manager is supported from WebexSDK 3.17.0 onward. Both channels deliver the same binaries. For Swift Package Manager, see [Using Swift Package Manager](https://developer.webex.com/docs/sdks/ios-messaging-sdk-integrate-the-sdk#using-swift-package-manager).



Follow the steps in this article to create a new Xcode workspace that will use CocoaPods to install the SDK.

Assuming you already have an Xcode project, for example, `MyWebexApp`, here are the steps to integrate the Webex iOS SDK into your Xcode project using [CocoaPods](http://cocoapods.org):

1. Install CocoaPods:

    ```bash
    gem install cocoapods
    ```

2. Setup CocoaPods:

    ```bash
    pod setup
    ```

3. The Mobile iOS SDK comes in multiple flavors. If your use case requires only messaging flows, consider using the size-optimized `WebexSDK/Message` SDK. If you need features beyond messaging, use the full SDK, `WebexSDK`. Create a new file, `Podfile`, with the following content in your `MyWebexApp` project directory:

    ```bash
    source 'https://github.com/CocoaPods/Specs.git'
    ```

    - Full SDK : WebexSDK

    ```bash
    target 'WebexDemoApp' do
      platform :ios, '15.0'
      pod 'WebexSDK'
    end
    ```

    - Messaging SDK : WebexSDK/Message

    ```bash
    target 'WebexDemoApp' do
      platform :ios, '15.0'
      pod 'WebexSDK/Message'
    end
    ```

4. Install the Webex iOS SDK from your `MyWebexApp` project directory:

    ```bash
    pod install
    ```

5. Add an entry, `GroupIdentifier`, to your app’s `Info.plist` with the value as your app's `GroupIdentifier` (required so we can retrieve a path to the local data warehouse).

6. Modify the `Signing & Capabilities` section in your Xcode project as follows:

   ![Signing and Capabilities](https://images.contentstack.io/v3/assets/bltd74e2c7e18c68b20/blt7596691b1414d4a7/signing_and_capabilities.png)

A sample app that implements this SDK with source code can be found at [https://github.com/webex/webex-ios-sdk-example](https://github.com/webex/webex-ios-sdk-example).



> **Info**
>
> The sample app is for illustration purposes only and is not meant for production environments.
