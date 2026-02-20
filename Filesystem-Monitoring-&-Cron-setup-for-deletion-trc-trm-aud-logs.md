# Linux Administration.

* Linux Administration is the process of installing, configuring, managing, monitoring, and troubleshooting a Linux operating system — especially on servers.

* A Linux distribution is a collection of (usually open source) software on top of a Linux kernel. A distribution (or short, distro) can bundle server software, system management tools, documentation and many desktop applications in a central secure software repository.
* A distro aims to provide a common look and feel, secure and easy software management and often a specific operational purpose.

#   _Let’s take a look at some popular distributions_

## Red Hat:

Red Hat is a billion dollar commercial Linux company that puts a lot of effort in developing Linux. They have hundreds of Linux specialists and are known for their excellent support. They give their products (Red Hat Enterprise Linux and Fedora) away for free. While Red Hat Enterprise Linux (RHEL) is well tested before release and supported for up to seven years after release, Fedora is a distro with faster updates but without support.

## Ubuntu:

Canonical started sending out free compact discs with Ubuntu Linux in 2004 and quickly became popular for home users (many switching from Microsoft Windows). Canonical wants Ubuntu to be an easy to use graphical Linux desktop without need to ever see a command line. Of course they also want to make a profit by selling support for Ubuntu

## Debian:

There is no company behind Debian. Instead there are thousands of well organised developers that elect a Debian Project Leader every two years. Debian is seen as one of the most stable Linux distributions. It is also the basis of every release of Ubuntu. Debian comes in three versions: stable, testing and unstable. Every Debian release is named after a character in the movie Toy Story.

## Other:

Distributions like CentOS, Oracle Enterprise Linux and Scientific Linux are based on Red Hat Enterprise Linux and share many of the same principles, directories and system administration techniques. Linux Mint, Edubuntu and many other *buntu named
distributions are based on Ubuntu and thus share a lot with Debian. There are hundreds of other Linux distributions


# Which to choose ?

## Linux Distributions and Their Use Cases

| distribution name | reason(s) for using |
|-------------------|---------------------|
| Red Hat Enterprise (RHEL) | You need enterprise-level stability and an official support contract. |
| CentOS | You want RHEL features without paying for a support contract. |
| Fedora | You want the latest features and technologies for desktop/laptop use. |
| Linux Mint | You want a user-friendly graphical desktop for personal use (movies, music, games). |
| Debian | Very stable and reliable for servers, laptops, and production systems. |
| Ubuntu | Popular, beginner-friendly, based on Debian, widely used in cloud and servers. |
| Kali | You want a penetration testing and security-focused distribution. |
| Others (Arch, Gentoo, openSUSE, etc.) | Preferred by advanced users who want customization and full control. |


# Working with directories

`pwd`:- Display your current directory.

`cd /etc`:- Change to the /etc directory.

`cd` (and the enter key) :- Now change to your home directory using only three key presses.

`cd /boot/grub` (use the tab key) :- Change to the /boot/grub directory using only eleven key presses.

 `cd ..` (with space between cd and ..) :- Go to the parent directory of the current directory.

`cd /` :- Go to the root directory.

 `ls` :- List the contents of the root directory.
 
`ls -l` :- List a long listing of the root directory.

 `ls /etc` :- Stay where you are, and list the contents of /etc.

 `ls /bin /sbin` :- Stay where you are, and list the contents of /bin and /sbin.

 `ls ~` :- Stay where you are, and list the contents of ~.

`ls -al ~` :- List all the files (including hidden files) in your home directory.

`ls -lh /boot` :- List the files in /boot in a human readable format.

`mkdir ~/testdir` :- Create a directory testdir in your home directory.

# Linux file tree

`root directory /`

* All Linux systems have a directory structure that starts at the root directory. The root directory is represented by a forward slash, like this: /. 
Everything that exists on your Linux system can be found below this root directory. Let's take a brief look at the contents of the root directory

`ls /`

<img width="1306" height="76" alt="image" src="https://github.com/user-attachments/assets/8c97c0f0-0559-4fe9-9164-6cb6c5451fb2" />

# Binary directories

* Binaries are files that contain compiled source code (or machine code). Binaries can be executed on the computer. Sometimes binaries are called executables.

## `ls /bin`

* The /bin directory contains binaries for use by all users. According to the FHS the /bin directory should contain /bin/cat and /bin/date (among others).

<img width="498" height="386" alt="image" src="https://github.com/user-attachments/assets/f128098b-969f-446b-9843-d859e6676789" />


## `ls /lib`

* Binaries found in /bin and /sbin often use shared libraries located in /lib. Below is a screenshot of the partial contents of /lib.

<img width="1277" height="168" alt="image" src="https://github.com/user-attachments/assets/7ac72a28-87fb-4006-a321-59cae57f447c" />

## `ls /opt`

* The purpose of /opt is to store optional software. In many cases this is software from outside the distribution repository. You may find an empty /opt directory on many systems. A large package can install all its files in /bin, /lib, /etc subdirectories within /opt/ $packagename/. If for example the package is called wp, then it installs in /opt/wp, putting binaries in /opt/wp/bin and manpages in /opt/wp/man

<img width="567" height="46" alt="image" src="https://github.com/user-attachments/assets/c03f9811-7854-4748-afe7-100dae078d60" />


# Configuration directories

## `ls /boot`

* The /boot directory contains all files needed to boot the computer. These files don't change very often. On Linux systems you typically find the /boot/grub directory here. /boot/grub contains /boot/grub/grub.cfg (older systems may still have /boot/grub/grub.conf) which defines the boot menu that is displayed before the kernel starts.

<img width="1213" height="192" alt="image" src="https://github.com/user-attachments/assets/2f116893-3b73-4e4b-8b75-a225d6ffbf26" />

## `ls /etc/*.conf`

* All of the machine-specific configuration files should be located in /etc. Historically /etc stood for etcetera, today people often use the Editable Text Configuration backronym.
Many times the name of a configuration files is the same as the application, daemon, or protocol with .conf added as the extension


<img width="1254" height="284" alt="image" src="https://github.com/user-attachments/assets/1bcf681c-d3d9-4055-a518-4db93849cfa2" />

## `ls /etc/init.d/`
* A lot of Unix/Linux distributions have an /etc/init.d directory that contains scripts to start and stop daemons. This directory could disappear as Linux migrates to systems that replace the old init way of starting all daemons.

<img width="1072" height="46" alt="image" src="https://github.com/user-attachments/assets/cbeb118b-4541-41d1-9034-b40a732dc578" />


## `ls /etc/X11/`
* The graphical display (aka X Window System or just X) is driven by software from the X.org foundation. The configuration file for your graphical display is /etc/X11/xorg.conf.

<img width="777" height="45" alt="image" src="https://github.com/user-attachments/assets/e563a1d0-af2c-43af-8028-8c5d025216c7" />

## `ls /etc/sysconfig/`
* This directory, which is not mentioned in the FHS, contains a lot of Red Hat Enterprise Linux configuration files.

<img width="1277" height="424" alt="image" src="https://github.com/user-attachments/assets/92653a2b-3df5-4721-b52c-c221831cfa86" />


# In memory directories

## `ls  /dev`

* Device files in /dev appear to be ordinary files, but are not actually located on the hard disk.
The /dev directory is populated with files as the kernel is recognising hardware.

<img width="1285" height="289" alt="image" src="https://github.com/user-attachments/assets/2b510a71-95aa-41f4-87b9-c37162838b77" />

# common physical devices

* Common hardware such as hard disk devices are represented by device files in /dev. Below a screenshot of SATA device files on a laptop and then IDE attached drives on a desktop.
(The detailed meaning of these devices will be discussed later.)

## `ls /dev/sd*`

<img width="523" height="42" alt="image" src="https://github.com/user-attachments/assets/fc37acb0-27ab-4a72-ba42-19b9c89b2e4b" />

# variable data

* Files that are unpredictable in size, such as log, cache and spool files, should be located in /var.

## `ls /var/log`

The /var/log directory serves as a central point to contain all log files.

<img width="1313" height="245" alt="image" src="https://github.com/user-attachments/assets/c4c65fa8-d882-435d-947b-6e6c3cbc1ed4" />

#  /var/log/messages

A typical first file to check when troubleshooting on Red Hat (and derivatives) is the /var/ log/messages file.
By default this file will contain information on what just happened to the system.
The file is called /var/log/syslog on Debian and Ubuntu

## `tail /var/log/messages` 

<img width="1305" height="225" alt="image" src="https://github.com/user-attachments/assets/92f332da-4733-4e36-850d-71ade777ea5f" />

## `whoami`
* The whoami command tells you your username.

<img width="515" height="49" alt="image" src="https://github.com/user-attachments/assets/09e8a51e-4e39-46c2-88c7-5d31882faa30" />


## `who`
* The who command will give you information about who is logged on the system.

<img width="730" height="96" alt="image" src="https://github.com/user-attachments/assets/8957b671-162b-4857-81ea-1a3b22f2369f" />


## `w`
* The w command shows you who is logged on and what they are doing.

<img width="1303" height="136" alt="image" src="https://github.com/user-attachments/assets/d41c9249-2b9f-4210-af4c-5c2a53a5161e" />

## `id`
* The id command will give you your user id, primary group id, and a list of the groups that you belong to.

<img width="1235" height="66" alt="image" src="https://github.com/user-attachments/assets/d1ccb418-be63-4db2-9370-a835629c8c7a" />

## `sudo su -`
* On some Linux systems like Ubuntu and Xubuntu, the root user does not have a password set. This means that it is not possible to login as root (extra security). To perform tasks as root, the first user is given all sudo rights via the /etc/sudoers. In fact all users that are members of the admin group can use sudo to run all commands as root.

## `useradd`
* You can add users with the useradd command. The example below shows how to add a user named yanina (last parameter) and at the same time forcing the creation of the home directory (-m), setting the name of the home directory (-d), and setting a description (-c).

## `useradd -m -d /home/user -c ''Dhiraj'' Dhiraj`
<img width="806" height="26" alt="image" src="https://github.com/user-attachments/assets/4670ef58-f959-4c99-80d2-d473cc83b127" />

## `tail -1 /etc/passwd`

<img width="766" height="44" alt="image" src="https://github.com/user-attachments/assets/436954c7-4445-43d7-8c8a-17dc983909af" />


#  File Type (First Character in `ls -l`)

## Linux File Types (First Character in `ls -l`)
| first character | file type        |
|-----------------|------------------|
| -               | normal file      |
| d               | directory        |
| l               | symbolic link    |
| p               | named pipe       |
| b               | block device     |
| c               | character device |
| s               | socket           |

# Permission Meaning (File vs Directory)
## Linux Permission Meaning

| permission | on a file                    | on a directory              |
|------------|------------------------------|-----------------------------|
| r (read)   | read file contents (cat)     | list directory contents (ls)|
| w (write)  | change file contents (vi)    | create/delete files (touch) |
| x (execute)| execute the file             | enter the directory (cd)    |

# Permission Structure Positions (Example: `-rwxr-xr--`)
## Linux Permission Structure (Example: -rwxr-xr--)

| position | characters | function                           |
|----------|------------|------------------------------------|
| 1        | -          | this is a regular file             |
| 2-4      | rwx        | permissions for the user (owner)   |
| 5-7      | r-x        | permissions for the group          |
| 8-10     | r--        | permissions for others             |










