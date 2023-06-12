The size of an item is calculated as the _string length of the key_ plus the _string length of the [serialised value](https://github.com/lachlanmcdonald/mock-storagearea/wiki/Serialisation-&-deserialisation)_.

#### Notes

- The calculations are based off of the result of the serialisation function that was provided when initialising a Storage Area, or the [default serialiser](https://github.com/lachlanmcdonald/mock-storagearea/blob/c3cdc1557f07f4680b5dfc42485579e8a1307ae5/src/utils.ts#L36) if one was not provided.
- This calculation is not guaranteed to be accurate across browser implementations.
