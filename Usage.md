## Bootstrap

In the project's bootstrap file, initialize the container.

```php
use WeakMap;
use TheWebSolver\Codegarage\Container\Container;

$app = new Container();

// Or, initialize a singleton instance.
$app = Container::boot();

// To get an an instance, simply provide the classname to be resolved.
$resolved = $app->get(WeakMap::class);
$resolved instanceof WeakMap; // true.
```

## Setters

### Set/Bind Entry

In OOP, if a project follows any kind of design pattern/principle, then there is bound to have an interface for a feature (_Repository, Payment Method, etc_). In such scenario, there must be a concrete class that implements the interface. Container makes it easier to set an entry based on interface name but resolve a concrete class that implements same entry interface.

> For most of the examples, `ArrayAccess` will be used as an interface and `WeakMap` will be used as a concrete implementation of that interface.

Once the container _($app)_ is initialized, register entry to the container like so:

```php
use WeakMap;
use ArrayAccess;

// Using method call.
$app->set(ArrayAccess::class, WeakMap::class);

// Using as an array.
$app[ArrayAccess::class] = WeakMap::class;

// In either case, registration can be verified by using "ContainerInterface::has()` method:
$app->has(ArrayAccess::class); // true.
```

### Set/Bind Entry As Singleton

When an entry is to be resolved as a singleton for the application's request lifecycle, register entry to the container like so:

```php
use WeakMap;
use ArrayAccess;

$app->setShared(ArrayAccess::class, WeakMap::class);

// After an entry is resolved the first time using ContainerInterface::get(), it can be verified whether it is singleton or not:
$app->isInstance(ArrayAccess::class); // true.
```

### Set/Bind Instance As Singleton

If an already instantiated object is to be shared for the application's request lifecycle, register instance to the container like so:

```php
use WeakMap;
use ArrayAccess;

$instance = new WeakMap();

$shared = $app->setInstance(ArrayAccess::class, $instance);

$app->isInstance(ArrayAccess::class); // true.
$instance === $shared; // true;

// Classname itself or any arbitrary literal string can be used as an entry/id as per project's requirement.
$app->setInstance('anotherWeakMap', $instance);
$app->isInstance('anotherWeakMap'); // true.

// Or
$app->setInstance(WeakMap::class, $instance);
$app->isInstance(WeakMap::class); // true.
```

## Getters

Once entry is bound to the container, the value can be resolved using the same entry.

### Instantiate object

```php
use WeakMap;
use ArrayObject;
use ArrayAccess;

// Using method call.
$app->get(ArrayAccess::class) instanceof WeakMap; // true.

// Using as an array.
$app[ArrayAccess::class] instanceof WeakMap; // true.

// If the entry class constructor has any dependency, then those can be auto-wired as second argument of "Container::get()" method as an associative array of parameter name and its value.
$arrayObject = $app->get(ArrayObject::class, args: ['array' => [1,2,3]]);
$arrayObject->getArrayCopy() === [1,2,3]; // true.
```

### Instantiate & invoke method

When a class method has dependencies, it can be resolved by directly invoking the method call.

```php
use ArrayObject;

class AboutUsTemplate {
    public function render(): void {
        echo 'Hello from About Us Page.';
    }
}

class Controller {
    public function renderAboutUsPage(AboutUsTemplate $engine): void {
        $engine->render();
    }
}

// Method call performs following actions:
// 1. Instantiates the Controller class
// 2. Invokes renderAboutUsPage method
// 3. Instantiates AboutUsTemplate, &
// 4. Echoes the template content.
$app->call(Controller::class, methodName: 'renderAboutUsPage');

// Although not needed (or barely needed as per project's requirement), an
// instantiated object can also be invoked using "$app::call()" method.
// If an instantiated object's method is to be invoked:
$app->setInstance(ArrayObject::class, new ArrayObject([1,2,3]));

// When value needs to be updated.
$app->call($app->get(ArrayObject::class)->append(...), args: ['value' => 4]);
// Or, setting directly without container overhead.
$app->get(ArrayObject::class)->append(4);

// When value needs to be retrieved.
$app->call($app->get(ArrayObject::class)->getArrayCopy(...)) === [1,2,3,4]; // true.
$app->call($app->get(ArrayObject::class)->count(...)) === 4; // true.
// Or, getting directly without container overhead.
$app->get(ArrayObject::class)->getArrayCopy() === [1,2,3,4]; // true.
$app->get(ArrayObject::class)->count();
```
