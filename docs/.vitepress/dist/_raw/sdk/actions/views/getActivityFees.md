# getActivityFees

Where an entry's fees went. Deposits are read from their shield transaction (exact), bridged deposits add the
portal service's record of the bridge, and the account's own transfers return the quote accepted for them.
`null` when the entry has none to show: private receives, spends rebuilt from chain, older deployments.

## Import

```ts
import { getActivityFees } from "@0xcurvy/curvy-sdk/actions";
```

## Usage

```ts
const result = await getActivityFees({ id, config });
```

## Signature

```ts
function getActivityFees(parameters: GetActivityFeesParameters): Promise<ActivityFees | null>
```

## Returns

`Promise<ActivityFees | null>`

The action resolves or returns the value shown in the signature.

## Parameters

### `id`

- **Type:** `string`
- **Required:** yes

An activity entry id from [`getActivityPage`](/sdk/actions/views/getActivityPage).

```ts
const result = await getActivityFees({
  id, // [!code focus]
});
```

### `accountId`

- **Type:** `string`
- **Required:** no

The account that owns the activity entry. Defaults to the active account.

```ts
const result = await getActivityFees({
  id,
  accountId, // [!code focus]
});
```

### `signal`

- **Type:** `AbortSignal`
- **Required:** no

Aborts the fee reads.

```ts
const result = await getActivityFees({
  id,
  signal, // [!code focus]
});
```

### `config`

- **Type:** `CurvyConfig`
- **Required:** no

Curvy config to use. Defaults to the ambient config.

```ts
const result = await getActivityFees({
  id,
  config, // [!code focus]
});
```

## Errors

Errors from config resolution and the underlying SDK operation are propagated to the caller.

## Related

- [Interacting with assets guide](/for-programmers/interacting-with-assets)

## Source

[packages/@0xcurvy/sdk/src/actions/views/getActivityFees.ts](https://github.com/0xCurvy/curvy-monorepo/blob/main/packages/@0xcurvy/sdk/src/actions/views/getActivityFees.ts)
