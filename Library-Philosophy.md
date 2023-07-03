## Modularity

This library is build with _extensibility_ and _modularity_ in mind.
Therefore, it is possible to consume only parts of the library, depending on the use case at hand.

### Core API

The most basic module, which is the bare minimum any application could use,
is [the `java-core-api` module](https://github.com/SAP/btp-environment-variable-access/tree/main/api-parent/core-api).
It
contains [the `ServiceBinding` interface](https://github.com/SAP/btp-environment-variable-access/blob/main/api-parent/core-api/src/main/java/com/sap/cloud/environment/servicebinding/api/ServiceBinding.java),
which is what this library is all about.
Additionally, the module also ships a default implementation of the
interface ([the `DefaultServiceBinding` class](https://github.com/SAP/btp-environment-variable-access/blob/main/api-parent/core-api/src/main/java/com/sap/cloud/environment/servicebinding/api/DefaultServiceBinding.java)),
as well as some more fundamental classes.

### Access API

[The `java-access-api` module](https://github.com/SAP/btp-environment-variable-access/tree/main/api-parent/access-api)
builds on top of the core API.
It
contains [the `ServiceBindingAccessor` interface](https://github.com/SAP/btp-environment-variable-access/blob/main/api-parent/access-api/src/main/java/com/sap/cloud/environment/servicebinding/api/ServiceBindingAccessor.java),
which defines the API for retrieving `ServiceBinding` instances from the environment.

The most noteworthy implementation next to the `ServiceBindingAccessor` interface
is [the `DefaultServiceBindingAccessor` class](https://github.com/SAP/btp-environment-variable-access/blob/main/api-parent/access-api/src/main/java/com/sap/cloud/environment/servicebinding/api/DefaultServiceBindingAccessor.java).
This class serves as a static, always accessible singleton-like entry point to retrieve a `ServiceBindingAccessor`
instance.
Under the hood, it uses the service locator pattern to find available implementations of the `ServiceBindingAccessor`
interface on the class path and combines them
using [the `ServiceBindingMerger`](https://github.com/SAP/btp-environment-variable-access/blob/main/api-parent/access-api/src/main/java/com/sap/cloud/environment/servicebinding/api/ServiceBindingMerger.java).
This way, it combines the results of all available `SerivceBindingAccessor` implementations, which is how multiple
runtime environments can work together.

**Applications and libraries are requested to use this implementation as a FALLBACK only.**

Please find more guidance about best practices and recommendations in the [Best Practices](#best-practices) section.

### Consumption API

[The `java-consumption-api` module](https://github.com/SAP/btp-environment-variable-access/tree/main/api-parent/consumption-api)
also builds on top of the core API.
It provides type-safe abstractions over the `ServiceBinding` that can be used to read data from a given `ServiceBinding`
in more complex scenarios.

## Extensibility

The Service Binding Library comes with out-of-the-box support
for [Cloud Foundry](https://help.sap.com/docs/btp/sap-business-technology-platform/cloud-foundry-environment)
and K8s (e.g. [SAP Kyma](https://help.sap.com/docs/btp/sap-business-technology-platform/kyma-environment)) in
combination with the [SAP BTP Service Operator](https://github.com/SAP/sap-btp-service-operator) runtime environments.

However, the library is designed to be extensible, so that support for additional runtime environments can be added
easily by adding new implementations of the `ServiceBindingAccessor` interface.
These implementations should follow the same principals as the existing ones, which can be summarized as follows:

* Be lenient. Anticipate that the implementation might be called for a runtime environment that it does not support.
  In this case, the implementation should return an empty `ServiceBinding` list. Refrain from throwing exceptions if
  possible.
* Focus on one specific type of service binding per implementation.
* Expose the implementation via [the _service locator
  pattern_](https://xperti.io/blogs/understanding-java-service-loader/) if it should be picked up by
  the `DefaultServiceBindingAccessor` (
  and [the `ServiceBindingAccessor#getInstancesViaServiceLoader()`](https://github.com/SAP/btp-environment-variable-access/blob/main/api-parent/access-api/src/main/java/com/sap/cloud/environment/servicebinding/api/ServiceBindingAccessor.java#L22-L50))
  implementation by default.