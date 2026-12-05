# NEIRO ID

A NEIRO ID can hold a payment wallet and a Linktree-style list of links in one Solana account. The owner chooses the labels, URLs, and display order. People and agents can read the profile through Solana RPC and edit it by signing a transaction with the wallet that controls the name.

For example, the owner of an ID could publish this list. Each entry becomes a button, in order, in an app that displays the profile.

```json
[
  {"label":"Website","url":"https://example.com"},
  {"label":"Docs","url":"https://example.com/docs"}
]
```

## Use an existing ID

1. Derive the account address from the normalized name and fetch it with `getAccountInfo`. The first 101 bytes identify the name, its authority, and its payment destination. A 101-byte record is a valid ID with an empty link list.
2. To publish links, encode the ordered list as UTF-8 JSON with the version marker and length described in the agent instructions. Fund any additional rent deposit, grow the existing account with SPL Record `Reallocate` if needed, and use Record `Write` for the link bytes. Large edits can span multiple transactions. The current record authority signs.
3. Read back the same account. The link data starts at account byte 101, which is offset 68 in a Record `Write` instruction. To edit, reorder, or remove links, write the updated list at that offset.

The full byte layout, instruction data, account order, and read-back checks are in the [agent instructions](NEIRO-ID-AGENTS.txt). The [machine-readable protocol](neiro-id-agent-protocol.json) contains the mainnet namespace, program address, and encoding details.

Wallet lookups read the 101-byte identity prefix. Profile readers also read the link bytes. The deployed program and Solana runtime govern account growth and transaction size.

The public namespace seed is used only for name registration. The individual record authority controls subsequent edits. Historical test names in the protocol file have been released.
