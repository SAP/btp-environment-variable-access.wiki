## Service Binding

A _Service Binding_ is a set of (secret) key-value properties that can be used by applications to establish communication with external systems, such as a Database, an event bus, or a RESTful service.

The [`ServiceBinding` interface](https://github.com/SAP/btp-environment-variable-access/blob/main/api-parent/core-api/src/main/java/com/sap/cloud/environment/servicebinding/api/ServiceBinding.java) is an **immutable** representation of the above mentioned concept.
It allows accessing arbitrary properties using a `String` key.
Additionally, it provides convenience getter for commonly used properties, such as the name of the service, tags associated with the Service Binding, and the credentials needed for accessing the remote service.

