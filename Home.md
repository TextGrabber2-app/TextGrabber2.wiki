## Capture Screen on Mac

TextGrabber2 does not take screenshots. Instead, you can use the system's built-in keyboard shortcuts to **copy a portion of the screen to the clipboard** and **open TextGrabber2 to detect text**.

By default, the keyboard shortcut for this action is `Control-Shift-Command-4`, as mentioned [here](https://support.apple.com/102646) (the last section).

However, pressing `Control-Shift-Command-4` can be difficult, so it is recommended to remap it to a simpler combination. Please check out Apple's [documentation](https://support.apple.com/guide/mac-help/mchlp2271/mac) for details.

I personally use `Shift-Command-2`, in case you're interested.

## Limited Access

On macOS 15.4 and above, you may encounter system permission controls for pasteboard access.

<img width="372" alt="Access Issues" src="https://github.com/user-attachments/assets/19f1c73c-7b2d-49c9-993c-d1711ca2eef7" />

To ensure TextGrabber2 works properly, it's recommended to go to **System Settings > Privacy & Security > Paste from Other Apps** and set TextGrabber2's permission to **Allow**.

<img width="490" alt="System Settings" src="https://github.com/user-attachments/assets/48d369f7-5b35-4a7f-bfe0-ca0fa09dee04" />

## Connect to System Services

TextGrabber2 offers a way to use [system services](https://support.apple.com/guide/mac-help/mchlp1012/mac), you can easily integrate your workflows, this includes support for the [Shortcuts](https://support.apple.com/guide/shortcuts-mac/welcome/mac) app (similarly, it works with the [Automator](https://support.apple.com/guide/automator/welcome/mac) app too).

A service is defined as simplify just two properties (both are required, make sure all items are valid), for example:

```json
{
  "serviceName": "Search With %WebSearchProvider@",
  "displayName": "Search in Safari"
}
```

`displayName` is just what we see in TextGrabber2. It can be arbitrary, choose something you like.

`serviceName` is the identifier to find the service, it is often different from its display name.

To find names for core services, open `/System/Library/CoreServices/com.apple.NSServicesRestrictions.plist` (need a plist editor, like Xcode) and search for `NSServices` and `NSMenuItem`.

Also, if an app offers services, open `AppName.app/Contents/Info.plist` and search for `NSServices` and `NSMenuItem`. For example, `/System/Library/Services/Summary\ Service.app/Contents/Info.plist` tells us its service name is `Summarize`.

Luckily, if the service is built using Shortcuts (or Automator), its `serviceName` will be exactly the Shortcut name. Here is an example of how we build a simple translate service using Shortcuts:

<img width="720" alt="Translate" src="https://github.com/TextGrabber2-app/TextGrabber2/assets/6745066/5b70286f-52d9-4fcb-aff4-ce1b247060b0">

Make sure `Services Menu` is checked, and use `Translate` as the `serviceName` in our configuration file.

> The output of the service will be copied back to the clipboard. It's recommended to only grab one sentence from the screen, if multiple sentences are recognized, the input will be joined with spaces.