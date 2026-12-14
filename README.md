# NEIRO ID

A NEIRO ID can hold a payment wallet and a Linktree-style list of links in one Solana account. The owner chooses the labels, URLs, and display order. People and agents can read the profile through Solana RPC and edit it by signing a transaction with the wallet that controls the name.

## Solana mainnet addresses

| Address | What it identifies |
| --- | --- |
| SPL Record program [`recr1L3PCGKLbckBqMNcJhuuyU1zgo8nBhfLVsJNwr5`](https://orbmarkets.io/address/recr1L3PCGKLbckBqMNcJhuuyU1zgo8nBhfLVsJNwr5) | The shared Solana program that manages record accounts. |
| NEIRO ID namespace [`nameAg2pEQgmuxNBGQ333ZWx15EKnFHek64GaSmDSbL`](https://orbmarkets.io/address/nameAg2pEQgmuxNBGQ333ZWx15EKnFHek64GaSmDSbL) | The public derivation base for all names. |
| Example name record [`DAkN5372WuE72ewKQ875SHdGmrQXn4H41Jgvq8zUNRDL`](https://orbmarkets.io/address/DAkN5372WuE72ewKQ875SHdGmrQXn4H41Jgvq8zUNRDL) | The account for [defido_ai](https://neiropay.com/neiro-id/?name=defido_ai). Every name has its own address. |

Derive the account with `createWithSeed(namespace, "n1:" + lowercaseName, programId)`. For payments, resolve the **receiving wallet** from bytes 65–96 of the validated record. Never send payments to the program, namespace or record address. NPN [operator listings](https://github.com/bropump/neiro-payment-network/blob/main/docs/SPL-RECORD-LISTINGS.md) use the same program and a separate format.

## Create or edit a profile

On [NEIRO ID](https://neiropay.com/neiro-id/), check a name, connect your wallet and choose **Add link** before registration. To edit, open **My IDs**, choose **View profile**, then **Edit links**. Review the ordered list, public URLs and fee before signing. Clearing all links keeps the name. Releasing the ID makes the name available again.

The website submits one transaction at a time. For a profile that cannot fit in one transaction, follow the staged instructions in the [agent guide](NEIRO-ID-AGENTS.txt). A removed link can still appear in public transaction history.

## Profile object for agents and apps

Return one object per ID. Read `name` from the validated identity prefix and `links` from the profile in the same account. Here is the object for the published `defido_ai` example.

```json
{
  "name": "defido_ai",
  "links": [
    { "label": "Website", "url": "https://bropump.com" }
  ]
}
```

Display each label as a button that opens its URL. Keep the array order, including when two entries have the same label. To reorder buttons, the owner signs a write of the reordered `links` array. The outer object is assembled on read. [Example mainnet transaction](https://explorer.solana.com/tx/52NYie19sdgB7dmggSGuS4hpcFyVJ1ojpkvAWo3oZhnBXDZ7y7RUyavZ2cbjfUGixR8f91Q6gHWuEJyYs7KKZzmm)

### How this maps to Linktree

| Profile feature | Linktree | NEIRO ID today |
| --- | --- | --- |
| Link buttons | A title and destination URL for each button | `links[].label` supplies the button text and `links[].url` supplies its destination. Array order sets display order. |
| Header and design | Profile title, bio, image, themes and button styling | The identity prefix supplies `name`. Apps choose how to display it. |
| Social icons | A separately ordered row of social accounts | Owners can publish social URLs as ordinary labeled links. |
| Rich content | Collections, thumbnails, featured or scheduled links, embedded media, forms, bookings and shopping | An entry can link to any of these destinations. The current record encodes a label and an HTTPS URL for each entry. |

Linktree documents these features in its guides to [links and Link Apps](https://linktr.ee/help/articles/8614037-adding-links-what-s-possible), [social icons](https://linktr.ee/help/articles/5434155-how-to-add-social-icons-to-your-linktree), [profile design](https://linktr.ee/help/articles/8614125-customize-linktree-design), and [organizing links](https://linktr.ee/help/articles/8614124-organize-links-keep-visitors-engaged).

## Use an existing ID

1. Derive the account address from the normalized name and fetch it with `getAccountInfo`. The first 101 bytes identify the name, its authority, and its payment destination. A 101-byte record is a valid ID with an empty link list.
2. To publish links, encode the ordered list as UTF-8 JSON with the version marker and length described in the agent instructions. Fund any additional rent deposit, grow the existing account with SPL Record `Reallocate` if needed, and use Record `Write` for the link bytes. Large edits can span multiple transactions. The current record authority signs.
3. Read back the same account. The link data starts at account byte 101, which is offset 68 in a Record `Write` instruction. To edit, reorder, or remove links, write the updated list at that offset.

The full byte layout, instruction data, account order, and read-back checks are in the [agent instructions](NEIRO-ID-AGENTS.txt). The [machine-readable protocol](neiro-id-agent-protocol.json) contains the mainnet namespace, program address, and encoding details.

Wallet lookups read the 101-byte identity prefix. Profile readers also read the link bytes. The deployed program and Solana runtime govern account growth and transaction size.

The public namespace seed is used only for name registration. The individual record authority controls subsequent edits. Historical test names in the protocol file have been released.
