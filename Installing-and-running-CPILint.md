# Installing and running CPILint

This page describes how to get CPILint set up on your computer.

## System requirements

The only requirement for running CPILint is that you have a Java 11 runtime installed on your computer. Everything else is included in the download.

## Download the latest release

Please download the latest version from [GitHub](https://github.com/mwittrock/cpilint/releases).

## Extract the CPILint files

Use your preferred ZIP tool to extract the contents of the archive to the location, where you want to install CPILint.

## Update your PATH system variable

At the moment, CPILint only ships with a launch script for Windows. To be able to run this script from anywhere, add the CPILint *bin* directory to your PATH environment variable using the Control Panel.

## Running CPILint on Windows

Once the *bin* directory is in your PATH, you can run CPILint from the command line as follows:

```
cpilint <options>
```

## Running CPILint in other environments

A Bash launch script is on its way. Until then, you can run CPILint as follows:

```
java -classpath "<install dir>/lib/*:<install dir>/logback" dk.mwittrock.cpilint.CliClient <options>
```

Since this is a bit cumbersome, you might consider creating a Bash alias for the command, until we add a proper Bash launch script.