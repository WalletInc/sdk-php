# # WTSuperUserFreezeMerchantResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**frozen** | **bool** |  |
**already_frozen** | **mixed** | It was already frozen; this call changed nothing except signing its staff out again |
**purged** | **mixed** | The merchant&#39;s cached record was purged, so the freeze is read at once |
**sockets_closed** | **mixed** | Open portal tabs closed on this pod at once; other pods close theirs within 30 seconds |
**sessions_ended** | **mixed** | Live sessions of the merchant&#39;s staff that were expired now (kept, not deleted); null if they could not be read |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
