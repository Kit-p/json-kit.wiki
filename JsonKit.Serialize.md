# Namespace: Serialize

[JsonKit](../wiki/JsonKit).Serialize

## Table of contents

### Functions

- [deserialize](../wiki/JsonKit.Serialize#deserialize)
- [serialize](../wiki/JsonKit.Serialize#serialize)

## Functions

### deserialize

▸ **deserialize**<`T`\>(`obj`, `typeGuard?`): `T`

Turns the input object into an JSON object.

**`Remarks`**

It is equivalent to (except a bit more performant due to custom options)
```ts
let obj = { ... }
parse(stringify(obj), { extended: true })
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | Type of the output object |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `obj` | `any` | The input object |
| `typeGuard?` | [`TypeGuardFunction`](../wiki/JsonKit.Types#typeguardfunction)<`T`\> | The type guard function, ensures that the output object is of the expected type, refer to [TypeGuardFunction](../wiki/JsonKit.Types#typeguardfunction) for an example. |

#### Returns

`T`

The JSON object

#### Defined in

[serialize.ts:55](https://github.com/Kit-p/json-kit/blob/88fcfb4/src/serialize.ts#L55)

___

### serialize

▸ **serialize**<`T`\>(`obj`, `typeGuard?`): `T`

Turns the input object into an EJSON object.

**`Remarks`**

It is equivalent to (except a bit more performant due to custom options)
```ts
let obj = { ... }
parse(stringify(obj, { extended: true }))
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | Type of the output object |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `obj` | `any` | The input object |
| `typeGuard?` | [`TypeGuardFunction`](../wiki/JsonKit.Types#typeguardfunction)<`T`\> | The type guard function, ensures that the output object is of the expected type, refer to [TypeGuardFunction](../wiki/JsonKit.Types#typeguardfunction) for an example. |

#### Returns

`T`

The EJSON object

#### Defined in

[serialize.ts:20](https://github.com/Kit-p/json-kit/blob/88fcfb4/src/serialize.ts#L20)
