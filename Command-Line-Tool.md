If you want a command line version installed on your machine then you can use [Chocolatey](http://chocolatey.org) to install GitVersion

Available on [Chocolatey](http://chocolatey.org) under [GitVersion.Portable](http://chocolatey.org/packages/GitVersion.Portable)

    choco install GitVersion.Portable

## Usage
    GitVersion [path] [/l logFilePath]

    path                   The directory containing .git. If not defined current directory is used.
    /url                   Url to remote git repository.
    /b                     Name of the branch to use on the remote repository, must be used in combination with /url.
    /u                     Username in case authentication is required.
    /p                     Password in case authentication is required.
    /output                Determines the output to the console. Can be either 'json' or 'buildserver', will default to 'json'.
    /l                     Path to logfile.
    /exec                  Executes target executable making GitVersion variables available as environmental variables
    /execargs              Arguments for the executable specified by /exec
    /proj                  Build a msbuild file, GitVersion variables will be passed as msbuild properties
    /projargs              Additional arguments to pass to msbuild
    /updateassemblyinfo    Update AssemblyInfo.cs files. Can be either 'true' or 'false'.
    /assemblyVersionFormat Used in conjunction with /updateassemblyinfo in order to specify the name of a GitVersion variable that you want to use to set the AssembyVersion. If this is not specified, the assemblyversion is set to Major.Minor

## Examples
### Directly on Build Server
If you would only like to use GitVersion on your build server, then simply put it as your first built step and it will make a heap of [variables](https://github.com/Particular/GitVersion/wiki/Variables) for you to use. GitVersion will set the build number in TeamCity automatically (when the /output buildserver switch is used).

In [TeamCity](https://www.jetbrains.com/teamcity/) you can create a build step as follows:

* **Runner type:** Command Line
* **Run:** Executable with parameters
* **Command executable:**  `GitVersion.exe`
* **Command parameters:** `/output buildserver /updateassemblyinfo true`

Then in your build parameters simply [add a placeholder](https://github.com/Particular/GitVersion/wiki/Variables#recommended-teamcity-setup) of the GitVersion variables you would like to use.

GitVersion writes system parameters into TeamCity, so they will automatically be passed to your build scripts to use.

**NOTE:** You also have the option of using a [TeamCity Meta Runner for GitVersion](https://github.com/JetBrains/meta-runner-power-pack/tree/master/gitversion).

### Consume GitVersion from build scripts
The default behaviour of GitVersion is to output a JSON representation of all the available variables. Here is an example from the GitVersion repo

```json
{
  "Major":1,
  "Minor":0,
  "Patch":0,
  "PreReleaseTag":"beta.1",
  "PreReleaseTagWithDash":"-beta.1",
  "BuildMetaData":431,
  "FullBuildMetaData":"431.Branch.release-1.0.0.Sha.c1b1f80cd5e3e8182aa208163e40b4df66461226",
  "MajorMinorPatch":"1.0.0",
  "SemVer":"1.0.0-beta.1",
  "LegacySemVer":"1.0.0-beta1",
  "LegacySemVerPadded":"1.0.0-beta0001",
  "AssemblySemVer":"1.0.0.0",
  "FullSemVer":"1.0.0-beta.1+431",
  "InformationalVersion":"1.0.0-beta.1+431.Branch.release-1.0.0.Sha.c1b1f80cd5e3e8182aa208163e40b4df66461226",
  "ClassicVersion":"1.0.0.431",
  "ClassicVersionWithTag":"1.0.0.431-beta.1",
  "BranchName":"release-1.0.0",
  "Sha":"c1b1f80cd5e3e8182aa208163e40b4df66461226",
  "AssemblyVersion":"1.0.0.0",
  "AssemblyFileVersion":"1.0.0.0",
  "OriginalRelease":"c1b1f80cd5e3e8182aa208163e40b4df66461226.2014-05-11 08:42:24Z"
}
```

Simply call this from your build script, then extract the information you need. If you are using Rake, make sure you check out our Gem which packages the command line version. 

An example of the command line version being used from a Rake build script is [Shouldly/version.rake](https://github.com/shouldly/shouldly/blob/master/build/rakelib/version.rake)