# Yolo for Android

Android builds of Yolo, a remote control for the [pi](https://github.com/earendil-works/pi) coding agent: pair your phone with a pi session on your computer, follow the conversation, send messages, and approve or deny tool calls. Traffic goes through a relay and is end-to-end encrypted.

This repository holds releases only.

## Install

1. Open the [latest release](https://github.com/unixmonks/yolo-releases/releases/latest) on your phone and download the `.apk`.
2. Open it and allow installs from your browser when Android asks. Android 10 or newer.
3. In pi, run `/rc`, then enter the relay address and the code it shows.

Every release is signed with the same key, so a new version installs over the last.

SHA-256 of the signing certificate: `E0:33:68:DA:20:CB:9D:EC:A5:24:41:22:77:B6:C3:02:36:B1:F3:E6:53:FC:E7:F3:30:FE:B9:E4:70:A8:07:2E`
