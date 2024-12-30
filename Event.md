**Event** provides a pub/sub interface to listen for events when a concrete passes through various build stages.

_If you haven't already, refer to [this page][Bootstrap and Usage] to learn how to bootstrap and use container._

> NOTE: Although Events helps to perform additional tasks during build process, in most cases a simple [registration] might be sufficient. It is recommended to use this feature only when some not-so-simple tasks needs to performed when resolving a concrete.

## Event Manager

By default, an Event Manager dispatches events for all build stages defined in `EventType` enum. To disable event dispatcher for any event type, an instance of EventManager for that stage disabled may be provided when instantiating a container.

- Event Dispatcher set as `false` will never listen for that EventType.
- Event Dispatcher for each EventType can only be set once.

```php
use TheWebSolver\Codegarage\Container\Container;
use TheWebSolver\Codegarage\Container\Event\Manager\EventManager;

$eventManager = new EventManager();

// Prevent listening for event listeners during build stage.
$eventManager->setDispatcher(false, EventType::Building);

$app = new Container(eventManager: $eventManager);

// Set the above instantiated Container as a singleton instance.
// However, if `Container::boot()` is already invoked before,
// "$app" won't be set as singleton is already instantiated.
Container::use($app);

Container::boot() === $app; // true. Container with "EventType::Building" disabled.
```

## Before Build Event

This is the first stage in the build process of any concrete. Here, an Event Dispatcher will dispatch a `BeforeBuildEvent`. All listeners registered will accept this event to **_SET/GET/UPDATE_** the concrete's dependency based on _Parameter Name_.

```php
use WeakMap;
use ArrayAccess;
use TheWebSolver\Codegarage\Container\Event\EventType;
use TheWebSolver\Codegarage\Container\Event\BeforeBuildEvent;

function weakMapProviderEventListener(BeforeBuildEvent $e): void {
    // Although not required to verify the entry, doing so will help scope the resolved dependency
    // if/when this event listener is registered for other concretes with the same Parameter Name.
    // Here, event'll be scoped for Access class, its alias or an interface it is registered to.
    // It is entirely possible and NOT RECOMMENDED to perform such checks in event listeners.
    $shouldListenForEntry = match ($e->getEntry()) {
        Access::class, 'arrayValues', Accessible::class => true,
        default                                         => false,
    };

    if ($shouldListenForEntry) {
        $e->setParam(name: 'stack', value: new WeakMap());
    }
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

This is the second stage in the build process of any concrete. Here, an Event Dispatcher will dispatch a `BuildingEvent`. All listeners registered will accept this event to **_REGISTER_** its dependency based on _Parameter TypeHint_ and _Parameter Name._

> This sounds a lot like [Before Build Event](#before-build-event) but the intention is very different. Here, both Parameter Name and its TypeHint is used as an entry instead of the concrete classname that accepts the Parameter.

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
        $hasLimitReached = // ...Compute rate limit based on fixed window policy with "$noOfTokens".

        return $hasLimitReached;
    }
}

class SlidingRateLimiter implements LimiterInterface {
    public function consume(int $noOfTokens = 1): bool {
        $hasLimitReached = // ...Compute rate limit based on sliding window policy with "$noOfTokens".

        return $hasLimitReached;
    }
}
```

### Using Builder Pattern

This is useful for developers who need to depend on config and/or some set standards.

Lets say project's Rate Limiter is configured in such a way that:
- Project has a Config class that resolves Rate Limiters based on **$id** and **$policy**.
  - See: `RateLimiterConfig`
- The Parameter Name for Rate Limiters must end with **RateLimiter**.
  - See: `$web1MinuteRateLimiter` and `$apiRateLimiter` accepted by `WebMiddleware` and `ApiMiddleware`

```php
use TheWebSolver\Codegarage\Container\Container;
use TheWebSolver\Codegarage\Container\Event\EventType;

final class RateLimiterConfig {
    public function __construct(private Container $app) {}

    public function register(string $id, string $policy): void {
        $entry         = trim($id); // ...Perform transformation as needed.
        $paramName     = "{$entry}RateLimiter";
        $eventListener = 'fixed' === $policy
            ? fixedRateLimiterEventListener(...)
            : slidingRateLimiterEventListener(...)

        $this->app->when(EventType::Building)
            ->for(LimiterInterface::class, $paramName)
            ->listenTo($eventListener);
    }
}

// User registers multiple rate limiters:
$config = $app->get(RateLimiterConfig::class);

$config->register(id: 'web15Seconds', policy: 'fixed');
$config->register(id: 'web1Minute', policy: 'fixed');
$config->register(id: 'api', policy: 'sliding');

// User creates middlewares and add dependencies according to "$id" and "RateLimiter" suffix.
class WebMiddleware {
    public function __construct(public readonly LimiterInterface $web1MinuteRateLimiter) {}
}

class ApiMiddleware {
    public function __construct(public readonly LimiterInterface $apiRateLimiter) {}
}

$app->get(WebMiddleware::class)->web1MinuteRateLimiter instanceof FixedRateLimiter; // true.
$app->get(ApiMiddleware::class)->apiRateLimiter instanceof SlidingRateLimiter; // true.
```

### Using PHP Attribute

This is useful for developers who doesn't need to depend on config and/or some set standards.

```php
use TheWebSolver\Codegarage\Container\Attribute\ListenTo;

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
