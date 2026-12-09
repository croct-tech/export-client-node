# WebContext


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tabId** | **string** | The ID that uniquely identifies the tab across the session. | [optional] [default to undefined]
**timeZone** | **string** | The browser time-zone ID, not a UTC offset or the session location time zone. For example, America/Sao_Paulo. | [optional] [default to undefined]
**url** | **string** | The URL of the page that the client was on. | [optional] [default to undefined]

## Example

```typescript
import { WebContext } from '@croct/export';

const instance: WebContext = {
    tabId,
    timeZone,
    url,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
