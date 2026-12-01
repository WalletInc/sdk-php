# OpenAPI\Client\WalletMobileTerminalApi

All URIs are relative to https://api.wall.et, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**awardPointsFromMobileTerminal()**](WalletMobileTerminalApi.md#awardPointsFromMobileTerminal) | **POST** /pos/mobile/member/{memberID}/points/award | Award points |
| [**fetchWalletItemFromMobileTerminal()**](WalletMobileTerminalApi.md#fetchWalletItemFromMobileTerminal) | **GET** /v2/pos/mobile/item/{itemID} | Get item |
| [**findMemberByID()**](WalletMobileTerminalApi.md#findMemberByID) | **GET** /v2/pos/mobile/member/{memberID} | Search for Member&#39;s rewards |
| [**redeemWalletItemFromMobileTerminal()**](WalletMobileTerminalApi.md#redeemWalletItemFromMobileTerminal) | **POST** /v2/pos/mobile/item/redeem/{itemID} | Redeem item |
| [**undoPointsAwardFromMobileTerminal()**](WalletMobileTerminalApi.md#undoPointsAwardFromMobileTerminal) | **POST** /pos/mobile/member/{memberID}/points/award/{idempotencyKey}/undo | Undo an award |


## `awardPointsFromMobileTerminal()`

```php
awardPointsFromMobileTerminal($member_id, $wt_points_award_params): \OpenAPI\Client\Model\WTPointsAwardResult
```

Award points

Same as the web terminal's award.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: api_token
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKey('access-token', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('access-token', 'Bearer');


$apiInstance = new OpenAPI\Client\Api\WalletMobileTerminalApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$member_id = 'member_id_example'; // string
$wt_points_award_params = new \OpenAPI\Client\Model\WTPointsAwardParams(); // \OpenAPI\Client\Model\WTPointsAwardParams

try {
    $result = $apiInstance->awardPointsFromMobileTerminal($member_id, $wt_points_award_params);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WalletMobileTerminalApi->awardPointsFromMobileTerminal: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **member_id** | **string**|  | |
| **wt_points_award_params** | [**\OpenAPI\Client\Model\WTPointsAwardParams**](../Model/WTPointsAwardParams.md)|  | |

### Return type

[**\OpenAPI\Client\Model\WTPointsAwardResult**](../Model/WTPointsAwardResult.md)

### Authorization

[api_token](../../README.md#api_token)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `fetchWalletItemFromMobileTerminal()`

```php
fetchWalletItemFromMobileTerminal($item_id): mixed
```

Get item

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: api_token
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKey('access-token', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('access-token', 'Bearer');


$apiInstance = new OpenAPI\Client\Api\WalletMobileTerminalApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$item_id = 'item_id_example'; // string

try {
    $result = $apiInstance->fetchWalletItemFromMobileTerminal($item_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WalletMobileTerminalApi->fetchWalletItemFromMobileTerminal: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **item_id** | **string**|  | |

### Return type

**mixed**

### Authorization

[api_token](../../README.md#api_token)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `findMemberByID()`

```php
findMemberByID($member_id): \OpenAPI\Client\Model\Member
```

Search for Member's rewards

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: api_token
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKey('access-token', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('access-token', 'Bearer');


$apiInstance = new OpenAPI\Client\Api\WalletMobileTerminalApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$member_id = 'member_id_example'; // string

try {
    $result = $apiInstance->findMemberByID($member_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WalletMobileTerminalApi->findMemberByID: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **member_id** | **string**|  | |

### Return type

[**\OpenAPI\Client\Model\Member**](../Model/Member.md)

### Authorization

[api_token](../../README.md#api_token)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `redeemWalletItemFromMobileTerminal()`

```php
redeemWalletItemFromMobileTerminal($item_id, $wt_wallet_item_redemption): mixed
```

Redeem item

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: api_token
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKey('access-token', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('access-token', 'Bearer');


$apiInstance = new OpenAPI\Client\Api\WalletMobileTerminalApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$item_id = 'item_id_example'; // string
$wt_wallet_item_redemption = new \OpenAPI\Client\Model\WTWalletItemRedemption(); // \OpenAPI\Client\Model\WTWalletItemRedemption

try {
    $result = $apiInstance->redeemWalletItemFromMobileTerminal($item_id, $wt_wallet_item_redemption);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WalletMobileTerminalApi->redeemWalletItemFromMobileTerminal: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **item_id** | **string**|  | |
| **wt_wallet_item_redemption** | [**\OpenAPI\Client\Model\WTWalletItemRedemption**](../Model/WTWalletItemRedemption.md)|  | |

### Return type

**mixed**

### Authorization

[api_token](../../README.md#api_token)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `undoPointsAwardFromMobileTerminal()`

```php
undoPointsAwardFromMobileTerminal($member_id, $idempotency_key): \OpenAPI\Client\Model\WTPointsAwardUndoResult
```

Undo an award

Same as the web terminal's undo.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: api_token
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKey('access-token', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('access-token', 'Bearer');


$apiInstance = new OpenAPI\Client\Api\WalletMobileTerminalApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$member_id = 'member_id_example'; // string
$idempotency_key = 'idempotency_key_example'; // string

try {
    $result = $apiInstance->undoPointsAwardFromMobileTerminal($member_id, $idempotency_key);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WalletMobileTerminalApi->undoPointsAwardFromMobileTerminal: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **member_id** | **string**|  | |
| **idempotency_key** | **string**|  | |

### Return type

[**\OpenAPI\Client\Model\WTPointsAwardUndoResult**](../Model/WTPointsAwardUndoResult.md)

### Authorization

[api_token](../../README.md#api_token)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
