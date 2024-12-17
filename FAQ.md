On this page, you can find answers to frequently asked questions about CPILint.

# Does CPILint work in both the Neo and Cloud Foundry environments?

Yes, both Neo and Cloud Foundry tenants are supported.

# Do I have to use every single rule supported by the tool?

Definitely not and you very likely won’t. The rules supported by CPILint are not best practices in and of themselves. Choose the rules that make sense in your particular context and don’t worry about ignoring the rest.

# How do I find the ID of an iflow?

Open the iflow in question and double-click the white background. The iflow ID is now displayed on the “General” tab at the bottom of the screen.

# How do I find the ID of a package?

From the list of packages, click the package in question. The package ID is now displayed on the “Overview” tab.

# What is the hostname needed on the command line?

The hostname is used to construct the so-called _service root_ of the SAP Cloud Integration OData API on your particular tenant. How to find it depends on whether your tenant is in the Neo or the Cloud Foundry environment.

In the Neo environment, the hostname is easy to locate: When you visit the Web UI in your browser, you can copy the hostname directly from your browser’s address bar. Please only copy the hostname, not the full URL. This means everything between the protocol (https://) and the first slash (/). In the URL `https://example.com/some/path`, the hostname is example.com.

In the Cloud Foundry environment, you unfortunately cannot copy the hostname from your browser’s address bar. Instead, you need to create a service key in the SAP BTP Cockpit and copy the hostname from the key's "url" field. How to create the service key is described in the next question.

Please note that the hostname is only needed if you authenticate with a username and password. If you use OAuth 2.0, the hostname is part of the key and you do not need to provide it.

# How do I create a service key for OAuth 2.0 authorization?

In the SAP BTP Cockpit, you need to create an instance of the SAP Process Integration Runtime service with the "api" plan, the "WorkspacePackagesRead" role and the "Client Credentials" grant type. Then, create a service key for this instance of type "ClientId/Secret". Finally, you download the key to your local machine. The process is described in detail on the [SAP Help Portal](https://help.sap.com/docs/cloud-integration/sap-cloud-integration/creating-service-instance-and-service-key-for-inbound-authentication). 

# How does CPILint communicate with my SAP Cloud Integration tenant?

All communication between CPILint and your SAP Cloud integration tenant takes place via the public [OData API](https://hub.sap.com/package/CloudIntegrationAPI/odata).

# Which specific API calls does CPILint make?

CPILint makes the following three API calls:

* [GET /IntegrationPackages](https://hub.sap.com/api/IntegrationContent/path/get_IntegrationPackages) to get all integration packages
* [GET /IntegrationPackages('{Id}')](https://hub.sap.com/api/IntegrationContent/path/get_IntegrationPackages___Id___) to get all integration flows in a specific integration package
* [GET /IntegrationDesigntimeArtifacts(Id='{Id}',Version='active')/$value](https://hub.sap.com/api/IntegrationContent/path/get_IntegrationDesigntimeArtifacts_Id___Id___Version___Version___) to download a specific integration flow

# Is CPILint free?

Yes, CPILint is free in both senses of the word. It is free in the sense that the cost to acquire the software is zero. It is also free in the sense that you are allowed to modify the software. The latter freedom is granted by the [MIT License](https://opensource.org/license/mit/), the open source license that CPILint is licensed under. 

# Is the CPILint source code available?

Yes. The full source code is available on [GitHub](https://github.com/mwittrock/cpilint). Also, when you download CPILint, a ZIP archive of the full source code is included in the download.

# Can I modify the CPILint source code?

Absolutely! The [MIT License](https://opensource.org/license/mit/), the open source license that CPILint is licensed under, allows you to modify the source code with few restrictions. You should always read and understand the license before doing so, of course. Fortunately, the MIT License is very straightforward and - as open source licenses go - quite short.

# How do I report an issue with CPILint?

If you encounter a bug in CPILint, please [create an issue](https://github.com/mwittrock/cpilint/issues) on GitHub. If you have made modifications to the code, I do ask you to make sure that the issue is indeed caused by CPILint, before creating an issue.

# Why does CPILint only inspect integration flows in editable packages?

This is a limitation of the SAP Cloud Integration OData API. Specifically, the API does not allow downloading artifacts from configure-only packages. In the context of CPILint, that’s not much of a problem, though: It wouldn’t be possible to fix an issue found in a configure-only package anyway.

# Which authorizations are required to run CPILint?

The roles required for various tasks in SAP Cloud Integration are documented on [this SAP Help Portal page](https://help.sap.com/docs/cloud-integration/sap-cloud-integration/tasks-and-permissions). CPILint only needs to view packages and integration flows. This requires the WebToolingWorkspace.Read role in the Neo environment and the WorkspacePackagesRead role in the Cloud Foundry environment.

# Does the DuplicateResourcesNotAllowed rule use resource names to search for duplicates?

No; that would severely limit the usefulness of the rule. Instead, it computes a digest of each resource and compares the digests. This means that the rule will find duplicates, even if the duplicate resources have different names.

If you’d like to take a closer look at the code (it’s fairly short), you can find it [here](https://github.com/mwittrock/cpilint/blob/main/src/dk/mwittrock/cpilint/rules/DuplicateResourcesNotAllowedRule.java).

# Why does the MappingTypes rule not support ID Mapping?

The purpose of the MappingTypes rule is to specify how message formats should (or should not) be transformed in your integration flows. Since ID Mapping is not about message transformation, supporting it in the MappingTypes rule wouldn’t make a lot of sense.

# Why is the tool called CPILint, when the CPI abbreviation is no longer accurate?

CPI indeed stopped being an accurate abbreviation when SAP Cloud Platform Integration (which is what CPI is an abbreviation of) was renamed SAP Cloud Integration in 2021. However, there is no alternative abbreviation that 1) is current, 2) has consensus and 3) I like. So for now, I'll stick with CPI.

# How does CPILint handle externalized parameters?

When a rule inspects an integration flow that has externalized parameters, the rule sees only the configured values of those parameters. In almost all cases, this is meaningful and also the expected behaviour. However, it does mean that we currently cannot implement a rule that, for instance, checks whether certain values are externalized. This might change in a future version of CPILint, but if it does, it will be in a way that is backward-compatible with all current rules.

# When do I need the -skipvercheck option?

In normal, interactive use, you don't need the -skipvercheck option. The default behaviour is to check for a new version every time you run CPILint. This lets you know immediately when a new version is available.

If you run CPILint non-interactively in, for instance, a CI/CD pipeline or other automation scenario, you don't need the version check every single time you run CPILint. In this case, you can save a little bit of time and bandwidth by not performing the version check, and you achieve this by adding the -skipvercheck option.