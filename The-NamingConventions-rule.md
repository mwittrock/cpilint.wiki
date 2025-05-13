The NamingConventions rule lets you check that your naming conventions for channels, flow steps etc. are being followed. Here is an example of a NamingConventions rule:

```xml
<naming>
    <scheme>
        <starts-with>HTTP_RCV_</starts-with>
    </scheme>
    <message>HTTP receiver channel names must start with HTTP_RCV_</message>
    <apply-to>http-receiver-channel.name</apply-to>
</naming>
```

Specifically, this rule requires that all HTTP receiver channel names must start with HTTP_RCV_. This particular naming convention was borrowed from SAP’s [Integration Flow Design Guidelines](https://help.sap.com/viewer/368c481cd6954bdfa5d0435479fd4eaf/Cloud/en-US/7c00e9bf1d0e41d99e4ba5d770e9bd4a.html).

A NamingConventions rule consists of three things:

* A naming scheme (i.e. the naming convention that must be followed)
* The error message that will be displayed, if the naming convention is not followed
* Which names to check

The same naming rule can be applied to multiple names, and the &lt;apply-to&gt; element can therefore occur more than once. The valid values are listed below.

Iflows:

* iflow.name: The iflow's name
* iflow.id: The iflow's ID

Channels:

* channel.name: All channel names, regardless of adapter type and direction
* sender-channel.name: All sender channel names, regardless of adapter type
* advancedeventmesh-sender-channel.name: Advanced Event Mesh sender channel names
* amqp-sender-channel.name: AMQP sender channel names
* ariba-sender-channel.name: Ariba sender channel names
* as2-sender-channel.name: AS2 sender channel names
* as4-sender-channel.name: AS4 sender channel names
* azurestorage-sender-channel.name: Azure Storage sender channel names
* data-store-sender-channel.name: Data Store sender channel names
* dropbox-sender-channel.name: Dropbox sender channel names
* ftp-sender-channel.name: FTP sender channel names
* https-sender-channel.name: HTTPS sender channel names
* idoc-sender-channel.name: IDoc sender channel names
* jms-sender-channel.name: JMS sender channel names
* kafka-sender-channel.name: Kafka sender channel names
* mail-sender-channel.name: Mail sender channel names
* microsoft-sharepoint-sender-channel.name: Microsoft SharePoint sender channel names
* odata-sender-channel.name: OData sender channel names
* processdirect-sender-channel.name: ProcessDirect sender channel names
* rabbitmq-sender-channel.name: RabbitMQ sender channel names
* sftp-sender-channel.name: SFTP sender channel names
* slack-sender-channel.name: Slack sender channel names
* smb-sender-channel.name: SMB sender channel names
* soap-sender-channel.name: SOAP sender channel names
* splunk-sender-channel.name: Splunk sender channel names
* successfactors-sender-channel.name: SuccessFactors sender channel names
* xi-sender-channel.name: XI sender channel names
* receiver-channel.name: All receiver channel names, regardless of adapter type
* advancedevenmesh-receiver-channel.name: Advanced Event Mesh receiver channel names
* amazondynamodb-receiver-channel.name: AmazonDynamoDB receiver channel names
* amazoneventbridge-receiver-channel.name: AmazonEventBridge receiver channel names
* amqp-receiver-channel.name: AMQP receiver channel names
* anaplan-receiver-channel.name: Anaplan receiver channel names
* ariba-receiver-channel.name: Ariba receiver channel names
* as2-receiver-channel.name: AS2 receiver channel names
* as4-receiver-channel.name: AS4 receiver channel names
* azurestorage-receiver-channel.name: Azure Storage receiver channel names
* coupa-receiver-channel.name: Coupa receiver channel names
* dropbox-receiver-channel.name: Dropbox receiver channel names
* elster-receiver-channel.name: Elster receiver channel names
* facebook-receiver-channel.name: Facebook receiver channel names
* ftp-receiver-channel.name: FTP receiver channel names
* http-receiver-channel.name: HTTP receiver channel names
* hubspot-receiver-channel.name: HubSpot receiver channel names
* idoc-receiver-channel.name: IDoc receiver channel names
* jdbc-receiver-channel.name: JDBC receiver channel names
* jira-receiver-channel.name: Jira receiver channel names
* jms-receiver-channel.name: JMS receiver channel names
* kafka-receiver-channel.name: Kafka receiver channel names
* ldap-receiver-channel.name: LDAP receiver channel names
* mail-receiver-channel.name: Mail receiver channel names
* mdi-receiver-channel.name: MDI receiver channel names
* microsoft-sharepoint-receiver-channel.name: Microsoft SharePoint receiver channel names
* netsuite-receiver-channel.name: NetSuite receiver channel names
* odata-receiver-channel.name: OData receiver channel names
* odc-receiver-channel.name: ODC receiver channel names
* openconnectors-receiver-channel.name: OpenConnectors receiver channel names
* processdirect-receiver-channel.name: ProcessDirect receiver channel names
* rabbitmq-receiver-channel.name: RabbitMQ receiver channel names
* rfc-receiver-channel.name: RFC receiver channel names
* servicenow-receiver-channel.name: ServiceNow receiver channel names
* sftp-receiver-channel.name: SFTP receiver channel names
* slack-receiver-channel.name: Slack receiver channel names
* smb-receiver-channel.name: SMB receiver channel names
* snowflake-receiver-channel.name: Snowflake receiver channel names
* soap-receiver-channel.name: SOAP receiver channel names
* splunk-receiver-channel.name: Splunk receiver channel names
* successfactors-receiver-channel.name: SuccessFactors receiver channel names
* sugarcrm-receiver-channel.name: SugarCRM receiver channel names
* twitter-receiver-channel.name: Twitter receiver channel names
* workday-receiver-channel.name: Workday receiver channel names
* xi-receiver-channel.name: XI receiver channel names

Flow steps:

* mapping.name: All mapping step names, regardless of mapping type
* message-mapping.name: Message Mapping step names
* xslt-mapping.name: XSLT mapping step names
* operation-mapping.name: Operation mapping step names
* script.name: All script steps regardless of language
* groovy-script.name: Groovy script step names
* js-script.name: JavaScript script step names
* content-modifier.name: Content modifier step names
* filter.name: Filter step names
* xml-validator.name: XML Validator step names
* edi-validator.name: EDI Validator step names
* data-store-operations.name: Data Store Operations step names, regardless of operation type
* get-data-store-operations.name: Get Data Store Operations step names
* select-data-store-operations.name: Select Data Store Operations step names
* delete-data-store-operations.name: Delete Data Store Operations step names
* write-data-store-operations.name: Write Data Store Operations step names

Participants:

* sender.name: Sender participant names
* receiver.name: Receiver participant names

The &lt;scheme&gt; element describes the naming scheme that must be adhered to. It must contain exactly one of the following child elements:

* &lt;starts-with&gt;: The name must start with a certain string
* &lt;ends-with&gt;: The name must end with a certain string
* &lt;equals&gt;: The name must match a certain string
* &lt;regex&gt;: The name must match a regular expression
* &lt;not&gt;: Negation of the child naming scheme
* &lt;and&gt;: All the child naming schemes must be adhered to
* &lt;or&gt;: At least one of the child naming schemes must be adhered to

The &lt;equals&gt; scheme supports an optional ignore-case attribute. If set to yes, case will be ignored when comparing. If set to no or if the attribute is left out, case will be considered when comparing.

The &lt;regex&gt; scheme uses Java’s java.util.regex.Pattern class behind the scenes. For the full pattern documentation, please see the [Java 11 API docs](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/util/regex/Pattern.html).

The &lt;not&gt; element must contain exactly one child element, which can be any of the supported schemes. The &lt;and&gt; and &lt;or&gt; elements must have at least one child element, which can be any of the supported schemes.

Here are a few more examples of naming rules. The first one states that you shouldn’t use the default name for Message Mapping steps:

```xml
<naming>
    <scheme>
        <not>
            <regex>Message Mapping \d+</regex>
        </not>
    </scheme>
    <message>Don't use the default Message Mapping step names</message>
    <apply-to>message-mapping.name</apply-to>
</naming>
```

The next one, borrowed from SAP’s design guidelines, states that all XSLT mapping step names must start with XSL_:

```xml
<naming>
    <scheme>
        <starts-with>XSL_</starts-with>
    </scheme>
    <message>XSLT mapping step names must start with XSL_</message>
    <apply-to>xslt-mapping.name</apply-to>
</naming>
```

The last example, also borrowed from SAP’s design guidelines, states that the names of all participants (that is, senders and receivers) must start with OP_, B2B_ or CP_ (for on-premise systems, business partners and cloud providers, respectively):

```xml
<naming>
    <scheme>
        <or>
            <starts-with>OP_</starts-with>
            <starts-with>B2B_</starts-with>
            <starts-with>CP_</starts-with>
        </or>
    </scheme>
    <message>Participant names must start with OP_, B2B_ or CP_</message>
    <apply-to>sender.name</apply-to>
    <apply-to>receiver.name</apply-to>
</naming>
```
