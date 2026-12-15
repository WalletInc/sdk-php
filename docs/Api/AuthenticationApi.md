# OpenAPI\Client\AuthenticationApi

All URIs are relative to https://api.wall.et, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**login()**](AuthenticationApi.md#login) | **POST** /authentication/login | Login |
| [**loginSecondFactor()**](AuthenticationApi.md#loginSecondFactor) | **POST** /authentication/login/mfa | Login, second step (two-factor) |
| [**loginStatus()**](AuthenticationApi.md#loginStatus) | **GET** /authentication/status/{token} | Retrieve session token status |
| [**register()**](AuthenticationApi.md#register) | **POST** /authentication/register | Register |
| [**twoFactorConfirm()**](AuthenticationApi.md#twoFactorConfirm) | **POST** /authentication/mfa/confirm | Confirm two-factor setup |
| [**twoFactorDisable()**](AuthenticationApi.md#twoFactorDisable) | **POST** /authentication/mfa/disable | Turn two-factor sign-in off |
| [**twoFactorReplaceRecoveryCodes()**](AuthenticationApi.md#twoFactorReplaceRecoveryCodes) | **POST** /authentication/mfa/recoveryCodes | Replace recovery codes |
| [**twoFactorSetup()**](AuthenticationApi.md#twoFactorSetup) | **POST** /authentication/mfa/setup | Start two-factor setup |
| [**twoFactorStatus()**](AuthenticationApi.md#twoFactorStatus) | **GET** /authentication/mfa | Two-factor sign-in status |


## `login()`

```php
login($wt_authentication_login_request): \OpenAPI\Client\Model\WTAuthenticationLoginResponse
```

Login

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\AuthenticationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$wt_authentication_login_request = new \OpenAPI\Client\Model\WTAuthenticationLoginRequest(); // \OpenAPI\Client\Model\WTAuthenticationLoginRequest

try {
    $result = $apiInstance->login($wt_authentication_login_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AuthenticationApi->login: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **wt_authentication_login_request** | [**\OpenAPI\Client\Model\WTAuthenticationLoginRequest**](../Model/WTAuthenticationLoginRequest.md)|  | |

### Return type

[**\OpenAPI\Client\Model\WTAuthenticationLoginResponse**](../Model/WTAuthenticationLoginResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `loginSecondFactor()`

```php
loginSecondFactor($wt_authentication_login_second_factor_request): mixed
```

Login, second step (two-factor)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\AuthenticationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$wt_authentication_login_second_factor_request = new \OpenAPI\Client\Model\WTAuthenticationLoginSecondFactorRequest(); // \OpenAPI\Client\Model\WTAuthenticationLoginSecondFactorRequest

try {
    $result = $apiInstance->loginSecondFactor($wt_authentication_login_second_factor_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AuthenticationApi->loginSecondFactor: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **wt_authentication_login_second_factor_request** | [**\OpenAPI\Client\Model\WTAuthenticationLoginSecondFactorRequest**](../Model/WTAuthenticationLoginSecondFactorRequest.md)|  | |

### Return type

**mixed**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `loginStatus()`

```php
loginStatus($token): \OpenAPI\Client\Model\LoginStatus200Response
```

Retrieve session token status

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\AuthenticationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$token = 'token_example'; // string

try {
    $result = $apiInstance->loginStatus($token);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AuthenticationApi->loginStatus: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **token** | **string**|  | |

### Return type

[**\OpenAPI\Client\Model\LoginStatus200Response**](../Model/LoginStatus200Response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `register()`

```php
register($wt_authentication_register): \OpenAPI\Client\Model\Employee
```

Register

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\AuthenticationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$wt_authentication_register = new \OpenAPI\Client\Model\WTAuthenticationRegister(); // \OpenAPI\Client\Model\WTAuthenticationRegister

try {
    $result = $apiInstance->register($wt_authentication_register);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AuthenticationApi->register: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **wt_authentication_register** | [**\OpenAPI\Client\Model\WTAuthenticationRegister**](../Model/WTAuthenticationRegister.md)|  | |

### Return type

[**\OpenAPI\Client\Model\Employee**](../Model/Employee.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `twoFactorConfirm()`

```php
twoFactorConfirm($wt_two_factor_code): \OpenAPI\Client\Model\WTTwoFactorRecoveryCodes
```

Confirm two-factor setup

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: api_token
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKey('access-token', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('access-token', 'Bearer');


$apiInstance = new OpenAPI\Client\Api\AuthenticationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$wt_two_factor_code = new \OpenAPI\Client\Model\WTTwoFactorCode(); // \OpenAPI\Client\Model\WTTwoFactorCode

try {
    $result = $apiInstance->twoFactorConfirm($wt_two_factor_code);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AuthenticationApi->twoFactorConfirm: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **wt_two_factor_code** | [**\OpenAPI\Client\Model\WTTwoFactorCode**](../Model/WTTwoFactorCode.md)|  | |

### Return type

[**\OpenAPI\Client\Model\WTTwoFactorRecoveryCodes**](../Model/WTTwoFactorRecoveryCodes.md)

### Authorization

[api_token](../../README.md#api_token)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `twoFactorDisable()`

```php
twoFactorDisable($wt_two_factor_disable)
```

Turn two-factor sign-in off

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: api_token
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKey('access-token', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('access-token', 'Bearer');


$apiInstance = new OpenAPI\Client\Api\AuthenticationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$wt_two_factor_disable = new \OpenAPI\Client\Model\WTTwoFactorDisable(); // \OpenAPI\Client\Model\WTTwoFactorDisable

try {
    $apiInstance->twoFactorDisable($wt_two_factor_disable);
} catch (Exception $e) {
    echo 'Exception when calling AuthenticationApi->twoFactorDisable: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **wt_two_factor_disable** | [**\OpenAPI\Client\Model\WTTwoFactorDisable**](../Model/WTTwoFactorDisable.md)|  | |

### Return type

void (empty response body)

### Authorization

[api_token](../../README.md#api_token)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `twoFactorReplaceRecoveryCodes()`

```php
twoFactorReplaceRecoveryCodes($wt_two_factor_code): \OpenAPI\Client\Model\WTTwoFactorRecoveryCodes
```

Replace recovery codes

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: api_token
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKey('access-token', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('access-token', 'Bearer');


$apiInstance = new OpenAPI\Client\Api\AuthenticationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$wt_two_factor_code = new \OpenAPI\Client\Model\WTTwoFactorCode(); // \OpenAPI\Client\Model\WTTwoFactorCode

try {
    $result = $apiInstance->twoFactorReplaceRecoveryCodes($wt_two_factor_code);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AuthenticationApi->twoFactorReplaceRecoveryCodes: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **wt_two_factor_code** | [**\OpenAPI\Client\Model\WTTwoFactorCode**](../Model/WTTwoFactorCode.md)|  | |

### Return type

[**\OpenAPI\Client\Model\WTTwoFactorRecoveryCodes**](../Model/WTTwoFactorRecoveryCodes.md)

### Authorization

[api_token](../../README.md#api_token)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `twoFactorSetup()`

```php
twoFactorSetup($wt_two_factor_setup_request): \OpenAPI\Client\Model\WTTwoFactorSetup
```

Start two-factor setup

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: api_token
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKey('access-token', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('access-token', 'Bearer');


$apiInstance = new OpenAPI\Client\Api\AuthenticationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$wt_two_factor_setup_request = new \OpenAPI\Client\Model\WTTwoFactorSetupRequest(); // \OpenAPI\Client\Model\WTTwoFactorSetupRequest

try {
    $result = $apiInstance->twoFactorSetup($wt_two_factor_setup_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AuthenticationApi->twoFactorSetup: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **wt_two_factor_setup_request** | [**\OpenAPI\Client\Model\WTTwoFactorSetupRequest**](../Model/WTTwoFactorSetupRequest.md)|  | [optional] |

### Return type

[**\OpenAPI\Client\Model\WTTwoFactorSetup**](../Model/WTTwoFactorSetup.md)

### Authorization

[api_token](../../README.md#api_token)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `twoFactorStatus()`

```php
twoFactorStatus(): \OpenAPI\Client\Model\WTTwoFactorStatus
```

Two-factor sign-in status

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: api_token
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKey('access-token', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('access-token', 'Bearer');


$apiInstance = new OpenAPI\Client\Api\AuthenticationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->twoFactorStatus();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AuthenticationApi->twoFactorStatus: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\OpenAPI\Client\Model\WTTwoFactorStatus**](../Model/WTTwoFactorStatus.md)

### Authorization

[api_token](../../README.md#api_token)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
