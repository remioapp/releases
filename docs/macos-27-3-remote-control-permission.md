# macOS 27.3: a remote app shows the Mac's screen, but clicks do nothing

## The symptom

You connect to a Mac running macOS 27.3 or later and the picture is fine, but your clicks and typing have no effect. You go looking for the app under **Accessibility** and it is not there.

## Why it happens

macOS 27.3 split the old permission into two pages: **System & App Protection Override** and **Accessibility**. A remote-control app needs the first one to move the pointer and type. The Accessibility page that remains is a different one, meant for assistive apps. Apple describes the change in the [macOS 27.3 release notes](https://developer.apple.com/documentation/macos-release-notes/macos-27_3-release-notes), which also say that permissions granted earlier stay in effect. So you mostly meet this on a new install, or when a permission has to be granted again.

## Steps on macOS 27.3 or later

These apply to any remote-control app. Do them on the Mac you want to control.

1. Open **System Settings → Privacy & Security → System & App Protection Override**.
2. This page is a list with **+** and **−** buttons and no switches. Click **+**.
3. Pick the app under "Recently Requested", or use **Choose App…**.
4. Click **Override System Protections**, not **Choose Apps**.
5. Read Apple's red warning. If you trust the app, click **OK** on each item, then **Allow System & App Protection Override**, and enter your Mac password.
6. If clicks still do nothing, quit the app and open it again.

Seeing the screen is a separate permission: **Screen & System Audio Recording**, or **Remote Desktop** for the apps macOS lists there, such as Remio Host.

## Older versions of macOS

| macOS | Page under Privacy & Security |
|---|---|
| 15 to 26 | **Accessibility** |
| 27.0 to 27.2 | **Device Control and Data Access** |
| 27.3 and later | **System & App Protection Override** |

## If you use Remio Host

Remio is our app. Update Remio Host, open **Permissions** in its sidebar and click **Grant** next to "Mouse & keyboard control". The button opens the right page for your version of macOS, and the steps to follow are shown right there in Remio Host.

More help: [Remio troubleshooting](https://remio.net/docs/troubleshooting) · [Download Remio Host](https://remio.net/download?ct=github-global-macos-27-3).
