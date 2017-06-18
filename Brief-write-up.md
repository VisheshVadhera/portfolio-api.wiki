Following design decisions were made:

* Project Structure:

```
/server
 - /api: Contains the model specific directories
   - model1/index.js - Contains the REST Routes related to model1.
   - model1/model1.controller.js - Contains the methods which get called whenever a REST endpoint is hit.
   - model1/model1.model.js - Contains the Schema definition for creating mongoose models.
   - model1/model1.preconditions.js - Contains methods which check preconditions before an http request is routed to methods in the controller files.
```

*  Models:

```
Stock: name, symbol, createdAt.
Trade: tradeType, count, price, createdAt, stock (reference to the stock id).
Portfolio: name, trades (Reference to the trade ids)
```
Relationship between the models:
```
Trade to Stock is a one to one relationship.
Trade to Portfolio is many to one relationship.
```

* Since a _POST_ request has data sent by the user which needs to be stored on the backend, it is important to check for preconditions before handing over the control to the controllers. This is being done in the `portfolio.preconditions.js` file which has methods to check for preconditions. If any of the preconditions fail then a `422` status code is sent back to the user with appropriate error message.

* For an error returned by any of the callbacks inside the controllers, a `500` status code is sent back to the user with appropriate error message. This is because there can be multiple reasons of error being sent back by the callback (entity not found, database connection error etc).