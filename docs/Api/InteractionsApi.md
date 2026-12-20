# OpenAPI\Client\InteractionsApi

All URIs are relative to https://api.wall.et, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**claimTicket()**](InteractionsApi.md#claimTicket) | **PUT** /wallet/ticket/claim/{id} | Claim a ticket by ID |
| [**createAdvertisementCreditScan()**](InteractionsApi.md#createAdvertisementCreditScan) | **POST** /wallet/advertisementCredit/scan/{adCreditID} | Create ad credit scan |
| [**createEmployeeVCard()**](InteractionsApi.md#createEmployeeVCard) | **GET** /wallet/employee/vcard/{id} | Download a representative&#39;s Virtual Business Card |
| [**createGuestDonation()**](InteractionsApi.md#createGuestDonation) | **POST** /wallet/payments/donate | Create a guest tip / donation PaymentIntent (KAN-861) |
| [**createGuestPaymentIntent()**](InteractionsApi.md#createGuestPaymentIntent) | **POST** /wallet/payments/createIntent | Create a guest checkout PaymentIntent (KAN-802) |
| [**createIcsFile()**](InteractionsApi.md#createIcsFile) | **GET** /wallet/liveevent/ics/{id} | Get ICS for live event |
| [**createVirtualBusinessCardVCard()**](InteractionsApi.md#createVirtualBusinessCardVCard) | **GET** /wallet/virtualBusinessCard/vCard/{id} | Download a non-representative&#39;s Virtual Business Card |
| [**fetchActiveDynamicVouchers()**](InteractionsApi.md#fetchActiveDynamicVouchers) | **GET** /wallet/dyanmicVoucher/fetchActive | Get a merchant&#39;s active dynamic vouchers |
| [**fetchAdvertisementCreditScansFromList()**](InteractionsApi.md#fetchAdvertisementCreditScansFromList) | **POST** /wallet/advertisementCredit/fetchScans/{merchantID} | Get multiple credit scans w/ array of IDs |
| [**fetchAllStaticVouchersAssociatedWithCustomerWithVoucherID()**](InteractionsApi.md#fetchAllStaticVouchersAssociatedWithCustomerWithVoucherID) | **GET** /wallet/staticVoucher/all | Get a customer&#39;s static vouchers on the basis of a given voucher ID |
| [**fetchCustomerTicketsWithToken()**](InteractionsApi.md#fetchCustomerTicketsWithToken) | **POST** /wallet/tickets/fetchCustomerTicketsWithToken | Get a customer&#39;s upcoming tickets via phone verification token |
| [**fetchDynamicVoucherWithVoucherID()**](InteractionsApi.md#fetchDynamicVoucherWithVoucherID) | **GET** /wallet/dynamicVoucher/{voucherID} | Get dynamic voucher |
| [**fetchGuestAvailableCredit()**](InteractionsApi.md#fetchGuestAvailableCredit) | **POST** /wallet/payments/availableCredit | The guest&#39;s store credit available at checkout (KAN-1575) |
| [**fetchGuestOrder()**](InteractionsApi.md#fetchGuestOrder) | **GET** /wallet/payments/order/{id} | Fetch a guest order receipt (KAN-802) |
| [**fetchMemberInformation()**](InteractionsApi.md#fetchMemberInformation) | **GET** /wallet/member | Get member information |
| [**fetchPrizeGameStates()**](InteractionsApi.md#fetchPrizeGameStates) | **GET** /wallet/prizeGame/states | Check the state of prize games a guest&#39;s device remembers Whether each game is upcoming, running or ended, so the wallet home can drop a card for a game the merchant ended early. Takes up to 10 \&quot;PP\&quot; game ids, comma-separated; anything else is ignored. A game that no longer exists reads as \&quot;ended\&quot;. This is a status check: it records no page view. |
| [**fetchStaticVoucherWithVoucherID()**](InteractionsApi.md#fetchStaticVoucherWithVoucherID) | **GET** /wallet/staticVoucher/{voucherID} | Get static voucher |
| [**fetchWalletPageWithToken()**](InteractionsApi.md#fetchWalletPageWithToken) | **POST** /wallet/page/token | Get page (token-scoped) |
| [**fetchWalletPaymentObjectsWithToken()**](InteractionsApi.md#fetchWalletPaymentObjectsWithToken) | **POST** /wallet/paymentObject/token | Get payment objects (token-scoped) |
| [**findByVanityHandle()**](InteractionsApi.md#findByVanityHandle) | **GET** /wallet/vanityHandle/{handle} | Get vanity handle |
| [**identifyItem()**](InteractionsApi.md#identifyItem) | **GET** /wallet/item/identify/{itemID} | Identify item |
| [**playPrizeGame()**](InteractionsApi.md#playPrizeGame) | **POST** /wallet/prizeGame/play | Play a prize game Server-authoritative instant-win play (KAN-307): the server decides win/lose and the prize with a crypto-grade RNG, enforces the per-guest play limit and prize inventory, records the audited play with its odds snapshot, and on a win issues the prize into the guest&#39;s My Prizes via the existing Prize (Advertisement Credit) scan path. Requires the OTP-verified phone token; carries NO payment surface of any kind (plays are always free). |
| [**priceGuestCart()**](InteractionsApi.md#priceGuestCart) | **POST** /wallet/cart/price | Price a guest&#39;s cart |
| [**releaseGuestCheckout()**](InteractionsApi.md#releaseGuestCheckout) | **POST** /wallet/payments/releaseCheckout | Close an unpaid guest checkout (KAN-1575) |
| [**requestMerchantURLRedirect()**](InteractionsApi.md#requestMerchantURLRedirect) | **POST** /wallet/merchantURL/{itemID} | Request Merchant URL |
| [**subscribeEmail()**](InteractionsApi.md#subscribeEmail) | **POST** /wallet/subscribeEmail | Create email subscriber |
| [**subscribeSms()**](InteractionsApi.md#subscribeSms) | **POST** /wallet/subscribeSms | Create sms subscriber |


## `claimTicket()`

```php
claimTicket($id, $claim_ticket_request): \OpenAPI\Client\Model\Ticket
```

Claim a ticket by ID

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\InteractionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$id = 'id_example'; // string
$claim_ticket_request = new \OpenAPI\Client\Model\ClaimTicketRequest(); // \OpenAPI\Client\Model\ClaimTicketRequest

try {
    $result = $apiInstance->claimTicket($id, $claim_ticket_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InteractionsApi->claimTicket: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |
| **claim_ticket_request** | [**\OpenAPI\Client\Model\ClaimTicketRequest**](../Model/ClaimTicketRequest.md)|  | |

### Return type

[**\OpenAPI\Client\Model\Ticket**](../Model/Ticket.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createAdvertisementCreditScan()`

```php
createAdvertisementCreditScan($ad_credit_id): \OpenAPI\Client\Model\AdvertisementCreditScan
```

Create ad credit scan

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\InteractionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$ad_credit_id = 'ad_credit_id_example'; // string

try {
    $result = $apiInstance->createAdvertisementCreditScan($ad_credit_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InteractionsApi->createAdvertisementCreditScan: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **ad_credit_id** | **string**|  | |

### Return type

[**\OpenAPI\Client\Model\AdvertisementCreditScan**](../Model/AdvertisementCreditScan.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createEmployeeVCard()`

```php
createEmployeeVCard($id): mixed
```

Download a representative's Virtual Business Card

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\InteractionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createEmployeeVCard($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InteractionsApi->createEmployeeVCard: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |

### Return type

**mixed**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createGuestDonation()`

```php
createGuestDonation($wt_guest_donation_request): \OpenAPI\Client\Model\WTGuestCreatePaymentIntentResponse
```

Create a guest tip / donation PaymentIntent (KAN-861)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\InteractionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$wt_guest_donation_request = new \OpenAPI\Client\Model\WTGuestDonationRequest(); // \OpenAPI\Client\Model\WTGuestDonationRequest

try {
    $result = $apiInstance->createGuestDonation($wt_guest_donation_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InteractionsApi->createGuestDonation: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **wt_guest_donation_request** | [**\OpenAPI\Client\Model\WTGuestDonationRequest**](../Model/WTGuestDonationRequest.md)|  | |

### Return type

[**\OpenAPI\Client\Model\WTGuestCreatePaymentIntentResponse**](../Model/WTGuestCreatePaymentIntentResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createGuestPaymentIntent()`

```php
createGuestPaymentIntent($wt_guest_create_payment_intent_request): \OpenAPI\Client\Model\WTGuestCreatePaymentIntentResponse
```

Create a guest checkout PaymentIntent (KAN-802)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\InteractionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$wt_guest_create_payment_intent_request = new \OpenAPI\Client\Model\WTGuestCreatePaymentIntentRequest(); // \OpenAPI\Client\Model\WTGuestCreatePaymentIntentRequest

try {
    $result = $apiInstance->createGuestPaymentIntent($wt_guest_create_payment_intent_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InteractionsApi->createGuestPaymentIntent: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **wt_guest_create_payment_intent_request** | [**\OpenAPI\Client\Model\WTGuestCreatePaymentIntentRequest**](../Model/WTGuestCreatePaymentIntentRequest.md)|  | |

### Return type

[**\OpenAPI\Client\Model\WTGuestCreatePaymentIntentResponse**](../Model/WTGuestCreatePaymentIntentResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createIcsFile()`

```php
createIcsFile($id): mixed
```

Get ICS for live event

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\InteractionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createIcsFile($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InteractionsApi->createIcsFile: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |

### Return type

**mixed**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `createVirtualBusinessCardVCard()`

```php
createVirtualBusinessCardVCard($id): string
```

Download a non-representative's Virtual Business Card

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\InteractionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createVirtualBusinessCardVCard($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InteractionsApi->createVirtualBusinessCardVCard: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `fetchActiveDynamicVouchers()`

```php
fetchActiveDynamicVouchers($merchant_id): \OpenAPI\Client\Model\DynamicVoucher[]
```

Get a merchant's active dynamic vouchers

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\InteractionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$merchant_id = 'merchant_id_example'; // string

try {
    $result = $apiInstance->fetchActiveDynamicVouchers($merchant_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InteractionsApi->fetchActiveDynamicVouchers: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **merchant_id** | **string**|  | |

### Return type

[**\OpenAPI\Client\Model\DynamicVoucher[]**](../Model/DynamicVoucher.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `fetchAdvertisementCreditScansFromList()`

```php
fetchAdvertisementCreditScansFromList($merchant_id, $fetch_advertisement_credit_scans_from_list_request): mixed[]
```

Get multiple credit scans w/ array of IDs

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\InteractionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$merchant_id = 'merchant_id_example'; // string
$fetch_advertisement_credit_scans_from_list_request = new \OpenAPI\Client\Model\FetchAdvertisementCreditScansFromListRequest(); // \OpenAPI\Client\Model\FetchAdvertisementCreditScansFromListRequest

try {
    $result = $apiInstance->fetchAdvertisementCreditScansFromList($merchant_id, $fetch_advertisement_credit_scans_from_list_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InteractionsApi->fetchAdvertisementCreditScansFromList: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **merchant_id** | **string**|  | |
| **fetch_advertisement_credit_scans_from_list_request** | [**\OpenAPI\Client\Model\FetchAdvertisementCreditScansFromListRequest**](../Model/FetchAdvertisementCreditScansFromListRequest.md)|  | |

### Return type

**mixed[]**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `fetchAllStaticVouchersAssociatedWithCustomerWithVoucherID()`

```php
fetchAllStaticVouchersAssociatedWithCustomerWithVoucherID($voucher_id): \OpenAPI\Client\Model\FetchAllStaticVouchersAssociatedWithCustomerWithVoucherID200ResponseInner[]
```

Get a customer's static vouchers on the basis of a given voucher ID

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\InteractionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$voucher_id = 'voucher_id_example'; // string

try {
    $result = $apiInstance->fetchAllStaticVouchersAssociatedWithCustomerWithVoucherID($voucher_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InteractionsApi->fetchAllStaticVouchersAssociatedWithCustomerWithVoucherID: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **voucher_id** | **string**|  | |

### Return type

[**\OpenAPI\Client\Model\FetchAllStaticVouchersAssociatedWithCustomerWithVoucherID200ResponseInner[]**](../Model/FetchAllStaticVouchersAssociatedWithCustomerWithVoucherID200ResponseInner.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `fetchCustomerTicketsWithToken()`

```php
fetchCustomerTicketsWithToken($fetch_customer_tickets_with_token_request): \OpenAPI\Client\Model\Ticket[]
```

Get a customer's upcoming tickets via phone verification token

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\InteractionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$fetch_customer_tickets_with_token_request = new \OpenAPI\Client\Model\FetchCustomerTicketsWithTokenRequest(); // \OpenAPI\Client\Model\FetchCustomerTicketsWithTokenRequest

try {
    $result = $apiInstance->fetchCustomerTicketsWithToken($fetch_customer_tickets_with_token_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InteractionsApi->fetchCustomerTicketsWithToken: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **fetch_customer_tickets_with_token_request** | [**\OpenAPI\Client\Model\FetchCustomerTicketsWithTokenRequest**](../Model/FetchCustomerTicketsWithTokenRequest.md)|  | |

### Return type

[**\OpenAPI\Client\Model\Ticket[]**](../Model/Ticket.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `fetchDynamicVoucherWithVoucherID()`

```php
fetchDynamicVoucherWithVoucherID($voucher_id): \OpenAPI\Client\Model\DynamicVoucher
```

Get dynamic voucher

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\InteractionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$voucher_id = 'voucher_id_example'; // string

try {
    $result = $apiInstance->fetchDynamicVoucherWithVoucherID($voucher_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InteractionsApi->fetchDynamicVoucherWithVoucherID: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **voucher_id** | **string**|  | |

### Return type

[**\OpenAPI\Client\Model\DynamicVoucher**](../Model/DynamicVoucher.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `fetchGuestAvailableCredit()`

```php
fetchGuestAvailableCredit($wt_guest_available_credit_request): \OpenAPI\Client\Model\WTGuestAvailableCredit
```

The guest's store credit available at checkout (KAN-1575)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\InteractionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$wt_guest_available_credit_request = new \OpenAPI\Client\Model\WTGuestAvailableCreditRequest(); // \OpenAPI\Client\Model\WTGuestAvailableCreditRequest

try {
    $result = $apiInstance->fetchGuestAvailableCredit($wt_guest_available_credit_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InteractionsApi->fetchGuestAvailableCredit: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **wt_guest_available_credit_request** | [**\OpenAPI\Client\Model\WTGuestAvailableCreditRequest**](../Model/WTGuestAvailableCreditRequest.md)|  | |

### Return type

[**\OpenAPI\Client\Model\WTGuestAvailableCredit**](../Model/WTGuestAvailableCredit.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `fetchGuestOrder()`

```php
fetchGuestOrder($id, $phone_verification_token): \OpenAPI\Client\Model\WTGuestOrderReceipt
```

Fetch a guest order receipt (KAN-802)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\InteractionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$id = 'id_example'; // string
$phone_verification_token = 'phone_verification_token_example'; // string

try {
    $result = $apiInstance->fetchGuestOrder($id, $phone_verification_token);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InteractionsApi->fetchGuestOrder: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**|  | |
| **phone_verification_token** | **string**|  | |

### Return type

[**\OpenAPI\Client\Model\WTGuestOrderReceipt**](../Model/WTGuestOrderReceipt.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `fetchMemberInformation()`

```php
fetchMemberInformation($member_id, $merchant_id): \OpenAPI\Client\Model\Member
```

Get member information

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: api_token
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKey('access-token', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('access-token', 'Bearer');


$apiInstance = new OpenAPI\Client\Api\InteractionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$member_id = 'member_id_example'; // string
$merchant_id = 'merchant_id_example'; // string

try {
    $result = $apiInstance->fetchMemberInformation($member_id, $merchant_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InteractionsApi->fetchMemberInformation: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **member_id** | **string**|  | |
| **merchant_id** | **string**|  | |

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

## `fetchPrizeGameStates()`

```php
fetchPrizeGameStates($ids): \OpenAPI\Client\Model\WTPrizeGameStateEntry[]
```

Check the state of prize games a guest's device remembers Whether each game is upcoming, running or ended, so the wallet home can drop a card for a game the merchant ended early. Takes up to 10 \"PP\" game ids, comma-separated; anything else is ignored. A game that no longer exists reads as \"ended\". This is a status check: it records no page view.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\InteractionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$ids = PPa1b2c3d4e5,PPf6g7h8i9j0; // string | Comma-separated \"PP\" game ids, at most 10

try {
    $result = $apiInstance->fetchPrizeGameStates($ids);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InteractionsApi->fetchPrizeGameStates: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **ids** | **string**| Comma-separated \&quot;PP\&quot; game ids, at most 10 | |

### Return type

[**\OpenAPI\Client\Model\WTPrizeGameStateEntry[]**](../Model/WTPrizeGameStateEntry.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `fetchStaticVoucherWithVoucherID()`

```php
fetchStaticVoucherWithVoucherID($voucher_id): \OpenAPI\Client\Model\StaticVoucher
```

Get static voucher

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\InteractionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$voucher_id = 'voucher_id_example'; // string

try {
    $result = $apiInstance->fetchStaticVoucherWithVoucherID($voucher_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InteractionsApi->fetchStaticVoucherWithVoucherID: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **voucher_id** | **string**|  | |

### Return type

[**\OpenAPI\Client\Model\StaticVoucher**](../Model/StaticVoucher.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `fetchWalletPageWithToken()`

```php
fetchWalletPageWithToken($wt_fetch_wallet_payment_objects_with_token): mixed
```

Get page (token-scoped)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\InteractionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$wt_fetch_wallet_payment_objects_with_token = new \OpenAPI\Client\Model\WTFetchWalletPaymentObjectsWithToken(); // \OpenAPI\Client\Model\WTFetchWalletPaymentObjectsWithToken

try {
    $result = $apiInstance->fetchWalletPageWithToken($wt_fetch_wallet_payment_objects_with_token);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InteractionsApi->fetchWalletPageWithToken: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **wt_fetch_wallet_payment_objects_with_token** | [**\OpenAPI\Client\Model\WTFetchWalletPaymentObjectsWithToken**](../Model/WTFetchWalletPaymentObjectsWithToken.md)|  | |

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

## `fetchWalletPaymentObjectsWithToken()`

```php
fetchWalletPaymentObjectsWithToken($wt_fetch_wallet_payment_objects_with_token): mixed
```

Get payment objects (token-scoped)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\InteractionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$wt_fetch_wallet_payment_objects_with_token = new \OpenAPI\Client\Model\WTFetchWalletPaymentObjectsWithToken(); // \OpenAPI\Client\Model\WTFetchWalletPaymentObjectsWithToken

try {
    $result = $apiInstance->fetchWalletPaymentObjectsWithToken($wt_fetch_wallet_payment_objects_with_token);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InteractionsApi->fetchWalletPaymentObjectsWithToken: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **wt_fetch_wallet_payment_objects_with_token** | [**\OpenAPI\Client\Model\WTFetchWalletPaymentObjectsWithToken**](../Model/WTFetchWalletPaymentObjectsWithToken.md)|  | |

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

## `findByVanityHandle()`

```php
findByVanityHandle($handle): \OpenAPI\Client\Model\WalletConfiguration
```

Get vanity handle

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\InteractionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$handle = 'handle_example'; // string

try {
    $result = $apiInstance->findByVanityHandle($handle);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InteractionsApi->findByVanityHandle: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **handle** | **string**|  | |

### Return type

[**\OpenAPI\Client\Model\WalletConfiguration**](../Model/WalletConfiguration.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `identifyItem()`

```php
identifyItem($item_id, $is_refresh, $phone_verification_token, $referrer, $home_template): mixed
```

Identify item

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\InteractionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$item_id = 'item_id_example'; // string
$is_refresh = True; // bool
$phone_verification_token = 'phone_verification_token_example'; // string
$referrer = 'referrer_example'; // string
$home_template = 'home_template_example'; // string | KAN-1353: the admin preview's home layout. Only \"creator\" has an effect (the home read then carries CreatorHome before the merchant saves the template); any other value is ignored.

try {
    $result = $apiInstance->identifyItem($item_id, $is_refresh, $phone_verification_token, $referrer, $home_template);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InteractionsApi->identifyItem: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **item_id** | **string**|  | |
| **is_refresh** | **bool**|  | [optional] |
| **phone_verification_token** | **string**|  | [optional] |
| **referrer** | **string**|  | [optional] |
| **home_template** | **string**| KAN-1353: the admin preview&#39;s home layout. Only \&quot;creator\&quot; has an effect (the home read then carries CreatorHome before the merchant saves the template); any other value is ignored. | [optional] |

### Return type

**mixed**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `playPrizeGame()`

```php
playPrizeGame($wt_prize_game_play_request): \OpenAPI\Client\Model\WTPrizeGamePlayResult
```

Play a prize game Server-authoritative instant-win play (KAN-307): the server decides win/lose and the prize with a crypto-grade RNG, enforces the per-guest play limit and prize inventory, records the audited play with its odds snapshot, and on a win issues the prize into the guest's My Prizes via the existing Prize (Advertisement Credit) scan path. Requires the OTP-verified phone token; carries NO payment surface of any kind (plays are always free).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\InteractionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$wt_prize_game_play_request = new \OpenAPI\Client\Model\WTPrizeGamePlayRequest(); // \OpenAPI\Client\Model\WTPrizeGamePlayRequest

try {
    $result = $apiInstance->playPrizeGame($wt_prize_game_play_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InteractionsApi->playPrizeGame: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **wt_prize_game_play_request** | [**\OpenAPI\Client\Model\WTPrizeGamePlayRequest**](../Model/WTPrizeGamePlayRequest.md)|  | |

### Return type

[**\OpenAPI\Client\Model\WTPrizeGamePlayResult**](../Model/WTPrizeGamePlayResult.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `priceGuestCart()`

```php
priceGuestCart($wt_cart_price_request): \OpenAPI\Client\Model\WTCartQuote
```

Price a guest's cart

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\InteractionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$wt_cart_price_request = new \OpenAPI\Client\Model\WTCartPriceRequest(); // \OpenAPI\Client\Model\WTCartPriceRequest

try {
    $result = $apiInstance->priceGuestCart($wt_cart_price_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InteractionsApi->priceGuestCart: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **wt_cart_price_request** | [**\OpenAPI\Client\Model\WTCartPriceRequest**](../Model/WTCartPriceRequest.md)|  | |

### Return type

[**\OpenAPI\Client\Model\WTCartQuote**](../Model/WTCartQuote.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `releaseGuestCheckout()`

```php
releaseGuestCheckout($wt_guest_release_checkout_request): \OpenAPI\Client\Model\WTGuestReleaseCheckout
```

Close an unpaid guest checkout (KAN-1575)

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\InteractionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$wt_guest_release_checkout_request = new \OpenAPI\Client\Model\WTGuestReleaseCheckoutRequest(); // \OpenAPI\Client\Model\WTGuestReleaseCheckoutRequest

try {
    $result = $apiInstance->releaseGuestCheckout($wt_guest_release_checkout_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InteractionsApi->releaseGuestCheckout: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **wt_guest_release_checkout_request** | [**\OpenAPI\Client\Model\WTGuestReleaseCheckoutRequest**](../Model/WTGuestReleaseCheckoutRequest.md)|  | |

### Return type

[**\OpenAPI\Client\Model\WTGuestReleaseCheckout**](../Model/WTGuestReleaseCheckout.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `requestMerchantURLRedirect()`

```php
requestMerchantURLRedirect($item_id, $browser_details): mixed
```

Request Merchant URL

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\InteractionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$item_id = 'item_id_example'; // string
$browser_details = new \OpenAPI\Client\Model\BrowserDetails(); // \OpenAPI\Client\Model\BrowserDetails

try {
    $result = $apiInstance->requestMerchantURLRedirect($item_id, $browser_details);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InteractionsApi->requestMerchantURLRedirect: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **item_id** | **string**|  | |
| **browser_details** | [**\OpenAPI\Client\Model\BrowserDetails**](../Model/BrowserDetails.md)|  | |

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

## `subscribeEmail()`

```php
subscribeEmail($wt_email_subscriber_create_params_wallet_ui): \OpenAPI\Client\Model\EmailSubscriber
```

Create email subscriber

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\InteractionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$wt_email_subscriber_create_params_wallet_ui = new \OpenAPI\Client\Model\WTEmailSubscriberCreateParamsWalletUI(); // \OpenAPI\Client\Model\WTEmailSubscriberCreateParamsWalletUI

try {
    $result = $apiInstance->subscribeEmail($wt_email_subscriber_create_params_wallet_ui);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InteractionsApi->subscribeEmail: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **wt_email_subscriber_create_params_wallet_ui** | [**\OpenAPI\Client\Model\WTEmailSubscriberCreateParamsWalletUI**](../Model/WTEmailSubscriberCreateParamsWalletUI.md)|  | |

### Return type

[**\OpenAPI\Client\Model\EmailSubscriber**](../Model/EmailSubscriber.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `subscribeSms()`

```php
subscribeSms($wt_sms_subscriber_create_params_wallet_ui): \OpenAPI\Client\Model\SmsSubscriber
```

Create sms subscriber

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new OpenAPI\Client\Api\InteractionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$wt_sms_subscriber_create_params_wallet_ui = new \OpenAPI\Client\Model\WTSmsSubscriberCreateParamsWalletUI(); // \OpenAPI\Client\Model\WTSmsSubscriberCreateParamsWalletUI

try {
    $result = $apiInstance->subscribeSms($wt_sms_subscriber_create_params_wallet_ui);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InteractionsApi->subscribeSms: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **wt_sms_subscriber_create_params_wallet_ui** | [**\OpenAPI\Client\Model\WTSmsSubscriberCreateParamsWalletUI**](../Model/WTSmsSubscriberCreateParamsWalletUI.md)|  | |

### Return type

[**\OpenAPI\Client\Model\SmsSubscriber**](../Model/SmsSubscriber.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
