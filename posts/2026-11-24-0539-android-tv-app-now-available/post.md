# Android TV App Now Available.

The Android TV app is now available as an open beta!

Get it [here](https://github.com/ryn-cx/stream-channeler-android)! It's open source on GitHub, so you can browse the code and contribute changes if you'd like.

**The app currently supports every streaming service on Stream Channeler, but only the most popular versions of each service's app. The versions that are supported are well supported.**

# The "New" Architecture
We decided to scrap the old architecture and build a new one for this app. Originally, we were working on a universal system that would automatically work with any app, but it led to issue after issue. We ended up with a brittle god object that was impossible to unit test, and any minor fix to how Stream Channeler interacts with one app would break how it interacts with another.

The new architecture separates each app into its own classes, which can be modified without affecting the others. It's a much better design, but a lot of our previous work had to be thrown away, which is why app version support is limited right now. We plan to add support for more app versions, and we'd love your feedback on GitHub so we know what to prioritize.

One of the hardest parts of developing this app is that there's no good way to test it properly. It has to interact with existing apps that make constant network requests and do their best to hide what they're doing, so many of the tests are semi-automatic at best. Development is a slow process that often involves fast-forwarding through a video over and over to make sure the app interacts with each section correctly.

# Going Forward
There's still a long way to go. The app is significantly less functional than it was before the architecture change, but the change makes it much easier to improve going forward.
