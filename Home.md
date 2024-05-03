## System overview

The application is intended to serve as a demonstration project that the client can use to show potential benefits of their system and the possibilities it enables for potential customers. The functionality will consist of authentication via the Yggio API and, depending on the role of the logged-in user, different views will be presented. The roles a user can have are: tenant, property manager, and property owner. A tenant will be presented with graphs and data from the sensors in their apartment, a property manager will be able to operate and configure sensors for the property, and a property owner will be able to aggregate the data collected by the sensors to generate a report on key values to facilitate potential ESG reporting.

**Production**: https://iot-esg-app.vercel.app

**Staging**: https://iot-esg-app-staging.vercel.app

## Dependency on Yggio API and correct config

The app is designed to integrate with Yggio's API, enabling communication and data transfer between the app and Yggio's platform. To use the app, access to Yggio's API, a client ID, and a client secret provided by Yggio are required. A basicCredentialsSet-ID from Yggio is also necessary for real-time updates via MQTT.

The app is designed to work with a specific organizational structure within Yggio. It is assumed that there is an organization containing one or more properties. These properties are represented as "Subunits" in Yggio's system. Each property can, in turn, contain additional Subunits representing individual apartments/offices within the property.

For the app to function correctly, each user must have an Yggio account and belong to a specific user group within Yggio. These user groups have predefined names: "tenant," "owner," or "manager." Depending on which user group a user belongs to, they will have access to different functions and permissions within the app.

It is important to note that the app is dependent on the correct configuration and settings within the Yggio platform to function as intended. This includes ensuring that the organizational structure is properly set up with properties and apartments/offices as Subunits and that users are correctly assigned to the corresponding user groups.

Yggio Docs: https://staging.yggio.net/docs/ 

Yggio Swagger: https://staging.yggio.net/swagger/ 