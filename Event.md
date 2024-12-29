**Event** provides a pub/sub interface to listen for events when a concrete passes through various build stages.

_If you haven't already, refer to [this page][Bootstrap and Usage] to learn how to bootstrap and use container._

> NOTE: Although Events helps to perform additional tasks during build process, in most cases a simple [registration] might be sufficient. It is recommended to use this feature only when some not-so-simple tasks needs to performed when resolving a concrete.

## Before Build Event

This is the first stage in the build process of any concrete. Here, an Event Dispatcher will dispatch a `BeforeBuildEvent`. All listeners registered will accept this event to **_SET/GET/UPDATE_** the concrete's dependencies.

```php
use WeakMap;
use ArrayAccess;
use TheWebSolver\Codegarage\Container\Event\EventType;
use TheWebSolver\Codegarage\Container\Event\BeforeBuildEvent;

function weakMapProviderEventListener(BeforeBuildEvent $e): void {
    $e->setParam(name: 'stack', value: new WeakMap());
}

interface Accessible {
	public function getStack(): ArrayAccess;
}

class Access implements Accessible {
    public function __construct(private ArrayAccess $stack) {}

    public function getStack(): ArrayAccess {
        return $this->stack;
    }
}

$app->when(EventType::BeforeBuild)
    ->for(Access::class)
    ->listenTo(weakMapProviderEventListener(...));

$app->get(Access::class)->getStack() instanceof WeakMap; // true.

// Or, when classname is aliased, alias can be used instead:
$app->setAlias(Access::class, 'arrayValues');

$app->when(EventType::BeforeBuild)
    ->for('arrayValues')
    ->listenTo(weakMapProviderEventListener(...));

$app->get('arrayValues')->getStack() instanceof WeakMap; // true.

// Or, when classname or its alias is registered to an interface,
// interface (highly recommended) can be used instead:
$app->set(Accessible::class, 'arrayValues');

$app->when(EventType::BeforeBuild)
    ->for(Accessible::class)
    ->listenTo(weakMapProviderEventListener(...));

$app->get(Accessible::class)->getStack() instanceof WeakMap; // true.
```

## Building Event

This is the second stage in the build process of any concrete. Here, an Event Dispatcher will dispatch a `BuildingEvent`. All listeners registered will accept this event to **_REGISTER_** its dependency based on TypeHint and Parameter Name.

> This sounds a lot like [Before Build Event](#before-build-event) but the intention is very different. Here, the parameter name must be unique. Meaning, parameter name never gets repeated in project's any other codes.

> The main use case of Building Event is to resolve some pre-defined dependencies based on the project's configuration.

```php
use TheWebSolver\Codegarage\Container\Data\Binding;
use TheWebSolver\Codegarage\Container\Event\BuildingEvent;

function fixedRateLimiterEventListener(BuildingEvent $e): void {
    $e->setBinding(new Binding(FixedRateLimiter::class));
}

function slidingRateLimiterEventListener(BuildingEvent $e): void {
    $e->setBinding(new Binding(SlidingRateLimiter::class));
}

interface LimiterInterface {
    public function consume(int $noOfTokens = 1): bool
}

class FixedRateLimiter implements LimiterInterface {
    public function consume(int $noOfTokens = 1): bool {
        return !!$this->noOfTokens;
    }
}

class SlidingRateLimiter implements LimiterInterface {
    public function consume(int $noOfTokens = 1): bool {
        return !!$this->noOfTokens;
    }
}
```

### Using Builder Pattern

```php
use TheWebSolver\Codegarage\Container\Event\EventType;

class WebMiddleware {
    public function __construct(public readonly LimiterInterface $webRateLimiter) {}
}

class ApiMiddleware {
    public function __construct(public readonly LimiterInterface $apiRateLimiter) {}
}

$app->when(EventType::Building)
    ->for(LimiterInterface::class, paramName: 'webRateLimiter')
    ->listenTo(fixedRateLimiterEventListener(...));

$app->when(EventType::Building)
    ->for(LimiterInterface::class, paramName: 'apiRateLimiter')
    ->listenTo(slidingRateLimiterEventListener(...));

$app->get(WebMiddleware::class)->webRateLimiter instanceof FixedRateLimiter; // true.
$app->get(ApiMiddleware::class)->apiRateLimiter instanceof SlidingRateLimiter; // true.
```

### Using PHP Attribute

```php
class WebMiddleware {
    public function __construct(
        #[ListenTo('fixedRateLimiterEventListener')]
        public readonly LimiterInterface $webRateLimiter
    ) {}
}

class ApiMiddleware {
    public function __construct(
        #[ListenTo('slidingRateLimiterEventListener')]
        public readonly LimiterInterface $apiRateLimiter
    ) {}
}

// Event Listener will get registered automatically from PHP Attributes.
$app->get(WebMiddleware::class)->webRateLimiter instanceof FixedRateLimiter; // true.
$app->get(ApiMiddleware::class)->apiRateLimiter instanceof SlidingRateLimiter; // true.
```

[registration]: https://github.com/TheWebSolver/container/wiki/Bootstrap-and-Usage#setters
[Bootstrap and Usage]: https://github.com/TheWebSolver/container/wiki/Bootstrap-and-Usage
