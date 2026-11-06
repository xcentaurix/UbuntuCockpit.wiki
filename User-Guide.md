# UbuntuCockpit User Guide

UbuntuCockpit installs an Ubuntu system into a folder on a disk of your Enigma2 receiver and lets you enter it with the command `ubuntu`. This page is for everyone who wants to use it. How it is built is on [How it works](How-It-Works).

## Contents

1. [Requirements](#requirements)
2. [Before you install](#before-you-install)
3. [Installation](#installation)
4. [Using the Ubuntu](#using-the-ubuntu)
5. [Your files and your git repositories](#your-files-and-your-git-repositories)
6. [SSH keys](#ssh-keys)
7. [Installing more software](#installing-more-software)
8. [Updating the plugin](#updating-the-plugin)
9. [Removing and reinstalling](#removing-and-reinstalling)
10. [The setting](#the-setting)

---

## Requirements

| What | Why |
|---|---|
| A receiver with a **32-bit ARM** processor (`armhf`, `uname -m` says `armv7l`) | The package downloads the `armhf` Ubuntu. Other processors are not supported |
| **root** access by telnet or ssh | The Ubuntu is entered with `chroot`, which only root may do |
| An internet connection while installing | The Ubuntu base (about 31 MB) is downloaded from GitHub, and more than that is installed from the Ubuntu servers afterwards |
| A **disk with free space**: a USB stick, a hard disk, any mounted storage | The base that is downloaded is about 31 MB compressed and 102 MB unpacked, and the installation then adds Python, git, vim and the linters. Plan for at least 1 GB (my estimate for what the packages add), and for more if you install a lot: one installation in daily use, with a development toolchain and caches, measured 4.2 GB. Do not use the receiver's flash memory |
| `wget` and `tar` on the receiver | The installation uses them to fetch and unpack the base. They are present on the usual Enigma2 images (check with `which wget tar`) |

The disk must stay connected. If you unplug it, the `ubuntu` command stops working until it is back.

## Before you install

**The order of these steps matters.** The installer reads the folder to install into *before* it unpacks the plugin's own files, so a setting for another folder has to be there first.

1. **Choose the installation folder.** The default is `/media/hdd`, the usual place of the hard disk of a receiver. **A physical disk (hard disk, USB stick) must be mounted there.** The folder `/media/hdd` also exists as an empty folder when no disk is mounted, and the installer cannot tell the difference: the Ubuntu would then be installed into the receiver's flash memory and fill it. Check before you install:

   ```
   mount | grep /media/hdd
   ```

   It must print a line with your disk (for example `/dev/sda1 on /media/hdd`). If the folder does not exist at all, the installation stops with a message and changes nothing. The Ubuntu is created in the folder `ubuntu` inside it: `/media/hdd/ubuntu`.
2. **Create the setting file** `/etc/enigma2/ubuntucockpit.cfg` with the path as its only line, **if you use another folder than `/media/hdd`**:

   ```
   echo /media/usb > /etc/enigma2/ubuntucockpit.cfg
   ```

   Without this file the installer uses `/media/hdd` and writes it into the file, so that the rest of the installation and the scripts of the Ubuntu use the same folder. If you want another folder, create the file first: afterwards it is too late, the Ubuntu is already downloaded.
3. **Create the git folder** `<folder>/git`, for example:

   ```
   mkdir -p /media/hdd/git
   ```

   The Ubuntu connects it to `/root/git`, see [Your files and your git repositories](#your-files-and-your-git-repositories). If it does not exist, entering the Ubuntu prints a mount error and `/root/git` stays an empty folder.
4. **Optional: SSH keys.** If you want to use `git` over SSH, put your keys into the folder `<folder>/.ssh` now (`id_ed25519`, `id_ed25519.pub`, `known_hosts`, or the same with your key type). They are copied into the Ubuntu during the installation. See [SSH keys](#ssh-keys).

## Installation

Install the package `enigma2-plugin-systemplugins-ubuntucockpit` with your package manager, for example:

```
opkg update
opkg install enigma2-plugin-systemplugins-ubuntucockpit
```

The installation does a lot, and it takes several minutes:

1. It downloads the Ubuntu 25.10 base system for `armhf` and unpacks it into `<folder>/ubuntu`.
2. It installs into the Ubuntu: Python 3, the virtual environment tool, `pip`, `git`, `vim`, `gettext` and `binutils`.
3. It creates a Python virtual environment in the Ubuntu and installs `pylint` and `flake8` in it.
4. It prepares `git` so that it runs on the receiver's kernel, see [How it works](How-It-Works#why-git-needs-a-stub).
5. It copies your SSH keys, if there are any.
6. It creates the command `ubuntu`.

At the end you see the UbuntuCockpit banner and `Plugin installed successfully.` There is nothing to restart: the command is ready. The plugin has no screen in Enigma2, it only provides the command.

## Using the Ubuntu

Connect to the receiver with telnet or ssh and enter:

```
ubuntu
```

You are now inside the Ubuntu. The prompt starts with `(chroot)` so that you always know where you are. The Python virtual environment is already active, and you start in `/root/git/dev` if you have that folder, otherwise in the home folder `/root`.

```
(chroot) root@dm900:/root/git/dev# python --version
(chroot) root@dm900:/root/git/dev# pylint --version
(chroot) root@dm900:/root/git/dev# git log --oneline -5
```

To leave, enter:

```
exit
```

Entering connects the system folders and your git folder, leaving disconnects them again. You do not need to do anything else. If Enigma2 runs a recording while you work, it is not affected: the Ubuntu is just a set of processes on the same system, so be careful with anything heavy while you record or play.

Some things to know:

- **There is no systemd and no service starts.** Installing a package that normally starts a service (a web server, for example) installs it but does not start it. Start what you need yourself.
- **You are root**, as on the receiver. Everything you do in the Ubuntu is done with the rights of root, and in your git folder and on the disk it changes the real files.
- **The network is the receiver's.** The Ubuntu uses the receiver's network and, from the receiver, its DNS setting.

## Your files and your git repositories

Two kinds of files live in the Ubuntu:

| Where in the Ubuntu | Where on the receiver | What |
|---|---|---|
| `/root/git` | `<folder>/git` (for example `/media/hdd/git`) | **Your git repositories.** The same files on both sides: a change made in the Ubuntu is there on the receiver, and the other way round. This folder is *not* part of the Ubuntu |
| everything else, including `/root` and `/root/venv` | `<folder>/ubuntu/...` (for example `/media/hdd/ubuntu/root`) | The Ubuntu itself, your home folder and your Python environment |

This is meant for development: keep the repositories in `<folder>/git`, edit them on the receiver or from another computer that can reach the disk (for example over a network share of the disk), and run `git`, `pylint` and your scripts inside the Ubuntu.

On entering, `/root/git/tools` is added to the command search path. If you put your own helper scripts into the folder `tools` of your git folder, they are available as commands in the Ubuntu.

## SSH keys

The installation copies the folder `<folder>/.ssh` into the Ubuntu's home folder (`/root/.ssh`) and sets the rights that SSH requires: `700` for the folder, `600` for the private keys, `644` for the public keys and `known_hosts`.

If you add or change keys later, copy them again. Run this on the receiver, not inside the Ubuntu (it reads the setting file, which only the receiver has):

```
/media/hdd/ubuntu/root/copy_ssh_chroot
```

This copies `<folder>/.ssh` to `<folder>/ubuntu/root/.ssh` and sets the rights. If you copy keys into the Ubuntu by hand, set the rights from inside the Ubuntu, in the home folder:

```
cd /root
./set_ssh_rights_chroot
```

SSH refuses keys whose rights are too open, with the message `Permissions ... are too open`.

## Installing more software

Inside the Ubuntu you use the Ubuntu package manager:

```
apt update
apt install <package>
```

For Python packages use `pip`, which installs into the virtual environment (`/root/venv`):

```
pip install <package>
```

Everything you install is stored in `<folder>/ubuntu`, so it needs disk space, and it stays after you leave. To free space, use `apt clean` and `pip cache purge`.

## Updating the plugin

An update of the plugin does **not** touch an existing Ubuntu: it keeps what you installed. The helper scripts that the `ubuntu` command uses were copied into the Ubuntu once, at the first installation, and an update leaves those copies as they are.

If an update brings new scripts and you want them, copy them over, from the receiver (not from inside the Ubuntu):

```
cp /usr/lib/enigma2/python/Plugins/SystemPlugins/UbuntuCockpit/root/*_chroot /media/hdd/ubuntu/root/
chmod +x /media/hdd/ubuntu/root/*_chroot
```

Use your own folder instead of `/media/hdd`.

## Removing and reinstalling

**Removing the plugin keeps the Ubuntu.** When you remove the package, it disconnects everything that is connected to the Ubuntu folder and removes the plugin, but it leaves `<folder>/ubuntu` as it is, with everything you installed and made. The command `ubuntu` keeps working, because it points into that folder.

**Installing the plugin again does not install the Ubuntu again.** If the folder is there, the installation only recreates the command `ubuntu`. This also means that an interrupted first installation, which leaves a half-installed Ubuntu, is not repaired by installing again: remove the folder as described below and install again.

**To get rid of the Ubuntu, or to install it from scratch**, delete the folder yourself. Read this first:

> **Warning.** Before you delete `<folder>/ubuntu`, make sure that **nothing is connected to it**. Your git folder is connected into the Ubuntu while it is in use, and deleting the Ubuntu folder while it is connected deletes the contents of your git folder as well.
>
> 1. Leave every Ubuntu session (`exit`).
> 2. Check that nothing is left: `mount | grep ubuntu` must print nothing. If it prints lines, disconnect them with `/media/hdd/ubuntu/root/umount_chroot` and check again.
> 3. Only then delete the folder: `rm -rf /media/hdd/ubuntu`.

Then install the plugin again (remove it first if it is installed, or reinstall it) and the Ubuntu is downloaded and set up again.

## The setting

There is one setting, the installation folder, in the file `/etc/enigma2/ubuntucockpit.cfg`: a single line with the path, for example

```
/media/hdd
```

The Ubuntu lives in the folder `ubuntu` inside it, your git folder is the folder `git` inside it, and the SSH keys that are copied in come from `.ssh` inside it. If the file is missing, the scripts use `/media/hdd` and print `Config file not found, using: /media/hdd/ubuntu`; the installation writes the file itself the first time.

There is no setup screen in Enigma2. If you change the path later, move the folders yourself (after leaving all sessions and checking that nothing is connected) and change the line.
