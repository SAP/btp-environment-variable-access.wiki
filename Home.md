## Overview

The SAP BTP Environment Variable Access Library for Java (also referred to as the _"Service Binding Library"_) provides a standardized, platform-agnostic representation of a _[Service Binding](https://github.com/SAP/btp-environment-variable-access/wiki/Fundamentals#service-binding)_.
Additionally, it also defines an equally agnostic way of getting access to Service Bindings that are available to the application.

Its main purpose is to relieve **library and framework developers** from inventing their own Service Binding abstraction and the corresponding logic of loading those from the environment.

This library is **not meant** to be used by application developers directly in most cases.
Instead, applications should leverage libraries and frameworks (such as the [SAP Cloud SDK for Java](https://sap.github.io/cloud-sdk/docs/java/overview-cloud-sdk-for-java) or [SAP CAP](https://cap.cloud.sap/docs/java/)) that are already built on-top of this library.

## Supported Environments

The Service Binding Library is structured in a way that implementing support for a specific environment should be a straight-forward task.
Thus, users are enabled and encouraged to support their own environments, in case there is no default implementation.

Currently, following platforms are supported natively by the Service Binding Library: 

1. [Cloud Foundry on the SAP Business Technology Platform](https://help.sap.com/docs/btp/sap-business-technology-platform/cloud-foundry-environment)
2. K8s (e.g. [SAP Kyma](https://help.sap.com/docs/btp/sap-business-technology-platform/kyma-environment)) in combination with the [SAP BTP Service Operator](https://github.com/SAP/sap-btp-service-operator)

These environments are **not** mutually exclusive.

In other words: Applications can be deployed in either of those environments without any code changes.

## Further Reading

1. [Fundamental Concepts](https://github.com/SAP/btp-environment-variable-access/wiki/Fundamentals)
2. [Library Philosophy](https://github.com/SAP/btp-environment-variable-access/wiki/Library-Philosophy)
3. [Best Practices](https://github.com/SAP/btp-environment-variable-access/wiki/Library-Philosophy#best-practices)

