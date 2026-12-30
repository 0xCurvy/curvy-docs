# getWithdrawalPrivacy

What an external withdrawal would make public about the account, from what this device holds: the sign-in wallet,
the wallets that paid its deposits, the destination's name when the caller passes it, its earlier withdrawals
(history rebuilt from the chain and the operations journal), the amount, and how soon it follows a deposit. Makes no
network request: the destination is never looked up here.

## Import

```ts
import { getWithdrawalPrivacy } from "@0xcurvy/curvy-sdk/actions";
```

## Usage

```ts
const result = await getWithdrawalPrivacy({ destination, networkSlug, currencyId, config });
```

## Signature

```ts
function getWithdrawalPrivacy(parameters: GetWithdrawalPrivacyParameters): Promise<WithdrawalPrivacy>
```

## Returns

`Promise<WithdrawalPrivacy>`

The action resolves or returns the value shown in the signature.

## Parameters

### `accountId`

- **Type:** `string`
- **Required:** no

The account the withdrawal is made from. Defaults to the active account.

```ts
const result = await getWithdrawalPrivacy({
  accountId, // [!code focus]
  destination,
  networkSlug,
  currencyId,
});
```

### `destination`

- **Type:** `string`
- **Required:** yes

The external address the withdrawal pays, as entered.

```ts
const result = await getWithdrawalPrivacy({
  destination, // [!code focus]
  networkSlug,
  currencyId,
});
```

### `networkSlug`

- **Type:** `string`
- **Required:** yes

The network the withdrawal leaves from, where its deposits were made.

```ts
const result = await getWithdrawalPrivacy({
  destination,
  networkSlug, // [!code focus]
  currencyId,
});
```

### `currencyId`

- **Type:** `number`
- **Required:** yes

The metadata currency id of what leaves.

```ts
const result = await getWithdrawalPrivacy({
  destination,
  networkSlug,
  currencyId, // [!code focus]
});
```

### `signInAddress`

- **Type:** `string`
- **Required:** no

The wallet the account signs in with, when it has one. Curvy's auth knows it; the SDK does not.

```ts
const result = await getWithdrawalPrivacy({
  destination,
  networkSlug,
  currencyId,
  signInAddress, // [!code focus]
});
```

### `destinationName`

- **Type:** `string`
- **Required:** no

The destination's public name (an ENS name), when the caller knows one.

```ts
const result = await getWithdrawalPrivacy({
  destination,
  networkSlug,
  currencyId,
  destinationName, // [!code focus]
});
```

### `depositMatch`

- **Type:** `DepositAmountMatch | null`
- **Required:** no

A ready quote's verdict on the amount (`quote.privacy.publishesDepositAmount`).

```ts
const result = await getWithdrawalPrivacy({
  destination,
  networkSlug,
  currencyId,
  depositMatch, // [!code focus]
});
```

### `draft`

- **Type:** `{ amount: bigint }`
- **Required:** no

Before a quote exists: the amount typed, in atomic units. Ignored once `depositMatch` is given.

```ts
const result = await getWithdrawalPrivacy({
  destination,
  networkSlug,
  currencyId,
  draft, // [!code focus]
});
```

### `now`

- **Type:** `number`
- **Required:** no

The time, in milliseconds since the Unix epoch, that recent deposits are compared with. Defaults to the current time.

```ts
const result = await getWithdrawalPrivacy({
  destination,
  networkSlug,
  currencyId,
  now, // [!code focus]
});
```

### `config`

- **Type:** `CurvyConfig`
- **Required:** no

Curvy config to use. Defaults to the ambient config.

```ts
const result = await getWithdrawalPrivacy({
  destination,
  networkSlug,
  currencyId,
  config, // [!code focus]
});
```

## Errors

Errors from config resolution and the underlying SDK operation are propagated to the caller.

## Related

- [Interacting with assets guide](/for-programmers/interacting-with-assets)

## Source

[packages/@0xcurvy/sdk/src/actions/views/getWithdrawalPrivacy.ts](https://github.com/0xCurvy/curvy-monorepo/blob/main/packages/@0xcurvy/sdk/src/actions/views/getWithdrawalPrivacy.ts)
