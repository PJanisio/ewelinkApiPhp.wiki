# Technical stuff goes here

Here you can find my thoughts about the class and possibilities to enhance in the future.

Additionally there will be some doubts that [docu](https://coolkit-technologies.github.io/eWeLink-API/#/en/PlatformOverview) doesnt tells off and maybe you can verify this :)

## Project statements

- main branch when commited used to be operative (Till now I made it :))
- enable DEBUG = 1; in Constants to log every API requests with output and parameters to **debug.log**
- branch **websockets** will be not maintened anymore
- index.php is a quasi-test file which helps me to check all methods and it is also a great example

## Structure of project

``` rust
ewelinkApiPhp/
│
├── src/
│   ├── Constants.php
│   ├── Devices.php
│   ├── Home.php
│   ├── HttpClient.php
│   ├── Token.php
│   └── Utils.php
│   └── WebSocketsClient.php
│
├── autoloader.php
└── index.php
```

All classes are located in src directory.

Index.php works as a gateway to API and also as a debug for all available methods.

.json files outputs will be saved by default in project_root. You can define directory in Constants.php

## PHP functions that I`m searching for alternative

Due to fact, that some users can use ajax and parallel processes as async function in node.js I have implemented few functions that can be removed by default:

Here are the relevant functions from the **WebSocketClient** class that use these potentially restricted functions:

### posix_kill

```php
if ($this->pid) {
    posix_kill($this->pid, SIGTERM);
    $this->pid = null;
    $this->utils->debugLog(__CLASS__, __FUNCTION__, [], [], ['message' => 'Heartbeat process stopped'], debug_backtrace()[1]['class'], debug_backtrace()[1]['function'], $this->url);
}

```

### pcntl_fork

```php
private function startHeartbeat($interval) {
    $this->hbInterval = $interval + 7; // Add 7 seconds as mentioned in the documentation
    $this->pid = pcntl_fork();

    if ($this->pid == -1) {
        $errorCode = 'FORK_FAILED'; // Example error code
        $errorMsg = Constants::ERROR_CODES[$errorCode] ?? 'Unknown error';
        throw new Exception($errorMsg);
    } elseif ($this->pid) {
        // Parent process
        return;
    } else {
        // Child process
        while (true) {
            sleep($this->hbInterval);
            try {
                $this->send('ping');
            } catch (Exception $e) {
                $this->utils->debugLog(__CLASS__, __FUNCTION__, [], [], ['message' => 'Failed to send ping', 'error' => $e->getMessage()], debug_backtrace()[1]['class'], debug_backtrace()[1]['function'], $this->url);
                exit; // Exit child process if send fails
            }
        }
    }
}

```
