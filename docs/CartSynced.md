# CartSynced


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cartId** | **string** | The ID that uniquely identifies the shopping cart across the application. | [default to undefined]
**cart** | [**Cart**](Cart.md) |  | [default to undefined]
**changes** | [**CartChanges**](CartChanges.md) |  | [default to undefined]
**newCart** | **boolean** | Whether this was the first time the shopping cart was synchronized. | [default to undefined]

## Example

```typescript
import { CartSynced } from '@croct/export';

const instance: CartSynced = {
    cartId,
    cart,
    changes,
    newCart,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
