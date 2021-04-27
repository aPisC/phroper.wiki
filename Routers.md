Routers are inherited from Phroper/Router base class. In the background a priorized list of handler functions are stored, that are called in decreasing order. Each handler is able to call the next in the list if not able to handle the incoming request.

### addHandler($handler, $priority=0)
Handler functions are registered with the `addHandler` function. The handler can be a function, an another Router, or any other class, that has a `run` method. The handler / run function will be called with 2 argument, the first is an associated array collecting the parameters from the url processing, the second is a function that will hall the next handler in the queue. If the next function is not called, the router assumes that the request is served, and finshes the execution.
