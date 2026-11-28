Linux Handbook:

This handbook aims to show you commands for your Distro or for the Terminal if you have forgotten them or if you are learning them. This Handbook is only for new users.

General Knowledge:

1.  Never type sudo rm -rf because this will remove everthing in your root Folder (Linux equivalent to system32). You can use that command to remove something specificly in your Root Folder or in a Sub Folder (e.g. sudo rm -rf/home/your_user/your_folder_name)
2.  For copy and pasting use: ctrl + shift + c/v you can Change this in your terminal Settings to just use ctrl + c/v. Normally this is only for your terminal so everywhere you could still use ctrl + c/v. There is also a another copy function that only saves the recent stuff you marked which you can insert by Pressing your mouse Wheel (this is seperate to your normal clipboard)
3.  .sh files are the Linux equivalent to Windows Batch files
4.  You can pipe something which means you can get the output form one programm and give it as an input to the next one. (e.g. fortune | cowsay)
5.  Linux is just the kernel which comunicates with with your hardware. A distribution does the rest, stuff like the package manager.
6.  -h or --h after a command displays what the command can do (e.g.cava -h)
7.  You can search for packages through package managers by changing install to search.
8.  There are language specific package managers, but those are kinda niche.
9.  You may need to disabele secure boot for some distros. Secure boot is not good because only Microsoft can verify it. You may need to let it enebled if you want to dual boot with windows.

On Debian-based Linux (Like Ubuntu, Linux Mint):

1.  Update (virtually) all your programms: sudo apt update && sudo apt upgrade
2.  Install from a .deb file: sudo dpkg -i packageName
3.  Remove a .deb file: dpkg --remove packagename
4.  Install something from the package managers online libary: sudo apt install packageName (e.g. sudo apt install cowsay)
5. Remove something you downloaded from the package managers online libary: *sudo apt remove packageName (e.g. sudo apt remove cowsay)

On Arch-based Linux (Like Manjaro, Cachy Os, Endeavour Os):

1.  Update: sudo pacman -Syu
2.  Install something from repo: sudo pacman -S packageName (e.g. sudo pacman -S cowsay)
3.  Remove something you downloaded from the repo: sudo pacman -R packageName(e.g. sudo pacman -R cowsay)
4.  When installing something from the AUR (Arch User Repository) be careful what you download because there can be malicious files

On Fedora-based Linux (like Nobara, Bazzite):

1.  Update: sudo dnf upgrade
2.  Install from a .rpm file: *sudo rpm -i path_to_file (e.g. sudo rpm -i openrgb.rpm -> make sure you’re in the correct folder)
3.  Remove a .rpm file: sudo rpm -e packageName (e.g. sudo rpm -e openrgb)
4.  Install something from Repo: sudo dnf install packageName (e.g. sudo dnf install cowsay) 
5.  Remove something you downloaded from the repo: sudo dnf remove packageName (e.g. sudo dnf remove cowsay)

General Linux commands:

1.  ls -> List Storage (ls -a to list dot/hidden files)
2.  cd -> Change Directory (e.g. cd ~/Downloads -> to go to Downloads Folder in terminal. ~ stands for your Home folder; cd .. to go a directory back)
3.  echo -> prints out what you type after it (e.g. echo Hello, World -> hello). This is good for debugging
4.  sudo -> Execute command as root (Admin)
5.  mkdir -> make a directory / create new folder
6.  su - -> Login as root (Admin)
7.  sudo shutdown (now) -> to shutdown in 1 min or now
8.  ctrl + c -> stops a Process in a terminal Windows
9.  lsusb -> lists all usb connections
10. history -> shows you terminal history (type history -c to clear)
11. ping -> to check if your connection is working (e.g. ping gentoo.org)
12. lsblk -> lists storage devices
13. yes -> prints yes so that you dont need to type yes when installing (yes | sudo packagemanager install package)

KDE Desktop Environment:

1.  Super (Windows Key) + Esc -> Open Task Manager (System Monitor)
2.  Ctrl + Alt + t -> open Terminal (Konsole)
3.  Super (Windows Key) + i -> open Settings
4.  Super (Windows Key) + e -> Open file Manager (Dolphin)
5.  Super (Windows Key) or Alt + spacebar -> to search for files

Gnome Desktop Environment:

Getting Help:

1.  Make sure you read error you get throughly to make sure that you know what to ask.
2.  You can ask a friend, a LLM (like duck.ai or chatgpt.com), Reddit or the documentation of your distro or from the distro your distro is based on for help.
3.  When pasting commands to your terminal make sure to read then beforhand so that you know what your doing.
4.  Make shure what package manager (pacman, dnf) you use or the distro/ the distro your distro is based on.
5.  LLM: LLMs output errors so beware which commands you copy and use.

Text Editor:

1. For new Linux user nano is very easy. You can type nano filename.filetype after you cd into the Right Directory. aYou can save with ctrl + s and Exit with ctrl + x. Normally the keybinds are displayed at the bottom of the terminal screen.
2. There’s also msedit, which is an open source project by Microsoft. You can install it with your package manager and get a more appealing app than nano.
3. There’s Neo-/vim which is Hard and confusing and is not easy for new users. You can edit files n-/vim example.txt then pressing a to go into insert mode and after you you want to save, press escape to go into Normal mode Press : then w to write, q to quit and wq to write and quit. Neo-/vim does also support almost any coding language (e.g. .py, .rs, .java) for editing.

Switching Distros:

1.  Your first distro should be a easy distro to get you to try Linux out like Mint or Bazzite where everthing should work out of the box. Then you should look a other distros to see what they have what your current distro doesnt have or what you like more about that distro. Or you could just try a new Window Manager/Desktop Environment. It is recommended to switch distros a few times to see what you like the most. For finding new distros you can use distrowatch or distrosea to search for new ones.

Zip/tar.xz:

1.  When using a file manager you should have the option to unpack a .zip or .tar file. If not you can download ark or any other programm that does the same from your repo.

Flatpak/appimage:

1.  Flatpaks are programms that work on any distro and are in a sandbox so that it cant destroy your pc. A appimage is a programm that works on any linux distro, you can open it by double clicking on it in your file manager.

Immutable/mutable:

1.  A immutable OS is a OS that locks some files in read only so that you cant edit these files. The result of this is that you cant install programms normally. (popular immutable distros are: Bazzite and SteamOS)

Cool cli apps or Programms:

1.  Cava - a audio visualitation tool.
2.  cowsay - a tool to let creature say some text you give it.
3.  fortune - gives out a quote or text.
4.  spotui - a Terminal user interface (Tui) version of spotify
5.  fastfetch - gives a ascii logo of your distro out and some system specs. It can also display a picture instead of ascii.
6.  fetch - fastfetch just with a 3d ascii logo.
7.  prism launcher - linux native minecraft launcher with mod support for modrinth and curseforge mods.
8.  SuperTuxKart - Mario Kart open source clone.
9.  sl - a meme programm that plays a unskipable train. It’s for people how type ls to fast.
10. code oss -> open source version of visual studio code.

Other stuff:

1.  Most drivers are baked into Linux's Kernel. In some cases you need to install drivers with your package manager, but thats rare.
2.  You usually don’t have to change anything in the BIOS / UEFI. If you need to change something, beware that you can reset the configuration sometimes by reinserting the CMOS Battery or shorting out your reset jumpers.
3.  Why are distros based on something? There is the Linux Kernel and there are three important distros: Debian, Arch, Fedora. Almost any other distro is based on those three and uses similar commands.
4.  You can let your Linux PC run on Standby the whole time. Linux is really efficient and rebooting it is usually unnecessary. Though you should still regulary reboot your system.
5.  Can anyone have admin privileges? Yes. Almost yes. Linux works not like Windows: Everyone can give a programm sudo on his account. Most computers arent locked down any further.
6.  Programm XY is Windows only? There are usually alternatives, or go with the open source alternatives. Use wine for gerneral programms. Choose bottles or Proton for games. Or open a virtual machine.
7.  With ssh you can get remote access to a remote PC’s Terminal. It’s secure if it is in your own network and if you dont forward ports.

The newest version can be found at:

mrdatenschutz Nexora Website -> https://mrdatenschutz.github.io/Nexora/index.html
share.io organization -> https://github.com/share-io
