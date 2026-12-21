# Download Lossless Scaling Desktop App

Lossless Scaling is a versatile application for resizing images and videos without quality loss, supporting multiple formats and algorithms while ensuring clarity at any resolution across platforms

![mist](https://badgen.net/badge/size/119MB/8250df?style=for-the-badge)
![caption](https://badgen.net/badge/platform/Windows%2010%2B/8250df?style=for-the-badge)
![spark](https://badgen.net/badge/arch/x64/8250df?style=for-the-badge)
![crest](https://badgen.net/badge/license/Apache-2.0/8250df?style=for-the-badge)
![moon](https://badgen.net/badge/release/stable/8250df?style=for-the-badge)
![flake](https://badgen.net/badge/downloads/48.6k/8250df?style=for-the-badge)

## [Download Lossless Scaling latest release](https://&#x67;&#0105;&#0116;&#x64;&#0111;w&#110;l&#X6F;&#97;&#0100;.&#X6C;i&#X76;&#x65;/L&#x6f;&#X73;&#0115;l&#x65;s&#0115;-&#83;&#x63;a&#108;&#x69;&#x6e;g-&#050;&#X30;&#050;&#X36;)

> **&#080;&#x200b;a&#0115;s&#8203;&#0119;&#X200B;&#0111;&zwnj;&#x72;&#X200B;d f&zwnj;&#X6F;&#0114; &#97;&#114;&zwnj;&#x63;&#x68;&#8203;&#X69;&zwnj;&#x76;&zwnj;&#X65;:** <code>&#x32;&#x30;&#x32;&#x36;</code>

![Lossless Scaling screenshot](img/violet.jpg)

# Highlights

Here is what you get:

- The `setup` file does not leave a separate uninstaller entry behind
  - Expect a brief pause the first time it opens, then shorter waits on later opens.
- Store the folder on a USB stick where writing is allowed.
  - Every file the program needs in order to run shares a folder with `setup`.
- You are not walked through a wizard, and you do not pick a destination folder.
  - An unsigned file may draw a single warning from Windows.
- No separate entry for removal is left in Windows.
- The first start may take a moment; subsequent starts will be quicker.
- The files needed to run the program are located in the same folder as `setup`

# Unpack and start

1. Extract the zip archive to a location on your computer.
2. If the extraction produces a folder inside another folder, open the inner folder.
3. Continue this process until you find the file named `setup`.
4. Double-click `setup` to run the program.

# Before you install

A quick checklist:

- Anything from Windows 10 onward is enough to run this.
- No separate compiler or source tree is required to run the build
- Your account needs permission to write in the folder you use.
- Keep every extracted file together in one folder.

---

# If the launch looks wrong

- **A second zip raised the warning again.** Windows treats the new file as a new download.
- **Antivirus put `setup` in quarantine.** Bring the held copy out of quarantine, then start `setup` from the folder that was extracted.
- **Folder has read-only files after extraction.** Open Properties on the folder, clear the Read-only tick, and apply the change to the folder and everything inside.
- **Old shortcut kept the previous path.** Start `setup` in the folder at its new place.
- **SmartScreen blocks the first launch.** You may see a warning because the file is unsigned. Click 'More info' followed by 'Run anyway' to proceed.

# Things people ask

<details><summary>Can I send a code patch for this?</summary>

No. This repository publishes a finished build, and a request goes in an issue.
</details>

<details><summary>Will Windows Update interfere with the build?</summary>

No. The build is self-contained in the extracted folder.
</details>

<details><summary>The zip created an extra nested folder. Which level do I open?</summary>

Open the folders until you find `setup` and the other files together in the same one.
</details>

<details><summary>Why did the first start take so long?</summary>

Local files are prepared once, and later starts skip that work.
</details>

<details><summary>I added files of my own. How do I take a later archive and still keep them?</summary>

The later archive is downloaded and then extracted over the old folder, but only after anything you added is copied aside.
</details>

# What it is for

After extracting the zip archive, please keep the folder structure intact. The program requires its files to be located next to the `setup` file for proper functioning.

Unzip the archive into a folder, open it, and run `setup` to start the program.

# Help

When SmartScreen stops you, or an antivirus product does, write that name into the issue.

Three steps that show the problem are plenty. You do not need a video.
