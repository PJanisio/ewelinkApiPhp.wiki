# Home Class

The `Home` class provides methods for fetching and working with “family” (home) data in the eWeLink API. A “family” groups together your devices into logical homes and rooms. All data is cached to `family.json` for offline or debug use.

---

## 📖 Overview

- **Primary responsibilities:**  
  1. Retrieve and cache the list of homes/families  
  2. Expose the current family ID  
  3. Enumerate homes and rooms  

---

## 🔧 Methods

### `fetchFamilyData`

Fetches the list of families (homes) from the `/v2/family` endpoint, validates the response, caches it to `family.json`, and returns the data.

- **Parameters:**  
  - `$lang` _(optional)_ — two‑letter language code (default: `'en'`)
- **Returns:**  
  ```php
  [
    'familyList'             => [ /* array of homes */ ],
    'currentFamilyId'        => 'abcd1234',
    'hasChangedCurrentFamily'=> false
  ]

### `getHomes`

Get a simple list of all homes (families) with their IDs and names:

```php
$homes = $homeService->getHomes();

foreach ($homes as $home) {
    echo "Home Name: {$home['name']} (ID: {$home['id']})\n";
}
```
