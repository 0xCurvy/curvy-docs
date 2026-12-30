# resolveEnsName

Resolve an ENS name to its Ethereum address, on the current environment's Ethereum network: Ethereum mainnet for
`mainnet`, Sepolia for `testnet`.

## Import

```ts
import { resolveEnsName } from "@0xcurvy/curvy-sdk/actions";
```

## Usage

```ts
const address = await resolveEnsName({ name: "alice.eth" });
```

## Signature

```ts
function resolveEnsName(parameters: ResolveEnsNameParameters): Promise<HexString | null>
```

## Returns

`Promise<\`0x${string}\` | null>`

the address, or `null` when the name doesn't normalize, has no address, or the environment has no
Ethereum network.

## Parameters

### `name`

- **Type:** `string`
- **Required:** yes

The ENS name, such as `"alice.eth"`. It is normalized (ENSIP-15) before the lookup.

```ts
const result = await resolveEnsName({
  name, // [!code focus]
});
```

### `signal`

- **Type:** `AbortSignal`
- **Required:** no

Cancels the lookup; the action then rejects with the signal's reason.

```ts
const result = await resolveEnsName({
  name,
  signal, // [!code focus]
});
```

### `config`

- **Type:** `CurvyConfig`
- **Required:** no

Curvy config to use. Defaults to the ambient config.

```ts
const result = await resolveEnsName({
  name,
  config, // [!code focus]
});
```

## Errors

- `NetworkError` when the config cannot make RPC requests or the lookup fails.

## Related

- [Interacting with assets guide](/for-programmers/interacting-with-assets)

## Source

[packages/@0xcurvy/sdk/src/actions/ens/resolveEnsName.ts](https://github.com/0xCurvy/curvy-monorepo/blob/main/packages/@0xcurvy/sdk/src/actions/ens/resolveEnsName.ts)
