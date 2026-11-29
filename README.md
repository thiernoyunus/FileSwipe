<p align="center"><img src=".github/assets/logo.png" width="112" alt="FileSwipe app icon"></p>

<h1 align="center">FileSwipe</h1>

<p align="center"><strong>Clean up messy folders by swiping, one file at a time.</strong></p>

<p align="center">Free for Mac · macOS 14 or later</p>

![FileSwipe showing a photo with a big KEEP stamp, and Delete and Keep buttons below](docs/screenshots/02-swipe-card.png)

## Keep it or toss it

Open your Downloads folder, or any folder. You see one file at a time. Swipe right to keep it, or left to send it to the Trash. Changed your mind? Press **⌘Z** to undo.

## Look before you decide

Photos and PDFs show a preview, and videos play right in the card. A folder counts as one card: open it, check what's inside, and trash just one file without losing the rest.

<p align="center"><img src="docs/screenshots/03-folder-inside.png" width="650" alt="Looking inside a folder and trashing one file"></p>

## Nothing disappears for good

Deleted files go to the Mac Trash, so you can still get them back. Kept files aren't touched at all. FileSwipe only sees the folders you open.

## Get started

There's no download yet, so you build it with Xcode (Apple's free app for making Mac apps):

```bash
git clone https://github.com/thiernoyunus/FileSwipe.git && cd FileSwipe
brew install xcodegen && xcodegen generate
open FileSwipe.xcodeproj
```

Then pick **My Mac** and press **Run** (⌘R). Free and open source under the [MIT license](LICENSE).
