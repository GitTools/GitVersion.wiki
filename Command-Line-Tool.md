If you want a command line version installed on your machine then you can use [Chocolatey](http://chocolatey.org) to install GitVersion

Available on [Chocolatey](http://chocolatey.org) under [GitVersion](http://chocolatey.org/packages/GitVersion)

    cinst GitVersion

## Usage
    GitVersion [path] [/l logFilePath]

    path       The directory containing .git. If not defined current directory is used.
    /url       Url to remote git repository.
    /b         Name of the branch to use on the remote repository, must be used in combination with /url.
    /u         Username in case authentication is required.
    /p         Password in case authentication is required.
    /output    Determines the output to the console. Can be either 'json' or 'buildserver', will default to 'json'.
    /l         Path to logfile.
    /exec      Executes target executable making GitVersion variables available as environmental variables
    /execargs  Arguments for the executable specified by /exec
    /proj      Build a msbuild file, GitVersion variables will be passed as msbuild properties
    /projargs  Additional arguments to pass to msbuild