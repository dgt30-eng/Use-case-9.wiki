**Use Case 9** is dedicated to information related to the ubication of towing trucks in real time.

All requests made to the API must be sent to the following URL (URL base):

> https://use-case-9-dev.cmobility30.es:8443

## Publication

To **publish** information, a REST API is available:

- General details for making a request:

> [General · (cmobility30.es)](https://gitlab.cmobility30.es/dgt3.0_eng/general/-/wikis/home)

- The details of the master tables and data that can compose the event:

> [Master Tables](publicacion/Master-Tables)

- The structure of the event can be seen here:

> [Event](publicacion/Event)

## Consumption

The data received as "Intervention" event type by this use case will be published as static events through the outbox.

Information regarding this platform can be found [here](https://gitlab.cmobility30.es/dgt3.0_eng/caso-de-uso-4)
