# Development status
We could use pull requests if anyone wants to tackle [issues](https://github.com/dnGrep/dnGrep/issues). Progress is slow right now for the project admins.

# Notes for project members
A build is done continuously [on AppVeyor](https://ci.appveyor.com/project/JVimes/dngrep) for every push to Master. Members with admin rights on the GitHub project can administer the build on AppVeyor. Right now it's configured totally through the AppVeyor UI.

## Releasing

Official builds are automatically published from AppVeyor to the Releases section of the GitHub page, making use of a special tag. To create a new release, do this:

1. Force apply the `prerelease` tag to the commit (in Master) that you wish to release from, and push with the --tags option to GitHub. This tag tells AppVeyor to publish the installers to GitHub as a pre-release.
2. AppVeyor will build and, if it was successful, publish a prerelease build to the [Releases section](https://github.com/dnGrep/dnGrep/releases) of the project page on GitHub.
3. Go there and edit the prerelease to fill in the release notes, following the format of previous releases.
4. Beta test, and hopefully some users will beta test.
5. When it's ready for prime time, edit the release and un-tick the "This is a pre-release" check-box. It's now the latest official Release for users to download.