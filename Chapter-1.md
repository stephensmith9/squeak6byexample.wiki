# A Quick Tour of Squeak

In this chapter, we will give a high-level tour of Squeak to help you get comfortable with the environment. There will be plenty of opportunities to try things out, so it would be a good idea if you have a computer handy when you read this chapter.

We will use this icon :mouse: to mark places in the text where you should try something out in Squeak. In particular, you will fire up Squeak, learn about the different ways of interacting with the system, and discover some of the basic tools. You will also learn how to define a new method, create an object, and send it messages.

## 1.1 Getting Started

Squeak is available as a free download from [http://squeak.org/downloads/](http://squeak.org/downloads/). Normally you would download the current release for your operating system from the _Quick Download_ section. However, at the time of this writing, Squeak 6.0 is in alpha status. Next to the Quick Download section is a _Current Alpha Version_ section. See Figure 1.1 below.

![Download Squeak](https://github.com/stephensmith9/squeak6byexample/raw/master/figures/figure-1-1-download.png)

> Figure 1.1: Downloading Squeak

It might seem nonsensical to work with an _alpha_ version, but we are not writing production code in this book. If we crash Squeak because of a bug in an alpha version we are actually helping Squeak development by reporting it to the _Squeak - Dev_ mailing list. Once there is a stable 6.0 version we'll stick to that. Be sure to check back here or at the Squeak Download page (or better yet follow the _Squeak - Dev_ mailing list) to watch for a stable 6.0 version.

:mouse: _Follow the download link shown in Figure 1.1 and select the Squeak6.0alpha-17606-32bit folder. From inside the folder, download either the `Squeak6.0alpha-17606-32bit-All-in-One.zip` file or select another zip file that directly matches your platform (e.g. `Squeak6.0alpha-17606-32bit-201704270225-Windows.zip`). The All-in-One version means what it says — you get all platforms in one zip file. It doesn't matter which zip file you download as we will explain the differences in the layout of the expanded files next (it is important to use the same build number, 17606, but if you are in the folder we mentioned previously then all the files in that folder pertain to that build number)._

:pushpin: AUTHOR NOTE: Insert updated text here about contents of zip files, file and folder layouts, and explanations of virtual machines, the sources file, and the image file.

Most of the introductory material in this book will work with any version, so if you already have one installed, you may as well continue to use it. However, if you notice differences between the appearance or behaviour of your system and what is described here, do not be surprised. On the other hand, if you are about to download Squeak for the first time,
you may as well grab the version of Squeak we mention here.

As you work in Squeak, the _image_ and _changes_ files are modified, so you need to make sure that they are writable. Always keep these two files together. Never edit them directly with a text editor, as Squeak uses them to store the objects you work with and to log the changes you make to the source code. It is a good idea to keep a backup copy of the downloaded _image_ and _changes_ files so you can always start with a fresh image and reload your code.

The _sources_ file and the VM can be read-only — they can be shared among different users. All of these files can be placed in the same directory, but it is also possible to put the Virtual Machine and _sources_ file in a separate directory where everyone has access to them. Do whatever works best for your style of working and your operating system.

### Launching

The first step will be to extract the files and folders from the downloaded zip file. For the All-in-One zip file, you should first create a folder to extract the files into, as it contains two files in the root of the zip file that you might not see otherwise. For the platform-specific zip file, it's safe to extract it anywhere on your system as the contents are self-contained in a folder.
  
If you downloaded the All-in-One zip file it includes _launch_ files for different operating systems:

- Windows — double-click `squeak.bat`
- Linux — run `squeak.sh` from your terminal or double-click it from your file manager
- Mac — the folder ending in .app will appear in Finder as a double-clickable icon

If you downloaded a zip file related to your operating system, do whatever your operating system expects to start Squeak: 

- Windows — double-click `squeak.exe`
- Linux — run `squeak.sh` from your terminal or double-click it from your file manager
- Mac — drag the .app folder to your Applications folder and double-click the Squeak icon

Alternate methods are:

- drag the .image file onto the icon of the virtual machine
- at the command line type the name of the virtual machine followed by the path to the .image file
- double-click the .image file

:warning: Be careful when double-clicking the image file if you have multiple VMs installed on your machine — the operating system may not automatically pick the right one. In this case, it is safer to drag and drop the image onto the intended virtual machine or to use the command line.

:mouse: _Start Squeak._

Once Squeak launches, you will see a single window (see Figure 1.2), with two options: Configure or Skip. If you select the Configure option you will be guided through some common settings. We recommend you select Configure as the guided portion provides good explanations of some common settings. If you choose Skip, defaults will be selected for you but you can always change any of the settings later from the main menu.

:information_source: _If some of the text appears hidden or obscured during the guided portion of the initial configuration, simply make the window larger (or full-screen) and the layout will auto-adjust._

![Initial Screen](https://github.com/stephensmith9/squeak6byexample/raw/master/figures/figure-1-2-initial-screen.png)

> Figure 1.2: Initial Screen

### First Interaction

A good place to get started is to read the _Welcome to Squeak_ window. The Help menu also contains many topics of interest.

:pushpin: AUTHOR NOTE: If the Welcome to Squeak window is closed and Squeak is closed with the `save and quit` option, it's not obvious how to get the window back. All of the contents are available from the Help menu (simply click the first item _Squeak Help_) but the order and layout of the information are slightly different than the initial window. And you don't see the cool balloon graphic any longer. Provide instructions here on how to reinstate the original _Welcome to Squeak_ window.

If you are impatient and don't like to read, it may not be obvious how to do anything within the user interface (UI). Especially since the Squeak UI is not anything like your operating system's UI. This might seem strange to you, but it's intentional. On every platform that you use Squeak, your UI will look identical. The advantage is obvious, but some see this as a disadvantage — your users are already familiar with their operating system's UI and now have to learn another. Do not fear, the UI controls are very intuitive, even for first-time users.

The first thing we'll introduce is the World menu, which you may have already accidentally opened, by clicking on the empty (dark gray) desktop, anywhere outside the _Welcome to Squeak_ window. The menu will appear as in Figure 1.3 below.

![World Menu](https://github.com/stephensmith9/squeak6byexample/raw/master/figures/figure-1-3-worldmenu.png)

> Figure 1.3: The World Menu

Notice that the menu will disappear if you click on the desktop again. Squeak menus stay open after a click-and-release action but only for you to select an option from the menu (the technical term for this is _modality_ — we say that the menu is _modal_). If you want the menu to stay open indefinitely, press the pushpin icon at the top right of the menu. Now you can click outside the menu and it will stay open (though if you click on the desktop again you'll get a second World menu).

:information_source: _The Welcome to Squeak window is an example of a non-modal window._

Once pinned, the menu can easily be closed (click the red X icon at the top left) and even moved around the screen by grabbing the title of the menu and dragging it. See, we told you it would be easy to use the UI!

:mouse: _Try opening the World menu, pinning it, repositioning it, and finally closing it._

Other menu types also exist — context and halo menus. If you right-click (or context-click — use the opposite button you used to bring up the _World_ menu) you will get a context menu (see Figure 1.4 below). It's a completely different _world_ menu. It not only has fewer options but it's also titled 'world', without a capital 'W' (the lowercase name is just to differentiate it from the main World menu — context menus do not always have titles and it's not a requirement for them to be lowercase). Just as with most modern operating systems, the context-menus do what you expect them to do — they provide functions in the context of where you selected to open them.

![Context Menu](https://github.com/stephensmith9/squeak6byexample/raw/master/figures/figure-1-4-contextmenu.png)

> Figure 1.4: Context Menu

The halo menus are probably something you have not seen before. Halos are a powerful feature of graphical-driven development and can be used extensively in the Squeak UI. But before we show you how to open and use them, we need to address the elephant in the room — naming mouse buttons.

:pushpin: AUTHOR NOTE: Explain the coloured button theory, and how modern day terms are more favourable here.

:mouse: _Explore opening different menu types in other parts of the Squeak interface. Don't worry if you mess something up, you can always close Squeak without saving and then re-open it in the last saved state — before you messed it up._ :wink: 

To be continued...



