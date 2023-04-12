# Design Criteria: SAP BTP Subaccount

## Generic Design Criteria SAP BTP Subaccount
* Each subaccount runs in exactly one region (data center) and one environment.
* Combine multiple applications in a single BTP Subaccount only if they have similar requirements on the identity level (users, groups, identity providers, roles, trust configuration, branding
* Connections to on-premise systems must be made separately for each subaccount, which also means more work for your Cloud Administration Team. However, it might be easier for you to shut down all integration paths for a project if you've maintained them all in one subaccount. This also lets you control which application uses which on-premise connections.
* If your S/4HANA tenants need to be segregated for legal or regulatory reasons ( e.g. for the segregation of subsidiaries of a company), then you should use different subaccounts for their extensions.
* If the DevOps or operations teams for applications within one subaccount are completely separate, you should consider creating separate subaccounts for them for better maintainability.

## Application Development Design Criteria for SAP BTP Subaccount
* Think of a subaccount as a tenant: Data access and data visibility segregation is done on subaccount level, not on application or Cloud Foundry space level. Keep in mind that services that are consumed by every app within a subaccount will gather messages from all of these services. If those should not be visible across applications, you need to create different subaccounts.
* You can monitor the consumption of resources in your global account only per subaccount, directory, or Cloud Foundry space. Not per application. To monitor the resources consumed by a specific project, department, or application, create a dedicated subaccount, directory, or space for them.
* In general, SAP recommends that you create different subaccounts for a staged development environment, as shown below. This allows for dedicated user management between the different stages, as well as for dedicated data management in elastic services, such as SAP IoT Application Enablement.

## Links related to SAP BTP Subaccount
* [Using Subaccounts to Create a Staged Development Environment](https://help.sap.com/docs/btp/best-practices/using-subaccounts-to-create-staged-development-environment)