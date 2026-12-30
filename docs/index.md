## Welcome to News from&nbsp;_<span translate="no">Loop and Learn</span>_

_Master Your DIY `Closed-Loop` Insulin Delivery System_

Published on 31 December 2026

- - -

## In this edition:

* [Don’t Panic: We Can Help!](#dont-panic-we-can-help)
* [Xcode Cloud: A New Build Option](#xcode-cloud-a-new-build-option)
	* [Build Now or Wait?](#build-now-or-wait)
	* [Short Steps for Xcode Cloud](#short-steps-for-xcode-cloud)
	* [Customizations Are Coming to Xcode Cloud](#customizations-are-coming-to-xcode-cloud)
* [Version Updates](#version-updates)
	* [Loop 3.14.17](#loop-31417)
	* [Trio 1.1.0](#trio-110)
	* [LoopFollow 9.0 and 9.1.0](#loopfollow-90-and-910)
* [Don’t Wait Until Your Build Is About to Expire!](#dont-wait-until-your-build-is-about-to-expire)
* [New to Looping? Start Here!](#new-to-looping-start-here)
* [A Conversation with Nightscout Foundation’s Wes Nordgren](#a-conversation-with-nightscout-foundations-wes-nordgren)
* [A Big Step Forward for Open-Source AID in the 2027 ADA Standards](#a-big-step-forward-for-open-source-aid-in-the-2027-ada-standards)
* [xDrip Facebook Group Has Been Restored](#xdrip-facebook-group-has-been-restored)
* [Time Out for Caregivers](#time-out-for-caregivers)
* [HORMONITOR: Helping AID Understand More About Life](#hormonitor-helping-aid-understand-more-about-life)
* [Celebrating with Alcohol?](#celebrating-with-alcohol)
* [FaceBook Q&A](#facebook-qa)
* [Thank You](#thank-you)
* [Helpful Links](#helpful-links)

- - -

## Don’t Panic: We Can Help!

Building has been harder than usual lately, and a lot is changing quickly. If your app has plenty of time left, you do not need to do anything today. If your app expires soon, there is a way to build it, and there are people ready to help you.

**Less than a week left on your build?** Ask for help now. _<span translate="no">Loop and Learn</span>_ mentors have been helping people in this situation get a new version, so they are not left without their app. Post in the [Loop and Learn Facebook group](https://www.facebook.com/groups/LOOPandLEARN) and say which app you use and the date it expires.

- - -

## Xcode Cloud: A New Build Option

An urgent situation has created challenges for people building their Loop, Trio and LoopFollow apps. In response, developers have been working hard to provide another option and are currently recommending Xcode Cloud.

Xcode Cloud is Apple’s build service. It runs on Apple’s servers, so you don’t need a Mac, and it provides an alternative when GitHub’s Mac build machines are busy.

### Build Now or Wait?

* **Your app expires within the next 30 days:** build now with Xcode Cloud
    * If you use customizations, read [the section about them](#customizations-are-coming-to-xcode-cloud) first
    * If you use the released version of Trio, see the note for Trio below
* **You have more time than that:** wait for the flurry of updates to settle; the steps are still changing, and building should be easier once they do

To find the date, look at the bottom of Settings in the Loop app, or look at your app in TestFlight.

**Trio:** For now, Xcode Cloud works only with the `dev` branch, the development version of Trio. Do not switch to `dev` only to use Xcode Cloud. If you use the released version and your app expires soon, ask for help.

### Short Steps for Xcode Cloud

You need a paid Apple Developer account, a free GitHub account and an iPhone. You set it up once. These steps are for the Loop app:

1. In the TestFlight app, open your Loop app, if you have it there, and turn off **Automatic Updates**
1. On your iPhone, open [Set Up Xcode Cloud](https://loopkit.github.io/loopdocs/build/xcode-cloud-setup/) in Safari, and choose the guide that fits you: one is for people who have built with a browser, and the other is for everyone else
1. Follow the guide to add a shortcut to your iPhone; the shortcut does much of the work
1. Run the shortcut when the guide tells you to, choose `main`, the released version, and start your build
1. When the build appears in TestFlight, install it over the app you have; **do not delete your app first**, so you keep your settings and history

After that, stop your GitHub builds, so you are not using both methods. Your app expires 90 days after it was built, so put a reminder in your calendar to install a new build every month.

Full instructions for each app:

* [Loop: Build with Xcode Cloud](https://loopkit.github.io/loopdocs/build/xcode-cloud/)
* [LoopFollow: Build with Xcode Cloud](https://loopfollowdocs.org/build/lf-xcode-cloud/)
* [Trio: Build with Xcode Cloud](https://triodocs.org/install/build/browser/xcode-cloud/) (`dev` branch only, for now)

### Customizations Are Coming to Xcode Cloud

If you use _<span translate="no">Loop and Learn</span>_ customizations with Loop, you have not been forgotten. The developers have written a change that lets Xcode Cloud use the customizations you added to `build_loop.yml`, the same way the GitHub build does. It has worked in test builds and is now being reviewed. We expect it in a Loop release soon.

* **If you have time on your build:** wait for that release
* **If your app expires soon:** ask for help before you build; until that release, Xcode Cloud leaves out customizations in `build_loop.yml` without telling you, and some of them change how Loop doses

### Thank You to Our Builders and Helpers

This has been an enormous community effort. Our global team has been working around the clock to help builders navigate the changes, troubleshoot problems, and keep their apps running. We are especially grateful to the developers who have stepped up to find solutions during this rapidly changing situation, and to the mentors and volunteers helping people through the process.

- - -

## Version Updates

### Loop 3.14.17

Loop 3.14.17 was released 29 December 2026. This release fixes an occasional crash when opening the Loop app.

**Browser builders:**

Building with a browser is not recommended right now. See [Build Now or Wait?](#build-now-or-wait) to decide what to do.

**Xcode Cloud builders:**

* If you participated in Xcode Cloud testing, build again and install the new version.
* Loop now displays its expiration date and warns you before it stops working.
* Automatic builds are now available for the Loop app, and are still being tested. When they are on, Apple builds the latest version every Sunday. You still install it from TestFlight. See [Automatic Builds](https://loopkit.github.io/loopdocs/build/xcode-cloud-update/#automatic-builds).
* **Check your customizations!** Only those in the `patches` folder of your fork are included. Customizations added by editing `build_loop.yml` are left out without warning, for now. This can affect how Loop doses. See [Customizations Are Coming to Xcode Cloud](#customizations-are-coming-to-xcode-cloud).

More information:

* [Loop Release Notes](https://loopkit.github.io/loopdocs/version/releases/)
* [Questions? Visit Loop Zulipchat](https://loop.zulipchat.com/)

### Trio 1.1.0

Trio 1.1.0 - Frosty Gummy Clusters was released 19 December 2026. This big release includes 1,000+ commits and 160+ merged pull requests from 34 contributors, 16 of them first-timers!

**Highlights:**

* Tandem Mobi support, directly over Bluetooth
* Dexcom G6, ONE, G7, ONE+ and Stelo pair directly with Trio. No Dexcom app needed
* Direct to watch: with a Dexcom G6 or G7, your Apple Watch reads the sensor itself
* Libre 2 / 2+ sensors from outside Europe now work
* Therapy profiles: switch between sets of settings by hand, on a schedule, or from LoopFollow
* New alarm sounds, spoken alarms, and new Falling Fast / Rising Fast alarms
* Adaptive glucose smoothing, Apple Watch complications, Remind Me to Eat, PDF statistics export, Report a Problem from inside Trio, and much more

**Before you update:**

* If your app is not about to expire, you can wait to build. See [Build Now or Wait?](#build-now-or-wait)
* Browser Build: first add your Trio App Group to the Trio Watch App and Trio Watch Complication identifiers. Follow [these steps](https://github.com/nightscout/Trio/blob/main/fastlane/testflight.md#add-app-group-to-bundle-identifiers).
* Some changes affect dosing. Please read Dosing Changes in the release notes.
* Pump with 0.01 U/h basal steps (for example Dana-i)? After updating, open Settings → Therapy → Basal Rates, check every row and tap Save once.
* Dexcom G5 is no longer supported. Pick another CGM after updating. Until you do, Trio cannot loop.

More information:

* [Trio 1.1.0 full release notes](https://github.com/nightscout/Trio/releases/tag/v1.1.0)

### LoopFollow 9.0 and 9.1.0

**LoopFollow 9.0** introduced several major features:

* **LF Hub:** An online service that sends alarms, app icon badges, Live Activities, and Speak BG to family members’ phones through push notifications; LoopFollow no longer needs to remain running in the background; Hub alarms can ring through silent mode
* **Remote Profiles:** Create, edit, rename, delete, and activate profiles remotely, including scheduled switches
* **Remote treatments:** New safeguards for remote boluses and carbs help prevent commands from being carried out when treatments have changed since the command was sent
* **Loop meal settings:** Adjust absorption time and how far ahead carbs can be entered to match your Loop build
* **Trio remote meals:** “Adjust meal time” replaces “Schedule for later,” allowing meals to be entered earlier or later than now
* **Android:** LoopFollow is now available for Android 12 and newer, including a Wear OS watch app; most iPhone features are included, although LF Hub and a few iPhone-specific features aren’t available on Android

There are also improvements to the insulin activity graph, IOB forecast, Apple Watch, alarms, Live Activities, and more, shared in the [LF 9.0.0 Release Announcement](https://www.facebook.com/groups/1281905676265126/?multi_permalinks=1854508119004876) on Facebook.

**LoopFollow 9.1.0 and LoopFollow Android (LFA) 9.1.0** followed with additional fixes and improvements:

* Improved Not Looping alarm handling when Nightscout has an incorrect or future loop time
* Fixes for duplicate Live Activity cards
* LF Hub now identifies whether the latest BG reading came from Dexcom or Nightscout
* Improved graph and statistics displays
* A more visible Confirm button when activating or canceling a remote override
* Clearer identifier names when building additional LoopFollow apps

The iOS 9.1.0 release introduces support for Xcode Cloud building.

The Android 9.1.0 release includes corresponding improvements to alarms, statistics, graphs, and remote override confirmation. Run your builder as usual to get LFA.

**LF Hub works with any Nightscout server.** It doesn’t need to be hosted in the same place as your Nightscout instance. [Learn more about LF Hub](https://loopfollowdocs.org/hub/lf-hub-overview/)

More information:

* [LoopFollow 9.1.0 iOS Announcement](https://www.facebook.com/groups/loopfollowlnl/permalink/1871602457295442)
* [LoopFollow 9.1.0 Android Announcement](https://www.facebook.com/groups/loopfollowlnl/permalink/1872602200528801)
* [LF Hub Overview](https://loopfollowdocs.org/hub/lf-hub-overview/)
* [LoopFollow for Android](https://loopfollowdocs.org/android/lf-android/)
* [Full LoopFollow Release History](https://loopfollowdocs.org/faqs/lf-history/)

Thank you to everyone contributing code, ideas, bug reports, documentation, and testing. These releases represent a tremendous amount of community effort!

- - -

## Don’t Wait Until Your Build Is About to Expire!

We know life gets busy. Sometimes rebuilding an app slips down the to-do list until that expiration date is suddenly right around the corner. Please don’t wait until the last minute to build or ask for help!

**Right now is a little different:** if your app has more than 30 days left, it is fine to wait for the updates to settle. Check your expiration date today, and put it on your calendar.

**Schedule rebuilding on your calendar as a recurring event, and give yourself a couple weeks’ lead time.**

Build processes change, Apple Developer accounts can need attention, and GitHub or Xcode Cloud builds can encounter problems. Getting started early gives you time to work through those issues without the added pressure of an app that’s about to expire.

As always, if you’re having trouble, reach out. Our mentors and community members are here to help.

**A little advance planning can save a lot of stress!**

- - -

## New to Looping? Start Here!

Getting started can feel like a lot. Our Quick Start Guide is a great place to begin, with information to help you understand the process and find your way.

* [Loop and Learn Quick Start Guide](https://www.loopandlearn.org/quick-start-guide)

- - -

## A Conversation with Nightscout Foundation’s Wes Nordgren

Wes Nordgren, Nightscout Foundation’s new President, recently joined us to share some history and his vision for the foundation in the next few years. It was a great and moving conversation and we urge everyone to [watch the recorded conversation](https://youtu.be/woBdHC4r-bA).

- - -

## A Big Step Forward for Open-Source AID in the 2027 ADA Standards

The American Diabetes Association’s 2027 Standards of Care include an important milestone for the open-source AID community: a Grade A recommendation that healthcare professionals support and provide diabetes management advice to people who choose to use open-source AID systems. (Recommendation 7.30)

Two additional recommendations (7.31, 7.32) call on manufacturers to provide secure, real-time software access to their diabetes devices and to make commercial AID algorithms open source, allowing users and healthcare professionals to better understand how these systems work and their risks and benefits.

This is meaningful recognition of the open-source community and the people who have worked to develop, study, support and use these systems. The next step is making sure these recommendations translate into real-world support from healthcare providers.

Are your healthcare professionals familiar with the new recommendations? Are they supporting your use of open-source AID? We’d like to hear about your experiences.

* [Share your experiences](https://forms.gle/qtXrDSjoPngZj3PV9)
* [Read the 2027 ADA Standards of Care, Section 7: Diabetes Technology](https://diabetesjournals.org/care/article/50/Supplement_1/S172/173027/7-Diabetes-Technology-Standards-of-Care-in)

- - -

## xDrip Facebook Group Has Been Restored

The original [xDrip Facebook group](https://www.facebook.com/groups/xDripG5/) is back up and running. xDrip is an Android OS app and xDrip4iOS is its partner app for iPhone users.

- - -

## Time Out for Caregivers

Caring for a child or teenager with type 1 diabetes can be a full-time job, even when it isn’t your actual job! Our friends at Integrated Diabetes Services offer a Time Out Program for caregivers of children and teens with T1D.

If you or someone you know could use some support, take a look!

* [Learn about the Time Out Program](https://integrateddiabetes.com/time-out-program-for-caregivers-of-kids-or-teens-with-type-1-diabetes/)

- - -

## HORMONITOR: Helping AID Understand More About Life

**Your AID sees your glucose, but not your life. Let’s change that!**

Our friends at the Hasso Plattner Institute in Potsdam, Germany, invite adults using OS-AID systems to participate in an exciting research opportunity.

The HORMONITOR study aims to better understand how sleep, stress, illness, hormonal changes, and other aspects of everyday life influence glucose levels and insulin needs. The research team, led by Professor Katarina Braune, who is herself an OS-AID user, is planning a six-month, fully remote observational study.

Participants will share data from their automated insulin delivery system and a wearable device, such as a smartwatch or smart ring, and complete short questionnaires. Don’t have a compatible wearable? The study team can lend you one!

The study is open to adults aged 18 and older living with type 1 diabetes who use Trio, AndroidAPS, or another eligible oref-based AID system. Interest from around the world is welcome, although participation will need to be confirmed for each country.

**This is an observational study.** Researchers will learn from the information participants share. They will not change your AID algorithm, system settings, or diabetes treatment.

Interested in learning more? The short registration form takes just a few minutes. Registering your interest does not enroll you or commit you to participating. The team will provide additional information before the planned early 2027 start.

* [Participate in HORMONITOR](https://forms.cloud.microsoft/e/arRifYmQTq)

- - -

## Celebrating with Alcohol?

[“Alcohol and Diabetes: How to Protect Yourself from Drunk You!”](https://tcoyd.org/2026/02/alcohol-and-diabetes/) is an article from our friends at TCOYD that many may find helpful this New Year’s Eve and beyond. Even if you’re not partaking, there’s plenty of interesting information, and it could help you help a friend! TCOYD has other great articles about diabetes and alcohol. Search their website to learn more; it’s “edutaining”!

- - -

## FaceBook Q&A

There is a tremendous amount of knowledge shared in our Facebook groups. Here are some discussions worth finding and saving! Click on each topic to read the discussion and see what our community members have to say!

* [Eversense with Loop](https://www.facebook.com/groups/2161109864145506/?multi_permalinks=4685597731696694)
* [Tandem Mobi and Eversense](https://www.facebook.com/groups/2161109864145506/?multi_permalinks=4688248194764981)
* [Running with OS-AID](https://www.facebook.com/groups/1351938092206709/?multi_permalinks=2338389760228199)

- - -

## Thank You

A giant “THANK YOU” to everyone who develops, tests, documents, shares knowledge, answers questions, attends our Open Mics, and helps others find their way!

The technology keeps evolving, but it’s the people behind the community who make it possible.

Thank you for being part of Loop and Learn and Happy New Year! ❤️

- - -

## Helpful Links

* Newsletter Subscription
    * [Link to Newsletter sign up](https://www.loopandlearn.org/newsletter-signup/)
* Not all articles in the original Newsletter are reproduced in this text only edition; click on [original Newsletter archives](https://www.loopandlearn.org/loop-and-learn-newsletter/) for the full version
* [Donate to Nightscout to Support the Next Hackathon](
https://www.nightscoutfoundation.org/new-products/p/direct-donation-apa26)
* [Check for Updates](https://www.loopandlearn.org/version-updates/) summarizes details about latest versions for *Loop*, Trio, *Loop* Customizations and iOS
* [Find a Health Care Provider who will support your use of&nbsp;<span translate="no">Loop</span>](https://www.loopandlearn.org/hcp-recommendations/)
* [_<span translate="no">Loop and Learn</span>_&nbsp;Open Source Automated Delivery System Links](https://www.loopandlearn.org/resources/#os-aid)

