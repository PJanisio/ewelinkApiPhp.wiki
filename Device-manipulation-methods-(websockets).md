# Websocket introduction



_As documentation states:_ websocket is more robust to update the device parameters. From experience I had with the devices I own, it is not completely true. All devices updates without any issues with just http gateway and websocket solution is 10x slower. **But websocket method has its benefits**. It is able to wake up the device and refresh parameters.

For example:

There is an issue with **POWR2** device and could be it is related with other devices that meters the energy consumption and reports:

- current
- voltage
- power

In case of **POWR2** - those parameters doesnt update until you open the app, or use **websocket methods** to get those parameters. 

That is why, those methods have been implemented.


## Requirements

- enabled **posix_kill**
- enabled **pcntl_fork**

## Examples

Here are examples of how to use websocket methods. In general the usage is all same as in http gateway.

## Example: Force Get Data

Get data from device:

```php
// Identifier can be device ID or device name
    $identifier = 'YourDeviceNameOrID';
    $params = ['power', 'voltage']; // Parameters to query
    $data = $devices->forceGetData($identifier, $params);

    echo "<pre>";
    print_r($data);
    echo "</pre>";
```

## Example: Force Update Device

```php
// Identifier can be device ID or device name
    $identifier = 'YourDeviceNameOrID';
    $params = [
        'switch' => 'on',  // Update parameters
        'brightness' => 100
    ];
    $sleepSec = 3; // Wait time before verifying the update
    $response = $devices->forceUpdateDevice($identifier, $params, $sleepSec);

    echo "<pre>";
    print_r($response);
    echo "</pre>";
```

Of course you have to be sure, you put those examples after you called all classes.
So the full example will look like this:

## Full example of Force Get Data

```php
<?php

require_once __DIR__ . '/autoloader.php';

// Initialize HTTP client
$httpClient = new HttpClient();
$devices = new Devices($httpClient);

try {
    // Identifier can be device ID or device name
    $identifier = 'YourDeviceNameOrID';
    $params = ['power', 'voltage']; // Parameters to query
    $data = $devices->forceGetData($identifier, $params);

    echo "<pre>";
    print_r($data);
    echo "</pre>";
} catch (Exception $e) {
    echo 'Error: ' . $e->getMessage();
}
?>
```