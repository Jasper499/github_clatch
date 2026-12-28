<img src="site/static/icon.svg" width="96" height="96" alt="The PocketNT icon: the Android robot with a window in its body">

# PocketNT

**Run Windows programs on Android: ARM64 natively, x64 and 32-bit x86 with Windows' own translator.**

PocketNT is a user-mode NT kernel. It loads unmodified Windows programs and Microsoft's own DLLs
into ordinary Android processes, where ARM64 code runs directly on the phone's CPU, and it answers the
system calls they make. There is no virtual machine. Programs for Intel and AMD (x64 and 32-bit x86) run too: Windows 11 for Arm brings
a translator for them, Prism, and PocketNT runs it.

[![Watch the video on YouTube: PocketNT 0.2.0 runs x64 Windows programs on a Pixel 10 Pro](site/static/images/video-x64.jpg)](https://youtu.be/5ws9RY33JBY)

**New in 0.2.5: 32-bit programs**, and the app in 25 languages. The video above shows x64 programs, new in 0.2.0 (1:40). The first video shows the way
[from the download of Windows to its desktop](https://youtu.be/SWrLO1bKi5s) (1:49):

[<img src="site/static/images/video.jpg" width="320" alt="Watch the first video on YouTube: PocketNT 0.1.0, from the download of Windows to its programs">](https://youtu.be/SWrLO1bKi5s)

![Explorer on a Pixel 10 Pro](site/static/images/explorer.jpg)

| Start | Window switcher |
| --- | --- |
| ![The Start menu](site/static/images/start.jpg) | ![The window switcher over Task Manager](site/static/images/switcher.jpg) |

| LibreOffice Calc, x64 | Audacity 4, x64 |
| --- | --- |
| ![LibreOffice Calc for x64 with a table and a chart](site/static/images/calc-x64.jpg) | ![Audacity 4 for x64 plays a track](site/static/images/audacity-x64.jpg) |

![PowerShell on the desktop](site/static/images/powershell.jpg)

[Website](https://pocketnt.com) · [Software that runs](https://pocketnt.com/software) · [Discord](https://discord.gg/GJquA7AbEs) · [Telegram](https://t.me/pocketnt) · [Report a problem](https://github.com/everettjf/PocketNT/issues)

These pictures are from the app on a Pixel 10 Pro, with an English Windows.

## Status

PocketNT is young: 0.1.0 was its first public version, and many programs will not start yet.

It has been tested on one device, a Pixel 10 Pro, with Windows 11 Pro 26H2 (build 26300.10251),
in English and in Simplified Chinese. We have no other phones to try it on, so this is where
[your report](https://github.com/everettjf/PocketNT/issues) helps most.

| Area | Works today |
| --- | --- |
| Phone | Setup on the phone alone, with the download of Windows; the app in 25 languages, touch, programs as Android windows, the phone's files as a drive |
| Desktop | Icons, wallpaper, Recycle Bin, drag and drop, and a clipboard shared with Android |
| Shell | PocketNT's own Start menu with search, taskbar, window switcher, notification area and notifications |
| Folders | Explorer's windows: browse, copy, move, rename, delete, undo, properties, Control Panel |
| Programs | Microsoft Edge, Firefox, Visual Studio Code, LibreOffice, Paint.NET, VLC, 7-Zip, Notepad++, Git, Node.js, Python and [more](docs/programs.md); Windows' own Notepad, Registry Editor and Task Manager |
| x64 programs | Through Prism, with Direct3D 11 on the GPU and sound: LibreOffice, Audacity, Obsidian, qBittorrent, RetroArch, ScummVM, Chocolate Doom, MPC-HC, Notepad++, Node.js, Python and [more](docs/programs.md#for-x64) |
| 32-bit programs (x86) | Through Prism too, with the 32-bit part of Windows: Firefox, 7-Zip, Notepad++, WinMerge, VLC, SumatraPDF and [more](docs/programs.md#for-x86-32-bit), and the many installers that are 32-bit programs |
| Frameworks | .NET 10 and .NET Framework 4.8, with WinForms and WPF; PowerShell 5 and 7; Electron; web pages in programs (WebView2); management consoles such as Services and Event Viewer |
| Installers | Windows Installer packages (MSI), with their entries in Start and in the list of programs |
| Command line | `cmd.exe` and many of the System32 console tools, in a console window or over adb |
| System | A user account that logs on, services, `lsass`, local RPC and COM, the phone's time zone |
| Network | Sockets, DNS, HTTPS and `ping` |
| Graphics | Direct3D 11 on the phone's GPU through Vulkan; Direct2D, DirectWrite and DirectComposition; Direct3D 9 and 12 on the processor |
| Sound | Programs play and record through Android's audio |

PocketNT runs ARM64 programs, since 0.2.0 also x64 ones, and since 0.2.5 32-bit ones (x86), with them the installers of many
64-bit programs. Where a program has an ARM64 version, take that: it starts faster. [Programs that work](docs/programs.md) says more.

Not supported yet: Store and other packaged apps (the Windows 11 Start menu, taskbar and Settings are
such apps), printing, AAC sound, and Windows' own firewall and task scheduler. The
[roadmap](docs/roadmap.md) says what comes next and lists the known limits.

**On security.** Programs run with the rights of the Android app that hosts them, and nothing more.
Inside, PocketNT does not enforce Windows' own boundaries: file permissions, restricted tokens and app
containers are kept but not checked. A browser's sandbox starts, but protects less than it does on
Windows. Do not use PocketNT to open what you do not trust.

## Install

You need an arm64 phone or tablet with Android 10 or later, about 14 GB of free space, and a license for Windows 11. No computer, no root.

1. Download the APK from the [releases](https://github.com/everettjf/PocketNT/releases) and open it on the phone.
2. Choose the language of Windows, English or Simplified Chinese, and accept Microsoft's terms.
3. Tap *Download and install*. The app contains no Windows files; it downloads Windows from Microsoft's server, 6.4 GB, checks it and installs it.

[Install](docs/install.md) has the details, and what to do if it does not work.

## Use

A tap is a click, a long press a right click. One finger scrolls, two zoom. *Mouse* in the bar turns touches into a
trackpad for a pointer drawn on the desktop, with a dock for its buttons and wheel. The keyboard appears when you tap
where text goes. The button with three lines in the taskbar opens a menu with everything else: a window of its own for a program, the
phone's storage as a drive, a report to copy when something fails.

[Use](docs/use.md) goes through it, with files, displays, keyboards, and what the app asks of the network.

## How it works

![PocketNT's architecture, from top to bottom: unmodified programs; Windows' own DLLs; system calls, caught with seccomp; PocketNT with its kernel, drivers and shell; Android with the Linux kernel, Vulkan and AAudio](docs/images/architecture.svg)

- **Loading.** PocketNT maps `ntdll.dll` and the program, sets up what Windows would, and lets
  Microsoft's own loader do the rest.
- **x64 programs.** Windows' DLLs have a second view for them, still ARM64 code, and only the program's own code goes through
  Prism. PocketNT does for Prism what Windows' kernel does.
- **System calls.** Each `svc` instruction in Windows code raises a signal, and PocketNT serves the
  call. It reads the call numbers from the DLLs at start, so it is not tied to one Windows build.
- **Processes.** Every Windows process is an Android process. Windows, registry changes and shared
  kernel objects live in memory that all of them map.
- **Memory.** The DLLs that programs have in common are in the phone's memory once.
- **Shell.** The desktop's icons and folder windows are Microsoft's code. Start, the taskbar and
  notifications are a small program of PocketNT's own.
- **Graphics.** Microsoft's Direct3D runtime loads PocketNT's display driver, which draws with the
  phone's Vulkan driver. Without a GPU, Microsoft's software renderer (WARP) takes over.

[docs/architecture.md](docs/architecture.md) goes through each part.

## Documentation

Also on [pocketnt.com](https://pocketnt.com/docs/install), with a [blog](https://pocketnt.com/blog).

- [Install](docs/install.md) and [use](docs/use.md)
- [Programs that work](docs/programs.md): what was tried, where to get it, how to install it; also as [a list to search](https://pocketnt.com/software)
- [The Windows image](docs/windows-image.md): where to get it, which files work
- [Architecture](docs/architecture.md): how each part works
- [Development](docs/development.md): build, run from a shell, debug, test
- [Roadmap](docs/roadmap.md): what is done, what comes next, known limits
- [Changelog](CHANGELOG.md)
- [Contributing](CONTRIBUTING.md) and [security](SECURITY.md)

## Clean room

PocketNT is original work, written from public documentation, public structure layouts, and
observation of what Windows programs ask for at run time. It contains no Microsoft code.

## Thanks

To [iDroid](https://github.com/tiann/iDroid), which runs iOS on Android. It showed that another system's programs can run
natively on a phone, on a kernel made for them, and gave us the idea for PocketNT. The code here is our own.

## License

[GPL-3.0](LICENSE). You may use, study, change and share PocketNT; what you distribute that is built on it has to be
under the same license, with its source. The license covers PocketNT only. Windows and the programs you run have
their own.

PocketNT is an independent project, not affiliated with or endorsed by Microsoft or Google. Windows is a trademark of
Microsoft, Android of Google.

The Android robot in the icon is reproduced or modified from work created and shared by Google and used according to
terms described in the [Creative Commons 3.0 Attribution License](https://creativecommons.org/licenses/by/3.0/).
