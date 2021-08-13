## Introduction

These instructions are intended for a student or instructor who wants to set up a Tuffix environment.

Tuffix is a command-line [software configuration management](https://en.wikipedia.org/wiki/Software_configuration_management) program. The `tuffix` program adds and removes  software packages that are used in CSUF computer science courses, and checks whether a computer is properly configured. A _Tuffix Environment_ is a computer that has Tuffix installed and passes the `tuffix status` check.

## Where to Get Help

Anyone using Tuffix (students, instructors, developers) should join the
[CSUF TUFFIX](https://csuf-tuffix.slack.com)
slack workspace at
[https://csuf-tuffix.slack.com](https://csuf-tuffix.slack.com).

Please use the appropriate channel within the workspace:

* `#general`: Troubleshooting installing and using Tuffix. This is
  usually the right place for students to ask questions. Open to
  anyone with a CSUF account.
  
* `#instructors`: Troubleshooting instructor's issues, such as setting
  up classes or assignments with Tuffix. This is only open to CSUF
  instructors. If you are a CSUF instructor, please ask a Slack
  workspace admin to invite you to the `#instructors` channel.

* `#developers`: Creating and maintaining the Tuffix system. This is
  only open to people who are actively contributing to the Tuffix
  project (mostly instructors). If you are interested in being a
  developer, please ask a Slack workspace admin, or current developer,
  to invite you to the `#developers` channel.

## Step 1: Ubuntu 20.04 LTS

As a policy, Tuffix targets the current Ubuntu LTS version. The current Ubuntu LTS version is 20.04. Interim releases are supported (20.04.1, 20.04.2, etc.). We plan to eventually change our target to Ubuntu 22.04 after 22.04 is released in 2022.

Before you can install Tuffix, you need to install Ubuntu 20.04 on a computer. This process is explained in the written [Ubuntu Installation Guide](https://help.ubuntu.com/lts/installation-guide/amd64/index.html), and many videos, [for example this one](https://youtu.be/vt5Lu_ltPkU).

Installing Ubuntu will erase all pre-existing operating systems (i.e. Windows), applications, and files, so you should install Ubuntu on a computer that is dedicated to this purpose. A good option is a hand-me-down laptop that no one is using; these are abundant. If you wish to purchase a laptop, [refurbished ThinkPad L-series, E-series, and T-series](https://www.lenovo.com/us/en/outletus/laptops/c/LAPTOPS?q=%3Aprice-asc%3AfacetSys-Brand%3AThink%3AfacetSys-OperatingSystem%3AWindows+10%3AfacetSys-OperatingSystem%3ALinux+Ubuntu-English&uq=&text=#) work well with Ubuntu. Another option is to [request a loaner laptop through the CSUF Dean of Students](https://apps.fullerton.edu/coviddevicerequest/Request.aspx). These loaner laptops are available free of charge for a semester at a time.

## Step 2: GitHub Username

You need to have a [GitHub](https://github.com/) account in order to complete Tuffix-based assignments. The installation process will ask for your GitHub username and email in a later step.

If you do not already have a GitHub account, create one now. You may want to use this account to share your work portfolio with potential employers, so we suggest that you use a professional username. Make note of your GitHub username and email.

## Step 3: Install `tuffix` Program from .deb File

On your Ubuntu computer, use the web browser (Firefox) to navigate to this website: [tuffix.xyz](https://www.tuffix.xyz/)

Scroll to the bottom, click the blue **Download** button, and choose **Save File**. (Open will not work.)

![Screenshot of tuffix.xyz with an arrow pointing to the Download button.](https://github.com/CSUF-Tuffix/Tuffix-2/raw/master/images/SaveDeb.png)

![Screenshot of the browser with an arrow to the Save File and OK buttons.](https://github.com/CSUF-Tuffix/Tuffix-2/raw/master/images/SaveFile.png)

Use the file explorer to navigate to the **Downloads** folder.

![Screenshot of the Ubuntu file manager in the home folder.](https://github.com/CSUF-Tuffix/Tuffix-2/raw/master/images/Downloads.png)

Double-click the file  `Tuffix_1.0_4_x86_64.deb` that was just downloaded.

If you are asked to authenticate, enter your Ubuntu user password (the one you set while installing Ubuntu).

![Screenshot of the Ubuntu file manager in the Downloads folder.](https://github.com/CSUF-Tuffix/Tuffix-2/raw/master/images/AuthenticationRequired.png)

The Software Install app will open (it may take a couple minutes). Click the green **Install** button.

Wait for the package to finish installing (it may take a few minutes).

![Screenshot of the Ubuntu software installer with an arrow pointing to the Install button.](https://github.com/CSUF-Tuffix/Tuffix-2/raw/master/images/InstallingDeb.png)

After the package has finished installing, the green Install button will change to a red Remove button. This indicates that the package is installed.

![Screenshot of the software installer after the tuffix package was succesfully installed.](https://github.com/CSUF-Tuffix/Tuffix-2/raw/master/images/Installed.png)

## Step 4: Check That `tuffix` Was Installed

Start the **Terminal** app: press the Windows button or click the 3x3 grid of white dots in the bottom-left corner;

![Screenshot of an arrow pointing to the Ubuntu start button.](https://github.com/CSUF-Tuffix/Tuffix-2/raw/master/images/StartButton.png)

type "terminal"; and press enter or click on the black Terminal icon.

![Screenshot showing the Terminal app being started on Ubuntu.](https://github.com/CSUF-Tuffix/Tuffix-2/raw/master/images/StartTerminal.png)

In the terminal window, type the command

```
$ tuffix
```
(That notation means that you type in t, u, f, f, i, x, Enter. The `$` symbol denotes the beginning of the text that you type.) You should see some usage information printed out in the terminal.

![Screenshot showing the tuffix usage information in the Terminal.](https://github.com/CSUF-Tuffix/Tuffix-2/raw/master/images/TuffixOutput.png)

## Step 5: `tuffix init`

The `tuffix init` command saves your tuffix and git configuration into files, so that they will work properly. You need to `tuffix init` so that the `tuffix` and `git` commands can work properly.

In the terminal, enter

```
$ sudo tuffix init
```

When prompted, fill in your Ubuntu password and the email associated with your GitHub account. (As a security measure, passwords do not appear when you type them.) If you make a typing error, you can type CTRL-C to cancel `tuffix init`, then run the command again. The
```
[INFO] Tuffix init succeeded
```
message indicates that this step worked.

![Screenshot showing the `tuffix init` command.](https://github.com/CSUF-Tuffix/Tuffix-2/raw/master/images/TuffixInit.png)

## Step 6: `tuffix status`

The `tuffix status` command prints out information about your Ubuntu and Tuffix setup. The most important piece of output is the green "Status succeeded" message at the bottom. You may need to click the **maximize** button in the top-right corner of the terminal window in order to see all of the output.

![Screenshot showing the output of the `tuffix status` command.](https://github.com/CSUF-Tuffix/Tuffix-2/raw/master/images/TuffixStatus.png) 

If `tuffix status` does not show a green "Status succeeded" message, then there is a problem with your setup that may interfere with class assignments. For example, you could be running an operating system other than Ubuntu 20.04. If `tuffix status` failed, solve the issue before proceeding. If you need help, visit the Slack channel.

You may be asked to demonstrate the green "Status succeeded" message as part of a class assignment.

## Step 7: Install Additional Keywords

Tuffix software is bundled into *keywords*. For instance, the `base` keyword contains the C++ programming tools that are used in CPSC 120, 121, and 131. You should certainly add `base`, and you may want to add additional keywords.

The pattern for a command that adds a keyword is
```
$ sudo tuffix add <keyword>
```
where `<keyword>` is replaced with the name of the package.

So to add `base`, enter the following command:
```
$ sudo tuffix add base
```

![Screenshot showing the command "sudo tuffix add base" about to be executed.](https://github.com/CSUF-Tuffix/Tuffix-2/raw/master/images/AddBase.png)

This step will produce a lot of output and take a few minutes.

![Screenshot showing that `sudo tuffix add base` has finished.](https://github.com/CSUF-Tuffix/Tuffix-2/raw/master/images/AddBaseFinished.png)

To confirm that `base` was added, run
```
$ tuffix installed
```

`tuffix installed` lists the names of all keywords that are added. If it prints out `base`, then `base` is added. 

![Screenshot showing the output of `tuffix installed`, which includes "base".](https://github.com/CSUF-Tuffix/Tuffix-2/raw/master/images/TuffixInstalled.png)

You may need to add additional keywords at this point. `tuffix list` prints out a list of all available keywords. For example, if you are in CPSC 481 then your instructor may expect you to install the `C481` keyword.

## Step 8: Join Slack Channel

If you haven't already joined the Slack channel, now is a good time to do so.

It's a good idea to set this up before you run into trouble, so that if you do, you'll have an easy time finding help.

Once you're in there, pay it forward! Help answer your fellow students' questions.

## Frequently Asked Questions (FAQ)

### Why do I need to do this?

Many CPSC courses involve programming. In order for learning to work, it needs to be possible for instructors, students, and peers to share code with each other and have the code work consistently for everyone. If this is not the case, then it becomes impossible for students to follow class instructions, and for instructors to provide assignments, help, feedback, and grades.

CSUF's introductory programming sequence uses the C++ programming language which is not a ["write once, run anywhere"](https://en.wikipedia.org/wiki/Write_once,_run_anywhere) language. That means that C++ code may behave very differently on disparate platforms such as Windows, Linux, and MacOS. In the past we tried letting everyone pick their own platform, but there were many unfortunate cases of students creating code that worked on their own computer, but did not work on the grader's computer, corresponding to a surprising "F" grade. Also, instructors strive to incorporate relevant elements such as multimedia into class assignments, but that involves installing third-party libraries, which some students find difficult.

To solve these problems, we use this "Tuffix" environment that works identically for everyone, and the `tuffix` tool that automates adding and removing libraries.

### Can I install a virtual machine (VM) instead of natively?

No. We need you to have a computer that works reliably for your studies. We want you to be empowered to express yourself through programming and computer science, and that depends on having a development environment at hand.

VMs are slower than native installs, especially on the kinds of computers available to most students, which creates unnecessary frustration (i.e. with less than 8 GB RAM). Features like USB drives and 3D graphics are difficult to get working on VMs. In the past, we supported VMs, but the vast majority of problems in the Slack channel related to technical problems with VMs (e.g. host OS video drivers), and there was inadequate interest in helping people solve these problems.

If you run a VM instead of a native install we will not be able to help you with troubleshooting.

### Can I use a different version of Ubuntu?

No. The `tuffix` program installs specific Ubuntu package names, and class assignments are designed to work with the specific software versions that ship with Ubuntu 20.04. Package names and software versions change between Ubuntu releases. So if you use a different version, you may find that the `tuffix` program, or class assignments, do not work properly.

If you run a different version of Ubuntu we will not be able to help you with troubleshooting.

### Can I use a different Linux distribution?

No. The `tuffix` program uses Ubuntu's `apt` tools to manage software, and is written to work with the specific package names used by Ubuntu. Class assignments are designed to work with the specific software versions that ship with Ubuntu.

If you run a Linux distribution aside from Ubuntu, we will not be able to help you with troubleshooting.

### Can I keep using an older version of Tuffix?

Tuffix-2 requires two things: 1) Ubuntu 20.04, and 2) native install.

Tuffix-1 2020 release used Ubuntu 20.04 and came as either a native install or a VM. If you have a 2020 release native install, you may follow these instructions to install the `tuffix` package. Or, you may choose to reinstall Ubuntu 20.04 to start fresh. A 2020 release VM will not work.

Tuffix-1 releases older than 2020 used older Ubuntu versions and will not work.

If you are unsure of which Ubuntu version you have, follow the tutorial [How to Check your Ubuntu Version](https://linuxize.com/post/how-to-check-your-ubuntu-version/).

