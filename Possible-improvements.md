* Instead of sending 500 every time a callback returns an error, an ErrorHandler object can be created which can return a more appropriate status code instead of a more generic 500.

* A library handling configuration variables needs to be integrated into the project so as to better manage the config resources. This would mean variables like server port, MongoDb connection url and port and google finance API can all be moved to the configuration file and can be easily managed from a single place. This would also mean that we can have different configuration files for different environments (dev, prod).

* Logging library for better logging.

* Integration tests for checking the behaviour of the REST Endpoints (this would be a lot easier if we have different configurations based on different environments, see point 2 above).

* Right now any call to any type of findModelById method doesn't actually check if the model was found or not. This is something which should be done and is an improvement over the current implementation.

* A better way of modelling relationships. Instead of the portfolio referring trades objects, a better structure would be for the portfolio to instead refer to stock objects. This would mean lesser amount of data is transferred to client when fetching the entire portfolio.  