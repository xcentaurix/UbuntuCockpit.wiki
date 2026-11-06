# UbuntuCockpit

UbuntuCockpit gives your Open Enigma2 receiver a full **Ubuntu** next to the receiver's own system. It installs an Ubuntu base system into a folder on a disk, and you step into it with one command, `ubuntu`. Inside you have the Ubuntu package manager and everything it offers: a real `git`, `python3` with a virtual environment, `pylint` and `flake8`, `vim`, `gettext`, and any other of the many Ubuntu packages.

The Ubuntu is a **chroot**: it shares the receiver's kernel and its disks, it does not run a second system and it does not slow down Enigma2 while you do not use it.

```
# telnet or ssh to the receiver, then:
ubuntu
(chroot) root@dm900:/root/git/dev# git status
(chroot) root@dm900:/root/git/dev# exit
```

One popular use is a **development environment on the receiver itself**: your git repositories live on the receiver's disk, you edit, lint and commit them there, and you test the result on the same box.

## Pages

| Page | Content |
|---|---|
| [User Guide](User-Guide) | Requirements, what to prepare before installing, installation, using the Ubuntu, your files and your git repositories, SSH keys, installing more software, updating and removing |
| [How it works](How-It-Works) | What the package installs and in which order, the mounts, the scripts, why systemd and services are switched off, the `getrandom` stub that lets git run on the receiver's kernel |
| [Troubleshooting](Troubleshooting) | The download that fails, `ubuntu: not found`, mount errors, git errors, SSH keys, disk space, leftover mounts |

## At a glance

- **Ubuntu 25.10** for 32-bit ARM (`armhf`), installed once into `<your disk>/ubuntu`.
- **Persistent**: the Ubuntu survives removing the plugin, an Enigma2 restart and a reboot, and it is not installed again over itself.
- **One command in, one out**: `ubuntu` enters, `exit` leaves. The system folders (`/dev`, `/proc`, `/sys`, `/run`) are connected when you enter and disconnected when you leave.
- **Your git folder is shared**: the folder `git` on your disk is `/root/git` inside the Ubuntu. Files you change on one side are changed on the other, there is nothing to copy.
- **Ready for Python development**: Python 3 with a virtual environment that is active when you enter, `pip`, `pylint` and `flake8`.
- **Your SSH keys** are copied in at the installation, so `git` can talk to GitHub right away.
- **One setting**: the folder to install into, in `/etc/enigma2/ubuntucockpit.cfg`.

## Quick start

1. Make sure that your disk is mounted at `/media/hdd`, the default place of the Ubuntu. For another folder, create the file `/etc/enigma2/ubuntucockpit.cfg` with that path as its only line.
2. Create the folder `/media/hdd/git` (your repositories go there).
3. Install the package `enigma2-plugin-systemplugins-ubuntucockpit` and wait until it is done: it downloads and sets up a whole Ubuntu.
4. Enter with `ubuntu`.

The order matters: see [Before you install](User-Guide#before-you-install).
