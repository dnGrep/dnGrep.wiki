# Development status
We could use pull requests if anyone wants to tackle [issues](https://github.com/dnGrep/dnGrep/issues). :) Try to add unit tests as necessary.

Progress is slow right now for the project owners.

# Building

**Prerequisites:** [WiX Toolset](http://wixtoolset.org/) - For building installers. Allows Visual Studio to load/build the dnGREP.Setup project.

Just load and build dnGREP.WPF.sln. Projects are currently written in Visual Studio 2013 (and future versions are supposedly backwards compatible). The Release-x86 and Release-x64 build configurations produce the installer files under the root-level Release directory.

# The version number
The version number is set in the AssemblyVersion and AssemblyFileVersion attributes in AssemblyVersionCommon.cs. The installer grabs its version number from AssemblyVersion. The version number is officially set during the AppVeyor build (more below).

The version number follows the pattern **Major.Minor.Build.Revision**. The Major number is increased for very large and/or compatibility-breaking changes, Minor for normal releases, and Build is auto-incremented every build. We probably won't use Revision, but it's there if we need it. See [this article](http://blogs.msdn.com/b/jjameson/archive/2009/04/03/best-practices-for-net-assembly-versioning.aspx) for details on the version number scheme, although right now we're deviating a bit from that article and making AssemblyVersion and AssemblyFileVersion the same. Major and Minor have to be changed by hand in the AppVeyor build configuration.

# Notes for project members
A build is done continuously on AppVeyor for every push to Master on GitHub. See [our AppVeyor page](https://ci.appveyor.com/project/JVimes/dngrep) for the build status and history. Members with admin rights on GitHub can administer the build on AppVeyor. Right now it's configured through the UI, not using a .yml file. Just sign in using the GitHub OAuth option so you have access to the build. You can set it to [email you when you/others break the build](http://www.appveyor.com/docs/notifications#global-email-notifications).

## Releasing

Installers are automatically published from AppVeyor to GitHub for every push to the `DraftPrereleaseToGitHub` branch. We publish as draft so that release notes can be filled in before it's made public. And as prerelease so there's time to beta test before it's the official release.

To create a new release, do this:

1. If changing the version number, log into AppVeyor and update the "Build version format" field in the General section. Don't change the "Next build number", that's automatic.
1. Merge the desired commit from `Master` to `DraftPrereleaseToGitHub` and push to GitHub.
1. AppVeyor will build it and, if successful, publish a draft prerelease to the [Releases section](https://github.com/dnGrep/dnGrep/releases) of the project page on GitHub. It will show up as something like `untagged-4db9a753890d4cb61981`.
1. Go there and edit the draft to fill in the release notes, following the format of previous releases.
1. Click "Publish release" to make the prerelease available to the public.
1. Beta test, and hopefully some users will beta test.
1. When it's ready for prime time, edit the release and un-tick the "This is a pre-release" check-box and remove "(beta)" from the title. It's now the latest official Release for users to download.