# Documentation

This section of the Wiki is dedicated to helping will contributors to the Tuffix project and is a surface level introduction to how this API works.
Tuffix was developed to be as modular as possible, to avoid duplication of code and to make it extensible to other projects.
Currently, this project only encompasses Debian derivatives, such as Ubuntu (primary support), Mint and Xubuntu.
More specifically, Tuffix is theoretically supports any distributions under the `Focal Fossa` codename.
In the future, Tuffix hopes to be more of a generalized solution for Linux setup scripts.
Tuffix can be used in part to other major distributions, such as Arch or Gentoo.

## Getting Started

To being, you first need to clone this repository and navigate to the directory containing it.
Then run:
```bash
sudo pip3 install .
```
and this will install all dependencies for Tuffix.
It is also a good time to note that testing can be done in conjunction with bash scripts to aide in the process.
For example, the following script will dump all output to log files:
```bash
#!/usr/bin/env bash

# example logger script
exec 1> >(tee "tuffix-stdout.log")
exec 2> >(tee "tuffix-stderr.log")

sudo python3 runner.py --test "AbstractKeyword"
```

## Nomenclature

### Keywords

These are treated as a macro of sorts, containing helper functions and a set of packages to install to the system.
They all derived from [AbstractKeyword base class](https://github.com/CSUF-Tuffix/Tuffix-2/blob/master/Tuffix/AbstractKeyword.py) and all must have at least an `add` and `remove` function.
They also contain packages that can be installed via a package manager.
Currently, Tuffix only supports `apt`, since it targets Debian derivatives.
However, more work can be done to create a generalized package manager class to help migrate to other distributions (highly experimental and is out of the scope of this project).
Other functions may be defined in a derived class and must be called explicitly.
These can be individually called and be used in other scripts other than the provided `driver` code.
Please see the section labeled `Keywords` for further documentation.

### Commands

Commands bridge the gap between the command line arguments and keywords.
Given that a keyword is a candidate for installation, a user can invoke a command onto a keyword.
For example, if the user wished to install the packages and everything associated with CS-240, you could use the following:

```bash
sudo python3 driver add CS240
```

And to remove this can be done using the following:

```bash
sudo python3 driver remove CS240
```

Since these commands have a predetermined "grammar", it is harder to implement these in stand alone scripts.
However, there is an outlined instance [found here](https://github.com/CSUF-Tuffix/Tuffix-2/blob/2731081fd13fad7331738181706a0db088560296/UnitTests/BaseEditorTest.py#L18), to help create a temporary state to test the installation of commands.
It would be recommended to use something similar to this when attempting to develop other scripts.

## Testing

Each component of Tuffix is put through a rigorous series of unit tests.
To aide in the testing of Tuffix, the `runner.py` script allows you as the developer to test certain components of the project.
For example, if you wish to send a pull request to fix an issue in [this function defined in Tuffix/Editors](https://github.com/CSUF-Tuffix/Tuffix-2/blob/2731081fd13fad7331738181706a0db088560296/Tuffix/Editors.py#L81), you are not forced to test the entire `Editors` set of tests.
The following command would achieve the desired result:

```bash
sudo python3 runner.py --sub-component UnitTests/Editors/test_atom_editor.py
```

### Options

#### Testing all components

```
sudo python3 runner.py --all
```

#### Testing one component

```
sudo python3 runner.py --test "AbstractKeyword"
```

This will run all tests inside the directory `UnitTests/AbstractKeyword`

#### Testing one unit test

```
sudo python3 runner.py --sub-component UnitTests/Driver/test_driver.py
```

This will only run the test located at `UnitTests/Driver/test_driver.py`

### Caution

As a forewarning, all new additions to Tuffix must undergo a test of some sort.
It is recommended that you create a separate branch from `master` and create your solution.
Once that's done, you can run the following command to create a patch:
```bash
git diff origin/master... > my_patch.patch
```
Untested code will not be considered for introduction to the `master` branch.
When initiating a pull request, please provide a patch file, as it will be applied to the `devbranch`.
Once one or more developers give the okay, your code will be integrated into the `master` branch.


## Custom Keywords

To allow for easier integration for staff and students, an experimental feature has been developed to allow for custom Keywords to be installed.
These keywords may be defined in a `json` file with the following format:

```json
{
    "name": "osc",
    "instructor": "William McCarthy",
    "packages": ["cowsay", "vim"]
}
```

Since these are experimental, the developers of Tuffix are not directly responsible for any errors that may occur during the installation.
If your custom keyword has been proven to work, a pull request may be made and can possibly be integrated into an incremental build.

## Approved Personnel

It is important to keep the `master` and `devbranch` branches in sync.
To do this, you can run the following commands:
```bash
git checkout devbranch
git rebase devbranch master
git checkout master
git push
```
This will bring both up to the same commit history and all references will be pushed.

To apply patches to the `devbranch`, please use the following command to do so:

```bash
git apply user_submitted_patch.patch
```

## Keywords

### Optional class attributes

These classes also have support for extensibility's which are the following:

#### link_dictionary: 

A dictionary that have LinkPacket objects as values with an associated name. 
If your function requires external dependencies on the web, it is highly recommended to use this structure. 
The links included here will also be supported in unit tests to ensure they are reachable.
If your keyword requires installing an external GPG key, please have the dictionary key conform to the following regular expression: `.*GPG.*`.
Here is an example of the following:

```python
self.link_dictionary = {
    "ATOM_GPG_URL": LinkPacket(
        link="https://packagecloud.io/AtomEditor/atom/gpgkey",
        is_git=False)
}
```

#### repo_payload

This attribute is a `str` representation of the Debian source listing, which can be read up on [here](https://manpages.ubuntu.com/manpages/xenial/man5/sources.list.5.html).
An example of such listing is in the following format:
```
deb http://us.archive.ubuntu.com/ubuntu trusty main restricted
```
Here we can add external sources that have not been included in the original `sources.list`


## Extraneous Information

Ubuntu loves to give you a pop-up every time Python throws an exception, which is super lovely and amazing.
If you don't like these alerts (like me), you can disable them via the following command:

```bash
sudo systemctl disable apport
```