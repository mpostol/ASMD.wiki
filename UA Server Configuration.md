Below is a description of a property grid with OPC UA server configuration:

![UA server configuration properties](https://github.com/mpostol/ASMD/wiki/_Media/UAServerConfigurationProperties.jpg)

Description of the server configuration properties:

1. Vendor specific extension of the default UA configuration. For CommServer UA this extension is called `CAS extension`. This extension contains the configuration of server specific functions
1. Configuration properties of the CommServer engine
1. Location of the CommServer engine configuration file (the default name is DefaultConfig.xml)
1. Status of the CommServer engine configuration file (e.g. Opened)
1. Configuration properties of namespaces, `*.uanodes` and `*.csv` files containing the configuration of the nodes
1. Configuration of the data bindings for particular nodes
1. Configuration properties of the OPC DA Client data source
1. Location of the OPC DA Client data source configuration file (OPC Viewer session file, default name for the `SampleSolution` is `DemoConfiguration.oses`)
1. Status of the OPC DA Client data source configuration file (e.g. Opened)
1. Configuration properties of the Simulator data source (random data generator)
1. Descriptive name for the application (not necessarily unique)
1. Type of the application. It might be Server, Client, ClientAndServer or DiscoveryServer
1. Unique identifier for the application instance
1. Mechanism that validates the certificate
1. Additional configuration for client applications
1. Disabling / enabling of a high resolution clock
1. Additional configuration for discovery servers applications
1. Bucket to store additional application specific configuration data
1. ServiceMessageContext mechanism
1. Unique identifier for the product
1. Security configuration for the application
1. Additional configuration for server applications
1. Path to the file that contains this configuration
1. Configuration of the trace and information about the log file
1. Collection that contains the transport configuration for the application
1. Quotas that are used at the transport layer
1. Indication whether the native stack should be used
