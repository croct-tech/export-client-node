# SessionSnapshot

Session identity and timing captured in a session lifecycle event, without summary enrichment.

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
**expirationTime** | **number** | The session expiration time in milliseconds since the Unix epoch, or null when unset. | [default to undefined]
**isClosed** | **boolean** | Whether the session was closed when the event was recorded. Older snapshots may omit this field. | [optional] [default to undefined]

## Example

```typescript
import { SessionSnapshot } from '@croct/export';

const instance: SessionSnapshot = {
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
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
