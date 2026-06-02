# stellar-react-native-wallet-kit

![CI](https://img.shields.io/github/actions/workflow/status/your-org/stellar-react-native-wallet-kit/ci.yml?label=CI)
![npm](https://img.shields.io/npm/v/@stellar/react-native-wallet-kit)
![codecov](https://img.shields.io/codecov/c/github/your-org/stellar-react-native-wallet-kit)
![license](https://img.shields.io/badge/license-MIT-blue)

**React Native SDK for connecting to Freighter Mobile and signing Stellar/Soroban transactions.**

`@stellar/react-native-wallet-kit` is a thin, developer-friendly abstraction over WalletConnect v2 — purpose-built for Stellar. It gives React Native apps a set of hooks and utilities to connect wallets, sign transactions, invoke Soroban contracts, and read account state, without touching raw XDR or wiring up WalletConnect session logic by hand.


| Repo | Description |
|------|-------------|
| **stellar-react-native-wallet-kit** ← you are here | Core SDK (TypeScript) |
| stellar-rn-wallet-kit-example | Example dApp — Soroban token transfer on mobile |

---

## Table of Contents

- [Why This Exists](#why-this-exists)
- [How It Works](#how-it-works)
- [Architecture](#architecture)
- [Hooks Reference](#hooks-reference)
- [Utilities Reference](#utilities-reference)
- [Events](#events)
- [Error Codes](#error-codes)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Setup & Installation](#setup--installation)
- [Running Tests](#running-tests)
- [Building](#building)
- [Usage Examples](#usage-examples)
- [Mock Wallet (Testing)](#mock-wallet-testing)
- [Expo Compatibility](#expo-compatibility)
- [Security Considerations](#security-considerations)
- [Roadmap](#roadmap)
- [Contributing](#contributing)

---

## Why This Exists

Freighter Mobile (by SDF) supports WalletConnect v2 for dApp connections. The protocol works — but using it directly in a React Native app requires:

- Manual WalletConnect v2 session setup (pairing, namespace negotiation, reconnection handling)
- Hand-rolling XDR encoding/decoding for every transaction type
- Writing custom hooks for account state, balance polling, and auth flow
- No Soroban-aware helpers for contract invocation or auth entry signing

The Ethereum ecosystem solved this years ago with `wagmi`. Stellar's mobile developer experience deserves the same. This SDK is the `wagmi` for Stellar mobile.

---

## How It Works

```
User taps "Connect Wallet"
         ↓
SDK opens WalletConnect QR modal (or deep link on mobile)
         ↓
User approves connection in Freighter Mobile
         ↓
Session established — public key available in useStellarAccount()
         ↓
App builds transaction (or contract call)
         ↓
useSignTransaction() serialises to XDR, sends to Freighter via WalletConnect
         ↓
User approves in Freighter → signed XDR returned to app
         ↓
SDK submits to Horizon / Soroban RPC → result returned to app
```

The SDK never touches the user's private key. All signing happens inside Freighter Mobile. The app only ever sees signed XDR.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│              stellar-react-native-wallet-kit                    │
│                                                                 │
│  ┌──────────────────┐  ┌─────────────────┐  ┌───────────────┐  │
│  │   React Hooks    │  │  WalletConnect  │  │  Stellar SDK  │  │
│  │                  │  │  v2 Session     │  │  Helpers      │  │
│  │  useStellarAcct  │  │  Manager        │  │               │  │
│  │  useSignTx       │  │  (pairing,      │  │  XDR builder  │  │
│  │  useContractCall │  │   reconnect,    │  │  Soroban RPC  │  │
│  │  useWalletState  │  │   deep links)   │  │  Horizon      │  │
│  └──────────────────┘  └─────────────────┘  └───────────────┘  │
└─────────────────────────────────────────────────────────────────┘
         ↑                       ↑                     ↑
   Your React Native app    Freighter Mobile      Stellar Network
                            (via WC v2)           (Testnet / Mainnet)
```

### Integration layers

| Layer | What it does | You interact with |
|-------|-------------|-------------------|
| Hooks | State management, React lifecycle | `useXxx()` hooks |
| Session Manager | WalletConnect v2 pairing, session lifecycle | Automatic |
| Stellar Helpers | XDR build, Soroban encoding, Horizon submit | `buildPaymentTx()`, `invokeContract()` |
| Transport | WalletConnect relay → Freighter → signed response | Automatic |

---

## Hooks Reference

All hooks must be used inside a `<StellarWalletProvider>`.

### `useWalletState()`

Returns the current wallet connection state.

```typescript
const { status, publicKey, network, connect, disconnect } = useWalletState();
```

| Field | Type | Description |
|-------|------|-------------|
| `status` | `disconnected \| connecting \| connected` | Current session state |
| `publicKey` | `string \| null` | Connected account's G... address |
| `network` | `'testnet' \| 'mainnet'` | Active network |
| `connect()` | `() => Promise<void>` | Opens WalletConnect modal |
| `disconnect()` | `() => Promise<void>` | Ends session, clears state |

---

### `useStellarAccount(publicKey?)`

Fetches and subscribes to on-chain account state via Horizon.

```typescript
const { account, balances, loading, error, refetch } = useStellarAccount();
// or pass a specific address:
const { account } = useStellarAccount('GABC...XYZ');
```

| Field | Type | Description |
|-------|------|-------------|
| `account` | `AccountRecord \| null` | Full Horizon account record |
| `balances` | `Balance[]` | All asset balances incl. trustlines |
| `loading` | `boolean` | True on first fetch and refetch |
| `error` | `Error \| null` | Fetch error if any |
| `refetch()` | `() => Promise<void>` | Manually re-fetch account state |

Polling interval defaults to 10 seconds while connected. Configurable via `StellarWalletProvider`.

---

### `useSignTransaction()`

Signs an already-built `Transaction` or `FeeBumpTransaction` via Freighter Mobile.

```typescript
const { sign, signing, error } = useSignTransaction();

const signedXdr = await sign(transaction);
```

| Field | Type | Description |
|-------|------|-------------|
| `sign(tx)` | `(tx: Transaction) => Promise<string>` | Sends to Freighter, returns signed XDR |
| `signing` | `boolean` | True while waiting for user approval |
| `error` | `WalletError \| null` | Error if user rejected or session dropped |

`sign()` serialises the transaction to XDR, sends it to Freighter via WalletConnect `stellar_signXDR`, and returns the signed XDR string. You are responsible for submitting it — use `useSubmitTransaction()` or call Horizon directly.

---

### `useSubmitTransaction()`

Submits a signed XDR string to the network.

```typescript
const { submit, submitting, result, error } = useSubmitTransaction();

const result = await submit(signedXdr);
```

| Field | Type | Description |
|-------|------|-------------|
| `submit(xdr)` | `(xdr: string) => Promise<HorizonSubmitResult>` | Submits to Horizon |
| `submitting` | `boolean` | True during submission |
| `result` | `HorizonSubmitResult \| null` | Full Horizon response on success |
| `error` | `SubmitError \| null` | Horizon error with result codes |

---

### `useContractCall(contractId)`

High-level hook for invoking Soroban smart contracts. Handles simulation, fee padding, auth entry signing, and submission.

```typescript
const { invoke, invoking, result, error } = useContractCall('CXXX...YYY');

const result = await invoke({
  method: 'transfer',
  args: [
    nativeToScVal(senderAddress, { type: 'address' }),
    nativeToScVal(recipientAddress, { type: 'address' }),
    nativeToScVal(amount, { type: 'i128' }),
  ],
});
```

| Field | Type | Description |
|-------|------|-------------|
| `invoke(params)` | `(params: InvokeParams) => Promise<ScVal>` | Full simulate → sign → submit cycle |
| `invoking` | `boolean` | True for the full lifecycle |
| `result` | `ScVal \| null` | Decoded return value from contract |
| `error` | `ContractError \| null` | Error with contract diagnostic events |

`InvokeParams`:

```typescript
type InvokeParams = {
  method: string;           // contract function name
  args: xdr.ScVal[];        // encoded arguments
  fee?: number;             // base fee in stroops (default: 100)
  simulate?: boolean;       // dry run only, don't submit (default: false)
};
```

---

### `useSignMessage()`

Signs an arbitrary message via SEP-53 (`stellar_signMessage`). Useful for auth challenges and off-chain identity proofs.

```typescript
const { signMessage, signing, signature, error } = useSignMessage();

const sig = await signMessage('Authenticate with MyApp: nonce=abc123');
```

---

## Utilities Reference

These are standalone functions, usable outside of React components.

### `buildPaymentTransaction(params)`

Builds a native XLM or Stellar Asset payment transaction.

```typescript
import { buildPaymentTransaction } from '@stellar/react-native-wallet-kit';

const tx = await buildPaymentTransaction({
  from: 'GABC...123',
  to: 'GXYZ...456',
  asset: Asset.native(),         // or new Asset('USDC', 'GA5ZSE...')
  amount: '10.5',
  network: 'testnet',
  memo: 'Invoice #1042',         // optional
});
```

### `invokeContract(params)`

Builds a Soroban contract invocation transaction (without sign/submit). Useful when you need full control over the transaction before sending.

```typescript
import { invokeContract } from '@stellar/react-native-wallet-kit';

const tx = await invokeContract({
  contractId: 'CXXX...YYY',
  method: 'mint',
  args: [...],
  source: 'GABC...123',
  network: 'testnet',
});
```

### `decodeContractResult(scVal)`

Decodes a raw `ScVal` returned from a Soroban contract into a JavaScript value.

```typescript
import { decodeContractResult } from '@stellar/react-native-wallet-kit';

const jsValue = decodeContractResult(scVal); // number | string | boolean | object
```

---

## Events

The `StellarWalletProvider` emits the following events. Subscribe via the `onEvent` prop or `useStellarEvents()` hook.

| Event | Payload | When |
|-------|---------|------|
| `wallet:connected` | `{ publicKey, network }` | Session established |
| `wallet:disconnected` | `{ reason }` | Session ended or dropped |
| `tx:sign_requested` | `{ txHash }` | Sign request sent to Freighter |
| `tx:sign_approved` | `{ txHash, signedXdr }` | User approved in Freighter |
| `tx:sign_rejected` | `{ txHash }` | User rejected in Freighter |
| `tx:submitted` | `{ txHash, ledger }` | Transaction included in ledger |
| `tx:failed` | `{ txHash, resultCodes }` | Horizon returned error |
| `contract:invoked` | `{ contractId, method, result }` | Contract call completed |

```typescript
// Subscribe in a component
const { on } = useStellarEvents();

useEffect(() => {
  const unsub = on('tx:submitted', ({ txHash, ledger }) => {
    console.log(`Confirmed in ledger ${ledger}`);
  });
  return unsub;
}, []);
```

---

## Error Codes

| Code | Name | Meaning |
|------|------|---------|
| `W001` | `WalletNotConnected` | Hook called before wallet connected |
| `W002` | `UserRejected` | User declined sign request in Freighter |
| `W003` | `SessionExpired` | WalletConnect session timed out — reconnect |
| `W004` | `NetworkMismatch` | App network differs from Freighter's active network |
| `S001` | `SimulationFailed` | Soroban RPC simulation returned error |
| `S002` | `InsufficientFee` | Fee too low after simulation; SDK auto-retries once |
| `S003` | `ContractNotFound` | Contract ID not found on network |
| `S004` | `EntryExpired` | Soroban ledger entry TTL expired |
| `H001` | `SubmitFailed` | Horizon rejected transaction; check `resultCodes` |
| `H002` | `AccountNotFound` | Source account does not exist on network |
| `H003` | `BadSequence` | Sequence number mismatch; SDK fetches fresh and retries |

All errors are instances of `StellarWalletError` and include `code`, `message`, and optional `raw` (the underlying Horizon or RPC response).

---

## Project Structure

```
stellar-react-native-wallet-kit/
├── package.json
├── tsconfig.json
├── jest.config.js
├── README.md                          ← this file
├── docs/
│   ├── SECURITY.md
│   └── CONTRIBUTING.md
└── src/
    ├── index.ts                       ← public API exports
    ├── provider/
    │   ├── StellarWalletProvider.tsx  ← root context provider
    │   └── context.ts                 ← React context definition
    ├── hooks/
    │   ├── useWalletState.ts
    │   ├── useStellarAccount.ts
    │   ├── useSignTransaction.ts
    │   ├── useSubmitTransaction.ts
    │   ├── useContractCall.ts
    │   ├── useSignMessage.ts
    │   └── useStellarEvents.ts
    ├── session/
    │   ├── WalletConnectManager.ts    ← WC v2 session lifecycle
    │   ├── deeplink.ts                ← iOS/Android deep link handling
    │   └── reconnect.ts               ← auto-reconnect on app resume
    ├── stellar/
    │   ├── buildPaymentTransaction.ts
    │   ├── invokeContract.ts
    │   ├── decodeContractResult.ts
    │   ├── simulate.ts                ← Soroban RPC simulation helpers
    │   └── horizon.ts                 ← Horizon submit + polling
    ├── errors/
    │   └── StellarWalletError.ts
    ├── mock/
    │   └── MockWalletProvider.tsx     ← drop-in test provider
    └── __tests__/
        ├── useWalletState.test.ts
        ├── useSignTransaction.test.ts
        ├── useContractCall.test.ts
        └── buildPaymentTransaction.test.ts
```

---

## Prerequisites

Install the following before you begin:

### 1. Node.js + package manager

```bash
# Node 18 LTS or higher required
node --version

# Install yarn (recommended)
npm install -g yarn
```

### 2. React Native environment

Follow the official [React Native CLI Quickstart](https://reactnative.dev/docs/environment-setup) for your OS and target platform (iOS or Android). This includes Xcode (iOS) and Android Studio (Android).

### 3. WalletConnect Project ID

Create a free project at [cloud.walletconnect.com](https://cloud.walletconnect.com) to get a `projectId`. This is required for WalletConnect v2.

### 4. Freighter Mobile (for manual testing)

Install Freighter Mobile on a real device or simulator:
- [iOS — App Store](https://apps.apple.com/app/freighter-wallet/id6468177518)
- [Android — Play Store](https://play.google.com/store/apps/details?id=com.freighter.mobile)

Switch Freighter to **Testnet** before running the example app.

---

## Setup & Installation

### In your React Native app

```bash
# npm
npm install @stellar/react-native-wallet-kit @walletconnect/react-native-compat @stellar/stellar-sdk

# yarn
yarn add @stellar/react-native-wallet-kit @walletconnect/react-native-compat @stellar/stellar-sdk
```

> `@walletconnect/react-native-compat` **must be imported before any other imports** in your app entry file.

```typescript
// index.js or App.tsx — FIRST LINE
import '@walletconnect/react-native-compat';

// then everything else
import { StellarWalletProvider } from '@stellar/react-native-wallet-kit';
```

Wrap your app root:

```tsx
export default function App() {
  return (
    <StellarWalletProvider
      walletConnectProjectId="YOUR_PROJECT_ID"
      network="testnet"
    >
      <NavigationContainer>
        {/* your app */}
      </NavigationContainer>
    </StellarWalletProvider>
  );
}
```

### Clone (contributing / local development)

```bash
git clone https://github.com/your-org/stellar-react-native-wallet-kit.git
cd stellar-react-native-wallet-kit
yarn install
```

---

## Running Tests

```bash
# Run all unit tests
yarn test

# Watch mode
yarn test --watch

# With coverage report
yarn test --coverage

# Run a specific test file
yarn test src/__tests__/useContractCall.test.ts
```

Expected output:

```
PASS src/__tests__/useWalletState.test.ts
PASS src/__tests__/useSignTransaction.test.ts
PASS src/__tests__/useContractCall.test.ts
PASS src/__tests__/buildPaymentTransaction.test.ts

Test Suites: 4 passed, 4 total
Tests:       31 passed, 31 total
```

---

## Building

```bash
# Compile TypeScript to dist/
yarn build

# Type-check only (no emit)
yarn typecheck

# Lint
yarn lint
```

Output goes to `dist/`. The package ships both CommonJS (`dist/cjs/`) and ESM (`dist/esm/`) builds, plus TypeScript declaration files.

---

## Usage Examples

### Connect wallet and display balance

```tsx
import { useWalletState, useStellarAccount } from '@stellar/react-native-wallet-kit';

export function WalletButton() {
  const { status, connect, disconnect, publicKey } = useWalletState();
  const { balances } = useStellarAccount();

  if (status === 'disconnected') {
    return <Button title="Connect Freighter" onPress={connect} />;
  }

  const xlm = balances.find(b => b.asset_type === 'native');

  return (
    <View>
      <Text>{publicKey?.slice(0, 8)}...{publicKey?.slice(-4)}</Text>
      <Text>{xlm?.balance} XLM</Text>
      <Button title="Disconnect" onPress={disconnect} />
    </View>
  );
}
```

### Send a payment

```tsx
import {
  useSignTransaction,
  useSubmitTransaction,
  buildPaymentTransaction,
} from '@stellar/react-native-wallet-kit';
import { Asset } from '@stellar/stellar-sdk';

export function SendPayment() {
  const { sign } = useSignTransaction();
  const { submit, submitting } = useSubmitTransaction();
  const { publicKey } = useWalletState();

  const handleSend = async () => {
    const tx = await buildPaymentTransaction({
      from: publicKey!,
      to: 'GRECIPIENT...XYZ',
      asset: Asset.native(),
      amount: '5',
      network: 'testnet',
    });

    const signedXdr = await sign(tx);    // Freighter opens for approval
    const result = await submit(signedXdr);
    console.log('Confirmed in ledger:', result.ledger);
  };

  return <Button title="Send 5 XLM" onPress={handleSend} disabled={submitting} />;
}
```

### Call a Soroban contract

```tsx
import { useContractCall } from '@stellar/react-native-wallet-kit';
import { nativeToScVal } from '@stellar/stellar-sdk';

const TOKEN_CONTRACT = 'CTOKEN_CONTRACT_ID_HERE';

export function MintToken() {
  const { invoke, invoking, result } = useContractCall(TOKEN_CONTRACT);
  const { publicKey } = useWalletState();

  const handleMint = async () => {
    const result = await invoke({
      method: 'mint',
      args: [
        nativeToScVal(publicKey!, { type: 'address' }),
        nativeToScVal(1_000_000, { type: 'i128' }),
      ],
    });
    console.log('Minted:', result);
  };

  return <Button title="Mint Token" onPress={handleMint} disabled={invoking} />;
}
```

---

## Mock Wallet (Testing)

For unit tests and CI, replace `StellarWalletProvider` with `MockWalletProvider`. It accepts pre-set responses and never opens WalletConnect.

```tsx
import { MockWalletProvider } from '@stellar/react-native-wallet-kit/mock';

// In your test file or test wrapper
render(
  <MockWalletProvider
    publicKey="GABC...TESTKEY"
    network="testnet"
    signResponse="signed_xdr_here"  // returned by useSignTransaction
  >
    <YourComponent />
  </MockWalletProvider>
);
```

`MockWalletProvider` props:

| Prop | Type | Description |
|------|------|-------------|
| `publicKey` | `string` | Simulated connected address |
| `network` | `'testnet' \| 'mainnet'` | Simulated network |
| `signResponse` | `string \| Error` | Return value or error for `sign()` |
| `submitResponse` | `object \| Error` | Return value or error for `submit()` |
| `contractResponse` | `ScVal \| Error` | Return value or error for `invoke()` |
| `initialStatus` | `'connected' \| 'disconnected'` | Default: `'connected'` |

---

## Expo Compatibility

The SDK is compatible with **Expo SDK 50+** using the Bare workflow. Managed workflow is not supported because WalletConnect v2 requires native modules.

```bash
# Expo Bare
npx expo install @stellar/react-native-wallet-kit @walletconnect/react-native-compat
npx expo prebuild
```

Deep link handling requires configuring a custom URI scheme in `app.json`:

```json
{
  "expo": {
    "scheme": "myapp"
  }
}
```

---

## Security Considerations

**Private keys never leave Freighter.** The SDK only sends unsigned XDR to Freighter via WalletConnect and receives signed XDR back. The app has no access to key material at any point.

**WalletConnect session persistence.** Sessions are stored in `AsyncStorage` by default. On sensitive apps, pass a custom `storage` adapter to `StellarWalletProvider` backed by Keychain/Keystore. See docs/SECURITY.md.

**Network mismatch detection.** If the connected Freighter account is on a different network than the SDK's configured `network`, all `sign()` and `invoke()` calls throw `W004: NetworkMismatch` before anything is sent. This prevents accidentally submitting Testnet transactions to Mainnet.

**Soroban simulation before signing.** `useContractCall()` always simulates the transaction first via Soroban RPC. If simulation fails, the sign request is never sent to Freighter. This surfaces contract errors before the user is prompted.

**No auto-retry on rejection.** If a user rejects a sign request (`W002: UserRejected`), the SDK does not automatically retry or re-prompt. The calling component is responsible for any retry UI.

For a full threat model see [docs/SECURITY.md](docs/SECURITY.md).

---

## Roadmap

- [x] WalletConnect v2 session manager
- [x] `useWalletState` — connect / disconnect
- [x] `useStellarAccount` — balance + account polling
- [x] `useSignTransaction` — XDR sign via Freighter
- [x] `useSubmitTransaction` — Horizon submit
- [x] `useContractCall` — full Soroban invoke lifecycle
- [x] `useSignMessage` — SEP-53 message signing
- [x] `MockWalletProvider` for testing
- [x] Full TypeScript types
- [ ] Expo Managed workflow support (pending WC native module workaround)
- [ ] `useTransactionHistory` — paginated Horizon transaction history
- [ ] Multi-wallet support (xBull, Lobstr, LOBSTR via WalletConnect)
- [ ] Hardware wallet support (Ledger via WalletConnect)
- [ ] Deep link auto-open on iOS/Android (skip QR modal on mobile)
- [ ] `useSorobanEvents` — subscribe to contract events via RPC streaming
- [ ] Publish to npm under `@stellar/` scope

---

## Contributing

Pull requests are welcome. The best way to contribute is to pick an open issue tagged [`good first issue`](https://github.com/your-org/stellar-react-native-wallet-kit/issues?q=is%3Aopen+label%3A%22good+first+issue%22) or [`help wanted`](https://github.com/your-org/stellar-react-native-wallet-kit/issues?q=is%3Aopen+label%3A%22help+wanted%22).

Before submitting:

```bash
yarn lint      # must pass
yarn typecheck # must pass
yarn test      # all tests must pass
```

Please open an issue before starting significant work so we can align on the approach.

See [docs/CONTRIBUTING.md](docs/CONTRIBUTING.md) for the full guide.

---

## License

MIT
