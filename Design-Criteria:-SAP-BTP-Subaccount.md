# Design Criteria: SAP BTP Subaccount

## Generic Design Criteria SAP BTP Subaccount
* Each subaccount runs in exactly one region (data center) and one environment.
* Combine multiple applications in a single BTP Subaccount only if they have similar requirements on the identity level (users, groups, identity providers, roles, trust configuration, branding
* Connections to on-premise systems must be made separately for each subaccount, which also means more work for your Cloud Administration Team. However, it might be easier for you to shut down all integration paths for a project if you've maintained them all in one subaccount. This also lets you control which application uses which on-premise connections.
* If your S/4HANA tenants need to be segregated for legal or regulatory reasons ( e.g. for the segregation of subsidiaries of a company), then you should use different subaccounts for their extensions.
* If the DevOps or operations teams for applications within one subaccount are completely separate, you should consider creating separate subaccounts for them for better maintainability.

## Application Development Design Criteria for SAP BTP Subaccount

## Links related to SAP BTP Subaccount
* [Using Subaccounts to Create a Staged Development Environment](https://help.sap.com/docs/btp/best-practices/using-subaccounts-to-create-staged-development-environment)