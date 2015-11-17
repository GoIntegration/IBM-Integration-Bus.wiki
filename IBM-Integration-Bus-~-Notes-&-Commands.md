* Elements of message broker the logical message tree are
  * Message
  * LocalEnvironment - Available within same request. Life is same as life of request.
  * Environment - Available within thread. Life is same as life of thread.
  * ExceptionList
* Default message domain for all input nodes is BLOB.
* Message tree when using HTTP Input node and default parser.
* InputRoot.*[] is array of all children of InputRoot.
* HTTP Input node properties -
  * Advanced -> Set destination list (Selected by default)
    * Used with RouteToLable and Route node to create different flow paths. based on HTTP method.
      Use this option to implement REST web service.
  * Advanced -> Label to prefix
    With this option labels become Prefix_GET, Prefix_POST etc.
    Use this option to avoid ambiguous label names.
  * Advanced -> Parse query string
    Query string parameters available in LocalEnvironment.HTTP.Input.QueryString.
  * Parser Options -> Parse timing (On demand by default)
    * On Demand
    * Immediate
    * Complete
  * Parser Options -> Build tree using XML schema data types
    Used to have data types in tree based on Message Set Definitions.
  * Error Handling -> Maximum client wait time (sec)
    Reply should go within this interval otherwise it will send an error.
  * Validation -> Validate (None by default)
    * None
    * Content and Value
    * Content
      Note: Even if Content is selected, the SOAP, DFDL, and XMLNSC domains always perform Content and Value validation.
  * Compute Mode Properties - 
    * Compute mode
    * Message - The message contains the modified OutputRoot tree, the original InputLocalEnvironment tree, and the original InputExceptionList tree.
    * LocalEnvironment - The message contains the original InputRoot tree, the modified OutputLocalEnvironment tree, and the original InputExceptionList tree.

### ESQL Basics
* ESQL can be used in following built in nodes
  * Primary nodes
    * Compute node
    * Database node
    * Filter node
  * Secondary Nodes
    * DataDelete node
    * DataInsert node
    * DataUpdate node
    * Extract node
    * Mapping node
    * Warehouse node
* ESQL data type categories and data types
  * Boolean
  * Datetime
  * Null
  * Numeric
  * Reference
  * String
* ESQL Variables
  * To define variable and optionally assign initial value use DECLARE statement. 
  * If no initial value is mentioned then scalar variables are initialized to NULL and ROW variables are initialized to empty state.
  * Change value of variable using SET statement.
  * Variable names are case sensitive.
  * Types of variables
    * External Variables
      * Also known as user defined properties.
      * Defined with EXTERNAL keyword.
      * Exist for entire lifetime of a message flow.
      * Visible to all messages passing through message flow.
      * Value can be changed at design time using flow editor or at deployment time using BAR editor or at run time using Change Manager Proxy (CMP)
  * Normal variables
    * Normal variables are visible to only one message.
    * Defined by omitting EXTERNAL and SHARED keyword.
  * Shared variables
    * Used to implement in-memory cache.
    * Visible to multiple messages passing through a flow.
    * Initialized when first message passes through node.
  * User defined properties
    * User defined properties can be accessed using EXTERNAL keyword on declare statement.
  * Broker Properties
    * Properties related to Broker, Execution Group, Nodes, etc.
  * ESQL Field References
    * Use REFERENCE pointer to set up dynamic pointer to a field in message.
* ESQL Functions
  * defined by CREATE FUNCTION statement.
  * Can return a value.
* ESQL PROCEDURES
  * PROCEDURE has no return value.
  * PROCEDURE name is case insensitive.
  * External database procedure is indicated by keyword EXTERNAL and external PROCEDURE name.
  * Overloaded database procedures are not supported.
* ESQL Modules
  * Begins with CREATE node_type MODULE statement. node_type must be one of COMPUTE, DATABASE, FILTER.
  * Entry point is FUNCTION MAIN 
* ESQL Usage with different nodes
  * Compute node
    * Update/Insert/Delete data in database
    * Update environment and Local Environment Tree
    * Create one or more output messages
    * Propagate parts of message tree to output
  * Database node
    * All as above except it propagates input message as is.
  * Filter node
    * All as above except output message will be propagated to one of TRUE or FALSE terminal.

* List deployed objects on message broker
  ```
  mqsilist -r
  ```

* Restart message broker
  ``` 
  mqsistop <broker>
  mqsistart <broker>
  ```

* Deploy a BAR file
  ```
  mqsideploy <broker> -e <execution_group> -a <bar_file>
  ```

* Restart a message flow
  ```
  mqsistopmsgflow <broker> -e <execution_group> -m <message_flow>
  mqsistartmsgflow <broker> -e <execution_group> -m <message_flow>
  ```

* List all message flows with execution group
  ```
  mqsilist -r | grep "Message flow" | awk -F\' ' { print $4" "$2 }'
  ```

* Set DB user and Password
  ```
  mqsisetdbparms <broker> -n <dsn> -u <user> -p '<password>' 
  mqsisetdbparms <broker> -n dsn::DAN -u <user> -p '<password>' 
  mqsisetdbparms <broker> -n dsn::<dsn> -u <user> -p '<password>' 
  ```
  
* Set FTP credentials 
  ```
  mqsisetdbparms <broker> -n sftp::<sft_id> -u <user> -p '<password>' 
  ```

* Enable SSL support on the broker instance 
  ```
  mqsichangeproperties <broker> -b httplistener -o HTTPListener -n enableSSLConnector -v true
  ```
  
* Message broker logs - JVM standard out and err logs
  ```
  /var/mqsi/mqsi/components/<broker>/<eg_uid>/stdout 
  /var/mqsi/mqsi/components/<broker>/<eg_uid>/stderr 
  ```
    
* Check execution group start times 
  ```	
  grep "Execution group started" /var/mqsi/mqsi/components/<broker>/<eg_uid>/stdout 
  ```	

* Procedure to take a user or service trace of message flow at an integration server or execution group level
  http://www-01.ibm.com/support/docview.wss?uid=swg21177321 

* Create security profile 
  ```
  mqsicreateconfigurableservice <broker> -c SecurityProfiles -o <SecurityProfileObjectName> -n authentication,authenticationConfig,mapping,authorization,propagation -v "LDAP",\"ldap://url:389/rdn?cn\","NONE","NONE",TRUE
  ``` 	
* Backup configuration before change controls 
  * Take backup of /root/mqsi/jplugin directory 
  * Take backup of /var/mqsi/odbc/odbc.ini 
  * Take backup of /root/mqsi/jre16/lib/security/cacerts 
  * Take backup of broker configuration (mqsibackupbroker) 
	
* Configure Message Broker to serve HTTPS requests 
  ```
  mqsichangeproperties <broker> -o BrokerRegistry -n brokerKeystoreFile -v <Key Store File>
  mqsichangeproperties <Broker> -o BrokerRegistry -n brokerTruststoreFile -v <Trust Store File>
  mqsisetdbparms <Broker> -n brokerTruststore::password -u temp -p changeit
  mqsichangeproperties <Broker> -b httplistener -o HTTPListener -n enableSSLConnector -v true
  mqsichangeproperties <Broker> -b httplistener -o HTTPSConnector -n keystoreFile -v <Key Store File>
  mqsichangeproperties <Broker> -b httplistener -o HTTPSConnector -n keystorePass -v <password>
  mqsichangeproperties <Broker> -b httplistener -o HTTPConnector -n port -v <Port> 
  mqsichangeproperties <Broker> -b httplistener -o HTTPSConnector -n port -v <Port>
  mqsichangeproperties <Broker> -b httplistener -o HTTPSConnector -n clientAuth -v true
  mqsistop <Broker> 
  mqsistart <Broker> 

  mqsireportproperties <Broker> -b httplistener -o AllReportableEntityNames -a 
  mqsireportproperties <Broker> -b httplistener -o HTTPListener -a 
  mqsireportproperties <Broker> -b httplistener -o HTTPSConnector  -a 

  mqsichangeproperties <Broker> -e <EG> -o HTTPSConnector -n sslProtocol -v TLS
  mqsichangeproperties <Broker> -e <EG> -o HTTPSConnector -n explicitlySetPortNumber -v <Port>
  mqsichangeproperties <Broker> -e <EG> -o HTTPSConnector -n clientAuth -v true 
  mqsichangeproperties <Broker> -e <EG> -o HTTPSConnector -n keystoreFile -v <Key Store File>
  mqsichangeproperties <Broker> -e <EG> -o HTTPSConnector -n keystoreType -v JKS
  mqsichangeproperties <Broker> -e <EG> -o HTTPSConnector -n keystorePass -v <password>
  mqsichangeproperties <Broker> -e <EG> -o ComIbmJVMManager -n keystoreFile -v <Key Store File> 
  mqsichangeproperties <Broker> -e <EG> -o ComIbmJVMManager -n keystoreType -v JKS 
  mqsichangeproperties <Broker> -e <EG> -o ComIbmJVMManager -n keystorePass -v brokerKeystore::password 
  mqsichangeproperties <Broker> -e <EG> -o ComIbmJVMManager -n truststoreFile -v <Trust Store File>
  mqsichangeproperties <Broker> -e <EG> -o ComIbmJVMManager -n truststoreType -v JKS
  mqsichangeproperties <Broker> -e <EG> -o ComIbmJVMManager -n truststorePass -v brokerTruststore::password

  mqsireportproperties <Broker> -e <EG> -o HTTPSConnector -r
  ```
  
* Switch between Broker Wide Listener and Embedded Listener
  ```
  mqsichangeproperties MB8BROKER -e exgroup1 -o ExecutionGroup -n httpNodesUseEmbeddedListener -v false
  mqsichangeproperties MB8BROKER -e exgroup1 -o ExecutionGroup -n soapNodesUseEmbeddedListener -v false
  ```
  
* Report Properties
  * Broker Registry Parameters 
  ```
  mqsireportproperties "<Broker> -o BrokerRegistry -r"
  ```
  * All Reportable Entities 
  ```
  mqsireportproperties "<Broker> -e <Execution Group> -o AllReportableEntityNames -r" 
  ```
  * HTTP Listener Properties At Broker Level 
  ```
  mqsireportproperties "<Broker> -b httplistener -o AllReportableEntityNames -r"
  ```
  * HTTP Connector Properties At Execution Group Level 
  ```
  mqsireportproperties "<Broker> -e <ExecutionGroup> -o HTTPConnector -r"
  ```
  * HTTPS Connector Properties At Execution Group Level
  ```
  mqsireportproperties "<Broker> -e <ExecutionGroup> -o HTTPSConnector -r"
  ```
  * JVM Properties 
  ```
  mqsireportproperties "<Broker> -o ComIbmJVMManager -a -e <ExecutionGroup>"
  ```
  * Security Profile Properties 
  ```
  mqsireportproperties "<Broker> -c SecurityProfiles -o <Security Profile Name> -r"
  ```
  * OS Version
  ```
  oslevel -s
  ```

* CPU/Memory Related Commands
  ```
  lparstat 
  lparstat -i 
  prtconf 
  lsconf 
  nmon 
  vmstat -Iwt 2 30 
  iostat -Dl 
  vmstat -s	
  ```
  https://www.ibm.com/developerworks/community/blogs/aixpert/entry/aix_memory_usage_or_who_is_using_the_memory_and_how20?lang=en 
	
* List details of all volume groups with lsvg on AIX
  ```
  lsvg 
  lsvg -li 
  ```
  
* Operating System Logs Viewing the general system error log (AIX) 
  ```
  errpt -a | more 
  ```
  
* Find out Process Listening on a port
  ```
  netstat -Aan | grep <port> 
  First part of the result is socket id. Run following command with socket id 
  rmsock <socket id> tcpcb 
  ```
  
* Maximum number of processes per user AIX
  ```
  lsattr -El sys0
  ```

* Certificate Related Commands
  * List Certificates in Key Store 
  ```
  keytool -list -v -keystore "<keystore file>" 
  ```
  
  * CA Certificate File Location 
  ```
  /root/mqsi/jre16/lib/security/cacerts 
  ```
  
  * Generate Private Key and Key Store 
  ```
  keytool -genkey -alias <alias_name> -keyalg RSA -keystore "/root/mqsi/jre16/lib/security/<Key Store Name>" -keysize 2048
  ```
  
  * Generate CSR 
  ```
  keytool -certreq -alias <alias_name> -keystore "/root/mqsi/jre16/lib/security/cacerts" -file name.csr 
  ```
  
  * Send name.csr to CA for generating the certs. 
	
* Convert p12 format to pem format Key Store and Private key conversion from p12 to pem
  ```
  /root/mqsi/jre16/bin/keytool -v -importkeystore -srckeystore keystore.jks -srcalias client -destkeystore myp12file.p12 -deststoretype PKCS12 
  openssl pkcs12 -in <File_Name>.p12 -out <File_Name>.pem 
  ```

* Import a Certificate in Key Store 
  ```
  /root/mqsi/jre16/bin/keytool -import -alias <alias> -file "<cert file>" -keystore "/root/jre16/lib/security/cacerts" 
  ```

* Delete a Certificate from Key Store 
  ```
  /root/mqsi/jre16/bin/keytool -delete -alias <alias> -keystore "/root/mqsi/jre16/lib/security/cacerts"
  ```

* Catalog DB2 Servers on Desktop
  ```
  CATALOG TCPIP NODE NODENAME REMOTE HOST_DNS SERVER PORT 
  CATALOG DATABASE DBNAME AS DBALIAS AT NODE NODENAME
  ```

* Commands used to request certificates for New test Environment Load balancer
  ```
  /root/mqsi/jre16/bin/keytool -genkey -alias cert_alias -keyalg RSA -keystore keystore.jks -keysize 2048 
  /root/mqsi/jre16/bin/keytool -certreq -alias cert_alias -keystore keystore.jks -file file.csr 
  /root/mqsi/jre16/bin/keytool -v -importkeystore -srckeystore keystore.jks -srcalias src_alias -destkeystore dst_keystore.p12 -deststoretype PKCS12 
  openssl pkcs12 -in keystore.p12 -out private_key.pem
  ```

* Add data source to connect to database from ESQL code on Windows environment.  
[IBM Integration Bus v9](https://www-01.ibm.com/support/knowledgecenter/SSMKHH_9.0.0/com.ibm.etools.mft.doc/ah14442_.htm)  
[IBM Integration Bus v10](http://www-01.ibm.com/support/knowledgecenter/SSMKHH_10.0.0/com.ibm.etools.mft.doc/ah14442_.htm)   
* Auditing and Logging Using Monitoring Events In IBM Integration Bus\Message Broker  
<https://www.ibm.com/developerworks/community/blogs/546b8634-f33d-4ed5-834e-e7411faffc7a/entry/auditing_and_logging_messages_using_events_in_ibm_integration_bus_message_broker>  
* View Monitoring events Via IBM Integration Bus Web UI  
<https://www.ibm.com/developerworks/community/blogs/546b8634-f33d-4ed5-834e-e7411faffc7a/entry/view_monitoring_events_via_ibm_integration_bus_web_ui>
