These endpoints return information about the types of data that can make up the event.

#### Beacon Types

- Method: GET

- URL: {baseUrl}/masterTables/v1/**beaconTypes**

- Returns list of elements (id, name)
  
  ```json
  [
      {
          "id": 1,
          "name": "Vehicle"
      },
      {
          "id": 2,
          "name": "Mobile"
      }
  ]
  ```

#### Event Types

- Method: GET

- URL: {baseUrl}/masterTables/v1/**eventTypes**

- Returns list of elements (id, name)
  
  ```json
  [
      {
          "id": 1,
          "name": "VAC en camino"
      },
      {
          "id": 2,
          "name": "VAC en intervención"
      },
      {
          "id": 3,
          "name": "VAC intervención finalizada"
      }
  ]
  ```
