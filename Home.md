## Capture Screen on Mac

TextGrabber2 does not take screenshots. Instead, you can use the system's built-in keyboard shortcuts to **copy a portion of the screen to the clipboard** and **open TextGrabber2 to detect text**.

By default, the keyboard shortcut for this action is `Control-Shift-Command-4`, as mentioned [here](https://support.apple.com/102646) (the last section).

However, pressing `Control-Shift-Command-4` can be difficult, so it is recommended to remap it to a simpler combination. Please check out Apple's [documentation](https://support.apple.com/guide/mac-help/mchlp2271/mac) for details.

I personally use `Shift-Command-2`, in case you're interested.

## Limited Access

On macOS 15.4 and above, you may encounter system permission controls for clipboard access.

<img width="372" alt="Access Issues" src="https://github.com/user-attachments/assets/b7dd80ea-f4ff-4b4a-b39e-99f09809b3b3" />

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

`serviceName` is the identifier to find the service, it is unique and often not human-readable.

`displayName` is simply what appears in TextGrabber2, can be any value you prefer. (Optional — if not specified, `serviceName` will be used instead.)

To find names for core services, open `/System/Library/CoreServices/com.apple.NSServicesRestrictions.plist` (need a plist editor, like Xcode) and search for `NSServices` and `NSMenuItem`.

Also, if an app offers services, open `AppName.app/Contents/Info.plist` and search for `NSServices` and `NSMenuItem`. For example, `/System/Library/Services/Summary\ Service.app/Contents/Info.plist` tells us its service name is `Summarize`.

Luckily, if the service is built using Shortcuts (or Automator), its `serviceName` will be exactly the Shortcut name. Here is an example of how we build a simple translate service using Shortcuts:

<img width="720" alt="Translate" src="https://github.com/TextGrabber2-app/TextGrabber2/assets/6745066/5b70286f-52d9-4fcb-aff4-ce1b247060b0">

Make sure `Services Menu` is checked, and use `Translate` as the `serviceName` in our configuration file.

> [!NOTE]
>
> After changing the services configuration, restart the app to apply your changes.
>
> The output of the service will be copied back to the clipboard. It's recommended to only grab one sentence from the screen, if multiple sentences are recognized, the input will be concatenated with newlines.

## Content Filters

When full clipboard access is granted to TextGrabber2, you can also define content filters to process the clipboard automatically.

Content filter rules are defined as the `items` array in `content-filters.json`:

```json
{
  "$schema": "https://raw.githubusercontent.com/TextGrabber2-app/schemas/main/content-filters.json",
  "items": [
    {
      "type": "public.utf8-plain-text",
      "match": "(https?:\\/\\/x\\.com\\/.*)\\?.*",
      "runService": "Handle Links"
    }
  ]
}
````

This example includes a rule that detects the `public.utf8-plain-text` content type. When the content matches an x.com link (with parameters), it runs the service `Handle Links` (where you can remove the parameters from the link). When `match` is not provided, the service runs without performing any checks.

<img width="862" alt="Handle Links" src="https://github.com/user-attachments/assets/f0d2031f-3505-4c45-9739-8ecc246751a0" />

If you only want to replace a pattern, leverage `match` and `replaceWith` instead of `runService`, regex variables are available. For example, the above `x.com` sanitization can be implemented as:

```json
{
  "type": "public.utf8-plain-text",
  "match": "(https?:\\/\\/x\\.com\\/.*)\\?.*",
  "replaceWith": "$1"
}
```

If you want to clear some content types, you can use the `clearTypes` parameter:

```json
{
  "type": "org.chromium.source-url",
  "match": "https:\\/\\/web\\.telegram\\.org.*",
  "clearTypes": ["public.html", "public.rtf"]
}
```

To exclude specific source applications, set the `sourceApp` parameter to the application name. For example, you can clear certain items only when the user copies content from Microsoft PowerPoint:

```json
{
  "type": "public.tiff, com.adobe.pdf",
  "sourceApp": "Microsoft PowerPoint",
  "replaceWith": ""
}
```

You can use this feature to handle clipboard data automatically, such as purging sensitive data or normalizing content. Note that if a service modifies the clipboard content, make sure it does not result in an infinite loop.

### Full Specs

```ts
interface ContentRule {
  type: string;
  match?: string;
  sourceApp?: string;
  runService?: string;
  replaceWith?: string;
  clearTypes?: [string];
};
```

To include multiple values in `type` and `sourceApp`, use commas as separators, such as `public.tiff, com.adobe.pdf`.

Types are often [Uniform Type Identifier](https://en.wikipedia.org/wiki/Uniform_Type_Identifier) if they are public (for example, you can use `public.text` to match both `public.utf8-plain-text` and `public.html`).

You can use my [WhatCopied](https://github.com/WhatCopied-app/WhatCopied) app to debug clipboard types.

> [!NOTE]
>
> After changing the content filter rules, restart the app to apply your changes.
>
> See [Connect to System Services](#connect-to-system-services) for the specification of a system service.
>
> TextGrabber2 provides several handy [Shortcuts](https://support.apple.com/guide/shortcuts-mac/welcome/mac) actions for working with clipboard data more easily.

## Add Key Bindings

TextGrabber2 offers a way to bind keyboard shortcuts to any action, including all built-in tools and added services.

To do this, edit the following file:

```
~/Library/Containers/app.cyan.textgrabber2/Data/Documents/key-bindings.json
````

Add key bindings following this specification:

```json
{
  "$schema": "https://raw.githubusercontent.com/TextGrabber2-app/schemas/main/key-bindings.json",
  "items": [
    {
      "key": "T",
      "modifiers": ["Option", "Command"],
      "actionName": "Translate"
    }
  ]
}
````

Valid modifiers are `Shift`, `Control`, `Option`, and `Command`. See [KeyCodes](https://github.com/TextGrabber2-app/TextGrabber2/blob/main/TextGrabber2/Sources/KeyCodes.swift) for valid key codes.

`actionName` is the menu item title shown in the app. It may vary depending on the locale. Use `TextGrabber2` as a special name to open the app.

> [!NOTE]
>
> All values are case-sensitive.
>
> After changing the key binding rules, restart the app to apply your changes.

## User Defaults

You can use the following `defaults` keys to customize certain behaviors of the app (bundle identifier: `app.cyan.textgrabber2`):

### general.disable-updates

Disables app updates entirely:

```
defaults write app.cyan.textgrabber2 general.disable-updates -bool true
```

### general.status-bar-icon

Specifies an alternative status bar icon using an [SF Symbol](https://developer.apple.com/sf-symbols/):

```
defaults write app.cyan.textgrabber2 general.status-bar-icon bolt
```

### pasteboard.observe-interval

Sets the pasteboard polling interval, in seconds:

```
defaults write app.cyan.textgrabber2 pasteboard.observe-interval 0.2
```

> [!TIP]
>  
> Check https://macos-defaults.com/ for a practical guide on using the `defaults` command.
