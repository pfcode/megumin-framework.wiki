Controllers (in the MVC architecture) are used to handle user's actions, do some work on Models (which should contain business logic) and present results of it using Views. 

Consider using different controllers for subpages that differ with their purposes - e.g. LoginController, PostEditController, PostViewController and so..

**Tip**: A good way is to use one file per class. Do not write one file that contains more than one class, it does not look good ;)

### SampleController
This controller will do nothing but dump some Dispatcher parameters.

````
class SampleController extends Controller{
    public function execute(){
        $this->view = new ScopeDebugView();

        $this->view->setScope(array(
            "args" => $this->args,
            "pattern" => Dispatcher::getMatchedPattern()
        ));

        $this->view->display();
    }
}
````

### Controller permissions
If you want to deny access for some users in controller, you should override _hasPermission_ method that always returns _true_ by default. Returning _false_ will result with displaying JSON-encoded error message. You should present results to user by yourself here (consider using Dispatcher::executeController() with single controller to display error messages).

````
class SampleController extends Controller{
    protected function hasPermission(){
        return time() % 10 > 0; // :D
    }

// ...
````

### JSON-encoded output
There is a quick way to output controllers results (or errors) without need to use any View. Simply, call the outputJSON or errorJSON methods to respond with unified response schema. 

````
// {"var": "val"}
$this->outputJSON(array("var" => "val"));

// {"status": "error", "message": "Hello", "params": { "param": "value" }, "time": 123456789}
$this->errorJSON("Hello", array("param" => "value"));
````

**Note** Script will die after executing outputJSON / errorJSON methods. They are also cleaning buffer by ``ob_clean();``