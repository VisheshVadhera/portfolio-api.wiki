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

* Models:

```
Stock: name, symbol, createdAt.
Trade: tradeType, count, price, createdAt, stock (reference to the stock id).
Portfolio: name, trades (Reference to the trade ids)
```
Relationship between the models:
* ___Trade___ to ___Stock___ is a one to one relationship.
* ___Trade___ to ___Portfolio___ is many to one relationship. 



 
