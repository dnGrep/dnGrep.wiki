# Development status
We could use pull requests if anyone wants to tackle [issues](https://github.com/dnGrep/dnGrep/issues). Progress is slow right now for the project admins.

# Building

**Prerequisites:** [WiX Toolset](http://wixtoolset.org/) - For building installers. Allows Visual Studio to load/build the dnGREP.Setup project.

**dnGREP.WPF.sln** is the heart of the source code. Projects are currently written in Visual Studio 2013 (and future versions are supposedly backwards compatible). 

**Build output:** The Release-x86 and Release-x64 build configurations produce the installer files under the root-level Release directory.

# Notes for project members
A build is done continuously on AppVeyor for every push to Master on GitHub. See [our AppVeyor page](https://ci.appveyor.com/project/JVimes/dngrep) for the build status and history. Members with admin rights on GitHub can administer the build on AppVeyor. Right now it's configured through the UI, not using a .yml file. Just sign in using the GitHub OAuth option so you have access to the build. You can set it to [email you when you/others break the build](http://www.appveyor.com/docs/notifications#global-email-notifications).

## Releasing

Installers and source-code archives are automatically published from AppVeyor to GitHub for every push to the `DraftPrereleaseToGitHub` branch. We publish as draft, so that release notes can be filled in before it's made public. And as a prerelease so there's time to beta test before it's the official release.

To create a new release, do this:

1. Merge the desired commit from `Master` to `DraftPrereleaseToGitHub` and push to GitHub.
2. AppVeyor will build and, if successful, publish a draft prerelease to the [Releases section](https://github.com/dnGrep/dnGrep/releases) of the project page on GitHub. It will show up as something like `untagged-4db9a753890d4cb61981`.
3. Go there and edit the draft to fill in the release notes, following the format of previous releases.
4. Click "Publish release" to make the prerelease available to the public.
4. Beta test, and hopefully some users will beta test.
5. When it's ready for prime time, edit the release and un-tick the "This is a pre-release" check-box. It's now the latest official Release for users to download.