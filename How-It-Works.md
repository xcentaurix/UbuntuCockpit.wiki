# How UbuntuCockpit works

This page describes what the package puts where, what it does during the installation, and what happens when you enter and leave the Ubuntu. You do not need it to use the plugin, it is for the curious and for those who want to change something. For using it, see the [User Guide](User-Guide).

## Contents

1. [The idea](#the-idea)
2. [Where everything is](#where-everything-is)
3. [The installation, step by step](#the-installation-step-by-step)
4. [Entering and leaving](#entering-and-leaving)
5. [The mounts](#the-mounts)
6. [Why no services start](#why-no-services-start)
7. [Why git needs a stub](#why-git-needs-a-stub)
8. [The shell in the Ubuntu](#the-shell-in-the-ubuntu)
9. [The plugin itself](#the-plugin-itself)
10. [Removing](#removing)

---

## The idea

The Ubuntu is a **chroot**. The command `chroot <folder>` starts a program whose root folder `/` is `<folder>`: it sees the Ubuntu's files, not the receiver's, and so it runs Ubuntu's programs and libraries. It does not start a second kernel or a virtual machine: all programs, those of Enigma2 and those of the Ubuntu, run on the receiver's own Linux kernel and use its network and its disks.

An Ubuntu *base* system (a minimal set of files, no kernel, no boot) is enough for this. The package downloads the official one for `armhf` and sets it up so that it works on a receiver.

## Where everything is

On the receiver, with `<folder>` the line of `/etc/enigma2/ubuntucockpit.cfg`:

```
/etc/enigma2/ubuntucockpit.cfg          the one setting: the installation folder
/bin/ubuntu                             the command, a link to <folder>/ubuntu/root/enter_chroot
/usr/lib/enigma2/python/Plugins/SystemPlugins/UbuntuCockpit/
    cfg/ubuntucockpit.cfg                 the setting file that is copied to /etc/enigma2 if it is missing
    root/*_chroot                         the scripts, copied into the Ubuntu at the first installation
    lib/getrandom_stub.so                 the library for git, copied into the Ubuntu
    plugin.py                             makes sure that /bin/ubuntu exists
<folder>/ubuntu/                        the Ubuntu: its / folder
    root/                                 the home folder of root in the Ubuntu
        enter_chroot mount_chroot run_chroot umount_chroot copy_ssh_chroot set_ssh_rights_chroot
        venv/                             the Python virtual environment
        git/                              the connection point for <folder>/git (empty when not connected)
        .bash_profile  .ssh/              the shell setup and your SSH keys
<folder>/git/                           your repositories, outside the Ubuntu
```

### The scripts

| Script | What it does |
|---|---|
| `enter_chroot` | What the command `ubuntu` runs: connects the system folders, starts the shell, and disconnects again when the shell ends |
| `mount_chroot` | Connects the system folders and your git folder to the Ubuntu, and copies the receiver's `resolv.conf` into it |
| `run_chroot` | Starts the login shell in the Ubuntu: `chroot <folder>/ubuntu env HOME=/root /bin/bash --login` |
| `umount_chroot` | Disconnects what `mount_chroot` connected |
| `copy_ssh_chroot` | Copies `<folder>/.ssh` into the Ubuntu and sets the rights SSH needs |
| `set_ssh_rights_chroot` | Sets the SSH rights on the `.ssh` folder in the current folder (for use inside the Ubuntu, in `/root`) |

Every script that needs the installation folder reads it from `/etc/enigma2/ubuntucockpit.cfg` and falls back to `/media/hdd` with the message `Config file not found, using: ...` if the file is not there.

## The installation, step by step

The package has three scripts that run around the installation of its files.

**1. `preinst` (before the files are unpacked)**

- Reads the installation folder from `/etc/enigma2/ubuntucockpit.cfg`, or uses `/media/hdd` if the file does not exist yet. (The plugin's own files, including the shipped setting file, are not unpacked yet at this point, so the setting file has to be created by you *before* you install if you want another folder.)
- If the installation folder does not exist (for example because the disk is not mounted), the installation stops with a message. Nothing is created and nothing is unpacked anywhere.
- If `<folder>/ubuntu` already exists, it does nothing and prints that the folder already exists.
- Otherwise it writes the folder into the setting file if there is none, so that the `postinst` and the scripts of the Ubuntu use the same folder; creates `<folder>/ubuntu`; downloads the Ubuntu base 25.10 for `armhf` from the release page of the UbuntuCockpit repository on GitHub (a `.tar.gz` of about 31 MB, 102 MB unpacked); unpacks it there; deletes the download; and checks that `usr/bin/bash` is there.
- If the download or the unpacking fails, or the base is incomplete, it removes the `ubuntu` folder it created, so that the next installation starts again from the beginning, and stops the installation with a message.

**2. `postinst` (after the files are unpacked)**

1. Copies the shipped setting file to `/etc/enigma2/` if there is none, and reads the installation folder.
2. **If `<folder>/ubuntu/root/enter_chroot` already exists**, it only creates the command `/bin/ubuntu` and stops: an existing Ubuntu is never touched. Everything below is done only at the first installation.
3. Copies the scripts to `<folder>/ubuntu/root/` and `getrandom_stub.so` to `<folder>/ubuntu/usr/lib/`.
4. Prepares the Ubuntu so that package installation works without systemd, see [Why no services start](#why-no-services-start).
5. Connects the system folders (`mount_chroot`).
6. In the Ubuntu: `apt update`, then installs `python3`, `python3-venv`, `python3-pip`, `git`, `vim`, `gettext` and `binutils`; creates the virtual environment `/root/venv`; writes `/root/.bash_profile`; links `python` to `python3`.
7. In the virtual environment: `pip install pylint flake8`.
8. Moves `git` aside and installs the wrapper, see [Why git needs a stub](#why-git-needs-a-stub).
9. Copies your SSH keys (`copy_ssh_chroot`).
10. Creates the link `/bin/ubuntu`.

The script stops at the first error (`set -e`), and the system folders it connected stay connected in that case. See [Troubleshooting](Troubleshooting).

## Entering and leaving

`ubuntu` runs `enter_chroot`:

1. Changes into `<folder>/ubuntu/root`.
2. Runs `mount_chroot`.
3. Sets a trap: when the script ends, however it ends, `umount_chroot` runs.
4. Runs `run_chroot`, which replaces your shell by a login shell inside the Ubuntu.

When you type `exit`, the shell ends, the trap fires and everything is disconnected.

## The mounts

`mount_chroot` makes these connections (`mount --bind` shows a folder of the receiver at a second place):

| From | To | Why |
|---|---|---|
| `/dev` | `<folder>/ubuntu/dev` | Devices: terminals, `/dev/null`, `/dev/urandom` |
| `devpts` | `<folder>/ubuntu/dev/pts` | Pseudo terminals, for the shell and for programs that start shells |
| `/proc` | `<folder>/ubuntu/proc` | Process information, which many tools need |
| `/sys` | `<folder>/ubuntu/sys` | System information |
| `/run` | `<folder>/ubuntu/run` | Runtime files |
| `<folder>/git` | `<folder>/ubuntu/root/git` | Your repositories, as `/root/git` in the Ubuntu |

It also copies the receiver's `/etc/resolv.conf` into the Ubuntu, so that the Ubuntu resolves names the way the receiver does. `umount_chroot` removes them with `umount -f`, in this order: `dev/pts`, `dev`, `proc`, `sys`, `run`, your git folder.

Because `/root/git` is a bind of the receiver's folder, writing there changes the real files. That is the point, and it is also why you must **never delete the Ubuntu folder while it is connected**: deleting through a connection deletes the files behind it. See [Removing and reinstalling](User-Guide#removing-and-reinstalling).

## Why no services start

The Ubuntu has no init system, and many Ubuntu packages assume systemd. The installation prepares for that in three ways:

- The maintainer scripts (`postinst`, `prerm`, `postrm`, `preinst`) of the `systemd` package, and of `systemd-dev`, `systemd-timesyncd`, `systemd-resolved` and `systemd-networkd` where they exist, are replaced by scripts that do nothing and succeed. Otherwise installing or configuring them would fail in a chroot.
- `/usr/sbin/policy-rc.d` contains `exit 101`. Debian's package tools read this file before they start a service after an installation, and `101` means "do not". So installing a service installs the program and leaves it stopped.
- The rights of `/etc/passwd`, `/etc/group`, `/etc/shadow` and `/etc/gshadow` are set so that tools that lock them do not fail.

## Why git needs a stub

The receiver's kernel is old: a Dreambox DM900 runs Linux 3.14. The Ubuntu is new (25.10), and its libraries and programs ask the kernel for random numbers with the system call `getrandom`, which exists only since Linux 3.17. On the old kernel that call is missing. The plugin therefore gives `git` its own `getrandom`.

It is a tiny library, `getrandom_stub.so`, that provides `getrandom` itself and fills the buffer from `/dev/urandom`:

```c
ssize_t getrandom(void *buf, size_t buflen, unsigned int flags) {
    int fd = open("/dev/urandom", O_RDONLY);
    if (fd < 0) return -1;
    ssize_t result = read(fd, buf, buflen);
    close(fd);
    return result;
}
```

The installation renames the real `git` to `/bin/git_org` and puts a small script in its place at `/bin/git`. The script starts `git_org` with the library preloaded (`LD_PRELOAD=/usr/lib/getrandom_stub.so`) for all git commands, and without it for the bare command and for `configure`.

This is deliberately limited to `git`: preloading a library into every program is a bigger intervention than needed. If another program of the Ubuntu fails for the same reason, run it with the library preloaded by hand:

```
LD_PRELOAD=/usr/lib/getrandom_stub.so <command>
```

To rebuild the library, compile `lib/getrandom_stub.c` of the plugin for `armhf` as a shared library, for example inside the Ubuntu with `gcc -shared -fPIC -o getrandom_stub.so getrandom_stub.c` (install `gcc` first).

## The shell in the Ubuntu

The installation writes `/root/.bash_profile`, which the login shell reads:

- adds `/root/git/tools` to the command search path;
- sets the prompt to `(chroot) user@host:folder$`;
- activates the virtual environment `/root/venv`;
- changes into `/root/git/dev` if it exists, and into `/root` otherwise.

You can edit the file, it belongs to you. The package never overwrites it once the Ubuntu exists.

## The plugin itself

The Enigma2 part is almost nothing. `plugin.py` has no screens and no menu entry. When Enigma2 starts, it checks whether `/bin/ubuntu` exists, and if it does not, it copies `enter_chroot` from the plugin's folder to `/bin/ubuntu`, so that the command is there again. The copy then works like the link does: it reads the setting file and runs the scripts in `<folder>/ubuntu/root`.

## Removing

`postrm` runs when the package is removed:

- It disconnects everything that is connected below `<folder>/ubuntu`, deepest first.
- It deletes the plugin's folder.
- It does **not** delete `<folder>/ubuntu`, your git folder or the command `/bin/ubuntu`: the Ubuntu is yours, and the command still works because it points into the Ubuntu's own folder.

On an update (the package is installed over a previous version) it only deletes the compiled Python files of the plugin.
