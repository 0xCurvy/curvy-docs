# estimateSwapDuration

How long a one-time swap takes from the deposit transaction to delivery, in seconds. Fixed parts are the portal
broadcaster's rounds, the pool's batch and the withdrawal; the bridges add their route provider's own durations.

## Import

```ts
import { estimateSwapDuration } from "@0xcurvy/curvy-sdk/actions";
```

## Usage

```ts
const { bridgeSeconds, exitPortalAmount, shieldingNetwork } = await estimateExternalTransfer({ ... });
estimateSwapDuration({
  entryBridge: bridgeSeconds.entry,
  exitPortal: exitPortalAmount !== undefined,
  ...(shieldingNetwork.id !== toNetwork.id ? { exitBridge: bridgeSeconds.exit ?? null } : {}),
}); // { typical: 103, slow: 137 } for a same-chain swap on Arbitrum
```

## Signature

```ts
function estimateSwapDuration(legs: SwapDurationLegs): SwapDuration
```

## Returns

`SwapDuration`

The action resolves or returns the value shown in the signature.

## Parameters

### `legs`

- **Type:** `SwapDurationLegs`
- **Required:** yes

The legs of the route that change its duration: the entry bridge, the exit portal, and the exit bridge.

```ts
const result = estimateSwapDuration(
  legs, // [!code focus]
);
```

## Errors

Errors from config resolution and the underlying SDK operation are propagated to the caller.

## Related

- [Interacting with assets guide](/for-programmers/interacting-with-assets)

## Source

[packages/@0xcurvy/sdk/src/actions/planner/estimateSwapDuration.ts](https://github.com/0xCurvy/curvy-monorepo/blob/main/packages/@0xcurvy/sdk/src/actions/planner/estimateSwapDuration.ts)
