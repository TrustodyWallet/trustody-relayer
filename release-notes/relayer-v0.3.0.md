# Trustody Relayer 0.3.0

This release follows a reorganization of how the wallet handles chains. It changes the station interface the relayer calls, so it must run against wallets built from the same release.

What's new

- **Per-chain node modules.** EVM and TRON node handling, execution proposals, RPC ports and HTTP clients now live in separate chain modules. The worker delegates to them rather than maintaining its own chain-specific execution paths.
- **The relayer connects only to the station.** It has no chain canister interface, no routing synchronisation and no outbox callback; the removed station-to-relayer paths have no compatibility wrappers.
- **One execution call for relayed chains.** The relayer now proposes EVM execution parameters (nonce, gas, fees) and TRON TAPOS through a single station method, `execute` with `ExecuteInput::Proposal`, which replaces `execute_evm` and `execute_tron`. Retries of sealed requests go through the same method; the wallet still re-signs the sealed attempt and ignores the proposal.
- **Queue items carry exactly one chain.** Each request in the station's relayer queues now carries a single chain variant (EVM, TRON, SOL, BTC or ICRC) instead of four optional fields. Items whose chain does not belong in the queue they were read from are skipped and reported as malformed, as before.
- **Solana relaying.** The relayer proposes a Solana blockhash (checked with `isBlockhashValid`) and its last valid block height, broadcasts the signed transaction to all configured nodes, and reports results. A result is reported as successful only when the signature is finalized; "expired" is reported only when the finalized block height is past the last valid block height, within 100 blocks of it, and no node knows the signature. Nodes are configured with `rpc add solana:<first 32 characters of the genesis hash>` (a built-in Helius template exists); the genesis hashes come from the network catalog compiled into the relayer. See the self-hosted guide for details.
- **As-is Solana requests (WalletConnect).** When a dApp's transaction is signed unchanged, the relayer proposes only the blockhash inside that transaction, after checking it is still valid, and never substitutes another. Such a transaction is valid for only about half a minute, so as-is requests can in practice only be approved immediately (the approval window is at most 60 seconds); after that the request lapses and the dApp must start it again. An expired as-is request is never re-signed or sent again by the relayer.
- **TRON items carry their network.** Each TRON request names its own network, and the relayer uses that network's nodes. Previously the relayer assumed the single TRON network of the wallet's catalog.
- **Shared transaction IDs.** Both EVM transaction hashes and TRON transaction IDs are computed by the same chain library the wallet and signer use. The relayer's private hash copies have been removed.
- **Structured station and platform errors.** Errors from the wallet and the platform now arrive as `class`, an optional `reason` and an English `detail`. The relayer decides what to do from the class and a small set of reasons (not routed, broadcast not open, rate limited, nonce taken); logs and telemetry show `class/reason` instead of debug text. A reason it does not know is handled by its class.
- **Stage-aware handling of refusals.** A refusal while reading queues or authorization stops service for that wallet for the round (a network that is not routed to this relayer is marked unauthorized); a refusal while executing a request on behalf of the wallet skips only that request; a report refused because broadcasting is not open counts as settled; rate limiting while checking settlement is a quiet "not yet, check again next round".
- **Unknown EVM execution result.** When the wallet reports that the result of an EVM execution is unknown, the relayer treats the nonce as occupied and stops that nonce group instead of sending again.
- **Platform assignment.** If the platform's assignment reply cannot be decoded, the relayer keeps using the last assignment instead of stopping, but for at most 1 hour; an older assignment serves no wallets until a fresh one is read. A readable refusal from the platform still stops the round.
- **Shorter install command.** The wallet's install command now downloads only the installer script and checks it against a fingerprint the platform derives from the signed release checksums, instead of fetching and checking `SHA256SUMS` first. Linux and macOS share one `curl` command (it falls back from `sha256sum` to `shasum`), and the Windows command stops at the first failing step. The installer itself is unchanged. The public README shows the same commands with placeholders for your wallet ID and platform ID; copy the complete command from your wallet.

Known limitations

- Same platform and signing limitations as 0.2.1.
- This release does not add Ed25519 blockchain signing for any other chain or external KMS/HSM signing. The existing supported chains retain their current execution and settlement rules.
- Solana results and expiry have not yet been verified against production nodes or on mainnet. A Solana request that stays without a result for a long time is settled by hand: the wallet's operators check the signature in a block explorer and reconcile the request. The relayer never retries it under a new blockhash.
- The official relayer's deployment configuration must set `error_reporting = true` explicitly; error reporting is off by default.

Upgrading

- No configuration changes are needed. The removed station methods have no compatibility wrappers; there is no mixed-version fallback.
- 0.3.0 requires a wallet built from the same release, and wallets built from this release require relayer 0.3.0: older relayers fail because the separate EVM and TRON execution methods no longer exist, and older wallets do not accept `ExecuteInput`. Upgrade relayers together with the wallets they serve.
- The relayer's saved platform assignment file has a new format (`at_ms` and `stations`); there is no compatibility with the old file, and the assignment is read again from the platform.
- The platform's release record now carries the installer fingerprints, and the relayer reads it: 0.3.0 needs a platform built from the same release.
- Installations with automatic upgrades on move to 0.3.0 once the platform approves it.
