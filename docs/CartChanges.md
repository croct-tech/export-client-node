# CartChanges

A set of changes made to a shopping cart.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**itemCountDifference** | **number** | The difference in the number of items in the shopping cart, negative when more items were removed. | [default to undefined]
**additions** | [**Array&lt;ProductQuantity&gt;**](ProductQuantity.md) | The products added to the shopping cart and their quantities. | [default to undefined]
**removals** | [**Array&lt;ProductQuantity&gt;**](ProductQuantity.md) | The products removed from the shopping cart and their quantities. | [default to undefined]

## Example

```typescript
import { CartChanges } from '@croct/export';

const instance: CartChanges = {
    itemCountDifference,
    additions,
    removals,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
