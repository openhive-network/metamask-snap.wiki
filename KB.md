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

To meet MetaMask requirements, it was analyzed by one of MetaMask-approved auditors: [Hacken](https://hacken.io) and result in report: [Hive Snap audit.pdf](./assets/documents/Hacken_Hive_dApp_Hive_Snap_Audit_May2025.pdf)

### Security Notes

* Keys are **derived only when needed and immediately cleared from memory after usage**.
* **No network requests are made** by the Snap.
* **Input validation is performed on all transaction data**.
* **No sensitive data is stored in browser storage**.

## On-chain usage

> We came for the honey, stayed for the decentralization

This should be a start point for the majority of non-technical Hive users.
Follow this guideline to start using official release of Hive Wallet in MetaMask!

If you prefer watching the video, over the text documentation, we created a simple presentation on how to use Hive Bridge - official dApp, integrating multiple wallets (including MetaMask) to operate on the Hive blockchain:

[![Hive Bridge presentation](https://img.youtube.com/vi/zKT1GXO6G-0/0.jpg)](https://www.youtube.com/watch?v=zKT1GXO6G-0)

### Snap installation

1. [Install MetaMask extension for your browser](https://metamask.io/download) and configure it, if you have not done it already

1. Navigate to [our official dApp](https://auth.openhive.network/)

1. Click "Connect your wallet now"

    <img src="./assets/images/kb/dapp-01-connect.png" alt="Connect your wallet now card" width="400"/>

1. Next, install our Snap

    <img src="./assets/images/kb/dapp-02-install.png" alt="Snap installation window" width="400"/>

1. Navigate to the window opened by MetaMask, review and accept the Third-party software notice, which informs the user that this snap was developed a third party team, in this case Hive Community, and not by Consensys:

    <img src="./assets/images/kb/dapp-03-third-party.png" alt="Third party notice" width="400"/>

1. Now you can connect to the npm registry in order to retrieve our official Snap distribution:

    <img src="./assets/images/kb/dapp-04-connect-npm.png" alt="Connection confirmation window" width="400"/>

1. Review permissions carefully and Confirm in order to connect to our dApp:

    <img src="./assets/images/kb/dapp-05-confirm.png" alt="Permissions window" width="400"/>

1. Some permissions require extra consideration, which MetaMask highlights during the installation. Review and accept the warning statement by clicking "Confirm".

    <img src="./assets/images/kb/dapp-06-confirm-extra.png" alt="Extra confirmation window" width="400"/>

1. You have completed the installation of the Hive Wallet MetaMask Snap! Please click "OK" to proceed to the final screen in the installation.

    <img src="./assets/images/kb/dapp-07-complete.png" alt="Confirmation window" width="400"/>

1. Now when you have succesfully connected to the MetaMask, and have Hive Wallet on board, the system will check if there is any account connected to the public keys derived from your Hive Wallet.

### I don't have a Hive account

1. Creating a new Hive account has never been so easy! You should be now prompted with a few possible decisions to make and in this step, we will cover the first one, which is: "Request account creation". Please click on the button:

    <img src="./assets/images/kb/dapp-08-no-acc-connector.png" alt="Derived public keys view" width="400"/>

1. Now, just enter the new name for your new Hive account, copy the link and send it to your friend! (See [I want to process account creation request](#i-want-to-process-account-creation-request))

    <img src="./assets/images/kb/dapp-09-no-acc-create.png" alt="Account name selector" width="400"/>

### I have a Hive account

1. If you already own a Hive account and want to update your account to use MetaMask, click on "Update account authority" when prompted:

    <img src="./assets/images/kb/dapp-10-update-acc.png" alt="Derived public keys view" width="400"/>

1. Now, provide your account name, select the authority level(s) you want to update, and copy the signing link in order to update your account in a fast, user-friendly way. You can also copy entire transaction in JSON form, if you prefer to do it manually or in your own, safe, offline environment:

    <img src="./assets/images/kb/dapp-11-select-update-keys.png" alt="Update keys selection" width="400"/>

1. After that, you can login to our dApp using any other way, like Keychain or PeakVault and update your authority:

    <img src="./assets/images/kb/dapp-12-authority-update-card.png" alt="Authority update card" width="600"/>

1. Now, you can re-check for Hive accounts and process with [connecting Hive account with imported MetaMask derived keys](#i-have-a-hive-account-with-metamask-keys-imported)

### I have a Hive account with MetaMask keys imported

1. We are happy to hear that! If your derived keys are already used by any Hive account, just select it from the list, or enter the account name directly and click "Import":

    <img src="./assets/images/kb/dapp-13-import-acc.png" alt="Import account card" width="400"/>

1. Congratulations! You have succesfully connected your Hive account with MetaMask! You can now sign transaction, encode & decode messages and many more! Remember to tell your friends about Hive MetaMask integration!

    <img src="./assets/images/kb/dapp-14-wallet-selected.png" alt="Congratulations screen" width="400"/>

### I want to process account creation request

1. Another day, another bee... 🐝 - Let's process your friend's request to join our wonderful Hive community! It is as simple as just entering the URL, you have received and choosing from account creation type (default - paid, or claimed) with optional VESTS delegation:

    <img src="./assets/images/kb/dapp-15-process-acc-create.png" alt="Create account card" width="600"/>

1. Congratulations! You hear that buzzing? Yeah, it’s not going away

## Transaction signing

You can also use the MetaMask integration in our dApp for transaction signing. You can sign using different authority levels, which are automatically selected from the transaction provided in the API JSON form. Here is a simple tutorial on how to sign & broadcast the transaction:

1. Navigate to Transaction signing from the left menu

    <img src="./assets/images/kb/dapp-16-menu-tx-sign.png" alt="Sign transaction menu" width="400"/>

1. Paste the transaction in API JSON form to the editable textarea and click "Sign transaction" whenever you are ready for signing:

    <img src="./assets/images/kb/dapp-17-sign-tx.png" alt="Create account card" width="600"/>

1. Review the transaction and approve if valid:

    <img src="./assets/images/kb/dapp-18-approve-tx.png" alt="Approve transaction in MetaMask" width="400"/>

1. Now, there should be a signed transaction below the "Sign transaction" button. You can either copy the signed transaction or broadcast it directly to the blockchain, using: "Broadcast signed transaction":

    <img src="./assets/images/kb/dapp-19-broadcast-tx.png" alt="Create account card" width="600"/>

## Memo Encryption

Hive Bridge provides a user-friendly interface for encrypting and decrypting memos, ensuring your private messages on the Hive blockchain remain secure. This feature is accessible via the "Memo encryption" section in the dApp.

<img src="./assets/images/kb/dapp-20-memo-encryption-menu.png" alt="Memo encryption menu" width="400"/>

Memo encryption allows you to send confidential messages on the Hive blockchain. Only the intended recipient can decrypt and read the message, as it is encrypted using public-key cryptography. This is especially useful for sending sensitive information, such as private notes or payment references.

### Encryption

1. Navigate to the "Memo encryption" section and choose the "Encrypt" tab.

    <img src="./assets/images/kb/dapp-21-encrypt-select.png" alt="Encrypt selection" width="400"/>

1. Enter the Message and Recipient

    * Input the text you wish to encrypt.
    * Specify the recipient. You can enter:
        * A Hive username (the system will use their memo public key).
        * Any valid Hive public key.
        * Your own public key (by selecting "Use my memo key").

    <img src="./assets/images/kb/dapp-22-encrypt-gtg.png" alt="Encrypt memo" width="600"/>

1. Click the "Encrypt" button. The dApp will prompt MetaMask to sign and approve the encryption operation.

1. Carefully review the content and recipient details. Approve the operation in MetaMask to proceed.

    <img src="./assets/images/kb/dapp-23-approve-encrypt.png" alt="Approve encryption in MetaMask" width="400"/>

1. After approval, the encrypted memo will be displayed below the "Encrypt" button. Copy this content and share it with the intended recipient.

    <img src="./assets/images/kb/dapp-24-show-encrypted.png" alt="Encrypted content container" width="600"/>

**Note:** The encrypted memo will be in the standard Hive format, starting with `#`. Only the recipient with the correct private key can decrypt it.

### Decryption

1. Switch to the "Decrypt" tab in the "Memo encryption" section.

    <img src="./assets/images/kb/dapp-25-decrypt-select.png" alt="Decrypt selection" width="400"/>

1. Enter the encrypted content (must start with `#`) into the provided field.

    <img src="./assets/images/kb/dapp-26-decrypt-gtg.png" alt="Decrypt memo" width="600"/>

1. Click the "Decrypt" button. MetaMask will prompt you to approve the decryption operation using your derived Hive memo key.

1. Review the content and the key being used for decryption. Approve the operation in MetaMask.

    <img src="./assets/images/kb/dapp-27-approve-decrypt.png" alt="Approve decryption in MetaMask" width="400"/>

1. After approval, the decrypted message will be shown below the "Decrypt" button.

    <img src="./assets/images/kb/dapp-28-show-decrypted.png" alt="Decrypted content container" width="600"/>

## Development Setup

### Prerequisites

* Node.js >= 20.18.1.
* pnpm = 10.0.0.
* **MetaMask Flask** (Important: You cannot have other versions of MetaMask installed).

### Application source code

Clone the repository and its submodules: `git clone --recurse-submodules https://gitlab.syncad.com/openhive-network/metamask-snap`.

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
1. Connect to the MetaMask, by hosting your own version of the [dApp](https://gitlab.syncad.com/openhive-network/wallet-dapp) and using `local:http://localhost:8080` as the Snap's source.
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
