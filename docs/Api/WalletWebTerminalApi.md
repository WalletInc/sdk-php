# OpenAPI\Client\WalletWebTerminalApi

All URIs are relative to https://api.wall.et, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**awardPointsFromWebTerminal()**](WalletWebTerminalApi.md#awardPointsFromWebTerminal) | **POST** /pos/web/member/{memberID}/points/award | Award points |
| [**fetchWalletItemFromWebTerminal()**](WalletWebTerminalApi.md#fetchWalletItemFromWebTerminal) | **GET** /v2/pos/web/item/{itemID} | Get item |
| [**redeemWalletItemFromWebTerminal()**](WalletWebTerminalApi.md#redeemWalletItemFromWebTerminal) | **POST** /v2/pos/web/item/redeem/{itemID} | Redeem item |
| [**refundWalletItemFromWebTerminal()**](WalletWebTerminalApi.md#refundWalletItemFromWebTerminal) | **POST** /v2/pos/web/item/refund/{ledgerEntryID} | Refund transaction |
| [**undoPointsAwardFromWebTerminal()**](WalletWebTerminalApi.md#undoPointsAwardFromWebTerminal) | **POST** /pos/web/member/{memberID}/points/award/{idempotencyKey}/undo | Undo an award |


## `awardPointsFromWebTerminal()`

```php
awardPointsFromWebTerminal($member_id, $wt_points_award_params): \OpenAPI\Client\Model\WTPointsAwardResult
```

Award points

Awards points for the amount the guest paid. When the merchant has earning switched off, nothing is awarded and the answer is `{skipped: \"earning_off\"}`. A check over the merchant's per-check limit is refused with 422. Sending the same `idempotencyKey` again returns the original award.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: api_token
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKey('access-token', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('access-token', 'Bearer');


$apiInstance = new OpenAPI\Client\Api\WalletWebTerminalApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$member_id = 'member_id_example'; // string
$wt_points_award_params = new \OpenAPI\Client\Model\WTPointsAwardParams(); // \OpenAPI\Client\Model\WTPointsAwardParams

try {
    $result = $apiInstance->awardPointsFromWebTerminal($member_id, $wt_points_award_params);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WalletWebTerminalApi->awardPointsFromWebTerminal: ', $e->getMessage(), PHP_EOL;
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

## `fetchWalletItemFromWebTerminal()`

```php
fetchWalletItemFromWebTerminal($item_id): mixed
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


$apiInstance = new OpenAPI\Client\Api\WalletWebTerminalApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$item_id = 'item_id_example'; // string

try {
    $result = $apiInstance->fetchWalletItemFromWebTerminal($item_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WalletWebTerminalApi->fetchWalletItemFromWebTerminal: ', $e->getMessage(), PHP_EOL;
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

## `redeemWalletItemFromWebTerminal()`

```php
redeemWalletItemFromWebTerminal($item_id, $wt_wallet_item_redemption): mixed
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


$apiInstance = new OpenAPI\Client\Api\WalletWebTerminalApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$item_id = 'item_id_example'; // string
$wt_wallet_item_redemption = new \OpenAPI\Client\Model\WTWalletItemRedemption(); // \OpenAPI\Client\Model\WTWalletItemRedemption

try {
    $result = $apiInstance->redeemWalletItemFromWebTerminal($item_id, $wt_wallet_item_redemption);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WalletWebTerminalApi->redeemWalletItemFromWebTerminal: ', $e->getMessage(), PHP_EOL;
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

## `refundWalletItemFromWebTerminal()`

```php
refundWalletItemFromWebTerminal($ledger_entry_id): mixed
```

Refund transaction

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: api_token
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKey('access-token', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('access-token', 'Bearer');


$apiInstance = new OpenAPI\Client\Api\WalletWebTerminalApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$ledger_entry_id = 'ledger_entry_id_example'; // string

try {
    $result = $apiInstance->refundWalletItemFromWebTerminal($ledger_entry_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WalletWebTerminalApi->refundWalletItemFromWebTerminal: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **ledger_entry_id** | **string**|  | |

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

## `undoPointsAwardFromWebTerminal()`

```php
undoPointsAwardFromWebTerminal($member_id, $idempotency_key): \OpenAPI\Client\Model\WTPointsAwardUndoResult
```

Undo an award

Takes back what's left of an award. If the award moved the member up a tier and nothing has moved them since, the upgrade is taken back too. 422 when nothing is left to reverse.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: api_token
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKey('access-token', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('access-token', 'Bearer');


$apiInstance = new OpenAPI\Client\Api\WalletWebTerminalApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$member_id = 'member_id_example'; // string
$idempotency_key = 'idempotency_key_example'; // string

try {
    $result = $apiInstance->undoPointsAwardFromWebTerminal($member_id, $idempotency_key);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling WalletWebTerminalApi->undoPointsAwardFromWebTerminal: ', $e->getMessage(), PHP_EOL;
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
