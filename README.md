<p align="center"><img src="icon.png" width="128" alt="Snapfinch icon"></p>

# Snapfinch

A screenshot and screen recording app for the Mac. Capture an area, a window or the whole screen,
mark it up, cover private details, copy text and tables out of it, record video or a GIF, and find
every capture again in a searchable Library. Everything happens on your Mac; nothing is uploaded.

**[Download Snapfinch](https://github.com/beemer2015/Snapfinch-releases/releases/latest/download/Snapfinch.zip)**
(about 6.5 MB, version 1.11.0) ·
[What's new](https://github.com/beemer2015/Snapfinch-releases/releases/latest) ·
[Updating from an older version](#updating)

![The Snapfinch editor](editor.png)

## What you need

- macOS 15 (Sequoia) or later
- A Mac with Apple silicon. The download also includes an Intel build, but that one has not been
  run on an Intel Mac yet.

## Install

1. Open your **Downloads** folder. If you see `Snapfinch.zip` there, double-click it, and
   **Snapfinch** appears beside it. Safari usually unpacks it for you.
2. Drag **Snapfinch** into your **Applications** folder.

## The first time you open it

Snapfinch is not sold through the App Store and is not registered with Apple, so macOS stops it the
first time. This is expected, and you do it once for each version you install:

1. Double-click **Snapfinch**. macOS says it could not verify the app. Click **Done**.
2. Open **System Settings → Privacy & Security** and scroll down to the Security section.
3. Next to "Snapfinch was blocked…", click **Open Anyway**. If macOS warns you once more, click
   **Open Anyway** (or **Open**) there too, then confirm with your password or Touch ID. The button
   in System Settings is there for about an hour. If it is gone, start again with step 1.

Snapfinch then shows a window called **Set up Snapfinch**. Click **Allow…** next to Screen
Recording, and switch Snapfinch on in **System Settings → Privacy & Security → Screen & System Audio
Recording**. Then quit and reopen Snapfinch; the window has a button for that. macOS does not let
any app capture the screen without this permission.

Now and then macOS may tell you that Snapfinch asks to "bypass the system private window picker".
That is the same permission: click **Allow** to go on taking screenshots.

The other permissions are optional, and you can leave them until a feature asks for one: the
microphone and the camera for recordings, Speech Recognition for captions, and Accessibility for a
few extras such as automatic scrolling and moving windows with a shortcut.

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
and put the screenshot on a background.

- **Copy Table**, new in 1.11: right-click a screenshot's card, or a screenshot in the Library, and
  choose Copy Table. It is copied with its rows and columns; look it over after you paste it. ⌃⇧⌘B
  captures just a table and opens it, so you can check it, correct a cell or save it as CSV.
- **Select Text** (press `E`): drag across words in a screenshot to select them, then ⌘C.
- **Match Text in the Picture**: pick up the font, size and colour of a line in the screenshot for
  the text you add. The font is a best guess from the fonts installed on your Mac.
- **Redact** finds email addresses, card numbers, phone numbers and keys, and covers them. It does
  not look for names, street addresses or passwords, and it can miss something, so look the picture
  over before you share it.

![Checking a table before copying it](table-window.png)

![Selecting text in a screenshot](select-text.png)

## Updating

Snapfinch does not update itself. Your captures and settings stay when you replace the app.

1. Quit Snapfinch: click its icon in the menu bar and choose **Quit Snapfinch**. Closing the window
   is not enough, because Snapfinch keeps running in the menu bar.
2. If an older `Snapfinch.zip` is still in your **Downloads** folder, move it to the Trash. Then
   download the newest `Snapfinch.zip` from this page and unpack it as described under
   [Install](#install). Do not open the new **Snapfinch** in Downloads: drag it into
   **Applications** first and choose **Replace**.
3. Open Snapfinch from Applications. macOS stops each new version once, so go through
   **Open Anyway** again, as described [above](#the-first-time-you-open-it).
4. Give it Screen Recording access again; its **Set up Snapfinch** window comes up to remind you.
   macOS takes each new version for a different app, so the old permission no longer counts, even if
   its switch is still on:
   - Open **System Settings → Privacy & Security → Screen & System Audio Recording**.
   - In the first list, click **Snapfinch**, then the **−** button below that list.
   - Click **+** below the same list, choose Snapfinch in Applications, and check that its switch is
     on.
   - If macOS offers **Quit & Reopen**, click it. Otherwise quit Snapfinch and open it again.

If you had allowed Accessibility as well, renew that too. Remove Snapfinch from the **Accessibility**
list in Privacy & Security; from macOS 27.3 on the list is called **System & App Protection
Override**. Then click Snapfinch's icon in the menu bar, choose **Welcome and Permissions**, click
**Allow…** next to Accessibility and follow what macOS shows.

## Uninstalling

Quit Snapfinch from its menu bar icon and move it from Applications to the Trash.

Your captures stay on your Mac. To remove them as well, choose **Go → Go to Folder…** in the Finder,
enter `~/Library/Application Support`, and move the folder **Snapfinch** there to the Trash.
