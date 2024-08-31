This page describes the CPILint rules file and the individual rules supported by the tool.

# The rules file

Every time you run CPILint, you point the tool to a rules file, containing the rules you want your integration flows to comply with. The rules file is a simple XML document. Here is an example:

```xml
<?xml version="1.0"?>
<cpilint>
    <rules>
        <iflow-description-required/>
    </rules>
</cpilint>
```

In this example, the rules file contains only a single rule: IflowDescriptionRequired. To comply with this rule, an integration flow must have a description.

Some rules need further configuration. Here is an example of such a rule:

```xml
<?xml version="1.0"?>
<cpilint>
    <rules>
        <disallowed-scripting-languages>
            <disallow>javascript</disallow>
        </disallowed-scripting-languages>
    </rules>
</cpilint>
```

In order to comply with this ScriptingLanguages rule, an integration flow cannot contain any JavaScript resources.

# Importing rules files

You can import the rules of one rules file into another rules file using the &lt;import> element. This lets you reuse, for instance, naming conventions that apply to the entire tenant, without having to duplicate them in your own rules file.

Here is an example of importing a rules file:

```xml
<?xml version="1.0"?>
<cpilint>
    <imports>
        <import src="another-rules-file.xml"/>
    </imports>
</cpilint>
```

The &lt;imports> element can contain multiple &lt;import> child elements. The path of the rules file to import can be absolute or relative. If it's relative, CPILint will locate the file relative to the importing rules file.

A rules file can contain imports (in the &lt;imports> element), rules (in the &lt;rules> element) or both. If the &lt;imports> element is present, it must contain at least one &lt;import> child element. If the &lt;rules> element is present, it must contain at least one rule element.

# Rules supported by CPILint

Below you will find a description of all the rules supported by CPILint in the current release.

## CleartextBasicAuthNotAllowed

In order to comply with this rule, an integration flow cannot contain receiver channels, that are configured with basic authentication over unencrypted HTTP.

The rule is configured as follows:

```xml
<cleartext-basic-auth-not-allowed/>
```

The rule checks the following adapters:

* HTTP
* OData
* IDoc
* SOAP
* XI
* AS2
* AS4

Receiver channels that go through Cloud Connector do not trigger this rule.

## MatchingProcessDirectChannelsRequired

This rule ensures that for every ProcessDirect receiver channel, there is a sender channel with the same address.

The rule is configured as follows:

```xml
<matching-process-direct-channels-required/>
```

If the channel address is configured dynamically, i.e. if it contains a Simple expression, the channel is ignored by the rule.

Please keep in mind that CPILint can only match ProcessDirect channels in the iflows you are inspecting. This means that if you only inspect a subset of the iflows in a tenant, and a ProcessDirect receiver channel's matching sender channel is not in that subset, CPILint will flag that as an issue, even though everything will work at runtime. Example: The receiver channel is in package A and the matching sender channel is in package B. If you only inspect package A, CPILint will flag an issue because the MatchingProcessDirectChannelsRequired rule doesn't see the iflows in package B. This behaviour is by design; the user has full control over which iflows will be inspected.

## MultiConditionTypeRoutersNotAllowed

To comply with this rule, an integration flow cannot contain Router steps configured with both XML and non-XML conditions.

The rule is configured as follows:

```xml
<multi-condition-type-routers-not-allowed/>
```

## ReceiverAdapters

Using this rule, you can make sure that only specific receiver adapters are used in your integration flows.

The rule can be configured in two different ways. To specify an allow list of receiver adapters, configure the rule as follows:

```xml
<allowed-receiver-adapters>
    <allow>odata</allow>
    <allow>soap</allow>
    <allow>rfc</allow>
</allowed-receiver-adapters>
```
Any receiver adapter not listed is not allowed. To instead specify a deny list of receiver adapters, configure the rule as follows:

```xml
<disallowed-receiver-adapters>
    <disallow>odata</disallow>
    <disallow>soap</disallow>
    <disallow>rfc</disallow>
</disallowed-receiver-adapters>
```

Any adapter not listed is allowed.

Here is the full list of adapter name values:

* advancedeventmesh
* amqp
* ariba
* as2
* as4
* azurestorage
* coupa
* dropbox
* elster
* facebook
* ftp
* http
* idoc
* jdbc
* jms
* kafka
* ldap
* mail
* mdi
* microsoft sharepoint
* netsuite
* odata
* odc
* openconnectors
* processdirect
* rabbitmq
* rfc
* servicenow
* sftp
* slack
* snowflake
* soap
* splunk
* successfactors
* sugarcrm
* twitter
* workday
* xi

## ScriptingLanguages

Using this rule, you can specify which scripting languages are allowed in your integration flows and which are not.

The rule can be configured in two different ways. To specify an allow list of scripting languages, configure the rule as follows:

```xml
<allowed-scripting-languages>
    <allow>groovy</allow>
</allowed-scripting-languages>
```

Any scripting language not listed is not allowed. To instead specify a deny list of scripting languages, configure the rule as follows:

```xml
<disallowed-scripting-languages>
    <disallow>groovy</disallow>
</disallowed-scripting-languages>
```

Any scripting language not listed is allowed.

Here is the full list of scripting languages:

* groovy
* javascript

## SenderAdapters

Using this rule, you can make sure that only specific sender adapters are used in your integration flows.

The rule can be configured in two different ways. To specify an allow list of sender adapters, configure the rule as follows:

```xml
<allowed-sender-adapters>
    <allow>https</allow>
    <allow>idoc</allow>
    <allow>sftp</allow>
</allowed-sender-adapters>
```
Any sender adapter not listed is not allowed. To instead specify a deny list of sender adapters, configure the rule as follows:

```xml
<disallowed-sender-adapters>
    <disallow>https</disallow>
    <disallow>idoc</disallow>
    <disallow>sftp</disallow>
</disallowed-sender-adapters>
```

Any adapter not listed is allowed.

Here is the full list of adapter name values:

* advancedeventmesh
* amqp
* ariba
* as2
* as4
* azurestorage
* data store
* dropbox
* ftp
* https
* idoc
* jms
* kafka
* mail
* microsoft sharepoint
* odata
* processdirect
* rabbitmq
* sftp
* slack
* soap
* splunk
* successfactors
* xi

## UnencryptedDataStoreWriteNotAllowed

With this rule, you can make sure that all data store writes performed in your integration flows are encrypted.

The rule is configured as follows:

```xml
<unencrypted-data-store-write-not-allowed/>
```

## UnencryptedEndpointsNotAllowed

In order to comply with this rule, an integration flow cannot contain receiver channels, that are configured with unencrypted HTTP endpoints.

The rule is configured as follows:

```xml
<unencrypted-endpoints-not-allowed/>
```

The rule checks the following adapters:

* AS2
* AS4
* OData
* HTTP
* IDoc
* SOAP
* XI

Receiver channels that go through Cloud Connector do not trigger this rule.

## XsltVersions

Using this rule, you can make sure that only specific XSLT versions are used in your integration flows.

The rule can be configured in two different ways. To specify an allow list of XSLT versions, configure the rule as follows:

```xml
<allowed-xslt-versions>
    <allow>2.0</allow>
    <allow>3.0</allow>
</allowed-xslt-versions>
```

Any XSLT version not listed is not allowed. To instead specify a deny list of XSLT versions, configure the rule as follows:

```xml
<disallowed-xslt-versions>
    <disallow>1.0</disallow>
</disallowed-xslt-versions>
```

Any XSLT version not listed is allowed.

The supported XSLT version numbers are:

* 1.0
* 2.0
* 3.0

## ClientCertSenderChannelAuthNotAllowed

To comply with this rule, an integration flow cannot contain sender channels with client certificates configured directly in the channel.

The rule is configured as follows:

```xml
<client-cert-sender-channel-auth-not-allowed/>
```

The rule checks the following sender adapters:

* AS2
* AS4
* HTTPS
* IDoc
* OData
* SOAP
* XI

## CsrfProtectionRequired

Using this rule, you can ensure that HTTPS sender channels in your integration flows all employ CSRF protection.

The rule is configured as follows:

```xml
<csrf-protection-required/>
```

## MappingTypes

Using this rule, you can make sure that only specific mapping types are used in your integration flows.

The rule can be configured in two different ways. To specify an allow list of mapping types, configure the rule as follows:

```xml
<allowed-mapping-types>
    <allow>message-mapping</allow>
</allowed-mapping-types>
```

Any mapping type not listed is not allowed. To instead specify a deny list of mapping types, configure the rule as follows:

```xml
<disallowed-mapping-types>
    <disallow>xslt-mapping</disallow>
</disallowed-mapping-types>
```

Any mapping type not listed is allowed.

The supported mapping type values are:

* message-mapping
* operation-mapping
* xslt-mapping

## JavaArchives

Using this rule, you can specify which Java archives are allowed in your integration flows and which are not.

The rule can be configured in two different ways. To specify an allow list of Java archives, configure the rule as follows:

```xml
<allowed-java-archives>
    <allow>jsoup-*.jar</allow>
</allowed-java-archives>
```

Any Java archive not listed is not allowed. If no Java archive names are specified, no archives are allowed. To instead specify a deny list of Java archives, configure the rule as follows:

```xml
<disallowed-java-archives>
    <disallow>jsoup-*.jar</disallow>
</disallowed-java-archives>
```

Any Java archive not listed is allowed.

Wildcards are supported in archive names. * matches any number of characters (including no characters) and ? matches a single character.

## IflowDescriptionRequired

With this rule, you can ensure that all your integration flows have a description.

The rule is configured as follows:

```xml
<iflow-description-required/>
```

## DuplicateResourcesNotAllowed

With this rule, you can indicate that your integration flows should not contain duplicate resources, i.e. identical resources that appear in multiple integration flows.

The rule is configured as follows:

```xml
<duplicate-resources-not-allowed>
    <resource-type>groovy-script</resource-type>
    <resource-type>javascript-script</resource-type>
</duplicate-resources-not-allowed>
```

The following resource type values are supported:

* message-mapping
* xslt-mapping
* operation-mapping
* javascript-script
* groovy-script
* java-archive
* edmx 
* wsdl 
* xml-schema

If you do not specify any resource types, the rule will check all the supported resource types for duplicates.

Please keep in mind that CPILint can only check for duplicates in the iflows you are inspecting. This means that if you only inspect a subset of the iflows in a tenant, and a duplicate resource exists in an iflow that is not in that subset, CPILint will not detect the issue. Example: An iflow in package A contains a Groovy script and an iflow in package B contains a copy of that script. If you only inspect package A, CPILint will not flag an issue because the DuplicateResourcesNotAllowed rule doesn't see the iflow in package B. This behaviour is by design; the user has full control over which iflows will be inspected.

Please also note that the DuplicateResourcesNotAllowed rule doesn't distinguish between resources that are used in the iflow and resources that have been added to the iflow but currently aren't in use. This means that duplicate resources will be flagged by the rule even if they are not currently in use.

## NamingConventions

The NamingConventions rule lets you check that your naming conventions for channels, flow steps etc. are being followed. For more information on this rule, please see [[its wiki page|The-NamingConventions-rule]].

## UserRoles

The UserRoles rule lets you specify which user roles should and should not be used in sender channels that support user role authorization.

The rule can be configured in two different ways. To specify an allow list of user roles, configure the rule as follows:

```xml
<allowed-user-roles>
    <allow>ExampleRole</allow>
    <allow>AnotherExampleRole</allow>
</allowed-user-roles>
```

Any user role not listed is not allowed. To instead specify a deny list of user roles, configure the rule as follows:

```xml
<disallowed-user-roles>
    <disallow>ExampleRole</disallow>
    <disallow>AnotherExampleRole</disallow>
</disallowed-user-roles>
```

Any user role not listed is allowed.