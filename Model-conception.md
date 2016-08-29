Model in MVC architecture is an abstract representation of some data (e.g. user, blog post, invoice). One of the best MVC conceptions is to keep all the business logic as model methods.

### Sample model
This model represents a User in the system:

````
class UserModel extends Model{
    public $id;
    public $nickname;
    public $email;
    
    public function setEmail($newEmail){
        if(filter_var($newEmail, FILTER_VALIDATE_EMAIL)){
            $this->email = $newEmail;
            return true;
        }
        
        return false;
    }
}
````

### Model CRUD
CRUD is an acronym for: Create, Retreive, Update, Delete. Four operations that can be performed over a sample model. Megumin comes with ModelFactory concept to realise these actions, but in fact you will have to create your own implementation.

Refer to ModelFactory-related articles in this Wiki.

### Model import/export
Every model should be a subclass of _Model_ class. Then you will be able to filter them from Controllers and other classes and you will get access to methods allowing you to simply convert them between Model objects and associative arrays.

````
// Convert model to array
$x = (new UserModel())->toAssoc();

// Load fields from array (only coexisting fields in both Model and associative array will be copied)
$y = new UserModel();
$y->fromAssoc($x);
````