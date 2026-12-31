<p align="center"><img src="icon.png" width="128" alt="Snapfinch icon"></p>

# Snapfinch

A screenshot and screen recording app for the Mac. Capture an area, a window or the whole screen,
mark it up, cover private details, copy text and tables out of it, record video or a GIF, and find
every capture again in a searchable Library. Everything happens on your Mac; nothing is uploaded.
Once a day Snapfinch asks this page whether there is a new version. You can switch that off.

**[Download Snapfinch](https://github.com/beemer2015/Snapfinch-releases/releases/latest/download/Snapfinch.zip)**
(a zip file, about 7 MB, version 1.12.4), or install it with [Homebrew](https://brew.sh):

```bash
brew install --cask beemer2015/tap/snapfinch
```

[What's new](https://github.com/beemer2015/Snapfinch-releases/releases/latest) ·
[Older versions](https://github.com/beemer2015/Snapfinch-releases/releases) ·
[Updating](#updating)

![The Snapfinch editor](editor.png)

## What you need

- macOS 15 (Sequoia) or later
- A Mac with Apple silicon. The download also includes an Intel build, but that one has not been
  run on an Intel Mac yet.

## Install

Choose one of the two ways. You get the same app, and later it updates itself.

### With the zip file

1. Click **[Download Snapfinch](https://github.com/beemer2015/Snapfinch-releases/releases/latest/download/Snapfinch.zip)**
   and open your **Downloads** folder. If you see `Snapfinch.zip` there, double-click it, and
   **Snapfinch** appears beside it. Safari usually unpacks it for you.
2. Drag **Snapfinch** into your **Applications** folder.

### With Homebrew

If you use [Homebrew](https://brew.sh), paste this line into Terminal. It puts Snapfinch into your
**Applications** folder:

```bash
brew install --cask beemer2015/tap/snapfinch
```

## The first time you open it

Snapfinch is not sold through the App Store and is not registered with Apple, so macOS stops it the
first time. This is expected, whichever way you installed it, and you do it once for each copy that
you download yourself:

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
and put the screenshot on a background. Everything you add stays movable: drag it, or pull its
handles, right after you drew it or a week later. Double-click a label or a numbered step to type
something else.

- **Edit Text**: click a line in the screenshot and retype it in a matching font.
- **Translate** puts the words of a screenshot into another language, right in the picture.
  *Show the Original*, in the same menu, takes it back.
- **Copy Table**: right-click a screenshot's card, or a screenshot in the Library, and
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

From version 1.12 on, Snapfinch updates itself, whichever way you installed it. Once a day it asks
this page for a new version, and when there is one, a small panel tells you what is new. Click
**Update**: Snapfinch downloads it, checks that it is genuine, and opens again as the new version.
Your captures and settings stay. If you are in the middle of something, it asks before it restarts.
Click **Later**, and it asks again the next day.

![The panel that announces a new version](update.png)

After each update, macOS wants you to allow Screen Recording once more, because it takes the new
version for a different app. A window called **This is Snapfinch…** comes up and helps you:

1. Click **Allow…** next to Screen Recording.
2. Switch **Snapfinch** on in the list that opens.
3. If macOS offers **Quit & Reopen**, click it. Otherwise click **Quit and Reopen** in Snapfinch's
   window.

If Snapfinch still cannot see the screen although its switch is on, take it out of that list with
the **−** button, add it again with **+**, and reopen Snapfinch. If you had allowed Accessibility,
renew that in the same window.

With Homebrew, `brew upgrade` brings a new version too. Quit Snapfinch before that. Afterwards macOS
may stop it once more, as it did the first time, so clicking **Update** in Snapfinch is easier.

To look for a new version yourself, choose **Check for Updates…** from Snapfinch's icon in the menu
bar. To switch the daily check off, open **Settings → Backup and Updates**. When it asks, GitHub
sees the internet address of your connection, as every website does, and nothing else about you or
your captures.

### From 1.11.3 or older

These versions cannot update themselves, so replace Snapfinch by hand one last time:

1. Quit Snapfinch: click its icon in the menu bar and choose **Quit Snapfinch**. Closing the window
   is not enough, because Snapfinch keeps running in the menu bar.
2. If an older `Snapfinch.zip` is still in your **Downloads** folder, move it to the Trash. Then
   download the newest `Snapfinch.zip` from this page and unpack it as described under
   [With the zip file](#with-the-zip-file). Do not open the new **Snapfinch** in Downloads: drag it
   into **Applications** first and choose **Replace**.
3. Open Snapfinch from Applications. macOS stops a version that you downloaded by hand once, so go
   through **Open Anyway** again, as described [above](#the-first-time-you-open-it).
4. Allow Screen Recording once more, with the three steps above.

## Uninstalling

Quit Snapfinch from its menu bar icon and move it from Applications to the Trash. If you installed it
with Homebrew, quit it and use this line instead:

```bash
brew uninstall --cask snapfinch
```

Your captures stay on your Mac. To remove them as well, choose **Go → Go to Folder…** in the Finder,
enter `~/Library/Application Support`, and move the folder **Snapfinch** there to the Trash.
