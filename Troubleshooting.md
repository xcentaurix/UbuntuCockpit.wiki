# Troubleshooting

## Which messages to look for

The scripts print short messages. These are the ones that tell you where you are:

| Message | Meaning |
|---|---|
| `Config file not found, using: /media/hdd/ubuntu` | `/etc/enigma2/ubuntucockpit.cfg` does not exist, the scripts use `/media/hdd` |
| `ERROR: The installation folder '...' does not exist. Is the disk mounted?` | The installation stopped before it did anything. Mount the disk, or put the folder of a mounted disk into the setting file, and install again |
| `ERROR: Download failed: ...` / `Cannot unpack ...` / `The Ubuntu base looks incomplete ...` | The installation stopped and removed the `ubuntu` folder it had created. See [The download fails](#the-download-fails) |
| `Using CHROOT_DIR: <folder>/ubuntu` | The installation (`postinst`) found its folder |
| `Ubuntu subsystem already exists in ..., skipping installation.` | There is an Ubuntu already, the package only recreated the command `ubuntu` |
| `Base dir ... for Ubuntu subsystem already exists.` | Same, from the part that downloads the base |
| `entering chroot` / `mounting...` / `umounting...` | `ubuntu` was run: connecting, and disconnecting when you leave |

## Common problems

| Problem | What to check |
|---|---|
| The installation stops at the download, or `tar` complains | See [The download fails](#the-download-fails) |
| `ubuntu: not found` | The link `/bin/ubuntu` is missing. Restart Enigma2 (the plugin recreates the command at startup) or create it: `ln -s /media/hdd/ubuntu/root/enter_chroot /bin/ubuntu` with your folder |
| `Config file not found, using: /media/hdd/ubuntu` when you enter | `/etc/enigma2/ubuntucockpit.cfg` is missing (the installation writes it, so it was deleted). Create it with your folder as its only line, see [the setting](User-Guide#the-setting) |
| The Ubuntu was installed in `/media/hdd/ubuntu`, but you wanted another folder | The setting file did not exist when you installed, so the default was used. Move the folder (leave all sessions and check `mount \| grep ubuntu` first) and change the setting file, or reinstall, see [Removing and reinstalling](User-Guide#removing-and-reinstalling) |
| A mount error when entering, and `/root/git` is empty | The folder `<folder>/git` does not exist. Create it and enter again |
| `chroot` says that it cannot run a command when you enter | The Ubuntu was not unpacked completely. Check that `<folder>/ubuntu/bin/bash` exists. If not, delete the folder (see the warning in the User Guide) and install again |
| An installation that ended with an error is "installed" and the Ubuntu is half there | The installation does not repair an existing Ubuntu. Remove the Ubuntu folder as described in the User Guide and install again |
| `apt update` or `apt install` cannot reach the servers | Check that the receiver itself has internet and DNS. The Ubuntu uses a copy of the receiver's `/etc/resolv.conf` made when you entered; enter again after fixing the receiver |
| `git` complains about random numbers, `getrandom`, or does not start | Use `git`, not `git_org`: only the wrapper sets up the replacement library. For other programs with the same problem: `LD_PRELOAD=/usr/lib/getrandom_stub.so <command>`, see [Why git needs a stub](How-It-Works#why-git-needs-a-stub) |
| `Permission denied (publickey)` from git or ssh | Your key is not in the Ubuntu, or does not fit the account. Copy the keys again, see [SSH keys](User-Guide#ssh-keys) |
| `Permissions ... are too open` for a key | Set the rights from inside the Ubuntu, in `/root`: `./set_ssh_rights_chroot` |
| The disk is full | `apt clean` and `pip cache purge` inside the Ubuntu, and remove what you do not need. The Ubuntu folder can grow to several GB |
| A new version of the plugin did not change how `ubuntu` behaves | The scripts of an existing Ubuntu are not updated by a plugin update, see [Updating the plugin](User-Guide#updating-the-plugin) |
| The disk with the Ubuntu is not mounted (not connected, or not mounted yet after a boot) | The command `ubuntu` points into the disk and finds nothing to run. Mount the disk and try again |
| A service you installed does not run | No service starts in the Ubuntu, by design, see [Why no services start](How-It-Works#why-no-services-start) |

## The download fails

The installation fetches the Ubuntu base from the release page of the UbuntuCockpit repository on GitHub. If it fails, it prints the address it used, removes the `ubuntu` folder it created and stops, so you can simply install again once the cause is gone (no internet, GitHub not reachable, the disk full).

**If you installed an older version of the package**, its download address pointed to a release tag that does not exist (`25.10`; the release is published under the tag `Ubuntu-25.10`), and it went on after the failure instead of stopping. It can have left an empty `ubuntu` folder, which makes every later installation skip the download, and in the worst case (an installation folder that did not exist) it unpacked the Ubuntu into the folder the installer was started in. After such an installation, delete the empty `<folder>/ubuntu` (check that nothing is connected to it first, see the User Guide) and look for stray folders such as `bin`, `etc` and `usr` in the folder where you ran the installer, before you install the current version.

The release is `Ubuntu-25.10`, the file is `ubuntu-base-25.10-base-armhf.tar.gz`, about 31 MB. The address of the file is:

```
https://github.com/xcentaurix/UbuntuCockpit/releases/download/Ubuntu-25.10/ubuntu-base-25.10-base-armhf.tar.gz
```

You can fetch and unpack it yourself, and then install the package. The installation then sees the folder and does not download again:

```
mkdir -p /media/hdd/ubuntu
cd /media/hdd/ubuntu
wget https://github.com/xcentaurix/UbuntuCockpit/releases/download/Ubuntu-25.10/ubuntu-base-25.10-base-armhf.tar.gz
tar -xzf ubuntu-base-25.10-base-armhf.tar.gz
rm ubuntu-base-25.10-base-armhf.tar.gz
```

Use your own folder instead of `/media/hdd`. Do this only when `/media/hdd/ubuntu` does not exist yet or is empty, and check afterwards that `/media/hdd/ubuntu/bin` exists.

## A connection that is left over

If a session ended in an unusual way (the connection dropped, the box was restarted in the middle of work), some connections may stay. They are harmless, but they matter before you delete anything. Check:

```
mount | grep ubuntu
```

If it prints lines, disconnect them from the receiver:

```
/media/hdd/ubuntu/root/umount_chroot
```

and check again. Only when the command prints nothing is it safe to delete the Ubuntu folder.

## Asking for help

When you report a problem, tell:

- the output of `cat /etc/enigma2/ubuntucockpit.cfg` and `ls /media/hdd/ubuntu` (with your folder);
- the output of `uname -a`;
- the messages from the installation or from `ubuntu`, from the beginning.
