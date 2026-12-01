# Linux Handbook:

This handbook aims to show you commands for your distro or for the terminal if you have forgotten them or if you are learning them. This handbook is only intended for new users, but it can also help experienced users who have dementia.

## General Knowledge:

1.  Never type `sudo rm -rf / --no-preserve-root`, because this will remove everything in your root folder (that's your entire hard drive, every piece of data *will* be lost).
2.  Instead you can use `rm -r` to **r**ecursively remove files in a folder, including the folder. Example usage is: `rm -r your/target/folder`. For normal files you can just use `rm` (e.g. `rm example.txt`).
3.  For copying and pasting use `CTRL + SHIFT + C/V`. You can change your terminal settings to just use `CTRL + C/V`. Normally this is limited to your terminal, so you can still use `CTRL + C/V` everywhere else.
4.  There is also a another copy function that only saves the last selection you marked. You can insert the last selection by clicking your mouse wheel.
5.  `.sh` files are the Linux equivalent to Windows Batch files.
6.  You can pipe the output of a command into another command. That means you can get the output from one program and give it as an input to the next one. (e.g. `fortune | cowsay` will generate a `fortune` and then let `cowsay` output it)
7.  Linux is just the kernel which communicates with with your hardware. A distribution does the rest, like providing packages or the package manager.
8.  `-h` or `--help` after a command displays what the command can do (e.g. `cava -h`)
9.  There are language specific package managers, but those are kinda niche. (Annotation from @pattycoder01: "I have never heard of that")
10.  You may need to disable secure boot for some distros. You may need to leave it enabled, if you want to dual boot with Windows.

### On Debian-based Linux (Like Debian, Ubuntu, Linux Mint):

1.  Update (basically) all your programs: `sudo apt update && sudo apt upgrade`
2.  Install from a .deb file: `sudo dpkg -i path/to/file`
3.  Remove a .deb file: `dpkg --remove packageName`
4.  Install something from the package manager's online libary: `sudo apt install packageName` (e.g. `sudo apt install cowsay`)
5.  Remove something you downloaded from the package manager's online libary: `sudo apt remove packageName` (e.g. `sudo apt remove cowsay`)

### On Arch-based Linux (Like Manjaro, CachyOS, EndeavourOS):

1.  Update: `sudo pacman -Syu`
2.  Install something from repo: `sudo pacman -S packageName` (e.g. `sudo pacman -S cowsay`)
3.  Remove something you downloaded from the repo: `sudo pacman -R packageName` (e.g. `sudo pacman -R cowsay`)
4.  When installing something from the AUR (Arch User Repository) be careful what you download, because there can be malicious programs. You should check the PKGBUILD beforehand, be it using an AI assistant if you don't have experience.

### On Fedora-based Linux (like Fedora, Nobara, Bazzite):

1.  Update: `sudo dnf upgrade`
2.  Install from a .rpm file: `sudo rpm -i path/to/file` (e.g. `sudo rpm -i openrgb.rpm` -> make sure you're in the correct folder)
3.  Remove a .rpm file: `sudo rpm -e packageName` (e.g. `sudo rpm -e openrgb`)
4.  Install something from the repo: `sudo dnf install packageName` (e.g. `sudo dnf install cowsay`) 
5.  Remove something you downloaded from the repo: `sudo dnf remove packageName` (e.g. `sudo dnf remove cowsay`)

## General linux commands:

1.  `ls` -> **l**i**s**t files (ls -a to list dot/hidden files)
2.  `cd` -> **c**hange **d**irectory (e.g. `cd ~/Downloads` -> to go to the Downloads folder in the terminal; `~` stands for your Home folder; `cd ..` to go a directory back)
3.  `echo` -> prints out what you type after it (e.g. `echo "Hello World!"` -> Hello World!). This is good for debugging or creating bash files.
4.  `sudo` -> Execute command as root (admin; e.g. `sudo touch myself.txt`)
5.  `mkdir` -> **m**a**k**e a **dir**ectory / create new folder (e.g. `mkdir foldername`)
6.  `su -` -> Login as root (admin)
7.  `systemctl poweroff` -> to shut your PC down
8.  `systemctl reboot` -> to reboot your PC
9.  `CTRL + C` -> not a command, rather a keyboard shortcut that stops a currently running process in a terminal window
10.  `lsusb` -> **l**i**s**ts all **usb** connections
11.  `lsblk` -> **l**i**s**ts all **bl**oc**k** devices (hard drives, SSDs, USB sticks, etc.)
12.  `history` -> shows you terminal history (type `history -c` to clear)
13.  `ping` -> to check if your connection is working (e.g. `ping 8.8.8.8` to ping the Google DNS server)
14.  `yes` -> spams `y`, so that you dont need to type yes when installing something (e.g. `yes | sudo packagemanager install package`, although a similar effect can be achieved using `-y` as an argument, e.g. `sudo packagemanager install package -y`)

## KDE desktop environment:

1.  `Super (Windows Key) + Esc` -> open task manager (System Monitor)
2.  `CTRL + ALT + T` -> open terminal (Konsole)
3.  `Super (Windows Key) + I` -> open settings
4.  `Super (Windows Key) + E` -> open file manager (Dolphin)
5.  `Super (Windows Key) or ALT + SPACE` -> to search for files

## Gnome Desktop Environment:
You are on your own here. My deepest condolences for having to use GNOME.

## Getting Help:

1.  Make sure you read the error you get thoroughly, to make sure that you know what to ask.
2.  You can ask a friend, a LLM (like duck.ai or chatgpt.com), reddit or the documentation of your distro. 
3.  When pasting commands to your terminal, make sure to read them beforehand so that you know what you're doing.
4.  When describing the error, make sure to tell which distro you use. Some help only works for people with Ubuntu, some only works for people who use Arch btw :3.
5.  LLM: LLMs can make errors, so check which commands you copy and use beforehand.

## Text Editors:

1. For new Linux users, `nano` is very easy. You can type `nano filename.filetype` after you `cd` into the right directory. You can save with `CTRL + S` and exit with `CTRL + X`. Normally the keybinds are displayed at the bottom of the terminal screen.
2. There is also `msedit`, which is an open source project by Microsoft. You can install it using your package manager and get a more appealing app than `nano`.
3. And last, but not least there is `neo-/vim`, which is hard and confusing and is not easy for new users. You can edit files using `n-/vim example.txt`, then pressing `A` to go into insert mode and after you you want to save, press `ESCAPE` to go into normal mode. Press `:` then `w` to write, `q` to quit and `wq` to write and quit. Neo-/vim does also support almost any coding language (e.g. .py, .rs, .java) for editing.

## Switching Distros:

Your first distro should be easy to learn, to get you to try linux out. Good examples are `Linux Mint` or `Bazzite`, where everything should work out of the box. Then you should look a other distros to see what they have, what your current distro doesn't have or what you like more about that distro. Or you could just try a new Window Manager/Desktop Environment. It is recommended to switch distros a few times to see what you like the most. Alternatively you can also use [DistroSea](https://distrosea.com/) to try out various distributions in your browser. For finding new distros you can use [DistroWatch](https://distrowatch.com/) or DistroSea.

## zip/tar.xz:

When using a file manager you should have the option to unpack a .zip or .tar file. If not, you can download `Ark` or any other program that does the same using your package manager.

## Flatpak/AppImage:

Flatpaks are programs that work on any distro and are in a sandbox, so that they can do less harm if they are malicious. An AppImage is a program that works on any linux distro, you can open it by double clicking on it in your file manager.

## immutable/mutable:

An immutable OS is a OS that locks some files in `read-only`, so that you can't edit those files. The result of this is, that you can't install programs normally. (popular immutable distros are Bazzite and SteamOS)

## Cool CLI apps or programs:

1.  `cava` - An audio visualization tool.
2.  `cowsay` - A tool to let a creature say some text you give it.
3.  `fortune` - Prints out a quote or text.
4.  `spotui` - A **t**erminal **u**ser **i**nterface (TUI) version of spotify
5.  `fastfetch` - Prints an ASCII logo of your distro and some system specs. It can also display a picture instead of ASCII.
6.  `fetch` - `fastfetch`, just with a 3D ASCII logo.
7.  `Prism Launcher` - linux native minecraft launcher with mod support for modrinth and curseforge mods.
8.  `SuperTuxKart` - Mario Kart clone, but open-source.
9.  `sl` - a meme program that plays a unskippable train. It's for people who type `ls` too fast.
10. `Code OSS` -> open-source version of VSCode.

## Other stuff:

1.  Most drivers are baked into the linux kernel. In some cases you need to install drivers with your package manager, but that's rare.
2.  You usually don't have to change anything in the BIOS / UEFI. If you need to change something, beware that you can sometimes reset the configuration by reinserting the CMOS Battery or shorting out your reset jumpers.
3.  Why are distros based on something? There is the linux kernel and there are three important distros: Debian, Arch and Fedora. Almost any other distro is based on those three and uses similar commands.
4.  You can let your Linux PC run on standby the whole time. Linux is really efficient and rebooting it is usually not necessary, although we are advising that you reboot your PC at least when you've installed a new kernel.
5.  Can anyone have admin privileges? Yes. Almost yes. Linux doesn't work like Windows: Everyone can give a program `sudo` on his account. Most computers aren't locked down any further.
6.  Program XY is Windows only? There are usually open-source alternatives. If you need to use a specific software, use `wine` for general programs. Choose `bottles` or `Proton` for games. Or, if nothing works, create a virtual machine with windows and run it there.
7.  With `ssh` you can get remote access to a remote PC's shell. It's secure if it's in your own network and if you don't forward the ssh port (usually 22 or 23).

## Related links:

Nexora Website by @mrdatenschutz -> [Nexora](https://mrdatenschutz.github.io/Nexora/index.html)

share.io organization -> [share-io](https://github.com/share-io)

## Credits

This handbook was first written by @CookieFischi and then corrected and redesigned by @pattycoder01.
