# Multiplatform Stream Channeler Application Now Available!

# [Download the Application Here!](https://github.com/ryn-cx/stream-channeler-multiplatform)

# The Multiplatform Application Is in Open Beta

The first official Stream Channeler app is now available for beta testing. It's been tested and confirmed working on **Windows, Linux, and macOS**, but is hypothetically compatible with other platforms as well. The main goal of the app is to automatically control your web browser so it plays videos like an actual TV channel, instead of requiring you to start the next video by hand. It also has its own full-screen interface that works with multiple input devices, including a mouse, keyboard, touch screen, and even a controller.

# What It Does Not Do

The application is designed for media consumption only. Making and editing channels still needs to be done on the website. This is an intentional design decision, and there are no plans at this time to add this feature to the app.

# What About the Android App?

We know you are all looking forward to the Android TV app (it's coming soon, we promise), but there are a few reasons the multiplatform application is available first.

- **It was originally going to support Android TV.** The multiplatform app is a userscript, so it is compatible with anything that can run a web browser with userscript support. It has been tested on Windows, Linux, and macOS, and it should also work on FreeBSD, ChromeOS, Android, iOS, and SteamOS. The original plan was to support Android TV as well by building a customized web browser with the userscript built in. Our initial testing showed that this worked, but as more features were added, performance became a concern, and we realized this version of the application was struggling to run on older Android TV devices. At that point we decided to make a native Android app instead of having a single multiplatform application.
- **It is used for developing new features.** Every time we want to add or change a feature, we first test the change in the multiplatform version of the application. It is much easier and faster to develop, because the team is more familiar with TypeScript and the tools available for web development allow for faster work than the tools available for Android development.
- **It has fewer edge cases.** We have a handful of different Android TV devices that we use to develop and test the Android TV app. Every time we add a new device to our collection, it seems like we find new bugs that need to be fixed. The userscript version is basically universal: it's like writing an application for a single device, and almost no device-specific changes are required. Testing is also much faster. If it works on one computer, we can assume it works on all computers, but for the Android TV app, every change needs to be tested on every device.

We'll update the page about the apps as soon as both applications are available for download.
