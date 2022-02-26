# Development status
Right now, development is driven primarily by pull requests from the community. If altering core behavior, try to add unit tests.

# How to build dnGrep on your machine

You'll need the [WiX Toolset](http://wixtoolset.org/) if you want to build installers (and not get an error loading the `dnGREP.Setup` project). Other than that, dnGREP.WPF.sln should build and debug fine in Visual Studio. Installer files are currently built to a "Release" folder directly under the solution folder (which is weird).

# The version number

Set the version number in the `AssemblyVersion` and `AssemblyFileVersion` attributes in `AssemblyVersionCommon.cs`. However, during the official build, the version number in source code is overridden by a value from the build config (room for improvement). However, keep it up to date anyway (clues whoever is doing the build to update the value there, if needed).

Follow the pattern **Major.Minor.Build.Revision**, where Major is increased for very large or compatibility-breaking changes, Minor for normal releases. Build is auto-incremented for you. We probably won't use Revision, but it's there.

# The continuous build (in AppVeyor)

A build is done in AppVeyor for every push to GitHub. See [our AppVeyor page](https://ci.appveyor.com/project/JVimes/dngrep) for the build status and history.

Members with admin rights on GitHub can administer the AppVeyor build. Right now the AppVeyor build is configured through the appveyor.yml file in the root of the dnGrep repo. There are other settings in the AppVeyor UI: just sign into AppVeyor using the GitHub auth option. You can set it to [email you when you/others break the build](http://www.appveyor.com/docs/notifications#global-email-notifications). In the deployment configuration (where AppVeyor publishes installers back to GitHub's releases page), don't use your own personal access token, for security reasons. Right now, an artificial GitHub account (dnGrepBuild) is providing the token.

## Check Translation Status

Check the [Weblate Repository status](https://hosted.weblate.org/projects/dngrep/dngrep-application/#repository). If needed, merge changes from Weblate:

1. Weblate periodically pushes changes to the 'weblate-translate' branch, but you can click the Push button on the Repository status panel.
1. Create a new Pull Request from the weblate-translate branch, and merge the changes into Master. **DO NOT delete** the weblate-translate branch. Weblate will resync from master.
1. Check if a new language resource has been created in Weblate. If an unreleased translation resource is sufficiently complete, add it to the release, following these [procedures](https://github.com/dnGrep/dnGrep/blob/master/dnGREP.Localization/AddingTranslations.md).

## Publishing new releases

Every push to the `DraftPrereleaseToGitHub` branch kicks off a build (in AppVeyor) that shows up in the Releases section in GitHub. It's published "as draft" so that release notes can be added before it's public. And as "prerelease" so there's time to beta test before it's the official release. Generally, merge Master into DraftPrereleaseToGitHub. 

To create a new release, do this:

1. If changing the major or minor version number (check source code to see if someone incremented them), update the "version" field in the appveyor.yml file, commit the appveyor.yml change to Master and push to GitHub. Don't change the "Next build number" in the AppVeyor UI, that's automatic.
1. Merge the desired commit from `Master` to `DraftPrereleaseToGitHub` and push to GitHub. GitHub will ask if you want to create a pull request for DraftPrereleaseToGitHub - just ignore it.
1. AppVeyor will build it and, if successful, publish a draft release to the [Releases section](https://github.com/dnGrep/dnGrep/releases) of the project page on GitHub. 
1. Go there and edit the draft to fill in the release notes, following the format of previous releases.
1. Edit the downloads tag at the top of the release note.  Replace the $(APPVEYOR_REPO_TAG_NAME) token with the new release version number.
1. Delete the artifacts (msi) attached to the draft release, they will be replaced by signed artifacts from SignPath.
1. SignPath will get notified the build is complete, and generate signing requests for approval.
1. Log on to SignPath, and approve each of the signing requests. For each artifact:
   * Download the signed artifact from SignPath and upload to the draft release on GitHub.
   * Add the name of the artifact to the draft release in the Checksum section.
   * Copy the signed artifact hash code from the SignPath page, and add it to the draft release page.
1. Install and test the new version.
1. Currently we are generally not publishing prereleases, so the "This is a pre-release" is unchecked, and there is no "(beta)" in the title.
1. Click "Publish release" to make the release available to the public.

If the build doesn't happen, try kicking it off manually in AppVeyor:

![](http://i.imgur.com/LMT9X5b.png)

If you see this error:

![](http://i.imgur.com/gmLrJXA.png)

...then revoke AppVeyor's access [here](https://github.com/settings/applications) and add it back again [here](https://ci.appveyor.com/account).