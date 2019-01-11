The "Fabric Topology" page contains a hierarchical view of the DXL fabric (comprised of one or more brokers).

![](images/fabrictopology.png)

The fabric topology page is broken into three distinct sections which are detailed below.

### Fabric Hierarchy

The "Fabric Hierarchy" portion (upper-left) of the fabric topology page contains the brokers that comprise the DXL fabric. The hierarchy updates dynamically, visually displaying how brokers are currently bridged within the fabric. Brokers that are children within the hierarchy have established a connection ("bridged") to their direct parent.

### Broker Information

The "Broker Information" portion (upper-right) contains details about the broker that is currently selected within the hierarchy. This information includes general broker information (IP address, port, etc.) as well as information related to the brokers it is currently connected ("bridged") to.

### Local Services

The "Local Services" portion (lower-right) contains details about the DXL services that are currently connected to the broker that is selected within the hierarchy. This information includes the request topics associated with the service, the last time the service registered with the broker, etc.

