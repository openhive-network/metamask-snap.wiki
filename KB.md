# Knowledge Base

## The project purpose

### What is Hive Wallet MetaMask Snap?

* The Hive Wallet MetaMask Snap is a **MetaMask Snap that enables secure Hive blockchain interactions directly through your MetaMask wallet**.
* The primary goal is to **allow you to sign Hive transactions using keys derived from your MetaMask wallet's seed phrase**.

## Key Features

The Snap offers the following features:

* **Derive Hive keys from MetaMask wallet**.
* **Sign Hive transactions securely**.
* **Encode / decode buffer using derived Hive keys**.
* Provides **no private key exposure**.

## Security Considerations

The project places a strong emphasis on security.

To meet Meta Mask requirements, it was analyzed by one of MetaMask-approved auditors: [Hacken](https://hacken.io) and result in report: [Hive Snap audit.pdf](https://github.com/user-attachments/files/20511504/Hacken_Hive_dApp_Hive_Snap_Audit_May2025.pdf)

### Security Notes

* Keys are **derived only when needed and immediately cleared from memory after usage**.
* **No network requests are made** by the Snap.
* **Input validation is performed on all transaction data**.
* **No sensitive data is stored in browser storage**.

## Development Setup

### Prerequisites

* Node.js >= 20.18.1.
* pnpm = 10.0.0.
* **MetaMask Flask** (Important: You cannot have other versions of MetaMask installed).

### Application source code

Clone the repository and its submodules: `git clone --recurse-submodules https://github.com/openhive-network/metamask-snap`.

The project structure includes:

```txt
├── src/                   # Source code
│   ├── assets/            # Snap assets, e.g. icons
│   ├── hive/              # Hive libraries configuration functions
│   ├── index.ts           # Main Snap entry point
│   ├── rpc.ts             # RPC method types
│   ├── snap/              # RPC method handlers code
│   └── priviledged-apis/  # Only part in Snap's code where we use Bip44 entropy functions
```

### Installation

1. Install dependencies: `pnpm install --ignore-scripts --frozen-lockfile`.

### Building

1. Build the Snap: `pnpm build`.
1. Lint the project: `pnpm lint`.
1. Run tests: `pnpm test`.

### Running

1. Install MetaMask Flask.
1. Run `pnpm start`.
1. Connect to the MetaMask, by hosting your own version of the [dApp](https://github.com/openhive-network/wallet-dapp) and using `local:http://localhost:8080` as the Snap's source.
1. Install the Snap using the dApp.
1. Approve the requested permissions.
1. Use the Snap to sign Hive transactions, encrypt/decrypt buffers, and retrieve your underlying public keys.

## Contributing

Contributions to the project are welcome. Please follow these steps:

1. Create a feature branch.
1. Commit your changes.
1. Push to your branch.
1. Open a Pull Request.

### Development Guidelines

* Follow TypeScript strict mode guidelines.
* If new feature has been added, you also need to add specific regression tests to the proper suite, or create a new one if new method is added.
* Ensure all tests pass.
* Do not use deprecated functions, browser APIs, or objects not available in the [MetaMask secure sandboxed environment](https://docs.metamask.io/snaps/learn/about-snaps/execution-environment/).
* Use strong typing. Do not use `any` type and avoid using `unknown`.
* Update documentation as needed. This includes in-code documentation, this file and any other documentation means if applicable.
* Ensure snapper passes: `pnpm prebuild`.
* Ensure linter passes: `pnpm lint`.
* Ensure no changes were made to the dependencies if not needed - `pnpm-lock.yaml` should not change.

## License

The project is covered under the **MIT License**.
