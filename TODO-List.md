As much as I would love to have this be fully complete, there are some design choices that need to be ironed out

- Actually utilize the `aptsources.sourceslist` component of `python-apt`
    * This would depreciate `AbstractKeyword.write_to_sources`
- Use `python-gpg` to read from `gpg` link, download and install to the system
    * This would depreciate the following code:
    ```python

    gpg_url = self.link_dictionary["GPG_LINK"].link

    gpg_dest = pathlib.Path("/tmp/gpgkey")
    content = requests.get(gpg_url).content

    with open(gpg_dest, "wb") as fp:
        fp.write(content)

    self.executor.run(
        f'sudo apt-key add {gpg_dest.resolve()}',
        self.executor.whoami)
    ```
    * Into a solitary function, rather than being in the `add` function alone of any child classes of `AbstractKeyword`
- Introduce `PackageManager` super class to further abstract `apt`
    * Would allow for more systems to be supported
    * All derived classes would have to have the same function names as defined in `PackageManager`
    * Example snippet here:
    ```python
    class PackageManager:
        def __init__(self, path: str):
            if not(isinstance(path, str)):
                raise ValueError

            self.path = path

        def install(self, package: str):
            raise NotImplementedError

        def update_cache(self):
            raise NotImplementedError

        def list_installed(self):
            raise NotImplementedError

    class Pacman(PackageManager):
        def __init__(self, path: str):
            super().__init__(path)

            self.installed = self.list_installed()

        def list_installed(self):
            """
            Search the output of pacman to see which
            packages have been installed
            """

            contents = file_matcher(
                command_runner(f'{self.path} -Qe'),
                [re.compile("(?P<pkg>[a-zA-Z\-\_0-9]+)\s*(?P<version>.*)")],
                find_all=True
            )
            container = {}
            for element in contents:
                pkg, version = element
                container[pkg] = version
            return container

        def is_installed(self, package: str, use_old_cache=True):
            """
            Check cache to see if the package has been successfully
            installed.
            use_old_cache: use cache when class is first initialized
                           if set to False, it will rebuild the cache
            """

            if not(isinstance(package, str)):
                raise ValueError
            try:
                if not(use_old_cache):
                    self.installed = self.list_installed()
                self.installed[package]
            except KeyError:
                return False

            return True

    if not((pacman := shutil.which("pacman"))):
        raise EnvironmentError

    __PackageManager = Pacman(pacman)
    ```
    * More than likely, this will be continued after the deployment of `Tuffix` and can be tracked on [my repo](https://github.com/JaredDyreson/thin-mint)
    * That project is in the process of converting from `bash` to `python`
- Added more deps to vscode, GeneralKeyword, BaseKeyword
- Added BazelKeyword
- This was in part to this branch missing things from [the tuffix repo](https://github.com/mshafae/tuffix)
- These changes are in the `devbranch`