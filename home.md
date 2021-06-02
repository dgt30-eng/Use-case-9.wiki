**Use Case 9** is dedicated to information related to the ubication of towing trucks in real time.

It is an interface to receive the information sent by the different towing truck operators with the dynamic geopositioning information of the vehicle and the states during the rescue operation. This information will be processed and informative events will be generated that will be published by the outbox, so that third parties that connect and can provide the information to their users.

All requests made to the API must be sent to the following URL (URL base):

> https://use-case-9-dev.cmobility30.es:8443

## Publication

This use case has a REST API for the publication (sending) of the data by the companies that request it. Details of this can be found in the following sections:

- General details for making a request:

> [General · (cmobility30.es)](https://gitlab.cmobility30.es/dgt3.0_eng/general/-/wikis/home)

- The details of the master tables and data that can compose the event:

> [Master Tables](publicacion/Master-Tables)

- The structure of the event can be seen here:

> [Event](publicacion/Event)

## Consumption

The data received as "Intervention" event type by this use case will be published as static events through the outbox.

Information regarding this platform can be found [here](https://gitlab.cmobility30.es/dgt3.0_eng/caso-de-uso-4)

**Note:** *The information that is being published in the development environment is a simulation with non-real information that changes throughout the day, so that the consumer interface can be tested.*
