# Session


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sessionId** | **string** | The ID that uniquely identifies the session across the application. | [default to undefined]
**userId** | **string** | The ID that uniquely identifies the user across the workspace. | [default to undefined]
**clientId** | **string** | The client ID assigned to the session. | [default to undefined]
**visitorId** | **string** | The visitor ID assigned to the session. | [default to undefined]
**parentId** | **string** | The ID of the session that superseded this session. Usually, a session receives a parent ID when a user is identified, causing the current anonymous session to end and a new identified session to begin. In this case, the ID of the new session is assigned as the parent ID of the anonymous session. | [default to undefined]
**externalUserId** | **string** | The external user ID that is used to identify the user on the application side, unique across the workspace. It is always null for anonymous users. | [default to undefined]
**window** | [**SessionWindow**](SessionWindow.md) |  | [default to undefined]
**closeTime** | **number** | The time from which the session is closed for new events, but still may accept late-arriving events. The close time may be extended if new events arrive before the session is closed. | [default to undefined]
**expirationTime** | **number** | The stored session expiration time in milliseconds since the Unix epoch, or null when unset. | [default to undefined]
**isClosed** | **boolean** | Whether the session is recorded as closed. This is not inferred from its timestamps. | [default to undefined]
**referrer** | **string** | The URI of the content that linked to the page that started the session. | [default to undefined]
**landingPageUrl** | **string** | The page that started the session. | [default to undefined]
**campaign** | [**Campaign**](Campaign.md) |  | [default to undefined]
**location** | [**Location**](Location.md) |  | [default to undefined]
**client** | [**WebClient**](WebClient.md) |  | [default to undefined]
**attributes** | **{ [key: string]: any | undefined | null; }** | The custom attributes. | [default to undefined]
**statistics** | [**SessionStatistics**](SessionStatistics.md) |  | [default to undefined]

## Example

```typescript
import { Session } from '@croct/export';

const instance: Session = {
    sessionId,
    userId,
    clientId,
    visitorId,
    parentId,
    externalUserId,
    window,
    closeTime,
    expirationTime,
    isClosed,
    referrer,
    landingPageUrl,
    campaign,
    location,
    client,
    attributes,
    statistics,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
