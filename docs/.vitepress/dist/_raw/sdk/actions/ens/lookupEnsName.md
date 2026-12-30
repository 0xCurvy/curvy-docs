# lookupEnsName

Read an address's primary ENS name, on the current environment's Ethereum network: Ethereum mainnet for `mainnet`,
Sepolia for `testnet`. A name is returned only when its own address record points back at `address`.

## Import

```ts
import { lookupEnsName } from "@0xcurvy/curvy-sdk/actions";
```

## Usage

```ts
const name = await lookupEnsName({ address: "0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045" });
```

## Signature

```ts
function lookupEnsName(parameters: LookupEnsNameParameters): Promise<string | null>
```

## Returns

`Promise<string | null>`

the name, or `null` when the address has no primary name, isn't an EVM address, or the environment has no
Ethereum network.

## Parameters

### `address`

- **Type:** `HexString`
- **Required:** yes

The EVM address whose primary ENS name to read.

```ts
const result = await lookupEnsName({
  address, // [!code focus]
});
```

### `signal`

- **Type:** `AbortSignal`
- **Required:** no

Cancels the lookup; the action then rejects with the signal's reason.

```ts
const result = await lookupEnsName({
  address,
  signal, // [!code focus]
});
```

### `config`

- **Type:** `CurvyConfig`
- **Required:** no

Curvy config to use. Defaults to the ambient config.

```ts
const result = await lookupEnsName({
  address,
  config, // [!code focus]
});
```

## Errors

- `NetworkError` when the config cannot make RPC requests or the lookup fails.

## Related

- [Interacting with assets guide](/for-programmers/interacting-with-assets)

## Source

[packages/@0xcurvy/sdk/src/actions/ens/lookupEnsName.ts](https://github.com/0xCurvy/curvy-monorepo/blob/main/packages/@0xcurvy/sdk/src/actions/ens/lookupEnsName.ts)
