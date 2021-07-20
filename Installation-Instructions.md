# Abstract

These instructions are intended for a student or instructor who wants to set up a Tuffix environment.

Tuffix is a command-line [software configuration management](https://en.wikipedia.org/wiki/Software_configuration_management) program. The `tuffix` program adds and removes  software packages that are used in CSUF computer science courses, and checks whether a computer is properly configured. A _Tuffix Environment_ is a computer that has Tuffix installed and passes the `tuffix status` check.

## Prerequisite: Ubuntu 20.04 LTS

As a policy, Tuffix targets the current Ubuntu LTS version. As of this writing, the current Ubuntu LTS version is 20.04. Interim releases are supported (20.04.1, 20.04.2, etc.). We plan to eventually change our target to the next LTS release some after it is finished in 2022.

Before you can install Tuffix, you need to install Ubuntu 20.04 on a computer. This process is explained in the written [Ubuntu Installation Guide](https://help.ubuntu.com/lts/installation-guide/amd64/index.html), and many videos, [for example this one](https://youtu.be/vt5Lu_ltPkU).

Installing Ubuntu will erase all pre-existing operating systems (i.e. Windows), applications, and files, so you should install Ubuntu on a computer that is dedicated to this purpose. A good option is a hand-me-down laptop that no one is using; these are abundant. If you wish to purchase a laptop, [refurbished ThinkPad L-series, E-series, and T-series](https://www.lenovo.com/us/en/outletus/laptops/c/LAPTOPS?q=%3Aprice-asc%3AfacetSys-Brand%3AThink%3AfacetSys-OperatingSystem%3AWindows+10%3AfacetSys-OperatingSystem%3ALinux+Ubuntu-English&uq=&text=#) work well with Ubuntu. Another option is to [request a loaner laptop through the CSUF Dean of Students](https://apps.fullerton.edu/coviddevicerequest/Request.aspx). These loaner laptops are available free of charge for a semester at a time.
