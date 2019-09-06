This page describes how to get CPILint set up on your computer.

# System requirements

The only requirement for running CPILint is that you have a Java 11 runtime installed on your computer. Everything else is included in the download.

# Download the latest release

Please download the latest version from [GitHub](https://github.com/mwittrock/cpilint/releases/latest).

# Installing on Windows

Uncompress the downloaded ZIP archive to the location, where you want to install CPILint. Then add the *bin* directory to your PATH environment variable using the Control Panel.

# Installing on Linux and macOS

Uncompress the downloaded ZIP archive to the location, where you want to install CPILint. Then add the *bin* directory to your PATH variable, by editing the appropriate file (probably *.bash_profile* or *.profile*). Finally, run the following command to make the Bash launch script executable by your user:

```
chmod <install dir>/bin/cpilint u+x
```

# Running CPILint on Windows, Linux and macOS

Once the *bin* directory is in your PATH, you can run CPILint from the command line as follows:

```
cpilint <options>
```

# Running CPILint in other environments

If you are in an environment, for which there is no launch script, you can still run CPILint. To do so, execute the following command:

```
java -classpath "<install dir>/lib/*:<install dir>/logback" dk.mwittrock.cpilint.CliClient <options>
```

# Uninstalling CPILint

To remove CPILint from your system, merely delete the installation directory, and remove the *bin* directory from your PATH.