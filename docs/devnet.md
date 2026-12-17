# Test a wallet on Devnet

## Create two independent sessions

1. Open the app in two disposable browser profiles. Create one test wallet in each and finish the password prompts. Keep only the public addresses for comparison.
2. Open `/wallet` in each profile. The [middleware](../middleware.ts) redirects to `/` when wallet state is absent and can send returning users to `/verify`. If the wrong wallet appears, check which browser profile is active.
3. Copy the recipient’s public address from the receive screen. If you register a name, compare its resolved address with this copy before sending.

## Check name resolution

The directory uses MongoDB. These routes accept public addresses. Keep seed phrases and private keys out of requests.

| Request | Input | Expected result |
| --- | --- | --- |
| `POST /api/name/createName` | JSON with `name` and `walletAddress` | 201 with the new mapping |
| `GET /api/name/getWalletAddress` | Query parameter `customName` | Matching wallet record |
| `GET /api/name/getCustomName` | Query parameter `walletAddress` | Matching name record |

For a 404, check the saved mapping. For a 500, inspect the Next.js log and `MONGODB_URI`. The [name routes](../app/api/name) use the app database independently of Solana RPC.

## Verify a transfer

Fund the sender with Devnet SOL from a test faucet. Leave enough for fees. Send a small amount to the second wallet and confirm the password. Check the recipient balance and look up the transaction on a Solana explorer set to Devnet before retrying a pending transfer.

The [wallet page](../app/(root)/wallet/page.tsx) selects Devnet for both balance reads and transaction submission. If name lookup works but balances fail, check the RPC request separately. Discard both test profiles when finished.
