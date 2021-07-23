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

As a policy, Tuffix targets the current Ubuntu LTS version. As of this writing, the current Ubuntu LTS version is 20.04. Interim releases are supported (20.04.1, 20.04.2, etc.). We plan to eventually change our target to the next LTS release some after it is finished in 2022.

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

Use the file explorer to navigate to the **Downloads** folder. Double-click the file `Tuffix_1.0_3_x86_64.deb` that was just downloaded.

![Screenshot of the Ubuntu file manager in the Downloads folder.](https://github.com/CSUF-Tuffix/Tuffix-2/raw/master/images/Downloads.png)

This will open the Software Install app (this may take a moment). Click the green **Install** button, and wait for it to finish (this may take a moment).

![Screenshot of the Ubuntu software installer with an arrow pointing to the Install button.](https://github.com/CSUF-Tuffix/Tuffix-2/raw/master/images/SoftwareInstaller.png)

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

The `tuffix status` command prints out information about your Ubuntu and Tuffix setup. The most important piece of output is the green "Status succeeded" message at the bottom.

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

[https://github.com/CSUF-Tuffix/Tuffix-2/raw/master/images/TuffixInstalled.png](Screenshot showing the output of `tuffix installed`, which includes "base".)

You may need to add additional keywords at this point. `tuffix list` prints out a list of all available keywords. For example, if you are in CPSC 481 then your instructor may expect you to install the `C481` keyword.

## Step 8: Join Slack Channel

If you haven't already joined the Slack channel, now is a good time to do so.

It's a good idea to have this set up before you run into trouble, so that if you do, you'll have an easy time finding help.

Once you're in there, pay it forward! Help answer your fellow students' questions.

## Frequently Asked Questions (FAQ)

### Why do I need to do this?

### Can I install a virtual machine (VM) instead of natively?

### Can I use a different version of Ubuntu?

### Can I use a different Linux distribution?

