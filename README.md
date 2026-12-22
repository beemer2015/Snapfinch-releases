<p align="center"><img src="icon.png" width="128" alt="Snapfinch icon"></p>

# Snapfinch

A screenshot and screen recording app for the Mac. Capture an area, a window or the whole screen,
mark it up, cover private details, record video or a GIF, and find every capture again in a
searchable Library. Everything happens on your Mac; nothing is uploaded.

**[Download Snapfinch](https://github.com/beemer2015/Snapfinch-releases/releases/latest/download/Snapfinch.zip)**
(about 5 MB, version 1.10.0)

![The Snapfinch editor](editor.png)

## What you need

- macOS 15 (Sequoia) or later
- A Mac with Apple silicon. The download also includes an Intel build, but that one has not been
  run on an Intel Mac yet.

## Install

1. Open the downloaded `Snapfinch.zip`. It unpacks to **Snapfinch**.
2. Drag **Snapfinch** into your **Applications** folder.

## The first time you open it

Snapfinch is not sold through the App Store and is not registered with Apple, so macOS stops it the
first time. This is expected, and you only do it once:

1. Double-click **Snapfinch**. macOS says it could not verify the app. Click **Done**.
2. Open **System Settings → Privacy & Security** and scroll down to the Security section.
3. Next to "Snapfinch was blocked…", click **Open Anyway**, then confirm with your password or
   Touch ID.

Snapfinch then asks for **Screen Recording** access the first time you capture. Allow it in
**System Settings → Privacy & Security → Screen & System Audio Recording**, then quit and reopen
Snapfinch. macOS does not let any app capture the screen without it.

Two more permissions are optional and only asked for when you use the feature: the microphone and
camera for recordings, and Accessibility for a few extras such as saving and restoring window
layouts.

## Using it

Snapfinch lives in the menu bar. Click its icon, or use a shortcut. Every shortcut is
Control-Shift-Command (⌃⇧⌘) plus a key, and you can change them in Settings → Shortcuts.

| Key | Action | Key | Action |
| --- | --- | --- | --- |
| Space | All-In-One bar | S | Scrolling capture |
| A | Capture an area | R | Record video |
| W | Capture a window | G | Record a GIF |
| D | Capture the full screen | L | Open the Library |
| O | Copy text from the screen | M | Measure the screen |

After a capture a small card appears in the corner. Double-click it to open the editor, drag it
into another app, or leave it; the capture is in the Library either way.

In the editor you can add arrows, shapes, text and numbered steps, blur or cover private details,
and put the screenshot on a background. Two tools are new in 1.10:

- **Select Text** (press `E`): drag across words in a screenshot to select them, then ⌘C.
- **Match Text in the Picture**: pick up the font, size and colour of a line in the screenshot for
  the text you add. The font is a best guess from the fonts installed on your Mac.

![Selecting text in a screenshot](select-text.png)

## Updating

Snapfinch does not update itself. Download the newest `Snapfinch.zip` from this page and replace
the copy in Applications. macOS will ask for Screen Recording access again after an update.

## Uninstalling

Quit Snapfinch from its menu bar icon and move it from Applications to the Trash.
