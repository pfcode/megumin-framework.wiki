Dispatcher is a routing class. Its purpose is to determine which controller (or middleware) should be executed by parsing URL patterns, GET and POST parameters.

### Create URL mappings
Dispatcher is able to parsing friendly URLs without Apache/Nginx rewrites by default. You will have to set in your webserver that when no static file is found on your webroot, index.php should be called despite of displaying 404 page by itself.

Mapping table will be defined in our example in the _/index.php_ file, just before explosion:

````
// ***

// Specify namespace that your controllers belongs to 
Dispatcher::setControllersNamespace(__NAMESPACE__);

// Set URL patterns
Dispatcher::setUrlPatterns(array(
    "/test/{id}" => SampleController::class,
    "/test" => SampleController::class,
    "/" => SampleController::class
));

// Perform routing and execute proper controller
Dispatcher::explosion();
````

**Note**: Priority of the rules is very important. When you put _"/" => ..._ rule as the primary one, all the rules below will be ignored.

When no mattern is matching request URI, Dispatcher will try to execute controller specified in _controller_ GET variable.

**Note**: _"/"_ rule is overriding all the requests, and selection of controller by GET variable will also be omitted.

### Controller fallback
When no controller is resolved by friendly URL patterns and no "controller" GET variable is passed to Dispatcher, script will die with the message like ``Dispatcher: Failed to execute fallback controller``. But, you can set fallback controllers for situations when routing is failed or no controller is found (when "controller" GET variable is passed, but there is no such controller).

````
// Set controllers that should be called when routing fails
Dispatcher::setFallbackControllers(NotFoundController::class, NotSpecifiedController::class);
````

### Page redirections
When you want to redirect user to a different location, please do not use ``header('Location: ...');``` function, but call the Dispatcher::redirect() method.


### Generating links
In order to keep your code clean, you should refer to Dispatcher::getLink() method. It will take care of URL creation. You can specifiy friendly URL "blocks", GET parameters and choose whether link should be relative to "/" or prepend your domain name to it.

````
// /test/12?param=value
echo Dispatcher::getLink(array("test", 12), array("param" => "value"), false);

// Specify absolute domain name to be prepended
Dispatcher::setBaseURL("http://example.com");

// http://example.com/test
echo Dispatcher::getLink("test", false, true);

// You can also use alias for redirection
Dispatcher::redirectLink("test", false, false);

````