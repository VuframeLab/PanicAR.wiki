# PanicAR Framework

## News

**January 20th, 2012: v1.20 beta-access** major update including tracking improvements and shift from OpenGL to UIKit. Check the Migration Guide to learn how to upgrade an App using a older revision of PanicAR.

**04-08-2011: v1.05 final and stable on master branch (iOS 5 compatible)** Includes hot-fix for iOS 5 (see issues). Updated documentation online.

**26-07-2011: new ARNotes version available on the App Store (no iOS 5 compatible)**

**19-07-2011: public access to v1.05 (development branch)** Adds access to the highly optimized release build of the framework for licensees.

**18-07-2011: release of v1.04** Includes hot-fix for iOS 5 (see issues). Updated documentation online.

---

# What's PanicAR

* PanicAR is out-of-the-box location-based Augmented Reality for iOS!
* This public repository contains everything you need to integrate Augmented Reality functionality in your app.
* It will take you less than an hour (and you won't have to deal with any advanced math).
* PanicAR features UIKit-driven AR objects for maximal performance and ease of use.
* The Framework contains set of template and standard assets to get your very own AR features up and running in no time.
* PanicAR is highly customizable and will save any developer at least a week worth of development time.

![PanicAR Augmented Reality](http://stuff.azeitler.com/PanicAR/par_marker1.PNG) - ![PanicAR Radar View](http://stuff.azeitler.com/PanicAR/par_radar.PNG)

---

# Features
* Augment geo-locations by overlaying Markers (tags, labels, images) in a live camera feed
* easily to integrate in any existing iOS App
* support for iPhone 4 and iPhone 3Gs (iPad coming soon)
* supports two types of AR-Views: Marker View and Radar View
* template-based rendering of Markers allows for fast and easy customization of the AR UI
* design Marker templates directly in Interface Builder (like any other UI)
* OpenGL-driven rendering of AR-Views
* fast sorting, stacking and display of Markers
* complete set of template Assets (gfx, xib-files, etc.)
* and most important: no dealing with any OpenGL or advanced Math

---

# Requirements

* Minimum: iOS 4.0
* Recommended: iOS 5.0
* Devices: 
 *  iPhone 3Gs
 *  iPhone 4
 * iPhone 4Gs
 * iPad (no camera feed)
 * iPad 2

---

# Getting Started

1. Download or checkout the lastest revision of the Framework and Demo Project (i.e. this repository)
2. Open the Demo Project in XCode and build the Demo directly to your Device
3. Should you have any trouble with 2., then checkout the [[Requirements]] and the [[Manual]]
4. Read about the Limitations of the Demo Framework in [[Framework Versions & Demo Limitations]]
5. Check in with the [[Best Practices]] section and the [Issue Tracker](http://github.com/doPanic/PanicAR/issues)
6. [Purchase a License](http://dopanic.com/ar/)


---

# Changelog

Check the [Changelog file](empty) in the repository.

---

# Manual

step-by-step guide for new users

## [[Integrate in existing App]] 


---

# Best Practices

get tips on how to tackle common yet tricky coding situations

## [[Current Revision]]

[Old Revision](http://github.com/doPanic/PanicAR/wiki/Best-practices-(old,-pre-1.2-revision))

---

# API Reference

Available at: [http://docs.dopanic.com/panicar/](http://docs.dopanic.com/panicar/)

---

# Commercial License

Visit our Product Page to purchase a license: [www.dopanic.com/ar](http://www.dopanic.com/ar)

---

# Framework Versions

## Development Build

This public repository contains a fully-functional copy of the **DEVELOPMENT BUILD** of the PanicAR Framework. The development build includes debug functionality and is not for use in production apps and for release on the App Store (see below).

## Release Build

The **RELEASE BUILD** of the framework is also included in the repository. The release build is highly optimized for production use and does not contain any debug functionality (whereas the development build does).

## Demo Mode & API Key

The PanicAR Framework requires an API-key to unlock all functionality. As long as **no valid API key** is provided during initialization, the demo version will display watermarks in the AR view and on POI Labels.
You are not allowed to submit any Apps to the App Store without obtaining an valid API key before hand.

---

# [[Troubleshooting]]

Help with day-to-day questions or problems; workarounds, bug-fixes and FYIs;

---