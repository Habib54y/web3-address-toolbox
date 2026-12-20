# Web3 Address Toolbox

Free, offline-first Web3 utilities in one page. No login, no wallet connect, no tracking, no dependencies.

**Live:** https://habib54y.github.io/web3-address-toolbox/

![Web3 Address Toolbox](og-thumbnail.jpg)

## Tools

1. **EVM address validator & EIP-55 checksum** — mixed-case input is verified against its checksum, so a capitalisation typo is flagged instead of silently "fixed". All-one-case input is labelled as having no checksum. Zero address is called out.
2. **ENS lookup (Ethereum mainnet)** — name → address and address → primary name, read directly from the ENS registry (`0x00000000000C2E074eC69A0dFb2997BA6C7d2e1e`) and the name's resolver via public RPC (`ethereum-rpc.publicnode.com`, fallback `cloudflare-eth.com`). Reverse names are forward-verified before being shown as verified.
3. **Wei / Gwei / ETH converter** — exact `BigInt` maths, no floating point.
4. **Hex ⇄ decimal** — `BigInt`, any size, plus bytes32 padding.
5. **Unix timestamp ⇄ date** — seconds/milliseconds detected by size and labelled; UTC, local and ISO output.
6. **Gas cost calculator** — gas units × gwei, exact in ETH; fiat only from a price you type, labelled approximate.
7. **Keccak-256 & bytes32** — text/signature hashing, 4-byte function selectors, hex byte hashing, left-padding.

Copy buttons on every result. Everything except ENS works offline and locally — nothing you type leaves your browser.

## Correctness

Keccak-256 is implemented from scratch in the page (Keccak-f[1600], original `0x01` padding — Ethereum's Keccak, **not** NIST SHA3-256), using `BigInt` lanes. No CDN, so the page cannot break or be tampered with by a third-party script.

Verified before release (24/24 Node tests + headless Chromium, mobile 390×844, zero console errors):

- `keccak256("")` = `c5d24601…d85a470`, `keccak256("abc")` = `4e03657a…12d6c45`
- `transfer(address,uint256)` selector `0xa9059cbb`; `Transfer(address,address,uint256)` topic `0xddf252ad…f523b3ef`
- EIP-55 vectors, e.g. `0x5aaeb605…` → `0x5aAeb6053F3E94C9b9A09f33669435E7Ef1BeAed`, `0xfB6916095ca1df60bB79Ce92cE3Ea74c37c5d359`, `0xde0B295669a9FD93d5F28D9Ec85E40f4cb697BAe`, `0x27B1FDb04752Bbc536007A920d24EFF5bDBBF3a1`
- `namehash("eth")` = `93cdeb70…3fc4ae`
- 1 ETH = `1000000000000000000` wei exactly; `1.234567890123456789` ETH round-trips exactly; inputs that would lose precision (more decimals than the unit allows) are rejected rather than rounded
- ENS live: `vitalik.eth` → `0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045`, and the reverse record for that address returns `vitalik.eth`

## Limits (honest)

- ENS handles simple on-chain names only: no offchain/CCIP-Read (ENSIP-10 wildcard) resolution, and no ENSIP-15 normalisation — emoji/unicode names are rejected with a message rather than hashed wrongly.
- ENS depends on free public RPCs, which can rate-limit or go down; the tool tries a second endpoint and shows the error.
- Timestamp seconds-vs-milliseconds is a size heuristic (labelled in the UI); very old/far-future dates can be misread.
- A valid checksum proves the address was copied correctly — **not** that it belongs to who you think. Always verify the source before sending funds.
- EVM addresses only; no Bitcoin/Solana formats.

## Run locally

Open `index.html` in any modern browser. That's it — single file, no build step.

## License

MIT © 2026 Novel Promi — built by [@Novelp99](https://x.com/Novelp99)
