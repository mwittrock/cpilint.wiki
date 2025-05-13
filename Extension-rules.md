This page describes the extension rules feature that was added to CPILint in version 1.1.0.

# What are extension rules?

CPILint ships with a number of built-in rules. These rules are general-purpose and useful in many different integration scenarios. However, sometimes you need to perform a check that is specific to your particular context.

The new extension rules feature lets you write your own rules in Java, add them to CPILint and then run them alongside the built-in rules. Extension rules are configured in the rules file, just like the built-in rules.

An extension rule must be written in Java and packaged in a JAR file, which is then dropped in the `extensions` directory in the CPILint installation directory. The new extension rule then becomes available to use in CPILint.

To learn how to configure extension rules in your rules file, please see the [[rules file wiki page|Rules-and-the-rules-file]].

# Writing an extension rule

An extension rule is an implementation of the following interfaces:

- `org.cpilint.rules.ExtensionRuleFactory`
- `org.cpilint.rules.Rule`
- `org.cpilint.issues.Issue`

The `ExtensionRuleFactory` is the class that will be loaded dynamically at runtime using Java's Service Provider Interface technology. You must implement the following three methods:

- `isFactoryFor`: Checks whether a provided element name and namespace is relevant for this factory.
- `createFrom`: Create a `Rule` instance from the extension rule XML element.
- `validateConfiguration`: Validates the configuration contained in an extension rule XML element.

The `Rule` interface describes the behaviour of a CPILint rule (both built-in and external). It contains the following methods:

- `startTesting`: Called when testing starts, passing in an `org.cpilint.consumers.IssueConsumer` (which is how you pass issues you create back to CPILint).
- `inspect`: Passes an iflow to the rule for inspection.
- `endTesting`: Called when testing is complete.
- `setId`: Sets the rule ID (which might not be present).
- `getId`: Returns the rule ID as a Java `Optional`.

The `org.cpilint.rules.RuleBase` class provides a base implementation of the `Rule` interface. Most of the time you will inherit from this class rather than implement the interface. The class is abstract because it does not implement the `inspect` method; it can't, since this is where a rule's specific logic is implemented.

The `org.cpilint.issues.Issue` interface describes an issue reported by CPILint. It contains the following three methods:

- `getRuleId`: Returns the rule's ID as a Java `Optional` (since the rule might not have an ID).
- `getTags`: Returns a `Set` of `IflowArtifactTag` objects identifying the iflows involved in this issue (see below).
- `getMessage`: Returns the issue message.

The `IflowArtifactTag` class is used a lot in CPILint. It contains an iflow's identifying information but not the actual iflow. This makes it a lightweight object you can hang on to, unlike the `IflowArtifact` class which contains the full iflow and all its resources.

The `org.cpilint.issues.IssueBase` class provides a base implementation of the `Issue` interface. Most of the time you will inherit from this class rather than implement the interface. The class implements all methods of the interface but is still kept abstract. This is to make sure that separate issue classes are created, since the class name might be the only differentiator (in many cases an issue simply wraps a message).

To see an example of how to write an extension rule, please see the following section. You can use the sample code as a template when you write your first extension rule. Another approach is to find a CPILint rule that does something similar to what you want to do and then study how the built-in rule accomplishes it. All the built-in CPILint rules are located in the `org.cpilint.rules` package.

# The sample extension rule

The `samples/extension-rules` directory in the CPILint installation directory contains the Java source code of a simple but complete extension rule which checks the name of an iflow. The following three source files implement the rule:

- `IflowNameRuleFactory.java`
- `IflowNameRule.java`
- `IflowNameIssue.java`

The class `IflowNameRuleFactory` in `IflowNameRuleFactory.java` implements the `ExtensionRuleFactory` interface. Pay attention to how the rule configuration is validated in method `validateConfiguration`. Within the rule element must be a single element containing the name we want to check. CPILint passes an `org.dom4j.Element` to this method, which then uses the DOM4J API to verify the configuration.

The class `IflowNameRule` inherits from `RuleBase` as described in the above. The expected iflow name is passed in its single constructor. The actual check happens in the `inspect` method. The iflow name is accessed via the `IflowArtifactTag`. If it doesn't match the expected name, an `IflowNameIssue` is created and passed to the `IssueConsumer`. Note how the `IssueConsumer` is accessed via the `consumer` member, which is defined in the `RuleBase` class.

There is not a lot going on in the `IflowNameIssue` class. The issue message is composed in the static method `issueMessage`. This message is passed to the `IssueBase` constructor along with the iflow tag and the rule ID (as a Java `Optional` since it might not be present).

# Packaging your extension rule

The compiled extension rule Java classes should be packaged in a JAR file. Since extension rule factories are loaded dynamically at runtime using Java's Service Provider Interface technology, remember to include the provider configuration file in the `META-INF/services` directory inside the JAR.

If you load resources from the classpath at runtime (like, for instance, an XQuery file), please make sure that the path to the resource is unique in order to avoid name clashes with other resources on the classpath. In CPILint, for instance, all resources are located below the `resources/org.cpilint` directory. In this case, the domain name makes the path unique (similar to package names in Java).

# Extension rules and security

An extension rule running in CPILint on your machine can do whatever your user can do. This is fine for rules that you write yourself. However, you should not download extension rules from random sources on the Internet. Only utilize extension rules that you wrote yourself or originate from within your organization or a trusted supplier. If you would not open an attachment or run an executable you received from someone, don't install their CPILint extension rules either!