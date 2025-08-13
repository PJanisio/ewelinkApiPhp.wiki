## API keys and configuration

- Go to [https://dev.ewelink.cc](https://dev.ewelink.cc) and login with your current login and password from ewelink mobile app

- Click Create, to add new application, you need to give:
    - **App Name**: (doesn`t matter which name you use)
    - **App Profile**: (short description)
    - **App Type**: OAuth2.0
    - **Redirect URL**: put here link to your site when ewelinkapiphp **gateway.php** is located (like: _https://my_domain.org/gateway.php_)

Than you have to wait several minutes until for application get approved.

When it`s approved you can login again and copy:

* APPID
* APP SECRET

### Configuration

When you have all data, fill them into **src/Constants.php**:
If you want library to be fully multi-site take a look at the [Override Method](https://github.com/PJanisio/ewelinkApiPhp/wiki/Developers#configuration-options).

```php
 // Your eWeLink application ID, obtained from the eWeLink developer platform
    public const APPID = 'your_app_id';

    // Your eWeLink application secret, obtained from the eWeLink developer platform
    public const APP_SECRET = 'your_app_secret';

    // The URL to which eWeLink will redirect after OAuth authentication
    public const REDIRECT_URL = 'your_redirect_url';

    // Your eWeLink account email
    public const EMAIL = 'your_email';

    // Your eWeLink account password
    public const PASSWORD = 'your_password';

    // The region in which your eWeLink account is registered
    // Supported regions:
    // Mainland China: 'cn'
    // Americas: 'us'
    // Europe: 'eu'
    // Asia: 'as'
    public const REGION = 'your_region';

    // Enable or disable debug logging
    public const DEBUG = 0; // Change to 1 to enable debug logging

    // Path for JSON logs directory
    public const JSON_LOG_DIR = __DIR__ . '/..';

    // Enable or disable saving the config.json file
    public const SAVE_CONFIG_JSON = true;

```

Aaaand you are done! :)
After first successful authorization, library will create a `config.json` file inside a root directory.

> [!IMPORTANT] 
> If you choose to save your credentials in config.json - do not forget to secure `config.json` See more [here](https://github.com/PJanisio/ewelinkApiPhp/wiki/Developers#configuration-options) about configuration options.


### Common mistakes:

- wrong redirect URL (not the **exact same** as in dev.ewelink.cc or not accesible from web)
- wrong region (must be the same as in your mobile app settings)


### Next step:

[Connecting to API](https://github.com/PJanisio/ewelinkApiPhp/wiki/Authorization-&-token-(log-in-to-API))
