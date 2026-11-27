# Your Wallet Is Light. Is Your Privacy Too?

SPVs & Compact Block Filters

`winterrdog` · 27th November, 2026

---

> Need me some space!
> ![](./assets/cook-it.jpeg)

---

## Again! Now, why do we need this stuff?

- Full node = hundreds of GB 💾
- Your phone cannot reasonably store all that.
- So how does your wallet know you got [paid](https://www.youtube.com/watch?v=GErG9femMQk&t=68s)?

---

## Where we came from

- 2008 whitepaper, **section 8**: [Simplified Payment Verification](https://nakamotoinstitute.org/library/bitcoin/#simplified-payment-verification)
- Keep block **headers** only (80 bytes each)
- Ask peers for proof (merkle proof) that your transaction is in a block.

--

### Headers vs blocks

- Header: ~80 bytes
- Full block: up to ~4 MB
- Headers are much cheaper to store and download.

---

## The problem with BIP37

- Wallets send [**Bloom filters**](https://arpitbhayani.me/blogs/bloom-filters/) to full nodes (2012)
- The filter describes what the wallet is looking for.
- Node can learn which addresses interest you. 😬
- Also creates chances for DoS attacks.
- [BIP37](https://github.com/bitcoin/bips/blob/master/bip-0037.mediawiki)

---

## Flip it: compact block filters

- **BIP157/158**: Full node builds a small filter for each block.
- Wallet downloads filters from peers serving them (usually hundreds of bytes each).
- A match? Get the full block from a peer & scan it.
- No match? Move on to the next block's filter.
- Your wallet checks filters locally, without revealing its addresses to the filter-serving peer.

--

### Under the hood

- Filters contain compact representations of block scripts (`scriptPubKey`s).
- Uses **Golomb-Rice coding** to save space.
- Tiny, probabilistic (rare false positives, no false negatives)
- [BIP157](https://github.com/bitcoin/bips/blob/master/bip-0157.mediawiki) · [BIP158](https://github.com/bitcoin/bips/blob/master/bip-0158.mediawiki)

---

## Who uses it?

- **Neutrino:** A light-client implementation by Lightning Labs ([repo](https://github.com/lightninglabs/neutrino)).
- Bitcoin Core can serve filters:
  - `-blockfilterindex=1`
  - `-peerblockfilters=1`
- Lets light wallets scan without downloading every block.

---

## Trade-offs

- `+` Better privacy than BIP37.
- `+` Less data than downloading every block.
- `-` More bandwidth than BIP37 in some cases.
- `-` Still relies on peers for information.
- `-` Download patterns can leak clues about your interests.

_key: "`+`" = good, "`-`" = bad_

---

## Dig deeper

- [Understand BIP 158 deeply & easily](https://www.ellemouton.com/posts/bip158/)
- [Block filter code from Bitcoin Core](https://github.com/bitcoin/bitcoin/blob/master/src/index/blockfilterindex.cpp)
- [Bitcoin Optech: compact block filters](https://bitcoinops.org/en/topics/compact-block-filters/)
- [Bitcoin Optech: SPV](https://bitcoinops.org/en/topics/simplified-payment-verification/)

---

> bye!
> ![](./assets/trevor-leave.gif)

---

## Questions?

> If your wallet is light, who are you trusting?

that's all, folks! · @winterrdog
