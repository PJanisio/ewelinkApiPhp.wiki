# Websocket introduction



_As documentation states:_ websocket is more robust to update the device parameters. From experience I had with the devices I own, it is not completely true. All devices updates without any issues with just http gateway and websocket solution is 10x slower. **But websocket method has its benefits**. It is able to wake up the device and refresh parameters.

For example:

There is an issue with **Sonoff POWR2** device and could be it is related with other devices that meters the energy consumption and reports:

- current
- voltage
- power

In case of **POWR2** - those parameters doesnt update until you open the app, or use **websocket methods** to get those parameters. 

That is why, those methods have been implemented.

## Requirements

- enabled **posix_kill**
- enabled **pcntl_fork**

## Example: Websocket Get Data

Featch parameter from device using websocket.
When $params will be empty, it will fetch all device parameters.

```php

// Identifier can be device ID or device name
$identifier = 'YourDeviceNameOrID';
$params = ['power', 'voltage']; // Parameters to query

// Initialize WebSocket connection
$wsClient = $devices->initializeWebSocketConnection($identifier);

// Get data using WebSocket
$data = $devices->getDataWebSocket($identifier, $params);

echo "<pre>";
print_r($data);
echo "</pre>";

```


## Example: Websocket Set Data

Set parameters of the device using websocket.

```php
// Identifier can be device ID or device name
$identifier = 'YourDeviceNameOrID';
$params = ['switch' => 'on']; // Parameters to set

// Initialize WebSocket connection
$wsClient = $devices->initializeWebSocketConnection($identifier);

// Set data using WebSocket
$response = $devices->setDataWebSocket($identifier, $params);

echo "<pre>";
print_r($response);
echo "</pre>";

```

## Example: Force Get Data

Time consuming method (~10s). It checks whenever device has electricity parameters. Wakes up device by sending update of one of electricity params. And afeterwads it send requests to get given parameters.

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

This method will be depracated in the future - currently it does the same as setDataWebsocket but you can define sleep time in seconds after the device update.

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