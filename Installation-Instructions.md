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

## Step 2: Install `tuffix` Program from .deb File

On your Ubuntu computer, use the web browser (Firefox) to navigate to this website: [tuffix.xyz](https://www.tuffix.xyz/)

Scroll to the bottom, click the blue **Download** button, and choose **Save**. (Open will not work.)

![Screenshot of tuffix.xyz with an arrow pointing to the Download button.](https://github.com/CSUF-Tuffix/Tuffix-2/raw/master/images/SaveDeb.png)

Use the file explorer to navigate to the **Downloads** folder. Double-click the file `Tuffix_1.0_2_x86_64.deb` that was just downloaded. This will open the Software Install app (this may take a moment). Click the green **Install** button, and wait for it to finish (this may take a moment).

## Step 3: Check That `tuffix` Was Installed

Start the **Terminal** app: press the Windows button or click the 3x3 grid of white dots in the bottom-left corner; type "terminal"; and press enter or click on the black Terminal icon.

In the terminal window, type the command

```
$ tuffix
```
(That notation means that you type in t, u, f, f, i, x, Enter. The `$` symbol denotes the beginning of the text that you type.)

## Step 4: `tuffix init`

## Step 5: `tuffix status`

## Step 6: Install Additional Keywords

## Step 7: Join Slack Channel

## Frequently Asked Questions (FAQ)

### Why do I need to do this?

### Can I install a virtual machine (VM) instead of natively?

### Can I use a different version of Ubuntu?

### Can I use a different Linux distribution?

