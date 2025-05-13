This page lists the changes, new features and fixes introduced with each new version of CPILint.

# Version 1.1.0 (released May 13th, 2025)

## New features

With the extension rules feature, CPILint now supports adding your own custom rules.

You can now declare that certain iflows are exempt from certain rules, thereby removing noise from CPILint's output.

The new -unpacked-files command-line option lets you check unzipped iflows locally. This is convenient for running CPILint in CI/CD pipelines.

## Fixes

The source code archive included in the CPILint release (created in the Ant "release" target) missed a small number of files. This did not impact compiling CPILint locally, but has been fixed in this release.

When running CPILint in basic authentication mode, a wrong username and password combination would result in a misleading error message. This has been fixed.

## Compatibility changes

CPILint now requires a Java 17 runtime.

The package structure of the Java source code has been updated. All packages now begin with org.cpilint instead of dk.mwittrock.cpilint. If you use the launch scripts to run CPILint, this change has no impact for you. However, if you reference any CPILint classes directly (if, for instance, you run CPILint on a platform for which there is no launch script) you need to update the class names accordingly. 

## Other updates

When CPILint has information about which package an iflow belongs to, it will display it when an issue about that iflow is detected. This helps locate the iflow in question.

# Version 1.0.5 (released August 29th, 2024)

## New features

CPILint now supports OAuth 2.0 for authorization in the Cloud Foundry environment.

A rules file can now import rules from another rules file using the &lt;import> element.

The NamingConventions rule supports 30 new names.

The new UserRoles rule lets you specify which user roles should and should not be used in sender channels that support user role authorization.

You can now use the -skipvercheck command-line option to not perform a version check when running CPILint.

## Fixes

Using the -files option and passing a file that is not an exported iflow no longer causes a crash.

## Other updates

The DuplicateResourcesNotAllowed rule now supports JSON resources.

The project wiki now has an [FAQ page](https://github.com/mwittrock/cpilint/wiki/FAQ).

The SenderAdapters and ReceiverAdapters rules now support all adapters (the ones released since CPILint version 1.0.4 were missing).

The CPILint ASCII art is now 3D!

# Version 1.0.4 (released February 24th, 2022)

## New features

The new NamingConventions rule lets you check that your naming conventions are being followed.

The tool now checks for newer versions, and lets you know if one is available.

The rules file is now properly validated using an XML Schema.

CPILint now ships with sample rules files.

## Compatibility changes

The -tmn-host command-line option is now called -host.

## Fixes

The DuplicateResourcesNotAllowed rule no longer crashes, when the tool exits and no iflows have been inspected.

# Version 1.0.3 (released May 5th, 2021)

## New features

You can now use the -skip-drafts command-line option to not inspect draft iflows.

You can now use the -skip-packages command-line option to skip certain packages when inspecting all iflows in a tenant.

You can now use the -packages command-line option to inspect only the iflows in certain packages.

## Compatibility changes

The -retrieve-ids command-line option is now called -iflows.

The -skip-ids command-line option is now called -skip-iflows.

## Fixes

Duplicate values of the command-line options -iflows and -skip-iflows no longer cause a Java exception at runtime.

The following rules have been brought up to date with all adapters currently supported by SAP Cloud Integration:

* SenderAdapters
* ReceiverAdapters
* ClientCertSenderChannelAuthNotAllowed
* UnencryptedEndpointsNotAllowed
* CleartextBasicAuthNotAllowed

The CleartextBasicAuthNotAllowed rule now properly handles receiver adapters with multiple endpoints and authentication methods (like AS4).

# Version 1.0.2 (released March 13th, 2021)

## New features

You can now use the CPILINT_JAVA_HOME environment variable to launch CPILint with a specific Java runtime.

## Fixes

CPILint now uses the public OData API when looking up all packages in the tenant.

The Bash shell launch script now works as intended on macOS.

# Version 1.0.1 (released September 6th, 2019)

## New features

There is now a Bash shell launch script for users running CPILint on Linux and macOS.

# Version 1.0.0 (released August 31st, 2019)

The initial release of CPILint.