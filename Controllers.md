Controllers are inherited from Phroper/Controller class.

Custom controllers have to be defined in Controllers namespace, and the requests to `/api/:controller/` url will be redirected to the specified controller, for example a request to /api/auth/login will be handled by the Auth.php file in the Controllers namespace. Controller has an internal router and can redirect all incoming request by sub-urls and request methods.

The registerJsonHandler($url, $handler= null, $method = 'GET', $priority = 0) and registerHandler($url, $handler= null, $method = 'GET', $priority = 0) functions will register a handler to controller's inter, that redirects all matching sub-urls tos the specified handler. If the handler is null, then tries to redirect it to a handler function of the controller object, which has the same name as the url parameter. The return value of the handler function will be formatted as json and printed as response.

