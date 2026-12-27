# AppTelepath iOS SDK

**Remote debugging for iOS apps, built for AI coding agents.**

[![Release](https://img.shields.io/github/v/release/AppTelepath/AppTelepath-iOS?color=0a84ff)](https://github.com/AppTelepath/AppTelepath-iOS/releases)
[![Platform](https://img.shields.io/cocoapods/p/AppTelepath.svg?color=555)](https://cocoapods.org/pods/AppTelepath)
[![iOS 13+](https://img.shields.io/badge/iOS-13%2B-555)](https://apptelepath.com/)
[![License](https://img.shields.io/badge/license-Commercial-555)](LICENSE)

Official binary releases of the AppTelepath iOS SDK. The source code is not published here.

Add the SDK to a debug build, and an AI coding agent can inspect the running app remotely: logs, network traffic, view hierarchy, screenshots, database and sandbox, crash and performance reports, plus weak-network, GPS and push simulation. Agents connect through the hosted [AppTelepath](https://apptelepath.com/) service and its remote MCP endpoint; the same device can be driven from the web console.

## Install

```ruby
source 'https://github.com/AppTelepath/AppTelepath-iOS.git'
source 'https://cdn.cocoapods.org/'

pod 'AppTelepath', '~> 3.10.0', :configurations => ['Debug']
```

Include this public Specs source for version 3.8.2 and later. [CocoaPods Trunk is read-only](https://blog.cocoapods.org/CocoaPods-Specs-Repo/) and no longer accepts new versions.

The original pod name, `Telepath`, is available from the same source. Both names install the same binary — pick one, do not add both. Either way the import is unchanged:

```swift
#if TELEPATH_ENABLED
import Telepath
Telepath.start()
#endif
```

Documentation, workspace setup and the MCP endpoint: **[apptelepath.com](https://apptelepath.com/)**

## Use

For trusted, authorized development and testing builds only. Do not place a workspace credential in an App Store configuration or commit one to source control.

## Releases

Each [release](https://github.com/AppTelepath/AppTelepath-iOS/releases) contains the XCFramework archive with third-party notices and license texts. The published podspec pins the archive checksum.

## Support

[Open an issue](https://github.com/PsionicLab/AppTelepath-iOS/issues) for integration problems — never include workspace tokens, captured traffic, screenshots or other private data. Security reports: see [SECURITY.md](SECURITY.md).

## License

Proprietary software. See [LICENSE](LICENSE) for the licensing entity and terms. Third-party components remain governed by their accompanying licenses and notices.
