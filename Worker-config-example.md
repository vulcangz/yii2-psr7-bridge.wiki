Worker example
-----

A worker example for dotplant2 （based on Yii2 framework）:

```php
#!/usr/bin/env php
<?php

use Spiral\Goridge\SocketRelay;
use Spiral\Debug;

ini_set('display_errors', 'stderr');

// Set your normal YII_ definitions
defined('YII_DEBUG') or define('YII_DEBUG', true);
defined('YII_ENV') or define('YII_ENV', 'dev');

// Load your vendor dependencies and Yii2 autoloader
require_once 'vendor/autoload.php';
require_once 'vendor/yiisoft/yii2/Yii.php';

// Roadrunner relay and PSR7 object
$relay = new \Spiral\Goridge\StreamRelay(STDIN, STDOUT);
$worker = new Spiral\RoadRunner\Worker($relay);

$psr7 = new \Spiral\RoadRunner\PSR7Client(new \Spiral\RoadRunner\Worker($relay));

// Load your configuration file
$config = require_once 'config/web.php';

$application = (new \yii\Psr7\web\Application($config));

// rr debug
$dumper = new Debug\Dumper();
$dumper->setRenderer(Debug\Dumper::ERROR_LOG, new Debug\Renderer\ConsoleRenderer());

// Handle each request in a loop
while ($request = $psr7->acceptRequest()) {
    try {
        $_GET = $request->getQueryParams();
        $_POST = $request->getParsedBody();
        
        // Without a PSR-15 dispatcher
        $response = $application->handle($request);
        
        $dumper->dump($request->getUri(), Debug\Dumper::ERROR_LOG);
        
        $psr7->respond($response);
        
    } catch (\Throwable $e) {
        // \yii\Psr7\web\ErrorHandler should handle any exceptions
        // however you should implement your custom error handler should anything slip past.
        $psr7->getWorker()->error((string)$e);
    }

    // Workers will steadily grow in memory with each request until PHP memory_limit is reached, resulting in a worker crash.
    // With RoadRunner, you can tell the worker to shutdown if it approaches 10% of the maximum memory limit, allowing you to achieve better uptime.
    if ($application->clean()) {
        $psr7->getWorker()->stop();
        return;
    }
}
```

### References

- [charlesportwoodii/yii2-app-basic-psr7](https://github.com/charlesportwoodii/yii2-app-basic-psr7).
- [Symfony Framework Integration](https://roadrunner.dev/docs/integrations-symfony).
- [Is Yii 2.x Supported? #78](https://github.com/spiral/roadrunner/issues/78).

For more information, check the offical [RoadRunner Documentation](https://roadrunner.dev/docs).