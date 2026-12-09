## Welcome to News from&nbsp;_<span translate="no">Loop and Learn</span>_

_Master Your DIY `Closed-Loop` Insulin Delivery System_

Published on 9 December 2026

- - -

## In this edition:

* [Upcoming Open Mics](#upcoming-open-mics)
	* [This Week’s Open Mic with Wes Nordgren](#this-weeks-open-mic-with-wes-nordgren)
* [Version Updates](#version-updates)
	* [Loop Updates](#loop-updates)
	* [iOS Updates: Reminder](#ios-updates-reminder)
	* [AAPS 4.0.0 is Released](#aaps-400-is-released)
	* [Pro Tip: Eversense Updates](#pro-tip-eversense-updates)
* [When to Browser Build: Timing Makes a Difference](#when-to-browser-build-timing-makes-a-difference)
* [Mobi is in the House!](#mobi-is-in-the-house)
* [Leave the Betas to the Pros](#leave-the-betas-to-the-pros)
* [Pro Tip: Libre 3+](#pro-tip-libre-3)
* [Go Bag Checklist](#go-bag-checklist)
* [Gratitude](#gratitude)
* [Yusuf’s Story](#yusufs-story)
* [FaceBook Q&A](#facebook-qa)
* [Helpful Links](#helpful-links)

- - -

## Upcoming Open Mics

_<span translate="no">Loop and Learn</span>_: Informal Discussion (`Open Mic`) virtual meetings are scheduled on the second Thursday of each month and the fourth Saturday of each month.

### This Week’s Open Mic with Wes Nordgren

Join us as we welcome Wes Nordgren, new President of the Board of Directors at Nightscout Foundation. We’ll talk about how the Foundation works, how it supports open source, and what Wes sees as the role of the user community in its future.

Is there something you’ve always been curious about? Come get your questions answered!

* **Date:** Thursday, 10 December 2026
* **Time:** 11 a.m. PT · 2 p.m. ET · 8 p.m. CET (19:00 UTC)
* **Join us on Zoom:** [loopandlearn.org/zoom](https://loopandlearn.org/zoom)

#### Calendar

| Topic | Recorded? | Time | Date |
| - | - | - | - |
| _<span translate="no">Loop and Learn</span>_: Informal Discussion<br>`Open Mic` on 2nd Thursday<br>with Wes Nordgren<br>[Zoom](https://zoom.us/j/99366922798?pwd=sTOc5JdKLGgLlmKYxX23dabiRM8Gk2.1)| no | 19:00 UTC | 10 December 2026 |
| _<span translate="no">Loop and Learn</span>_: Informal Discussion<br>`Open Mic` on 4th Saturday<br>[Zoom](https://zoom.us/j/99366922798?pwd=sTOc5JdKLGgLlmKYxX23dabiRM8Gk2.1) | no | 21:00 UTC | 26 December 2026 |

#### Permanent Link to Join

Video Conference Sessions use the following links every month. Notice - they now have easy-to-remember shortcuts:

* `English Open Mic`: [loopandlearn.org/zoom](https://loopandlearn.org/zoom)
* `Italian Open Mic`: [loopandlearn.org/zoomit](https://loopandlearn.org/zoomit)

#### Time Zone Converter

Need help figuring out when an event happens in your time zone? Try the [SavvyTime: UTC Converter](https://savvytime.com/converter/utc).

- - -

## Version Updates

### Loop Updates

**Not one, but TWO releases happened this week**

- please use v3.14.15 (not v3.14.14)

**What used to be `next-dev` is now `dev`**

* If you build from the `dev` branch - your next build will be v3.17.0
* This branch (`dev`) has the work-in-progress version of what will be `Loop 4`

New topics in LoopDocs:

* The [Loop v3.14.15](https://loopkit.github.io/loopdocs/version/releases/#loop-v31415) release
* The transition from [`next-dev` to `dev`](https://loopkit.github.io/loopdocs/version/development/#update-history)
    * **This is BIG - if you build `dev` now, you will get the work-in-progress for Loop 4!**
* The addition of Dana support to both [released code](https://loopkit.github.io/loopdocs/setup/add-pump/#dana-setup) (v3.14.15) and to [`dev` branch](https://loopkit.github.io/loopdocs/version/development/#status-for-dana-support)
* The addition of the [Tandem Mobi open beta support](https://loopkit.github.io/loopdocs/version/development/#status-for-tandem-mobi-support) to the `dev` branch

Please post questions and comments in this location of Zulip chat: [Loop > Loop v3.14.15 Questions](https://loop.zulipchat.com/#narrow/channel/148543-Loop/topic/Loop.20v3.2E14.2E15.20Questions/with/647446859)

If you are testing the `dev` branch, use this location of Zulip chat: [Development > Loop dev](https://loop.zulipchat.com/#narrow/channel/144182-development/topic/Loop.20dev/with/648667320)

### iOS Updates: Reminder

When you update your iOS, Automatic Updates is automatically turned ON. Be sure to go in and turn it OFF as soon as you update your phone so you won’t get caught off guard by an untested iOS version.

### AAPS 4.0.0 is Released

Here’s the [update info](https://www.facebook.com/groups/AndroidAPSUsers/posts/4667440090144038/). A year of hard work and months of testing went into it. Congrats to the AAPS team! And now the [docs are available in Italian](https://androidaps.readthedocs.io/it/latest/)!

### Pro Tip: Eversense Updates

Here’s how to get Eversense updates when using it with OS-AID. You can temporarily disconnect the CGM in Loop or Trio. Just remember that automatic BG updates will stop until you reconnect it. Once it's removed, use the Eversense app to establish the connection with your transmitter, following the setup instructions provided there. Finally, switch back to your OS-AID app.

* [More about Eversense and OS-AID](https://loopkit.github.io/loopdocs/setup/add-cgm/#eversense-e3365)

- - -

## When to Browser Build: Timing Makes a Difference

Lately, many Loop and Trio browser builds have been failing or getting cancelled before they even start. GitHub runs these builds on a pool of Mac computers (called “runners”), and there haven’t been enough runners available lately, so the build waits and eventually gives up. This happens mostly during U.S. weekday business hours.

**Our suggestion:** Start your build between 8 p.m. and 4 a.m. US Eastern (01:00–09:00 UTC) on a weekday, or any time on a weekend.

**Why:** We looked at a sampling of 500 forks each for Loop and Trio from the past month. Overnight and on weekends, almost none failed: Loop had no overnight failures at all, and Trio had only a handful out of thousands. Weekday daytime was much worse. At some times of day, more than a quarter of builds couldn’t get a runner.

- - -

## Mobi is in the House!

**More options for automated insulin delivery**

The diabetes technology landscape continues to evolve. Following support for Omnipod 5, Tandem Mobi support is now in open beta testing for Loop, Trio, and AndroidAPS (AAPS)!

This gives experienced users familiar with Mobi and open-source automated insulin delivery (OS-AID) another pump option to explore, with greater flexibility in how they manage their diabetes. Support is still in beta and has not yet been included in stable releases.

A big thank-you to the developers, testers, volunteers, and donors whose time and dedication make projects like this possible. It's exciting to see these community-driven efforts continue to expand the options available to people living with diabetes.

Those interested in testing should be prepared for frequent changes, regular rebuilds, and active participation in the community discussions on Zulip (Loop) or Discord (Trio and AndroidAPS).

**One additional consideration:** The Tandem Mobi pump will vibrate or beep every five minutes, so be sure to take this into account before deciding to test.

Loop Users: Refer to:

* [Zulip chat topic](https://loop.zulipchat.com/#narrow/channel/144182-development/topic/Tandem.20Mobi.20Open.20Beta/with/647591938)
* [LoopDocs](https://loopkit.github.io/loopdocs/setup/add-pump/#tandem-mobi-setup)
* You must use the Loop `dev` branch for Mobi

Trio Users: Refer to:

* [this Discord channel](https://discord.com/channels/1020905149037813862/1316480087771582505)
* [TrioDocs](https://triodocs.org/install/build/requirements/devices/pump/)
* You must use the Trio `dev` branch for Mobi

AAPS Users: Refer to [this Discord channel](https://discord.com/channels/629952586895851530/1341876855543824426)

* [Testing Docs](https://andyrozman.github.io/AAPS_Tandem_Testing/)

- - -

## Leave the Betas to the Pros

Stay off iOS betas on the phones you rely on.

Our mentors recently helped a user whose freshly built app showed a white screen and closed right away. The app was fine. The phone was running an early iOS 27.2 beta that was missing a small piece the app needs, so any app built with the current Xcode can crash at launch on it. Updating iOS fixed it.

Betas are test versions, and apps are built and tested for the released versions of iOS. On a phone that runs or follows your diabetes apps, stick to the released iOS. If you joined the beta program, update to the latest released version and turn off Beta Updates in Settings → General → Software Update.

- - -

## Pro Tip: Libre 3+

You can switch a FreeStyle Libre 3+ sensor between Loop, Trio and xDrip4iOS, even between different phones… just not the official app!

- - -

## Go Bag Checklist

Do you have a “Go Bag” packed in case of an emergency (or in case you get whisked away for a surprise long weekend 😉)? If not, we urge you to get packed! You never know when you’ll be glad you did. Here’s a handy and [helpful checklist](https://t1dto100.com/wp-content/uploads/2026/07/T1Dto100-GoBag-Checklist.pdf), courtesy of our friends at T1Dto100, to use to get your Go Bag packed with all the things you might need to manage diabetes and more.

- - -

## Gratitude

We like to share some of the messages we get from time to time: gratitude for the apps, the updates, the help with building, settings, information, community…

> I just needed to say THANK YOU again! M had surgery this AM and it was the most awesome thing to be able to monitor and dose him vs relying on surgery people we never met.

> So very thankful for everyone involved in this community. Your commitment and unwavering support is truly remarkable, exceptional, and life-giving. Thank you for all that you do for this community!

> Grateful for those who reverse engineered the pods and the CGMs, enabling the creation of Loop and OpenAPS, and Trio. Grateful for Katie DiSimone who helped make all this usable and written down for a broader community and the current developers.

> I just want to say a big THANK YOU for doing the Open Mic session last Sat eve. There were many hidden gems of info and you were so patient in answering our questions.

> A big thank you to everyone in the Loop development community - you people really care!

> I truly thank the developers we have working with us on the Loop Project. I am so thankful to be able to use all of the variety of Omnipod pumps I currently have. After 80 hours with my last DASH pod on I have just started an old Classic "Eros" pod from circa 2022-23 and it is working phenomenally with my EmaLink! Thank you for interoperability, developers! 😍

> Although I don’t understand the world of programming, I do understand the power of collaboration, mutual support, and the willingness to share knowledge so that others can benefit from it too.
> Thanks to work like this, thousands of people with diabetes around the world are living better, safer, and more independent lives today. My family is one of them. If diabetes is part of your life, I believe this community and its story deserve your attention.

> WHOA!!!! I’m gonna say it for the tenth time this week. Just when LoopFollow can’t get any better, it does.

- - -

## Yusuf’s Story

_Loopers Doing Awesome Things_

> I am a software developer for the Istanbul Technical University Robotics Search and Rescue Team (ITU RAKE), and I have also been living with Type 1 diabetes for 6 years. Recently, at the prestigious Intelligent Ground Vehicle Competition (IGVC) held in Detroit, Michigan, USA, our team achieved second place in the world among 28 competing teams with our autonomous vehicle, “Ayaz”. As a software developer, my role was to ensure that Ayaz successfully navigated complex obstacles and reached its target using artificial intelligence and autonomous algorithms.
>
> Yet, in the background, amidst the immense stress and adrenaline rush of the competition, I also had to manage my own biological algorithm: my blood sugar. Just as our vehicle processed data from its Lidar and camera sensors in fractions of a second to stay on track, I managed to stay on my own track thanks to technology and open-source (DIY) diabetes management tools. This global achievement in the US has become the most concrete proof for me that Type 1 diabetes is never a barrier to reaching high-performance engineering goals and dreams.

- - -

## FaceBook Q&A

* [AI pull requests and code changes in AAPS](https://www.facebook.com/groups/1900195340201874/?multi_permalinks=4669214213299959)
* [Want to follow and help your AAPS user remotely?](https://www.facebook.com/groups/1900195340201874/?multi_permalinks=4668561303365250)
* [Can I change carb entries remotely using LoopFollow?](https://www.facebook.com/groups/2161109864145506/?multi_permalinks=4634737180116083)
* [Why do remote commands time out?](https://www.facebook.com/share/p/19yaCP8Zrj/)
* [Fine-tuning Trio UAM Minutes](https://www.facebook.com/groups/1351938092206709/?multi_permalinks=2291987921535050)
* [Excellent advice for long-haul trips](https://www.facebook.com/groups/2161109864145506/?multi_permalinks=4595517297371405)
* [Nocturne through Nightscout Pro?](https://www.facebook.com/groups/755655389579424/?multi_permalinks=1572978947847060) [(and see this post, too)](https://www.facebook.com/groups/2161109864145506/?multi_permalinks=4595285334061268)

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

