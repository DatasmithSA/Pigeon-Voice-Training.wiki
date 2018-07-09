In order to demonstrate the process of developing Pigeon Agents, we will create a demo database containing picking data which will act as the database of a WMS. The diagram below depicts the database schema for this database.

[[/images/demo/Pigeon-Voice-Demo-Database-Schema.png]]

* **User:** this table will store all the users that can login via the Voice Application. The Pigeon login agent will be responsible for querying this table on a login request to check if a user with the given Username (Operator ID) and Password exists in this table.
  - **UserId (uniqueidentifier):** a unique surrogate key that is only used by the agents to identify records in this table.
  - **Username (varchar):** a unique identifier for a user in this table. It must correspond to the Operator ID set in Voice Console which will be sent with every request from the Voice Application on the device.
  - **Password (varchar):** the password for the user which will be captured on the Voice Application at the password prompt.
  - **LoggedIn (bit):** a boolean flag to that is set to true when the a user (operator) logs in and set to false and a user logs off. This of happens on the login and log off Pigeon Voice Agents.
  - **DateCreated:** the date and time when the user record was created.
* **PickList:** this table will store header for a pick list. There will be pick items in a separate table associated to a pick list.
  - **PickListId (unique identifier):** a unique surrogate key that is only used by the agents to identify records in this table.
  - **PickListNumber (int):** a unique integer that is used to identify a pick list. Once the Voice Application downloads the pick list to the device, it will use this pick list number to query the items for the pick list.
  - **Picked (bit):** the boolean flag to indicate whether all items for this pick list have been picked. This flag will be set to true when the last item for the lis has been picked. Pick lists with this flag set to true will not be available to the Voice Application when trying to download a new pick list i.e. assignment.
  - **DateCreated:** the date and time when the user record was created.